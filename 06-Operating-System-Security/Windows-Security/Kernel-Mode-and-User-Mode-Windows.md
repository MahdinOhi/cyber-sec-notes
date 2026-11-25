---
title: Kernel Mode and User Mode on Windows
aliases:
  - Windows Privilege Rings
  - Ring 0 and Ring 3 Windows
tags:
  - operating-system-security
  - windows-security
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Kernel Mode and User Mode on Windows

> [!info]+ Key idea
> Windows uses two processor privilege levels so that untrusted applications cannot touch kernel memory or hardware directly, and every crossing between them happens through a controlled system call gate.

## 1. Fundamentals

Modern processors provide privilege levels so that software can be separated by trust. On x86 processors these levels are called rings. Ring 0 is the most privileged and ring 3 is the least privileged. Windows uses only these two rings in normal operation. Kernel-mode code runs in ring 0. User-mode code runs in ring 3.

Kernel mode includes the Windows kernel, the Executive components, the hardware abstraction layer and all device drivers. Code in kernel mode can execute any processor instruction, read any physical memory and talk directly to hardware. User mode includes ordinary applications and most Windows services. Code in user mode can only access its own process address space and must ask the kernel to perform privileged actions.

The separation is enforced by the processor, not by software convention. When the processor is in ring 3, an instruction that writes to a control register or that accesses kernel page tables raises a fault. The kernel catches the fault and usually terminates the offending process. This hardware enforcement is what makes the boundary meaningful.

Each user process receives a private virtual address space. On a 64-bit Windows system the address space is far larger than physical memory, and the operating system maps only the parts a process needs. Half of that space is reserved for the process and half is reserved for the system. The system region is mapped into every process so that the transition into kernel mode does not require changing page tables. Access to that region from user mode is blocked by page protection bits.

Threads are the units the processor actually schedules. A process contains at least one thread. Every thread has a user-mode stack and a kernel-mode stack. When a thread enters kernel mode through a system call, the processor switches to the kernel stack of that same thread. This design keeps per-thread kernel state separate without creating a new process.

> [!note]+ Two stacks per thread
> A user-mode stack holds local variables for application functions. A kernel-mode stack holds local variables for kernel functions called on behalf of that thread. Both belong to the same thread, so an attacker who controls a user pointer cannot directly overwrite the kernel stack.

## 2. Technical Internals

The crossing from user mode to kernel mode is called a mode transition or a system call. The transition must be fast because applications call operating system services constantly. On x86-64 Windows the ntdll.dll library contains short stub functions. Each stub places a service number into a processor register, places arguments into the expected registers, and executes the syscall instruction. The syscall instruction switches the processor to ring 0 and jumps to a dispatcher routine inside the kernel.

The dispatcher uses the service number as an index into a table of system call handlers. Each handler validates every argument that came from user mode. Validation includes checking that pointer arguments refer to valid user-mode addresses, that buffer lengths are reasonable, and that the caller holds the required privilege. After validation the handler calls the appropriate Executive component. When the work is complete the kernel executes sysret, which returns the processor to ring 3 and restores the user-mode instruction pointer.

This design creates a strict rule: kernel code must never trust a pointer supplied by user code. A malicious program can pass an address that is unmapped, that belongs to another process, or that changes between validation and use. The last case is a time-of-check to time-of-use race. Kernel developers use special routines to probe user addresses and to copy buffers safely. Mistakes here are a common source of privilege-escalation vulnerabilities.

Kernel mode is a single shared address space. All drivers and the kernel itself see the same system region. There is no per-driver isolation. A driver that writes outside its own allocations can corrupt kernel structures belonging to another driver. This is the main reason driver quality has such a large security impact.

Drivers are loaded as kernel modules. A device driver typically attaches to a device stack managed by the I/O Manager. Some drivers, called filter drivers, sit above or below other drivers to observe or modify requests. Antivirus and endpoint detection products rely heavily on file-system minifilters and network filter drivers. Because these drivers run in kernel mode, a flaw in a security product can be more dangerous than a flaw in an ordinary application.

Windows adds several protections around the boundary. Kernel Address Space Layout Randomization randomizes where kernel binaries and drivers are loaded. Supervisor Mode Execution Prevention blocks execution of user-mode pages while the processor is in ring 0. Hypervisor-Protected Code Integrity uses virtualization to validate kernel code. These mechanisms are described in [[DEP-ASLR-Windows]] and [[Driver-Signing]].

```mermaid
flowchart TD
    A["Application calls Win32 function"] --> B["Win32 DLL translates to Native API"]
    B --> C["ntdll stub loads service number"]
    C --> D["syscall instruction switches to ring 0"]
    D --> E["Kernel dispatcher reads service number"]
    E --> F["Handler validates user arguments"]
    F --> G["Executive component performs work"]
    G --> H["sysret instruction returns to ring 3"]
    H --> I["Application receives result"]
```

The diagram shows one complete round trip. The key security step is argument validation inside ring 0. Everything to the left of that step is untrusted. Everything to the right runs with full privilege.

## 3. Security Analysis

The boundary gives strong protection against accidental and deliberate misuse of hardware. A process cannot disable the firewall by writing to a device register, cannot read another process's memory through a direct hardware path, and cannot install a keyboard hook in kernel mode. It must use documented interfaces that the kernel can audit and restrict.

The biggest weakness is not the boundary itself but the code on the privileged side. Kernel-mode code has no memory protection between modules. A buffer overflow in a third-party driver can overwrite a function pointer in another driver and gain arbitrary code execution in ring 0. Once in ring 0 an attacker can disable security agents, steal credentials from LSASS memory, and bypass User Account Control. This is why bring-your-own-vulnerable-driver techniques are popular in both red-team tooling and real malware.

