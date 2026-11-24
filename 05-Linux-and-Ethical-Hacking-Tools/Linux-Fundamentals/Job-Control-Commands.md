---
title: Job Control Commands
aliases:
  - jobs command
  - fg command
  - bg command
  - kill command
  - nohup command
  - disown command
tags:
  - linux
  - command-reference
  - shell
  - processes
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Job Control Commands

> [!info]+ Key idea
>
> Job control lets you start a process in the background, move it between foreground and background, suspend and resume it, and send signals to it. `jobs`, `fg`, `bg`, `kill`, `pkill`, `killall`, `nohup`, `disown`, and `wait` are the commands that make this work.

A job is a pipeline or command started by a shell, which the shell tracks with a job number. A process is the running program itself, identified by a process ID (PID). A foreground job occupies the terminal and receives keyboard input; a background job runs without occupying the terminal. Only one job can be in the foreground at a time in a given shell.

Signals are short messages delivered to processes to ask them to do something. `SIGINT` (signal 2, sent by `Ctrl+C`) asks a process to interrupt. `SIGTSTP` (signal 20, sent by `Ctrl+Z`) asks it to stop temporarily. `SIGCONT` (signal 18) resumes a stopped process. `SIGTERM` (signal 15) asks it to terminate politely, and `SIGKILL` (signal 9) forces immediate termination and cannot be caught or ignored.

```mermaid
stateDiagram-v2
    [*] --> Foreground: "start command"
    Foreground --> Background: "Ctrl+Z then bg"
    Foreground --> Stopped: "Ctrl+Z"
    Background --> Foreground: "fg"
    Stopped --> Foreground: "fg"
    Stopped --> Background: "bg"
    Background --> Running: "still executing"
    Foreground --> [*]: "completes"
    Background --> [*]: "completes"
```

The diagram shows the movement between foreground, background, and stopped states. A stopped process is not using CPU; a background process may be actively running.

---

## jobs

Purpose. `jobs` lists the jobs that the current shell is tracking, along with their job numbers and states. It is a shell builtin in bash, zsh, and other common shells. It answers "what did I start in this shell and what state is it in?".

Syntax.

```text
jobs [OPTION]... [JOB...]
```

Important options.

- `-l` / `--jobs`: list process IDs in addition to job numbers.
- `-p` / `--pid`: list only process IDs of job leaders.
- `-n` / `--newest`: show only the job that changed state most recently.
- `-r` / `--running`: show only running jobs.
- `-s` / `--stopped`: show only stopped jobs.
- `-x COMMAND`: replace the job number with the given command when printing.

Arguments. Optional job specifications. A job spec begins with `%`, for example `%1` for job 1, `%+` for the current job, `%-` for the previous job, and `%name` for a command whose name starts with the given text.

Privileges. No special privileges. `jobs` only reports on jobs belonging to the current shell.

Expected output (illustrative). A listing looks like:

```text
[1]  1234 Running                 sleep 300 &
[2]- 1240 Stopped                 vim notes.txt
[3]+ 1250 Running                 ping -c 100 192.168.56.10
```

The number in brackets is the job number. The `+` marks the current job and `-` the previous one, which is what `%+` and `%-` refer to.

Practical examples.

```bash
sleep 300 &
jobs
jobs -l
jobs -r
jobs -s
```

Common errors.

- No output from `jobs`: the shell has no tracked jobs, or the command was run in a different shell. Each shell tracks only its own jobs.
- `jobs: job not found`: the job number is wrong or the job has finished.
- Jobs disappearing after closing a terminal: the shell sent hangup signals to them. Use `nohup` or `disown` if they must survive.
- Expecting `jobs` to show system services: it only shows jobs started from that shell. Use `ps` for all processes.

Security implications. `jobs` is read-only and reveals only the shell's own background work. Its security relevance is as a check before logging out: a lingering background process may be a long-running scan or a tool you forgot to stop. In labs, use `jobs` to confirm that all test processes are accounted for before cleanup. An unexpected job in a shell you did not start could indicate that someone else has used that session.

