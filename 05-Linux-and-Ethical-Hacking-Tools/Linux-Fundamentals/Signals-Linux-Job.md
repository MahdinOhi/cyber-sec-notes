---
title: Signals and Linux Job Control Foundations
aliases:
  - Linux Signals
  - Process Signals
tags:
  - linux
  - process
  - signals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Signals and Linux Job Control Foundations

> [!info]+ Key idea
>
> A signal is a short asynchronous notification delivered to a process by the kernel, another process, or a terminal driver. Signals such as SIGINT, SIGTERM, and SIGKILL are the mechanism behind Ctrl-C, graceful shutdown, and forced termination, and their handling rules determine how programs react to interruption.

## Introduction and purpose

Signals are the kernel's mechanism for asynchronous events. They let the system tell a process that something happened: the user pressed Ctrl-C, a timer expired, a child process died, or another process requested termination. A signal does not carry data beyond its type; it is a notification that interrupts whatever the process was doing and causes it to run a handler or take a default action.

For administrators and security practitioners, signals are the everyday tools of process management. `kill`, `pkill`, `Ctrl-C`, and `Ctrl-Z` all send signals. Understanding which signal to use, how processes can ignore or handle them, and why SIGKILL is different is essential for controlling processes safely. Signals also underpin [[Job-Control]], [[Background-Processes]], and the exit statuses described in [[Exit-Codes]].

This note covers signals and the process-group concepts that make job control possible. [[Command-Execution]] explains how processes are created, and [[Terminal-Emulators]] explains how the terminal driver generates signals from keystrokes.

## Common signals

Each signal has a name and a number. The names are portable; the numbers are mostly stable on Linux but can vary on other systems. List them with:

```bash
kill -l
```

Illustrative output:

```text
 1) SIGHUP       2) SIGINT       3) SIGQUIT      4) SIGILL
 5) SIGTRAP      6) SIGABRT      7) SIGBUS       8) SIGFPE
 9) SIGKILL     10) SIGUSR1     11) SIGSEGV     12) SIGUSR2
13) SIGPIPE     14) SIGALRM     15) SIGTERM     16) SIGSTKFLT
...
```

The most important for daily work are:

| Signal | Number | Default action | Typical cause |
|---|---|---|---|
| SIGHUP | 1 | Terminate | Terminal closed, terminal driver hangup |
| SIGINT | 2 | Terminate | Ctrl-C |
| SIGQUIT | 3 | Terminate with core dump | Ctrl-\ |
| SIGKILL | 9 | Terminate, cannot be caught | `kill -9` |
| SIGSEGV | 11 | Terminate with core dump | Invalid memory access |
| SIGPIPE | 13 | Terminate | Writing to a pipe with no reader |
| SIGTERM | 15 | Terminate | Default signal sent by `kill` |
| SIGTSTP | 20 | Stop | Ctrl-Z |
| SIGCONT | 18 | Continue | `bg` or `fg` after a stop |
| SIGSTOP | 19 | Stop, cannot be caught | `kill -STOP` |

The distinction between catchable and uncatchable signals is crucial. SIGKILL and SIGSTOP cannot be caught, ignored, or blocked by a process, which makes them reliable for forced termination and forced stopping. All other signals can be handled or ignored by the process, so a program may choose to clean up on SIGTERM or ignore SIGHUP entirely.

## How signal handling works

When a signal is generated, the kernel marks the process as having a pending signal. The next time the process is scheduled to run, the kernel delivers it. The process then takes one of three actions:

1. Use the default action, which for most signals is termination, sometimes with a core dump.
2. Ignore the signal, which is possible for all except SIGKILL and SIGSTOP.
3. Run a signal handler, a function registered by the program.

Two signals, SIGKILL and SIGSTOP, have fixed behaviour that cannot be changed. This is why they are the last resort for unresponsive processes. SIGTERM is the polite request: a well-written program catches it, releases resources, and exits cleanly. If that fails after a reasonable wait, SIGKILL is used.

