---
title: Process States
aliases:
  - Linux process states
  - task states
tags:
  - linux
  - processes
  - internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process States

> [!info]+ Key idea
>
> A Linux task moves between states such as running, sleeping, stopped, and zombie as it waits for the CPU, for events, or for its parent to collect its exit status. These states appear in `ps` and in `/proc/PID/status` and are essential for diagnosing hung processes.

## Why processes have states

A process is rarely executing instructions continuously. It waits for input, for disk I/O, for a timer, or for another process. The kernel records what each task is doing so the scheduler knows whether it is eligible to run and so an administrator can understand why it is stalled. A task's current condition is its state.

Understanding states lets you answer practical questions. Is a process using CPU or blocked? Did it crash or stop? Why does a terminated process still appear in the process list? Each question has a state-related answer.

## The main states

Linux uses a set of standard state letters, shown by `ps` and exposed in `/proc/PID/status` as fields such as `State`.

| Letter | Name | Meaning |
|---|---|---|
| R | Running or runnable | Executing or waiting in the run queue for a CPU |
| S | Interruptible sleep | Waiting for an event, can be awakened by a signal |
| D | Uninterruptible sleep | Waiting for I/O, cannot be interrupted by a signal |
| T | Stopped | Suspended, typically by a job-control signal |
| t | Traced | Stopped by a debugger using ptrace |
| Z | Zombie | Exited, but parent has not yet collected its status |
| X | Dead | Being removed from the task table, rarely seen |
| I | Idle kernel thread | Kernel thread that is idle |

The distinction between the two sleep states is important. A task in interruptible sleep can be woken by a signal, so it can be terminated. A task in uninterruptible sleep is waiting on a low-level operation, usually disk or network filesystem I/O, and will not process a signal until the operation finishes. A process stuck in state D for a long time usually indicates a storage or driver problem and is difficult to kill.

## Zombie processes

When a process exits, it does not disappear immediately. It becomes a zombie, releasing its memory and most resources but retaining a small entry in the process table with its exit status. The parent is expected to call `wait4` (number 61 on x86-64) or `waitpid` to collect that status. Until it does, the zombie remains.

Zombies do not consume CPU or memory in a meaningful amount, but a parent that never reaps children can accumulate many of them, eventually exhausting the process table. The usual cause is a buggy parent program. Rebooting clears them; fixing the parent prevents recurrence. If the parent exits, children are reparented to process 1 or a subreaper, which reaps them.

> [!note]+ Zombie is not the same as stopped
>
> A stopped process is alive and suspended, and can be continued with a signal. A zombie has already terminated; only its bookkeeping entry remains. Confusing the two leads to the wrong remedy.

## Stopped and traced states

Job control in a shell uses signals to stop and resume processes. Pressing Control-Z typically sends a stop signal, placing the process in state T. The `bg` command resumes it in the background, and `fg` brings it to the foreground. A debugger using the `ptrace` system call stops a process at breakpoints, which appears as state t. These states are normal and intentional.

## State transitions

```mermaid
flowchart TD
    N["New task created by fork or clone"]
    R["R runnable or running"]
    S["S interruptible sleep"]
    D["D uninterruptible sleep"]
    T["T stopped"]
    Z["Z zombie"]
    X["X dead and removed"]

    N --> R
    R --> S
    R --> D
    R --> T
    S --> R
    D --> R
    T --> R
    R --> Z
    Z --> X
```

The diagram shows the common paths. A new task enters the runnable state. It sleeps while waiting, returns to runnable when the event arrives, can be stopped by a signal, and eventually exits to zombie before the parent reaps it and the entry is removed. Not every transition is shown; real kernels have additional wake and trace states.

## Observing states

```bash
# Show state column for all processes
ps -eo pid,ppid,stat,wchan:24,comm | head -n 20

# Show detailed state for the current shell
grep -E '^(Name|State|Pid|PPid|Threads)' /proc/$$/status

# Show the kernel function a process is waiting in
cat /proc/$$/wchan 2>/dev/null; echo

# Find zombie processes
ps -eo pid,ppid,stat,comm | awk '$3 ~ /Z/ {print}'

# Watch a process change state while sleeping
sleep 30 & sleep_pid=$!; ps -o pid,stat,wchan:20,comm -p $sleep_pid; wait $sleep_pid
```

The `ps -eo` command prints state and the wait channel, which is the kernel function the task is waiting in. Reading `/proc/PID/status` shows the state in words. `/proc/PID/wchan` names the wait location. The `awk` filter finds zombies by matching state Z. The final lines start a sleeping process, inspect it, and then wait for it; a sleeping `sleep` process shows state S.