Verification. Cross-check with `ps -ef` or `ps -u "$USER"` for the process IDs shown by `jobs -l`. Confirm a job is gone by running `jobs` again after it finishes.

Related commands. `fg` and `bg` move jobs between states. `kill` sends signals. `ps` lists all processes. `wait` waits for job completion. `nohup` and `disown` detach jobs from the shell.

Implementation differences. `jobs` is defined by POSIX as a shell builtin, so it exists in bash, dash, zsh, ksh, and BusyBox ash. Option letters such as `-l`, `-p`, `-n`, `-r`, and `-s` are common but not identical in every shell; check the shell's manual. Job specifications beginning with `%` are shell syntax, not OS features.

---

## fg

Purpose. `fg` brings a background or stopped job into the foreground, giving it control of the terminal. It is a shell builtin and is the way to interact with a program you previously suspended or started in the background.

Syntax.

```text
fg [JOB]
```

Important options. `fg` has no options. The argument is a job specification such as `%1` or `%+`. With no argument, `fg` uses the current job, indicated by `+` in `jobs` output.

Arguments. An optional job specification.

Privileges. No special privileges; the job must belong to the current shell.

Expected output (illustrative). `fg` typically prints the command it is bringing forward and then the program's own output appears:

```text
ping -c 100 192.168.56.10
64 bytes from 192.168.56.10: icmp_seq=1 ttl=64 time=0.42 ms
```

Practical examples.

```bash
sleep 300 &
jobs
fg %1
vim notes.txt
Ctrl+Z
fg
```

The sequence with `vim` shows the common pattern: start an editor, suspend it with `Ctrl+Z`, run another command, then return with `fg`.

Common errors.

- `fg: job not found`: the job number is wrong or the job already finished.
- `fg: no job control in this shell`: the shell does not support job control, common in non-interactive scripts and some minimal shells.
- A stopped job that will not resume interactively: check whether it is waiting for input that the terminal cannot provide.
- Forgetting which job is current: run `jobs` first and look for the `+` marker.

Security implications. `fg` is read-only with respect to files but changes which process receives terminal input. Bringing a password prompt or an interactive tool to the foreground is normal, but be aware that anything typed goes to that process. In labs, use `fg` deliberately to inspect a background tool's output before cleaning up.

Verification. After `fg`, confirm the job no longer appears as background in `jobs`. When it finishes, the shell prompt returns. Use `ps` to confirm the process is still present while it runs.

Related commands. `bg` resumes a job in the background. `jobs` lists jobs. `Ctrl+Z` suspends the foreground job. `kill -CONT PID` resumes a stopped process from outside the shell.

Implementation differences. `fg` is a POSIX shell builtin and behaves consistently across bash, dash, zsh, and BusyBox ash. Job specifications such as `%1` and `%+` are shell syntax and may differ in edge cases, such as `%-` in shells other than bash.

---

## bg

Purpose. `bg` resumes a stopped job in the background, letting it continue running without occupying the terminal. It is the companion to `Ctrl+Z` and `fg`, and it is how you move a command you started in the foreground into the background after realising it will take a while.

Syntax.

```text
bg [JOB]
```

Important options. `bg` has no options. With no argument, it resumes the current job marked with `+`.

Arguments. An optional job specification.

Privileges. No special privileges; the job must belong to the current shell.

Expected output (illustrative). `bg` prints the job specification and command:

```text
[1]+ ping -c 100 192.168.56.10 &
```

Practical examples.

```bash
find / -name '*.conf' 2>/dev/null
Ctrl+Z
bg
jobs
```

The sequence starts a long search in the foreground, suspends it, then resumes it in the background so the terminal is free.

Common errors.

- `bg: job not found`: the job number is wrong or the job finished.
- A resumed job immediately stopping again: it may be trying to read from the terminal, which is not allowed in the background. The shell usually stops it with a "stopped (tty input)" message. Bring it to the foreground with `fg` and provide input, or redirect its input from a file.
- Confusing a stopped job with a running background job: `jobs` shows `Stopped` versus `Running`.
- Expecting background output to appear immediately: it writes to the terminal asynchronously and can interleave with other output.

