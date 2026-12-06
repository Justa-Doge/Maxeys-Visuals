# Maxeys Visuals download analysis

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
