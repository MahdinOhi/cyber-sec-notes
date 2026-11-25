---
title: I/O Manager
aliases:
  - Windows I/O Manager
tags:
  - operating-system-security
  - windows-security
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# I/O Manager

> [!info]+ Key idea
> The Windows I/O Manager converts file and device requests into I/O request packets, sends them through layered driver stacks, and performs the access check at the moment a file or device handle is opened.

## 1. Fundamentals

The I/O Manager is the Executive component responsible for input and output. It handles operations on files, directories, devices and pipes. Applications do not talk to disk drivers directly. They call Win32 functions such as CreateFile and ReadFile, which become Native API calls, which reach the I/O Manager.

The central concept is the I/O request packet, usually shortened to IRP. An IRP is a kernel-mode data structure that describes a request and carries it through a stack of drivers. Each driver in the stack can inspect, modify, complete or forward the packet. This layering allows functionality such as encryption, compression, antivirus scanning and volume management to be inserted without changing the application.

The I/O Manager works with the Object Manager. A file is represented by a file object in the Object Manager namespace. When an application opens a path, the Object Manager resolves the name and invokes the Security Reference Monitor. If access is granted, the I/O Manager creates a file object and returns a handle. Later read and write operations use that handle, and the I/O Manager checks the granted rights stored with it.

Device objects represent hardware or logical devices. A device stack is a linked chain of device objects. A request enters at the top and travels downward until a driver completes it. Filter drivers attach above or below existing drivers. Security products use file-system minifilters to observe file operations and network filters to observe packets.

> [!note]+ Packet, not network packet
> An I/O request packet is a kernel data structure, not a network packet. It stays inside the operating system and describes operations such as open, read, write and device control.

## 2. Technical Internals

A typical file open follows a precise path.

1. Win32 CreateFile calls the Native API routine NtCreateFile in ntdll.dll.
2. The system call dispatcher transfers execution to kernel mode.
3. The Object Manager parses the path and locates or creates a file object.
4. The Security Reference Monitor evaluates the caller's token against the file's security descriptor.
5. On success the I/O Manager builds an IRP with the major function code IRP_MJ_CREATE.
6. The IRP travels through the file-system filter stack and reaches the file-system driver.
7. The driver checks the file again at its own level and returns a status.
8. The I/O Manager completes the IRP and the Object Manager returns a handle.

Read and write operations skip the access check because the handle already carries granted rights. The I/O Manager builds IRP_MJ_READ or IRP_MJ_WRITE packets and sends them down the same stack.

Each IRP has a header and one or more stack locations. A stack location contains the major function code, parameters and a completion routine pointer. As the IRP moves down the stack, each driver uses its own stack location. When a driver finishes, it either completes the IRP or calls IoCallDriver to pass it to the next driver. Completion routines run in reverse order as the IRP unwinds.

Minor function codes refine the operation. IRP_MJ_CREATE has minor codes such as create, open and overwrite. IRP_MJ_FILE_SYSTEM_CONTROL carries file-system-specific operations. IRP_MJ_DEVICE_CONTROL carries IOCTL codes from user applications to device drivers. IOCTL handlers are a frequent source of vulnerabilities because they parse user-supplied buffers.

The I/O Manager also implements fast I/O and cached I/O. Fast I/O lets a file-system driver satisfy a request without building an IRP, which improves performance. Cached I/O uses the Cache Manager to serve reads from memory. These optimizations do not skip the access check, because the check happened when the handle was opened.

Filter drivers use documented registration interfaces. A file-system minifilter registers callbacks for specific operations and can block them. Antivirus products use this to scan files on open and to block known malicious content. Endpoint detection products use it to collect file telemetry. Because callbacks run in kernel mode, a bug in a filter driver can crash or compromise the whole system.

```mermaid
flowchart TD
    A["Application calls CreateFile"] --> B["Native API and system call gate"]
    B --> C["Object Manager resolves file object"]
    C --> D["Security Reference Monitor checks access"]
    D --> E["I/O Manager builds IRP_MJ_CREATE"]
    E --> F["Filter drivers inspect request"]
    F --> G["File system driver completes request"]
    G --> H["Handle returned with granted rights"]
    H --> I["Read and write use the same handle"]
```

The diagram shows that the access decision precedes packet creation. A filter driver therefore never sees a request that the reference monitor has denied at open time, which reduces its attack surface.

## 3. Security Analysis

The I/O Manager provides security in three ways. It performs the initial access check through the reference monitor, it enforces the rights recorded in the handle, and it gives security products a documented place to inspect and block operations.

The main risk comes from driver stacks. Every filter driver adds code to a privileged path. A third-party filter with a parsing bug can be exploited by creating a specially named file or a malformed IOCTL. Because filters sit in the kernel, the result is ring 0 code execution. This is another reason to inventory installed drivers and remove unused ones.

A second risk is TOCTOU behaviour in file operations. A path is resolved at open time, but components can change between resolution and use. Symbolic links and reparse points are legitimate Windows features that attackers use to redirect an operation after validation. Careful use of object handles rather than repeated path strings reduces this risk.

