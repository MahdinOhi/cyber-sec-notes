---
title: Exit Codes in Linux Shells
aliases:
  - Exit Status
  - Return Code
tags:
  - linux
  - shell
  - scripting
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Exit Codes in Linux Shells

> [!info]+ Key idea
>
> Every command and process reports a numeric exit status from 0 to 255 when it finishes. Zero means success, non-zero means failure or an abnormal condition, and the shell exposes the most recent status through the special parameter `$?`, which is the basis of all shell control flow.

## Introduction and purpose

Programs need a way to tell their caller whether they succeeded. On Linux, they do this by returning a small integer when they terminate. The shell captures that value and makes it available as `$?`. Conditional statements, loops, and error handling all depend on it. Without a solid understanding of exit codes, scripts either ignore failures or misinterpret them.

The status is also used by tools outside the shell. Makefiles, cron, CI systems, and service managers decide what to do based on exit status. A process terminated by a signal is reported specially, with a value above 128, which lets callers distinguish a crash from a normal non-zero exit.

Exit codes matter in security work because automation must not report success after a failed scan or a partial configuration change. They also help diagnose problems: a status of 127 means the command was not found, 126 means it was found but could not be executed, and a status above 128 usually indicates a signal. This note connects to [[Command-Execution]], [[Pipes]], [[Signals-Linux-Job]], [[Shell-Scripts-Introduction]], and [[Command-Substitution]].

## How exit status is reported

When a process calls `exit(n)`, the kernel records the low eight bits of `n` as its status, so values wrap modulo 256. `exit(0)` means success. When a process is terminated by a signal, the shell reports 128 plus the signal number. For example, SIGTERM is signal 15, so a process killed by SIGTERM produces status 143. SIGINT is signal 2, producing 130.

The shell exposes the most recent status in `$?`:

```bash
true
echo "status: $?"
false
echo "status: $?"
```

Illustrative output:

```text
status: 0
status: 1
```

The `true` and `false` commands do nothing except return success and failure respectively, which makes them ideal for demonstrations and for use in conditions.

The status changes after every command, including apparently harmless ones. A common bug is checking `$?` after an intervening command:

```bash
grep -q 'root' /etc/passwd
echo "checked"
echo "status: $?"
```

The reported status is from `echo`, not from grep. To use a status, test it immediately or store it in a variable:

```bash
grep -q 'root' /etc/passwd
result=$?
echo "checked"
echo "grep status: $result"
```

## Conventional meanings

While any non-zero value signals failure, several values have widely understood meanings:

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | General error |
| 2 | Misuse or incorrect usage, often from shell builtins |
| 126 | Command found but not executable |
| 127 | Command not found |
| 128 | Invalid argument to exit |
| 128+n | Terminated by signal n |
| 130 | Interrupted by Ctrl-C, SIGINT |
| 137 | Killed by SIGKILL |
| 143 | Terminated by SIGTERM |
| 255 | Exit status out of range |

These conventions are not enforced by the kernel, but many tools follow them, which makes them useful for diagnosis. GNU tools often return 1 for general errors and 2 for usage errors, following a convention documented in GNU coding standards.

Check a status in a lab:

```bash
nonexistent_command_xyz
echo "status: $?"
/bin/echo hello
echo "status: $?"
```

Illustrative output:

```text
bash: nonexistent_command_xyz: command not found
status: 127
hello
status: 0
```

## Practical: using status in control flow

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

Use a command directly as a condition:

```bash
if grep -q 'root' /etc/passwd; then
    echo "root account present"
else
    echo "root account missing"
fi
```

Illustrative output:

```text
root account present
```

The `if` statement tests the grep command's status directly, which is the idiomatic form. Testing `$?` after the command with `[ $? -eq 0 ]` works but is more verbose and fragile.

Chain commands conditionally:

```bash
mkdir -p /tmp/lab && echo "directory ready"
false || echo "fallback executed"
```

Illustrative output:

```text
directory ready
fallback executed
```

The `&&` operator runs the right side only after success, and `||` only after failure. This is widely used in installation commands and short scripts.

Test several conditions:

