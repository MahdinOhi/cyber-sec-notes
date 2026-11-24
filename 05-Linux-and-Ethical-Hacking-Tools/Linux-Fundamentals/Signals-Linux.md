---
title: Signals in Linux
aliases:
  - Linux signals
  - signal handling
tags:
  - linux
  - processes
  - signals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Signals in Linux

> [!info]+ Key idea
>
> A signal is a short asynchronous notification delivered to a process by the kernel, used to request termination, stop or resume execution, or notify a process of an event. Signals are the kernel's basic mechanism for interrupts and job control at the process level.

## What a signal is

A signal is a small message sent to a process or thread. It carries no data beyond its number and a few flags. The kernel generates signals in response to events such as a user pressing a key combination, a timer expiring, a child terminating, or an invalid memory access. A process can also send a signal to another process, subject to permission checks.

Signals are asynchronous: the receiving process does not know in advance when one will arrive. When a signal is delivered, the process must respond in one of three ways: perform the default action, ignore it, or run a handler function installed by the program. This makes signals a simple but powerful control mechanism.

> [!note]+ Signal numbers are not universal
>
> The numeric values of signals follow the architecture's signal ABI. On Linux x86-64 and most common architectures, SIGTERM is 15 and SIGKILL is 9, which is why `kill -9` is widely known. Always refer to signals by name in scripts to avoid architecture assumptions.

## Common signals

The table lists signals you will encounter in administration and security work.

| Name | Number on x86-64 | Default action | Typical use |
|---|---:|---|---|
| SIGHUP | 1 | Terminate | Terminal closed or configuration reload for daemons |
| SIGINT | 2 | Terminate | Interrupt from the keyboard, Control-C |
| SIGQUIT | 3 | Terminate with core dump | Quit from the keyboard, Control-backslash |
| SIGILL | 4 | Terminate with core dump | Illegal instruction |
| SIGTRAP | 5 | Terminate with core dump | Breakpoint or trace event |
| SIGABRT | 6 | Terminate with core dump | Abort called by the program |
| SIGBUS | 7 | Terminate with core dump | Bus error, invalid memory access |
| SIGFPE | 8 | Terminate with core dump | Arithmetic exception |
| SIGKILL | 9 | Terminate immediately | Last-resort termination, cannot be caught or ignored |
| SIGUSR1 | 10 | Terminate | Application-defined purpose |
| SIGSEGV | 11 | Terminate with core dump | Invalid memory reference |
| SIGUSR2 | 12 | Terminate | Application-defined purpose |
| SIGPIPE | 13 | Terminate | Writing to a pipe with no reader |
| SIGALRM | 14 | Terminate | Real-time alarm timer expired |
| SIGTERM | 15 | Terminate | Polite termination request |
| SIGCHLD | 17 | Ignore | Child stopped or terminated |
| SIGCONT | 18 | Continue | Resume a stopped process |
| SIGSTOP | 19 | Stop | Stop a process, cannot be caught or ignored |
| SIGTSTP | 20 | Stop | Terminal stop, Control-Z |
| SIGTTIN | 21 | Stop | Background process reading from the terminal |
| SIGTTOU | 22 | Stop | Background process writing to the terminal |

Two signals are special. SIGKILL and SIGSTOP cannot be caught, blocked, or ignored by the target process. This makes them reliable for termination and stopping, but also blunt: a process cannot clean up when killed with SIGKILL.

## Generation, delivery and handling

The kernel distinguishes generating a signal from delivering it. When a signal is generated, the kernel marks it pending in the target's task structure. Delivery occurs when the task next runs in user mode. At that point the kernel checks for pending signals, applies the signal mask, and either performs the default action or invokes the installed handler.

A process can block signals using a signal mask. Blocked signals stay pending until unblocked. This is implemented by the `rt_sigprocmask` system call, number 14 on x86-64, and handlers are installed with `rt_sigaction`, number 13. Signals can carry an accompanying value with the real-time extensions, which is why these names begin with `rt_`.

The relevant sending calls are `kill` (62 on x86-64), which sends a signal to a process or process group; `tkill` (tid-related) and `tgkill` (234), which target a specific thread; and `pidfd_send_signal` (424), which sends to a process file descriptor. On ARM64, `kill` is 129 and `tgkill` is 131. See [[System-Calls]].

## Sending signals in practice

```bash
# Politely ask a process to terminate using its name
pkill -TERM -f 'sleep 300'

# Send a signal by process identifier
kill -TERM 1234

# List available signal names
kill -l

# Find and stop a lab process, then continue it
sleep 300 & lab_pid=$!
kill -STOP $lab_pid
ps -o pid,stat,comm -p $lab_pid
kill -CONT $lab_pid
kill -TERM $lab_pid

# Forceful termination only as a last resort
kill -KILL $lab_pid 2>/dev/null || true
```

`pkill -TERM -f` matches a process by its full command line and sends SIGTERM. `kill -TERM` sends the polite termination signal to a specific identifier. `kill -l` lists signal names. The stop and continue example shows how job control works; a stopped process shows state T. SIGKILL should be a last resort because the target cannot clean up resources. All these commands should be used only on processes you own in a lab.