A third risk is IOCTL handlers that accept buffers from user mode. A driver that trusts a length field or a pointer from an untrusted caller can be tricked into reading or writing arbitrary kernel memory. Defences include validating every input field, using safe buffer access routines, and applying the vulnerable driver blocklist. See [[Driver-Signing]].

From a detection view, file-system minifilters generate useful events. Creation of executables in unusual directories, changes to startup folders and mass file renames are common ransomware behaviours. [[Sysmon-OS]] describes how to collect these events with a documented minifilter rather than a custom kernel driver.

> [!warning]+ IOCTL is an attack surface
> Device control requests are one of the richest sources of kernel vulnerabilities. Treat any driver that exposes a broad IOCTL interface as part of your attack surface, even when the driver is signed.

## 4. Practical Implementation

All commands below read state. They show how to observe I/O configuration and file access behaviour without changing it.

```powershell
Get-Volume | Select-Object DriveLetter, FileSystemLabel, FileSystem, DriveType, HealthStatus
```

Get-Volume returns storage volume objects. Select-Object prints the drive letter, label, file system, type and health. The cmdlet reads volume information maintained by the I/O Manager and file-system drivers. No parameters change state.

```powershell
Get-Item 'C:\Windows\notepad.exe' | Select-Object FullName, Length, LastWriteTime
```

Get-Item returns an object describing a file. Select-Object prints its full path, size and modification time. This reads file metadata obtained through the I/O Manager. Use a file that exists in your lab image; otherwise choose another system binary.

```powershell
Get-Acl -Path 'C:\Windows\System32\drivers\etc\hosts' | Format-List
```

Get-Acl reads the security descriptor. Format-List presents all properties as a list. The descriptor is the input the Security Reference Monitor used when this file was opened. This command does not modify permissions.

```powershell
Get-CimInstance Win32_LogicalDisk | Select-Object DeviceID, DriveType, FileSystem
```

Get-CimInstance queries the Win32_LogicalDisk class through Windows Management Instrumentation. Select-Object prints three properties. This is another read-only view of storage discovered by the I/O Manager.

```powershell
Get-Command Get-Volume -Syntax
```

Get-Command prints the parameter sets of Get-Volume. This helps confirm which parameters are safe and available before scripting.

```powershell
[System.IO.File]::OpenRead('C:\Windows\System32\drivers\etc\hosts').SafeFileHandle.IsInvalid
```

This .NET call opens a file for reading and reports whether the resulting safe file handle is invalid. It is a read-only demonstration of handle creation. The result is a Boolean value. Close the handle in real scripts with a using statement or by calling Dispose; this one-liner is illustrative only and should not be copied into production code without cleanup.

> [!important]+ Safe scripts
> When writing scripts that open files, always close handles. In PowerShell prefer cmdlets such as Get-Content, which manage handles for you. Avoid holding raw .NET handles in long-running scripts.

## 5. Advanced Topics

Minifilter drivers are the recommended way to observe file I/O. They register with the Filter Manager, a kernel component that simplifies driver development. A minifilter can choose which operations to intercept and can return a status that blocks the operation. This is how modern antivirus blocks execution of a file before it starts.

Researchers study I/O internals through the IOCTL interface. Tools such as IOCTL fuzzing frameworks send many malformed requests to a device and watch for crashes. A crash in a lab is evidence of a bug. Never fuzz drivers on a host that holds important data; use a disposable virtual machine with a snapshot.

Kernel debugging reveals IRP flow directly. A debugger can break on IoCallDriver and display the stack locations of each packet. This is the clearest way to learn how filter drivers interact, and it is appropriate for advanced study in an isolated lab.

The I/O Manager also supports transactionally protected operations through the Kernel Transaction Manager. Few applications use this, but it shows how layered design can add reliability features without changing applications.

Detection engineering uses I/O events from Event Tracing for Windows and from Sysmon. Process creation with an image path under a temporary directory is a common signal, because it implies that a file was written and then executed. Linking file and process events produces a more reliable detection than either alone. See [[Windows-Event-Log-Analysis-PS]].

## Summary

The I/O Manager turns user requests into I/O request packets and routes them through driver stacks. Access is checked when the handle is opened, and the handle stores granted rights. Filter drivers add security functionality but also add privileged code. IOCTL handlers and TOCTOU issues are the main security concerns.

## Cross-Links

- [[Object-Manager]] supplies the file object and handle table.
- [[Security-Reference-Monitor]] performs the open-time access check.
- [[Driver-Signing]] covers the drivers that populate I/O stacks.
- [[Sysmon-OS]] explains telemetry from file-system filters.

## References

- [I/O Manager architecture](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/i-o-manager) — Microsoft. 2026. Accessed 2026-11-25.
- [I/O request packets](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/i-o-request-packets) — Microsoft. 2026. Accessed 2026-11-25.
- [Filter Manager and minifilters](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/filter-manager-concepts) — Microsoft. 2026. Accessed 2026-11-25.
- [CreateFile function](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilea) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
