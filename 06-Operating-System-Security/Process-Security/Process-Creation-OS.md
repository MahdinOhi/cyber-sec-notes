---
title: Process Creation in the Operating System
aliases:
  - Process Creation OS
tags:
  - operating-system-security
  - process-security
  - lifecycle
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Creation in the Operating System

> [!info]+ Key idea
>
> Process creation is the moment the kernel builds a new execution environment, and it is the most important event for security monitoring because almost every attack starts by creating or hijacking a process.

## Introduction

Process creation is the act of turning a passive program into an active process. On Unix-like systems this happens through the `fork` and `exec` family of system calls. On Windows it happens through functions such as `CreateProcess`. In both cases the kernel allocates resources, sets up memory, assigns an identity, and places the new process on the run queue.

Security teams care deeply about process creation. When a user opens a browser, a new process appears. When malware runs, a new process also appears. The difference lies in details: the executable path, the command line, the parent process, the user identity, and the sequence of events around the creation. Monitoring these details is the foundation of detection engineering.

This note explains how creation works on Linux and Windows, what the kernel checks, and how defenders observe creation events. It focuses on concepts and safe commands. The dedicated notes [[Fork-and-Exec-OS]] and [[Parent-and-Child-Processes]] cover the Unix split and relationships in more detail.

## What the Kernel Must Do

Creating a process is a multi-step job. The kernel must complete all steps before the new process can run.

1. Allocate a task or process object. This is the kernel structure that holds state, identifiers, and links. On Linux it is `struct task_struct`; on Windows it is an executive process object.
2. Assign an identifier. The process receives a process identifier (a number that names it). See [[Process-Identifiers]].
3. Set up the address space. The kernel creates page tables (data structures mapping virtual to physical memory). On Linux `fork` copies the parent's address space using copy-on-write (a technique where pages are shared until one process writes to them). On Windows the loader maps the executable and its libraries.
4. Copy or create resources. File descriptors, signal handlers, and other state are inherited or reset depending on the creation method.
5. Establish credentials. The new process receives a user identity and privileges. This decides what it may do. See [[Process-Credentials-Process]] and [[Windows-Access-Tokens-Process]].
6. Link to the parent. The kernel records which process created the new one. This builds the process tree. See [[Parent-and-Child-Processes]].
7. Load the program image if needed. On Unix-like systems `execve` replaces the copied memory with a new program. On Windows the loader performs this during `CreateProcess`.
8. Make the process runnable. The kernel places the main thread on the run queue.

Each step is a chance for a check. The kernel verifies that the caller has permission to create a process, that the executable is valid, and that resource limits are not exceeded. If a step fails, the kernel cleans up partially built objects.

## Unix Creation: Fork and Exec

Unix-like systems separate creation into two operations. `fork` creates a child that is a near copy of the parent. `execve` replaces that child's program with a different executable. The shell does this every time you run a command: it forks a child, then the child execs the requested program.

This separation gives Unix its flexible design. Between fork and exec, the child can change file descriptors, user identity, environment variables, and scheduling settings. Those changes are the basis of sandboxing and privilege dropping.

A minimal C example shows the pattern. The code is for an authorised lab only.

```c
#include <unistd.h>
#include <sys/wait.h>
#include <stdio.h>

int main(void) {
    pid_t child = fork();
    if (child == 0) {
        /* Child process: replace image with a harmless command */
        char *args[] = {"/bin/echo", "lab child", NULL};
        execve(args[0], args, NULL);
        _exit(1);
    } else if (child > 0) {
        wait(NULL);
        printf("Parent reaped child\n");
    } else {
        perror("fork failed");
        return 1;
    }
    return 0;
}
```

The call `fork` returns twice: zero in the child and the child's identifier in the parent. The child calls `execve` with a path, an argument array, and an environment array. The array must end with `NULL`. The parent calls `wait` to collect the exit status. If `execve` fails, the child calls `_exit` with status 1. The expected output is the line `lab child` followed by `Parent reaped child`. Compile with `gcc demo.c -o demo`. This is safe to run in any lab directory.

> [!note]+
>
> The `execve` call does not return on success, because the calling program image is replaced. It returns only on failure. That is why the example calls `_exit` immediately after it.

## Windows Creation: CreateProcess

Windows combines creation and loading into `CreateProcess` and its variants. The function receives the application path, the command line, security attributes, creation flags, environment settings, and startup information. It returns a process handle and a thread handle.

Key parameters and their security meaning:

