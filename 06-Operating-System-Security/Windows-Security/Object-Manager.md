---
title: Object Manager
aliases:
  - Windows Object Manager
tags:
  - operating-system-security
  - windows-security
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Object Manager

> [!info]+ Key idea
> The Windows Object Manager creates, names and tracks every kernel object, returns handles to callers, and starts the access check that the Security Reference Monitor performs before a handle is granted.

## 1. Fundamentals

The Object Manager is an Executive component that manages objects. An object in this context is a kernel-mode data structure that represents a resource. Files, directories, processes, threads, registry keys, devices, mutexes, events, semaphores, timers and section objects are all Windows objects.

The Object Manager gives each object a type, a name, a header and a body. The header holds information common to all objects. The body holds information specific to the object type. A file object body, for example, contains a pointer to the file-system device and the current file position. A process object body contains the process identifier and a pointer to the address space.

Callers do not access objects by their internal addresses. They receive a handle, which is an opaque value meaningful only inside the process that owns it. A handle table maps handles to object pointers. This indirection gives the kernel control: it can validate every use of a handle, apply access rights recorded at open time, and revoke access by closing the handle.

The Object Manager also maintains a namespace, a hierarchical structure of named objects. The namespace begins at a root directory and contains directories such as Global, Sessions and Devices. Applications rarely see this namespace directly, because Win32 APIs map familiar names such as drive letters into it through symbolic links. Security tools that inspect the raw namespace can discover objects that ordinary utilities hide.

> [!note]+ Handles are per process
> Handle 0x40 in one process points to a different object than handle 0x40 in another process. A handle copied between processes by value is meaningless unless the kernel duplicates it into the receiving process's handle table.

## 2. Technical Internals

An object consists of a header and a body. The header contains fields such as the object type, a name, a reference count, a handle count and a pointer to the security descriptor. The reference count tracks how many kernel components are using the object. The handle count tracks how many user handles refer to it. The object is freed only when both counts reach zero. This prevents use-after-free errors when a driver still needs an object after a user process closes its handle.

The namespace is a tree. Directories contain named objects. A symbolic link object redirects one name to another. When a caller opens a path, the Object Manager parses each component, following symbolic links as needed. Win32 device paths such as \\?\C:\Windows map into this namespace through symbolic links created at boot.

Object types are registered by Executive components. Each type has a name and a set of procedures the Object Manager calls for creation, deletion and parsing. When the Memory Manager registers the Section object type, for example, it supplies the routines that create and close sections. This design lets the Object Manager apply uniform security behaviour to types implemented by different managers.

The handle table is an array of entries indexed by handle value. Each entry contains a pointer to the object and a set of granted access rights. Those rights come from the access check performed when the handle was created. Later operations through the handle are checked against the granted rights without repeating the full security-descriptor evaluation. This is an optimization, and it explains why changing a file's permissions does not revoke a handle that an application already holds.

The creation flow is important. A caller supplies an OBJECT_ATTRIBUTES structure containing the object name, a root directory handle and attributes such as whether the object is temporary. The caller also supplies a desired access mask. The Object Manager finds or creates the object, then calls the Security Reference Monitor with the caller's token, the desired access and the object's security descriptor. Only if the check succeeds does the Object Manager insert an entry into the handle table and return the handle.

```mermaid
flowchart TD
    A["Caller requests object by name"] --> B["Object Manager parses namespace path"]
    B --> C["Object found or created"]
    C --> D["Security Reference Monitor evaluates access"]
    D --> E{"Access allowed"}
    E --> F["Return denied status"]
    E --> G["Create handle table entry"]
    G --> H["Return handle to caller"]
    H --> I["Later operations use granted rights"]
```

The diagram highlights that access rights are recorded at handle creation. Later operations are faster, but they cannot gain rights that were not granted initially. A process that opens a file for read cannot later write through that same handle without opening a new one.

The Object Manager also supports object manager directories with their own security descriptors. Access to a directory affects the ability to enumerate its contents. An attacker who can enumerate the namespace can discover device names and ALPC ports used by privileged services, which is often a step in local privilege escalation.

## 3. Security Analysis

The Object Manager provides strong mediation for named objects. Because every open goes through it, consistent enforcement is possible. Security descriptors attached to objects are the same structures used by the file system and the registry, so one access-check algorithm covers unrelated resource types.