> [!warning]+ Authorized lab only
>
> Never send signals to processes on systems you do not own or administer. Sending a termination signal to a security agent or database on a production host can cause real harm. Use lab VMs and identify the exact process before acting.

## Job control in the shell

Shells use signals to manage foreground and background jobs. Control-C sends SIGINT to the foreground group, Control-Z sends SIGTSTP, `bg` resumes a stopped job in the background, and `fg` returns it to the foreground. The shell tracks process groups so that a signal reaches all members of a pipeline.

```bash
# Start a background job and inspect it
sleep 120 &
jobs -l

# Bring it to the foreground then stop it with Control-Z
fg %1
```

Interactive behaviour depends on a terminal being present, so these examples work in an interactive shell rather than in a script. The `%1` notation refers to job number one.

## Signal handlers and safe programming

A program that installs a handler must keep it short and use only functions that are safe to call from a handler, known as async-signal-safe functions. Writing to a file descriptor with `write` is safe; calling `printf` or allocating memory generally is not. Handlers often set a flag that the main loop checks later. This design avoids corruption when a signal arrives at an awkward moment.

A subtle bug class is a race where a signal arrives between a check and an action. Correct programs block the signal around the critical section. These concerns matter when writing daemons that reload configuration on SIGHUP, which is a common pattern.

## Security analysis

Signals are a control channel, so both defenders and attackers use them. Administrators send SIGTERM to stop a misbehaving service and SIGHUP to request a configuration reload. Attackers may send SIGSTOP to freeze a security agent or SIGKILL to disable it, which requires sufficient privilege. Malware installs handlers to survive termination attempts.

Detection includes monitoring for processes that stop or receive signals unexpectedly, and for changes to signal handlers in memory. Remediation involves ensuring that security agents run with protections, that only authorized users can signal them, and that unexpected termination triggers an alert. In an authorized lab, an exercise can observe a test process receiving SIGTERM and then verify that a monitoring rule detects the event.

## Advanced topics

Real-time signals extend the standard set with queued delivery and an accompanying value, useful for application-level events. `signalfd` turns signals into file descriptors that can be read with `read`, integrating them into event loops. `pidfd_open` creates a stable descriptor for a process, avoiding the problem of process identifier reuse when sending signals. Debuggers rely heavily on SIGTRAP to implement breakpoints. Core dumps produced by SIGSEGV or SIGABRT are a foundation of post-mortem analysis.

## Common misconceptions

A common misconception is that SIGKILL always stops a process instantly; a task stuck in uninterruptible sleep will not act until the I/O completes. Another is that signals carry arbitrary data; standard signals do not, though real-time signals carry a value. A third is that ignoring a signal is the same as blocking it; ignored signals are discarded, while blocked ones remain pending.

## Related notes

See [[Processes]], [[Process-States]], [[Inter-Process-Communication]], [[System-Calls]], and [[Linux-Boot-Process]] for how process 1 handles orphaned children.

## Signal masks, pending signals and delivery timing

A signal can be generated and yet not delivered immediately. Each task has a signal mask, a set of signals it has chosen to block. A blocked signal becomes pending and is delivered when it is unblocked. The kernel keeps a set of pending standard signals and a queue for real-time signals. If the same standard signal is generated many times while blocked, only one instance is recorded; real-time signals can queue multiple instances with values.

```c
#include <signal.h>
#include <stdio.h>
#include <unistd.h>

int main(void) {
    sigset_t set, pending;
    sigemptyset(&set);
    sigaddset(&set, SIGUSR1);
    sigprocmask(SIG_BLOCK, &set, NULL);
    raise(SIGUSR1);
    raise(SIGUSR1);
    sigpending(&pending);
    printf("SIGUSR1 pending: %d\n", sigismember(&pending, SIGUSR1));
    sigprocmask(SIG_UNBLOCK, &set, NULL);
    printf("unblocked, still alive\n");
    return 0;
}
```

This program blocks SIGUSR1, raises it twice, checks that it is pending, then unblocks it. Since the default action for SIGUSR1 is termination, the program would exit at unblocking; the final print is included to illustrate that point. Compile with `gcc signal_mask.c -o signal_mask` and run it in a lab. To make the example survive, install a handler first with `sigaction`.

The practical consequence is that signals are not a reliable data channel. Standard signals coalesce, so a program cannot count them. Real-time signals carry a value and queue, but they still require careful handling. Programs that need reliable communication use pipes or sockets instead.

## Job control in detail

A shell organises jobs into process groups. When you run a pipeline, all its members share a process group, and the shell gives that group control of the terminal while it is in the foreground. Control-C causes the terminal driver to send SIGINT to the foreground group. Control-Z sends SIGTSTP. A background group that reads from the terminal receives SIGTTIN and stops; one that writes may receive SIGTTOU. The shell reports the change and lets you use `fg` or `bg`.

```bash
# Observe job control state in an interactive shell
sleep 300 &
jobs -l
fg %1
# Press Control-Z, then:
bg %1
jobs -l
kill -TERM %1 2>/dev/null || true
```

