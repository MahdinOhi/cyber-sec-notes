---
title: Linux Process Monitoring Lab
aliases:
  - Linux Process Inspection Lab
  - procfs Monitoring Exercise
tags:
  - operating-system-security
  - process-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Process Monitoring Lab

> [!info]+ Key idea
>
> Linux exposes process state through the `/proc` filesystem, and tools such as `ps`, `top`, `pidstat`, `lsof`, and `strace` are different views of that same data. In this lab you run a harmless workload and inspect it from several angles so you can tell which tool answers which question.

## Title and Objective

This lab is titled "Monitoring a Linux process from user space". Its objective is to build a practical inspection workflow. You will start a controlled workload, identify it by command line, measure its CPU and memory use, list its open files and sockets, read its kernel-exposed state, and trace its system calls for a few seconds.

By the end of this lab you will be able to:

1. Locate a process by name, parent, user, or command line.
2. Interpret the columns of `ps` and `top` that matter for security work.
3. Read process state, threads, and capability fields from `/proc`.
4. List open files and network sockets with `lsof`.
5. Attach `strace` to a process you own and explain the resulting calls.

The theory behind this lab is in [[Linux-proc-Process]], [[ps-top-htop-lsof]], [[strace]], and [[Process-Monitoring-Architecture]].

## Difficulty

Intermediate. No code is complex, but you must correlate output from several tools.

## Learning Outcomes

After this lab you can choose the right tool for a given question, explain why process state comes from the kernel rather than from each utility, recognise common `stat` state letters, and describe the limits of short-term tracing. You can also explain why monitoring your own process is safe while attaching to arbitrary processes is not.

## Prerequisites

- An Ubuntu 24.04 LTS VM with snapshot support.
- Python 3.11 or newer.
- `procps`, `lsof`, `sysstat`, and `strace` packages.
- Completion of [[Process-Tree-Lab]] is helpful.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `ps` | Snapshot of processes with identifiers and state | `ps --version` |
| `top` | Live view of CPU, memory, and process state | `top -v` |
| `pidstat` | Per-process CPU and I/O statistics over time | `pidstat -V` |
| `lsof` | List files and sockets held by a process | `lsof -v` |
| `strace` | Trace system calls made by a process | `strace --version` |
| `/proc` | Kernel-provided process filesystem | `ls /proc/self` |

Install everything inside the VM with `sudo apt install procps lsof sysstat strace python3`.

## Lab Environment

> [!warning+] Monitor only lab processes
>
> Take a snapshot named `procmon-clean`. Attach `strace` only to the process identifier printed by the lab workload. Do not trace system services or other users' processes. All output shown is illustrative and was not generated in the writing environment; values such as CPU percentage and file descriptor numbers will differ.

Work in `~/oslabs/process-monitor`. The workload writes to a local file and sleeps; it opens no network connection.

## Initial Configuration

Prepare the directory and start the workload:

```bash
# Purpose: create the lab directory and verify tools.
mkdir -p ~/oslabs/process-monitor
cd ~/oslabs/process-monitor
for tool in ps top pidstat lsof strace; do command -v "$tool"; done
python3 --version
```

## Safety Requirements

- Run the workload and all monitoring commands as the same ordinary user.
- Use `timeout` with `strace` so the trace cannot run indefinitely.
- Do not use `sudo` to attach to processes you did not start.
- Do not modify `/proc` entries; they are a read-only view for this lab.
- Treat all identifiers, percentages, and descriptors in sample output as illustrative.

## Step-by-Step Procedure

1. Create `workload.py` from the Commands and Scripts section.
2. Start it in the background and save the printed process identifier.
3. Find it again using `ps` and a command-line filter, confirming you can locate it without the saved identifier.
4. Read the `STAT`, `UID`, `PPID`, and command columns with a custom `ps -o` format.
5. Run a single batch of `top` for that identifier and record CPU and memory values.
6. Run `pidstat` for three one-second intervals.
7. List open files and the working directory with `lsof -p`.
8. Read `/proc/<pid>/status`, `/proc/<pid>/cmdline`, and `/proc/<pid>/task`.
9. Trace system calls for five seconds with `strace` and identify repeated write calls.
10. Stop the workload and confirm no lab process remains.

## Commands and Scripts

Save this as `workload.py`:

