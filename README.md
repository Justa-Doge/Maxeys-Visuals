# Maxeys Visuals download analysis

> [!CAUTION]
> **Potentially unsafe executable.** This repository documents an incomplete static security analysis of an untrusted executable. Its safety has not been established, and malware detections have been reported. Do not run the executable or bypass antivirus warnings. This material is intended for security research only; executing it could put your device, accounts, and data at risk.

The endpoint returned a ZIP named MV 2.7.1 version-a6be0dc9d0dd480e.zip containing eurotrucks2.exe. Nothing has been executed. Findings are based on static inspection.

URL: https://maxeysvisuals.net/api/shaders/download

ZIP size 21,658,264 bytes
ZIP SHA-256 4e5f0e162678bf467d9e85a7ea886bbf00112594ae66cd55001f7e073232468a

EXE size 26,106,880 bytes
EXE SHA-256 7c0f41153323d6b8cceb8228d288710d7ab95c81fb27127a0f9b097c8d7930a0

The inner file is a PE32+ x86-64 Windows console executable with 10 sections. Entry point RVA 0x029112fd. Timestamp and checksum are zero. Several sections have blank or random-looking names. The largest code/data section has entropy around 7.68 bits per byte.

Imports include ShellExecuteW, GetKeyState, GetTickCount64, D3D11CreateDeviceAndSwapChain, D3DCompile, CreateDXGIFactory1, and C runtime functions. DLL names contain odd capitalization and path fragments. This suggests packing, obfuscation, or a custom loader, but does not establish malicious behavior.

Most readable strings were not recovered. No common packer marker strings UPX!, VMProtect, Themida, WinLicense, or ASPack were found. That does not rule out packing.

Assessment is incomplete. REA analysis and antivirus scanning have not completed. Treat the executable as untrusted and do not run it on a regular computer.

## REA static report (v7.1.0)

REA analyzed the exact executable hash above without executing it. Its full readable report is in [REA-report.md](REA-report.md), with a PDF and machine-readable summary/evidence alongside it.

REA recovered 117 functions and 11,684 instructions, but says 12,251,136 bytes (about 46.9% of the file) remain high-entropy and were not decrypted. Its report infers packing or encryption. It also flags rules for UPX packing, shell execution, process creation, and key logging. These are rule matches, not confirmed behaviors. The UPX match is especially uncertain because the earlier string check did not find the UPX marker.

The confirmed import table contains ShellExecuteW and GetKeyState. These APIs provide the ability to launch a program and inspect keyboard state, but imports alone do not show they are used maliciously. REA also generated vulnerability labels including gets and command execution attached to GetSystemTimeAsFileTime. Those labels do not match the actual import table and appear to be false positives. Treat the vulnerability section as unverified.

REA's readable strings and indicators are mostly random-looking fragments, not useful hostnames or file paths. Its static output does not identify the author or establish what the program does at runtime. No antivirus verdict is included.

## Additional REA scans

REA's `decrypt` command reported 7,380 candidate single-byte-decoded strings. They are mostly short random-looking fragments, often decoded with a one-byte key of `0x1`. A review of the output found no clear URLs, credentials, hostnames, or meaningful commands. These are heuristic candidates rather than confirmed hidden strings.

REA's `crypto` command found no recognized cryptographic constants. This does not rule out encryption or compression. The emulator-driven `unpack` command did not finish within several minutes and was stopped before it produced recovered regions.
