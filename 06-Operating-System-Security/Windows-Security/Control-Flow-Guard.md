---
title: Control-Flow Guard
aliases:
  - Windows CFG
tags:
  - operating-system-security
  - windows-security
  - memory
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Control-Flow Guard

> [!info]+ Key idea
> Control-Flow Guard is a Windows exploit mitigation that records valid indirect call targets in a table and checks at run time that every indirect call lands on an approved address.

## 1. Fundamentals

A control-flow hijack attack changes the direction of execution. Instead of following the program's intended path, the attacker redirects a function pointer or return address to malicious code. DEP and ASLR make this harder but do not validate where execution goes.

Control-Flow Guard, shortened to CFG, adds that validation. At compile time the compiler records the addresses of valid indirect call targets. At run time, before an indirect call, the program checks that the target appears in the table. A call to an unapproved address terminates the process.

CFG mainly protects indirect calls through function pointers, such as virtual method calls and callbacks. It does not protect ordinary return addresses by default. Hardware-enforced stack protection adds a shadow stack for returns on compatible hardware.

CFG requires compiler and operating system support. A module built without CFG instrumentation cannot participate fully. The feature applies to 32-bit and 64-bit processes with different implementation details.

> [!note+] Key idea
> DEP says "do not execute data". ASLR says "do not know where code is". CFG says "do not call an address that was not marked as a valid target".

## 2. Technical Internals

During compilation, the compiler identifies every address that may legally be the target of an indirect call. It writes these into a table in the binary. The loader registers the table with the kernel when the module loads. The table is protected from modification.

At run time, an indirect call passes through a guard check. The check consults the table and verifies that the target address is listed. If it is present, execution continues. If it is absent, the process is terminated. This stops an attacker from redirecting a function pointer to injected code or to an arbitrary gadget.

The guard check is inserted by the compiler, so old binaries do not gain it automatically. Microsoft recompiled Windows components with CFG support. Third-party software must be rebuilt with a modern toolchain.

CFG has supplementary modes. Export suppression marks certain exports as invalid indirect call targets even though they are callable by name. This reduces the number of useful gadgets available to an attacker. Module-based CFG for loadable modules extends protection to dynamic libraries. Strict CFG performs additional validation in compatible processes.

Hardware-enforced stack protection uses the processor's shadow stack feature. The shadow stack records return addresses separately from the ordinary stack. On return, the processor checks that the two match. A buffer overflow that overwrites the ordinary return address cannot redirect execution. This requires hardware support such as Intel Control-flow Enforcement Technology.

```mermaid
flowchart TD
    A["Program prepares indirect call"] --> B["Guard check reads target address"]
    B --> C{"Target in valid call table"}
    C --> D["Process terminated"]
    C --> E["Call proceeds"]
    F["Attack overwrites function pointer"] --> B
    G["Return address overwritten"] --> H["Shadow stack check on compatible hardware"]
    H --> I["Mismatch terminates process"]
```

The diagram separates indirect calls from returns. CFG covers the first path, and shadow stacks cover the second.

## 3. Security Analysis

CFG blocks a large class of exploitation techniques that depend on corrupting function pointers. It is especially useful against attacks that reuse existing code because even a known gadget address is rejected if it is not a valid call target.

The main limitation is coverage. CFG does not validate every branch. It focuses on indirect calls inserted by the compiler. Modules without instrumentation leave gaps. Return addresses are not covered unless shadow stack support is active.

A second limitation is that some legitimate patterns require many valid targets. A large table gives an attacker more options. Export suppression reduces the table but can break compatible software.

A third limitation is that clever attackers can sometimes reuse a valid target in an unintended sequence. CFG checks where a call goes, not whether the sequence of calls makes sense. Full control-flow integrity would also validate the current state of the call stack.

> [!warning+] CFG is not complete control-flow integrity
> It validates indirect call targets but does not protect every return or enforce a full control-flow graph. Combine it with stack protection and ASLR.

## 4. Practical Implementation

These commands inspect CFG settings. They are read-only.

```powershell
Get-ProcessMitigation -System | Select-Object -ExpandProperty ControlFlowGuard
```

Get-ProcessMitigation reports mitigations. The System parameter requests defaults. Select-Object with ExpandProperty prints CFG settings. Output varies by Windows version. Read only.

```powershell
Get-ProcessMitigation -Name 'explorer.exe' | Select-Object -ExpandProperty ControlFlowGuard
```

The Name parameter selects a program. This shows whether CFG is enabled and whether strict mode is configured. Choose a program that exists in the lab.