Security implications. `bg` itself is harmless, but a forgotten background process can keep running after you think a task is finished, continuing to generate traffic or consume resources. In labs, always check `jobs` and `ps` at cleanup. A background job that reads or writes files continues to do so with your privileges, so understand what it does before backgrounding it.

Verification. Run `jobs` and confirm the state changed to `Running`. Use `ps` to see the process still active, and `tail` on any output file to confirm progress.

Related commands. `fg` brings a job forward. `jobs` lists jobs. `&` starts a command in the background directly. `nohup` and `disown` make background jobs survive shell exit.

Implementation differences. `bg` is a POSIX shell builtin with consistent behaviour across common shells. The job specification syntax and the exact printed format vary slightly between bash, zsh, and BusyBox ash.

---

## kill

Purpose. `kill` sends a signal to a process or job. Despite the name, it is primarily a signalling tool: the default signal `SIGTERM` asks a process to terminate politely, but other signals pause, resume, or query processes. `kill` exists both as a shell builtin and as an external program, and the builtin additionally accepts job specifications such as `%1`.

Syntax.

```text
kill [OPTION]... PID...
kill [-SIGNAL] JOB
```

Important options.

- `-l` / `--list`: list available signal names. With an argument, translate a signal number to a name or vice versa.
- `-s SIGNAL` / `--signal=SIGNAL`: specify the signal by name or number, for example `-s TERM` or `-s 15`.
- `-SIGNAL`: shorthand form, for example `kill -9 1234` or `kill -HUP 1234`.
- `-p` (some versions): print the process ID without sending a signal.
- `-q` (some shells): suppress warnings about processes that do not exist.

Common signals.

- `1 SIGHUP`: hangup, often used to ask a daemon to reload configuration.
- `2 SIGINT`: interrupt, equivalent to `Ctrl+C`.
- `9 SIGKILL`: force kill; cannot be caught or ignored, and gives the process no chance to clean up.
- `15 SIGTERM`: default, polite termination request.
- `18 SIGCONT`: continue a stopped process.
- `19 SIGSTOP`: stop a process; cannot be caught or ignored.
- `20 SIGTSTP`: terminal stop, equivalent to `Ctrl+Z`.

Arguments. One or more process IDs or job specifications.

Privileges. You can signal processes you own. Root can signal any process. Sending SIGKILL to another user's process as normal user fails with "Operation not permitted".

Expected output (illustrative). `kill` is silent on success. A failure looks like:

```text
bash: kill: (99999) - No such process
```

Practical examples.

```bash
kill 1234
kill -TERM 1234
kill -9 1234
kill -l
kill -HUP 842
kill %1
kill -CONT 1240
```

Always try plain `kill PID` first and allow the process a moment to exit. Use `-9` only when a process refuses to terminate, because it skips cleanup and can leave temporary files or inconsistent state.

Common errors.

- `No such process`: the PID is wrong or the process already exited. Confirm with `ps -p PID`.
- `Operation not permitted`: you do not own the process. Use `sudo` only when you understand the consequence.
- Killing the wrong PID: always verify with `ps -p PID -o pid,user,cmd` before signalling, especially with `-9`.
- Expecting a killed process to disappear immediately: it may be a zombie until its parent reaps it, or it may be uninterruptible while waiting for I/O.
- Using `kill -9` routinely: it prevents graceful shutdown and can corrupt state.

Security implications. `kill` is a direct process-control tool. Attackers use it to stop security agents, logging daemons, or competing malware, so unexpected process terminations are a detection signal. Defenders use it to contain a malicious process after identification. Because PIDs are reused, killing by a stale PID can affect an unrelated process; verify identity first. In labs, use `kill` to stop test processes and confirm cleanup with `ps`. Never use it to disrupt systems outside your authorized scope.

Verification. Confirm with `ps -p PID`; no output means the process is gone. Check for zombies with `ps aux | grep defunct`. If a process survives SIGTERM, investigate why before escalating to SIGKILL. Use `jobs` to confirm a job ended.

Related commands. `pkill` and `killall` kill by name. `kill -CONT` resumes stopped processes. `ps` identifies PIDs. `top` and `htop` can send signals interactively. `trap` lets a script handle signals. `wait` waits for completion.

