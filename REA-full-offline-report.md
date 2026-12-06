# Reverse Engineering Report: eurotrucks2.exe

_Portable Executable (PE) | 26,106,880 bytes (24.8 MiB) | SHA-256 7c0f41153323d6b8cceb8228d288710d7ab95c81fb27127a0f9b097c8d7930a0_

## Executive Summary

Observed: eurotrucks2.exe is a 64-bit Windows executable for X86_64, a Portable Executable (PE) file of 26,106,880 bytes (24.8 MiB).

- Derived: imports support Process execution.
- Inferred: the file is likely packed, compressed, or encrypted (packing score 14).
- Observed: missing mitigations: ASLR, Control Flow Guard, Forced integrity checks, Authenticode signature.
- Observed: 21 indicators extracted.
- Derived: recovered 117 functions (11,684 instructions).

Evidence labels: Observed facts are read directly from the file; Derived facts are computed deterministically from observed data; Inferred statements are interpretations that an analyst should confirm.

## What This Program Does

eurotrucks2.exe is a 64-bit X86_64 executable.

### Execution Lifecycle & Boot Sequence

Under Windows X86_64, the operating system loader maps executable image sections at 0x140000000 and transfers control to the process entry point at 0x1429112fd.

The C runtime startup routines initialize the process environment, register Structured Exception Handling (SEH) or TLS callbacks, initialize standard I/O, and transfer execution to the application entry.

### Variable Storage & Compiler Optimization

Variable Storage Analysis: Read-only constants and string literals reside in the `.rdata` section, initialized global variables are stored in the `.data` section, and uninitialized globals reside in `.bss` allocated in virtual memory.

Local function variables and call arguments are allocated dynamically within processor registers and thread stack frames.

### Binary Patching & Reverse Engineering Vectors

Binary Patching: Analysis revealed no direct immediate constants in the main execution loop.

## Call Graph

Recovered call graph: 117 functions and 439 internal call edges; entry `entry`; most-called `sub_14104df88` (18 callers), `sub_14104dfe4` (18 callers), `sub_14104dfab` (18 callers); 32 leaf function(s); recursive: sub_14104df88, sub_14104dfab, sub_14104dfd4, sub_14104dfe4, sub_14104dff1, sub_14104e064, sub_14104e09f, sub_141a3cebc, sub_141a3cec5, sub_141a3cefe, sub_141a3cf0b, sub_141a3cf10, sub_141e0cf22, sub_141ecf977.

## Identity and Fingerprints

| Property | Value |
| --- | --- |
| File name | eurotrucks2.exe |
| Size | 26,106,880 bytes (24.8 MiB) |
| Format | Portable Executable (PE) |
| Entropy (bits/byte) | 7.68 |
| MD5 | 4f56ea9f442baafb2b6874638d321b18 |
| SHA-1 | 6d207faf4035fdf7a66cd6921a7a9f715f28fdb5 |
| SHA-256 | 7c0f41153323d6b8cceb8228d288710d7ab95c81fb27127a0f9b097c8d7930a0 |
| Import hash (imphash) | e6eb871da6de16b2e3daced0e056a0dc |
| Image kind | Executable |
| Architecture | X86_64 |
| Address width | 64 bits |
| Entry point | 0x1429112fd |
| Image base | 0x140000000 |

### Build and Metadata Facts

| Fact | Value |
| --- | --- |
| Link timestamp | 1970-01-01 00:00:00 UTC (raw 0x00000000; implausible, likely a reproducible-build hash) |
| Subsystem | Windows console (3) |
| Linker version | 0.0 |

## Sections and Memory Layout

Observed: 10 sections (8 executable, 6 writable, 5 both). Inferred: writable code sections allow self-modifying or unpacked code.

