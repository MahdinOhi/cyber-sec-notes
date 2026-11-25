---
title: Windows NT Architecture
aliases:
  - Windows NT Design
  - NT Kernel Architecture
tags:
  - operating-system-security
  - windows-security
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows NT Architecture

> [!info]+ Key idea
> Windows NT is a layered, object-based operating system that separates privileged kernel-mode components from user-mode processes, and routes every resource access through one shared security reference monitor.

## 1. Fundamentals

Windows NT is the family name of the operating system line that began with Windows NT 3.1 in 1993 and continues today as Windows 11 and Windows Server. The letters NT originally stood for "New Technology", but the name now simply identifies the modern Windows kernel design. Understanding this architecture is a prerequisite for every security topic in this chapter, because access checks, authentication and hardening all execute inside structures described here.

The design rests on a small set of ideas. First, the operating system keeps two privilege levels separate. User-mode applications run with restricted access to the processor and memory. Kernel-mode components run with full hardware access. Second, the system represents resources such as files, processes and devices as objects. A common manager creates and tracks these objects. Third, a single security component checks every attempt to touch an object. This component is the Security Reference Monitor (SRM), described in detail in [[Security-Reference-Monitor]]. Fourth, user programs do not call kernel code directly. They call documented libraries that transition into kernel mode through a controlled gate.

A process (an instance of a running program) in Windows contains one or more threads (units of execution scheduled by the kernel). Each process owns a private virtual address space (a range of memory addresses that maps to physical memory through page tables). The kernel and its drivers share one system address space. This separation protects one process from another and protects the kernel from user code.

The word "executive" appears often. The Windows Executive is a collection of kernel-mode components that provide core operating system services: the Object Manager, I/O Manager, Memory Manager, Process Manager, Security Reference Monitor and others. They are described in [[Executive-Subsystem]]. Above the Executive sit environment subsystems, which present familiar programming interfaces to applications.

> [!note]+ Terminology note
> The kernel and the Executive are different things. The kernel handles thread scheduling and processor-level primitives. The Executive provides the broad services that user programs eventually call. Together they form the heart of kernel mode.

## 2. Technical Internals

The architecture can be drawn as stacked layers. User-mode code sits at the top. A narrow transition layer connects it to kernel mode. Kernel-mode services sit below that, and hardware sits at the bottom.

```mermaid
flowchart TD
    A["User applications and services"] --> B["Environment subsystems Win32 and others"]
    B --> C["Native API and system call gate"]
    C --> D["Executive services"]
    D --> E["Object Manager"]
    D --> F["Security Reference Monitor"]
    D --> G["I/O Manager"]
    D --> H["Memory Manager"]
    D --> I["Process Manager"]
    E --> J["Windows kernel"]
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K["Hardware abstraction layer"]
    K --> L["Physical hardware"]
```

This diagram shows the main path. A user application calls a Win32 function such as CreateFile. The Win32 client library converts that call into a Native API call in ntdll.dll. The Native API triggers a controlled transition into kernel mode. Inside kernel mode the Executive services run. The Object Manager locates the target object, and the Security Reference Monitor decides whether the caller may use it. The kernel and hardware abstraction layer carry out processor-level work and talk to physical hardware.

The hardware abstraction layer, often shortened to HAL, is a thin software layer that hides hardware differences from the kernel. It lets the same kernel binary run on different processor families and chipsets. From a security viewpoint the HAL matters because it is part of trusted kernel code and because boot integrity mechanisms ultimately protect everything above it.

Environment subsystems are user-mode servers that expose an application programming interface. Win32 is the dominant subsystem. Other subsystems existed historically, such as POSIX and OS/2, but modern Windows keeps them only in limited form. Each subsystem receives requests from applications and forwards them to the Executive. The Win32 subsystem includes the window manager and graphics device interface, which is why a failure in that process affects the desktop.

The transition between modes uses a processor instruction designed for this purpose. On x86-64 processors the syscall instruction moves execution from user mode to kernel mode and transfers control to a system call dispatcher. On return, the sysret instruction restores user-mode state. The kernel validates every argument supplied by user code, because user memory cannot be trusted. This validation is a major source of security bugs and is discussed in [[Windows-System-Calls]].

Kernel mode is a single shared address space. A bug in any driver can corrupt kernel memory belonging to another driver or to the kernel itself. This is why [[Driver-Signing]] and driver isolation matter so much. It is also why a kernel-mode exploit usually yields complete system control.

