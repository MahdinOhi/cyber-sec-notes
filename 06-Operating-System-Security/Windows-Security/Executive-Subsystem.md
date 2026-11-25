---
title: Executive Subsystem
aliases:
  - Windows Executive
tags:
  - operating-system-security
  - windows-security
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Executive Subsystem

> [!info]+ Key idea
> The Windows Executive is the set of kernel-mode components that implement objects, files, memory, processes and security checks, and it is the layer where most Windows security policy is actually enforced.

## 1. Fundamentals

The Windows Executive is a collection of components that run in kernel mode above the kernel itself. The kernel handles low-level work such as thread scheduling and synchronization. The Executive handles the services that operating systems normally provide: creating files, allocating memory, starting processes, opening devices and checking permissions.

It helps to think of the Executive as a set of managers. Each manager owns a category of resource. The Object Manager owns named objects. The I/O Manager owns devices and file operations. The Memory Manager owns virtual memory. The Process Manager owns processes and threads. The Security Reference Monitor owns access checks. The Plug and Play Manager detects hardware changes. The Power Manager handles sleep and power state. The Configuration Manager owns the registry. The Cache Manager speeds up file access.

These managers are not separate processes. They are code and data inside the same kernel-mode address space. They call each other through internal interfaces. A file open request, for example, passes through the Object Manager, the Security Reference Monitor and the I/O Manager before it reaches a file-system driver.

The Executive sits under the environment subsystems. When a program calls a Win32 function, the call eventually reaches an Executive service. The Native API is the user-visible surface of that transition. Students who understand the Executive find Windows security behaviour much easier to predict, because the location of a policy decision determines where to inspect and where to configure it.

> [!note]+ Executive versus kernel
> The kernel provides primitives such as threads, interrupts and dispatcher objects. The Executive builds services on those primitives. Both run in ring 0, but they have different responsibilities.

## 2. Technical Internals

The main Executive components and their security roles are listed below.

- Object Manager. It creates, names and tracks objects, and returns handles to callers. It invokes the Security Reference Monitor whenever a caller opens an object. See [[Object-Manager]].
- Security Reference Monitor. It compares a token against a security descriptor and returns an allow or deny decision. It also generates audit records. See [[Security-Reference-Monitor]].
- I/O Manager. It translates file and device requests into I/O request packets and sends them through driver stacks. It performs access checks at file open time. See [[I-O-Manager]].
- Memory Manager. It maintains page tables, working sets and virtual address descriptors. It enforces page protections such as no-execute. See [[Memory-Manager-Windows]].
- Process Manager. It creates processes and threads, maintains process and thread objects, and manages their lifetimes. See [[Process-Manager-Windows]].
- Configuration Manager. It implements the registry and enforces registry key security descriptors.
- Plug and Play Manager. It enumerates hardware and coordinates driver installation.
- Power Manager. It coordinates system power states and device power transitions.
- Cache Manager. It caches file data in system memory to reduce disk access.

A useful mental model is that almost every resource in Windows is an object managed by the Object Manager and protected by a security descriptor. The registry, files, processes, threads, mutexes, events, sections and drivers are all objects. The type of object determines which manager implements its behaviour. The security check is the same for all of them.

The flow below shows a typical request reaching the Executive.

```mermaid
flowchart TD
    A["User program calls Native API"] --> B["System call dispatcher"]
    B --> C["Object Manager resolves name"]
    C --> D["Security Reference Monitor checks token"]
    D --> E{"Access granted"}
    E --> F["Denied status returned"]
    E --> G["I/O Manager builds request packet"]
    G --> H["Driver stack performs operation"]
    H --> I["Results returned to caller"]
```

The decision point labelled Access granted sits before any operation touches the resource. That ordering is what makes the design a reference monitor rather than a set of after-the-fact checks.

Executive components use a common internal structure for objects. Every object has a header with a type, a name, a reference count and a security descriptor pointer. The body contains type-specific data, such as a file object's device pointer or a process object's address-space pointer. Handles point to object bodies through a per-process handle table. This uniform structure lets the Security Reference Monitor apply one algorithm to every object type.

The Executive also provides synchronization primitives such as mutexes and semaphores, implemented as dispatcher objects. These matter for security because incorrect synchronization in kernel code can produce races that attackers exploit.

## 3. Security Analysis

The Executive design has a clear security advantage. Because all resource access funnels through the same managers, Microsoft can add a security check once and have it apply everywhere. When mandatory integrity levels were introduced, the check was added to the reference monitor and immediately affected all object types. When auditing policy changed, the same central point produced consistent events.

The risk is concentration. The Executive runs in kernel mode, so any bug in any manager has system-wide impact. Historically, vulnerabilities in the I/O Manager and in Win32k system calls have been a major source of privilege-escalation exploits. Win32k is partly outside the classic Executive but runs with kernel privilege and handles a large volume of user input, which makes it especially attractive to attackers.

