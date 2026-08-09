That Project is Usual Thread-Hijacking - 

https://drive.google.com/file/d/1N8f0yhT0kt7AHPAytPoQuQ6lq3_R91Rx/view?usp=sharing
`Password: 123456`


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
  v
SetThreadContext (RIP = shellcode address)
  v
ResumeThread --> shellcode executes
  v
WaitForSingleObject (INFINITE)