A core dump is a file containing a copy of a process's memory at the time of a fault, used for debugging. Signals such as SIGSEGV and SIGABRT normally produce one. Core dumps may contain sensitive data, so many distributions disable them or restrict their location. [[Exit-Codes]] explains how signal termination is reported as a status above 128.

## Practical: sending and observing signals

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative. Use a lab VM and harmless processes.

Send the default signal, which is SIGTERM:

```bash
sleep 300 &
pid=$!
kill "$pid"
echo "status after wait:"
wait "$pid"
echo "$?"
```

Illustrative output:

```text
status after wait:
143
```

The status 143 is 128 plus SIGTERM number 15, confirming signal termination.

List signals:

```bash
kill -l
```

Send a specific signal by name or number:

```bash
kill -INT "$pid"
kill -9 "$pid"
```

Using signal names is more portable and readable. `-9` is SIGKILL and should be a last resort because the process cannot clean up.

Send signals by name:

```bash
pkill -TERM firefox
pkill -f 'pattern'
```

`pkill` matches process names, and `-f` matches the full command line. Be careful: a broad pattern can terminate more processes than intended. Verify first with `pgrep -af pattern`, which lists matches without sending anything.

Send a signal to a process group:

```bash
kill -TERM -1234
```

A negative PID targets a process group, which is how shells signal an entire pipeline. [[Job-Control]] explains process groups.

Stop and resume a process:

```bash
kill -STOP "$pid"
kill -CONT "$pid"
```

A stopped process consumes no CPU but remains in memory. It will not resume until SIGCONT is sent.

> [!warning]+ Authorized use only
>
> Send signals only to processes you own or are explicitly authorized to manage. Never use `kill -9` or broad `pkill` patterns on systems you do not administer, and verify targets with `pgrep` first. Use harmless dummy processes for practice.

## Terminal-generated signals

The terminal driver translates certain keystrokes into signals for the foreground process group:

- Ctrl-C sends SIGINT, asking the program to terminate politely.
- Ctrl-Z sends SIGTSTP, asking it to stop so the shell can put it in the background.
- Ctrl-\ sends SIGQUIT, which terminates and may produce a core dump.

These assignments can be inspected and changed with `stty -a`:

```bash
stty -a | tr ';' '\n' | grep -E 'intr|susp|quit'
```

Illustrative output:

```text
 intr = ^C
 quit = ^\
 susp = ^Z
```

The caret notation `^C` means Ctrl-C. Changing these bindings affects how the terminal interacts with programs, which is occasionally useful when a program needs a different control key.

When a terminal is closed, the kernel sends SIGHUP to the session leader and to the foreground process group. This is why programs started from a terminal often die when you log out. Tools such as `nohup` and `setsid` change this behaviour, as described in [[Background-Processes]].

SIGPIPE deserves special mention. It is generated when a process writes to a pipe whose read end has been closed, as discussed in [[Pipes]]. The default action is termination, which is why `head` can stop a large producer cleanly. Programs that want to handle this case can ignore SIGPIPE and check for write errors instead.

## Process groups, sessions, and job control

A process group is a collection of processes with a shared group ID, used to distribute signals. A pipeline forms one process group, which is why Ctrl-C terminates all its stages. A session is a collection of process groups, usually created by a login or by `setsid`, and is associated with a controlling terminal.

The shell, acting as the session leader, tracks jobs and decides which process group is in the foreground. Only the foreground group may read from the terminal. If a background group tries to read, the terminal driver sends SIGTTIN, which stops it. Writing from a background group may produce SIGTTOU depending on terminal settings. These rules prevent background jobs from stealing input from the interactive user.

This is the foundation of job control, covered in [[Job-Control]]. The commands `jobs`, `fg`, `bg`, and the `&` operator all operate on process groups. [[Terminal-Emulators]] explains the pseudo-terminal layer through which these signals travel.

## Security analysis

Signals are security-relevant in several ways:

