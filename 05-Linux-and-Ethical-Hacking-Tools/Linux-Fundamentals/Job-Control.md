---
title: Job Control in the Shell
aliases:
  - Shell Job Control
  - Foreground and Background Jobs
tags:
  - linux
  - shell
  - process
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Job Control in the Shell

> [!info]+ Key idea
>
> Job control is the shell's ability to manage multiple pipelines within one session by organising them into process groups and deciding which group may use the terminal. It lets a user suspend a running command with Ctrl-Z, move it to the background with `bg`, and bring it back with `fg`.

## Introduction and purpose

When working interactively, you often want to run more than one thing at a time: start a long-running process, do something else, then return to it. Job control makes this possible. The shell assigns each pipeline a job number, tracks its process group, and arbitrates access to the terminal so that only one job at a time is in the foreground.

Job control is a shell feature built on kernel primitives: sessions, process groups, and signals. A session groups related process groups and is tied to a controlling terminal, which is created by a login or by `setsid`. The foreground process group may read from the terminal and receives terminal-generated signals such as SIGINT and SIGTSTP. Background groups receive SIGTTIN if they try to read. [[Signals-Linux-Job]] covers the signals, and [[Terminal-Emulators]] covers the pseudo-terminal layer.

This matters in daily administration and in labs, where long scans or log followers are commonly put in the background. It also matters operationally because misunderstanding job control leads to processes dying when a terminal closes, which is addressed in [[Background-Processes]].

## Jobs, process groups, and sessions

The three concepts are distinct:

- A process group is a set of processes with a shared process group ID. A pipeline normally forms one group, so signalling the group signals all its stages.
- A session is a set of process groups created by a session leader, typically the login shell. A session can have one controlling terminal.
- A job is the shell's abstraction for a pipeline it is tracking, usually corresponding to one process group.

When you start a pipeline in the foreground, the shell places its processes in a new process group and gives that group control of the terminal. When you suspend it with Ctrl-Z, the terminal driver sends SIGTSTP to the foreground group. The processes stop, and the shell regains control of the terminal, prints a status message with a job number, and returns to the prompt.

The shell maintains a table of jobs. Each has a number such as `%1` and a state such as Running, Stopped, or Done. The special notations `%%` refer to the current job, `%-` to the previous job, and `%n` to a specific job. You can also refer to a job by a unique prefix of its command.

## Practical: managing jobs

The following assumes Ubuntu 24.04 or Kali 2025.x with Bash in an interactive terminal. Output is illustrative.

Start a long-running job in the foreground:

```bash
sleep 300
```

While it runs, press Ctrl-Z. Illustrative output:

```text
[1]+  Stopped                 sleep 300
```

List jobs:

```bash
jobs
```

Illustrative output:

```text
[1]+  Stopped                 sleep 300
```

Resume it in the background:

```bash
bg
```

Illustrative output:

```text
[1]+ sleep 300 &
```

Bring it back to the foreground:

```bash
fg
```

The shell gives the job control of the terminal again. Press Ctrl-C to terminate it with SIGINT:

```text
[1]+  Interrupt               sleep 300
```

Start a job directly in the background with `&`:

```bash
sleep 300 &
```

Illustrative output:

```text
[2] 1250
```

The number in brackets is the job number, and the other number is the process ID of the pipeline's last process. To find all PIDs in the job:

```bash
jobs -l
```

Illustrative output:

```text
[2]+  1250 Running                 sleep 300 &
```

Use the job specification with builtins:

```bash
kill %2
```

This signals the job's process group. Using `kill 1250` would signal only one process, which matters for a pipeline.

See the status of all jobs and their process groups:

```bash
ps -o pid,ppid,pgid,sid,stat,tty,comm
```

Illustrative output:

```text
  PID  PPID  PGID   SID STAT TT       COMMAND
 1204  1200  1204  1204 Ss   pts/0    bash
 1250  1204  1250  1204 S    pts/0    sleep
```

The shell and sleep share the same session ID, but sleep has its own process group, which is why it can be managed as a job.

> [!warning]+ Authorized use only
>
> Practise job control only in a local lab terminal. Do not suspend or kill processes belonging to other users or services, and verify job numbers before signalling, since `%1` may not be the job you expect if you have several.

## Foreground and background behaviour

The foreground job has control of the terminal. It can read input and receives terminal-generated signals. The shell waits for it to finish or stop before displaying a prompt.

A background job runs without terminal control. It can write output to the terminal, which is why background jobs sometimes print messages that interleave with your work. If it tries to read from the terminal, the kernel sends SIGTTIN and stops it. To provide input, redirect from a file or a here document. If background writes are restricted by terminal settings, SIGTTOU may stop it; the `toggled` behaviour is controlled by `stty`.

