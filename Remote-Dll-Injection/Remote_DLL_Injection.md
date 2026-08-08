# Remote DLL Injection (ProcDllExec)

## Overview

Remote DLL Injection is a classic process injection technique that forces a running process to load a malicious or custom DLL into its address space. This is achieved by allocating memory in the target process, writing the DLL path into that memory, and then creating a remote thread that calls `LoadLibraryW` (or `LoadLibraryA`) with the DLL path as its argument.

This technique is widely used in malware development, red team operations, and legitimate software debugging.

---

## How It Works

The Remote DLL Injection technique follows these steps:

1. **Open Target Process** — Obtain a handle to the target process with sufficient privileges (`PROCESS_ALL_ACCESS` or `PROCESS_CREATE_THREAD | PROCESS_QUERY_INFORMATION | PROCESS_VM_OPERATION | PROCESS_VM_WRITE | PROCESS_VM_READ`).
2. **Allocate Memory** — Use `VirtualAllocEx` to allocate a region of memory in the target process's address space, large enough to hold the full path of the DLL.
3. **Write DLL Path** — Use `WriteProcessMemory` to write the absolute path of the DLL into the allocated memory region.
4. **Get LoadLibrary Address** — Retrieve the address of `LoadLibraryW` (or `LoadLibraryA`) from `kernel32.dll`. Since `kernel32.dll` is loaded at the same base address across processes (on modern Windows with ASLR, this is more complex, but the export address is consistent within the same session), this address is valid in the target process.
5. **Create Remote Thread** — Use `CreateRemoteThread` (or `NtCreateThreadEx`) to start a new thread in the target process, with the start address set to `LoadLibraryW` and the parameter pointing to the DLL path in the target's memory.
6. **DLL Main Executed** — The Windows loader maps the DLL into the target process and calls its `DllMain` entry point.

---

## Tool: ProcDllExec

**ProcDllExec** is a lightweight command-line tool designed to perform remote DLL injection into a target process by name.

### Features

- Resolves target process by name (case-insensitive)
- Allocates memory dynamically based on DLL path length
- Writes the full DLL path into the target process
- Executes the payload via `LoadLibraryW` in a remote thread
- Interactive step-by-step execution (press Enter to proceed)

---

## Usage

```cmd
ProcDllExec.exe <Complete Dll Payload Path> <Process Name>
```

### Arguments

| Argument | Description |
|----------|-------------|
| `<Dll Path>` | Absolute or relative path to the DLL payload to inject |
| `<Process Name>` | Name of the target process (e.g., `notepad.exe`) |

---

## Example Commands

### Basic Injection

```cmd
ProcDllExec.exe .\Dll.dll notepad.exe
```

**Output:**
```
[i] Searching For Process Id Of "notepad.exe" ... [+] DONE
[i] Found Target Process Pid: 7516
[i] pAddress Allocated At : 0x000001A350F80000 Of Size : 18
[#] Press <Enter> To Write ...
[i] Successfully Written 18 Bytes
[#] Press <Enter> To Run ...
[i] Executing Payload ... [+] DONE !
[#] Press <Enter> To Quit ...
```

### Injection with Absolute Path

```cmd
ProcDllExec.exe "C:\Users\MALDEV01\Desktop\Remote-DLL-Injection\Dll\x64\Release\Dll.dll" notepad.exe
```

**Output:**
```
[i] Searching For Process Id Of "notepad.exe" ... [+] DONE
[i] Found Target Process Pid: 7516
[i] pAddress Allocated At : 0x000001A351CE0000 Of Size : 140
[#] Press <Enter> To Write ...
[i] Successfully Written 140 Bytes
[#] Press <Enter> To Run ...
[i] Executing Payload ... [+] DONE !
[#] Press <Enter> To Quit ...
```

> **Note:** The allocated size matches the length of the DLL path string (including null terminator). For a short relative path like `.\Dll.dll`, the size is **18 bytes**. For a long absolute path, the size increases accordingly (e.g., **140 bytes**).

---

## Step-by-Step Execution Flow

### Step 1: Process Enumeration

The tool searches for the target process by name using process enumeration APIs (`CreateToolhelp32Snapshot`, `Process32First`, `Process32Next`).

```
[i] Searching For Process Id Of "notepad.exe" ... [+] DONE
[i] Found Target Process Pid: 20932
```

If the process is not running, the tool reports:
```
[i] Searching For Process Id Of "notepad.exe" ... [!] Process is Not Found
```

### Step 2: Memory Allocation

Once the target PID is found, the tool opens the process and allocates a memory region using `VirtualAllocEx`.

