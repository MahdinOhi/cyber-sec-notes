---
title: Process States and Lifecycle in the Operating System
aliases:
  - Process States and Lifecycle OS
  - Process Lifecycle
tags:
  - operating-system-security
  - process-security
  - lifecycle
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process States and Lifecycle in the Operating System

> [!info]+ Key idea
>
> A process moves through a fixed set of states from creation to termination, and the kernel controls every transition. Knowing these states lets you interpret process listings, understand hangs and zombies, and see where an attacker can interfere with a running program.

## Introduction

A process is not static. It is created, it waits for CPU time, it runs, it waits for events, and eventually it ends. The kernel tracks the current condition of every process in a field called the process state. The state tells the scheduler whether the process is ready to run, is currently running, or is blocked waiting for something.

Understanding the lifecycle is a practical skill. When a system feels slow, you look at process states to see whether many processes are waiting. When a process will not exit, you look at its state to see whether it is stopped or stuck. When a defender hunts for malware, a process that appears and disappears quickly, or a process stuck in an unusual state, can be a clue.

This note explains the states, the transitions between them, and the security meaning of each. It covers Linux and Windows terminology and shows how to inspect states with commands.

## The Basic States

Most operating systems use a small set of fundamental states. The names differ between Linux and Windows, but the ideas are the same.

- New or created. The process object exists but is not yet ready to run. The kernel is still setting up its memory and resources.
- Ready or runnable. The process has everything it needs except CPU time. It is waiting in a run queue for the scheduler to choose it.
- Running. The process is executing instructions on a CPU core. On a machine with several cores, several processes can be running at the same time.
- Waiting or blocked. The process cannot continue until an event occurs, such as data arriving from disk or a network socket, or a timer expiring. It is not consuming CPU time.
- Stopped or suspended. The process has been paused, usually by a signal or by a debugger. It will not run until it is resumed.
- Zombie or terminated. The process has finished executing but some bookkeeping remains. On Unix-like systems, the exit status is kept until the parent collects it.
- Dead. The kernel has removed all traces of the process.

> [!note]+
>
> A process that is waiting is not the same as a process that is slow. A waiting process is idle by design, waiting for an event. A slow process may be running but using CPU inefficiently. Reading the state correctly avoids wrong conclusions during troubleshooting.

## Linux State Letters

Linux exposes process state as a single letter. The `ps` command and the `/proc/<pid>/status` file show it. The most common letters are:

| Letter | Name | Meaning |
|---|---|---|
| R | Running or runnable | On a run queue, either executing or about to execute |
| S | Interruptible sleep | Waiting for an event, can be woken by a signal |
| D | Uninterruptible sleep | Waiting for I/O, cannot be woken by a signal |
| T | Stopped | Paused by a job-control signal or debugger |
| t | Traced | Stopped by a debugger during tracing |
| Z | Zombie | Exited but not yet reaped by the parent |
| X | Dead | Should not be visible in normal listings |
| I | Idle kernel thread | Kernel thread that is idle |

The letter D deserves attention. A process in uninterruptible sleep is usually waiting for disk or network input and output. It cannot be killed with a normal signal until the wait finishes. If a process stays in D state for a long time, it often means a storage problem or a network filesystem that is not responding. Killing such a process may not work, and the process can block a shutdown.

The letter Z also deserves attention. A zombie is not a running program. It holds no memory and executes no code. It is only an entry in the process table that keeps the exit status. A few zombies are harmless. Many zombies point to a programming bug where a parent process does not collect its children.

## The Lifecycle Diagram

The diagram below shows the main transitions. Every node has an identifier and every label is quoted. There are no semicolons in the diagram text. The text after the diagram explains each arrow.

```mermaid
flowchart TD
    A["New process created"] --> B["Ready in run queue"]
    B --> C["Running on CPU"]
    C --> D["Waiting for event"]
    D --> B
    C --> B
    C --> E["Stopped by signal"]
    E --> B
    C --> F["Exit called"]
    F --> G["Zombie holds exit status"]
    G --> H["Parent reaps child"]
    H --> I["Process entry removed"]
```

Reading the diagram: creation leads to the ready state, because a newly built process must wait for the scheduler. From ready, the scheduler may dispatch it to a CPU core, making it running. A running process may give up the CPU for three reasons. It may block on an event and enter waiting; it may be preempted because its time slice ended and return to ready; or it may be stopped by a signal. When the waiting event completes, the process returns to ready. A stopped process resumes to ready. Finally, a running process calls `exit`, becoming a zombie. Once the parent reaps it, the kernel removes the entry.

