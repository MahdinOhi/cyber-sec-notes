---
title: Process Permissions and Handle Access
aliases:
  - Process Permissions
tags:
  - operating-system-security
  - process-security
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Permissions and Handle Access

> [!info]+ Key idea
>
> Process permissions decide who may inspect, signal, suspend, or modify another process. On Linux they depend on credentials and security modules; on Windows they depend on security descriptors and the access rights in a process handle.

## Introduction

Isolation stops one process from reading another's memory by default. But sometimes legitimate tools need to cross that boundary: a debugger attaches to a program, a backup agent reads an open file, or a parent suspends a child while it updates configuration. Operating systems provide controlled ways to do this, guarded by permissions.

Understanding process permissions matters because many attacks are really permission mistakes. A service that opens its own process handle with broad rights gives an attacker a target. A driver that grants generic access to all users allows memory modification. A Linux process running as the same user as a security agent can send it a signal, as described in [[Signals-OS]].

This note explains how Linux and Windows decide whether one process may act on another, what the important access rights are, and how to inspect and harden them.

## Linux: Credential-Based Checks

Linux does not attach a file-style permission mask to each process. Instead, operations that target another process call a permission function that compares the caller's credentials with the target's credentials and applies rules.

Common rules include:

- A process may signal another process with the same effective user identifier.
- A process may signal a process it owns, subject to extra restrictions.
- Privileged processes with `CAP_KILL` or `CAP_SYS_PTRACE` may affect others.
- A process may inspect its own memory freely.
- Reading another process's memory requires `ptrace` access, which is limited by credentials and by the Yama security module.

Yama is a Linux security module that adds a `ptrace_scope` setting. Values range from zero to three. At zero, any process with the same user identifier may attach. At one, only a descendant may attach. At two, only a privileged process may attach. At three, no process may attach except through special kernel interfaces. Distributions choose a default based on their security posture.

```bash
cat /proc/sys/kernel/yama/ptrace_scope
```

The expected output is a single digit. Reading needs no privilege. Changing it requires root and should only be done in a lab.

Linux also enforces the dumpable flag. A set-user-identification program or a program that changed credentials is usually marked non-dumpable, which prevents an unprivileged process from reading its memory. This stops an attacker from extracting secrets from a privileged program. The flag appears as `Dumpable` in `/proc/<pid>/status`.

## Linux: Filesystem Views of Processes

The `/proc` filesystem exposes process data as files. Access is mediated like other filesystem access: the directory for a process is owned by the process user and normally has mode 0500 or 0555. Another user may see some fields but cannot read private memory maps or environment variables.

Important files and their sensitivity:

- `/proc/<pid>/status` shows identifiers, state, capabilities, and flags. Mostly safe to expose.
- `/proc/<pid>/cmdline` shows the command line. Usually readable by other users, which is why secrets on command lines are a bad practice.
- `/proc/<pid>/environ` shows environment variables. Restricted to the owner and privileged users because it may hold tokens.
- `/proc/<pid>/mem` gives access to process memory. Restricted by ptrace rules and the dumpable flag.
- `/proc/<pid>/maps` shows memory mappings. Readable by the owner; other users see limited detail on some kernels.

Harden systems by mounting `/proc` with `hidepid` options. The `hidepid=2` setting hides processes belonging to other users, which reduces information leakage. `gid` can grant an exception to a monitoring group.

```bash
mount | grep ' /proc '
```

The expected output shows the current `/proc` mount options. If `hidepid` is absent, the default is in effect. Changing the mount is a system-level decision and must be tested in a lab first.

## Windows: Security Descriptors and Access Rights

Windows treats processes as securable objects (objects protected by access control). Each process object has a security descriptor containing:

- An owner security identifier.
- A discretionary access control list, abbreviated DACL, listing allowed and denied entries for users and groups.
- A system access control list, abbreviated SACL, defining which accesses are audited.

A program that wants to operate on another process calls `OpenProcess` with a desired access mask (a set of requested rights). The kernel combines the requested mask with the caller's token and the target's DACL. If allowed, the kernel returns a handle. Every later operation through that handle is checked against the rights it carries.

Important process access rights include:

| Right | Meaning | Security concern |
|---|---|---|
| PROCESS_QUERY_LIMITED_INFORMATION | Read basic information such as name and path | Low |
| PROCESS_VM_READ | Read process memory | Can expose secrets |
| PROCESS_VM_WRITE | Write process memory | Enables code modification |
| PROCESS_CREATE_THREAD | Create a thread in the process | Enables injection |
| PROCESS_SUSPEND_RESUME | Suspend or resume the process | Can freeze security agents |
| PROCESS_TERMINATE | End the process | Can disable protection |
| PROCESS_SET_INFORMATION | Change priority or other attributes | Can degrade monitoring |
| PROCESS_ALL_ACCESS | All rights | Should be avoided |