| Name | Address | Virtual size | Raw size | Entropy | Access |
| --- | --- | --- | --- | --- | --- |
|  | 0x140001000 | 0x7f331 | 0x0 | -0.00 | RWX |
|  | 0x140081000 | 0x27508 | 0x0 | -0.00 | RWX |
|  | 0x1400a9000 | 0x2860 | 0x0 | -0.00 | RWX |
|  | 0x1400ac000 | 0x5844 | 0x0 | -0.00 | RWX |
| (x\|8n1L{ | 0x1400b2000 | 0x36f0 | 0x0 | -0.00 | R-X |
| o*kL},z7 | 0x1400b6000 | 0x304 | 0x0 | -0.00 | RWX |
| v&{\n5y` | 0x1400b7000 | 0xf89ab0 | 0x0 | -0.00 | R-X |
| y;jdu&I# | 0x141041000 | 0x1b8 | 0x200 | 1.66 | RW- |
| z`C5k]9z | 0x141042000 | 0x18e52d4 | 0x18e5400 | 7.68 | R-X |
| .rsrc | 0x142928000 | 0x1d5 | 0x200 | 4.73 | R-- |

## Security Mitigations

Observed: each verdict cites the header field or import that decides it.

| Mitigation | Status | Evidence |
| --- | --- | --- |
| ASLR | Missing | OptionalHeader.DllCharacteristics DYNAMIC_BASE |
| High-entropy ASLR | Enabled | OptionalHeader.DllCharacteristics HIGH_ENTROPY_VA |
| DEP / NX | Enabled | OptionalHeader.DllCharacteristics NX_COMPAT |
| Control Flow Guard | Missing | OptionalHeader.DllCharacteristics GUARD_CF |
| Forced integrity checks | Missing | OptionalHeader.DllCharacteristics FORCE_INTEGRITY |
| Authenticode signature | Missing | Certificate table |

## Capabilities

Derived: capabilities come from the APIs the program imports; an import shows ability, not proof of use.

| Capability | What it enables | Imported APIs |
| --- | --- | --- |
| Process execution | Launches other programs or shell commands | ShellExecuteW |

## Imports

Observed: 24 imported functions from 24 libraries.

| Library | Imported functions |
| --- | --- |
| ././VCrUNtiME140 | 1 |
| ././VcrunTiMe140_1 | 1 |
| ././d3D11 | 1 |
| ./.\AvRT | 1 |
| ./.\dXgI | 1 |
| ./iMM32 | 1 |
| ./pdH | 1 |
| ./sHeLL32 | 1 |
| .\./KErNel32 | 1 |
| .\./dWMapi | 1 |
| .\.\D3dCOmpIlER_47 | 1 |
| .\mSVCP140 | 1 |
| .\uSer32 | 1 |
| API-MS-wIn-crt-FiLeSySTEm-L1-1-0 | 1 |
| API-mS-WiN-Crt-COnVerT-L1-1-0 | 1 |
| APi-MS-wIn-crt-utilITy-L1-1-0 | 1 |
| APi-mS-win-crt-lOCAle-L1-1-0 | 1 |
| Api-Ms-Win-crT-timE-L1-1-0 | 1 |
| KERNEL32.dll | 1 |
| aPI-ms-wIN-CRt-RUnTime-l1-1-0 | 1 |
| aPi-MS-wIN-CRt-sTRing-l1-1-0 | 1 |
| apI-Ms-win-crT-mATh-l1-1-0 | 1 |
| apI-mS-wIN-Crt-STDio-l1-1-0 | 1 |
| api-MS-wIn-crt-hEaP-L1-1-0 | 1 |

### Import Table

| Library | Function | Slot |
| --- | --- | --- |
| .\./KErNel32 | GetTickCount64 | 0x141041000 |
| .\uSer32 | GetKeyState | 0x141041010 |
| ./sHeLL32 | ShellExecuteW | 0x141041020 |
| .\mSVCP140 | ?always_noconv@codecvt_base@std@@QEBA_NXZ | 0x141041030 |
| ././d3D11 | D3D11CreateDeviceAndSwapChain | 0x141041040 |
| .\.\D3dCOmpIlER_47 | D3DCompile | 0x141041050 |
| ./.\dXgI | CreateDXGIFactory1 | 0x141041060 |
| .\./dWMapi | DwmSetWindowAttribute | 0x141041070 |
| ./.\AvRT | AvSetMmThreadCharacteristicsW | 0x141041080 |
| ./pdH | PdhCollectQueryData | 0x141041090 |
| ./iMM32 | ImmSetCandidateWindow | 0x1410410a0 |
| ././VcrunTiMe140_1 | __CxxFrameHandler4 | 0x1410410b0 |
| ././VCrUNtiME140 | __current_exception_context | 0x1410410c0 |
| apI-mS-wIN-Crt-STDio-l1-1-0 | __p__commode | 0x1410410d0 |
| api-MS-wIn-crt-hEaP-L1-1-0 | malloc | 0x1410410e0 |
| aPi-MS-wIN-CRt-sTRing-l1-1-0 | towlower | 0x1410410f0 |
| Api-Ms-Win-crT-timE-L1-1-0 | _localtime64_s | 0x141041100 |
| aPI-ms-wIN-CRt-RUnTime-l1-1-0 | _initialize_onexit_table | 0x141041110 |
| API-MS-wIn-crt-FiLeSySTEm-L1-1-0 | _lock_file | 0x141041120 |
| API-mS-WiN-Crt-COnVerT-L1-1-0 | mbstowcs_s | 0x141041130 |
| APi-MS-wIn-crt-utilITy-L1-1-0 | qsort | 0x141041140 |
| APi-mS-win-crt-lOCAle-L1-1-0 | _configthreadlocale | 0x141041150 |
| apI-Ms-win-crT-mATh-l1-1-0 | pow | 0x141041160 |
| KERNEL32.dll | GetSystemTimeAsFileTime | 0x141041170 |

## Strings and Indicators

Observed: 50,000 printable strings (50000 ASCII, 0 UTF-16LE).

### Indicators

| Type | Value | File offset |
| --- | --- | --- |
| Windows path | H:\fA | 0x17db02 |
| Windows path | \\	L3 | 0x1ff591 |
| Windows path | \\%fB | 0x3bd70b |
| Windows path | \\pf3 | 0x47c1e9 |
| Windows path | \\ L3 | 0x7a300d |
| Windows path | \\P=O | 0xa5cbfb |
| Windows path | iRB:\U}B | 0xdfc64d |
| Windows path | \\\|b\ | 0xe15466 |
| Windows path | >k:\Q | 0xe33f07 |
| Windows path | %\hYS | 0xe4e5b7 |
| Windows path | xC:\3IYc | 0xe8357f |
| Windows path | %\pFd | 0xfea6f2 |
| Windows path | I:\M43 | 0x10f689a |
| Windows path | \\gxH2 | 0x1116264 |
| Windows path | 3y:\g | 0x11c0f34 |
| Windows path | \\>c@ | 0x1253429 |
| Windows path | cM:\H | 0x1330b2d |
| Windows path | 	6c:\ | 0x139bf1d |
| Windows path | /&6o:\c | 0x1401001 |
| Windows path | Rk:\Y | 0x141b501 |
| Email address | h@t.qX | 0x14c6830 |

