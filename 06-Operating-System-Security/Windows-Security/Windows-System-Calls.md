---
title: Windows System Calls
aliases:
  - Windows Syscalls
  - Native System Services
tags:
  - operating-system-security
  - windows-security
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows System Calls

> [!info]+ Key idea
> Windows system calls are the controlled entry points from user mode into kernel mode, implemented by small stubs in ntdll.dll and a kernel dispatcher that validates every argument before privileged code uses it.

## 1. Fundamentals

A system call is the mechanism by which a user-mode program requests a kernel service. Applications do not read disks, create processes or open files by issuing privileged instructions themselves. They call a library function, which eventually becomes a system call.

On Windows the library that contains the final user-mode stub is ntdll.dll. A stub is a tiny piece of code that places a service number and arguments into the positions required by the processor, executes a transition instruction, and then returns the result. The names of these stubs begin with Nt or Zw, such as NtCreateFile and NtQueryInformationProcess.

The kernel side maintains a table of system service routines. The dispatcher uses the service number as an index into that table. Each routine belongs to an Executive component. For example, NtCreateFile reaches the I/O Manager and Object Manager, while NtCreateProcessEx reaches the Process Manager.

System calls are not documented as stable application programming interfaces. Microsoft documents Win32 functions instead. A program that calls ntdll directly depends on internal behaviour that can change between Windows builds. This matters for security tools, some of which use Native API calls deliberately to obtain information that Win32 does not expose.

> [!note]+ Nt and Zw prefixes
> In user-mode ntdll the Nt and Zw stubs are effectively identical. In kernel mode the two prefixes differ in how they set the previous mode field of the current thread. This note discusses the user-mode path.

## 2. Technical Internals

The transition on x86-64 Windows uses the syscall instruction. Before executing it, the stub places the service number in a register and puts arguments in registers following the platform calling convention. When more arguments are needed than registers allow, the stub passes a pointer to a structure on the user stack.

The syscall instruction switches the processor to ring 0, saves the user instruction pointer, and transfers control to a common dispatch routine. That routine saves the volatile registers, builds a trap frame and reads the service number. It then calls the corresponding handler. After the handler returns, the dispatcher restores state and executes sysret to return to ring 3.

Argument validation is the critical security step. A handler assumes that every pointer came from an untrusted process. It uses probe routines to check that an address lies in the user-mode range and that the memory is accessible. It copies buffers into kernel memory with protected routines rather than reading user memory directly. It validates lengths, handles and option flags. Failure to do any of these can produce a vulnerability.

The previous mode field matters. Kernel code can call the same system service handlers as user code, but the handler treats pointers differently depending on whether the caller was kernel mode or user mode. When the previous mode is user, pointers are probed. When it is kernel, they are trusted. This is the practical meaning of the Nt and Zw distinction inside kernel mode.

System calls can be traced. Event Tracing for Windows provides providers that record system call activity with low overhead. Security products also use kernel callbacks and, in some cases, inline hooks on ntdll stubs. Hooking user-mode stubs is fragile because a program can load a fresh copy of ntdll or call the syscall instruction directly. Attackers use direct system-call techniques to evade user-mode hooks.

```mermaid
flowchart TD
    A["Win32 function called"] --> B["ntdll stub prepared arguments"]
    B --> C["syscall instruction enters ring 0"]
    C --> D["Dispatcher reads service number"]
    D --> E["Handler probes user pointers"]
    E --> F{"Arguments valid"}
    F --> G["Return invalid parameter status"]
    F --> H["Executive component performs service"]
    H --> I["sysret returns to user mode"]
    I --> J["Stub returns status to caller"]
```

The validation step is shown explicitly. It is the point where a malformed request is rejected before it can reach privileged logic.

System service numbers are not fixed across builds. Microsoft assigns them during kernel compilation, and the order has changed over time. This is why a tool that hard-codes a number for one build may fail on another. Security research maps numbers to names using symbol files or by scanning the dispatch table in a lab.

On 32-bit processes running on a 64-bit system, a compatibility layer called WOW64 translates calls. It provides a separate ntdll.dll and converts 32-bit structures into their 64-bit equivalents. The extra translation layer creates additional behaviour that analysts must consider when inspecting a 32-bit process on a 64-bit host.

## 3. Security Analysis

System calls are the narrow waist of Windows. Every privileged action from user code passes through them, which makes them a natural place for enforcement and monitoring. The Security Reference Monitor check normally occurs inside the handler or in a component it calls. Because handlers validate arguments, many malformed inputs are rejected before they reach complex code.

The principal risk is bugs in argument validation. A handler that trusts a user pointer without probing it can read or write kernel memory. A handler that trusts a length field can overflow a buffer. A handler that uses a value twice after validating it once can suffer a time-of-check to time-of-use race. Such bugs are a primary source of local privilege-escalation vulnerabilities.