The transition from running to ready is called preemption (the scheduler forcibly taking the CPU from a process). The transition from running to waiting is called blocking (the process voluntarily giving up the CPU because it cannot continue). Both are normal. A healthy system spends much of its time moving processes between ready, running, and waiting.

## Creation and Termination in Detail

On Linux, a new process begins with `fork`, which copies the calling process, or with `clone`, which gives finer control over what is shared. The child then usually calls `execve` to replace its program image. This two-step design is explained fully in [[Fork-and-Exec-OS]]. On Windows, `CreateProcess` loads a new executable and starts its primary thread in one call.

A process terminates in one of two ways. It can call `exit` explicitly, or it can be terminated by a signal, such as `SIGTERM` or `SIGKILL` on Linux, or by `TerminateProcess` on Windows. When the kernel terminates a process, it closes its file descriptors, frees its memory, and detaches it from its threads. On Linux the process then becomes a zombie until its parent calls `wait`.

The zombie stage exists for a practical reason. Unix-like systems let a parent inspect how its child ended. The exit status, a small integer, tells the parent whether the child succeeded and, sometimes, why it failed. The kernel must keep that value somewhere. The zombie entry is that storage. It is tiny, so a few zombies are not a problem.

Orphaned processes are handled automatically. If a parent exits before its children, the kernel reparents the children to a special process, usually `init` or a modern reaper such as `systemd` on Linux. That new parent calls `wait` and reaps them. On Windows, the process manager cleans up objects when the last handle closes.

> [!warning]+
>
> A process in D state may ignore kill signals. If you must reboot a lab machine with a stuck D-state process, use a clean shutdown first and only force power as a last resort. On real systems, investigate the storage or network cause instead of repeatedly forcing termination.

## Security Meaning of States

Each state has a security angle.

A ready process can be suspended and resumed by another process with the right permissions. On Linux, a process may send `SIGSTOP` to another process it owns or that has the same user identity. An attacker who gains that ability can freeze a security agent. See [[Signals-OS]]. On Windows, process handles carry specific rights such as `PROCESS_SUSPEND_RESUME`, and the access check decides who may use them. See [[Process-Permissions]].

A stopped process is not dead. Malware can stop itself briefly to avoid behaviour-based detection, then resume. Some debuggers stop a process by design. A defender must distinguish legitimate debugging from evasion.

A zombie cannot run code, so it is not itself dangerous. But a flood of zombies can exhaust the process table and deny service to legitimate programs. This is a known denial-of-service pattern in Unix-like systems.

A process that repeatedly crashes and restarts may indicate a faulty service or an attacker testing an exploit. Crash loops are common in malware that fails to gain persistence. Monitoring tools record process creation and exit events, which makes these patterns visible. See [[Suspicious-Process-Behavior]] and [[EDR-Telemetry]].

The transition from waiting to running matters for race conditions. If an attacker can change a file or value while a privileged process is waiting, the process may act on stale or attacker-controlled data when it resumes. This is the classic time-of-check to time-of-use problem, covered in [[Race-Conditions]].

## Practical Inspection on Linux

The `ps` command is the standard way to see states.

```bash
ps -eo pid,ppid,stat,wchan:20,comm
```

Here `-e` selects all processes, `-o` chooses columns, `stat` is the state letter, `wchan` shows the kernel function the process is waiting in, and `comm` is the command name. The `wchan:20` form sets the column width to twenty characters. The expected output is a table. For sleeping processes, `wchan` often shows a function name such as `wait_woken` or `futex_wait`, which hints at what the process awaits.

To watch states change over time:

```bash
top
```

`top` shows a live view, with the state in the `S` column. Press `q` to quit. The header also shows overall statistics such as the number of running and sleeping tasks. A high number of tasks in D state is a strong sign of input and output trouble.

To find zombies:

```bash
ps -eo pid,ppid,stat,comm | awk '$3 ~ /Z/ {print}'
```

`awk` filters rows whose third field matches the letter Z. The expected output is a list of zombie entries with their process identifier and parent identifier. If zombies persist, the parent is not reaping them correctly.

## Practical Inspection on Windows

Windows does not show Linux-style letters, but PowerShell exposes process state through the process object.