## Code Analysis

Derived: 64-bit recursive descent recovered 117 functions and 11,684 instructions.

### Largest Functions

| Function | Address | Instructions | Callers | Callees | Imports used |
| --- | --- | --- | --- | --- | --- |
| sub_141a3ddc3 | 0x141a3ddc3 | 1375 | 0 | 0 |  |
| sub_141a3dfab | 0x141a3dfab | 1214 | 0 | 0 |  |
| sub_141a3f198 | 0x141a3f198 | 1207 | 0 | 0 |  |
| sub_14106d2d6 | 0x14106d2d6 | 420 | 6 | 21 |  |
| sub_14106d2e6 | 0x14106d2e6 | 416 | 1 | 20 |  |
| sub_141042000 | 0x141042000 | 390 | 0 | 8 |  |
| sub_141042005 | 0x141042005 | 389 | 1 | 7 |  |
| sub_141042031 | 0x141042031 | 376 | 2 | 6 |  |
| sub_141042060 | 0x141042060 | 363 | 3 | 5 |  |
| sub_14106d47b | 0x14106d47b | 315 | 2 | 19 |  |
| sub_14104dc91 | 0x14104dc91 | 294 | 3 | 17 |  |
| sub_141a3f214 | 0x141a3f214 | 246 | 0 | 0 |  |
| sub_14104de21 | 0x14104de21 | 171 | 4 | 14 |  |
| sub_14104ded5 | 0x14104ded5 | 130 | 5 | 13 |  |
| sub_1410799ff | 0x1410799ff | 118 | 5 | 2 |  |
| sub_141a3fa7f | 0x141a3fa7f | 117 | 0 | 12 |  |
| sub_14104e739 | 0x14104e739 | 113 | 7 | 6 |  |
| sub_14104e740 | 0x14104e740 | 111 | 1 | 5 |  |
| sub_14104df36 | 0x14104df36 | 108 | 6 | 12 |  |
| sub_14104e750 | 0x14104e750 | 108 | 2 | 4 |  |
| sub_14104e75d | 0x14104e75d | 106 | 3 | 3 |  |
| sub_14104df47 | 0x14104df47 | 105 | 7 | 11 |  |
| sub_141a3ce3d | 0x141a3ce3d | 104 | 0 | 12 |  |
| sub_14104e76e | 0x14104e76e | 102 | 4 | 2 |  |
| sub_141a3f702 | 0x141a3f702 | 102 | 0 | 0 |  |