- `lpApplicationName` names the executable. If it is NULL, Windows derives the path from the command line, which can lead to surprising results if the command line is attacker-controlled.
- `lpCommandLine` holds the arguments. A malformed or unquoted path with spaces can cause the wrong executable to run. This is a classic weakness known as an unquoted service path.
- `lpProcessAttributes` and `lpThreadAttributes` control security descriptor inheritance. They decide who can open the new process and thread.
- `bInheritHandles` decides whether inheritable handles pass to the child. Passing too many handles can leak access.
- `dwCreationFlags` controls details such as suspended start, new console, or priority.
- `lpStartupInfo` sets the window and standard handles.

PowerShell offers a simpler surface for lab work:

```powershell
Start-Process -FilePath "C:\Windows\System32\notepad.exe" -PassThru |
    Select-Object Id, ProcessName, Path
```

`Start-Process` launches a program. `FilePath` names the executable. `PassThru` returns the process object instead of printing nothing. `Select-Object` keeps the identifier, name, and path. The expected output is a small table with a new identifier for Notepad. Run this only in a lab virtual machine. Close Notepad afterwards.

The creation of a suspended process deserves attention. With the `CREATE_SUSPENDED` flag on Windows or `PTRACE` style control on Linux, a program can be loaded but not yet executed. Security tools use this to inspect a program before it runs. Attackers use the same capability to modify a process before its first instruction, a technique covered defensively in [[Process-Hollowing-Concepts]].

## Security Checks During Creation

The kernel applies several checks during creation.

Resource limits. Linux uses limits such as `RLIMIT_NPROC` to cap the number of processes a user may create. Exceeding the limit causes `fork` to fail with error `EAGAIN`. This protects the system from fork bombs (a program that recursively creates processes until the system runs out of resources).

Executable policy. Linux security modules (kernel modules that enforce access policy, abbreviated LSM) such as SELinux and AppArmor can deny an exec based on the type of the executable and the context of the caller. Windows applies code integrity policies and, on some editions, application control rules that decide whether a binary may run.

Integrity level and token rules. On Windows, a child inherits a token derived from the parent, modified by User Account Control (a mechanism that reduces default privilege). A parent at low integrity cannot spawn a child at high integrity without a controlled elevation. See [[Windows-Access-Tokens-Process]].

Parent-child relationship. Some security products apply rules based on which parent launched which child. For example, a document editor spawning a command shell is suspicious. This reasoning depends on accurate parent identifiers. Windows kernel callbacks report the parent at creation time. On Linux, the parent pointer can be changed by advanced techniques, so defenders treat it as a strong but not perfect signal.

> [!warning]+
>
> Never run a fork bomb on a shared or production system. A fork bomb is a denial-of-service experiment. In a lab, use a virtual machine with a snapshot and a low process limit so you can recover safely.

## Observing Creation Events

Linux offers several ways to watch creation.

`ps` shows current processes but not a history of creation. To record creation, use the audit subsystem or `auditd` (the Linux audit daemon).

```bash
sudo auditctl -a always,exit -F arch=b64 -S execve
```

`auditctl` configures audit rules. The rule `-a always,exit` adds a rule that logs at syscall exit, `-F arch=b64` selects 64-bit system calls, and `-S execve` selects the `execve` system call. The expected result is no screen output on success; events appear in `/var/log/audit/audit.log`. This requires root privilege and the audit package. On some modern distributions with `auditd` replaced by other backends, this command may be unavailable. Verify your distribution before use.

Windows records creation through Sysmon event identifier 1 and Security log event 4688 when process creation auditing is enabled. Sysmon gives the richer record, including command line and hash.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'; Id=1} |
    Select-Object -First 5 TimeCreated, Message
```

This reads the five most recent Sysmon process creation events. The expected output is a list of event messages. Without Sysmon the log does not exist and the command returns an error or no records.

## The Creation Diagram

```mermaid
flowchart TD
    A["User or service requests start"] --> B["Kernel checks permission"]
    B --> C["Allocate process object"]
    C --> D["Set up address space"]
    D --> E["Assign credentials"]
    E --> F["Link to parent"]
    F --> G["Load program image"]
    G --> H["Place main thread on run queue"]
    H --> I["Security tool logs creation"]
