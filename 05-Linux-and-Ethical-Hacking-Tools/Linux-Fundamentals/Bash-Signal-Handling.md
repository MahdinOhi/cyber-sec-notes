---
title: Bash Signal Handling
aliases:
  - Bash trap
  - Unix Signals in Scripts
tags:
  - bash
  - scripting
  - signals
  - trap
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Signal Handling

> [!info]+ Key idea
> A signal is a short notification sent to a process, often to ask it to stop. Bash scripts use `trap` to catch signals, clean up temporary files, and exit with a controlled status instead of leaving a mess behind.

## 1. Fundamentals: signals and why they matter

A signal is a software interrupt delivered by the kernel or another process. Signals are how a terminal tells a program that the user pressed Ctrl-C, how `kill` asks a process to stop, and how the system reports a segmentation fault. Each signal has a name and a number.

Common signals include:

| Signal | Number | Meaning |
|---|---|---|
| SIGHUP | 1 | Terminal or parent disconnected |
| SIGINT | 2 | Interrupt, normally Ctrl-C |
| SIGQUIT | 3 | Quit, normally Ctrl-backslash |
| SIGKILL | 9 | Force kill, cannot be caught |
| SIGTERM | 15 | Termination request, the default for `kill` |
| SIGUSR1 | 10 | User-defined signal 1 |
| SIGUSR2 | 12 | User-defined signal 2 |

Two signals are special. SIGKILL cannot be caught or ignored, so no cleanup is possible. SIGSTOP cannot be caught either and pauses a process. Every other signal can be caught with `trap` or ignored.

Signal handling matters for scripts because scripts create state: temporary files, lock files, running children, and partial reports. If a script is terminated abruptly, that state must be cleaned up. A script that leaves a partial report can be mistaken for a complete one. A script that leaves a background listener running creates an unmanaged process.

## 2. The trap builtin

The `trap` builtin registers an action for a signal or event:

```bash
trap 'printf "interrupted\\n" >&2; exit 130' INT
```

The first argument is the command to run, and the remaining arguments name the signals. Signal names are used without the `SIG` prefix. The equivalent numeric form is `trap '...' 2`.

Three events are also valid trap targets. EXIT runs when the shell exits for any reason. ERR runs when a command fails, subject to the exceptions described in [[Bash-Error-Handling]]. DEBUG runs before each command and is used for tracing, as covered in [[Bash-Debugging]].

Use single quotes around the trap action so expansion happens when the trap fires:

```bash
pid=""
trap '[[ -n "$pid" ]] && kill "$pid" 2>/dev/null' EXIT INT TERM
```

With double quotes, `$pid` would be expanded at registration time, when it is still empty.

To ignore a signal, use an empty action: `trap '' HUP`. To restore default behaviour, use a hyphen: `trap - INT`. To view current traps, run `trap -p`.

> [!important]+ EXIT traps and signal traps
> When a script receives a signal with a trap that calls `exit`, the EXIT trap also runs. This is useful for cleanup but can cause double cleanup if not designed carefully. Make cleanup idempotent: removing a file that is already gone is harmless with `rm -f`.

## 3. Exit status after a signal

A process terminated by a signal reports status 128 plus the signal number. SIGINT is signal 2, so the status is 130. SIGTERM is signal 15, so the status is 143. SIGKILL is signal 9, so the status is 137. This mapping is described in [[Bash-Exit-Status]].

When a trap catches a signal and calls `exit`, you choose the status. Conventionally, a script interrupted by SIGINT exits with 130 and one terminated by SIGTERM exits with 143, preserving the expected status for callers:

```bash
on_interrupt() {
    printf 'Interrupted\n' >&2
    exit 130
}
on_terminate() {
    printf 'Terminated\n' >&2
    exit 143
}
trap on_interrupt INT
trap on_terminate TERM
```

## 4. Technical internals: delivery and process groups