## 3. Security Analysis

The layered design gives Windows several security strengths, and also creates specific risks.

The main strength is complete mediation at the object level. Because the Object Manager and Security Reference Monitor sit beneath all Executive services, an access check happens no matter which API the caller used. An attacker cannot bypass the check by choosing an unusual code path, as long as the path still goes through an object. This property is called complete mediation and is explored further in [[Windows-Access-Check-Flow]].

A second strength is the stable security boundary between user mode and kernel mode. User code cannot read kernel memory directly, cannot execute kernel instructions with ring 0 privilege, and cannot install a system call hook. To cross the boundary it must use the official gate, where parameters are validated.

The largest structural risk is the size and privilege of kernel mode. Device drivers from third parties run with full kernel privilege. A vulnerable driver can be loaded by an administrator and then exploited by a standard user to gain kernel code execution. This class of attack, often called bring your own vulnerable driver, has become common. Defences include driver signature enforcement, Hypervisor-Protected Code Integrity and the vulnerable driver blocklist, all discussed in [[Driver-Signing]] and [[Credential-Guard]].

A second risk is that environment subsystems and built-in services are powerful user-mode processes. If a service runs with high privilege and exposes a network interface, a flaw in that service gives an attacker the service's privilege. The principle of least privilege is applied through per-service access tokens and integrity levels, described in [[Windows-Access-Tokens-Sec]] and [[Windows-Integrity-Levels-Sec]].

A third risk is that compatible interfaces persist for decades. Legacy protocols such as NTLM remain enabled for compatibility. Attackers exploit that compatibility for credential theft and relay attacks. See [[NTLM]] for the mechanism.

> [!warning]+ Trust boundary
> Kernel mode is a single trust domain. There is no isolation between the kernel and its drivers. Treat every driver installation as a permanent expansion of the trusted computing base.

## 4. Practical Implementation

An analyst can observe parts of this architecture with built-in PowerShell commands. All commands below are read-only and safe to run on a lab virtual machine.

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, OsVersion, OsBuildNumber
```

Get-ComputerInfo returns a broad object of system information. The pipeline operator passes that object to Select-Object, which keeps only three named properties. WindowsProductName shows the edition, OsVersion shows the version string and OsBuildNumber shows the current build. Expected output is a small table with one row. This command helps confirm which architecture-era features to expect, because exploit protections differ by build.

```powershell
$PSVersionTable.PSVersion
```

The automatic variable PSVersionTable holds a hash table of PowerShell runtime details. Reading its PSVersion key shows the engine version. No parameters are used. This matters because some cmdlets used later in the chapter require PowerShell 5.1 or 7.

```powershell
Get-Service | Where-Object { $_.Status -eq 'Running' } | Select-Object -First 20 Name, DisplayName
```

Get-Service lists service objects. Where-Object filters them using the current pipeline item, represented by the automatic variable dollar underscore, so that only running services remain. Select-Object limits the result to 20 items and prints two columns. This gives a quick view of the user-mode services that hold privilege on the host.

```powershell
[System.Environment]::Is64BitOperatingSystem
```

This reads a static .NET property that reports whether the operating system is 64-bit. It is read-only. A 64-bit system uses different calling conventions and enforces different driver rules than a 32-bit system.

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber, OSArchitecture
```

Get-CimInstance reads a Windows Management Instrumentation class. Win32_OperatingSystem exposes operating system facts. Select-Object narrows the output. Windows Management Instrumentation is itself a user-mode service, so this command demonstrates how a normal application obtains kernel-derived information through a managed interface rather than by direct hardware access.

> [!important]+ Safe use
> Every command in this section only reads state. Do not change services, drivers or boot configuration while studying architecture. Keep changes inside a disposable virtual machine with a snapshot taken first.

## 5. Advanced Topics

The executive design has evolved without replacing its core. Modern Windows adds a virtualization-based security layer that places selected kernel components inside an isolated region protected by the hypervisor. Credential Guard uses this region to hold authentication secrets, described in [[Credential-Guard]]. Hypervisor-Protected Code Integrity uses it to validate kernel code at runtime, which is covered in [[Driver-Signing]].