> [!warning]+ Illustrative output
>
> Wait-channel names depend on the kernel version and the specific operation. Do not invent them in a report; capture real values from the lab.

## Security analysis

Process states are useful evidence during incident response. A process in uninterruptible sleep for an unusual length of time may indicate a stuck driver or a filesystem problem. Many zombies point to a misbehaving parent. A process that is stopped unexpectedly may have been interfered with. Processes in a runnable state consuming continuous CPU could be performing brute-force work such as password recovery.

Because state information comes from the kernel through `/proc` and `ps`, an attacker with kernel-level access could hide a process, which is why rootkits are a serious concern. Cross-checking multiple sources, such as `/proc`, audit logs, and connection listings, is good practice.

## Advanced topics

The kernel's internal state flags are richer than the letters shown by `ps`; user-visible letters map to combinations of flags. Wake-ups occur when an event completes, such as data arriving on a socket. The scheduler only considers tasks in runnable state. Tracing tools can record state transitions with timestamps, which helps diagnose latency. Control groups and freezer subsystems can place all tasks in a group into a frozen state, which containers use for checkpointing.

## Common misconceptions

A common misconception is that state S means a process is broken; sleeping is normal for most processes most of the time. Another is that a zombie consumes significant resources; it does not, though many zombies indicate a bug. A third is that killing a process in state D always works immediately; it will not until the underlying I/O completes.

## Related notes

See [[Processes]], [[Threads]], [[Process-Scheduling]], [[Signals-Linux]], [[System-Calls]], and [[Inter-Process-Communication]].

## Sleep states in detail

Most processes spend most of their time asleep. Interruptible sleep, shown as S, means the task is waiting for an event and will respond to a signal. Uninterruptible sleep, shown as D, means the task is waiting on an operation that the kernel believes cannot be interrupted, typically low-level disk or network filesystem I/O. The difference matters operationally: a task in S can be terminated, while one in D will not act until the operation completes.

```bash
# Show sleep states and the wait channel for all processes
ps -eo pid,stat,wchan:28,comm | head -n 20

# Show a sleeping process directly
sleep 120 & lab_pid=$!
ps -o pid,stat,wchan:24,comm -p $lab_pid
kill -TERM $lab_pid

# Look for uninterruptible tasks
ps -eo pid,stat,wchan:24,comm | awk '$2 ~ /D/ {print}' | head -n 10
```

The `wchan` column names the kernel location where the task is waiting. A long-lived D state usually indicates a storage or driver problem. A process stuck this way cannot be killed even with a strong signal, which is a common source of confusion.

## Zombie lifecycle and reaping

A zombie is a process that has exited but whose parent has not yet collected its status. The kernel releases its memory and most resources, retaining only a small task entry and the exit status. The parent retrieves the status with `wait4` or `waitpid`, after which the entry is removed.

```bash
# Find zombies and their parents
ps -eo pid,ppid,stat,comm | awk '$3 ~ /Z/ {print}' | head -n 10

# Show a process's children
ps -o pid,ppid,stat,comm --ppid $$ | head -n 10
```

A few zombies are harmless and short-lived. Many zombies indicate a parent that does not reap children. Because the process table is finite, an accumulation can prevent new processes from starting. The fix is to correct the parent program, not to signal the zombies, which have already terminated and cannot respond.

## Stopped and traced states

A task in state T has been stopped deliberately, usually by SIGSTOP, SIGTSTP, or a job-control action. It can be resumed with SIGCONT. A task in state t is being traced by a debugger using `ptrace`, which stops it at breakpoints. Both states are normal and intentional, but unexpected ones deserve investigation.

```bash
# Demonstrate stop and continue on a lab process
sleep 120 & lab_pid=$!
kill -STOP $lab_pid
ps -o pid,stat,comm -p $lab_pid
kill -CONT $lab_pid
kill -TERM $lab_pid
```

This is the mechanism behind Control-Z, `bg`, and `fg` in an interactive shell. A background process that attempts to read from the terminal receives SIGTTIN and stops, which is why some commands pause unexpectedly when backgrounded.

## Diagnosing a hung process

A systematic approach works better than guessing. First, read the state. If it is R, the task is running or runnable and the problem may be CPU contention or a loop. If it is S, identify the wait channel with `/proc/PID/wchan`. If it is D, suspect storage or a driver. If it is T, check whether a job-control action stopped it. If it is Z, look at the parent. Second, read recent log messages with `journalctl` or `dmesg`. Third, check resource pressure with `free`, `df`, and `iostat`.

```bash
pid=$$  # replace with a lab process identifier
grep -E '^(Name|State|Pid|PPid|Threads)' /proc/$pid/status
cat /proc/$pid/wchan 2>/dev/null; echo
journalctl -b -n 20 --no-pager 2>/dev/null | tail -n 10
```