A second risk is direct system call usage by attackers. By issuing the syscall instruction themselves, attackers bypass user-mode hooks placed by security products. This does not bypass kernel enforcement, because handlers still check arguments and access rights. It only defeats user-mode instrumentation. Defenders therefore rely on kernel callbacks and event tracing instead of stub hooks.

A third risk is the sheer number of handlers. Windows exposes hundreds of system services. Each one is a potential parsing surface. Microsoft reduces exposure by restricting some services to particular token privileges and by fuzzing handlers internally.

> [!warning]+ Bypassing hooks is not escalation
> A direct system call avoids a user-mode hook. It does not grant extra rights. If the operation requires a privilege or an object access the token does not have, the kernel still denies it.

## 4. Practical Implementation

These commands observe system-call-related state without changing it.

```powershell
Get-Process -Id $PID | Select-Object Id, ProcessName, Modules
```

Get-Process selects the current process. Select-Object prints the Modules collection, which includes ntdll.dll. This confirms that every normal process loads the Native API library. The output may be long, so filter it in practice.

```powershell
(Get-Process -Id $PID).Modules | Where-Object { $_.ModuleName -eq 'ntdll.dll' } | Select-Object ModuleName, FileName
```

The parentheses evaluate the process object first. The Modules property lists loaded modules. Where-Object keeps ntdll.dll, and Select-Object prints its name and file path. This is a safe way to locate the stub library.

```powershell
Get-CimInstance Win32_Process | Select-Object -First 5 ProcessId, Name, CommandLine
```

Get-CimInstance queries process information through Windows Management Instrumentation. Select-Object limits output to five processes and prints identifiers, names and command lines. The information is gathered by the operating system through system services.

```powershell
Get-WinEvent -ListProvider '*Kernel*' | Select-Object -First 10 ProviderName
```

Get-WinEvent with ListProvider enumerates event providers whose names match the wildcard. Select-Object prints the first ten names. Kernel-related providers are sources of system-call and kernel telemetry. This command only enumerates metadata.

```powershell
Get-Command Get-WinEvent -Syntax
```

Get-Command prints the syntax of Get-WinEvent. This prepares for later log queries and confirms safe parameters such as FilterHashtable.

```powershell
[System.Environment]::Is64BitProcess
```

This static .NET property reports whether the current process is 64-bit. It matters because a 32-bit process uses the WOW64 translation path for system services.

> [!note]+ Lab tooling
> Dedicated utilities such as API Monitor or a debugger can trace calls into ntdll. This chapter references them as path text at `06-Operating-System-Security/Practical-Labs/Windows-Security/` and does not reproduce a full tool manual.

## 5. Advanced Topics

Security researchers map system service tables to detect changes. A rootkit can replace a handler pointer to intercept a service. Comparing the live table with a trusted copy reveals the modification. Hypervisor-Protected Code Integrity makes such tampering much harder by validating kernel code from outside the normal kernel. See [[Driver-Signing]].

Another research area is syscall side channels. Timing differences in handlers can leak information about kernel state. Speculative execution flaws have also been demonstrated across the user-kernel boundary. Mitigations include serialization instructions and microcode updates, which administrators deploy through patch management.

System call fuzzing sends structured random inputs to handlers and watches for crashes. Because a crash in kernel mode is a system-wide event, fuzzing must run in a disposable virtual machine. Automated frameworks use snapshots to restore the machine after each crash.

For defenders, the most useful observation is that kernel-mediated events remain trustworthy even when user-mode hooks are bypassed. Process creation, image load, registry change and network connection events generated by kernel callbacks do not depend on ntdll integrity. This is the rationale behind modern endpoint telemetry described in [[Sysmon-OS]] and [[Windows-Event-Logs-OS]].

## Summary

Windows system calls are the controlled transition from user mode to kernel mode. ntdll stubs initiate the transition and the kernel dispatcher validates every argument before calling an Executive handler. Validation bugs are high-impact, while direct system calls defeat only user-mode hooks, not kernel enforcement.

## Cross-Links

- [[Kernel-Mode-and-User-Mode-Windows]] explains the privilege transition.
- [[Native-API-and-Win32]] maps libraries to these calls.
- [[Windows-Access-Check-Flow]] shows where access checks occur inside handlers.
- Memory-corruption background: `06-Operating-System-Security/Memory-Protection/Buffer-Overflow.md`.

## References

- [System services](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/system-services) — Microsoft. 2026. Accessed 2026-11-25.
- [ntdll.dll](https://learn.microsoft.com/en-us/windows/win32/api/) — Microsoft. 2026. Accessed 2026-11-25.
- [WOW64 implementation details](https://learn.microsoft.com/en-us/windows/win32/winprog64/wow64-implementation-details) — Microsoft. 2026. Accessed 2026-11-25.
- [Event Tracing for Windows](https://learn.microsoft.com/en-us/windows/win32/etw/event-tracing-portal) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