Another evolution is the separation of the kernel from the hardware through the hardware abstraction layer and, increasingly, through virtualization. On modern systems the boot chain starts in UEFI firmware, passes through the Windows Boot Manager and the Windows loader, and finally loads the kernel and the HAL. Secure Boot validates signatures along that chain; see [[Secure-Boot-Windows-OS]] and [[Trusted-Boot-Windows]].

Researchers study the same architecture to find weakness. Kernel fuzzing targets system call handlers because they parse untrusted user input. Driver analysis looks for unsafe IoControl handlers that accept user buffers. Memory-corruption defences such as Kernel Address Space Layout Randomization and Supervisor Mode Execution Prevention raise the cost of exploitation; these are introduced in [[DEP-ASLR-Windows]]. None of these defences removes the need for correct parameter validation.

The architecture also explains why endpoint monitoring focuses on certain events. Process creation, token adjustment, driver load and authentication all pass through well-defined kernel components, so each produces an audit record. [[Windows-Event-Logs-OS]] and [[Sysmon-OS]] describe how to collect those records.

## 6. Evolution and Comparison

The first NT release targeted workstations and servers, not the consumer market. Its design borrowed from earlier research systems and from Digital Equipment Corporation's VMS. Dave Cutler led the team that built it. The original goal was a portable, secure, multiuser system with hardware protection built in from the start. That origin explains why Windows has concepts such as access tokens and security descriptors that have no close equivalent in early consumer operating systems.

Over time Microsoft added features without removing the original structure. Windows 2000 introduced Active Directory and Kerberos as the default domain authentication protocol. Windows XP added Fast User Switching and a redesigned firewall. Windows Vista introduced User Account Control, mandatory integrity levels and Address Space Layout Randomization. Windows 8 introduced Secure Boot on certified hardware. Windows 10 and 11 added virtualization-based security, Credential Guard and Control-Flow Guard. Each addition fits inside the same layered model: a new user-mode service, a new Executive component, or a new check inside the Security Reference Monitor.

Comparing Windows with Unix-like systems helps students from a Linux background. Linux represents most resources as files and uses a single user identifier and group identifier per process. Windows represents resources as typed objects and attaches a security descriptor to each object. Linux performs access checks by comparing mode bits or POSIX access control lists against process credentials. Windows performs checks by comparing entries in a discretionary access control list against the security identifier and group list in an access token. Linux has the root account with broad privilege. Windows splits administrative power across several privileges and grants it through token groups such as Administrators, then filters it with User Account Control. Both systems use a reference monitor concept, but Windows implements it as a specific Executive component rather than as a set of hooks distributed through the kernel.

Another difference is the handling of graphical interfaces. In Linux the display server is a separate user-space program and is not part of the kernel. In Windows the window manager and graphics subsystem are integral parts of the Win32 subsystem. This tight coupling improves responsiveness but enlarges the amount of privileged code that touches user input, which historically produced many privilege-escalation bugs.

For the security analyst these differences matter when choosing tools. Windows exposes most security state through Windows Management Instrumentation, through registry keys and through the event log. Linux exposes it through the proc file system, system calls and text configuration files. This chapter uses PowerShell because it reaches all three Windows sources consistently.

> [!tip]+ Study approach
> When you read a Windows security feature, first ask which layer implements it. If it is a user-mode service, expect service misconfiguration risks. If it is an Executive component, expect kernel-level impact. If it is a boot feature, expect firmware dependencies.

## Summary

Windows NT is a layered operating system. User-mode applications reach kernel services through the Native API and a controlled system call gate. The Executive supplies object, I/O, memory and process management. The Security Reference Monitor performs access checks on every object access. Kernel mode is fast but unisolated, so drivers and kernel bugs are high-impact security concerns. The rest of this chapter builds on these structures.

## Cross-Links

- [[Kernel-Mode-and-User-Mode-Windows]] explains the privilege split in detail.
- [[Executive-Subsystem]] lists the Executive components.
- [[Object-Manager]] and [[Security-Reference-Monitor]] cover the access-check path.
- Memory protections are also described in `06-Operating-System-Security/Memory-Protection/DEP-Windows.md`.

## References

- [Windows architecture overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/windows-architecture-overview) — Microsoft. 2026. Accessed 2026-11-25.
- [Windows internals](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Microsoft. 2026. Accessed 2026-11-25.
- [System calls and the Native API](https://learn.microsoft.com/en-us/windows/win32/api/) — Microsoft. 2026. Accessed 2026-11-25.
- [Hardware abstraction layer](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/hardware-abstraction-layer) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