```powershell
Get-Process | Select-Object Id, ProcessName, Responding, StartTime
```

`Responding` is a Boolean that indicates whether the process is handling Windows messages. A value of `False` often means the user interface thread is blocked. `StartTime` shows when the process began, which helps spot processes that appeared recently.

For a more detailed view, use the Windows API through PowerShell, or use a tool such as Sysmon to log process creation and exit. Sysmon records an event for every process creation, including the process identifier, parent identifier, command line, and executable hash. See [[Sysmon-Process]].

```powershell
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'; Id=1} -MaxEvents 10
```

`Get-WinEvent` reads event logs. `FilterHashtable` selects the Sysmon operational log and event identifier 1, which is process creation. `MaxEvents` limits the result to ten records. The expected output is a list of recent process creation events. Sysmon must be installed and configured, or this command returns no events.

## Advanced Perspective

At the kernel level, states are implemented through wait queues and the scheduler. A process that blocks on an event is removed from the run queue and placed on a wait queue (a kernel list of tasks waiting for the same condition). When the event occurs, the kernel wakes the tasks by moving them back to the run queue. This design avoids wasting CPU time on processes that cannot proceed.

Linux also has task states that are not shown as simple letters, such as `TASK_KILLABLE`, which is like uninterruptible sleep but can be woken by a fatal signal. Filesystem code uses this state to remain responsive to kill requests while waiting for storage. Modern kernels distinguish many internal states to improve reliability.

Windows uses a similar model with states such as ready, running, standby, terminated, and waiting. The Windows scheduler keeps separate queues per priority and per processor. The object manager and the process manager cooperate so that a process object stays alive while any handle or thread references it. This reference-counting design differs from the Unix zombie approach but solves the same problem: keeping bookkeeping alive until no one needs it.

> [!important]+
>
> State names are an abstraction. The exact internal flags differ between kernel versions. Use the documented names for reasoning, but verify behaviour against the kernel version you are studying.

## Troubleshooting State Problems

Three state problems appear often in practice. The first is a process that never leaves D state. The usual cause is a network filesystem or storage device that is not responding. Because the process cannot be interrupted, the correct response is to fix the underlying input and output path rather than repeatedly sending signals.

The second is a growing pile of zombies. This means a parent is not calling wait for its children. The fix belongs in the parent program, not in the zombies. Killing the parent may cause the kernel to reparent the zombies to a reaper that collects them, but that is a workaround.

The third is a process stuck in T state after a debugging session. A debugger that exits without resuming the target can leave it stopped. Sending `SIGCONT` resumes it. Confirm that the process is not part of a legitimate debugging workflow before interfering.

## Common Mistakes and Misconceptions

A sleeping process is not a failed process. Most processes sleep most of the time because they wait for input. Judging health by the state letter alone leads to wrong conclusions.

A zombie is not a running program. It holds no memory and executes no code. It cannot be killed because it is already dead. It disappears when the parent collects it.

A running process is not necessarily using a full CPU core. The state R means runnable or running. On a multi-core system, several processes may show R while sharing cores over time.

> [!note]+
>
> Combine state with wait channel, CPU usage, and start time before drawing conclusions. Single fields rarely tell the whole story.

## Additional Lab Exercise

In an isolated Linux virtual machine, write a small program that forks a child which exits immediately, then have the parent sleep without calling wait. Observe the child in Z state with `ps`. Terminate the parent and confirm that the zombie is reaped. Next, start a process, stop it with `SIGSTOP`, observe T state, and resume it with `SIGCONT`. Clean up all test processes. Do not try to create a long-lived D-state process on a shared system.

## Summary

Processes move through creation, ready, running, waiting, stopped, and terminated states. Linux exposes these as letters; Windows exposes them through process objects and event logs. Zombies hold exit status until a parent reaps them. D-state processes can resist termination because they are waiting on input and output. Each state has security meaning: suspension, evasion, denial of service, and race conditions all connect to the lifecycle. The commands `ps`, `top`, and `Get-WinEvent` make the states visible in practice.

## References

- [Process states and wake-ups — Linux kernel documentation](https://www.kernel.org/doc/html/latest/scheduler/sched-design-CFS.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [ps(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [signal(7) — Linux manual page](https://man7.org/linux/man-pages/man7/signal.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [Processes and Threads (Windows) — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/procthread/processes-and-threads) — Microsoft. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [Get-WinEvent — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-winevent) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: T1055 Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-25.
