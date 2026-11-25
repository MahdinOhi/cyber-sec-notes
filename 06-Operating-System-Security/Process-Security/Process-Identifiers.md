---
title: Process Identifiers in the Operating System
aliases:
  - Process Identifiers
  - PID and PPID
tags:
  - operating-system-security
  - process-security
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Identifiers in the Operating System

> [!info]+ Key idea
>
> A process identifier is a number the kernel uses to name a process. It is a label, not a secret and not a permission, but it is the key that links processes into trees, logs, and monitoring records.

## Introduction

Every process has a number called a process identifier, usually shortened to PID. The kernel assigns it when the process is created and uses it to find the process in internal tables. Users see it in process listings, and security tools include it in nearly every event record.

Related identifiers add context. The parent process identifier, abbreviated PPID, names the process that created this one. The thread identifier, abbreviated TID, names an individual thread. The process group identifier and session identifier group related processes for signal delivery and job control. On Linux, namespaces (kernel features that isolate resources, covered in [[Linux-Namespaces-Process]]) allow the same process to have different identifiers in different contexts.

Understanding identifiers helps you read logs, build process trees, and avoid a common mistake: treating an identifier as proof of identity. Numbers can be reused after a process exits, and an attacker can present a misleading name. This note explains the identifier types, their lifecycle, and their security meaning.

## Linux Identifier Types

Linux maintains several numeric identifiers for each task.

- PID is the process identifier. It is unique among currently visible processes.
- TGID is the thread group identifier. All threads in one process share the TGID, which equals the PID of the thread group leader.
- TID is the thread identifier. Each thread has its own TID. For the main thread, TID equals PID.
- PGID is the process group identifier. It groups processes for job control and signal delivery.
- SID is the session identifier. It groups process groups, usually tied to a login session.
- PPID is the parent process identifier.

The relationship between PID and TGID is a frequent source of confusion. In Linux, `getpid` returns the TGID, while `gettid` returns the TID. A multi-threaded program shows one PID in `ps` but several TIDs under `/proc/<pid>/task/`.

```bash
ps -eLf | head -20
```

`ps -eLf` lists every thread on the system. The `-L` flag adds thread information, and the `LWP` column shows the thread identifier. The expected output is a table with more rows than a normal process listing, because each thread gets a row. The `head` command limits output. This is safe to run without privilege.

To see the identifiers of the current shell:

```bash
echo "shell pid=$$"
grep -E '^(Pid|PPid|NSpid)' /proc/self/status
```

`$$` is the shell's process identifier. The `grep` reads the process status file and shows the process identifier, parent identifier, and namespace identifiers. The expected output is a few labeled numbers.

## Identifier Lifecycle

Linux assigns PIDs from a limited numeric range. The maximum is set by the `/proc/sys/kernel/pid_max` file. When the numbers are exhausted, allocation wraps or fails depending on kernel behaviour. Most systems use a maximum of 4194304 on 64-bit kernels, but embedded systems may be much lower.

```bash
cat /proc/sys/kernel/pid_max
```

The expected output is a single number. Reading needs no privilege; writing it needs root and is not recommended outside a controlled lab.

Identifiers are recycled. When a process exits and is reaped, its PID eventually becomes available again. This recycling has a security consequence: a PID seen in a log yesterday may refer to a completely different process today. Detection rules must not assume that a PID is stable over long periods. Correlate with start time and executable path.

The PID namespace feature changes this picture. Inside a PID namespace, processes see identifiers that start from one, and the same real process can have different PIDs in different namespaces. A container sees a small and simple PID space, while the host sees the full set. Security tools running on the host must map between the two. See [[Linux-Namespaces-Process]].

Windows uses process identifiers and thread identifiers too, with similar reuse behaviour. The Windows kernel assigns identifiers from a global space. Sysmon events include both the process identifier and a globally unique identifier for the event, which helps avoid confusion when PIDs repeat.

## Process Groups, Sessions, and Job Control

A process group is a set of processes that share a PGID. Shells use process groups to manage pipelines. When you run `cat file | grep text`, both commands belong to one process group. A signal sent to the group reaches both.

A session is a collection of process groups with a session leader. A login shell usually creates a session. Sessions matter for terminal control and for daemon behaviour. A daemon (a background service) typically calls `setsid` to detach from a controlling terminal.