```python
import os
import time

print("workload pid={}".format(os.getpid()), flush=True)
handle = open("workload.log", "a", buffering=1)
for cycle in range(60):
    handle.write("cycle {} at {}\n".format(cycle, int(time.time())))
    time.sleep(1)
handle.close()
```

Start it and collect observations:

```bash
# Purpose: start the workload and capture its identifier.
python3 workload.py > workload-out.txt &
PID=$!
sleep 2
cat workload-out.txt

# Purpose: locate the process by command line rather than by saved identifier.
ps -eo pid,ppid,user,stat,pcpu,pmem,cmd | grep '[w]orkload.py'

# Purpose: show only the security-relevant columns for the known identifier.
ps -o pid,ppid,user,stat,etime,cmd -p "$PID"

# Purpose: take one batch snapshot of top for the process.
top -b -n 1 -p "$PID" | tail -n 4

# Purpose: sample CPU and I/O three times at one-second intervals.
pidstat -p "$PID" 1 3

# Purpose: list open files, the current directory, and the executable.
lsof -p "$PID" | grep -E 'cwd|txt|workload.log'

# Purpose: read kernel exposed state and thread list.
grep -E '^(Name|State|Uid|Gid|Threads|CapEff):' "/proc/$PID/status"
tr '\0' ' ' < "/proc/$PID/cmdline"; echo
ls "/proc/$PID/task"

# Purpose: trace system calls for five seconds with an automatic stop.
timeout 5 strace -f -tt -e trace=write,openat,close -p "$PID" -o trace.txt
grep -c 'write' trace.txt
head -n 8 trace.txt

# Purpose: stop the workload cleanly.
kill "$PID"
wait "$PID" 2>/dev/null
```

`timeout` prevents the trace from continuing after five seconds. `-f` follows threads, and `-e trace` restricts the output to a few call types.

## Expected Output

Illustrative identification output:

```text
$ ps -eo pid,ppid,user,stat,pcpu,pmem,cmd | grep '[w]orkload.py'
23412 23110 labuser S  0.0  0.1 python3 workload.py
```

Illustrative `ps -o` output:

```text
  PID  PPID USER    STAT ELAPSED CMD
23412 23110 labuser S      00:00:12 python3 workload.py
```

The `STAT` value `S` means interruptible sleep, which is expected for a program that calls `sleep`. Other common letters are `R` for running, `D` for uninterruptible sleep, `Z` for zombie, and `T` for stopped.

Illustrative `top` tail:

```text
  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
23412 labuser   20   0   11248   7120   3980 S   0.0  0.1   0:00.07 python3
```

Illustrative `pidstat` output:

```text
Linux 6.8.0-generic (ubuntu-vm)  11/25/2026  _x86_64_  (2 CPU)

12:04:10 PM   UID       PID    %usr %system  %guest    %CPU   CPU  Command
12:04:11 PM  1000     23412    0.00    0.00    0.00    0.00     1  python3
12:04:12 PM  1000     23412    0.00    1.00    0.00    1.00     1  python3
12:04:13 PM  1000     23412    0.00    0.00    0.00    0.00     0  python3
```

Illustrative `lsof` excerpt:

```text
COMMAND   PID    USER   FD   TYPE DEVICE SIZE/OFF   NODE NAME
python3 23412 labuser  cwd    DIR  8,1     4096 131090 /home/lab/oslabs/process-monitor
python3 23412 labuser  txt    REG  8,1  2200110 132004 /usr/bin/python3.12
python3 23412 labuser    3w   REG  8,1      180 131210 /home/lab/oslabs/process-monitor/workload.log
```

Illustrative `/proc` status excerpt:

```text
Name:   python3
State:  S (sleeping)
Uid:    1000    1000    1000    1000
Threads:        1
CapEff: 0000000000000000
```

Illustrative `strace` excerpt:

```text
12:04:20.112345 write(3, "cycle 18 at 1764072260\n", 23) = 23
12:04:21.113012 write(3, "cycle 19 at 1764072261\n", 23) = 23
12:04:22.113701 write(3, "cycle 20 at 1764072262\n", 23) = 23
```

All numbers, timestamps, and sizes are examples. The teaching point is that each tool reveals a different layer of the same process.

## Technical Explanation