The handle-table design creates a subtle limitation. Access rights are checked once when the handle is opened. Revoking permission on the object does not invalidate existing handles. This is expected behaviour but can surprise administrators. When an incident requires immediate revocation, terminating the process that holds the handle is more reliable than editing permissions.

Another security concern is namespace squatting and symbolic link abuse. If a low-privilege process can create an object name that a privileged process later opens, the privileged process may operate on the wrong object. Windows mitigates this with object manager directories that separate sessions and with explicit checks on object creation. Historically, symbolic link attacks against named pipes and devices were a common local privilege-escalation technique.

Handle leakage is a third concern. A process that holds a handle to a privileged object can sometimes pass that handle to a child process or duplicate it into another process. Attackers use handle duplication to avoid opening a new object and therefore avoid a fresh access check. Defenders monitor duplication events and unusual handle counts in endpoint telemetry.

Object types with broad access can be dangerous. A handle to a process object with PROCESS_VM_WRITE and PROCESS_CREATE_THREAD rights enables classic process injection. This is why protected processes and integrity levels restrict which callers can obtain such handles. See [[Windows-Integrity-Levels-Sec]] and [[Process-Manager-Windows]].

> [!warning]+ Handle rights matter
> Possessing a handle is not the same as owning the object. The rights stored in the handle table entry decide what the holder can do. Always record the desired access mask when reviewing security-sensitive code.

## 4. Practical Implementation

PowerShell exposes parts of object state through .NET and through Windows Management Instrumentation. All commands below are read-only.

```powershell
[System.Diagnostics.Process]::GetCurrentProcess().Handle
```

This calls a static .NET method that returns a handle to the current process. The value is an integer in this context. No parameters are required. It demonstrates that every process object in the kernel is represented by a handle in user mode.

```powershell
Get-Process -Id $PID | Select-Object Id, HandleCount, ProcessName
```

Get-Process returns process objects. The Id parameter selects the current process. Select-Object prints the identifier, the number of handles the process owns and its name. A rapidly growing HandleCount can indicate a leak or suspicious activity. This command only reads data.

```powershell
Get-CimInstance Win32_Process | Select-Object -First 10 ProcessId, Name, HandleCount
```

Get-CimInstance queries Win32_Process through Windows Management Instrumentation. Select-Object limits output to ten rows and prints process identifier, name and handle count. This is a safe inventory of process objects and their handle usage.

```powershell
$proc = Get-Process -Id $PID
$proc.SafeHandle.GetType().FullName
```

The first line stores the current process object in a variable. The second line reads the SafeHandle property and prints its .NET type name. A safe handle is a managed wrapper that closes the underlying handle reliably. This teaches the correct pattern for handle management in scripts.

```powershell
Get-Command New-Object -Syntax
```

Get-Command inspects the New-Object cmdlet and prints its syntax. This is useful before creating .NET objects such as a SecurityIdentifier in later notes. It does not create anything.

```powershell
[System.IO.Path]::GetFullPath('C:\Windows\System32\drivers')
```

This static .NET method resolves a path to its full form. It takes one string argument. It is read-only and does not access the file system. It helps when comparing user-visible paths with Object Manager namespace names.

> [!note]+ Tool boundary
> Dedicated tools such as WinObj from Sysinternals display the Object Manager namespace directly. This chapter links to that family of tools as path text at `06-Operating-System-Security/Practical-Labs/Windows-Security/` rather than duplicating a full tool guide.

## 5. Advanced Topics

Advanced analysts inspect the Object Manager with kernel debugging and with the Sysinternals handle utility. The handle utility lists open handles for a process and the object types they reference. It can show which process holds a handle to a sensitive file or registry key. Run it only in a lab because it loads a device driver to read kernel structures.

The Object Manager participates in security boundaries beyond ordinary files. AppContainer sandboxes use object manager directories to isolate named objects between applications. A packaged application that creates a mutex in its private directory cannot collide with a mutex created by another application. This is one reason modern Windows store apps are harder to attack with cross-process name games.

ALPC ports are objects that carry local procedure calls between processes. LSASS exposes ALPC endpoints used by logon processes. An attacker who can connect to those endpoints may be able to request operations that leak secrets. Object security on ALPC ports is therefore part of credential protection. [[LSASS]] discusses the related risks.

The Object Manager also supports object audit through security descriptors with system audit access control lists. When an object has such an entry and the audit policy is enabled, the Security Reference Monitor writes an event. This links [[Object-Manager]] directly to [[SACL-Windows]] and [[Windows-Security-Auditing]].