A second weakness is the large number of entry points. Every system call handler, every driver IOCTL handler and every callback registered by a filter driver accepts input from less-trusted code. Attackers fuzz these interfaces to find parsing bugs. Defenders reduce exposure by removing unnecessary drivers, enabling driver blocklists and applying exploit protections.

A third issue is the cost of transitions. Each system call has overhead. Security products that hook many operations can slow the system noticeably. This creates tension between depth of monitoring and performance, and it explains why Microsoft moved many hooks from kernel patches to documented callback interfaces such as Event Tracing for Windows and filter registrations.

> [!warning]+ Privilege is absolute
> There is no partial trust inside kernel mode. A single vulnerable driver is equivalent to full system compromise. Remove drivers that are not needed and keep only signed, supported versions.

## 4. Practical Implementation

The following read-only commands show how to observe the two modes and the modules that live in each.

```powershell
Get-Process -Id $PID | Select-Object Id, ProcessName, Path
```

Get-Process returns process objects. The parameter Id selects the current PowerShell process through the automatic variable PID, which holds the current process identifier. Select-Object prints three properties. The output confirms that even the shell itself is a user-mode process with an executable path on disk.

```powershell
[System.Environment]::Is64BitProcess
```

This reads a static .NET property that reports whether the current process runs as 64-bit code. It takes no parameters. A 64-bit process uses the 64-bit system call path and a different address-space layout than a 32-bit process running under WOW64.

```powershell
Get-Process | Where-Object { $_.Path } | Select-Object -First 15 ProcessName, Id, Path
```

Get-Process lists all processes. Where-Object keeps only those whose Path property is populated, because protected and system processes may not expose a path. Select-Object limits output to 15 rows. This is a safe inventory step and does not change process state.

```powershell
Get-CimInstance Win32_SystemDriver | Where-Object { $_.State -eq 'Running' } | Select-Object Name, PathName, State
```

Get-CimInstance queries the Win32_SystemDriver class through Windows Management Instrumentation. Where-Object filters to drivers in the Running state. Select-Object prints the driver name, the path of its image file and its state. Each listed driver is kernel-mode code. Investigate unfamiliar drivers because each one expands the kernel trust domain.

```powershell
driverquery /FO LIST /V
```

The driverquery command lists installed drivers. The parameter FO LIST selects list formatting rather than a table. The parameter V requests verbose output, which adds fields such as link date and description. The output is long, so pipe it to Select-String when searching for a specific driver. This command is read-only.

```powershell
Get-Command Get-Process -Syntax
```

Get-Command inspects a cmdlet. The parameter Syntax prints only the parameter set signatures. This is a safe way to learn exactly which parameters a cmdlet accepts before using it in a script.

> [!important]+ Privileges and safety
> All commands above read state. Listing drivers does not load or unload them. Changing driver state requires administrative privilege and can crash the system, so it is out of scope for this note.

## 5. Advanced Topics

Virtualization-based security changes the simple two-ring picture. When enabled, the hypervisor creates a separate isolated region and runs a small secure kernel inside it. Certain secrets and code-integrity checks move into that region. The normal Windows kernel still runs in ring 0, but it no longer holds certain credentials directly. Credential Guard and Hypervisor-Protected Code Integrity depend on this design. See [[Credential-Guard]] for details.

Researchers use hardware features to strengthen the boundary further. Intel Control-flow Enforcement Technology adds a shadow stack that stores return addresses separately from the ordinary stack. Windows supports this for compatible processors and calls it hardware-enforced stack protection. It blocks return-oriented programming even when an attacker can write to the normal stack. This is covered in [[Control-Flow-Guard]].

Another active area is kernel control-flow integrity. Microsoft validates that indirect calls in kernel code target approved functions. Attackers respond by looking for weaknesses in the guard tables or by abusing signed drivers that expose generic read and write primitives. This arms race is a major topic in advanced Windows exploitation research.

For defenders, the practical consequence is that monitoring must include kernel-level events. Process creation alone does not reveal a driver that was loaded and then used to disable an agent. Driver load events, code-integrity events and hypervisor-protected code integrity events belong in a complete detection strategy. These event sources are described in [[Windows-Event-Logs-OS]] and [[Sysmon-OS]].

## Summary

Windows separates user mode and kernel mode using processor privilege rings. Applications cross the boundary through the syscall gate, where arguments are validated before privileged code uses them. Kernel mode is fast and powerful but has no internal isolation, so drivers dominate the kernel security risk. Modern defences add virtualization and control-flow checks around this foundation.

## Cross-Links

- [[Windows-NT-Architecture]] places the boundary in the full architecture.
- [[Windows-System-Calls]] examines the syscall dispatcher in detail.
- [[Executive-Subsystem]] lists the privileged services behind the gate.
- Related memory concepts appear in `06-Operating-System-Security/Memory-Protection/User-and-Supervisor-Permissions.md`.

## References

- [User and kernel modes](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/user-mode-and-kernel-mode) — Microsoft. 2026. Accessed 2026-11-25.
- [System call dispatch](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/system-calls) — Microsoft. 2026. Accessed 2026-11-25.
- [Kernel-mode code signing policy](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/kernel-mode-code-signing-policy) — Microsoft. 2026. Accessed 2026-11-25.
- [Virtualization-based security](https://learn.microsoft.com/en-us/windows/security/hardware-security/virtualization-based-security) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
