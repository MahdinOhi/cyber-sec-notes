---
title: Parent and Child Processes
aliases:
  - Parent and Child Processes
  - Process Relationships
tags:
  - operating-system-security
  - process-security
  - lifecycle
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Parent and Child Processes

> [!info]+ Key idea
>
> Every Unix-like process has a parent that created it, forming a tree that defenders use to trace behaviour. On Windows the creator is recorded at creation time. Understanding how relationships form, break, and can be misrepresented is essential for process tree analysis.

## Introduction

Processes do not appear in isolation. A process creates another process, which creates more, forming a hierarchy called a process tree. The process that performs the creation is the parent; the new process is the child. Trees are a practical detection tool: a document editor spawning a command shell is suspicious, while a shell spawning a compiler is expected.

The relationship begins at creation and can change over time. A parent may exit before its child, causing reparenting. A child may outlive the session that created it. Some techniques deliberately alter the apparent parent to mislead an analyst. This note explains how relationships work on Linux and Windows, how to inspect them, and where they can be trusted.

## How Relationships Form on Linux

On Linux a child inherits a pointer to its parent when `fork` or `clone` creates it. The kernel stores the parent identifier in the child task structure. The `PPID` field visible in `/proc/<pid>/status` and `ps` reflects this link.

The typical shell workflow is:

1. The shell reads a command line.
2. The shell calls `fork`, producing a child.
3. The child calls `execve` to load the requested program.
4. The shell, as parent, calls `wait` when the child ends.

A pipeline creates siblings. Each command in the pipeline is a child of the shell, and the shell wires their standard input and output together with pipes.

```bash
ps -eo pid,ppid,comm --forest | head -30
```

`ps --forest` draws an indented tree using parent identifiers. The expected output is a listing where children appear under their parents with indentation. This is safe and needs no privilege. The `head` command limits the display.

When a parent exits, the kernel reparents its children. Historically the special process `init` adopted orphans. Modern systems often use a reaper mechanism in `systemd` that collects orphans promptly. The child's `PPID` then changes to the adopting process. An analyst who sees a strange parent should consider reparenting before assuming malice.

Subreaper processes add another layer. A process can register as a subreaper through `prctl`, so orphaned descendants are reparented to it rather than to the global reaper. Container runtimes use this to keep children inside a container. See [[Linux-Namespaces-Process]].

## How Relationships Form on Windows

Windows records the creator of a process at the moment of creation. Sysmon event identifier 1 includes the process identifier and parent process identifier. Kernel callbacks used by security products receive the same information.

The common pattern is that a user launches a program from Explorer or a shell, so the parent is `explorer.exe` or `cmd.exe` or `powershell.exe`. Services are started by the service control manager, so their parent is often `services.exe`. These patterns are useful baselines.

Windows does not have a Unix-style reparenting model in the same form. Process objects stay alive while handles or threads reference them, so a parent can exit while a child remains, and the parent identifier in the child's record still names the original creator. This is one reason Windows process trees are generally stable.

> [!note]+
>
> On Windows the recorded parent is the creator at creation time. On Linux the parent pointer can change after reparenting. Keep this difference in mind when comparing trees from the two systems.

## Inheritance Across Exec

A child inherits more than a number. On Linux `fork` copies credentials, file descriptors, environment variables, working directory, and signal settings. The child can change these before or after exec. Security programs use this window to set up a safer environment.

Important inherited properties:

- User and group identifiers. The child starts with the parent's identity. See [[Process-Credentials-Process]].
- Open file descriptors. Unless marked close-on-exec, they remain open in the new program. A leaked descriptor can give a child access to a file or socket it should not have.
- Environment variables. Variables such as `PATH` and `LD_PRELOAD` can influence how a child loads libraries. A privileged program must sanitise the environment before exec.
- Resource limits. The child inherits limits such as maximum file size and CPU time.
- Signal dispositions. Handlers are reset on exec, but ignored signals remain ignored.

On Windows, `CreateProcess` can pass inheritable handles when `bInheritHandles` is true. It can also pass an environment block. The process token may be modified by User Account Control rules. Careful callers set security attributes and choose a clean environment. See [[Windows-Access-Tokens-Process]] and [[Process-Creation-OS]].

## The Process Tree Diagram

The diagram shows a typical desktop tree with a browser, a shell, and a compiler. Every node has an identifier and labels are quoted. There are no semicolons.

