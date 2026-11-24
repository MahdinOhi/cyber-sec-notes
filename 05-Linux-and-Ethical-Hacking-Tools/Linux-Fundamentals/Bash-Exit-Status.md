---
title: Bash Exit Status
aliases:
  - Shell Exit Codes
  - Bash `$?`
tags:
  - bash
  - scripting
  - error-handling
  - exit-status
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Exit Status

> [!info]+ Key idea
> Every command reports an exit status, a number from 0 to 255, where zero means success. Scripts that ignore these numbers silently hide failures; scripts that check them can detect problems and report trustworthy results.

## 1. Fundamentals: the number every command returns

When a command finishes, it returns an exit status to its caller. A status of zero means success. Any other value means failure. This convention comes from C programming, where the `main` function returns zero on success, and it is universal across Unix commands.

The special parameter `$?` holds the status of the most recently completed foreground command:

```bash
grep -q "failed" auth.log
printf 'grep status: %d\n' "$?"
```

If the pattern was found, the status is 0. If not found, it is 1. If the file was missing, it is 2. These distinct values let a script tell different failures apart.

Two built-in commands exist solely to produce statuses: `true` returns 0 and `false` returns 1. They are useful in loops and conditions. A function also returns a status, either that of its last command or a value given explicitly with `return`.

Scripts return a status when they end. A script that ends with `exit 0` claims success. One that ends with `exit 1` claims failure. Callers such as cron, CI systems, and other scripts use this number to decide what to do next.

## 2. Meaning of common status values

| Status | Meaning |
|---|---|
| 0 | Success |
| 1 | General failure, or "no match found" for grep |
| 2 | Usage error or shell syntax problem |
| 126 | Command found but not executable |
| 127 | Command not found |
| 128 + N | Process terminated by signal N |
| 130 | Terminated by Ctrl-C, which is signal 2 |
| 143 | Terminated by SIGTERM, which is signal 15 |
| 255 | Out-of-range status, often from `exit -1` |

The values 126 and 127 are especially useful when debugging. A status of 127 from a script almost always means a command name was misspelled or the PATH is wrong. A status of 126 means the file exists but lacks execute permission or is not a valid executable format.

Values above 128 indicate termination by a signal. If a process is killed with `kill -9`, the shell reports 137, which is 128 plus signal 9. This mapping is why [[Bash-Signal-Handling]] matters for status reporting.

A script should define its own status codes for its failure modes: 1 for a general error, 2 for bad usage, 3 for a missing file, and so on. Document them in the header comment so callers can react.

## 3. Technical internals: how status propagates

Bash updates `$?` after every simple command. The value persists until the next command overwrites it, so capture it immediately if you need it:

```bash
some_command
status=$?
if [[ $status -ne 0 ]]; then
    printf 'command failed with %d\n' "$status" >&2
fi
```

Assigning to a variable in a command such as `status=$?` does not change the captured value, because the expansion happens before the assignment.

In a pipeline, the default status is that of the last command. This is why `grep missing file.txt | wc -l` returns 0 even though grep failed: `wc` succeeded. The `pipefail` option changes this by making the pipeline return the rightmost non-zero status. Strict mode enables it, as explained in [[Bash-Script-Structure]].

Command substitution returns the status of the command inside it when used alone, but when the substitution appears in an assignment, the assignment's status is that of the substitution:

```bash
if ! output="$(grep -q pattern file)"; then
    printf 'pattern not found\n'
fi
```

A subshell reports the status of its last command. Background commands started with `&` have a status that can be collected with `wait`, which is covered in [[Bash-Process-Management]].

The `errexit` option (`set -e`) exits the shell when a command fails, but there are important exceptions. Commands in a condition following `if`, `while`, or `until` do not trigger it. Commands joined with `&&` or `||` do not trigger it except the last one. Commands whose status is inverted with `!` do not trigger it. These exceptions exist because failure is expected in those contexts. They also mean strict mode is not a complete error handler; explicit checks are still required.

> [!important]+ `set -e` and functions
> A function called in a condition context, such as `if my_func; then`, has errexit disabled inside it. A failure inside that function may not stop the script. For critical helpers, check their return status explicitly rather than relying on `set -e` alone.

## 4. Security analysis

Ignoring exit statuses creates false confidence. An audit script that fails to read a log file but still prints "no suspicious activity" is worse than no script, because it produces a misleading all-clear. Always check the status of commands that gather evidence.

Masking failures is another problem. Appending `|| true` to a command suppresses its failure deliberately. This is sometimes correct, such as when a directory may legitimately not exist, but it must be a conscious decision with a comment. Indiscriminate use of `|| true` defeats strict mode.

A third concern is partial output. A command that fails after writing some output leaves a corrupt file. A script that then reports success based on the last command's status can hide the corruption. Write output to a temporary file and move it into place only after the generating command succeeds; this pattern is shown in [[Bash-File-Handling]].

> [!warning]+ Authorized lab only
> The log analysis script below reads authentication logs on the local host. Run it only on a system you own or are authorized to audit. Log files may contain usernames and IP addresses that should be handled as sensitive data.

