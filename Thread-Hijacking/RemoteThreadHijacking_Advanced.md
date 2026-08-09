# Remote Thread Hijacking — Advanced Code

> [`https://drive.google.com/file/d/1uoQ3KbXjy2YfusPx0eVeOBqIsqWb2oeb/view?usp=drive_link`](https://drive.google.com/file/d/1XKudwoJkpStDYAJn1COWROlE8zyZ3FCt/view?usp=sharing)
> `Password: 123456`

> Status: **Working**  
> Targets: Running processes (no spawn required)  
> Privilege model: No admin needed for Medium IL targets

---

## Overview

Targets an **already-running** process. Finds it by name or window title, resolves a
thread inside it, writes shellcode with an RW→RX flip, suspends the thread, hijacks
`RIP`, and resumes. If access is denied or the target is missing, automatically falls
back to self-injection or UAC bypass escalation.

---

## Architecture

```
Injector
  |
  v
PrintIntegrityLevel()  <-- shows own IL before doing anything
  |
  v
GetPIDByName()  -->  fails?  -->  GetPIDByWindowTitle()
  |                                        |
  |<---------------------------------------+
  |
  +-- Not found --> SelfInject() --> exit
  |
  v
OpenProcess(PROCESS_VM_OPERATION | PROCESS_VM_WRITE | PROCESS_VM_READ | PROCESS_QUERY_INFORMATION)
  |
  +-- Failed (access denied)
  |     |
  |     +-- Medium IL --> UACBypass(self) --> relaunch elevated --> exit
  |     +-- High IL   --> SelfInject()    --> exit
  |
  v
GetProcessIntegrityLevel(hProc) vs GetCurrentIntegrityLevel()
  |
  +-- Target IL > Our IL --> UACBypass(self) --> exit
  |
  v
GetFirstThreadID(pid)
  |
  +-- Not found --> SelfInject() --> exit
  |
  v
OpenThread(THREAD_GET_CONTEXT | THREAD_SET_CONTEXT | THREAD_SUSPEND_RESUME)
  |
  +-- Failed --> SelfInject() --> exit
  |
  v
InjectPayload()
  |-- VirtualAllocEx (PAGE_READWRITE)
  |-- WriteProcessMemory
  |-- VirtualProtectEx (PAGE_EXECUTE_READ)   <-- RW -> RX, never RWX
  |
  +-- Failed --> SelfInject() --> exit
  |
  v
SuspendThread(hThread)
  v
HijackThread()
  |-- GetThreadContext (CONTEXT_FULL)
  |-- ctx.Rip = payloadAddress
  |-- SetThreadContext
  v
ResumeThread(hThread)
  v
Sleep(3000) --> CloseHandle --> exit
```

---

## Key Functions

| Function | Purpose |
|---|---|
| `GetCurrentIntegrityLevel` | Reads own process token IL (Low / Medium / High / SYSTEM) |
| `GetProcessIntegrityLevel` | Reads target process token IL for comparison |
| `PrintIntegrityLevel` | Prints own IL to console at startup |
| `GetPIDByName` | Finds PID via `CreateToolhelp32Snapshot` + `_stricmp` |
| `GetPIDByWindowTitle` | Finds PID via `FindWindowA` + `GetWindowThreadProcessId` — Win11 Store Notepad fallback |
| `GetFirstThreadID` | Finds first thread belonging to target PID via thread snapshot |
| `InjectPayload` | Allocates RW, writes shellcode, flips to RX |
| `HijackThread` | Saves original RIP, redirects to shellcode via `SetThreadContext` |
| `SelfInject` | Injects into own process — zero cross-process privileges needed |
| `UACBypass` | `fodhelper.exe` registry hijack — elevates a command silently, no prompt |

---

## Privilege Logic

```
Scenario                                Action
──────────────────────────────────────  ────────────────────────────────────
Target is Medium IL, we are Medium IL   Inject directly — works with no admin
Target not found                        SelfInject()
OpenProcess fails, we are Medium IL     UACBypass(self) — relaunch elevated
OpenProcess fails, we are High IL       SelfInject()
Target IL > our IL                      UACBypass(self) — relaunch elevated
Thread / payload step fails             SelfInject()
```

---

## Integrity Level Reference

```
SYSTEM          0x4000   kernel services, lsass
High IL         0x3000   elevated (admin) processes
Medium IL       0x2000   normal user processes (Notepad, Explorer, cmd)
Low IL          0x1000   sandboxed (some browser tabs, UWP)
```

**Medium IL process can always inject into Medium IL targets — no admin required.**

---

## Memory Protection Strategy

```
Original code:   VirtualAllocEx(RWX)       <-- EDR high alert
This code:       VirtualAllocEx(RW)
                 WriteProcessMemory
                 VirtualProtectEx(RX)       <-- avoids RWX signature
```

---

## Win11 Store Notepad Handling

Windows 11 Notepad (Store version) registers differently in the process list.  
The code tries two resolution methods:

```
1. GetPIDByName("Notepad.exe")         -- snapshot, case-insensitive
2. GetPIDByWindowTitle("Untitled - Notepad")  -- window handle -> PID
```

If the window title differs (e.g. a saved file open), update `WINDOW_TITLE` define.

---

## UAC Bypass — fodhelper Registry Hijack

```
HKCU\Software\Classes\ms-settings\shell\open\command
  (Default)        = <your command>
  DelegateExecute  = ""

fodhelper.exe launched -> auto-elevates -> reads key -> runs command elevated
Registry cleaned up after trigger
```

No UAC prompt. No credentials. Works on Medium IL process targeting High IL.

---

## Self-Injection Fallback

When all cross-process paths fail:

```cpp
VirtualAlloc(RW) -> memcpy(shellcode) -> VirtualProtect(RX) -> CreateThread()
```

Zero access checks. Runs in own process context. Always succeeds regardless of privilege.

---

## Requirements

| Requirement | Detail |
|---|---|
| Privileges | None for Medium IL targets |
| Target | Must be running before injector launches |
| Architecture | x64 only |
| Compiler | MSVC or MinGW (x64), Release, x64 |

---

## Compile

```
Platform:    x64
Config:      Release
Runtime:     /MT recommended (static, no MSVCRT dependency)
No manifest elevation — runs as standard user
```

---

## Config Defines

```cpp
#define TARGET_PROCESS  "Notepad.exe"         // process name to target
#define WINDOW_TITLE    "Untitled - Notepad"  // window title fallback
```

Swap `TARGET_PROCESS` for any Medium IL process: `explorer.exe`, `mspaint.exe`, etc.
