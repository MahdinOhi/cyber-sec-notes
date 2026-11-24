---
title: Background Processes on Linux
aliases:
  - Background Jobs
  - nohup
  - setsid
tags:
  - linux
  - shell
  - process
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Background Processes on Linux

> [!info]+ Key idea
>
> A background process runs without occupying the shell's prompt. Starting one with `&` is simple, but keeping it alive after logout requires understanding SIGHUP, sessions, and the differences between `disown`, `nohup`, `setsid`, and a service manager.

## Introduction and purpose

Long-running work such as a log follower, a backup, or a lab scan should not block the terminal. Placing a command in the background with `&` lets the shell return to the prompt immediately while the command continues. This is one of the most common shell idioms.

However, a background process started from an interactive shell is still tied to that shell's session and terminal. When the terminal closes, the kernel sends SIGHUP and the process usually dies. Many learners discover this the hard way after a long job disappears when they disconnect an SSH session. Understanding the mechanisms lets you choose the right tool: `disown` for a job you want to forget, `nohup` for one that should ignore hangup, `setsid` for one that needs a new session, or a service unit for something that should be managed by the system.

This note builds on [[Job-Control]], [[Signals-Linux-Job]], [[Command-Execution]], and [[Terminal-Emulators]]. It also relates to [[Pipes]] and [[Redirection]] because output handling is a practical part of running jobs unattended.

## Starting a background process

The simplest form appends `&` to a command:

```bash
sleep 300 &
```

Illustrative output:

```text
[1] 1250
```

The shell prints a job number and a PID, then returns to the prompt. The command runs in the background as a member of the shell's session. Its standard input is redirected from `/dev/null` in many shells if it is not explicitly redirected, which means a background command that tries to read input fails immediately rather than being stopped by SIGTTIN. Standard output and error remain connected to the terminal, so the job's messages may interleave with your work.

To avoid that, redirect output:

```bash
sleep 300 > /tmp/job.log 2>&1 &
```

This sends both streams to a file. It is good practice for any unattended job because it preserves output for later inspection and keeps the terminal clean. [[Redirection]] explains why `2>&1` must come after `>`.

For a lab scan that writes a result file:

```bash
nmap -sV 192.168.56.10 > /tmp/lab-scan.txt 2>&1 &
```

This is safe in an authorized lab network and demonstrates the pattern. Use `jobs -l` to see the job and its PID.

## Why background jobs die on logout

When a terminal is closed, the kernel sends SIGHUP to the session leader and to the foreground process group. The shell, as session leader, may forward SIGHUP to its jobs. The default action for SIGHUP is termination, so background jobs usually die.

There are several ways to change this:

- `disown` removes the job from the shell's job table, so the shell does not send it SIGHUP on exit. The process remains in the same session but may still receive signals from the terminal driver.
- `nohup` runs a command with SIGHUP ignored, and redirects output to a file if it would otherwise go to the terminal.
- `setsid` starts the command in a new session with a new process group, detaching it from the controlling terminal entirely.
- A service manager such as systemd runs the process as a managed service with proper supervision, logging, and restart policy.

Each has a different scope. `disown` is a shell-level action on an existing job. `nohup` and `setsid` are external commands applied when starting a process. Systemd is the right answer for anything that should persist across reboots and be managed operationally.

## Practical: keeping jobs alive

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

Use `nohup`:

```bash
nohup sleep 300 > /tmp/nohup.log 2>&1 &
```

Illustrative output:

```text
[1] 1260
```

`nohup` ignores SIGHUP. If output is not redirected, it writes to `nohup.out` in the current directory and prints a message saying so. Explicit redirection is clearer.

Use `setsid`:

```bash
setsid sleep 300 > /tmp/setsid.log 2>&1 < /dev/null &
```

`setsid` creates a new session, so the process has no controlling terminal. Redirecting input from `/dev/null` prevents any attempt to read from a terminal. Combined with `nohup`, it is very robust:

```bash
nohup setsid sleep 300 > /tmp/detached.log 2>&1 < /dev/null &
```

Use `disown` after starting a job:

```bash
sleep 300 > /tmp/job.log 2>&1 &
disown
```

Confirm the job is gone from the table:

```bash
jobs
```

Illustrative output:

```text
(no output)
```

The process still appears in `ps`:

```bash
ps -eo pid,ppid,sid,stat,comm | grep sleep
```

Illustrative output:

```text
 1260  1204  1204 S    sleep
```

Note that the session ID may still match the shell's session after `disown`, which is why `setsid` is stronger for full detachment.

Use `wait` in a script instead of relying on job control:

```bash
sleep 2 &
pid=$!
echo "waiting for $pid"
wait "$pid"
echo "status: $?"
```

Illustrative output:

```text
waiting for 1250
status: 0
```

> [!warning]+ Authorized use only
>
> Run background jobs only for tasks you are authorized to perform. Do not leave lab scans or credential tools running unattended on shared systems, and always clean up detached processes when finished. Use dummy targets inside 192.168.56.0/24.

## Comparing the detachment methods

| Method | Ignores SIGHUP | New session | Survives logout | Managed |
|---|---|---|---|---|
| `&` alone | No | No | Usually no | Shell job table |
| `disown` | No | No | Often yes | Not tracked |
| `nohup` | Yes | No | Yes | Not tracked |
| `setsid` | Indirectly | Yes | Yes | Not tracked |
| systemd service | Yes | Yes | Yes and reboot | Yes |

The table shows why a service unit is the correct answer for anything operationally important. A unit provides logging through journald, restart policies, dependency ordering, and clean shutdown, none of which the shell methods offer. Creating a user-level systemd unit with `systemd-run --user --unit=mytask command` is a lightweight option on modern desktops.

## Security analysis

Background processes have several security implications:

- A detached process retains the user's credentials and can act long after the user has logged out, which is useful for legitimate work and equally useful for persistence.
- Output redirected to files in world-writable directories can be read or modified by other users. Use a private directory and appropriate permissions.
- An attacker may start a background process that reconnects periodically, providing a persistent foothold. Reviewing processes with unusual session IDs or parentage is a detection technique.
- Processes with ignored SIGHUP may survive administrative shutdown attempts, requiring SIGTERM or SIGKILL.
- Unattended jobs that hold locks or file descriptors can block other operations and cause confusing failures.

Detection commands:

```bash
ps -eo pid,ppid,pgid,sid,stat,user,args
ps -eo pid,stat,args | grep ' Z'
ls -l /tmp/*.log 2>/dev/null
systemctl list-units --type=service --state=running
```

Review processes whose session or parent relationships look unusual. Zombie processes, shown with state `Z`, indicate a parent that has not reaped its children, which may point to a buggy daemon. Check permissions on log files created by background jobs. [[Job-Control]] and [[Privilege-Escalation-Misconfigurations]] cover related concerns.

Remediation for an unexpected detached process is to identify its owner and purpose, terminate it if unauthorized, and investigate how it was started by checking shell history, cron, systemd units, and startup files. Preserve evidence before termination if an incident is suspected.

## Advanced: zombies, orphans, and double forking

When a process exits, it becomes a zombie until its parent calls `wait` to collect its status. A zombie holds only a small kernel entry, but many zombies indicate a parent that is not reaping children. Shells reap their own background jobs, but daemons that spawn many children must handle this explicitly. [[Exit-Codes]] describes the wait status mechanism.

An orphan is a process whose parent has exited. The kernel reparents orphans to init or a subreaper, which then reaps them. This is normal and is one reason a detached process can continue after its starting shell exits.

Traditional daemonisation used a double fork: the parent forks, the child forks again, and the intermediate child exits. The grandchild is then reparented to init, and often calls `setsid` to detach from the terminal, changes working directory to `/`, and closes or redirects standard file descriptors. This pattern, sometimes called becoming a daemon, is largely handled by systemd today, but it appears in older software and in malware. Recognising the pattern helps when analysing process trees.