```mermaid
flowchart TD
    A["init or systemd PID 1"] --> B["login session"]
    B --> C["shell"]
    C --> D["browser"]
    C --> E["build script"]
    E --> F["compiler child"]
    E --> G["linker child"]
    D --> H["renderer child"]
```

The diagram shows two branches. The browser spawns renderer children, which are common in modern designs that isolate web content. The build script spawns a compiler and a linker. An analyst reading this tree can tell which processes belong together, which helps separate normal activity from intrusion.

A suspicious variant would be a document viewer spawning a command shell and then a network tool. That chain combines an unusual parent with a sequence of actions, which is a strong detection signal. See [[Process-Tree-Analysis]] and [[Suspicious-Process-Behavior]].

## Security Analysis of Relationships

Process trees are a strong signal but not proof. Several weaknesses matter.

Parent spoofing. Some techniques set the apparent parent of a new process to a trusted program. On Windows, a child can be created with a chosen parent through supported APIs in some versions, and security researchers have documented variants. On Linux, a process can exit after creating a child so that the child is reparented to a different process. Defenders should treat the tree as one feature among several.

Broken trees. Long-running daemons may outlive their original parent and be adopted. A tree built only from current parent identifiers will not show the original creator. Event logs are better evidence than a live snapshot because they record the relationship at creation time.

Shared parents. Many legitimate processes share the same parent, such as a service host launching multiple service workers. A rule that flags any child of a common parent generates noise. Correlate with command line and executable path.

Living off the land. Attackers often avoid creating unfamiliar executables. They start trusted system programs such as PowerShell or `cmd.exe` and use them to perform actions. The tree looks normal, but the command line is malicious. This is why command-line logging matters as much as the tree. See [[Suspicious-Process-Behavior]] and [[Windows-Process-PowerShell]].

> [!warning]+
>
> Do not block a process solely because its parent is unusual. Some legitimate installers and updaters have surprising trees. Build rules from observed baselines and test them in a lab before deployment.

## Practical Inspection

Linux process tree from a live system:

```bash
pstree -aps $$
```

`pstree` prints processes as a tree. The `-a` flag shows command-line arguments, `-p` shows process identifiers, and `-s` shows parents of the selected process. The argument `$$` selects the current shell. The expected output is a tree with the shell and its ancestors and children. Install the psmisc package if the command is missing.

Windows process tree with PowerShell:

```powershell
Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name, CommandLine |
    Format-Table -Wrap -AutoSize
```

`Get-CimInstance Win32_Process` reads process data from Windows Management Instrumentation. `Select-Object` keeps the process identifier, parent identifier, name, and command line. `Format-Table` renders a table and `-Wrap` prevents long command lines from being cut. The expected output is a table of processes. Reading WMI data usually needs no elevation. Some command lines may be empty for protected processes.

To build a simple parent map for analysis, see the scripted approach in [[Process-Tree-Python]] and [[Suspicious-Process-Python]]. Those notes explain how to turn raw rows into a navigable tree and flag unusual chains.

## Advanced Perspective

Linux cgroups (kernel features that limit and account for resources, covered in [[Cgroups-Process]]) create a second hierarchy independent of the process tree. A process can belong to a cgroup that is unrelated to its parent. Similarly, namespaces give a process a different view of the tree than the host sees. Modern analysis therefore tracks multiple hierarchies: parentage, cgroup membership, namespace membership, and session.

Windows introduces the concept of a Protected Process Light, where a process has a protection level that limits who can open it. Even a privileged process may be unable to inspect a protected one. This affects tree analysis because command lines of protected processes may be unavailable. See [[Protected-Processes]].

Research into detection has moved from static parent rules to behavioural graphs. A graph combines processes, files, network connections, and registry changes over time. A chain is scored by how rare and how meaningful each edge is. This approach reduces false positives from unusual but harmless parentage. It also requires more telemetry and careful privacy handling.

Another advanced topic is the reparenting trick used to break forensic continuity. If a malicious child is reparented to a system process, an analyst looking only at the live tree may attribute it wrongly. Event logs with creation timestamps and creator identifiers remain the authoritative source. This is why endpoint tools forward process creation events to a central store quickly.

## Historical Background

Unix made the parent-child relationship a first-class idea from the beginning. The combination of fork, exec, and wait gave shells a clean way to run commands and collect results. The process tree was a natural consequence, and tools such as `ps` eventually gained tree display options. Because early Unix systems were small, the tree was easy to inspect and reason about.

