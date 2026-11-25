---
title: Process Scheduling in the Operating System
aliases:
  - Scheduling OS
  - CPU Scheduling
tags:
  - operating-system-security
  - process-security
  - scheduling
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Scheduling in the Operating System

> [!info]+ Key idea
>
> The scheduler decides which ready task uses a CPU core next. Its policy shapes responsiveness, fairness, and priority, and those same knobs can become security issues when a privileged or malicious task manipulates them.

## Introduction

A machine usually has more ready tasks than CPU cores. The scheduler (the kernel component that picks the next task to run) resolves this competition. It tries to be fair, responsive, and efficient. These goals conflict, so every scheduler is a set of trade-offs.

For a security student, scheduling is more than theory. Priority controls who gets CPU time. A malicious task with high priority can starve a security agent. A real-time task can delay everything else. Scheduling events create the context switches discussed in [[Context-Switching]], and those events carry timing information that side channels exploit. This note explains scheduling concepts, Linux and Windows approaches, priorities, and the security angles, with commands to observe the policy.

## Scheduling Goals and Terms

Scheduling aims to optimise several measures.

- CPU utilisation: keep the processor busy with useful work.
- Throughput: complete many tasks per unit of time.
- Turnaround time: minimise the time from submission to completion.
- Waiting time: minimise the time a task spends in the ready queue.
- Response time: start interactive tasks quickly.

No scheduler optimises all of these at once. A batch system favours throughput; a desktop favours response time. Modern general-purpose systems use hybrid policies that approximate both.

Important terms:

- Time slice or quantum is the period a task may run before the scheduler considers switching it.
- Preemption is taking the CPU from a running task, usually when its slice ends or a higher-priority task becomes ready.
- Priority is a number or value that ranks tasks. Lower values mean higher priority on Linux for normal tasks; Windows uses numeric priority classes and levels where higher numbers mean higher priority.
- Nice value is the Linux user-facing priority adjustment for normal tasks. It ranges from minus twenty (most favourable) to plus nineteen (least favourable).
- Load balancing is distributing tasks across cores.

## Scheduling Algorithms

Several classic algorithms illustrate the design space.

First-come, first-served runs tasks in arrival order. It is simple but can let a long task delay short ones, a problem called convoy effect.

Shortest job next runs the task with the smallest expected duration. It minimises average waiting time but needs knowledge of future duration and can starve long tasks.

Round robin gives each task a fixed time slice and cycles through the ready queue. It is fair and responsive but incurs frequent context switches if the slice is too small.

Priority scheduling runs higher-priority tasks first. It can starve low-priority tasks unless the scheduler ages them, meaning it gradually raises their priority as they wait.

Multilevel feedback queues combine several queues with different slices and move tasks between them based on behaviour. Interactive tasks that block often stay in high-priority queues; CPU-heavy tasks drift to lower queues. This idea influenced many real schedulers.

> [!note]+
>
> These algorithms are teaching models. Production kernels use more sophisticated designs that combine several ideas and adapt to multicore hardware.

## Linux: Completely Fair Scheduler

Linux uses the Completely Fair Scheduler, abbreviated CFS, for normal tasks. CFS tracks virtual runtime (a measure of how long a task has run, weighted by its priority). The scheduler always picks the task with the smallest virtual runtime, which is the task that has received the least service. This approximates ideal fair scheduling.

CFS uses a balanced tree data structure to keep ready tasks ordered by virtual runtime. Picking the next task is fast because the leftmost node is always the candidate. The time slice is not fixed; it is computed from the number of ready tasks and a target latency. As more tasks compete, each gets a shorter slice, keeping the cycle time near the target.

Nice values influence the weight. A task with nice value minus twenty receives much more CPU time than one with nice value plus nineteen. Users may lower their own priority (increase nice) freely, but raising priority requires the `CAP_SYS_NICE` capability (a fine-grained Linux privilege). This restriction is a security boundary: an unprivileged user must not be able to starve other users by grabbing CPU time.

Linux also supports real-time policies. The `SCHED_FIFO` policy runs a task until it blocks or a higher-priority real-time task arrives. The `SCHED_RR` policy adds round-robin time slices among equal-priority real-time tasks. Real-time priorities range from one to ninety-nine, with higher numbers winning. Setting them requires `CAP_SYS_NICE`. A runaway `SCHED_FIFO` task can freeze a core, so real-time use is restricted.

There is also a deadline policy, `SCHED_DEADLINE`, which uses the constant bandwidth server algorithm to reserve CPU time for tasks with deadlines. It requires privilege and is used in specialised systems.

## Windows: Priority Classes and Levels

Windows uses priority classes and relative levels. A process has a priority class such as idle, below normal, normal, above normal, high, or real-time. Within the class, each thread has a relative level from low to time-critical. The effective priority combines both.