Signals are delivered asynchronously. The kernel marks a process as having a pending signal, and the process handles it when it next gets CPU time. A trap action can interrupt a running command. Bash waits for the current foreground command to finish or be terminated before running the trap in many cases, particularly for external commands.

A process group is a collection of processes, normally one pipeline. Signals sent with `kill -TERM -PID` using a negative PID go to an entire process group. This is how a terminal stops all stages of a pipeline at once. A script that starts background children, covered in [[Bash-Process-Management]], should forward signals to them:

```bash
forward_signal() {
    local sig="$1"
    [[ -n "${child_pid:-}" ]] && kill -s "$sig" "$child_pid" 2>/dev/null || true
    exit $(( 128 + sig_number "$sig" ))
}
```

The helper `sig_number` would map a name to a number. In practice, separate INT and TERM handlers are simpler and clearer.

SIGHUP is sent when a controlling terminal closes or when a parent shell exits. A script started with `nohup` ignores SIGHUP, which is why background jobs survive logout, as described in [[Bash-Process-Management]]. A script that must survive a terminal disconnect can either ignore HUP with `trap '' HUP` or explicitly handle it to save state.

SIGCHLD is sent to a parent when a child terminates. Bash reaps children automatically, so scripts rarely need to trap it. Explicit `wait` still collects statuses, as explained in [[Bash-Process-Management]].

## 5. Security analysis

Signal handling is a reliability and security concern. A script that holds a lock file and is killed without cleanup leaves the lock in place, blocking future runs. An EXIT trap removes it. A script that starts a background helper and is killed leaves an orphan, which can resemble unauthorised persistence. A trap that terminates children on exit prevents this.

Traps can be abused. If a script traps a signal and performs a dangerous action in the handler, an attacker who can send that signal can trigger the action. Ensure handlers do only safe cleanup, logging, and termination. Do not run privileged commands in a signal handler.

Signal handlers that use `rm -rf` on a variable are dangerous if that variable can be empty or attacker-controlled. Always use `rm -f -- "$path"` with an explicit non-empty check, as shown below.

A final limit: SIGKILL cannot be trapped. No script can guarantee cleanup if killed with `kill -9`. For critical state, use external mechanisms such as a supervisor or a transactional workflow that tolerates abrupt termination.

> [!warning]+ Authorized lab only
> The script below starts a short background worker and terminates it on signals. Run it only in a lab environment. Do not leave background processes running on systems you do not control.

## 6. Practical: a signal-aware worker script

This script creates a temporary directory, starts a background worker, and guarantees cleanup on normal exit, error, SIGINT, and SIGTERM. It is complete and runnable.

```bash
#!/usr/bin/env bash
# signal_worker.sh - demonstrate trap-based cleanup for signals and exit
# Version 1.0 - 2026-11-25
# Usage: ./signal_worker.sh [seconds]
# Run only in an authorized lab environment.

set -euo pipefail

DURATION="${1:-10}"
WORK_DIR="$(mktemp -d /var/tmp/worker.XXXXXX)"
CHILD_PID=""

remove_temp() {
    [[ -n "$WORK_DIR" ]] || return 0
    rm -rf -- "$WORK_DIR"
}

stop_child() {
    if [[ -n "$CHILD_PID" ]] && kill -0 "$CHILD_PID" 2>/dev/null; then
        kill -TERM "$CHILD_PID" 2>/dev/null || true
        wait "$CHILD_PID" 2>/dev/null || true
    fi
}

cleanup() {
    local status=$?
    trap - EXIT INT TERM
    stop_child
    remove_temp
    exit "$status"
}

on_interrupt() {
    printf 'Interrupted - cleaning up\n' >&2
    exit 130
}

on_terminate() {
    printf 'Terminated - cleaning up\n' >&2
    exit 143
}

trap cleanup EXIT
trap on_interrupt INT
trap on_terminate TERM

worker() {
    local end=$(( SECONDS + DURATION ))
    while (( SECONDS < end )); do
        printf 'tick %d\n' "$SECONDS" >> "$WORK_DIR/progress.log"
        sleep 1
    done
}

main() {
    if [[ ! "$DURATION" =~ ^[0-9]+$ ]]; then
        printf 'Error: duration must be digits\n' >&2
        exit 2
    fi
    printf 'Working in %s for %s seconds\n' "$WORK_DIR" "$DURATION"
    worker &
    CHILD_PID=$!
    if wait "$CHILD_PID"; then
        printf 'Worker finished normally\n'
    else
        printf 'Worker failed\n' >&2
        exit 5
    fi
}

main "$@"
exit 0
```