From a security view, groups and sessions let an attacker signal many related processes at once. They also help defenders understand scope. If one process in a group is malicious, sibling processes may be part of the same activity. See [[Signals-OS]].

```bash
ps -eo pid,ppid,pgid,sid,comm | head -20
```

This command shows process identifier, parent identifier, process group, session, and command name. The expected output is a table. Notice that related commands in a pipeline share a PGID.

## Identifiers in Monitoring and Logs

Nearly every process event record contains identifiers.

Sysmon event identifier 1 records the process identifier and the parent process identifier for a new process. Windows Security event 4688 does the same. Linux audit records include the process identifier and often the parent. Endpoint detection tools build process trees from these fields. See [[Sysmon-Process]], [[Windows-Event-Logs-Process]], and [[Process-Tree-Analysis]].

The parent identifier is powerful but imperfect. On Linux a process can change its reported parent in certain circumstances, and a long-running parent may exit, leaving the child reparented. On Windows the parent recorded at creation is reliable at that instant, but handle-based operations can still let a different process influence the child. Defenders therefore combine parent data with command line, executable path, and timing.

Malware authors know that analysts trust parent-child relationships. A common evasion is to start a trusted system process so that the tree looks normal. Some techniques set the parent of a new process to a trusted one, a behaviour documented in MITRE ATT&CK as process injection and parent-child spoofing variants. This is why identifier data must be corroborated.

> [!note]+
>
> An identifier names a process at a moment in time. It does not prove that the process is the program it claims to be. Always pair identifiers with the executable path, hash, and command line.

## Security Meaning of Identifier Handling

Several security topics connect to identifiers.

Identifier reuse enables confusion. An attacker who knows that a monitoring rule watches a specific PID cannot reliably use that PID, because allocation is unpredictable. Conversely, a defender who records only a PID may misattribute an event after reuse. Include start time in records.

Namespace remapping complicates containment. A process inside a container may see its PID as one, while the host sees it as several thousand. Security agents running outside the namespace must translate. Misconfiguration can cause an agent to inspect the wrong process. See [[Cgroups-Process]] for the related resource view.

Privilege is not attached to the identifier. A process with PID 1000 has exactly the permissions its credentials grant. Changing a number does not change authority. This is a common beginner misconception. Authority lives in credentials and tokens, covered in [[Process-Credentials-Process]] and [[Windows-Access-Tokens-Process]].

Identifier spoofing at the naming level. On Linux a process can change the title shown in process listings by writing to its own command-line memory area or by setting `argv[0]`. The identifier stays correct, but the name misleads. This is the basis of process masquerading, discussed in [[Process-Masquerading]].

## Practical Exercises

Perform these in an isolated lab virtual machine.

1. Create a background process and record its identifier:

```bash
sleep 300 &
echo $!
```

`$!` expands to the identifier of the most recent background job. The expected output is a number.

2. Confirm the process exists and find its parent:

```bash
ps -o pid,ppid,stat,comm -p $(echo $!)
```

`-p` selects the given identifier. The expected output is a header and one row. The parent should be the shell.

3. Watch identifier reuse in a controlled way:

```bash
sleep 1 & p1=$!; wait $p1; sleep 1 & p2=$!; echo "first=$p1 second=$p2"
```

This starts a short process, waits for it, then starts another. The two identifiers may differ; on some systems the second reuses the first. The expected output is two numbers. Do not assume a specific result, because allocation depends on kernel state.

4. On Windows, list process identifiers with PowerShell:

```powershell
Get-Process | Sort-Object Id | Select-Object -First 10 Id, ProcessName, StartTime
```

The expected output is a table of ten processes sorted by identifier. `StartTime` helps disambiguate reused identifiers.

## Advanced Perspective

The kernel stores process identifiers in a hash table or radix tree for fast lookup. System calls such as `kill` and `waitpid` take an identifier and resolve it to a task structure. During resolution the kernel checks that the caller has permission to signal or inspect the target. This check uses the caller's credentials and the target's credentials, not the numeric identifier itself.

Linux PID namespaces assign identifiers per namespace using a structure that maps a task to one number per level. Nested containers create nested mappings. The `NSpid` field in `/proc/<pid>/status` shows the identifiers at each namespace level. Reading it teaches how containment stacks.