These steps are read-only and safe. They form the core of a troubleshooting habit that applies equally to a hung service and to a suspicious process found during an investigation.

## Security analysis continued

Process state is evidence. A process that is stopped unexpectedly may have been interfered with by an attacker who wanted to freeze a security agent. A long-running uninterruptible task may indicate a storage attack or a failing device. A high rate of process creation and exit may indicate a brute-force attempt spawning tools repeatedly.

Because state information comes from the kernel, it is more trustworthy than user-space reports, though a kernel-level rootkit can still hide a process. Correlate `/proc` with audit events and connection listings. In an authorized lab, record a baseline of process states, introduce a harmless test process, and verify that you can find it and explain its state.

## Summary and study path

Process states describe what a task is doing: running, sleeping, stopped, or zombie. They appear in `ps` and `/proc/PID/status` and are the first thing to check when diagnosing a hung process. Continue with [[Processes]], [[Process-Scheduling]], [[Signals-Linux]], and [[System-Calls]].

## State information across tools

The same state is reported in several places, and learning to cross-check them builds confidence. The `STAT` column of `ps` gives a compact letter. `/proc/PID/status` gives a human-readable word such as "Sleeping" or "Zombie". `/proc/PID/stat` gives a character in a field used by scripts and tools such as `top`. When these disagree, it is usually because the process changed state between reads, which is normal.

```bash
pid=$$
ps -o pid,stat,comm -p $pid
grep -E '^State' /proc/$pid/status
awk '{print "stat field 3:", $3}' /proc/$pid/stat
```

The `awk` command prints the third field of `/proc/PID/stat`, which is the state character. Reading the same fact from three sources makes the model clear and is a useful habit when writing parsers.

## Why uninterruptible sleep cannot be skipped

The D state exists because some operations cannot be abandoned safely. If a process is in the middle of a disk write and the kernel let a signal terminate it at an arbitrary point, the filesystem could be left inconsistent. The kernel therefore marks the wait as uninterruptible and delays the signal until the operation completes. This is a correctness choice, not an oversight.

It becomes a problem when a device hangs. Because the operation never completes, the task cannot be killed, and any process depending on it also stalls. The remedy is to fix or reset the underlying device, not to send stronger signals. In a lab, forcing this state is difficult without a broken device, so study it through documentation and by observing that normal D states are brief.

## Orphan adoption and subreapers

When a parent exits, its children are reparented. By default process 1 adopts them, but a process can call `prctl` with the PR_SET_CHILD_SUBREAPER option to become a subreaper for its descendants. Container init processes use this to reap orphaned children inside the container instead of leaving them for the host's process 1. This is why a container that runs a proper init process handles child processes more cleanly than one that runs a single application directly.

```bash
# Look at the ancestry of a process chain
ps -o pid,ppid,stat,comm --forest | head -n 20

# Confirm process 1 and whether it is a subreaper
ps -p 1 -o pid,comm,args
```

The forest view shows parent-child chains. A process whose parent has exited appears under process 1 or under a subreaper. Understanding this prevents confusion when a process's parent seems unrelated to how it was started.

## Process state in automation

Scripts often need to wait for a process to finish or to check whether it is still alive. The `kill -0` command checks for existence without sending a real signal, which is a common idiom. A zombie still exists by this test, so a script that wants a live process must also check the state.

```bash
sleep 60 & lab_pid=$!
if kill -0 $lab_pid 2>/dev/null; then echo "process exists"; fi
ps -o pid,stat,comm -p $lab_pid
kill -TERM $lab_pid
wait $lab_pid 2>/dev/null || true
if kill -0 $lab_pid 2>/dev/null; then echo "still exists"; else echo "reaped"; fi
```

The sequence shows the difference between an existing process and a reaped one. After `wait`, the entry is gone and `kill -0` fails. This matters in automation that starts and stops workers.

## Current status continued

Process states are a stable part of the kernel model, though user-visible letters map to internal flag combinations that can change. The six states described here cover almost everything an administrator or analyst will see. Continue with [[Processes]], [[Process-Scheduling]], [[Signals-Linux]], and [[System-Calls]].

## References

- [ps(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [wait(2) — Linux manual page](https://man7.org/linux/man-pages/man2/wait.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [kill(1) — Linux manual page](https://man7.org/linux/man-pages/man1/kill.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Kernel Documentation: sched states](https://docs.kernel.org/scheduler/) — Linux kernel community, current. Accessed 2026-11-25.
- [The Linux Programming Interface](https://man7.org/tlpi/) — Michael Kerrisk, current. Accessed 2026-11-25.
