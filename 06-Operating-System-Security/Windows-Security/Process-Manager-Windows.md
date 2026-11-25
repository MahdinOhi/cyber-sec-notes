---
title: Process Manager on Windows
aliases:
  - Windows Process Manager
tags:
  - operating-system-security
  - windows-security
  - process
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Manager on Windows

> [!info]+ Key idea
> The Windows Process Manager creates process and thread objects, attaches access tokens and address spaces to them, manages their lifetimes, and gives security tooling a stable set of process attributes to observe.

## 1. Fundamentals

The Process Manager is the Executive component that creates and manages processes and threads. A process is a container for an address space, a set of handles, a security context and one or more threads. A thread is the entity the scheduler actually runs. Every process begins with one thread, often called the primary thread.

When a process is created, the Process Manager builds a process object and a thread object. It creates a new address space, maps the executable image into it, and builds an initial stack and heap. It attaches an access token that defines the process identity and privileges. It inserts the process into system-wide lists so that tools can enumerate it.

The Process Manager also enforces relationships between processes. A parent process creates a child process through CreateProcess. Windows records the parent identifier, which produces the process trees used in detection. It also supports job objects, which group processes under common limits and policy. See `06-Operating-System-Security/Process-Security/Windows-Job-Objects.md` by path text.

Threads receive their own security context when they impersonate a client. This is common in services that handle remote requests. Impersonation lets a thread temporarily use a client token while the process keeps its own primary token. The Process Manager tracks both.

> [!note]+ Process versus thread
> Permissions are checked using tokens. A process has a primary token. A thread may have an impersonation token that overrides the process token for the duration of a request. This distinction is essential for understanding service security.

## 2. Technical Internals

The kernel structure representing a process is often called EPROCESS. The corresponding user-mode structure is the Process Environment Block, or PEB. The PEB holds information such as the command line, loaded module list and heap pointers that user-mode code can read without a system call. Security tools read the PEB to learn which modules a process has loaded.

The kernel structure for a thread is called ETHREAD, with a corresponding Thread Environment Block in user mode. The Thread Environment Block stores the current token pointer during impersonation and the last error value. This is why GetLastError works per thread.

Process creation follows a sequence that matters for security monitoring.

1. A caller invokes CreateProcess, which becomes a Native API call.
2. The Process Manager opens the image file and verifies that it is executable.
3. The Object Manager creates a process object and a thread object.
4. The Memory Manager creates the new address space and maps the image.
5. The caller's token becomes the primary token of the new process, unless an explicit token is supplied.
6. The loader resolves imports and starts the initial thread.

Step 5 is where privilege decisions are inherited. A child process normally receives a copy of the parent's token. This is why a compromised browser running with a low integrity level cannot start a high-integrity process directly. It must find a way to ask a more privileged service to do so.

The Process Manager works with the Security Reference Monitor when one process requests a handle to another. Rights such as PROCESS_VM_READ, PROCESS_VM_WRITE and PROCESS_CREATE_THREAD are checked against the target process's security descriptor. Attackers seek these rights for process injection and credential access. Protected Process Light raises the bar by restricting who may obtain those handles; see [[LSASS]] and [[Credential-Guard]].

Access tokens can be filtered. User Account Control gives an administrator two tokens: a full token and a filtered token with the Administrators group disabled or set to deny-only. The filtered token becomes the process primary token. See [[UAC-Windows]].

```mermaid
flowchart TD
    A["Parent calls CreateProcess"] --> B["Process Manager opens image"]
    B --> C["Object Manager creates process object"]
    C --> D["Memory Manager builds address space"]
    D --> E["Token copied or assigned"]
    E --> F["Thread object created"]
    F --> G["Loader maps modules"]
    G --> H["Initial thread begins execution"]
    H --> I["Parent records child identifier"]
```

The diagram shows that token assignment happens before the image runs. That is why the token of a newly created process is the main security property recorded at process creation events.

## 3. Security Analysis

The Process Manager provides isolation through separate address spaces and tokens. A compromise in one process does not automatically grant access to another. To move sideways, an attacker must obtain a handle with sufficient rights or cause a privileged service to act on their behalf.

The main risk is handle access. If a high-privilege process has a security descriptor that allows a standard user to open it with VM_WRITE, that user can inject code. Developers often leave default descriptors that are too loose. Application hardening includes writing a restrictive security descriptor for the process object and running as Protected Process Light where appropriate.

A second risk is process-tree spoofing. Attackers create a process whose parent appears to be a trusted system process, or they use a legitimate signed binary to load malicious code. Defenders should not treat parent-child relationships as proof of trust. [[Windows-Security-Monitoring]] explains how to correlate multiple signals.