Implementation differences. POSIX specifies `kill` with `-l`, `-s`, and numeric PIDs. GNU coreutils provides an external `/bin/kill` with `--list` and `--signal`. Shell builtins accept job specifications such as `%1`, which the external command does not. BSD `kill` supports `-l` and `-s` with similar meanings. BusyBox `kill` includes a builtin with the common options.

---

## pkill and killall

Purpose. `pkill` and `killall` send signals to processes selected by name or other attributes rather than by PID. `pkill` matches against the process name and can filter by user, parent, terminal, and other criteria; `killall` matches by command name. They are convenient but riskier than `kill` because a broad pattern can signal many processes at once.

Syntax.

```text
pkill [OPTION]... PATTERN
killall [OPTION]... NAME...
```

Important options for pkill.

- `-u USER` / `--user USER`: match processes owned by USER.
- `-U UID`: match by real user ID.
- `-P PID` / `--parent PID`: match children of PID.
- `-t TTY` / `--terminal TTY`: match processes attached to a terminal.
- `-f` / `--full`: match against the full command line rather than only the process name.
- `-x` / `--exact`: require an exact match of the name.
- `-n` / `--newest` and `-o` / `--oldest`: select only the newest or oldest matching process.
- `-SIGINAL` or `--signal SIGNAL`: choose the signal, defaulting to SIGTERM.
- `-l` / `--list-name`: list signal names.
- `-e` / `--echo`: echo what was signalled.

Important options for killall.

- `-u USER`: match processes owned by USER.
- `-i` / `--interactive`: ask before killing each process.
- `-q` / `--quiet`: suppress warnings when no process matched.
- `-s SIGNAL` / `--signal SIGNAL`: choose the signal.
- `-e` / `--exact`: require an exact name match.
- `-r REGEX` (GNU): treat NAME as a regular expression.
- `-v` / `--verbose`: report success.
- `-w` / `--wait`: wait for the processes to die.

Arguments. A pattern or command name. With `-f`, pkill's pattern can match a full command line, which is powerful and dangerous.

Privileges. You can signal your own processes; root can signal any.

Expected output (illustrative). Both are normally silent. With `pkill -e` or `killall -v`, output looks like:

```text
killed (pid 1240): ping -c 100 192.168.56.10
```

Practical examples.

```bash
pkill -u student ping
pkill -f 'python3 suspect.py'
pkill -x sshd
killall -i firefox
killall -q oldworker
pkill -TERM -P 1234
```

The second example illustrates the danger of `-f`: the pattern may match unrelated commands containing the same text. Preview matches with `pgrep -af PATTERN` before signalling.

Common errors.

- `pkill: no matching processes`: the pattern did not match. Check with `pgrep`.
- Killing too much with a broad pattern: `-f 'python'` could match many unrelated processes. Use `-x` or a specific user filter.
- `killall: command not found` on some systems: install `psmisc`. On BSD, killall has a different meaning and kills all processes possible.
- Processes immediately respawning: a parent or supervisor may restart them. Identify and stop the supervisor first.
- Signal delivered but service still running: it may be managed by systemd, which restarts it. Use systemctl for services.

Security implications. pkill and killall are high-impact commands. Attackers use them to disable security tooling or to clean up competing processes. Defenders use them for rapid containment, but a mistaken pattern can cause an outage. Always preview with `pgrep -a` or `ps`, use the narrowest match possible, and prefer `kill PID` when you know the exact process. Signal-based termination is logged by process auditing if configured, which supports investigation. Use these commands only on hosts you are authorized to manage.

Verification. List matches first with `pgrep -a PATTERN` or `ps aux | grep NAME`. After signalling, confirm with `pgrep` that no matches remain and with `systemctl status` if the process is a service. Check for respawned processes.

Related commands. `kill` signals by PID. `pgrep` finds PIDs by pattern. `ps` lists processes. `killall5` on some systems signals all processes except itself. `systemctl stop` for services.