Another risk is complexity in interactions. A file open can cross several managers, and each may cache decisions. If one component caches an authorization result and another changes the policy, inconsistent behaviour can appear. Administrators see this when a group membership change does not take effect until logoff, because the access token was created at logon and cached in the process.

Configuration is spread across multiple places. Object permissions live in security descriptors, system policy lives in registry keys, and audit settings live in separate policy stores. An auditor must query all of them. This is why the practical scripts later in this chapter collect from several sources.

> [!warning]+ Central does not mean complete
> The Executive mediates objects. It does not mediate every possible action. Network traffic, for example, is mediated by separate layers such as the Windows Filtering Platform, described in [[Windows-Firewall-OS]].

## 4. Practical Implementation

These read-only commands reveal information that the Executive exposes through user-mode interfaces.

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber, NumberOfProcesses
```

Get-CimInstance queries a Windows Management Instrumentation class. Win32_OperatingSystem reports operating system facts maintained from Executive state. Select-Object keeps four properties. NumberOfProcesses is a useful sanity check because each process corresponds to an Executive process object.

```powershell
Get-Process | Measure-Object | Select-Object -ExpandProperty Count
```

Get-Process lists process objects. Measure-Object with no property counts the objects in the pipeline. Select-Object with the ExpandProperty parameter returns the raw Count value rather than a table. Compare this number with the Windows Management Instrumentation value above; small differences are normal because the two sources sample at different moments.

```powershell
Get-CimInstance Win32_LogicalDisk | Select-Object DeviceID, DriveTypeName, FileSystem, Size, FreeSpace
```

Get-CimInstance queries Win32_LogicalDisk, which reports volumes known to the I/O Manager and file-system drivers. Select-Object prints device identifier, drive type, file system, total size and free space. This demonstrates that storage details visible to users originate in Executive services.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management' | Select-Object PagingFiles
```

Get-ItemProperty reads registry values. The quoted path is a PowerShell provider path that maps to the Configuration Manager hive. Select-Object shows the PagingFiles value maintained for the Memory Manager. This command only reads. Registry writes in this location require administrative privilege and can destabilize the system, so they are not shown.

```powershell
Get-WinEvent -ListLog * | Where-Object { $_.LogName -like '*Security*' } | Select-Object LogName, RecordCount
```

Get-WinEvent with the parameter ListLog enumerates event logs. The wildcard star passes all logs. Where-Object keeps logs whose name contains Security. Select-Object prints names and record counts. The Security log is produced largely by Security Reference Monitor audit decisions, so this command connects the Executive to monitoring.

> [!note]+ Output note
> Counts and sizes printed by these commands depend on the machine. Treat all values as illustrative and never hard-code them into documentation or scripts.

## 5. Advanced Topics

Microsoft has gradually moved some Executive functionality out of the kernel. User-mode file systems and user-mode drivers run as ordinary processes and communicate with kernel components through documented interfaces. This reduces the amount of privileged code but adds a new trust boundary between the user-mode driver host and the kernel.

Researchers examine Executive internals through several techniques. Kernel debugging exposes object headers and handle tables. Event Tracing for Windows provides high-volume, low-overhead telemetry from Executive components. Static analysis of the kernel image can locate internal structures when symbols are available. None of these techniques require exploiting a system; all can be used in a lab with a debugger attached to a virtual machine.

The Executive also implements object types that are essential to security tooling. Section objects support memory-mapped files and are used by many loaders. Events and mutants support synchronization. ALPC ports carry local interprocess communication used by privileged services such as LSASS. Endpoint agents monitor these objects because attackers use them for process injection and lateral movement.

A current research direction is reducing the trusted computing base by moving code into isolated user-mode regions or into a secure kernel under virtualization. Windows Sandbox and Application Guard use this approach. It reflects the same design principle as the original Executive: place a strong boundary around code that handles untrusted input.

## Summary

The Executive is the set of kernel-mode managers that provide objects, I/O, memory, processes and security decisions. Its components are not separate processes but cooperating code in one privileged address space. Centralized access control is its main security strength, and concentrated privilege is its main risk. The next notes examine its most important components one by one.

## Cross-Links

- [[Windows-NT-Architecture]] gives the full layered diagram.
- [[Object-Manager]] and [[Security-Reference-Monitor]] are the two components most relevant to access control.
- [[I-O-Manager]], [[Memory-Manager-Windows]] and [[Process-Manager-Windows]] cover the remaining core managers.
- Registry concepts are also covered in `02-System-Security/Secure-Configuration/` as path text.

## References

- [Windows Executive overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/windows-architecture-overview) — Microsoft. 2026. Accessed 2026-11-25.
- [Executive kernel-mode components](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/index) — Microsoft. 2026. Accessed 2026-11-25.
- [Registry and Configuration Manager](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry) — Microsoft. 2026. Accessed 2026-11-25.
- [Event Tracing for Windows](https://learn.microsoft.com/en-us/windows/win32/etw/event-tracing-portal) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