A third risk is impersonation. A service that accepts untrusted clients and calls ImpersonateNamedPipeClient without validating the client can find itself executing with a token that has unexpected privileges. Conversely, a service that fails to revert impersonation may perform later actions with a client's low privilege and fail in confusing ways.

Process creation is one of the most valuable event sources because it records image path, command line, parent and user. [[Sysmon-OS]] and [[Windows-Security-Auditing]] show how to enable and interpret those events.

> [!warning]+ Inheritance is not trust
> A child inherits its parent's token. If the parent is compromised, the child starts compromised. Do not assume that a newly started process is clean because its image is signed.

## 4. Practical Implementation

These read-only commands inspect process objects and their security context.

```powershell
Get-Process | Select-Object -First 20 Id, ProcessName, StartTime, Path
```

Get-Process lists process objects. Select-Object limits output and prints identifier, name, start time and image path. This is a safe process inventory. Some protected processes do not expose Path, so expect blank values.

```powershell
Get-CimInstance Win32_Process | Select-Object ProcessId, ParentProcessId, Name, CommandLine | Format-Table -Wrap
```

Get-CimInstance queries Win32_Process. Select-Object chosen four properties and Format-Table with the Wrap parameter keeps long command lines readable. This reveals the parent-child relationships recorded by the Process Manager. It is read-only.

```powershell
whoami /user
```

The whoami utility prints the current user identity. The user parameter requests the security identifier. This shows the identity stored in the primary token of the current process.

```powershell
Get-Process -Id $PID | Select-Object Id, Handles, Threads, PriorityClass
```

Get-Process selects the current process. Select-Object prints handle count, thread count and priority class. These values come from the process object maintained by the Process Manager.

```powershell
Get-Command Start-Process -Syntax
```

Get-Command prints the parameter sets of Start-Process. Use this to learn safe parameters such as WhatIf before creating a process in a lab.

```powershell
Get-CimInstance Win32_Process -Filter "Name = 'powershell.exe'" | Select-Object ProcessId, ParentProcessId, CommandLine
```

Get-CimInstance accepts a Filter parameter using WMI query syntax. The filter selects processes whose name is powershell.exe. Select-Object prints identifiers and command lines. Reviewing your own PowerShell processes is safe and helps you understand how command-line telemetry appears.

> [!important]+ Lab boundary
> Creating or terminating processes changes system state. The commands above only read. When practising process creation, use a disposable virtual machine and record what you started so you can clean up.

## 5. Advanced Topics

Analysts examine process internals with kernel debugging and memory forensics. EPROCESS contains linked lists that connect processes and threads. Security products walk these lists to find hidden processes that have been unlinked by rootkits. This is a classic rootkit detection technique documented in `10-Malware-Analysis/` by path text.

The Process Manager implements protected processes. A Protected Process Light has a protection level stored in the process object. Higher levels restrict which other processes may open it with powerful rights. LSASS runs with a protection level when LSA protection is enabled, which blocks credential dumping tools that rely on a normal process handle. See [[LSASS]] and [[Credential-Guard]].

Restricted creation is another advanced feature. A sandboxed application can create a child with a restricted token so that the child has fewer rights than the parent. Browsers use this to isolate renderers. The Process Manager enforces the restriction by intersecting the normal and restricted identifier lists at every access check.

Researchers also study process creation races. An attacker can replace an executable file between the time the image is verified and the time it is mapped. Windows mitigates this by opening the image with share access that blocks writes during mapping, but similar patterns appear in custom loaders.

## Summary

The Process Manager creates process and thread objects, assigns tokens and address spaces, and maintains parent-child relationships. Tokens are inherited at creation, and handles to process objects are access-checked like any other object. Process creation events are a central source of security telemetry.

## Cross-Links

- [[Windows-Access-Tokens-Sec]] describes the token attached at creation.
- [[UAC-Windows]] explains filtered tokens.
- [[Windows-Process-Inventory-PS]] builds a full inventory script.
- Process injection concepts: `06-Operating-System-Security/Process-Security/Process-Injection-Concepts.md`.

## References

- [Process Manager](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/process-manager) — Microsoft. 2026. Accessed 2026-11-25.
- [CreateProcess function](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessa) — Microsoft. 2026. Accessed 2026-11-25.
- [Processes and threads](https://learn.microsoft.com/en-us/windows/win32/procthread/processes-and-threads) — Microsoft. 2026. Accessed 2026-11-25.
- [Protected processes](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/protected-processes) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