- An attacker with access to a user's account can signal that user's processes, including killing security agents or monitoring tools. Processes running as other users cannot be signalled without elevated privileges.
- A malicious process can ignore SIGTERM to resist shutdown, forcing an administrator to use SIGKILL.
- Signal handlers that are not careful about which functions they call can introduce race conditions or be exploited, a topic known as signal safety.
- Sending SIGHUP or SIGTERM to critical services causes denial of service, which is why service management is restricted to privileged accounts.
- Core dumps produced by fatal signals may contain credentials or sensitive data and must be protected or disabled.
- A process can be stopped with SIGSTOP and later resumed, which can be used to evade monitoring temporarily.

Detection commands:

```bash
ps -eo pid,ppid,user,stat,comm
pgrep -af 'suspicious'
cat /proc/sys/kernel/core_pattern
ulimit -c
```

The `STAT` column shows process state, including `T` for stopped. Reviewing unexpected stopped processes can reveal tampering. The core pattern and core size limit determine whether core dumps are written and where. Audit rules can record signal-sending system calls where needed. [[Privilege-Escalation-Misconfigurations]] places these concerns in a wider frame.

## Advanced: traps and signal safety in scripts

Shells let scripts respond to signals with the `trap` builtin:

```bash
trap 'echo "received SIGINT"; exit 130' INT
trap 'echo "cleaning up"; rm -f "$tmpfile"' EXIT
```

The first trap handles Ctrl-C, and the second runs on any exit. This is a robust way to clean up temporary files and report interruption. A trap can also ignore a signal by using an empty command:

```bash
trap '' HUP
```

This makes a script ignore SIGHUP, which is related to what `nohup` does. [[Background-Processes]] covers the alternatives.

Signal handling in C programs follows stricter rules. A signal handler may interrupt the program at any instruction, so it must only use async-signal-safe functions. Functions such as `printf` and `malloc` are generally not safe in a handler. The common pattern is for the handler to set a flag of type `sig_atomic_t`, which the main loop checks. This is why well-written daemons respond to SIGTERM by setting a flag and then performing cleanup in their normal control flow.

Another advanced topic is signal masking. A process can block signals using `sigprocmask`, causing them to remain pending until unblocked. This is used to protect critical sections of code. The kernel also automatically blocks the signal being handled while its handler runs, unless a different mask is specified.

Core dumps and the `/proc/sys/kernel/core_pattern` setting are operationally important. On many systems the pattern pipes dumps into a crash-handling program such as systemd-coredump, which stores them in a structured way. Because dumps contain memory, they may include passwords and keys, so access to the dump store should be restricted. The `09-Digital-Forensics/` domain covers the investigative value of memory images.

## Common mistakes and misconceptions

Using `kill` without a signal sends SIGTERM, not SIGKILL; SIGTERM can be caught and may be ignored.

Thinking SIGKILL is always safe is wrong; the process cannot clean up, which can leave files or state inconsistent.

Assuming a stopped process is gone is wrong; it still holds memory and can be resumed.

Believing Ctrl-C can be caught is wrong; actually SIGINT can be caught, but SIGKILL and SIGSTOP cannot.

Forgetting that a terminal sends SIGHUP on close leads to processes dying unexpectedly, which [[Background-Processes]] addresses.

## Signals in service management

Systemd uses signals as part of graceful service shutdown. When a unit is stopped, systemd sends SIGTERM to the main process and waits for a configurable timeout before sending SIGKILL. A well-written daemon catches SIGTERM, stops accepting work, finishes current operations, and exits. The timeout is set with `TimeoutStopSec=` in the unit file.

```text
[Service]
ExecStart=/usr/local/bin/labdaemon
TimeoutStopSec=30
KillMode=control-group
```

`KillMode=control-group` means systemd signals all processes in the unit's control group, which is the right behaviour for a service that spawns workers. If a daemon ignores SIGTERM, shutdown is delayed until the timeout and then forced, which can leave state inconsistent. [[Background-Processes]] compares service management with detached shell jobs.

