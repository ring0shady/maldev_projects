# Process Shellcode Injection (ProcShellcodeExec)

## Overview

Process Shellcode Injection is a process injection technique where encrypted or obfuscated shellcode is decrypted in the injector's memory, written into the address space of a target process, and then executed via a remote thread. Unlike DLL injection, which relies on `LoadLibraryW`, this technique writes raw shellcode bytes directly into the target process and executes them using `CreateRemoteThread` or similar APIs.

This approach is commonly used in malware and red team operations to execute custom payloads while evading static detection, since the shellcode is often encrypted or obfuscated until runtime.

---

## How It Works

The technique follows these steps:

1. **Process Enumeration** — Locate the target process by name and retrieve its Process ID (PID).
2. **Shellcode Decryption/Deobfuscation** — The embedded payload is stored in an encrypted or obfuscated form within the injector binary. At runtime, it is decrypted in the injector's own memory space.
3. **Open Target Process** — Obtain a handle to the target process with the required access rights (`PROCESS_ALL_ACCESS` or `PROCESS_CREATE_THREAD | PROCESS_QUERY_INFORMATION | PROCESS_VM_OPERATION | PROCESS_VM_WRITE | PROCESS_VM_READ`).
4. **Allocate Remote Memory** — Use `VirtualAllocEx` to allocate a read-write-execute (RWX) or read-write (RW) memory region in the target process, sized to fit the decrypted shellcode.
5. **Write Shellcode** — Use `WriteProcessMemory` to copy the decrypted shellcode from the injector's memory into the allocated region of the target process.
6. **Change Memory Protection (Optional)** — If the allocation was RW, use `VirtualProtectEx` to change the region to execute (RX or RWX).
7. **Execute Remote Thread** — Use `CreateRemoteThread` (or `NtCreateThreadEx`, `RtlCreateUserThread`) to start a new thread in the target process, with the thread's start address pointing to the beginning of the injected shellcode.
8. **Shellcode Executes** — The target process runs the shellcode, which in this demo spawns `calc.exe`.

---

## Tool: ProcShellcodeExec

**ProcShellcodeExec** is a lightweight command-line tool that performs process shellcode injection into a target process by name. The tool embeds encrypted shellcode, decrypts it at runtime, and injects it into a remote process.

### Features

- Resolves target process by name (case-insensitive)
- Decrypts/deobfuscates embedded payload in-memory before injection
- Allocates executable memory in the remote process
- Interactive step-by-step execution (press Enter to proceed)
- Demonstrates successful payload execution (spawns Calculator)

---

## File Structure

After compilation, the following files are generated:

```
Directory: C:\Users\MALDEV01\Desktop\Proc-Inject-Shellcode-Exec\ProcShellcodeExec\x64\Release

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----          8/8/2026  12:46 PM          15360 ProcShellcodeExec.exe
-a----          8/8/2026  12:46 PM         585728 ProcShellcodeExec.pdb
```

| File | Description |
|------|-------------|
| `ProcShellcodeExec.exe` | The compiled injector binary (15,360 bytes) |
| `ProcShellcodeExec.pdb` | Debug symbols (585,728 bytes) |

---

## Usage

```cmd
ProcShellcodeExec.exe <Process Name>
```

### Arguments

| Argument | Description |
|----------|-------------|
| `<Process Name>` | Name of the target process to inject into (e.g., `notepad.exe`) |

---

## Example Commands

### Inject into Notepad

```cmd
.\ProcShellcodeExec.exe notepad.exe
```

**Full Execution Output:**

```
[!] Usage : "C:\Users\MALDEV01\Desktop\Proc-Inject-Shellcode-Exec\ProcShellcodeExec\x64\Release\ProcShellcodeExec.exe" <Process Name>

.\ProcShellcodeExec.exe notepad.exe
[i] Searching For Process Id Of "notepad.exe" ... [+] DONE
[i] Found Target Process Pid: 12732
[#] Press <Enter> To Decrypt ...
[i] Decrypting ...[+] DONE !
[i] Deobfuscated Payload At : 0x00000213C5EF1C50 Of Size : 272
[i] Allocated Memory At : 0x00000214BFB20000
[#] Press <Enter> To Write Payload ...
[i] Successfully Written 272 Bytes
[#] Press <Enter> To Run ...
[i] Executing Payload ... [+] DONE !
[#] Press <Enter> To Quit ...
```

> **Note:** If the target process is not running, the tool reports:
> ```
> [i] Searching For Process Id Of "notepad.exe" ... [!] Process is Not Found
> ```

---

## Step-by-Step Execution Flow

### Step 1: Process Enumeration

The tool searches for the target process by name using process enumeration APIs (`CreateToolhelp32Snapshot`, `Process32First`, `Process32Next`).

```
[i] Searching For Process Id Of "notepad.exe" ... [+] DONE
[i] Found Target Process Pid: 12732
```

### Step 2: In-Memory Decryption