## Key Functions

Inferred: functions are ranked by the capability-relevant APIs they call and the indicators they reference. Listings use Intel syntax with imports, functions, and strings resolved in comments.

### entry at 0x1429112fd

- Program entry point

````text
0x1429112fd  push 0xffffffffff2ad73d
0x142911302  push r11
0x142911304  mov r11, [rsp+8]
0x142911309  pushfq
0x14291130a  xor dword ptr [rsp+r11+0xd528d3], 0x3401faa5
0x142911316  call 0x0000000141a5afe3
0x14291131b  syscall
0x14291131d  call 0x0000000141aaaccf
0x142911322  mov dh, 0xb0
````

### Recovered Pseudo-C

````text
void entry(void) {
    // push 0FFFFFFFFFF2AD73Dh
    // push r11
    r11 = var_8;  // mov r11,[rsp+8]
    // pushfq
    *((rsp + (r11 + 0xd528d3))) = (*((rsp + (r11 + 0xd528d3))) ^ 0x3401faa5);  // xor dword ptr [rsp+r11+0D528D3h],3401FAA5h
    sub_141a5afe3(...);  // call 0000000141A5AFE3h
    // syscall
    sub_141aaaccf(...);  // call 0000000141AAACCFh
    0xd = 0xb0;  // mov dh,0B0h
}
````

## Function Analysis

Observed: the full instruction stream for every recovered function is written to re-<name>.asm. This section summarizes what each recovered function does in plain language, with its call relationships and embedded literal pools. Read the .asm artifact when you need the raw assembly.

### entry at 0x1429112fd (9 instructions)

`entry` is the reset handler: the first code that runs after boot. It delegates to sub_141a5afe3, sub_141aaaccf (2 callees).

Calls: sub_141a5afe3, sub_141aaaccf. Called by: none. Imports used: none.

## Vulnerabilities

Derived: dangerous API sinks reachable from recovered code. Confirm reachability and argument bounds before reporting.

| Severity | CWE | Title | Function | Address |
| --- | --- | --- | --- | --- |
| high | CWE-78 | process execution sink | ./sHeLL32 | 0x141041020 |
| low | CWE-190 | unchecked allocation size | api-MS-wIn-crt-hEaP-L1-1-0 | 0x1410410e0 |
| critical | CWE-242 | use of gets | KERNEL32.dll | 0x141041170 |
| high | CWE-78 | command execution sink | KERNEL32.dll | 0x141041170 |