Windows identifiers are also used as handle table keys. A process handle (a reference to a process object) carries an access mask that decides which operations are allowed. Possessing a PID does not grant a handle; a program must open the process and pass an access check. This design is stronger than a model where knowing a number is enough. See [[Process-Permissions]].

Research and incident response emphasise correlation over identifiers. Analysts track a chain of events using a tuple: process identifier, start time, executable path, and session or logon identifier. Dropping any element weakens the analysis, especially in long-lived systems where reuse is common.

## Historical Background

Process identifiers date from the first time-sharing systems, which needed a compact way to name tasks in tables and commands. Early Unix used a small integer arena and reused numbers quickly. That behaviour was acceptable because systems were small and interactive sessions were short. As systems grew and logs became permanent, reuse became an analytical problem. A number in a log from months ago might now name an unrelated process.

The introduction of threads forced a distinction between the process identifier and the thread identifier. Linux solved this with the thread group identifier, so all threads in one process appear under one process number. Windows kept separate process and thread identifier spaces. Both designs let tools show a stable process name while tracking individual execution flows.

Namespaces changed the picture again. A container needs to believe it starts at process identifier one, while the host must still identify the real process. The kernel now maps one task to several identifiers, one per namespace level. Defenders working across host and container boundaries must translate between them. This is a practical reason to record namespace information with process events.

## Common Mistakes and Misconceptions

The most common mistake is treating a process identifier as a credential. Knowing a number does not grant access. On Linux, signal and inspection calls use the number but then apply a credential check. On Windows, a program must open a process and pass an access check to obtain a handle. Authority lives in credentials and tokens, not in identifiers.

A second mistake is assuming identifiers are unique forever. They are unique only among currently visible processes. Reuse is normal. Include start time in any record that must distinguish two processes with the same number.

A third mistake is ignoring namespaces. A process identifier inside a container is not the same as the host view. A security tool that reads identifiers from inside a container may produce records that do not match host logs.

A fourth mistake is trusting a process name shown in a listing. A program can change the name it displays. The identifier remains correct even when the label is false. Pair the identifier with the executable path and hash.

> [!important]+
>
> Use a tuple for correlation: identifier, start time, executable path, and session or logon identifier. Any single field can be misleading.

## Troubleshooting Identifier Confusion

When two tools disagree about a process, check three things. First, confirm that both tools observe the same namespace; host and container tools do not. Second, check whether the process was restarted, which produces a new identifier for the same program. Third, check whether the parent exited and the child was reparented, which changes the parent identifier without changing the child.

If a log refers to an identifier that no longer exists, do not treat that as evidence of deletion by an attacker. Normal exit and reuse explain most cases. Look for the process start event with the same path and command line to continue the investigation.

## Defensive Recommendations

Log identifiers with timestamps and executable paths. A number without a time and a path is nearly useless after reuse has occurred.

Normalise identifiers across namespaces before correlation. If your environment uses containers, decide whether your records use host identifiers or namespace identifiers, and document the choice.

Avoid rules based on a single identifier. A rule that flags a specific process identifier will eventually fire on an unrelated process because numbers are recycled. Rules should describe behaviour and identity, not a number.

Use the process identifier as a join key within a short time window. Correlating events that share an identifier within seconds is reliable; correlating across days is not.

## Review Checklist

Use these questions when designing any system that records process identifiers.

- Is a start time stored with every identifier?
- Are namespace identifiers recorded where containers are in use?
- Is the identifier used only within a short correlation window?
- Are rules based on behaviour rather than a fixed number?
- Is the executable path stored with the identifier?
- Is the logon or session identifier included where available?

Following this list prevents the most common analytical errors caused by identifier reuse and namespace remapping.

## Summary

Process identifiers name processes for the kernel and for logs. Linux also has thread group, thread, process group, and session identifiers; Windows has process and thread identifiers with similar reuse rules. Identifiers are recycled, namespace-dependent, and not proof of identity. Monitoring systems build trees from parent identifiers but must corroborate with paths, hashes, and start times. Exercises with `ps`, `$!`, and `Get-Process` make the concepts concrete. Real authority lives in credentials and tokens, not in numbers.

## References

- [getpid(2) — Linux manual page](https://man7.org/linux/man-pages/man2/getpid.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [pid_namespaces(7) — Linux manual page](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [ps(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [Process and Thread Identifiers (Windows) — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/procthread/process-and-thread-ids) — Microsoft. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [Get-Process — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: T1055 Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-25.