Research continues into object-type confusion and callback hijacking. Drivers register callbacks for object creation events, and an attacker with kernel write access can replace a callback pointer to redirect execution. Defences include kernel control-flow guard and hypervisor-protected code integrity, both discussed in [[Control-Flow-Guard]] and [[Driver-Signing]].

## 6. Namespace and Handle Worked Example

A useful exercise is to trace what happens when a program opens a file by a Win32 path. The path C:\Windows\System32\drivers\etc\hosts is not a native object manager name. The Win32 subsystem converts the drive letter into a symbolic link under the Global?? directory of the object namespace. The link points to a device object created by the storage stack. The Object Manager follows that link, then parses the remaining path components through the file-system driver.

This conversion explains why some tools show device paths such as \Device\HarddiskVolume3\Windows\System32\drivers\etc\hosts while others show drive-letter paths. Both refer to the same file object. An analyst who compares paths from different tools should normalise them before concluding that two events involve different files.

The handle table is the second important structure. Each process owns a table indexed by handle value. An entry stores an object pointer and the granted access mask from the original open. When a program calls ReadFile, the kernel looks up the handle in the current process table, verifies that the entry contains the read right, and sends an I/O request packet to the file-system driver. It does not repeat the full descriptor evaluation.

This design has three consequences worth remembering. First, a copied handle value is meaningless in another process because the other process has a different table. Second, closing a handle removes one entry but does not destroy the object if other handles or kernel references remain. Third, changing permissions on the file does not update the granted mask in an existing handle.

Reference counting explains object lifetime. A kernel component increments the reference count when it keeps a pointer to an object. A user handle also contributes to the handle count. An object is freed only when both counts reach zero. A driver that forgets to release a reference causes a leak that persists until reboot. A driver that releases too many references creates a use-after-free condition that can be exploited.

The namespace is itself protected. Directories have security descriptors that control who can enumerate or create objects inside them. A low-privilege process that can create a named object in a directory used by a privileged process may be able to redirect a later open. Windows separates sessions into different object directories to reduce this risk, and privileged services use explicit object attributes that restrict where names are resolved.

ALPC ports are objects that deserve special attention. LSASS and other services expose ALPC endpoints for local communication. An attacker who can connect to a privileged endpoint may request operations that leak information. The security descriptor on the port is the control point. Enumerating object manager directories with a dedicated tool reveals these endpoints, which is why such enumeration is a common reconnaissance step.

## 7. Troubleshooting Object and Handle Problems

A program that cannot open an object should be diagnosed in stages. Check the name resolution first, because a symbolic link or reparse point may redirect to an unexpected target. Check the descriptor on the resolved object second. Check the token third. Finally consider that a cached handle may be the reason an apparent permission change had no effect.

A program that can open an object but cannot perform an operation usually has a handle with insufficient rights. This happens when the caller requested fewer rights than the operation needs. The fix is to close the handle and open a new one with the correct desired access, not to edit the descriptor.

> [!note]+ Safe observation
> Dedicated namespace browsers such as WinObj require a driver and should be used only in a lab. The PowerShell commands earlier in this note provide enough visibility for most study.

## Summary

The Object Manager provides a typed, named object namespace and a per-process handle table. Every object open passes through a security check, and the granted rights are stored with the handle. This gives consistent enforcement but means permission changes do not revoke existing handles. Namespace and handle abuse are important local attack techniques.

## Cross-Links

- [[Security-Reference-Monitor]] evaluates the access request started here.
- [[Windows-Security-Descriptors]] explains the security descriptor stored in each object header.
- [[Windows-Access-Check-Flow]] joins the two components into one end-to-end flow.
- Sysinternals tool practice lives in `06-Operating-System-Security/Practical-Labs/Windows-Security/`.

## References

- [Object Manager](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/object-manager) — Microsoft. 2026. Accessed 2026-11-25.
- [OBJECT_ATTRIBUTES structure](https://learn.microsoft.com/en-us/windows/win32/api/ntdef/ns-ntdef-_object_attributes) — Microsoft. 2026. Accessed 2026-11-25.
- [Handles and objects](https://learn.microsoft.com/en-us/windows/win32/sysinfo/object-hierarchy) — Microsoft. 2026. Accessed 2026-11-25.
- [Windows internals reference](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