A handle with `PROCESS_ALL_ACCESS` on a sensitive process is dangerous. If malware obtains such a handle, it can read memory, inject code, and terminate the process. Endpoint tools monitor `OpenProcess` calls that request broad access, especially when the target is a security product.

Sysmon event identifier 10 reports process access when a process opens another process with significant rights. This is one of the most useful detection events for injection. See [[Sysmon-Process]].

```powershell
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'; Id=10} -MaxEvents 5
```

The expected output is a list of process access events. The message includes the source and target process and the requested access. Sysmon must be configured with a rule that captures the relevant access mask.

## Integrity and Mandatory Checks

Before the DACL is evaluated, Windows applies mandatory integrity control. A lower-integrity process cannot write to a higher-integrity object even if the DACL allows it. This is why a medium-integrity process cannot terminate a high-integrity process, provided the high-integrity object carries the appropriate mandatory label.

This layer protects elevated processes from unelevated ones. It also means an attacker who starts as a standard user must find an elevation path before modifying protected processes. See [[Windows-Access-Tokens-Process]] for integrity levels and [[Protected-Processes]] for the strongest protection tier.

> [!note]+
>
> Access checks combine mandatory integrity, discretionary rights, and privileges. Passing one layer does not bypass the others.

## The Permission Check Diagram

```mermaid
flowchart TD
    A["Process requests access to target"] --> B["Open handle with desired rights"]
    B --> C["Mandatory integrity check"]
    C --> D["DACL evaluation"]
    D --> E["Privilege check if needed"]
    E --> F["Handle granted"]
    F --> G["Operations limited to handle rights"]
    D --> H["Access denied"]
```

The diagram shows that the handle is the result of the checks, and later operations are limited by the rights it carries. A program cannot exceed the rights in its handle even if its token is powerful. This is why reducing requested rights is a good defensive habit.

## Practical Exercises

On Linux, inspect your own process directory permissions:

```bash
ls -ld /proc/self
stat -c '%a %U %G' /proc/self
```

`ls -ld` shows the directory entry rather than its contents. `stat -c` prints the mode and owner. The expected output is a mode such as 555 or 500 and your user name. Reading another user's process directory may be restricted depending on `hidepid`.

On Windows, request minimal rights when opening a process in a lab C program:

```c
#include <windows.h>
#include <stdio.h>

int main(void) {
    HANDLE h = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, GetCurrentProcessId());
    if (h == NULL) {
        printf("OpenProcess failed: %lu\n", GetLastError());
        return 1;
    }
    printf("Opened own process with limited rights\n");
    CloseHandle(h);
    return 0;
}
```

Compile with a Windows C toolchain. The program opens its own process with the narrow right to query information, prints a message, and closes the handle. The expected output is the message. Requesting only needed rights demonstrates the least-privilege principle. Opening another user's process would require appropriate rights and would be denied by the access check.

## Security Analysis

Common permission weaknesses:

Overbroad handles. A program requests `PROCESS_ALL_ACCESS` when it only needs to read the exit status. If the program is compromised, the handle becomes a tool for the attacker.

Weak service descriptors. A service process created with a DACL that grants access to all users allows local privilege escalation. Attackers look for services whose handles can be opened with `PROCESS_VM_WRITE` and `PROCESS_CREATE_THREAD`.

Same-user control. On Linux and Windows, a process running as the same user as a security agent can often signal or open it. Running agents under dedicated identities avoids this.

Information leakage. World-readable command lines expose secrets passed as arguments. Use environment files or protected configuration instead, and remember that `/proc/<pid>/environ` is restricted for a reason.

## Advanced Perspective

Windows introduced protected processes to create a boundary that even administrators cannot cross with ordinary rights. A protected process has a protection level stored in its kernel structure. `OpenProcess` requests that are too broad are denied for unprotected callers, regardless of the DACL. This is how Credential Guard and anti-malware services protect themselves. See [[Protected-Processes]].

Linux uses security modules for similar goals. SELinux can prevent a process from reading another process's memory even when the user identifiers match, because the check uses types rather than only identities. AppArmor profiles can restrict ptrace operations. These mandatory checks are stronger than discretionary rules because user code cannot override them.