The Windows scheduler keeps a ready queue per priority level, from zero to thirty-one. It selects the highest-priority ready thread. Threads at level thirty-one are real-time and can starve all others; raising a thread to that level requires the `SeIncreaseBasePriorityPrivilege` privilege. Normal applications run in the normal class around level eight.

Windows uses quantums and priority boosting. A thread that blocks on input and output receives a temporary boost when it wakes, which keeps the interface responsive. A thread that exhausts its quantum may be demoted. The kernel balances threads across processors and tries to keep a thread on the same processor for cache warmth.

## Observing Scheduling on Linux

The `nice` and `renice` commands adjust priority.

```bash
nice -n 10 sleep 60 &
ps -o pid,ni,pri,comm -C sleep
```

`nice -n 10` starts `sleep` with nice value ten, which lowers its priority. The ampersand puts it in the background. `ps -C sleep` selects processes named sleep, and `-o ni,pri` shows the nice value and kernel priority. The expected output is a line for the sleep process with `NI` equal to ten and a lower `PRI` than a normal task. End the background job with `kill` using its identifier, or let it finish after sixty seconds.

To inspect the scheduling policy and priority of a process:

```bash
chrt -p $$
```

`chrt` reads or changes real-time scheduling attributes. `-p` with a process identifier reports the policy and priority; `$$` is the current shell. The expected output is a line such as `pid <n>'s current scheduling policy: SCHED_OTHER` followed by the priority. If `chrt` is missing, install the util-linux package.

To see which tasks are consuming CPU:

```bash
top -o %CPU
```

`top` shows a live view; `-o %CPU` sorts by CPU usage. The `NI` column shows nice value, `PR` shows priority, and `S` shows state. Press `q` to quit. A process with a negative nice value owned by an ordinary user is suspicious because raising priority needs privilege.

## Observing Scheduling on Windows

PowerShell can read and set process priority classes:

```powershell
Get-Process | Select-Object Id, ProcessName, PriorityClass | Format-Table -AutoSize
```

`Get-Process` lists processes, `Select-Object` keeps identifier, name, and priority class, and `Format-Table` makes a readable table. The expected output is a table with values such as Normal, High, or Idle. Most processes show Normal.

To change a priority in a lab:

```powershell
$p = Start-Process -FilePath "C:\Windows\System32\notepad.exe" -PassThru
$p.PriorityClass = 'BelowNormal'
$p.PriorityClass
```

`Start-Process` launches Notepad and returns its object. Assigning `PriorityClass` changes the priority, and the final line reads it back. The expected output is `BelowNormal`. Close Notepad after the exercise. Run this only in a lab virtual machine.

## Security Relevance

Scheduling is a security surface.

Denial of service through priority. A process with high priority can consume CPU and starve defenders. On Linux the capability check around `CAP_SYS_NICE` limits this. On Windows the privilege check around priority raising does the same. A compromised privileged process bypasses both, which is one reason privilege reduction matters.

Detection evasion. Malware that lowers its priority runs slowly and may avoid CPU thresholds used by behaviour detectors. A defender should not rely on CPU usage alone. See [[Suspicious-Process-Behavior]].

Side channels. Scheduler decisions depend on timing, and timing can leak information. Flush-and-reload cache attacks measure how long operations take to infer which data another process touched. Research into scheduler side channels shows that sharing cores between trusted and untrusted workloads is risky. Container and cloud providers respond with core pinning and dedicated hosts for sensitive tenants.

Real-time abuse. A malicious process that obtains real-time priority can lock a CPU core. Linux and Windows both restrict this, but misconfigured services sometimes run with elevated priority. Auditing priority assignments is a reasonable hardening step.

Starvation of security agents. Some malware attempts to reduce the priority of endpoint agents or suspend their threads. Monitoring for unexpected priority changes on security processes is a useful detection rule. On Windows, Sysmon does not log priority changes by default, so this requires custom telemetry or endpoint tooling. On Linux, audit rules can watch `sched_setattr` and `setpriority`.

```bash
sudo auditctl -a always,exit -F arch=b64 -S sched_setattr,setpriority
```

This audit rule logs priority changes. Root privilege is required, and the exact set of system call names depends on the kernel version. Check with `ausearch` after testing. Run in a lab only.

## Advanced Perspective

CFS has evolved. Newer kernels include features such as utilisation clamping, which helps heterogeneous systems with fast and slow cores, and schedutil, a governor that links CPU frequency to scheduler utilisation. These features matter for battery life and thermal behaviour but also affect timing side channels because frequency changes alter execution time.

Multicore scheduling introduces the thundering herd problem, where many tasks wake for one event, and the NUMA effect, where memory attached to one processor is slower for another. Schedulers track topology to make good choices. Security workloads on large servers should consider these effects when isolating tenants.

Research continues on scheduling for security. Some proposals add randomised time slices to reduce side-channel resolution. Others separate scheduling domains strictly between trust levels. These approaches trade throughput for isolation and are mostly used in high-assurance systems rather than general desktops.

