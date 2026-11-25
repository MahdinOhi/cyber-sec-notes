---
title: Signals in the Operating System
aliases:
  - Signals OS
  - Unix Signals
tags:
  - operating-system-security
  - process-security
  - linux-internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Signals in the Operating System

> [!info]+ Key idea
>
> A signal is a short kernel-generated notification that interrupts a process to tell it an event occurred. Signals control termination, suspension, and job behaviour, and their permission rules decide who can disturb which process.

## Introduction

Signals are one of the oldest interprocess mechanisms on Unix-like systems. A signal is a software interrupt: the kernel delivers a small message to a process, and the process responds according to a handler (a function registered to run when the signal arrives) or a default action. Common uses include asking a process to stop, telling it that a child exited, or reporting a hardware fault.

From a security point of view, signals are a control channel. A process that can send a signal to another process can stop it, restart it, or cause it to reload configuration. If the target is a security agent, this is dangerous. The kernel therefore checks whether the sender is allowed to signal the receiver. Windows has no direct equivalent; it uses console control events and thread suspension through privileged handles.

This note explains how signals work, the common signals, delivery and handling rules, permission checks, and how to observe and log them.

## What Signals Do

When a signal is generated, the kernel marks the target task as having a pending signal. The next time the task is scheduled to run in user mode, the kernel delivers the signal: it changes the task's execution to run the handler or applies the default action. A signal does not interrupt kernel code immediately; delivery happens at a safe point on return to user mode.

Each signal has a default action:

- Terminate the process.
- Terminate and produce a core dump (a file recording memory for debugging).
- Ignore the signal.
- Stop the process.
- Continue a stopped process.

Processes may override most defaults by installing a handler. Two signals cannot be caught or ignored: `SIGKILL`, which terminates immediately, and `SIGSTOP`, which suspends immediately. This restriction ensures that an administrator can always stop a process.

A signal can be blocked (temporarily held pending) with a signal mask. Blocked signals are delivered when unblocked. A process can block a signal, perform a critical operation, then unblock, which is a simple form of synchronisation. This pattern appears in signal-safe programming.

## Common Signals

| Signal | Number on Linux x86-64 | Default action | Typical use |
|---|---|---|---|
| SIGHUP | 1 | Terminate | Terminal closed; daemons reload configuration |
| SIGINT | 2 | Terminate | Interrupt from the keyboard, Control-C |
| SIGQUIT | 3 | Core dump | Quit with diagnostic dump |
| SIGILL | 4 | Core dump | Illegal instruction |
| SIGTRAP | 5 | Core dump | Debugger trap |
| SIGABRT | 6 | Core dump | Abort called by the program |
| SIGSEGV | 11 | Core dump | Invalid memory access |
| SIGPIPE | 13 | Terminate | Write to a pipe with no reader |
| SIGTERM | 15 | Terminate | Polite termination request |
| SIGSTOP | 19 | Stop | Uncatchable suspension |
| SIGTSTP | 20 | Stop | Terminal suspension, Control-Z |
| SIGCONT | 18 | Continue | Resume a stopped process |
| SIGKILL | 9 | Terminate | Uncatchable termination |

Signal numbers are architecture-dependent. The table gives Linux x86-64 values as a reference; software should use symbolic names. Never hard-code numbers in portable code.

`SIGTERM` is polite because the process can catch it and clean up. `SIGKILL` is forceful because the process cannot catch it and gets no cleanup chance. `SIGHUP` is interesting because many daemons interpret it as a request to reload configuration, which is why an attacker who can send `SIGHUP` may influence a service.

> [!note]+
>
> A core dump can contain sensitive data such as passwords in memory. Production systems often disable core dumps or restrict their location. See the advanced section below.

## Generating and Sending Signals

Signals arise from several sources.

- The terminal driver generates signals for key presses, such as Control-C producing `SIGINT`.
- Hardware faults detected by the CPU generate `SIGSEGV` or `SIGILL` through kernel trap handling.
- A process sends a signal explicitly with `kill`, `raise`, or `pthread_kill`.
- The kernel sends `SIGCHLD` to a parent when a child changes state.
- Timers send `SIGALRM` or `SIGVTALRM`.

The `kill` command sends a signal from the shell:

```bash
sleep 300 &
pid=$!
kill -TERM $pid
wait $pid
echo "sleep exited"
```

This starts a background sleep, sends `SIGTERM`, waits, and prints a message. The expected output is the line `sleep exited`. This is safe in a lab. Replace `-TERM` with `-KILL` to see the forceful variant, but only for a process you created.

To list all signal names:

```bash
kill -l
```

The expected output is a list of signal names. This needs no privilege.

A C example shows handler installation. Use a lab machine.

