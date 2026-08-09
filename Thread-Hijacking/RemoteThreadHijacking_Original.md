# Remote Thread Hijacking — Original Code

`https://drive.google.com/file/d/1N8f0yhT0kt7AHPAytPoQuQ6lq3_R91Rx/view?usp=sharing`
`password: 123456`

---

## Overview

Spawns a target process (`Notepad.exe`) in a **suspended state**, injects shellcode into
its memory, then hijacks the main thread by redirecting `RIP` to the shellcode address
before resuming execution.

> This is **NOT** hijacking a running process.  
> The process is created and owned by the injector from birth.

---

## Architecture

```
Injector
  |
  v
CreateProcess(Notepad.exe, CREATE_SUSPENDED)
  |-- hProcess  (write shellcode into)
  |-- hThread   (hijack RIP, then resume)
  v
VirtualAllocEx (PAGE_EXECUTE_READWRITE)
  v
WriteProcessMemory (shellcode)
  v
VirtualProtectEx (PAGE_EXECUTE_READWRITE) <-- kept RWX, no flip
  v
GetThreadContext (save original RIP)
  v
SetThreadContext (RIP = shellcode address)
  v
ResumeThread --> shellcode executes
  v
WaitForSingleObject (INFINITE)
```

---

## Key Functions

| Function | Purpose |
|---|---|
| `CreateSuspendedProcess` | Spawns target in suspended state, returns PID + handles |
| `InjectShellcodeToRemoteProcess` | Allocates RWX memory and writes payload |
| `HijackThread` | Redirects `RIP` via `GetThreadContext` / `SetThreadContext` |

---

## Shellcode

x64 calc.exe shellcode (Metasploit), 272 bytes.

```
Payload[] = { 0xFC, 0x48, 0x83, 0xE4, 0xF0, ... }
```

---

## Flow — Step by Step

1. `GetEnvironmentVariableA("WINDIR")` to build full path  
2. `CreateProcessA(NULL, path, ..., CREATE_SUSPENDED, ...)` — target born frozen  
3. `VirtualAllocEx` — allocate `PAGE_EXECUTE_READWRITE` in target  
4. `WriteProcessMemory` — copy shellcode into allocated region  
5. `VirtualProtectEx` — re-flag as `PAGE_EXECUTE_READWRITE` (stays RWX)  
6. `GetThreadContext(hThread, CONTEXT_CONTROL)` — read current RIP  
7. `ctx.Rip = shellcodeAddress` — overwrite instruction pointer  
8. `SetThreadContext(hThread, &ctx)` — commit new context  
9. `ResumeThread(hThread)` — thread wakes, executes shellcode  
10. `WaitForSingleObject(hThread, INFINITE)` — wait for completion  

---

## Requirements

| Requirement | Detail |
|---|---|
| Privileges | Admin recommended (spawns child process) |
| Target | Created fresh — any `System32` binary |
| Architecture | x64 only |
| Compiler | MSVC or MinGW (x64) |

---

## Limitations

- Memory protection stays **RWX** — major EDR flag  
- `CREATE_SUSPENDED` + `VirtualAllocEx` + `WriteProcessMemory` + `SetThreadContext` sequence is a **well-known injection signature**  
- No privilege check — fails silently if insufficient rights  
- No fallback if target process fails to spawn  
- `CONTEXT_CONTROL` only — minimal context flags (good for stealth but no register state preserved)  
- RIP **never restored** after shellcode — process crashes or exits after payload finishes  

---

## EDR Visibility

```
Signal                            Severity
────────────────────────────────  ────────
VirtualAllocEx RWX                HIGH
WriteProcessMemory cross-proc     HIGH
SetThreadContext on suspended     HIGH
Thread start in unbacked memory   CRITICAL
Sequence match (all 4 above)      INSTANT FLAG
```

---

## Compile

```
Platform:  x64
Config:    Release
No special flags required
```

---

## Notes

- Interactive: pauses at write and resume steps via `getchar()`  
- Notepad window **never appears** — shellcode runs instead of Notepad's real entry point  
- After shellcode finishes, Notepad crashes (RIP not restored)  
