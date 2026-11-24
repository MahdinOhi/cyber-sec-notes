---
title: Process Scheduling
aliases:
  - Linux scheduler
  - CPU scheduling
tags:
  - linux
  - processes
  - performance
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Scheduling

> [!info]+ Key idea
>
> The Linux scheduler decides which runnable task uses each CPU. Its default Completely Fair Scheduler approximates an ideal fair processor, while real-time policies take precedence for tasks with strict timing needs.

## Why scheduling is necessary

A machine usually has more runnable tasks than CPUs. The scheduler must choose which task runs next, for how long, and on which CPU. It has several goals: fairness, so no task starves; responsiveness, so interactive programs feel immediate; throughput, so the system does useful work; and efficiency, so CPUs are not idle when work is available. These goals conflict, so scheduling is a matter of carefully chosen trade-offs.

Scheduling happens at points such as a timer tick, when a task blocks on input, when a task is created, and when a system call returns to user space. The scheduler is part of the kernel and runs in kernel space.

## CFS and the fair-share idea

The default scheduler for normal tasks is the Completely Fair Scheduler, abbreviated CFS. Instead of assigning fixed time slices, CFS tracks virtual runtime for each task and always selects the runnable task with the smallest value. Virtual runtime increases as a task runs, weighted by its nice value. A task that has received less CPU time therefore has a smaller virtual runtime and is chosen next, which approximates an ideal processor that runs all tasks simultaneously at equal rates.

CFS keeps runnable tasks in a red-black tree ordered by virtual runtime. Picking the next task means taking the leftmost node, which is efficient. The scheduler also applies a minimum granularity so that switching does not happen too frequently, and wakes tasks that have slept so interactive work responds quickly.

Nice values range from -20, meaning highest priority and most CPU share, to +19, meaning lowest priority. They influence the weight used in virtual runtime. A lower nice value gives a task more CPU time relative to others. Only privileged users may lower a nice value.

## Real-time policies

Tasks with real-time policies are scheduled ahead of normal tasks. The main policies are `SCHED_FIFO`, where a task runs until it blocks or yields, and `SCHED_RR`, which adds round-robin time slices among equal-priority tasks. Real-time priorities range from 1 to 99. A runaway real-time task can starve all normal work, so these policies require privilege and must be used carefully. Most systems reserve them for audio, industrial control, and similar timing-sensitive work.

A newer policy, `SCHED_DEADLINE`, uses earliest-deadline-first scheduling with a budget and period, suitable for tasks with known timing requirements.

## SMP, affinity, and load balancing

On multi-core systems, the scheduler must also decide which CPU runs each task. Each CPU has its own run queue, and load balancing moves tasks between queues when one CPU is overloaded. Cache locality matters: moving a task to a different CPU can lose the benefit of warm caches, so the scheduler balances the cost of migration against the benefit of spreading work.

CPU affinity lets an administrator restrict which CPUs a task may use. This is useful for reducing contention or pinning a workload for performance measurement, and it is set with the `sched_setaffinity` system call or the `taskset` command.

## Observing and influencing scheduling

```bash
# Show scheduling information for processes
ps -eo pid,ni,pri,psr,stat,comm | head -n 15

# Show the scheduler policy and priority of a specific process
chrt -p $$ 2>/dev/null || true

# Pin the current shell to CPU 0 and show the result
taskset -cp 0 $$ 2>/dev/null || true

# Watch context switches and CPU time
cat /proc/$$/sched | head -n 8
pidstat -p $$ 1 3 2>/dev/null || true
```

The `ps` columns show nice value, priority, last CPU, and state. `chrt -p` reports the scheduling policy. `taskset -cp` changes or displays CPU affinity; the `$$` refers to the current shell, so this changes the shell itself and should be used with care. Reading `/proc/PID/sched` exposes scheduler statistics such as wait time and number of context switches. `pidstat` samples CPU usage over time if the sysstat package is installed.

> [!warning]+ Lab only
>
> Changing scheduling policy or affinity affects the process you name. Use it only on lab processes you own, and restore settings afterwards. Do not change scheduling on system processes.

## System calls related to scheduling

The relevant x86-64 calls include `sched_yield` (24), which voluntarily gives up the CPU; `getpriority` (140) and `setpriority` (141) for nice values; `sched_setscheduler` (119) and `sched_getscheduler` (120) for policies; `sched_setaffinity` (122) and `sched_getaffinity` (123) for CPU masks; and `sched_setattr` (274) and `sched_getattr` (275) for newer deadline scheduling. Numbers differ on other architectures; for example, on ARM64 `sched_yield` is 124 and `setpriority` is 140. See [[System-Calls]].

## Context switching

A context switch occurs when the scheduler replaces one running task with another. It saves the outgoing task's registers and state and restores the incoming task's state. The cost includes saving and restoring registers, flushing or tagging translation lookaside buffer entries, and possible cache misses. Frequent context switches reduce useful work, so the scheduler balances responsiveness against overhead. Tools such as `perf` and `pidstat` measure this cost.