```powershell
Get-Command Get-ProcessMitigation -Syntax
```

Get-Command prints syntax for Get-ProcessMitigation to confirm parameters before scripting.

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber
```

Get-CimInstance reads version facts. Select-Object prints edition and build. CFG behaviour depends on the build.

```powershell
[System.Environment]::Is64BitProcess
```

This static .NET property reports bitness. CFG implementation differs between 32-bit and 64-bit processes.

```powershell
Get-Process -Id $PID | Select-Object Id, ProcessName
```

Get-Process selects the current process. This provides context before reading mitigation data.

> [!important]+ No changes
> Do not change CFG settings during this exercise. Enabling strict mode for an incompatible program can terminate it. Use a disposable virtual machine for experiments.

## 5. Advanced Topics

Researchers have studied CFG bypasses. Some attacks target modules compiled without CFG. Others use valid call targets in unexpected order. Microsoft responds with export suppression, strict mode and hardware shadow stacks.

Hypervisor-Protected Code Integrity protects the CFG tables from modification by kernel malware. It validates code integrity from an isolated environment. This connects CFG to virtualization-based security described in [[Credential-Guard]] and [[Driver-Signing]].

Intel Control-flow Enforcement Technology and AMD shadow stack features provide hardware return protection. Windows support depends on processor, firmware and operating system version. Verify compatibility before relying on it.

For defenders, CFG coverage belongs in application assessment. Check whether critical binaries were built with CFG and whether strict mode is enabled. [[Exploit-Protection]] shows the management interface.

## 6. Guard Table Worked Example

A program contains a virtual method call. The compiler marks the target function as a valid indirect call target and records its address in a guard table embedded in the binary. When the loader maps the module, it registers the table with the kernel. The table is stored in memory that is protected from write access.

At run time the program loads an object pointer from memory and calls through it. The compiled code first executes a guard check. The check looks up the target address in the table. If the address is present, the indirect call proceeds. If a buffer overflow has replaced the function pointer with the address of injected code, the address will not be in the table and the process terminates.

This blocks a direct function-pointer overwrite. It also blocks many return-oriented programming chains when those chains enter through an indirect call to a gadget that is not a valid target. A gadget that happens to be a valid target can still be used, which is why export suppression reduces the number of listed targets.

CFG does not check a normal function return by default. A buffer overflow that overwrites a return address on the stack can still redirect execution at the end of a function. Hardware-enforced stack protection addresses this gap. The processor maintains a shadow stack containing copies of return addresses. On return it compares the ordinary stack value with the shadow value. A mismatch terminates the process.

Scope matters during assessment. A process that loads twenty modules is only as hardened as its weakest module. A DLL compiled without CFG support offers indirect call targets that are not guarded. Strict CFG can block loads of unsigned modules that do not participate, which improves protection but may break legacy plug-ins.

## 7. Verification and Troubleshooting

Read system defaults with Get-ProcessMitigation -System and expand the ControlFlowGuard property. Read a specific program with the Name parameter. Compare the two to see whether an exception exists.

When a program terminates unexpectedly after CFG is enabled, collect the event and identify the module involved. The most common cause is an unsigned plug-in compiled without CFG support. Decide whether to update the plug-in, apply strict mode carefully, or document a narrow exception.

> [!warning]+ Overrides are exceptions
> A per-program override that disables CFG removes a protection layer for that program. Record who approved it and review it when the software is updated.

## Summary

Control-Flow Guard validates indirect call targets against a compiler-generated table and terminates the process on an invalid target. It blocks many function-pointer hijack attacks but does not cover every branch. Hardware shadow stacks add return protection.

## Cross-Links

- [[DEP-ASLR-Windows]] provides complementary memory defences.
- [[Exploit-Protection]] configures CFG.
- [[Credential-Guard]] shares virtualization-based security.
- CFI theory: `06-Operating-System-Security/Memory-Protection/CFI.md`.

## References

- [Control Flow Guard](https://learn.microsoft.com/en-us/windows/win32/secauthz/control-flow-guard) — Microsoft. 2026. Accessed 2026-11-25.
- [Control Flow Guard for platform security](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/enable-control-flow-guard) — Microsoft. 2026. Accessed 2026-11-25.
- [Hardware-enforced stack protection](https://learn.microsoft.com/en-us/windows/security/threat-protection/overview-of-hardware-enforced-stack-protection) — Microsoft. 2026. Accessed 2026-11-25.
- [Get-ProcessMitigation](https://learn.microsoft.com/en-us/powershell/module/processmitigations/get-processmitigation) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
