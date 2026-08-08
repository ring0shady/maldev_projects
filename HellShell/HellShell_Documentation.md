# HellShell - Payload Encryption & Obfuscation Tool

## Introduction

At this point of the course, one should have a solid grasp of static evasion using encryption (XOR/RC4/AES) and obfuscation (IPv4/IPv6/MAC/UUID) techniques. Implementing one or more of the previously discussed evasion techniques in the malware can be time-consuming. One solution is to build a tool that takes in the payload and performs the encryption or obfuscation methods.

This module will demo a tool made by the Maldev Academy team that performs these tasks.

---

## Tool Features

The tool has the following features:

- Supports **IPv4/IPv6/MAC/UUID** Obfuscation
- Supports **XOR/RC4/AES** encryption
- Supports payload padding
- Provides the decryption function for the selected encryption/obfuscation technique
- Randomly generated encryption keys on every run

---

## Usage

To use HellShell, download the source code and compile it manually. Ensure the build option is set to **Release**.

```
                    ###########################################################
                    # HellShell - 
                    ###########################################################

[!] Usage: HellShell.exe <Input Payload FileName> <Enc/Obf *Option*>
[i] Options Can Be :
    1.>>> "mac"     ::: Output The Shellcode As A Array Of Mac Addresses  [FC-48-83-E4-F0-E8]
    2.>>> "ipv4"    ::: Output The Shellcode As A Array Of Ipv4 Addresses [252.72.131.228]
    3.>>> "ipv6"    ::: Output The Shellcode As A Array Of Ipv6 Addresses [FC48:83E4:F0E8:C000:0000:4151:4150:5251]
    4.>>> "uuid"    ::: Output The Shellcode As A Array Of UUid Strings   [FC4883E4-F0E8-C000-0000-415141505251]
    5.>>> "aes"     ::: Output The Shellcode As A Array Of Aes Encrypted Shellcode With Random Key And Iv
    6.>>> "rc4"     ::: Output The Shellcode As A Array Of Rc4 Encrypted Shellcode With Random Key
```

---

## Example Commands

Generate a raw payload using `msfvenom`:

```bash
msfvenom -p windows/x64/exec CMD=calc.exe -f raw -o calc.bin
```

### HellShell Commands

| Command | Description |
|---------|-------------|
| `HellShell.exe calc.bin aes` | Generates an AES encrypted payload and prints it to the console |
| `HellShell.exe calc.bin aes > AesPayload.c` | Generates an AES-encrypted payload and outputs it to `AesPayload.c` |
| `HellShell.exe calc.bin ipv6` | Generates an IPv6 obfuscated payload and prints it to the console |
| `HellShell.exe calc.bin rc4 > Rc4Payload.c` | Generates an RC4-encrypted payload and outputs it to `Rc4Payload.c` |
| `HellShell.exe calc.bin mac > MacPayload.c` | Generates a MAC-address obfuscated payload and outputs it to `MacPayload.c` |
| `HellShell.exe calc.bin uuid > UuidPayload.c` | Generates a UUID obfuscated payload and outputs it to `UuidPayload.c` |

---

## Demo

The image below shows HellShell being used to encrypt the payload using the RC4 encryption algorithm and outputting to a file.

> **Note:** Replace this section with your actual demo screenshot or GIF.

```
[+] Input Payload Size : 276 Bytes
[+] Output Size        : 276 Bytes
[+] RC4 Key            : 0x4A, 0x7F, 0x2B, 0x91, 0xD3, 0xE8, 0x5C, 0x0A
[+] Saved Output To    : Rc4Payload.c
```

---

## Supported Techniques Summary

| Technique | Type | Output Format |
|-----------|------|---------------|
| `mac` | Obfuscation | Array of MAC address strings |
| `ipv4` | Obfuscation | Array of IPv4 address strings |
| `ipv6` | Obfuscation | Array of IPv6 address strings |
| `uuid` | Obfuscation | Array of UUID strings |
| `aes` | Encryption | AES-encrypted byte array + Key/IV |
| `rc4` | Encryption | RC4-encrypted byte array + Key |
| `xor` | Encryption | XOR-encrypted byte array + Key |

## Take the output .c file and then compile it with visual studio then run it 
---

<img width="1858" height="1028" alt="image" src="https://github.com/user-attachments/assets/8a1dfc92-f2d4-402a-972f-412e438570b1" />
<img width="1884" height="899" alt="image" src="https://github.com/user-attachments/assets/cba05028-105a-44f5-9ba6-6c299f7663fa" />