## Security analysis

Scheduling has security implications. A process that can set a real-time policy could starve other work, which is a denial-of-service vector, so the capability to do so is restricted. Scheduling side channels can leak information: an attacker measures how long an operation takes or how CPU contention changes to infer secrets from another process. Mitigations include core scheduling, cache partitioning, and isolating sensitive workloads. Conversely, defenders use scheduling data to spot anomalies; a process consuming far more CPU than expected may be mining cryptocurrency or running a password cracker.

## Advanced topics

Modern kernels include features for heterogeneous systems, where some cores are optimised for efficiency and others for performance. CFS applies group scheduling so that a group of tasks, such as all tasks in a control group, receives fair treatment as a unit. Control groups also cap CPU usage, which is how containers enforce limits. Tracing schedulers with `perf sched` and ftrace reveals latency and wake-up behaviour, which matters for performance engineering and for diagnosing stalls.

## Common misconceptions

A common misconception is that a higher nice value means higher priority; it means lower priority and less CPU share. Another is that scheduling alone determines speed; I/O, memory, and lock contention often dominate. A third is that real-time means fast; it means predictable timing, and a misconfigured real-time task can harm the system.

## Related notes

See [[Processes]], [[Threads]], [[Process-States]], and [[System-Calls]]. Control groups and scheduling limits are covered in the security-mechanism notes later in this module.

## Nice values and priorities in practice

Nice values are the ordinary user's interface to scheduling weight. They range from -20, meaning most favourable, to +19, meaning least favourable. The default is zero. A lower nice value gives a task a larger share of CPU time when competing with others. Only privileged users may lower a value; any user may raise it. The `nice` command starts a program with a chosen value, and `renice` changes a running process.

```bash
# Start a low-priority background task and inspect it
nice -n 10 sh -c 'while :; do :; done' & nice_pid=$!
ps -o pid,ni,pri,psr,stat,comm -p $nice_pid
kill -TERM $nice_pid

# Change the nice value of a lab process
sleep 120 & lab_pid=$!
renice -n 5 -p $lab_pid 2>/dev/null || true
ps -o pid,ni,pri,comm -p $lab_pid
kill -TERM $lab_pid
```

The loop in the first example consumes CPU deliberately; it is safe for a moment in a lab but should be terminated promptly. `ps` shows the nice value, the kernel priority derived from it, and the CPU last used. `renice` changes the value of a running process. These commands affect only lab processes that you own.

## Real-time policies and their risks

Real-time policies place a task ahead of all normal tasks. `SCHED_FIFO` runs a task until it blocks or yields; `SCHED_RR` adds round-robin slices among equal-priority tasks. Priorities range from 1 to 99. A misbehaving real-time task can starve every normal process, including the shell you need to stop it, so these policies require privilege and careful testing.

```bash
# Show the real-time priority limits
ulimit -r

# Show the current policy and priority of a process
chrt -p $$ 2>/dev/null || true

# Inspect scheduling statistics exposed by the kernel
cat /proc/$$/sched | head -n 10
```

`ulimit -r` reports the maximum real-time priority available to the user. `chrt -p` reports a process's policy. The `sched` file includes fields such as voluntary and involuntary context switches and average sleep time. Reading them helps distinguish a CPU-bound task from one that blocks frequently.

## CPU affinity and multi-core effects

On a multi-core machine, the scheduler balances tasks across CPUs while trying to preserve cache locality. CPU affinity restricts a task to a subset of CPUs. This is useful for performance measurement and for isolating workloads, but it can reduce throughput if set carelessly.

```bash
# Show how many CPUs are available and current affinity
nproc
taskset -cp $$

# Inspect per-CPU statistics
grep '^cpu' /proc/stat | head -n 5
```

`nproc` reports the number of available CPUs. `taskset -cp` shows or sets affinity. `/proc/stat` gives per-CPU time counters. When diagnosing a slow workload, comparing per-CPU usage with affinity can reveal that a task is confined to one busy core.

## Control groups and fair sharing

Control groups, abbreviated cgroups, account for and limit resource use by groups of processes. They are the basis of container resource limits and of systemd's service resource controls. The CPU controller can guarantee a minimum share or impose a maximum. Because cgroups account for all children of a process, they are more reliable than process groups for tracking a service tree.

```bash
# Show which cgroups contain the current process
cat /proc/self/cgroup

# List cgroup controllers available on the system
cat /proc/cgroups | head -n 15
```

The cgroup file shows the hierarchy path for each controller. Reading `/proc/cgroups` lists available controllers and whether they are enabled. Understanding this output is useful for container work and for diagnosing why a service is throttled.

## Security analysis continued

Scheduling is a control point with security consequences. The ability to set real-time policy is restricted because it can deny service to other work. Scheduling side channels can leak information: an attacker who measures execution time or contention may infer secrets from another process. Mitigations include core scheduling, cache isolation, and separating sensitive workloads.