Implementation differences. GNU/Linux `pkill` and `killall` come from the `procps` and `psmisc` packages respectively. BSD `killall` has different semantics and can kill processes system-wide by default; macOS includes it with a distinct option set. BusyBox provides a simple `killall` in many builds. The `-f` and `-u` options are common to pkill across implementations, but the exact matching rules for process names differ, so verify with pgrep first.

---

## nohup and disown

Purpose. `nohup` runs a command immune to hangup signals, and `disown` removes a job from the shell's job table so the shell will not send it a hangup when it exits. Both address the same problem: a background process started from an interactive shell usually dies when that shell closes. They are commonly used for long-running lab tasks that must outlive the terminal session.

Syntax.

```text
nohup COMMAND [ARG]... [&]
disown [OPTION]... [JOB...]
```

Important options for nohup.

- `--help` and `--version` (GNU): display help or version.
- By default, nohup redirects standard output to a file named `nohup.out` in the current directory if output is a terminal, and writes a message saying so. Standard error goes to the same place.
- Standard input is redirected from `/dev/null` if it is a terminal, preventing the process from blocking on input.
- Combine with `&` to put the command in the background immediately.

Important options for disown.

- `-h` / `--no-hangup`: mark the job so the shell does not send SIGHUP, but keep it in the job table.
- `-a` / `--all`: apply to all jobs.
- `-r` / `--running`: apply only to running jobs.
- With no option, `disown` removes the job from the job table, so `jobs` no longer lists it and the shell cannot signal it.

Arguments. For nohup, a command and its arguments. For disown, optional job specifications.

Privileges. No special privileges.

Expected output (illustrative). Running nohup prints a message:

```text
nohup: ignoring input and appending output to 'nohup.out'
```

`disown` is silent on success.

Practical examples.

```bash
nohup python3 scan.py &
nohup ./long_task.sh > task.log 2>&1 &
sleep 300 &
disown %1
long_task &
disown -h %1
```

The second example redirects output to a named log file rather than `nohup.out`, which is cleaner for labs. The `disown` examples show removal from the job table and the `-h` variant that keeps the job listed but prevents hangup.

Common errors.

- `nohup: ignoring input and redirecting stderr to stdout` appearing unexpectedly: informational, not an error.
- Assuming `nohup` backgrounds the command: it does not. Add `&`.
- A disowned job still dying: it may receive other signals, or the system may kill processes when the session ends for other reasons such as cgroup cleanup or OOM.
- Job specification errors after disowning: once removed from the job table, `%1` no longer refers to it. Use `ps` and the PID.
- `nohup.out` filling a disk: redirect to a managed location and rotate or delete logs.

Security implications. Detached processes can continue running without an obvious terminal session, which attackers use to maintain long-running tools after disconnecting. Defenders should inventory long-running processes with `ps` and correlate them with expected work. Output written by nohup may contain sensitive data, so protect log files. In labs, document every detached process and kill it during cleanup, since it will not appear in `jobs` after disowning.

Verification. Confirm with `ps -ef | grep COMMAND` that the process is still running after closing the original terminal. Check its parent process ID, which is usually 1 after the shell exits. Verify output in the chosen log file. Use `pgrep` to find disowned jobs.

Related commands. `disown` and `nohup` for detachment. `setsid` starts a command in a new session, which is stronger isolation. `tmux` and `screen` provide persistent terminal sessions. `disown -h` for hangup immunity without removing the job. `kill` to stop detached processes.

Implementation differences. `nohup` is specified by POSIX with the core behaviour described; GNU adds `--help` and `--version`. BusyBox includes nohup. `disown` is a shell builtin in bash, zsh, and ksh; POSIX sh does not require it, and dash does not provide it. The exact behavior of `-h` and job removal differs slightly between shells, so check the shell's manual.

---

## wait

Purpose. `wait` makes the shell pause until background jobs or specified processes finish, then returns their exit statuses. It is essential in scripts that start several jobs in parallel and need to know when they are done and whether they succeeded.

Syntax.

```text
wait [JOB | PID]...
```

Important options. POSIX `wait` has no options; bash's builtin accepts `-n` to wait for any one job to finish and `-f` with a PID to wait for a process rather than a job.

Arguments. Optional job specifications or process IDs. With no arguments, `wait` waits for all active children of the shell.