```
[i] pAddress Allocated At : 0x000002B6AD180000 Of Size : 104
```

In a debugger (e.g., x64dbg), you can observe the allocated memory region initialized with zeros before the write operation:

![Memory Allocation in Debugger](image2.png)

### Step 3: Write DLL Path

After pressing Enter, the tool writes the DLL path into the allocated memory using `WriteProcessMemory`.

```
[#] Press <Enter> To Write ...
[i] Successfully Written 104 Bytes
```

### Step 4: Execute Remote Thread

After pressing Enter again, the tool creates a remote thread in the target process. The thread starts at `kernel32.dll!LoadLibraryW` with the DLL path as its parameter.

```
[#] Press <Enter> To Run ...
[i] Executing Payload ... [+] DONE !
```

In Process Hacker or a debugger, you can observe a new thread spawned inside the target process:

![New Thread in Target Process](image4.png)

The new thread's start address points to `kernel32.dll!LoadLibraryW`, confirming the injection mechanism.

### Step 5: Verify DLL Loaded

After successful injection, the DLL appears in the target process's loaded modules list (visible in Process Hacker under the **Modules** tab):

![DLL Loaded in Notepad](image3.png)

| Property | Value |
|----------|-------|
| **Name** | `Dll.dll` |
| **Base Address** | `0x7ffed4b00000` |
| **Size** | 148 kB |
| **Path** | `C:\Users\...\Dll.dll` |

---

## Process Verification

You can verify the injection by observing both the injector and the target process running simultaneously:

![Process List](image1.png)

| Process | PID | Memory |
|---------|-----|--------|
| `Notepad.exe` | 20932 | 31.18 MB |
| `RemoteDllInjection.exe` | 15472 | 572 kB |

---

## File Structure

After compilation, the following files are generated:

```
Directory: C:\Users\MALDEV01\Desktop\Remote-DLL-Injection\Dll\x64\Release

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----          8/8/2026   8:57 AM          10752 Dll.dll
-a----          8/8/2026   8:57 AM         454656 Dll.pdb
```

| File | Description |
|------|-------------|
| `Dll.dll` | The compiled payload DLL (10,752 bytes) |
| `Dll.pdb` | Debug symbols (454,656 bytes) |

---

## Key APIs Used

| API | Purpose |
|-----|---------|
| `CreateToolhelp32Snapshot` | Enumerate running processes |
| `Process32First` / `Process32Next` | Iterate process list |
| `OpenProcess` | Obtain handle to target process |
| `VirtualAllocEx` | Allocate memory in remote process |
| `WriteProcessMemory` | Write DLL path into remote memory |
| `GetModuleHandleA` / `GetProcAddress` | Resolve `LoadLibraryW` address |
| `CreateRemoteThread` | Execute `LoadLibraryW` in remote process |
| `WaitForSingleObject` | Wait for remote thread to complete |
| `VirtualFreeEx` | Free allocated remote memory |
| `CloseHandle` | Clean up handles |

---

## Detection & Defense

Remote DLL injection is a well-known technique and is heavily monitored by modern EDR solutions. Common detection methods include:

- **Cross-process activity**: `CreateRemoteThread` into another process
- **Memory allocation anomalies**: `VirtualAllocEx` followed by `WriteProcessMemory` in a remote process
- **Module load events**: Unexpected DLL loads in processes like `notepad.exe`
- **Thread start address anomalies**: Threads starting at `LoadLibraryW` instead of normal module entry points
- **Parent-child process relationships**: Suspicious injectors spawning or targeting benign processes

### MITRE ATT&CK Mapping

| Technique | ID |
|-----------|-----|
| Process Injection: Dynamic-link Library Injection | **T1055.001** |

---

## Important Notes

- **Architecture Match**: The injector and target process must match in architecture (x64 injector → x64 target). Injecting a 64-bit DLL into a 32-bit process (or vice versa) will fail.
- **Privileges**: The injector must have sufficient privileges to open the target process. Some protected processes (e.g., `csrss.exe`, `services.exe`, EDR agents) cannot be opened with `PROCESS_ALL_ACCESS`.
- **Path Requirements**: The DLL path must be accessible from the target process's context. Using absolute paths is recommended to avoid working directory mismatches.
- **Error Handling**: If the target process exits or the DLL fails to load, `LoadLibraryW` returns `NULL` and the remote thread exits with an error code.

---

## Credits

- **Concept:** Classic Windows Process Injection Technique
- **Tool:** ProcDllExec / RemoteDllInjection
- **Educational Resource:** Maldev Academy

---

*This documentation is for educational and authorized red team research purposes only. Always ensure you have explicit permission before testing on any system you do not own.*