```c
#include <signal.h>
#include <stdio.h>
#include <unistd.h>

static void on_term(int signo) {
    printf("caught signal %d, exiting\n", signo);
    _exit(0);
}

int main(void) {
    struct sigaction sa;
    sa.sa_handler = on_term;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = 0;
    if (sigaction(SIGTERM, &sa, NULL) != 0) {
        perror("sigaction");
        return 1;
    }
    printf("ready pid=%d\n", getpid());
    pause();
    return 0;
}
```

Compile with `gcc -Wall sigdemo.c -o sigdemo`. Run it in one terminal, note the printed identifier, and send `kill -TERM <pid>` from another. The expected output is the message `caught signal 15, exiting`. The call `sigaction` installs the handler, `sigemptyset` initialises the mask, and `pause` waits for a signal. The handler uses `_exit` because `printf` is not strictly async-signal-safe; this simplified example is acceptable for a lab but not production code.

## Permission Rules

The kernel checks whether the sender may signal the target. The traditional rule is:

- A process may signal another process with the same effective user identifier.
- A privileged process with `CAP_KILL` may signal any process.
- Some checks use the real and saved identifiers as well as the effective one.

This rule means an unprivileged user cannot kill another user's process. It also means a compromised process running as the same user can kill or suspend every other process of that user, including security agents running under the same account. This is a strong argument for running endpoint agents as a dedicated service identity.

On Linux, extra checks from security modules can apply. Yama (a Linux security module that adds restrictions such as ptrace scope) can limit which processes may attach to others, which indirectly affects signal-like control. See [[Process-Permissions]].

```bash
cat /proc/sys/kernel/yama/ptrace_scope
```

This reads the Yama ptrace setting if present. The expected output is a number from zero to three. Higher values restrict attachment more. The file may not exist if Yama is not enabled.

## Security Analysis

Signals have several security implications.

Termination attacks. An attacker with the same user identity can send `SIGKILL` to an antivirus process. The kernel will comply because the permission check passes. Defences include running the agent as a different identity, using a protected process on Windows, and monitoring for termination attempts.

Suspension and evasion. `SIGSTOP` can freeze a monitoring agent. Because it is uncatchable, the target cannot defend itself. A defender can detect that an agent stopped reporting, but there may be a delay. On Windows, thread suspension requires a handle with the proper access right, which adds a check.

Configuration reload abuse. Daemons often reload configuration on `SIGHUP`. If an attacker can replace a configuration file and send `SIGHUP`, they may change behaviour without restarting. File permissions and integrity monitoring matter here.

Crash signalling. `SIGSEGV` and `SIGABRT` reveal that a process hit a fault. Repeated crashes can indicate exploit attempts. Security tools collect these events.

Signal handlers as attack surface. A handler runs asynchronously and must be carefully written. Bugs in handlers, such as calling non-reentrant functions, can corrupt state. Attackers who can trigger a signal at a precise moment may exploit such bugs. This is a specialized topic but worth knowing.

> [!warning]+
>
> Never send `SIGKILL` to system processes on a host you need. Practice with a process you created in a disposable virtual machine.

## Observing and Logging Signals

Linux audit can record signal-sending system calls:

```bash
sudo auditctl -a always,exit -F arch=b64 -S kill,tkill,tgkill
sudo ausearch -sc kill -i
```

The first rule logs `kill` family calls. The second searches and interprets them. The expected output is audit records with sender, target, and signal number. Root privilege is required. Some kernels expose different system call names; verify with your distribution.

`strace` can show signals delivered to a traced process:

```bash
strace -e trace=none -e signal=all sleep 2 2>&1 | head -20
```

`strace -e trace=none` disables system call logging; `-e signal=all` enables signal logging. The expected output includes lines such as `--- SIGCHLD` if signals occur. For a simple sleep, few signals appear. See [[strace]].