Container runtimes follow a similar pattern: they send SIGTERM to the container's main process and escalate to SIGKILL after a grace period. This is why a container whose main process does not handle SIGTERM may take the full grace period to stop. Designing the main process to handle signals properly is part of building well-behaved containers.

## Signals and process state

Signals interact with process states in ways that are visible in `ps`. A process stopped by SIGSTOP or SIGTSTP shows state `T`. A zombie, state `Z`, has exited but not been reaped by its parent. A process in uninterruptible sleep, state `D`, is waiting on I/O and cannot be interrupted even by SIGKILL until the I/O completes.

```bash
ps -eo pid,stat,comm | awk '$2 ~ /T|Z|D/'
```

Illustrative output might show stopped or zombie processes. A process stuck in `D` state often indicates a storage or network filesystem problem rather than a misbehaving program. A zombie indicates a parent that is not calling wait, which is a bug in the parent. [[Exit-Codes]] explains the wait status mechanism.

Understanding these states prevents inappropriate responses. Sending repeated SIGKILL to a process in `D` state is useless; the signal is pending but cannot be delivered until the I/O completes. Similarly, a zombie cannot be killed because it is already dead; the parent must reap it or be terminated itself.

## Traps in shell scripts

Shell traps are the practical way for scripts to handle signals. A robust script installs cleanup traps early:

```bash
#!/usr/bin/env bash
set -euo pipefail

tmpfile=$(mktemp)
trap 'rm -f "$tmpfile"' EXIT
trap 'echo "interrupted" >&2; exit 130' INT TERM

echo "working"
```

Illustrative output on Ctrl-C:

```text
interrupted
```

The EXIT trap removes the temporary file regardless of how the script ends, and the INT and TERM trap provides a clear message and an appropriate status. [[Exit-Codes]] explains why 130 is the conventional status for SIGINT. [[Shell-Scripts-Introduction]] covers script structure.

A trap can also ignore a signal with an empty action:

```bash
trap '' HUP
```

This is essentially what `nohup` does for the commands it launches. It is appropriate for a job that should survive terminal closure but not for a service that should respond to shutdown requests. Using the wrong approach can leave a process that refuses to stop politely. [[Background-Processes]] compares the options.

## Signal-related errors and diagnosis

`kill: No such process` means the PID had already exited by the time the signal was sent. This is common in scripts with a delay between finding and signalling a process. Check with `kill -0 PID`, which sends no signal but tests whether the process exists and is signalable.

`kill: Operation not permitted` means the sending user lacks permission. A process can be signalled only by its owner or by root. This is a deliberate access-control boundary; [[Access-Control-Linux]] explains the broader model.

A process that ignores SIGTERM may be deliberately resistant or may be stuck in a signal handler. Allow a reasonable grace period before escalating to SIGKILL, and investigate why the polite request failed. Repeatedly forcing processes with SIGKILL hides the underlying problem and can leave data in an inconsistent state.

Finally, remember that signals can be sent to process groups and sessions, not just individual PIDs. A negative PID targets a process group, which is how a shell signals an entire pipeline. Using the wrong sign can signal far more processes than intended, so verify with `ps -o pgid` before sending. [[Job-Control]] explains process groups.
## Summary

Signals are asynchronous notifications that tell a process to terminate, stop, continue, or handle an event. SIGTERM is a polite request, SIGKILL and SIGSTOP cannot be caught, and terminal keystrokes generate SIGINT and SIGTSTP for the foreground process group. Process groups and sessions distribute signals to related processes, which is the basis of job control. Using signals deliberately and checking targets before sending them is essential for safe process management.

## References

- [signal(7) — Linux manual page](https://man7.org/linux/man-pages/man7/signal.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [kill(1) — Linux manual page](https://man7.org/linux/man-pages/man1/kill.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [pkill(1) — Linux manual page](https://man7.org/linux/man-pages/man1/pkill.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [stty(1) — Linux manual page](https://man7.org/linux/man-pages/man1/stty.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [signal-safety(7) — Linux manual page](https://man7.org/linux/man-pages/man7/signal-safety.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
