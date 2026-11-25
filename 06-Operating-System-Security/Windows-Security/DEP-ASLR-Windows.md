---
title: DEP and ASLR on Windows
aliases:
  - Windows Data Execution Prevention
  - Windows Address Space Layout Randomization
tags:
  - operating-system-security
  - windows-security
  - memory
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# DEP and ASLR on Windows

> [!info]+ Key idea
> DEP marks data pages as non-executable and ASLR randomizes memory layouts, so a memory-corruption bug is harder to turn into reliable code execution.

## 1. Fundamentals

Data Execution Prevention, shortened to DEP, is a protection that prevents code from running on pages marked as data. It uses a hardware feature called NX on AMD processors and XD on Intel processors. The page-table entry for a data page carries a bit that the processor checks on every instruction fetch.

Address Space Layout Randomization, shortened to ASLR, places program code, libraries, heap and stack at randomized addresses. Without ASLR, an attacker who finds a bug knows exactly where useful instructions and data live. With ASLR, those addresses vary between runs and between machines.

These two protections address different steps of an exploit. DEP stops an attacker from placing shellcode on the stack and jumping to it. ASLR stops an attacker from reliably jumping to existing executable code at a known address. Together they make exploitation much harder.

Windows has supported DEP since XP SP2 and ASLR since Vista. Modern Windows applies them broadly. High-entropy ASLR on 64-bit systems gives a much larger set of possible addresses than the original implementation.

> [!note]+ Not a bug fix
> DEP and ASLR do not repair memory-corruption bugs. They make exploitation unreliable. Patch management remains the primary control.

## 2. Technical Internals

DEP operates through page protection bits. The Memory Manager marks stack and heap pages as non-executable. Executable image pages are marked as executable. If a program attempts to execute code on a non-executable page, the processor raises an access violation and the process terminates.

Windows distinguishes hardware-enforced DEP and software-enforced DEP. Hardware-enforced DEP uses the NX bit. Software-enforced DEP adds checks on structured exception handler records, which helps on processors without NX support. Modern systems use hardware enforcement.

DEP can be configured as opt-in, opt-out, always-on or always-off. Always-on applies to all processes. Program-specific settings can create exceptions for applications that require executable stacks.

ASLR is implemented when an image is mapped. The Memory Manager selects a base address from a randomized range. A relocation table in the executable allows the loader to adjust addresses that were compiled assuming a fixed base. Dynamic libraries receive randomized bases as well. Heap and stack allocations are also randomized.

High-entropy ASLR uses a wider range on 64-bit systems, which makes brute-force guessing impractical. It requires that all modules in a process support relocation. A single module compiled without ASLR support can reduce the overall entropy.

Certain exploit techniques target the limitations. Return-oriented programming reuses small sequences of existing executable code called gadgets. ASLR hides their addresses, but an information leak can reveal one address and allow the attacker to calculate the rest because module layout is fixed relative to its base. DEP does not stop ROP because the reused code resides on executable pages.

```mermaid
flowchart TD
    A["Program with memory bug"] --> B["Attacker writes payload to data page"]
    B --> C{"DEP enabled on page"}
    C --> D["Execution attempt raises access violation"]
    C --> E["Attacker reuses existing executable code"]
    E --> F{"ASLR randomizes addresses"}
    F --> G["Address guess likely wrong"]
    F --> H["Information leak reveals base address"]
    H --> I["ROP chain becomes reliable"]
```

The diagram shows the two defences and a common bypass path. An information leak is the key step that weakens ASLR.

## 3. Security Analysis

DEP and ASLR are foundational exploit mitigations. They block the simplest forms of code injection and raise the skill required for a successful exploit. Most modern exploits must include an information leak and a control-flow hijack technique.

The main weakness is information disclosure. A bug that leaks a pointer from a library or stack can reveal the randomized base. Once the base is known, the attacker can compute gadget addresses. Defences include removing pointer leaks and increasing entropy.

A second weakness is modules that opt out of ASLR. A DLL compiled without relocation support stays at a fixed address and can provide stable gadgets. Application inventory should identify such modules.

A third weakness is DEP configuration exceptions. An application that requires an executable stack creates a reliable target. Exceptions should be rare and documented.

> [!warning]+ ASLR needs no weak modules
> A single non-relocatable DLL can undermine address randomization for an entire process. Check loaded modules when assessing exploit resistance.

## 4. Practical Implementation

These commands inspect DEP and ASLR configuration. They are read-only.

```powershell
Get-ProcessMitigation -System | Select-Object -ExpandProperty DEP
```

Get-ProcessMitigation reports system mitigations. The System parameter requests defaults. Select-Object with ExpandProperty prints the DEP configuration. Read only.

```powershell
Get-ProcessMitigation -Name 'powershell.exe' | Select-Object -ExpandProperty ASLR
```

The Name parameter selects a program. This prints its ASLR settings and whether it uses forced relocation. Read only.

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber
```

Get-CimInstance reads version facts. Select-Object prints edition and build. DEP and ASLR behaviour varies by version, so record it.

```powershell
[System.Environment]::Is64BitProcess
```

This static .NET property reports process bitness. High-entropy ASLR applies to 64-bit processes.

```powershell
Get-Command Get-ProcessMitigation -Syntax
```

Get-Command prints syntax for Get-ProcessMitigation so you can confirm parameters before scripting.

```powershell
Get-Process -Id $PID | Select-Object Id, ProcessName
```

Get-Process selects the current process. Select-Object prints identity. This is a harmless context check before reading mitigation settings.

> [!important]+ No changes
> Do not change DEP or ASLR settings in this exercise. Use a disposable virtual machine if you need to test compatibility exceptions.

## 5. Advanced Topics

Control-Flow Guard complements DEP and ASLR by validating indirect call targets. It blocks return-oriented programming even when addresses are known. See [[Control-Flow-Guard]]. Hardware-enforced stack protection adds a shadow stack for return addresses.

Kernel Address Space Layout Randomization applies the same idea to the kernel and drivers. It randomizes where kernel binaries load at boot. Kernel pointer leaks remove its benefit. Supervisor Mode Execution Prevention blocks execution of user pages while in kernel mode.

Researchers measure exploit mitigation coverage. A process is considered hardened only when all loaded modules support ASLR, DEP is enabled, and control-flow protections are active. A single weak module can reduce the whole process to a lower security level.

## Summary

DEP prevents execution on data pages and ASLR randomizes memory locations. Together they make memory-corruption exploitation unreliable but do not fix bugs. Information leaks and non-relocatable modules are the main weaknesses, while CFG and shadow stacks add further layers.

## Cross-Links

- [[Memory-Manager-Windows]] implements page protections and randomization.
- [[Control-Flow-Guard]] adds indirect-call validation.
- [[Exploit-Protection]] configures these mitigations.
- Memory theory: `06-Operating-System-Security/Memory-Protection/NX-Bit.md`.

## References

- [Data Execution Prevention](https://learn.microsoft.com/en-us/windows/win32/memory/data-execution-prevention) — Microsoft. 2026. Accessed 2026-11-25.
- [Address Space Layout Randomization](https://learn.microsoft.com/en-us/security-portal/address-space-layout-randomization) — Microsoft. 2026. Accessed 2026-11-25.
- [Get-ProcessMitigation](https://learn.microsoft.com/en-us/powershell/module/processmitigations/get-processmitigation) — Microsoft. 2026. Accessed 2026-11-25.
- [Exploit protection settings](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/exploit-protection) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