```bash
[ -f /etc/passwd ] && [ -r /etc/passwd ] && echo "readable file"
```

Illustrative output:

```text
readable file
```

Use `case` and arithmetic tests when appropriate:

```bash
status=127
case $status in
    0) echo "success" ;;
    127) echo "command not found" ;;
    *) echo "other failure" ;;
esac
```

Run a command and act on a specific failure:

```bash
grep -q 'alice' /etc/passwd || echo "alice is not present"
```

> [!warning]+ Authorized use only
>
> Practise status handling with local files and dummy commands in a lab. Do not build automation that changes production systems until status handling has been tested, and never assume a command succeeded without checking.

## Status in functions, scripts, and pipelines

A function returns the status of its last command by default:

```bash
check_file() {
    [ -f "$1" ]
}
check_file /etc/passwd
echo "status: $?"
```

Illustrative output:

```text
status: 0
```

Use `return n` to set an explicit status from a function. A script returns the status of its last command unless it calls `exit n`. This is how scripts signal success or failure to their caller, which cron and CI systems rely on.

Pipelines have a special rule. By default, the status of a pipeline is that of its last command. As described in [[Pipes]], this hides failures in earlier stages:

```bash
nonexistent_xyz | echo done
echo "status: $?"
```

Illustrative output:

```text
done
status: 0
```

Enable `pipefail`:

```bash
set -o pipefail
nonexistent_xyz | echo done
echo "status: $?"
```

Illustrative output:

```text
done
status: 127
```

With `pipefail`, the pipeline returns the rightmost non-zero status. This is why strict-mode scripts use `set -euo pipefail`.

The `set -e` option makes the shell exit when a command returns non-zero. It has important exceptions: commands in an `if` condition, on the left of `&&` or `||`, or whose status is inverted with `!` do not trigger an exit. Understanding these exceptions prevents surprising behaviour. Commands whose failure is expected should be written as `command || true` so strict mode does not abort.

Command substitution and status interact subtly. As described in [[Command-Substitution]], the status of the substituted command is not directly returned by the assignment, so capture it explicitly when it matters.

## Signals and status above 128

When a process is terminated by a signal, the shell reports 128 plus the signal number. Generate this in a lab carefully:

```bash
sleep 30 &
pid=$!
kill -TERM "$pid"
wait "$pid"
echo "status: $?"
```

Illustrative output:

```text
status: 143
```

The `wait` builtin returns the status of the background process, which here reflects SIGTERM. A process killed with SIGKILL produces 137. Ctrl-C at an interactive prompt sends SIGINT and produces 130. [[Signals-Linux-Job]] covers the signals themselves.

This distinction matters in scripts that must decide whether a command failed normally or was interrupted. A value above 128 indicates signal termination, which may warrant different handling, such as cleanup or a user-friendly message rather than a generic error.

## Security analysis

Exit status handling is a security concern:

- Automation that ignores status may report success after a failed backup, scan, or configuration change, giving a false sense of assurance.
- Security tools that exit non-zero on detection can be mistaken for tool failure if status is discarded, causing findings to be missed.
- Pipelines without pipefail can hide failures in earlier stages, which is dangerous in data-processing scripts.
- Scripts that continue after a failed privilege drop or permission change may run with unintended privileges.
- Wrapping a command in `|| true` to silence strict mode hides genuine failures; it should be used only when the failure is truly expected and understood.

Detection and hygiene commands:

```bash
grep -Rn '|| true' scripts/ 2>/dev/null
grep -Rn 'set -euo pipefail' scripts/ 2>/dev/null
shellcheck scripts/*.sh
```

Review each suppressed failure to confirm it is intentional. ShellCheck flags many status-handling mistakes. In critical automation, log the status of every significant command and write a clear success or failure marker at the end. [[Shell-Scripts-Introduction]] and [[Privilege-Escalation-Misconfigurations]] place this in broader context.

## Advanced: the wait status and system calls