> [!important]+
>
> Priority is an authority, not a speed setting. Giving a process high priority grants it power over other tasks. Treat priority changes with the same care as permission changes.

## Historical Background

Early batch systems ran one job to completion before starting the next. Scheduling meant choosing the next job from a queue, often with simple rules such as first-come first-served. Optimising throughput mattered more than response time because no user was waiting interactively.

Time-sharing changed the problem. Users at terminals expected quick responses, so schedulers began using time slices and preemption. Round robin gave each task a turn. Multilevel feedback queues improved on this by rewarding interactive behaviour and demoting CPU-heavy jobs. These ideas shaped the schedulers of the 1970s and 1980s.

Linux adopted CFS in 2007, replacing an earlier algorithm that relied on fixed time slices and complex heuristics. CFS aimed for fairness with a simpler model based on virtual runtime. Windows evolved its own priority-driven design with boosting to keep interfaces responsive. Both systems now handle multicore processors, power management, and real-time workloads, which makes modern scheduling far more complex than the teaching models.

The security dimension was added later. Researchers showed that scheduling and cache state could leak information, and operators learned that priority could be weaponised to starve defenders. Scheduling is now studied as both a performance mechanism and a security surface.

## Common Mistakes and Misconceptions

The first mistake is assuming that raising priority makes a task finish faster in all cases. Priority affects how often a task is chosen, not how fast its instructions execute. A CPU-bound task at high priority may finish sooner, but it can also harm every other task on the system.

The second mistake is confusing nice values with real-time priority. Nice values adjust the weight of normal tasks within CFS. Real-time policies place a task in a completely different class that can preempt normal tasks. Setting a nice value to minus twenty is not the same as setting `SCHED_FIFO`.

The third mistake is reading a low CPU percentage as evidence that a process is harmless. A process that blocks frequently may show low CPU use while still performing malicious work, such as reading many small files. Combine CPU data with input and output counters.

The fourth mistake is assuming that scheduler fairness prevents starvation. Fairness applies within a scheduling class. A real-time task at high priority can starve an entire class of normal tasks. This is why real-time use is restricted.

> [!warning]+
>
> Do not set a process to real-time priority on a shared system. A single runaway real-time loop can make the machine unresponsive.

## Additional Lab Exercise

In an isolated Linux virtual machine, start two CPU-bound processes with different nice values and observe their CPU share with `top`. Then repeat with real-time priority using `chrt`, and watch what happens to the rest of the system. Restore normal settings and terminate the processes. On Windows, use PowerShell to set a lab process to BelowNormal and observe that it still runs. Do not use the RealTime class in this exercise.

## Defensive Recommendations

Audit priority changes on security software. An unexpected change to a lower or higher priority class can indicate tampering. On Linux, audit the priority-related system calls; on Windows, collect process priority changes through endpoint telemetry.

Run security agents under identities that ordinary users cannot signal or modify. This closes the same-user control channel described in [[Signals-OS]].

Baseline normal CPU and switch behaviour for critical services. A sudden change in scheduling patterns may reveal an attack even when process creation looks normal.

## Review Checklist

Use these questions when reviewing scheduling in a security-sensitive system.

- Do critical services run with a priority that matches their role?
- Are real-time policies restricted to authorised processes?
- Are priority changes on security agents logged?
- Is CPU usage interpreted alongside input and output counters?
- Is a baseline available for comparison during an incident?
- Are untrusted workloads prevented from raising priority?

These questions help distinguish a performance problem from a deliberate attempt to degrade a defender.

## Summary

Scheduling chooses which ready task runs. Classic algorithms trade fairness, throughput, and response time. Linux uses CFS with virtual runtime and nice values; Windows uses priority classes and levels with boosting. Both restrict priority raising to privileged callers. Security concerns include starvation, evasion, side channels, and attacks on security agents. Commands such as `nice`, `chrt`, `top`, and PowerShell priority properties make the policy visible. Context switching, covered separately, is the mechanism that applies the scheduler's decision.

## References

- [Linux kernel documentation: scheduler](https://www.kernel.org/doc/html/latest/scheduler/index.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [sched(7) — Linux manual page](https://man7.org/linux/man-pages/man7/sched.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [nice(1) — Linux manual page](https://man7.org/linux/man-pages/man1/nice.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [chrt(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chrt.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [Scheduling priorities (Windows) — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/procthread/scheduling-priorities) — Microsoft. Accessed 2026-11-25.
- [SetPriorityClass function — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-setpriorityclass) — Microsoft. Accessed 2026-11-25.
- [auditctl(8) — Linux manual page](https://man7.org/linux/man-pages/man8/auditctl.8.html) — Linux man-pages project. Accessed 2026-11-25.
- [MITRE ATT&CK: T1055 Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-25.