States reported by `jobs` are:

- Running: the process is executing or ready to run.
- Stopped: the process has been suspended, usually by SIGTSTP or SIGSTOP, and can be resumed with `bg` or `fg`.
- Done: the process finished; the entry may appear once before the shell discards it.

A stopped background job remains in memory and holds its resources. It does not release file descriptors or locks, which can block other processes. Treat stopped jobs as something to resolve before logging out; Bash warns if you try to exit with stopped jobs, and a second exit attempts to terminate them.

Job control is available only in interactive shells with a controlling terminal. Scripts normally run with `monitor` mode off, so `&` still starts background processes but the `jobs`, `fg`, and `bg` facilities are unavailable. Enable it in a script with `set -m` if needed, though this is uncommon.

## Disowning and terminal closure

When a terminal closes, the kernel sends SIGHUP to the session's controlling processes. Background jobs that remain in the shell's job table typically receive it and terminate. This is why a long process started with `&` may die when you close the terminal window.

The `disown` builtin removes a job from the shell's job table:

```bash
sleep 300 &
disown %1
```

After disowning, the shell no longer tracks the job and does not send it SIGHUP on exit, so it may survive. However, the process may still be in the same session and receive signals from other sources, so `nohup` or `setsid` is often more reliable. [[Background-Processes]] compares these approaches in detail.

A practical example with a log follower:

```bash
tail -f /var/log/syslog > /tmp/syslog-follow.txt 2>&1 &
jobs -l
disown
```

This starts a follower, records its PID, and detaches it from the shell's job control. Redirecting both streams to a file prevents terminal output from interfering with later work.

## Security analysis

Job control has several security implications:

- A background process that continues after logout may retain access with the user's credentials, which is useful for legitimate daemons but also for persistence.
- Stopped jobs consume memory and may hold locks or file descriptors, which an attacker could use to exhaust resources.
- A process can be suspended to evade time-based monitoring or to delay execution until a certain condition.
- Referring to jobs by number can target the wrong process if the job table has changed, so verify with `jobs -l` before signalling.
- Background jobs writing to a terminal can leak output to anyone watching the screen or scrollback.

Detection commands:

```bash
jobs -l
ps -eo pid,ppid,pgid,sid,stat,user,comm
who
```

Reviewing stopped and background processes, along with their session IDs, reveals unexpected activity. A process in a strange session or a stopped process that should be running may warrant investigation. [[Privilege-Escalation-Misconfigurations]] discusses persistence through background processes and service configuration.

## Advanced: the monitor option and process groups in scripts

Bash's `set -m` enables monitor mode, which turns on job control. In interactive shells it is on by default. When enabled, the shell places each pipeline in its own process group and manages terminal access. When disabled, background jobs share the shell's process group, which is why `kill %1` is unavailable.

In scripts, monitor mode is usually unnecessary and can cause surprises because the script may not have a controlling terminal. However, it is useful when a script launches several concurrent workers and needs to manage them as groups. Use `wait` with job specifications to collect statuses:

```bash
sleep 2 &
job1=$!
sleep 3 &
job2=$!
wait "$job1"
echo "first finished with $?"
wait "$job2"
echo "second finished with $?"
```

Illustrative output:

```text
first finished with 0
second finished with 0
```

The `wait` builtin is the script-friendly counterpart to interactive job control. It also returns the status of a process terminated by a signal, as discussed in [[Exit-Codes]].

Process groups matter beyond the shell. When a service manager stops a unit, it often signals the entire control group or process group so that child processes are cleaned up. Container runtimes do the same for the container's main process group. Understanding the relationship between shells and process groups helps when debugging processes that survive a shutdown.

Another advanced detail is the difference between a job and a pipeline element. A pipeline of three commands creates three processes in one process group, and the shell treats them as one job with one job number. Suspending the pipeline with Ctrl-Z sends SIGTSTP to the whole group, so all three stop together. Resuming with `bg` sends SIGCONT to the group. [[Pipes]] explains how the processes are connected.

## Common mistakes and misconceptions

Assuming `&` makes a process independent of the terminal is wrong; it may still receive SIGHUP on logout.

Using a PID instead of a job specification to signal a pipeline only targets one process; use `%n` to signal the group.

Expecting `jobs` to work in a script is wrong unless monitor mode is enabled and a terminal exists.

Leaving stopped jobs around wastes resources and can hold locks; resolve them before logging out.

Assuming background jobs can read from the terminal is wrong; they receive SIGTTIN and stop.

## Job control in a multiplexer