The `nohup` command sets SIGHUP to ignored, and this disposition is inherited by children unless they change it. A subtlety is that programs run under a terminal multiplexer such as tmux or screen do not need these techniques, because the multiplexer maintains the session and the process keeps its pseudo-terminal. This is why many administrators prefer a multiplexer for interactive long-running work and a service unit for permanent work.

## Common mistakes and misconceptions

Assuming `&` alone keeps a job alive after logout is wrong; SIGHUP usually kills it.

Forgetting to redirect output leads to background messages interfering with interactive work.

Using `disown` and expecting a new session is wrong; it only removes the job from the shell table.

Running a critical long-term service with `nohup` instead of a systemd unit loses logging, restarts, and clean management.

Leaving detached jobs running after a lab consumes resources and may expose data through their output files.

## Choosing the right tool for unattended work

The choice between shell detachment methods and a service manager is a matter of operational requirements. A one-off lab command that should outlive the current terminal is a good candidate for `nohup` combined with `setsid`. A task that must restart after failure, write to journald, and stop cleanly on shutdown belongs in a systemd unit.

A minimal user service illustrates the difference:

```text
[Unit]
Description=Lab log follower

[Service]
ExecStart=/usr/bin/tail -f /var/log/syslog
Restart=on-failure

[Install]
WantedBy=default.target
```

Save this as `~/.config/systemd/user/lab-follow.service`, then enable it:

```bash
systemctl --user daemon-reload
systemctl --user enable --now lab-follow.service
systemctl --user status lab-follow.service
```

Illustrative output shows the service as active with a process ID. Unlike a `nohup` job, this service has a defined lifecycle, logs to the journal, and can be stopped with `systemctl --user stop`. It still runs as the user, so it does not gain privileges, but it is managed. [[Login-Shells]] explains why a graphical terminal session and a systemd user session are related but distinct.

## Output handling for detached jobs

A detached process with no terminal must have somewhere to send output. If standard output or error remain connected to a terminal that later closes, writes may fail with errors. The robust pattern redirects all three standard streams:

```bash
nohup setsid /usr/local/bin/lab-task \
    > /var/tmp/lab-task.log 2>&1 < /dev/null &
```

`> file` handles standard output, `2>&1` sends errors to the same destination, and `< /dev/null` provides immediate end-of-file on input. [[Redirection]] explains why the order of `2>&1` matters. Use a log directory with appropriate permissions, and rotate logs so they do not grow without bound.

For jobs that must produce structured results, write to a dedicated file with a predictable name and set permissions explicitly:

```bash
umask 077
nohup setsid /usr/local/bin/scan > /srv/lab/scan-results.txt 2>&1 &
```

The umask ensures the result file is not readable by other users. [[Umask]] covers the mechanism. Logging sensitive scan output to `/tmp` is a poor practice in a shared environment.

## Verifying detachment

After starting a detached job, verify that it is running and that its session differs from the current one:

```bash
ps -eo pid,ppid,pgid,sid,stat,args | grep 'lab-task'
echo "my session: $(ps -o sid= -p $$)"
```

Illustrative output:

```text
 1400     1  1400  1400 S    /usr/local/bin/lab-task
my session:    1204
```

The process's parent is 1 and its session ID differs from the shell's, which confirms detachment. If the parent is still the shell, the process was not fully detached. Checking this avoids the common mistake of assuming `&` alone is sufficient. [[Job-Control]] explains the session and process-group model.

## Cleaning up detached processes

Detached work is easy to start and easy to forget. Maintain a list of jobs you have launched, with their PIDs and purpose, and remove them when the lab is finished:

```bash
kill -TERM 1400
sleep 1
ps -p 1400 -o pid=,stat=,args= || echo "process gone"
```

Illustrative output:

```text
process gone
```