From a detection perspective, a process consuming far more CPU than its role requires is a useful signal. Cryptocurrency mining and password recovery are common causes. `top`, `pidstat`, and per-process accounting in `/proc/PID/stat` all reveal CPU use. A baseline of normal CPU consumption per service makes anomalies obvious.

## Summary and study path

The scheduler chooses which task runs using the Completely Fair Scheduler for ordinary work and real-time policies for timing-sensitive tasks. Nice values, affinity, and control groups let administrators influence the decision, but each has trade-offs. Continue with [[Processes]], [[Threads]], [[Process-States]], and [[System-Calls]].

## Measuring scheduling behaviour

Scheduling claims are easy to make and hard to verify without measurement. Linux exposes enough counters to test them. The `sched` file in procfs reports how often a task was preempted, how long it waited, and where it last ran. The `perf` tool can record scheduling events and display them as a timeline. A controlled lab experiment with two CPU-bound tasks at different nice values shows the fair-share behaviour directly.

```bash
# Start two CPU-bound lab tasks with different nice values
nice -n 0  sh -c 'while :; do :; done' & p1=$!
nice -n 15 sh -c 'while :; do :; done' & p2=$!

# Sample their CPU usage a few times
pidstat -p $p1,$p2 1 3 2>/dev/null | tail -n 8 || true
ps -o pid,ni,time,pcpu,comm -p $p1,$p2

# Clean up immediately
kill -TERM $p1 $p2 2>/dev/null || true
```

The lower-nice task should accumulate more CPU time. The loops are harmless for a few seconds in a lab but must be terminated. If `pidstat` is unavailable, the `TIME` column of `ps` gives cumulative CPU time and is sufficient for a qualitative comparison.

## Scheduling latency and responsiveness

Throughput and latency pull in different directions. Long time slices improve throughput by reducing switching, but they make interactive tasks wait longer. CFS addresses this with a minimum granularity that prevents a task from being rescheduled too quickly, and with wake-up preemption so a task that becomes runnable can run soon. Real-time policies address timing needs more directly.

```bash
# Show scheduling latency statistics if exposed by the kernel
cat /proc/sched_debug 2>/dev/null | head -n 20 || echo 'sched_debug not available'

# Show load average, which reflects runnable and waiting tasks
cat /proc/loadavg
uptime
```

`/proc/loadavg` reports the number of runnable or uninterruptible tasks averaged over one, five, and fifteen minutes. A load average well above the core count indicates that tasks are waiting for CPU, though I/O-bound tasks in uninterruptible sleep also contribute.

## Fair-share scheduling and service isolation

CFS applies scheduling at the level of task groups when control groups are configured. A group receives a share of CPU, and tasks within the group share that share. This is how a container runtime prevents one workload from consuming all CPU. systemd exposes CPU controls through service properties such as CPUWeight and CPUQuota.

```bash
# Show the cgroup of a process and available controllers
cat /proc/self/cgroup
cat /proc/cgroups | head -n 12

# Show systemd CPU properties of a service if systemd is running
systemctl show ssh -p CPUWeight -p CPUQuota 2>/dev/null || true
```

These are read-only checks. Understanding them connects scheduling to resource management and container isolation, which are important in both performance work and security.

## Current status continued

The Completely Fair Scheduler remains the default for normal tasks in current kernels, with continued refinements for heterogeneous processors and deadline-aware workloads. Real-time and deadline policies serve specialised needs. Continue with [[Processes]], [[Threads]], [[Process-States]], and [[System-Calls]].

## Verification checklist

Scheduling claims should be tested, not assumed. Record the nice values and priorities of a few processes, observe affinity, check the load average, and sample context switches. A controlled CPU-bound pair in a lab demonstrates fair sharing directly.

```bash
ps -eo pid,ni,pri,psr,stat,comm | head -n 12
taskset -cp $$
cat /proc/loadavg
grep '^ctxt' /proc/stat
sleep 2
grep '^ctxt' /proc/stat
```

A common mistake is believing that a higher nice value gives more CPU; it gives less. Another is treating real-time priority as a general speed setting, when it is a starvation risk. A third is ignoring control groups, which often decide the real limits in a container environment.

## Study path

See [[Processes]], [[Threads]], [[Process-States]], and [[System-Calls]] for the surrounding model, and the control-groups note later in this module for resource limits.

## References

- [sched(7) — Linux manual page](https://man7.org/linux/man-pages/man7/sched.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Documentation/scheduler/sched-design-CFS.txt](https://docs.kernel.org/scheduler/sched-design-CFS.html) — Linux kernel community, current. Accessed 2026-11-25.
- [chrt(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chrt.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [taskset(1) — Linux manual page](https://man7.org/linux/man-pages/man1/taskset.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [getpriority(2) — Linux manual page](https://man7.org/linux/man-pages/man2/getpriority.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [perf sched documentation](https://man7.org/linux/man-pages/man1/perf-sched.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