At the kernel level, exit information is a wait status word, not just a number. The `waitpid` system call returns a status that encodes both an exit code and flags such as whether the process was stopped or terminated by a signal. Shells translate this into the 0 to 255 value exposed as `$?`. Macros such as WIFEXITED and WEXITSTATUS decode the raw value in C programs.

The limited range means an application cannot return arbitrary integers as status. Values are truncated to eight bits, so `exit(300)` is observed as 44. This is why tools that need to communicate richer results write them to output or files rather than relying solely on status.

Systemd and service managers treat exit status as a signal of service health and may restart a service according to its unit configuration. A process that exits cleanly with status 0 may not be restarted if the unit uses default settings, while a non-zero exit may trigger a restart. Designing daemons to return meaningful statuses is therefore operational, not just academic.

Another advanced consideration is `trap ... EXIT` in Bash. An EXIT trap runs when the shell exits and receives the shell's final status, which can be used for cleanup and reporting. This is a robust way to ensure temporary files are removed regardless of how a script ends.

## Common mistakes and misconceptions

Checking `$?` after an unrelated command reports the wrong status.

Assuming a pipeline reports failure if any stage fails is wrong unless pipefail is set.

Treating status 126 and 127 as the same is imprecise; one means not executable, the other not found.

Believing a status above 128 is an ordinary program return value is wrong; it indicates signal termination.

Suppressing failures with `|| true` without understanding them hides real problems.

## Exit codes in automation and CI

Automation depends on status to decide whether to continue. A CI pipeline that ignores a failing test step is worthless, and a backup script that continues after a failed copy can produce a misleading success message. The simplest robust pattern is strict mode:

```bash
#!/usr/bin/env bash
set -euo pipefail

grep -q 'root' /etc/passwd
echo "check passed"
```

Illustrative output:

```text
check passed
```

If grep had failed, the script would have exited before printing. [[Shell-Scripts-Introduction]] introduces strict mode, and [[Pipes]] explains why pipefail is needed.

When several steps must all be attempted even if some fail, collect statuses explicitly:

```bash
status=0
command1 || status=1
command2 || status=1
exit "$status"
```

This runs both commands and reports failure if either failed. It is a useful pattern for validation scripts where a complete list of failures is more valuable than stopping at the first.

Service managers also interpret exit status. A systemd unit with `Restart=on-failure` restarts the service when it exits non-zero, so a daemon that exits zero after an error will not be restarted. Designing meaningful return values is therefore operational. [[Background-Processes]] compares service management with shell detachment.

## Testing status handling

A small lab script can verify understanding of status propagation:

```bash
#!/usr/bin/env bash
set -uo pipefail

false
echo "after false: $?"

true
echo "after true: $?"

(exit 42)
echo "after subshell: $?"
```

Illustrative output:

```text
after false: 1
after true: 0
after subshell: 42
```

Note that `set -e` is deliberately omitted so the script continues after the failing command. Adding `-e` would stop it at the first line. This distinction is important when debugging: strict mode changes control flow, so temporarily removing `-e` can reveal where a script is failing. [[Command-Execution]] explains how subshells are created.

Signal-related statuses can be tested with a controlled background process:

```bash
sleep 30 &
pid=$!
kill -TERM "$pid"
wait "$pid"; echo "term: $?"
```

Illustrative output:

```text
term: 143
```

This confirms the 128 plus signal number rule. [[Signals-Linux-Job]] covers the signals themselves.

## Common status mistakes in pipelines and functions

A function's status is that of its last command, which may not be what the author intended:

```bash
check() {
    grep -q 'alice' /etc/passwd
    echo "checked"
}
check
echo "status: $?"
```

Illustrative output:

```text
checked
status: 0
```

The function reports success from `echo`, masking the grep result. Add an explicit `return` or arrange for grep to be the last command. This is a frequent bug in test functions used by monitoring scripts.

Another mistake is using `[ $? -eq 0 ]` after a command whose output has already been consumed by another command. Always test immediately or store the status in a variable. [[Command-Substitution]] explains why an assignment can also overwrite the status.

Finally, be aware that `!` inverts status and that commands in `if` conditions do not trigger `set -e`. These are intentional exceptions, but they mean a script can contain a failing command inside a condition without exiting. Understanding them prevents both false confidence and unnecessary workarounds. [[Exit-Codes]] above lists the relevant rules.
## Status conventions in common tools