```

The diagram shows that logging happens at the end, after the process exists. Security tools receive a callback or an audit event. A defender should remember that by the time the event is recorded, the process may already be running. Fast malware can act before an agent reacts. This is why prevention and kernel-level policy matter as much as detection.

## Advanced Perspective

Modern creation paths include containers and sandboxes. A container runtime such as Docker creates a process inside namespaces (kernel features that isolate resources, covered in [[Linux-Namespaces-Process]]) and cgroups (kernel features that limit resources, covered in [[Cgroups-Process]]). The runtime calls `clone` with flags that create new namespaces, then applies a seccomp filter (a kernel feature that restricts system calls, covered in [[Seccomp-Process]]) before exec. The result looks like a normal process but has a sharply reduced view of the system.

This layering shows why creation is a security boundary. A container escape is often a flaw in the setup between creation and exec: a leaked file descriptor, a too-broad capability, or a permissive seccomp filter. Hardening focuses on making every step minimal: drop privileges early, close unneeded handles, and apply filters before untrusted code runs.

On Windows, modern endpoint protection hooks process creation through kernel callbacks registered by drivers. These callbacks can block a creation before it completes. This is the mechanism behind anti-malware that stops a known malicious executable. Attackers respond by using living-off-the-land techniques, where they start a trusted system program instead of their own binary. See [[Suspicious-Process-Behavior]].

## Creation Paths in Practice

Not all processes start the same way. Understanding the common paths helps you judge what is normal.

Interactive launch. A user double-clicks an icon or types a command. On Windows the shell calls `CreateProcess`; on Linux the shell forks and execs. The parent is the shell or the desktop environment. This is the most familiar path.

Service launch. A service manager starts a background program at boot or on demand. On Windows the service control manager starts the process, often with a dedicated account. On Linux `systemd` or another init system starts a unit. Service processes usually have a predictable parent and a stable command line, which makes anomalies noticeable.

Scheduled task launch. A scheduler starts a program at a defined time. Windows Task Scheduler and Linux cron both create processes with distinctive parents. Attackers abuse scheduled tasks for persistence, so a new scheduled task that launches an unfamiliar binary is a strong signal.

Child process launch. A running program creates a helper. Browsers spawn renderers; compilers spawn linkers; office suites spawn helpers. This is where process trees are most useful, because the relationship is meaningful.

Remote launch. A management tool starts a process on another machine, such as PowerShell remoting or SSH. The process may appear under a service host rather than a user shell. Correlate with logon events and network connections.

## Common Mistakes and Misconceptions

One mistake is thinking that creation and execution are the same instant. On Unix-like systems they are separate. A child exists before exec, and that window is used for setup. On Windows a suspended process exists before its first thread runs. Security tools that only watch exec may miss what happens before it.

A second mistake is trusting the executable name. A process named like a system utility may live in a temporary directory. Always compare the full path and the hash with a known baseline. Name-based trust is the core of masquerading, covered in [[Process-Masquerading]].

A third mistake is assuming that a blocked creation means the system is safe. A prevention rule can stop a known binary, but an attacker who can run code in an existing process does not need to create one. This is why creation monitoring must be paired with memory and thread monitoring.

A fourth mistake is ignoring failed creation. Repeated failed attempts can reveal an attacker probing which executables are allowed. Security logs often record failures as well as successes.

## Additional Lab Exercise

In an isolated Linux virtual machine, write a shell script that records the process identifier of its child, then verify with `ps` that the parent identifier matches the script. On Windows, use `Start-Process` with a harmless executable and read the parent from `Get-CimInstance`. Compare the two results. Then enable process creation auditing in the lab and confirm that an event appears for each launch. Turn the audit rule off afterwards.

## Defensive Recommendations

Record the full creation context. A useful event includes the executable path, the command line, the parent identifier, the user identity, the start time, and a hash of the executable. Each field compensates for weaknesses in the others.

Prefer prevention at creation time for known-bad binaries. Kernel-level policy and application control can stop a process before it runs. Detection alone always arrives after the process exists.

Watch for creation in unexpected directories. Executables launched from user profile folders, temporary folders, or browser cache directories deserve attention, especially when the parent is a document viewer or a mail client.

> [!important]+
>
> Creation monitoring is necessary but not sufficient. Malware that runs inside an existing process produces no creation event.

## Summary

Process creation builds a new execution environment step by step: allocation, memory, credentials, parent link, image load, and scheduling. Unix splits the work between `fork` and `exec`; Windows combines it in `CreateProcess`. The kernel checks limits, executable policy, and token rules. Defenders observe creation through audit rules, Sysmon, and Security logs. Because logging happens after creation, prevention at creation time is essential. Later notes explain the fork and exec split, relationships, and monitoring in greater depth.

## References

- [fork(2) — Linux manual page](https://man7.org/linux/man-pages/man2/fork.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [execve(2) — Linux manual page](https://man7.org/linux/man-pages/man2/execve.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [CreateProcessA function — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessa) — Microsoft. Accessed 2026-11-25.
- [Start-Process — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/start-process) — Microsoft. Accessed 2026-11-25.
- [auditctl(8) — Linux manual page](https://man7.org/linux/man-pages/man8/auditctl.8.html) — Linux man-pages project. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: namespaces](https://www.kernel.org/doc/html/latest/admin-guide/namespaces/index.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [MITRE ATT&CK: T1055 Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-25.