Terminal multiplexers such as tmux and screen maintain a server process that owns pseudo-terminals and sessions. When you detach from a tmux session, the server keeps the sessions alive, so processes continue running and job control remains available when you reattach. This is why a long interactive job inside tmux behaves differently from the same job started with `&` in a plain terminal. [[Terminal-Emulators]] explains the pseudo-terminal layer.

A practical lab workflow:

```bash
tmux new -s lab
# start a long job inside the session
sleep 600
# press Ctrl-B then D to detach
tmux attach -t lab
```

Illustrative output after reattaching shows the shell exactly as it was. The job survived because the multiplexer's server, not the terminal emulator, owns the session. Closing the terminal emulator window does not send SIGHUP to the multiplexed shell. This makes tmux a convenient choice for interactive long-running work, while a service unit remains better for permanent work. [[Background-Processes]] compares these approaches.

## Common job-control problems

A background job that stops immediately when it tries to read input has received SIGTTIN. The fix is to redirect its input:

```bash
cat > /dev/null &
```

Illustrative output:

```text
[1]+  Stopped                 cat > /dev/null
```

This job stops because `cat` still reads from the terminal even though its output was redirected. Background jobs that read from the terminal receive SIGTTIN and stop. The correct form provides input from a file:

```bash
cat /etc/hosts > /dev/null &
```

This completes successfully because input comes from a file. The lesson is that background jobs need explicit input handling. [[Redirection]] covers the operators.

Another common problem is losing track of job numbers. Use `jobs -l` to see job numbers alongside PIDs, and refer to a job by `%n` rather than by a guessed PID. A pipeline's job specification signals the whole process group, which is usually what you want. [[Signals-Linux-Job]] explains process groups.

If a background job's output interleaves with your work, redirect it to a file. If you need to see it later, use `tail -f` in a separate terminal or a multiplexer pane. A job that was started with output to the terminal can often be left running and its output simply ignored, but a cleaner approach is to restart it with proper redirection.

## Job control and resource management

Stopped jobs remain in memory and hold resources such as file descriptors and locks. A user with many stopped jobs may exhaust process limits or block other operations. Bash warns when you try to exit with stopped jobs, and a second exit attempts to terminate them. Treat that warning seriously and resolve the jobs deliberately:

```bash
jobs
fg %1
```

Then terminate with Ctrl-C or continue in the background with `bg`. Leaving stopped jobs indefinitely is poor hygiene and may be used by an attacker to consume resources.

Systemd's `user` scope provides a more structured approach to running several concurrent tasks for a user. Processes started with `systemd-run --user` are tracked by the manager rather than by the shell, so they survive terminal closure and can be inspected with `systemctl --user list-units`. This is increasingly relevant on modern distributions where the user manager is always present. [[Background-Processes]] discusses service units.

## Security perspective on jobs

From a defensive standpoint, the shell's job table is ephemeral and disappears when the shell exits, so it is not a reliable audit source. The process table and system logs are better places to look for long-running or detached activity. Check for processes whose session ID does not match any active login, or whose parent is init despite having been started recently. [[Background-Processes]] lists detection commands.

An attacker who gains interactive access may use job control to suspend a security agent temporarily, perform an action, and resume it, hoping to avoid detection. Continuous monitoring rather than point-in-time observation is the defence. [[Privilege-Escalation-Misconfigurations]] discusses persistence and evasion through processes.

Finally, remember that job control is unavailable in non-interactive shells. A script that calls `fg` or `bg` will fail. Scripts should use `wait` and explicit PIDs instead, as described in [[Exit-Codes]] and [[Background-Processes]]. This is another instance of the general rule that interactive conveniences do not transfer to automation.
## Summary

Job control is the shell's management of pipelines as jobs, backed by kernel sessions and process groups. Only the foreground group may use the terminal, and terminal keystrokes generate signals for that group. Commands such as `jobs`, `fg`, `bg`, `&`, and `disown` operate on this structure. Understanding it explains why background jobs stop when they read input, why closing a terminal kills them, and how to manage concurrent work safely.

## References

- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [job control — GNU Bash manual](https://www.gnu.org/software/bash/manual/html_node/Job-Control.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [setpgid(2) — Linux manual page](https://man7.org/linux/man-pages/man2/setpgid.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [setsid(2) — Linux manual page](https://man7.org/linux/man-pages/man2/setsid.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [termios(3) — Linux manual page](https://man7.org/linux/man-pages/man3/termios.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [GNU Bash manual — Builtins for job control](https://www.gnu.org/software/bash/manual/html_node/Builtins.html) — Free Software Foundation, current. Accessed 2026-11-25.