Different tools adopt slightly different conventions. GNU utilities generally return 0 on success, 1 on a detected problem, and 2 on usage errors. `grep` returns 0 when a match is found, 1 when none is found, and 2 on an error such as an unreadable file. This means a no-match is not an error condition in the usual sense, which is why `grep -q` works naturally in an `if`.

```bash
grep -q 'nomatch' /etc/passwd
echo "grep status: $?"
```

Illustrative output:

```text
grep status: 1
```

`diff` returns 0 when files are identical, 1 when they differ, and 2 on trouble. `curl` uses a wide range of codes in the 0 to 99 space for different failure types, and `ping` returns 0 on a successful reply, 1 when no replies arrive, and 2 on other errors. Knowing the convention for a tool prevents misinterpreting its result. Check the tool's manual page when in doubt.

`cmp`, `find`, and `tar` also have distinctive statuses. `find` usually returns 0 even if some paths could not be searched, unless an error option is set. `tar` may return 1 for some warnings. In automation, document the expected statuses of each tool you rely on and test them in the lab. [[Command-Execution]] explains how the status reaches the shell.

## Status and the null command

The colon `:` is a builtin that does nothing and returns 0. It is useful for supplying a successful command where syntax requires one:

```bash
if grep -q 'alice' /etc/passwd; then :; else echo "missing"; fi
```

Illustrative output may be empty if alice exists. The `true` and `false` commands are similarly useful for tests and for short-circuit logic. [[Signals-Linux-Job]] explains that `true` and `false` are builtins in most shells, so they do not create processes.

A common idiom supplies a default value while also producing a status:

```bash
value=${1:?error: argument required}
```

If the first argument is missing, the shell prints the message and the script exits with a non-zero status. This combines parameter expansion, described in [[Shell-Expansion]], with status handling.

## Status in cron and systemd

Cron treats a non-zero exit status as a job failure and may send mail to the account owner. A job that exits 1 routinely will generate noise, which is why scripts should return 0 when their work completed successfully even if a search found nothing. Use explicit logic when a no-match is acceptable:

```bash
if grep -q 'pattern' file; then
    echo "found"
else
    echo "not found"
fi
exit 0
```

Illustrative output:

```text
not found
```

The script exits 0 because its check completed, not because a match was found. Systemd interprets status for restart decisions, as noted earlier and in [[Background-Processes]]. Designing meaningful statuses is therefore part of making automation cooperative with the surrounding system.

## Verifying status behaviour in a lab

A short script can demonstrate all the cases discussed:

```bash
#!/usr/bin/env bash
true; echo "true: $?"
false; echo "false: $?"
(exit 255); echo "255: $?"
bash -c 'kill -TERM $$'; echo "signal: $?"
```

Illustrative output:

```text
true: 0
false: 1
255: 255
Terminated
signal: 143
```

The last case confirms that a process terminating itself with SIGTERM produces 143. Running this in a lab makes the rules concrete and is a good exercise before writing scripts that depend on precise status handling. [[Shell-Scripts-Introduction]] and [[Exit-Codes]] above cover the practical patterns.
## Summary

Exit status is the integer a process returns when it finishes, with zero for success and non-zero for failure. The shell exposes it through `$?` and uses it for control flow. Conventional values such as 126, 127, and 128 plus signal number aid diagnosis. In pipelines, use pipefail so earlier failures are not lost, and check status immediately because it changes after every command.

## References

- [exit(3) — Linux manual page](https://man7.org/linux/man-pages/man3/exit.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [wait(2) — Linux manual page](https://man7.org/linux/man-pages/man2/wait.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coding Standards — exit status](https://www.gnu.org/prep/standards/html_node/Exit-Status.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [signal(7) — Linux manual page](https://man7.org/linux/man-pages/man7/signal.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Bash Hackers Wiki — exit status](https://wiki.bash-hackers.org/dict/terms/exit_status) — Bash community, current. Accessed 2026-11-25.