Windows took a different path. Its process manager created a process object and recorded the creator as an attribute. The tree was not as visible to ordinary users in early versions, but the kernel always knew it. Security products later used kernel callbacks to report the creator at the moment of creation, which made the tree useful for detection.

Modern endpoint tools treat the tree as evidence rather than truth. Incident reports showed that attackers could produce misleading trees, so vendors added command lines, executable hashes, logon sessions, and network connections to the same graph. The historical lesson is that a simple structural fact becomes less reliable as adversaries learn to shape it.

## Common Mistakes and Misconceptions

The first mistake is reading a live tree as a complete history. A live tree shows current parent pointers, not creation events. If a parent exited, the child may appear under an adoptive parent. Use event logs when you need the original creator.

The second mistake is treating the process with the highest position in the tree as the most important. In a long-running system, the root of a tree may be an init process that adopted many unrelated orphans. Depth in a tree does not imply control or importance.

The third mistake is assuming that siblings trust each other. Two children of the same shell are isolated processes. They may share a user identity and environment, but neither can read the other's memory without a specific mechanism. Shared identity and shared memory are different things.

The fourth mistake is confusing a process tree with a cgroup hierarchy. The tree describes who created whom. A cgroup describes how resources are limited and accounted. A process can be moved between cgroups without changing its parent. Both hierarchies matter, and they often disagree.

> [!note]+
>
> Parent identifiers are most useful when combined with a timestamp. A parent identifier that is correct at creation may become misleading later.

## Additional Lab Exercise

In an isolated Linux virtual machine, start a shell script that launches three child processes, then have the script exit while one child continues running. Observe with `ps -eo pid,ppid,comm --forest` how the surviving child is reparented. Compare the live view with an audit record of the original exec if auditing is enabled. On a Windows lab virtual machine, start Notepad from PowerShell and inspect the parent identifier with `Get-CimInstance`, then repeat from Explorer and compare. Clean up all test processes afterwards.

## Defensive Recommendations

Build detection rules that use the tree as one signal among several. Combine parent identifier with executable path, command line, and start time. A rare parent-child pair is more meaningful when the child path is also unusual.

Keep creation events in a central store. Live trees change; recorded events do not. When investigating an incident, reconstruct the tree from events with timestamps rather than from a current process listing.

Baseline common trees for your environment. Learn which parents normally launch shells, script interpreters, and network tools on your systems. Deviations from that baseline are more useful than generic rules copied from a public source.

Treat reparenting as expected. Do not alert on a process whose parent changed after its creator exited. Check whether the new parent is the system reaper or a container subreaper before treating the change as suspicious.

> [!note]+
>
> A process tree answers who created whom. It does not answer whether the creation was authorised. Pair it with identity and policy data.

When you review a tree, start from the process that concerns you and walk upward. Note each ancestor and ask whether the chain makes sense for the workload. Then walk downward and list what the process created. This two-direction walk turns a flat list of processes into a story. It is the same method used in [[Process-Tree-Analysis]] and in the scripted approaches in [[Process-Tree-Python]].

## Review Checklist

When building or tuning a detection that uses process trees, ask these questions.

- Does the rule use recorded creation events rather than a live snapshot?
- Is the parent identifier combined with command line and executable path?
- Has reparenting been accounted for?
- Are common legitimate trees baselined for the environment?
- Is the rule tested against benign software before deployment?
- Does the rule survive a process restart with a new identifier?

These questions turn a fragile structural rule into a robust behavioural signal.

## Summary

Parent-child relationships form at creation and can change later. Linux uses a parent pointer that reparenting can modify; Windows records the creator at creation. Children inherit credentials, descriptors, environment, and limits, which makes the fork-and-exec window a security opportunity. Process trees help detection but can be distorted by reparenting, spoofing, and trusted-system abuse. Use `pstree`, `ps --forest`, and `Get-CimInstance` to inspect them, and corroborate with command lines and event logs. Scripted analysis is covered in the process tree notes.

## References

- [fork(2) — Linux manual page](https://man7.org/linux/man-pages/man2/fork.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [prctl(2) — Linux manual page](https://man7.org/linux/man-pages/man2/prctl.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [pstree(1) — Linux manual page](https://man7.org/linux/man-pages/man1/pstree.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [CreateProcessA function — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessa) — Microsoft. Accessed 2026-11-25.
- [Win32_Process class — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-process) — Microsoft. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: T1055 Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-25.