### 6.1 Line-by-line explanation

Line 7 enables strict mode. Line 9 sets the duration from the first argument, defaulting to ten seconds. Line 10 creates a unique temporary directory with `mktemp -d`. Line 11 initialises the child PID variable to an empty string so `set -u` is safe.

Lines 13 to 16 define `remove_temp`. It checks that the directory variable is non-empty before removing it, which prevents an accidental `rm -rf ""`. The `--` prevents option parsing.

Lines 18 to 24 define `stop_child`. It checks that the PID is non-empty and that the process still exists using `kill -0`, then sends SIGTERM and waits for it. Both commands suppress errors with `|| true` because the child may exit between the check and the signal; this is a classified, expected race.

Lines 26 to 33 define `cleanup`. It captures the current exit status first, clears the traps to prevent recursion, stops the child, removes the temporary directory, and exits with the original status. Clearing traps with `trap - EXIT INT TERM` before `exit` prevents the EXIT trap from firing again.

Lines 35 to 38 and 40 to 43 define the signal handlers. They print a message and exit with 130 for SIGINT and 143 for SIGTERM. Calling `exit` triggers the EXIT trap, which performs the actual cleanup.

Lines 45 to 47 register the traps: `cleanup` on EXIT, and the two handlers on INT and TERM.

Lines 49 to 55 define `worker`. It computes an end time using the `SECONDS` variable, a Bash special variable that counts seconds since the shell started. Each iteration appends a tick to a log in the temporary directory and sleeps one second. Because the worker runs as a background job, it writes to a file rather than the terminal to avoid interleaved output.

Lines 57 to 69 define `main`. It validates that the duration contains only digits, prints a status line, starts the worker in the background, records its PID, and waits for it. On failure it exits with status 5.

Lines 71 and 72 call `main` and exit successfully. Regardless of the exit path, the EXIT trap removes the directory and stops any surviving child.

### 6.2 Illustrative output

This output is illustrative from a lab VM.

```text
$ ./signal_worker.sh 3
Working in /var/tmp/worker.X4yZ for 3 seconds
Worker finished normally

$ ./signal_worker.sh 30
Working in /var/tmp/worker.A1b2 for 30 seconds
Interrupted - cleaning up
```

After the interrupted run, `ls -d /var/tmp/worker.A1b2` reports no such directory, confirming cleanup. Ctrl-C was used to generate SIGINT.

### 6.3 Verification

Run the script with a short duration and confirm the temporary directory is gone afterward. Then run it with a long duration, press Ctrl-C, and confirm both the directory removal and that no `sleep` child remains, using `pgrep -af signal_worker` or `ps -ef | grep sleep`.

## 7. Advanced practice

A single unified handler can reduce duplication:

```bash
handle_signal() {
    local sig="$1"
    printf 'Received %s\n' "$sig" >&2
    case "$sig" in
        INT)  exit 130 ;;
        TERM) exit 143 ;;
        HUP)  exit 129 ;;
    esac
}
trap 'handle_signal INT' INT
trap 'handle_signal TERM' TERM
trap 'handle_signal HUP' HUP
```

This keeps the messaging in one function while preserving conventional statuses.

Traps can also implement a timeout. Start a helper that sends SIGTERM after a delay:

```bash
( sleep 30; kill -TERM "$main_pid" ) &
timer_pid=$!
```

Cancel it on completion with `kill "$timer_pid"`. This pattern gives bounded runtime to scripts that might otherwise hang.