Auditing is part of permission design. Windows SACLs can log access attempts to a process object. Linux audit rules can log ptrace and signal system calls. Collecting these events centrally helps detect an attacker who probes process access before injecting code.

> [!important]+
>
> Process permissions are a trust boundary. Grant the smallest right that completes the job, and log attempts to request more.

## Historical Background

Early Unix systems had no dedicated process permission mechanism. The kernel compared user identifiers when a program requested signaling or inspection. That simple rule was enough for a small multi-user system, but it was coarse: two processes owned by the same user had almost complete control over each other.

As desktops became common, the same-user model became a weakness. A browser compromise could control every other process of that user. Linux added the Yama security module to restrict ptrace, and the dumpable flag to protect privileged programs. Windows evolved from a loose object model to security descriptors with explicit access rights, then added mandatory integrity control and protected processes.

The trend in both systems is the same: reduce the authority that comes with mere ownership of a process. Ownership is still important, but it is no longer sufficient for sensitive operations. This history explains why modern endpoints expose far more permission checks than early systems.

## Common Mistakes and Misconceptions

A common mistake is assuming that file permissions on `/proc` fully describe process access on Linux. They do not. The ptrace checks and the dumpable flag can deny access even when the file mode looks permissive.

Another mistake is believing that a handle is a permanent grant. A handle carries rights, but those rights are fixed when it is opened. If the process later changes its security descriptor, an existing handle keeps its old rights. This is why reducing requested rights at open time matters.

A third mistake is treating deny entries in a DACL as always winning. Windows evaluates access control entries in order, and explicit denies normally precede allows. Misordered entries can produce surprising results, so tools that edit descriptors must preserve order.

A fourth mistake is ignoring auditing. A well-configured system records attempts to open sensitive processes. Without those records, an analyst cannot tell whether an attacker probed before acting.

> [!note]+
>
> Permissions answer whether an operation is allowed. Auditing answers who tried it. Both are needed for defence.

## Troubleshooting Permission Failures

When a tool cannot inspect a process on Linux, check four things: the user identifiers of caller and target, the Yama ptrace scope, the dumpable flag on the target, and any security-module denial in the audit log. Change only one setting at a time in a lab so the cause stays clear.

On Windows, when `OpenProcess` fails, examine the returned error code. Access denied usually means the DACL or integrity level blocked the request. Invalid parameter often means the process identifier no longer exists. For a process you own, requesting fewer rights is the first fix to try.

## Permission Review Checklist

Use this list when reviewing a program that opens handles to other processes.

- Request the narrowest right that completes the task.
- Avoid `PROCESS_ALL_ACCESS` outside a debugger or a controlled tool.
- Check whether an integrity level already blocks the operation before adding code.
- Close handles as soon as the operation finishes.
- Log failed open attempts for sensitive targets.
- Confirm that service processes have dedicated identities and restrictive descriptors.
- Review Sysmon process access events for unexpected source-target pairs.

These steps reduce the value of a handle to an attacker who compromises the calling process. They also improve the quality of the telemetry generated by the access.

## Connecting Permissions to Detection

Permission design and detection design should be planned together. A handle request that is denied still produces useful evidence about intent. An attacker who probes a security agent by requesting broad access leaves a record even when the access check blocks the operation. Collecting those denied attempts turns a failed attack into an early warning.

Conversely, an allowed handle request can be dangerous when the granting descriptor is too broad. Detection rules should focus on the combination of source process, target process, and requested rights. A word processor opening a process handle with memory-write access is a very different event from a backup tool opening the same handle for read-only access.

## Summary

Process permissions decide who may inspect or modify another process. Linux uses credential comparisons, ptrace scope, the dumpable flag, and `/proc` access rules. Windows uses security descriptors, handle access masks, mandatory integrity checks, and privileged rights. Handles carry the rights granted at open time and cannot exceed them. Inspect settings with `/proc`, `whoami`, and Sysmon process access events. Overbroad handles and weak descriptors are common escalation paths; protected processes and security modules add stronger boundaries.

## References

- [Process Security and Access Rights (Windows) — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/procthread/process-security-and-access-rights) — Microsoft. Accessed 2026-11-25.
- [OpenProcess function — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-openprocess) — Microsoft. Accessed 2026-11-25.
- [Security Descriptors — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptors) — Microsoft. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [ptrace(2) — Linux manual page](https://man7.org/linux/man-pages/man2/ptrace.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [Yama — Linux kernel documentation](https://www.kernel.org/doc/Documentation/security/Yama.txt) — Linux Kernel Organization. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [MITRE ATT&CK: T1055 Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-25.
