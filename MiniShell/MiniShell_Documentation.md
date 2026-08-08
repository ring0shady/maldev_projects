# MiniShell - Payload Encryption Tool

## Introduction

This is another Maldev Academy tool, similar to HellShell, which allows encryption of raw payloads. The tool only supports **RC4** and **AES**.

---

## Features

- Outputs the decryption function of the selected encryption type
- Outputs the encrypted bytes as a `.bin` file
- Randomly generated keys for the encryption algorithms

---

## Prerequisites

### Generate Raw Payload

Before using MiniShell, generate a raw payload with `msfvenom`:

```bash
msfvenom -p windows/x64/exec CMD=calc.exe -f raw -o calc.bin
```

> This creates a raw shellcode file (`calc.bin`) that will be encrypted by MiniShell.

---

## Usage

To use MiniShell, download the source code and compile it manually. Ensure the build option is set to **Release**.

```
                         ###########################################################
                         # MiniShell - Designed By MalDevAcademy @NUL0x4C | @mrd0x #
                         ###########################################################

[!] Usage: C:\Users\User\source\repos\MiniShell\x64\Debug\MiniShell.exe <Input Payload FileName> <Enc *Option*>  <Output FileName>
[i] Encryption Options Can Be :
        1.>>> "aes"     ::: Output The File As A Encrypted File Using AES-256 Algorithm With Random Key And IV
        2.>>> "rc4"     ::: Output The File As A Encrypted File Using Rc4 Algorithm With Random Key
```

---

## Examples

### RC4 Encryption

Encrypt `calc.bin` using RC4, save encrypted bytes to `encpayload.bin`, and print the decryption function to the console:

```cmd
.\MiniShell.exe .\calc.bin rc4 encpayload.bin
```

Encrypt `calc.bin` using RC4, save encrypted bytes to `encpayload.bin`, and redirect the decryption function to `rc4.c`:

```cmd
.\MiniShell.exe .\calc.bin rc4 encpayload.bin > rc4.c
```

### AES Encryption

Encrypt `calc.bin` using AES-256, save encrypted bytes to `calcenc.bin`, and print the decryption function to the console:

```cmd
.\MiniShell.exe .\calc.bin aes calcenc.bin
```

Encrypt `calc.bin` using AES-256, save encrypted bytes to `calcenc.bin`, and redirect the decryption function to `aes.c`:

```cmd
.\MiniShell.exe .\calc.bin aes calcenc.bin > aes.c
```

---

## Demo

The image below shows MiniShell being used to encrypt the `calc.bin` file with the encrypted bytes being written to `AesCalc.bin` and the decryption function being saved to `Aes.c`.

> **Note:** Replace this section with your actual demo screenshot or GIF.

```
[+] Input Payload      : calc.bin
[+] Encryption Type    : AES-256
[+] Encrypted Output   : AesCalc.bin
[+] AES Key            : 0x4A, 0x7F, 0x2B, 0x91, 0xD3, 0xE8, 0x5C, 0x0A, ...
[+] AES IV             : 0x12, 0x34, 0x56, 0x78, 0x9A, 0xBC, 0xDE, 0xF0, ...
[+] Decryption Function: Saved to Aes.c
```

---

## Supported Techniques Summary

| Technique | Type | Output |
|-----------|------|--------|
| `aes` | Encryption | AES-256 encrypted `.bin` file + Key/IV |
| `rc4` | Encryption | RC4 encrypted `.bin` file + Key |

---

## Credits

- **Tool:** MiniShell
- **Authors:** MalDevAcademy — [@NUL0x4C](https://twitter.com/NUL0x4C) | [@mrd0x](https://twitter.com/mrd0x)

---

*This documentation is for educational and authorized red team research purposes only.*