The embedded shellcode is decrypted or deobfuscated within the injector's own memory space before any cross-process activity occurs.

```
[#] Press <Enter> To Decrypt ...
[i] Decrypting ...[+] DONE !
[i] Deobfuscated Payload At : 0x00000213C5EF1C50 Of Size : 272
```

| Property | Value |
|----------|-------|
| **Decrypted Payload Address** | `0x00000213C5EF1C50` |
| **Payload Size** | **272 bytes** |

### Step 3: Remote Memory Allocation

The tool opens the target process and allocates a memory region using `VirtualAllocEx`.

```
[i] Allocated Memory At : 0x00000214BFB20000
```

### Step 4: Write Shellcode to Remote Process

After pressing Enter, the decrypted shellcode is written into the allocated remote memory using `WriteProcessMemory`.

```
[#] Press <Enter> To Write Payload ...
[i] Successfully Written 272 Bytes
```

### Step 5: Execute Remote Thread

After pressing Enter again, the tool creates a remote thread in the target process. The thread starts at the base address of the injected shellcode.

```
[#] Press <Enter> To Run ...
[i] Executing Payload ... [+] DONE !
```

### Step 6: Payload Execution

The shellcode executes within the context of the target process (`notepad.exe`), spawning a new process (in this demo, `calc.exe`):

![Calculator spawned by injected shellcode](image5.png)

> The Calculator window appears as a child of the injected process, confirming successful shellcode execution.

---

## Key APIs Used

| API | Purpose |
|-----|---------|
| `CreateToolhelp32Snapshot` | Enumerate running processes |
| `Process32First` / `Process32Next` | Iterate process list to find target |
| `OpenProcess` | Obtain handle to target process |
| `VirtualAllocEx` | Allocate memory in remote process |
| `WriteProcessMemory` | Write decrypted shellcode into remote memory |
| `VirtualProtectEx` | Change memory protection to executable (if needed) |
| `CreateRemoteThread` / `NtCreateThreadEx` | Execute shellcode in remote process |
| `WaitForSingleObject` | Wait for remote thread to complete |
| `VirtualFreeEx` | Free allocated remote memory |
| `CloseHandle` | Clean up handles |

---

## Detection & Defense

Process shellcode injection is a high-fidelity indicator of malicious activity and is heavily monitored by modern EDR and AV solutions. Common detection methods include:

- **Cross-process memory operations**: `VirtualAllocEx` + `WriteProcessMemory` into another process
- **Remote thread creation**: `CreateRemoteThread` or `NtCreateThreadEx` targeting another process
- **Memory protection changes**: `VirtualProtectEx` changing memory to RX/RWX in a remote process
- **Anomalous child processes**: A process like `notepad.exe` spawning `calc.exe` or `cmd.exe`
- **In-memory decryption patterns**: Detection of known decryption routines or entropy changes in memory
- **ETW (Event Tracing for Windows)**: Microsoft-Windows-Kernel-Process events log remote thread creation

### MITRE ATT&CK Mapping

| Technique | ID |
|-----------|-----|
| Process Injection | **T1055** |
| Process Injection: Dynamic-link Library Injection | **T1055.001** |
| Process Injection: Process Hollowing | **T1055.012** |
| Process Injection: Thread Execution Hijacking | **T1055.003** |

---

## Important Notes

- **Architecture Match**: The injector and target process must match in architecture (x64 injector → x64 target). Shellcode compiled for x64 will crash in a WoW64 (32-bit) process.
- **Privileges**: The injector must have sufficient privileges to open the target process. Some protected processes (e.g., EDR agents, LSASS, CSRSS) cannot be opened with `PROCESS_ALL_ACCESS`.
- **Memory Permissions**: Allocating memory with `PAGE_EXECUTE_READWRITE` (RWX) is a strong detection signal. Using `PAGE_READWRITE` (RW) followed by `VirtualProtectEx` to `PAGE_EXECUTE_READ` (RX) is slightly stealthier but still detectable.
- **Shellcode Size**: The decrypted payload size (272 bytes in this demo) is typical for a simple `exec` payload (e.g., `msfvenom -p windows/x64/exec CMD=calc.exe`). Larger payloads may require multiple `WriteProcessMemory` calls or larger allocations.
- **Cleanup**: The tool does not appear to free the remote memory or close the thread handle after execution. In production tradecraft, proper cleanup is essential to avoid leaving artifacts.

---

## Generating the Payload

The shellcode used in this demo can be generated with `msfvenom`:

```bash
msfvenom -p windows/x64/exec CMD=calc.exe -f raw -o calc.bin
```

This produces a raw shellcode file that can be embedded into the injector, encrypted, and injected at runtime.

---

## Credits

- **Concept:** Classic Windows Process Shellcode Injection
- **Tool:** ProcShellcodeExec
- **Educational Resource:** Maldev Academy

---

*This documentation is for educational and authorized red team research purposes only. Always ensure you have explicit permission before testing on any system you do not own.*