These steps require an interactive shell with a terminal. The `jobs -l` output shows job numbers, process identifiers, and states. Understanding job control explains why a background command sometimes stops unexpectedly and how a shell coordinates several pipelines.

## signalfd and event loops

A program that uses `select`, `poll`, or `epoll` to manage many descriptors cannot easily also handle signals, because a signal interrupts the wait. The `signalfd` system call converts a set of signals into a file descriptor that becomes readable when a signal is pending. Reading it returns a structure describing the signal. This integrates signals into the same event loop as sockets and files, which is how many servers handle shutdown requests and child termination cleanly.

```bash
# See whether a process has a signalfd open
ls -l /proc/$$/fd 2>/dev/null | head -n 12

# Confirm signalfd support in the running kernel
grep -i signalfd /proc/kallsyms 2>/dev/null | head -n 3 || true
```

The descriptor listing may show anon_inode entries, which include signalfd and eventfd. Reading kernel symbols requires privilege and may be restricted. These checks are illustrative rather than required for using signals.

## Security analysis continued

Signals are a lightweight control channel, so both attackers and defenders use them. A defender sends SIGTERM to stop a misbehaving service and uses SIGHUP to request a configuration reload without a restart. An attacker with sufficient privilege may send SIGSTOP to freeze a monitoring agent or SIGKILL to disable it. Because SIGKILL cannot be caught, it is the final step in disabling a process.

Detection focuses on unexpected signal-driven state changes: a service that stops, a process whose parent changes, or a security agent that disappears. Local logs may record service termination, but a root-level attacker can edit them. Forwarding logs externally and monitoring process liveness are the practical defences.

In an authorized lab, a useful exercise is to start a harmless test process, stop it with SIGSTOP, observe the state, continue it, and terminate it with SIGTERM. Then repeat with SIGKILL and note that no cleanup is possible. Record which signals each step used and how you detected the change.

## Summary and study path

Signals are short asynchronous notifications delivered by the kernel, used for termination, job control, and event notification. SIGKILL and SIGSTOP cannot be caught, other signals can be handled or ignored, and blocked signals become pending. Continue with [[Processes]], [[Process-States]], [[Inter-Process-Communication]], and [[System-Calls]].

## Signals and daemons

Long-running services use signals as a lightweight control interface. SIGHUP traditionally means "reload configuration", and many daemons implement it so an administrator can apply changes without dropping connections. SIGTERM requests a graceful shutdown, allowing the service to finish work and close resources. SIGINT often does the same for foreground processes. A well-written handler sets a flag that the main loop checks, rather than doing complex work inside the handler.

```bash
# Request a configuration reload from a lab service if one is running
# sudo systemctl reload ssh 2>/dev/null || true

# Show which signals a process is ignoring or handling
grep -E '^(SigIgn|SigCgt|SigBlk)' /proc/$$/status

# Map the bitmasks to names with a small Python helper
python3 -c '
import signal
for line in open("/proc/self/status"):
    if line.startswith(("SigIgn", "SigCgt", "SigBlk")):
        k, v = line.split(":")
        mask = int(v.strip(), 16)
        names = [s.name for s in signal.Signals if mask & (1 << (s.value - 1))]
        print(k.strip(), names)
'
```

The bitmasks in `/proc/PID/status` show which signals are ignored, caught, and blocked. The Python helper converts a mask into names, which makes the numbers meaningful. This is a useful way to understand how a daemon implements reload and shutdown.

## Core dumps and Post Mortem analysis

Some signals terminate a process with a core dump: a file containing the process's memory and register state at the moment of failure. Core dumps are valuable for debugging and for post-mortem incident analysis, but they can contain secrets such as passwords and keys. Systems therefore restrict their location and size through the `core_pattern` setting and resource limits.

```bash
# Show the core dump pattern and size limit
cat /proc/sys/kernel/core_pattern
ulimit -c
```

A pattern beginning with a pipe character means a helper program receives the dump rather than writing a file directly. A limit of zero disables core files. In a lab you may enable them to study a deliberate crash; on production systems they should be handled deliberately because of the data they contain.

## Summary continued

Signals connect process lifecycle, job control, and daemon management. They are simple, asynchronous, and limited in what they can carry, which is why reliable data transfer uses pipes or sockets. Understanding masks, pending delivery, and handler safety is what separates correct use from subtle bugs. Continue with [[Processes]], [[Process-States]], [[Inter-Process-Communication]], and [[System-Calls]].

## References

- [signal(7) — Linux manual page](https://man7.org/linux/man-pages/man7/signal.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [kill(2) — Linux manual page](https://man7.org/linux/man-pages/man2/kill.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [kill(1) — Linux manual page](https://man7.org/linux/man-pages/man1/kill.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [sigaction(2) — Linux manual page](https://man7.org/linux/man-pages/man2/sigaction.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [signalfd(2) — Linux manual page](https://man7.org/linux/man-pages/man2/signalfd.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [The Linux Programming Interface](https://man7.org/tlpi/) — Michael Kerrisk, current. Accessed 2026-11-25.