## Packing and Obfuscation

Inferred: the target is likely packed, compressed, or encrypted (score 14; threshold 3).

- Whole-file entropy is 7.68 bits/byte, typical of packed data (weight 2)
- Executable section `z`C5k]9z` has entropy 7.68 bits/byte (weight 2)
- Section `` is writable and executable (weight 2)
- Section `` is writable and executable (weight 2)
- Section `` is writable and executable (weight 2)
- Section `` is writable and executable (weight 2)
- Section `o*kL},z7` is writable and executable (weight 2)

## Methodology and Limitations

- Identified the format from file signatures and fingerprinted the file with MD5, SHA-1, and SHA-256.
- Parsed PE, ELF, and Mach-O headers, sections, imports, exports, symbols, and build metadata.
- Measured Shannon entropy for the file and every section.
- Extracted ASCII and UTF-16LE strings and classified network, path, registry, and command indicators.
- Classified imported APIs into capability categories and evaluated security mitigations from header fields.
- Disassembled x86/x86-64 with iced-x86 and every other supported architecture through an embedded SLEIGH engine, by recursive descent.
- Ranked functions by the capabilities and indicators they touch and listed the most relevant ones.

### Limitations

- Analysis is static: the target is never executed, so run-time behavior is inferred, not observed.
- Imports show what a program can call, not what it does; dynamically resolved APIs are invisible to import analysis.
- Disassembly covers code reachable from the entry point, exports, and symbols; indirect-only code may be missed.
- A few architectures are parsed but not yet disassembled; for those, code analysis is omitted.

## Detected Capabilities

Derived: capabilities matched from the embedded rule pack against imports, strings, and recovered instructions.

| Capability | Namespace | Scope | ATT&CK / MBC |
| --- | --- | --- | --- |
| packed with UPX | anti-analysis/packer/upx | file | Anti-Static Analysis::Software Packing [B0001] |
| execute shell command | c2/shell | file | Execution::Command and Scripting Interpreter [T1059]; Process::Create Process [C0017] |
| create process | host-interaction/process/create | file | Execution::Command and Scripting Interpreter [T1059]; Process::Create Process [C0017] |
| log keystrokes | collection/keylogging | file | Collection::Input Capture::Keylogging [T1056.001]; Collection::Keylogging [F0002.001] |
| MZ header | executable/pe | file | none |

## Go Binary

Go binary (): package , 0 dependencies.

## Coverage & Limitations

Coverage: eurotrucks2.exe parsed as Portable Executable (PE); 117 functions and 11684 instructions recovered across 50000 strings. Limitations: 12251136 bytes of high-entropy (encrypted or compressed) regions were not decrypted. An audit-grade evidence bundle (`re-<name>.evidence.json`) lists every finding with a stable content-addressed ID and can be checked offline with `rea verify`.

## Provenance

Recovered build provenance: 24 component(s): .\./KErNel32, .\uSer32, ./sHeLL32, .\mSVCP140, ././d3D11, .\.\D3dCOmpIlER_47, ./.\dXgI, .\./dWMapi, ./.\AvRT, ./pdH, ./iMM32, ././VcrunTiMe140_1, ././VCrUNtiME140, apI-mS-wIN-Crt-STDio-l1-1-0, api-MS-wIn-crt-hEaP-L1-1-0, aPi-MS-wIN-CRt-sTRing-l1-1-0, Api-Ms-Win-crT-timE-L1-1-0, aPI-ms-wIN-CRt-RUnTime-l1-1-0, API-MS-wIn-crt-FiLeSySTEm-L1-1-0, API-mS-WiN-Crt-COnVerT-L1-1-0, APi-MS-wIn-crt-utilITy-L1-1-0, APi-mS-win-crt-lOCAle-L1-1-0, apI-Ms-win-crT-mATh-l1-1-0, KERNEL32.dll.