For long-running daemons, SIGHUP is often used to request a configuration reload. A script can trap HUP and reread its configuration file without exiting. That pattern is beyond the scope of a one-shot audit script but is common in services.

## 8. Common mistakes

Using double quotes in a trap action causes variables to expand too early. Use single quotes.

Forgetting to clear traps before exiting from a handler causes recursive trap execution.

Trapping SIGKILL is impossible. Do not attempt it; design for abrupt termination instead.

Calling `rm -rf $dir` without quotes and a non-empty check can delete the wrong path. Always quote and check.

Assuming a trap fires immediately during an external command. Bash may defer it until the command finishes. For prompt termination, the external command must also handle signals or be killed directly.

Not forwarding signals to background children leaves orphans. Track PIDs with `$!` and terminate them in cleanup.

## 8. Signals and job control

Signals interact with the job control mechanisms described in [[Bash-Process-Management]]. When you press Ctrl-C in an interactive shell, the terminal sends SIGINT to the foreground process group. That group includes the shell's current pipeline, so every stage receives the signal. A script that traps INT and exits triggers its EXIT trap once, but each child in the pipeline also receives the signal directly.

A script that starts background children is responsible for them. Consider a script that launches a long helper with `&`. If the script is terminated with SIGTERM and has no trap, the helper keeps running because it does not receive the signal. This leaves an orphan. The pattern in section 6 avoids it by tracking `$CHILD_PID` and sending SIGTERM in cleanup.

Some signals have conventional meanings beyond termination:

| Signal | Conventional use in scripts |
|---|---|
| SIGHUP | Reload configuration, or note a terminal disconnect |
| SIGUSR1 | Application-defined action such as reopening a log |
| SIGUSR2 | Second application-defined action |
| SIGCHLD | A child terminated; Bash reaps automatically |

A script can use SIGUSR1 as a simple remote control:

```bash
reload_config() {
    printf 'reloading configuration\n' >&2
    source /etc/audit-script/config.sh
}
trap reload_config USR1
```

An operator sends `kill -USR1 PID` to trigger the reload without stopping the script. This is useful for long-running monitoring scripts and must be restricted so only authorized users can signal the process.

Signal names can be listed with `kill -l`, which prints all signal names in order. The number for a signal can be found with `kill -l TERM`, which prints 15. These commands are part of coreutils and require no special privileges.

### Testing signal handling safely

Run the signal worker script from section 6 with a long duration in a lab VM. From a second terminal, find its PID with `pgrep -f signal_worker.sh` and send `kill -TERM PID`. The script should print a termination message, remove its temporary directory, and exit with status 143, which you can confirm with `echo $?` only from the parent shell that launched it. Then repeat with `kill -KILL PID`; the temporary directory remains because SIGKILL cannot be trapped. This comparison demonstrates both the value and the limit of signal handling.

## References

- [GNU Bash Manual, "The Trap Builtin"](https://www.gnu.org/software/bash/manual/bash.html#index-trap) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`signal(7)` man page](https://man7.org/linux/man-pages/man7/signal.7.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [`kill(1)` man page](https://man7.org/linux/man-pages/man1/kill.1.html) - GNU Coreutils, current. Accessed 2026-11-25.
- [`bash(1)` man page](https://man7.org/linux/man-pages/man1/bash.1.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [POSIX Shell Command Language, "Signal Handling"](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html#tag_18_11) - IEEE and The Open Group, IEEE Std 1003.1-2017, 2017. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC2317: Command appears unreachable"](https://www.shellcheck.net/wiki/SC2317) - ShellCheck contributors, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: Traps"](https://tldp.org/LDP/abs/html/traps.html) - Mendel Cooper, current. Accessed 2026-11-25.
- [GNU Coreutils Manual, `mktemp` invocation](https://www.gnu.org/software/coreutils/manual/html_node/mktemp-invocation.html) - Free Software Foundation, current. Accessed 2026-11-25.