## 5. Practical: an authentication log analysis script

This script counts failed SSH login attempts and reports the top source addresses from an authentication log file. It checks statuses at every stage and fails clearly if the input is unreadable.

```bash
#!/usr/bin/env bash
# login_analysis.sh - summarise failed SSH logins from an auth log
# Version 1.0 - 2026-11-25
# Usage: ./login_analysis.sh [logfile]
# Read-only analysis. Run only on authorized systems.

set -euo pipefail

LOG_FILE="${1:-/var/log/auth.log}"
AWK_CMD="$(command -v awk)"
SORT_CMD="$(command -v sort)"
UNIQ_CMD="$(command -v uniq)"
HEAD_CMD="$(command -v head)"

usage() {
    printf 'Usage: %s [logfile]\n' "$0"
    printf 'Default logfile: /var/log/auth.log\n'
}

validate_input() {
    if [[ ! -f "$LOG_FILE" ]]; then
        printf 'Error: not a regular file: %s\n' "$LOG_FILE" >&2
        exit 3
    fi
    if [[ ! -r "$LOG_FILE" ]]; then
        printf 'Error: not readable: %s\n' "$LOG_FILE" >&2
        exit 4
    fi
}

count_failures() {
    "$AWK_CMD" '/Failed password/ {count++} END {print count+0}' "$LOG_FILE"
}

top_sources() {
    "$AWK_CMD" '/Failed password/ {for (i=1; i<=NF; i++) if ($i=="from") print $(i+1)}' \
        "$LOG_FILE" \
        | "$SORT_CMD" \
        | "$UNIQ_CMD" -c \
        | "$SORT_CMD" -rn \
        | "$HEAD_CMD" -n 10
}

main() {
    if [[ "${1:-}" == "-h" ]]; then
        usage
        exit 0
    fi
    validate_input

    local failures
    if ! failures="$(count_failures)"; then
        printf 'Error: could not count failures\n' >&2
        exit 5
    fi

    printf '=== Authentication log analysis ===\n'
    printf 'Source: %s\n' "$LOG_FILE"
    printf 'Generated: %s\n' "$(date '+%Y-%m-%d %H:%M:%S %Z')"
    printf '\nFailed password attempts: %s\n' "$failures"
    printf '\nTop source addresses:\n'
    printf '%s\n' "-----------------------------"

    local sources
    if ! sources="$(top_sources)"; then
        printf 'Error: could not extract sources\n' >&2
        exit 6
    fi
    if [[ -z "$sources" ]]; then
        printf '(none found)\n'
    else
        printf '%s\n' "$sources"
    fi
    printf '\n=== End of analysis ===\n'
}

main "$@"
exit 0
```

### 5.1 Line-by-line explanation

Line 7 enables strict mode. Line 9 sets the log path from the first argument or a default. Lines 10 to 13 resolve external commands to absolute paths, which protects against PATH manipulation.

Lines 15 to 18 define `usage`. Lines 20 to 28 define `validate_input`, which checks that the file exists and is readable and exits with distinct statuses 3 and 4. Distinct codes let a caller distinguish "missing file" from "permission denied".

Lines 30 to 32 define `count_failures`. The `awk` program increments a counter for each line containing `Failed password` and prints the count at the end. `count+0` ensures that zero is printed when there were no matches, because an unset awk variable expands to an empty string.

Lines 34 to 42 define `top_sources`. The `awk` program scans each matching line for the word `from` and prints the following field, which is the source IP address in OpenSSH log format. The pipeline then sorts the addresses, counts unique occurrences with `uniq -c`, sorts numerically in reverse order with `sort -rn`, and keeps the top ten with `head -n 10`. Pipelines are covered in [[Bash-Pipes]].

Lines 44 to 69 define `main`. Lines 45 to 48 handle `-h` by printing usage and exiting successfully. Line 49 validates the input.

Lines 51 to 55 capture the failure count. The `if ! failures="$(count_failures)"; then` form inverts the status: when the function fails, the condition becomes true and the error branch runs. This is an explicit check that works even though command substitution in an assignment could otherwise be masked. Lines 57 to 62 print the report header.

Lines 64 to 68 capture the top sources with the same explicit error check and exit status 6 on failure. Line 69 prints `(none found)` when no failed logins were matched, so the report is unambiguous.

Lines 71 and 72 call `main` and exit successfully.

### 5.2 Illustrative output

This output is illustrative, constructed from a lab log file. Real data will differ.

```text
=== Authentication log analysis ===
Source: /var/log/auth.log
Generated: 2026-11-25 10:31:07 UTC

Failed password attempts: 27

Top source addresses:
-----------------------------
     18 192.168.56.20
      6 192.168.56.21
      3 192.168.56.99

=== End of analysis ===
```

### 5.3 Detection and remediation

A high count from a single private address may indicate a brute-force attempt against a lab service. Detection is the report itself; remediation on a lab host includes disabling password authentication in SSH, installing a rate limiter such as fail2ban, and blocking the address with a firewall rule. Those changes must be tested only in your own lab.