Privileges. You can wait only for jobs or processes that are children of the current shell. Waiting on an unrelated PID fails.

Expected output (illustrative). `wait` itself prints nothing. Its exit status is the status of the last process waited for. A script can capture it:

```bash
./task.sh &
wait $!
echo "exit status: $?"
```

Practical examples.

```bash
sleep 10 &
wait
sleep 20 &
pid=$!
wait "$pid"
echo "status=$?"
```

The special variable `$!` holds the PID of the most recently started background job, which is the normal way to capture the PID for a later `wait`.

Common errors.

- `wait: pid is not a child of this shell`: you tried to wait on a process started elsewhere.
- A script hanging because `wait` has no arguments and a background job never finishes: add timeouts in the job itself or use `wait -n` with a controlled number of jobs.
- Losing the exit status because another command ran between `wait` and `$?`. Capture it immediately.
- Expecting `wait` to bring a job to the foreground: it only pauses the shell.

Security implications. `wait` is a control-flow tool, not a security control, but correct exit-status handling matters in automation. A script that ignores a failed background job may report success when a scan or backup failed. In security tooling, checking statuses after `wait` prevents silently missing errors. Use it in labs to make parallel tasks deterministic and to capture failures for reporting.

Verification. Check the exit status immediately with `$?`. Confirm all expected jobs finished with `jobs`. In a script, log the status of each waited job to a file for review.

Related commands. `jobs` for job state. `kill` to terminate a hung job. `sleep` for timing. `$!` for the last background PID. `timeout` to bound job duration.

Implementation differences. POSIX specifies `wait` with optional job IDs or PIDs. Bash adds `-n` and `-f`. dash and BusyBox ash provide basic `wait` with no options. Job specifications with `%` are shell-specific syntax. For portable scripts, use PIDs from `$!` and plain `wait PID`.

---

## Cross-cutting notes for this group

Job control versus process management. `jobs`, `fg`, and `bg` work only on jobs started by the current shell and only when the shell supports job control. `kill`, `pkill`, `killall`, `ps`, and `wait` work on processes by PID or name and are available even without job control.

Signal choice. Prefer SIGTERM (15) and give the process time to exit. Use SIGKILL (9) only as a last resort because it prevents cleanup. Use SIGSTOP and SIGCONT to pause and resume without terminating.

Detachment. `nohup`, `disown`, `setsid`, `tmux`, and `screen` solve the "process dies when I disconnect" problem in different ways. Use `tmux` or `screen` when you may need to interact again; use `nohup` for fire-and-forget tasks with logs.

Authorized-lab framing. Terminating processes and detaching tasks is safe in a personal VM. Before cleanup, list jobs with `jobs`, processes with `ps`, and listeners with `ss`, then terminate everything you started. Do not use pkill or killall on hosts you do not administer.

## Related commands

- [[Process-Info-top-htop-ps-lsof-vmstat-iostat-dmesg]] for identifying the processes you want to signal.
- [[Service-Commands]] for stopping managed daemons with systemctl instead of kill.
- [[Bash-Process-Management]] and [[Bash-Signal-Handling]] for scripting these concepts (planned shell-concept notes in this module).
- [[Identity-id-whoami-who-w-groups]] for the ownership checks that govern who can signal whom.

## References

- [GNU Bash Reference Manual: Job Control](https://www.gnu.org/software/bash/manual/html_node/Job-Control.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [POSIX specification: kill](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/kill.html) — The Open Group, Issue 7. Accessed 2026-11-25.
- [Linux man-pages: signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [procps-ng documentation](https://gitlab.com/procps-ng/procps) — procps-ng contributors, current. Accessed 2026-11-25.
- [psmisc documentation](https://gitlab.com/psmisc/psmisc) — psmisc contributors, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: nohup invocation](https://www.gnu.org/software/coreutils/manual/html_node/nohup-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [POSIX specification: wait](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/wait.html) — The Open Group, Issue 7. Accessed 2026-11-25.
- [BusyBox command list](https://busybox.net/downloads/BusyBox.html) — BusyBox Project, current. Accessed 2026-11-25.