Processes exist in kernel memory. The kernel exposes their state through a virtual filesystem mounted at `/proc`. Each process has a directory named after its identifier, and files inside contain structured text. Utilities do not maintain their own copy of process state; they read these files and format them. This is why `ps` and `top` can disagree slightly when sampled at different moments even though they use the same source.

The `/proc/<pid>/status` file summarises identifiers, memory accounting, thread count, and capability sets. `/proc/<pid>/cmdline` contains the original argument vector with null separators, which is why the lab uses `tr` to display it. `/proc/<pid>/task` lists one directory per thread, which is how you can tell a single-threaded process from a multi-threaded one.

`strace` uses the `ptrace` system call to observe another process's system calls. It reports the call name, arguments, and return value. In the lab the repeated `write` calls match the program's loop. Tracing is intrusive and slows the target, so it is suitable for short diagnostic windows rather than continuous monitoring.

```mermaid
flowchart TD
    K["Kernel task structures"] --> P["procfs files under /proc/pid"]
    P --> PS["ps snapshot view"]
    P --> TOP["top live view"]
    P --> PIDSTAT["pidstat time series"]
    P --> LSOF["lsof file and socket view"]
    K --> PTRACE["ptrace system call interface"]
    PTRACE --> STRACE["strace call by call view"]
```

## Security Analysis

A monitoring workflow should answer four questions: what is running, who owns it, what resources it uses, and what it is doing. `ps` answers the first two, `top` and `pidstat` the third, and `lsof` plus `strace` the fourth. An analyst who relies on only one tool misses context. For example, a process name can be misleading, but its executable path in `lsof` and its command line in `/proc` are harder to fake.

State letters have security meaning. A long-lived `D` state can indicate blocked storage or a hung driver. A `Z` state is a zombie waiting to be reaped and is usually a programming or supervision problem. A process that repeatedly changes state or spawns many short-lived children may be a loop or a sign of malicious activity.

There are limits. `/proc` shows current state, not history, so past behaviour needs audit logs or telemetry. `strace` requires the same user or elevated privileges and changes timing. Rootkits can hide processes by tampering with kernel data structures, so a defender should compare multiple sources and use kernel-level integrity tools where available. Theory on durable telemetry is in [[Windows-Event-Logs-Process]] and the Sysmon labs in this chapter.

## Verification

- The workload identifier found by `ps` matches the one printed by `workload.py`.
- `ps -o` shows state `S` while the workload sleeps.
- `top` and `pidstat` both show low CPU use for the sleeping workload.
- `lsof` shows `workload.log` open for writing.
- `/proc/<pid>/status` reports one thread and the expected user identifiers.
- The trace contains repeated `write` calls to file descriptor 3.
- After `kill`, `pgrep -af workload.py` returns nothing.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `pidstat: command not found` | `sysstat` not installed | Install it inside the VM with `sudo apt install sysstat` |
| `strace: ptrace: Operation not permitted` | Target owned by another user or restricted kernel | Trace only your own lab process inside the VM |
| Trace file is empty | Process exited before attach or did no traced calls | Restart the workload and trace immediately |
| `lsof` shows no `txt` entry | Command filtered too aggressively | Remove the `grep` filter and inspect the full listing |
| `cmdline` prints no spaces | Null separators are not converted | Pipe through `tr '\0' ' '` as shown |
| `kill` leaves a zombie | Parent has not reaped it yet | Wait a moment or terminate the parent shell session |

## Cleanup

1. Confirm no workload remains with `pgrep -af workload.py`.
2. Remove trace and log files: `rm -rf ~/oslabs/process-monitor`.
3. Shut down the VM and restore the `procmon-clean` snapshot.
4. Keep only your tool-comparison table for assessment.

## Review Questions

1. Why do `ps` and `top` read the same underlying kernel data?
2. What does the state letter `D` mean and why can it be concerning?
3. Which tool would you use to find the executable path of a suspicious process?
4. Why is `strace` unsuitable for long-term continuous monitoring?
5. How does `/proc/<pid>/task` reveal thread count?
6. Name two reasons a process name alone is weak evidence in an investigation.

## References

- [proc(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ps(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [top(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/top.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [pidstat(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/pidstat.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [lsof(8) — Linux man-pages](https://man7.org/linux/man-pages/man8/lsof.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [strace(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/strace.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ptrace(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/ptrace.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