The script has a known limitation: on systems using systemd journald, `/var/log/auth.log` may not exist. Use `journalctl -u ssh` as the source instead, adjusted with `--no-pager`, and validate its status the same way.

## 6. Advanced practice

A convention for status codes makes scripts composable. Reserve 0 for success, 1 for a generic error, 2 for usage, 3 to 9 for input problems, and 10 to 19 for processing failures. Document these in the header comment and in usage text.

The `trap` built-in can run code when the script exits, which is useful for cleaning temporary files regardless of the exit status:

```bash
cleanup() {
    local status=$?
    rm -f -- "$tmp_file"
    exit "$status"
}
trap cleanup EXIT
```

This preserves the original status while removing the temporary file. Signal handling and cleanup are covered in [[Bash-Signal-Handling]].

For detailed tracing of which command failed, `set -x` prints each command before execution, and `PS4` can add the line number and status. This is described in [[Bash-Debugging]].

## 7. Common mistakes

Checking `$?` after another command has already run reads the wrong status. Capture it immediately.

Assuming grep status 1 means an error is wrong; it means no match. Treat it as a normal outcome, not a failure.

Using `exit 0` at the end of a script that encountered errors discards the real failure code. Either let the last meaningful command's status stand, or return a stored status explicitly.

Writing `some_command || echo "failed"` prints a message but still returns 0 if `echo` succeeds. Use `if ! some_command; then ...; exit 1; fi` instead.

Relying entirely on `set -e` misses failures in condition contexts, pipelines without pipefail, and inverted tests. Combine strict mode with explicit checks for critical operations.

## 8. Status codes in practice

A script that will be called by other tools should document its status codes and use them consistently. The table below is a convention used throughout this domain, not a standard imposed by Bash.

| Range | Meaning | Example |
|---|---|---|
| 0 | Success | Report written |
| 1 | General failure | Unexpected error in a helper |
| 2 | Usage error | Wrong number of arguments |
| 3 to 9 | Input problems | Missing file, unreadable file |
| 10 to 19 | Processing failures | Command failed during analysis |
| 126 | Found but not executable | Wrong permissions on a helper |
| 127 | Command not found | Misspelled command or bad PATH |
| 128 plus N | Killed by signal N | 130 for SIGINT, 143 for SIGTERM |

Callers can use these ranges to distinguish "give better arguments" from "the system is broken". A cron wrapper, for example, might retry only processing failures and alert on input failures.

To propagate a status from a called script, capture it immediately:

```bash
if ./integrity_check.sh verify /home baseline.txt; then
    printf 'integrity check passed\n'
else
    status=$?
    printf 'integrity check failed with %d\n' "$status" >&2
    exit "$status"
fi
```

The `else` branch is entered for any non-zero status, and `$?` inside it holds that status because no other command has run in between. This is a clean way to preserve a child script's failure code, which is important when the child uses distinct codes for different failures.

A wrapper that always exits zero hides every downstream problem:

```bash
# UNSAFE wrapper
./integrity_check.sh verify /home baseline.txt
exit 0
```

Even if the integrity check fails, the wrapper reports success. Monitoring systems that rely on the wrapper's status never see the problem. This is why scripts should end with either an explicit `exit 0` after verified success or with the status they actually observed.

## 9. Statuses when sourcing scripts

A script that is sourced with `source file.sh` runs in the caller's shell, and its final status becomes the status of the `source` command. This is how a library can signal success or failure to the code that loaded it:

```bash
if source lib/common.sh; then
    printf 'library loaded\n'
else
    printf 'library load failed\n' >&2
    exit 1
fi
```

For this to work, a library must end with a successful command. A trailing assignment or a `:` command is enough:

```bash
# end of library file
:
```

If the last command in a library fails, every caller that sources it sees failure, even though the definitions themselves were fine. This is one reason library files end with an explicit zero status, as noted in [[Bash-Functions]]. Under strict mode, a library whose last command is a failing test can abort the caller immediately, so audit library files with the same care as executable scripts.

## References

- [GNU Bash Manual, "Exit Status"](https://www.gnu.org/software/bash/manual/bash.html#Exit-Status) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [GNU Bash Manual, "The Set Builtin"](https://www.gnu.org/software/bash/manual/bash.html#index-set) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`grep(1)` man page](https://man7.org/linux/man-pages/man1/grep.1.html) - GNU project, current. Accessed 2026-11-25.
- [`awk(1)` man page](https://man7.org/linux/man-pages/man1/awk.1.html) - GNU awk project, current. Accessed 2026-11-25.
- [`sort(1)` and `uniq(1)` man pages](https://www.gnu.org/software/coreutils/manual/html_node/sort-invocation.html) - GNU Coreutils, current. Accessed 2026-11-25.
- [`signal(7)` man page](https://man7.org/linux/man-pages/man7/signal.7.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC2181: Check exit code directly with 'if mycmd;'"](https://www.shellcheck.net/wiki/SC2181) - ShellCheck contributors, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: Exit Codes"](https://tldp.org/LDP/abs/html/exitcodes.html) - Mendel Cooper, current. Accessed 2026-11-25.