Windows does not log signals because it has no signal mechanism. Console applications receive control events through `SetConsoleCtrlHandler`, and services receive control codes through the service control manager. Security products log suspension and termination through handle operations, and Sysmon can record process termination with event identifier 5.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'; Id=5} -MaxEvents 5
```

The expected output is recent process termination events. Sysmon must be installed.

## Advanced Perspective

Linux implements signals with two structures: a pending set of standard signals and a queued list of real-time signals. Standard signals do not queue; if the same signal is sent twice before delivery, only one is recorded. Real-time signals, numbered from `SIGRTMIN` upward, queue and carry an associated value. This distinction matters for applications that rely on signal counting.

Signal delivery interacts with threading. A process-directed signal may be delivered to any thread that does not block it. Thread-directed signals go to a specific thread. The kernel chooses a suitable thread, which makes signal handling in multi-threaded programs subtle. Libraries provide `pthread_sigmask` to control per-thread masks.

Core dumps deserve a security note. A core dump records the memory of a crashed process, which may include secrets. Linux controls core dump creation with `RLIMIT_CORE` and the `/proc/sys/kernel/core_pattern` setting. Some distributions pipe dumps to a handler such as `systemd-coredump`. Hardened systems disable dumps for privileged programs or encrypt stored dumps. Attackers sometimes deliberately crash a process to obtain a dump if they can read it.

Research and real incidents show that termination of security agents is a common step in intrusions. Attackers disable the agent before performing actions that would be detected. Defences include tamper protection, heartbeats to a management server, and self-healing services. On Windows, Protected Process Light can prevent a normal privileged process from terminating a protected agent. See [[Protected-Processes]].

## Historical Background

Signals appeared in early Unix as a small set of numbered notifications delivered by the kernel. They were designed for simple cases: ask a process to stop, report a terminal interrupt, or tell a parent that a child ended. The original implementation had no queueing, so sending the same signal twice quickly could deliver only one. This behaviour is still part of the standard signal model for conventional signals.

Real-time signals were added later to provide queueing and a payload value. They use a separate numeric range and are used by applications that need reliable delivery of multiple notifications. Thread support also changed signals, because a process-directed signal may be delivered to any eligible thread.

The security view matured over time. Operators learned that a user could stop another process of the same user, which became a concern once security agents ran under user accounts. Operating systems responded with stronger isolation and protected process mechanisms. Linux added capability checks and security modules; Windows introduced protected processes that even privileged callers cannot terminate easily.

## Common Mistakes and Misconceptions

A common mistake is thinking that a signal carries data. Conventional signals carry only a number. Real-time signals can carry a small value, but they are not a general data channel. Use pipes, sockets, or shared memory for data.

Another mistake is assuming that a caught signal always runs immediately. Delivery happens when the task next returns to user mode. If the task is in a long system call or in uninterruptible sleep, delivery is delayed.

A third mistake is using `SIGKILL` as a routine shutdown method. It gives the process no chance to flush files or release external state. Prefer `SIGTERM`, then wait, and use `SIGKILL` only as a last resort.

A fourth mistake is writing complex logic inside a signal handler. Handlers run asynchronously and may interrupt code at any point. Only a small set of operations is safe in a handler. Production programs often set a flag in the handler and do the real work in the main loop.

> [!important]+
>
> A handler should be short and simple. Let the main program respond to the flag rather than doing complex work inside the signal context.

## Additional Lab Exercise

In an isolated Linux virtual machine, compile the handler example from this note, start it, and send `SIGTERM` from another terminal. Then repeat with `SIGSTOP` and `SIGCONT` and observe the state changes with `ps`. Finally, send `SIGKILL` to a separate test process and confirm that no handler can intercept it. Clean up all processes. Do not signal system processes.

## Defensive Recommendations

Run monitoring agents under a separate service identity. A same-user attacker can otherwise signal the agent with no privilege at all.

Collect termination and suspension events centrally. A gap in an agent's heartbeat is a useful signal when combined with termination logs.

Restrict core dumps on production systems. Disable them for privileged programs or store them where only trusted administrators can read them.

Monitor for repeated `SIGHUP` events on configuration-sensitive services. An attacker who can modify a configuration file and send `SIGHUP` may change behaviour without a restart.

## Review Checklist

Use these questions when reviewing signal handling in a security-sensitive program.

- Is `SIGTERM` handled so the program can shut down cleanly?
- Are signal handlers short and free of complex logic?
- Are critical sections protected with a signal mask?
- Is `SIGHUP` handling safe if configuration files can be changed by others?
- Are termination and suspension events logged centrally?
- Do security agents run under identities that ordinary users cannot signal?

A no answer marks a place where an attacker could interrupt or disable the program at a bad moment.

## Summary

Signals are software interrupts that tell a process an event occurred. Each signal has a default action, and most can be caught or ignored; `SIGKILL` and `SIGSTOP` cannot. The kernel checks sender permissions, usually requiring the same user identity or a privilege. Signals enable termination, suspension, and configuration reload, so they are a security control channel. Audit rules, `strace`, and Sysmon reveal signal-related activity. Defenders should run agents under distinct identities and use tamper protection because a same-user attacker can signal them.

## References

- [signal(7) — Linux manual page](https://man7.org/linux/man-pages/man7/signal.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [sigaction(2) — Linux manual page](https://man7.org/linux/man-pages/man2/sigaction.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [kill(1) — Linux manual page](https://man7.org/linux/man-pages/man1/kill.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [kill(2) — Linux manual page](https://man7.org/linux/man-pages/man2/kill.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [core(5) — Linux manual page](https://man7.org/linux/man-pages/man5/core.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Yama — Linux kernel documentation](https://www.kernel.org/doc/Documentation/security/Yama.txt) — Linux Kernel Organization. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: T1562 Impair Defenses](https://attack.mitre.org/techniques/T1562/) — MITRE. Accessed 2026-11-25.