Use SIGTERM first so the process can clean up, and escalate to SIGKILL only if it refuses. [[Signals-Linux-Job]] explains why SIGKILL prevents cleanup. For systemd services, use `systemctl --user stop` and `disable` instead of killing the process directly, so the manager's state stays consistent. Cleanup is part of every lab and prevents resource leaks and lingering access paths.
## Background jobs and shell history

Commands started with `&` are recorded in shell history like other commands, but the history entry contains only the launch command, not its later output. If a background job writes to a file, that file is the record of its work. This is another reason to redirect output deliberately and to store results in a known location with appropriate permissions. [[Shells]] notes that history is not a reliable audit source; background jobs reinforce the point.

A useful habit is to echo the job's PID into a file when starting important work:

```bash
sleep 300 > /tmp/longjob.log 2>&1 < /dev/null &
echo $! > /tmp/longjob.pid
```

Illustrative output of `cat /tmp/longjob.pid`:

```text
1420
```

The PID file makes it possible to check or terminate the job later, even from a new shell that has no job table entry. Verify with `ps -p "$(cat /tmp/longjob.pid)"`. Remove the PID file when the job finishes so it does not become stale. [[Signals-Linux-Job]] explains how to terminate the process politely.

## Resource considerations

Every background process consumes memory, file descriptors, and possibly CPU. Starting many of them in a lab can degrade performance or hit user process limits. Check with:

```bash
ulimit -u
ps -u "$USER" -o pid,stat,comm | wc -l
```

Illustrative output:

```text
156
```

The first line shows the process limit and the second the current count for the user. If a lab requires many concurrent tasks, a job queue or a simpler sequential script is often better than dozens of detached processes. [[Job-Control]] notes that stopped jobs also hold resources.

## When a terminal multiplexer is the right answer

If the goal is to keep an interactive session alive across disconnections, a multiplexer such as tmux is simpler than detachment. It preserves the shell, its job table, environment, and screen state. `tmux new -s lab` creates a named session, `Ctrl-B D` detaches, and `tmux attach -t lab` returns. Processes continue running because the multiplexer server owns the pseudo-terminal. [[Terminal-Emulators]] explains the PTY layer.

For work that must survive a reboot, be managed, and produce structured logs, a systemd user or system service is the right answer, as shown earlier. The distinction is useful: multiplexers preserve interactive context, detachment keeps a single process alive, and service managers provide lifecycle management. Choosing correctly avoids fragile setups that break at the first disconnection.

## Cleaning up a lab

At the end of a lab that used background jobs, terminate them and remove their output files:

```bash
if [ -f /tmp/longjob.pid ]; then
    kill -TERM "$(cat /tmp/longjob.pid)" 2>/dev/null || true
    rm -f /tmp/longjob.pid /tmp/longjob.log
fi
```

Illustrative verification:

```bash
pgrep -af 'sleep 300' || echo "no leftover job"
```

Illustrative output:

```text
no leftover job
```

[[Privilege-Escalation-Misconfigurations]] emphasises cleanup because lingering processes can retain access. A disciplined cleanup is part of every lab in this domain.
## Summary

Background processes let work continue while the shell remains usable, but a job started with `&` remains tied to the shell session and usually dies on logout. `disown`, `nohup`, and `setsid` address different aspects of detachment, while a systemd service is the proper solution for managed, persistent work. Redirecting input and output, checking process state, and cleaning up detached jobs are essential habits.

## References

- [nohup(1) — Linux manual page](https://man7.org/linux/man-pages/man1/nohup.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [setsid(1) — Linux manual page](https://man7.org/linux/man-pages/man1/setsid.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [signal(7) — Linux manual page](https://man7.org/linux/man-pages/man7/signal.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [systemd.service(5) — Linux manual page](https://man7.org/linux/man-pages/man5/systemd.service.5.html) — systemd project, current. Accessed 2026-11-25.
- [daemon(7) — Linux manual page](https://man7.org/linux/man-pages/man7/daemon.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
