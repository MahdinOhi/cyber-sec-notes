---
title: Bash Error Handling
aliases:
  - Bash strict mode
  - Shell Error Handling
tags:
  - bash
  - scripting
  - error-handling
  - strict-mode
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Error Handling

> [!info]+ Key idea
> Robust scripts fail loudly, fail early, and leave a useful message. Strict mode turns silent failures into stops, explicit checks handle expected failures, and traps guarantee cleanup and reporting on every exit path.

## 1. Fundamentals: what "handling an error" means

An error is any deviation from the expected path: a missing file, a failed command, an invalid argument, or a network timeout. Handling an error means detecting it, reporting it clearly, and choosing what happens next. A script that ignores errors produces unreliable results; an audit script that produces unreliable results is dangerous because its output may be trusted as evidence.

Bash gives three mechanisms. First, every command returns an exit status, which is the primary signal, covered in [[Bash-Exit-Status]]. Second, shell options change how the shell reacts to failure. Third, traps run code when specific events occur, such as an error or an exit.

The default shell behaviour is permissive: a failed command is reported on the terminal but the script continues. This is appropriate for interactive use, where you may want to keep working after a typo. It is inappropriate for automation, where a half-completed task can leave a misleading result.

## 2. Strict mode in detail

Strict mode is the line used at the top of every script in this domain:

```bash
set -euo pipefail
```

It enables three options. `errexit` (`-e`) stops the shell when a simple command fails. `nounset` (`-u`) treats expansion of an unset variable as an error. `pipefail` makes a pipeline fail if any stage fails.

The individual options can be enabled and disabled:

```bash
set -e      # enable errexit
set +e      # disable errexit
set -u      # enable nounset
set +u      # disable nounset
set -o pipefail
set +o pipefail
```

### 2.1 What errexit does not cover

Errexit has exceptions that surprise people. It does not exit when a failed command is the condition of `if`, `while`, or `until`. It does not exit for commands in a `&&` or `||` list except the last one. It does not exit when a command's status is inverted with `!`. It does not apply inside a function called in a condition context.

Consider this code:

```bash
set -e
check_file() {
    false
    printf 'this still runs\n'
}
if check_file; then
    printf 'unexpected success\n'
fi
```

The `false` inside the function does not stop the script because the function is called inside an `if` condition. The print statement runs. This is why explicit status checks remain necessary for critical operations.

### 2.2 nounset and defaults

Nounset catches misspelled variables but is not the same as requiring a value. An empty variable is defined and passes. To require a non-empty value, use the `:?` operator:

```bash
target="${1:?usage: script TARGET}"
```

This prints the message and exits when `target` is unset or empty. It is a compact form of validation, described in [[Bash-Arguments]].

### 2.3 pipefail and expected non-zero exits

Pipefail can turn normal tool behaviour into a script failure. `grep` returns 1 for no match, which is a normal outcome. `head` can cause SIGPIPE upstream, returning 141. Combine these tools with an explicit condition rather than relying on errexit:

```bash
if grep -q "pattern" file | head -n 1; then
    printf 'found\n'
fi
```

## 3. Explicit error handling patterns

The most useful pattern is the guard clause: check a condition and return immediately on failure.

```bash
require_root() {
    if [[ "$(id -u)" -ne 0 ]]; then
        printf 'Error: this action requires root\n' >&2
        return 1
    fi
}

require_file() {
    local path="$1"
    [[ -f "$path" ]] || { printf 'Error: missing file %s\n' "$path" >&2; return 2; }
    [[ -r "$path" ]] || { printf 'Error: unreadable file %s\n' "$path" >&2; return 3; }
}
```

A `die` helper prints a message and exits with a chosen status:

```bash
die() {
    local status="$1"
    shift
    printf 'Error: %s\n' "$*" >&2
    exit "$status"
}
```

Use `die 2 "invalid arguments"` for usage errors and distinct higher numbers for specific failures. Document the codes in the script header so callers can react. A helper that returns rather than exits is preferable in a library, as explained in [[Bash-Functions]].

### 3.1 Checking command status directly

Bash allows testing a command's status without `$?`:

```bash
if ! grep -q "failed" "$log"; then
    printf 'no failures found\n'
fi
```

This is clearer and more reliable than running the command and then checking `$?`, because no command can slip between them. ShellCheck recommends this form, as noted in [[Bash-Exit-Status]].

### 3.2 Capturing output while checking status

Command substitution in an assignment returns the command's status:

```bash
if ! output="$(some_command)"; then
    die 5 "some_command failed"
fi
```

Under errexit, a failing assignment in a plain statement would stop the script. The `if !` form handles it deliberately, giving a custom message.

### 3.3 Retrying transient failures

Network and file locks can fail temporarily. A bounded retry loop handles this:

```bash
retry() {
    local attempts="$1"
    shift
    local n=1
    while (( n <= attempts )); do
        if "$@"; then
            return 0
        fi
        printf 'attempt %d failed\n' "$n" >&2
        n=$((n + 1))
        sleep 1
    done
    return 1
}
```

The arguments after the count form a command. `"$@"` expands to one argument per word, preserving quoting. The loop stops after a fixed number of attempts and returns failure, so it cannot hang forever. Bounded retries are safer than infinite loops, discussed in [[Bash-Loops]].

## 4. Traps for reporting and cleanup

A trap associates code with an event. The ERR trap runs when a command fails, and the EXIT trap runs when the shell exits.

```bash
tmp="$(mktemp)"
cleanup() {
    rm -f -- "$tmp"
}
trap cleanup EXIT

on_error() {
    printf 'Error at line %s: %s\n' "$1" "$BASH_COMMAND" >&2
}
trap 'on_error $LINENO' ERR
```

The single quotes around the trap argument delay expansion. When the ERR trap fires, `$LINENO` is the line of the failing command and `$BASH_COMMAND` is the command text. These two variables make error messages actionable.

> [!important]+ ERR trap and strict mode
> The ERR trap follows the same exceptions as errexit. It does not fire for failures in `if` conditions, `&&` lists, or inverted commands. Use explicit checks where guaranteed reporting is required.

An EXIT trap that preserves the original status is useful for final logging:

```bash
on_exit() {
    local status=$?
    trap - EXIT
    printf 'Script finished with status %d\n' "$status" >&2
    exit "$status"
}
trap on_exit EXIT
```

The `trap - EXIT` line removes the trap before `exit` to prevent recursion. Capturing `$?` first preserves the status that triggered the exit.

## 5. Security analysis

Error messages can leak sensitive information. Printing `$BASH_COMMAND` may reveal a password passed as an argument. Trace output from `set -x` has the same problem, as noted in [[Bash-Variables]]. In scripts that handle secrets, sanitise error output and never trace credential-handling code.

Swallowing errors with `|| true` or `2>/dev/null` is a security risk when the suppressed failure was meaningful. An audit script that cannot read a log should report that fact, not silently conclude that no events exist. Classify each expected failure explicitly with a comment explaining why suppression is safe.

Error handlers that write to shared files can be exploited. If a message includes untrusted input and is later parsed by another tool, injected newlines can forge log entries. Use `printf '%q'` to quote untrusted values in diagnostic output, or escape control characters.

Finally, partial state is a risk. A script that fails halfway through updating a report leaves a mix of old and new data. Write to a temporary file and move it into place only after all steps succeed, as taught in [[Bash-File-Handling]].

> [!warning]+ Authorized lab only
> All examples here operate on local files and do not contact remote systems. Run them in an authorized lab environment.

## 6. Practical: a guarded report script

This script demonstrates the patterns above in a complete, runnable form. It validates inputs, uses guard clauses, checks command status explicitly, and cleans up through a trap.

```bash
#!/usr/bin/env bash
# guarded_report.sh - robust local inventory with explicit error handling
# Version 1.0 - 2026-11-25
# Usage: ./guarded_report.sh [output_file]
# Exit codes: 2 usage, 3 bad input, 5 processing failure
# Run only on systems you are authorized to audit.

set -euo pipefail
umask 077

OUTPUT="${1:-/var/tmp/guarded_report.txt}"
TMP="$(mktemp /var/tmp/guarded.XXXXXX)"

cleanup() {
    rm -f -- "$TMP"
}
trap cleanup EXIT

on_error() {
    printf 'Failure at line %d in: %s\n' "$1" "$BASH_COMMAND" >&2
}
trap 'on_error $LINENO' ERR

die() {
    local status="$1"
    shift
    printf 'Error: %s\n' "$*" >&2
    exit "$status"
}

validate() {
    if [[ $# -gt 1 ]]; then
        die 2 "usage: $0 [output_file]"
    fi
    [[ -d /etc ]] || die 3 "/etc is missing"
    [[ -r /etc/passwd ]] || die 3 "/etc/passwd is not readable"
}

gather() {
    {
        printf '=== Guarded inventory ===\n'
        printf 'Generated: %s\n' "$(date '+%Y-%m-%d %H:%M:%S %Z')"
        printf 'Hostname: %s\n' "$(hostname)"
        printf '\nAccounts:\n'
        if ! awk -F: '{printf "%s (uid=%s)\n", $1, $3}' /etc/passwd; then
            die 5 "could not read account database"
        fi
    } > "$TMP"
}

main() {
    validate "$@"
    gather
    if ! mv -f -- "$TMP" "$OUTPUT"; then
        die 5 "could not write report"
    fi
    printf 'Report written: %s\n' "$OUTPUT" >&2
}

main "$@"
exit 0
```

### 6.1 Line-by-line explanation

Line 7 enables strict mode and line 8 sets a restrictive umask. Line 10 sets the output path; line 11 creates a unique temporary file.

Lines 13 to 16 define `cleanup` and register it on EXIT. Lines 18 to 21 define `on_error` and register it on ERR with the current line number. Lines 23 to 27 define `die`, which prints a message to standard error and exits with the caller's status.

Lines 29 to 34 define `validate`: it rejects more than one argument with status 2 and checks that the account database exists and is readable with status 3.

Lines 36 to 46 define `gather`. Lines 37 to 45 are a grouped redirection to the temporary file. Inside the group, an explicit `if ! awk ...; then` check catches a processing failure with status 5. This check works even though `gather` is called normally, and it demonstrates deliberate handling where errexit alone would be less informative.

Lines 48 to 55 define `main`. It validates, gathers, and moves the temporary file to the output path. The move is also checked explicitly, because a failed move must not be reported as success.

Lines 57 and 58 call `main` and exit zero. If any `die` fires, the script exits earlier with the chosen status, and the EXIT trap removes the temporary file.

### 6.2 Illustrative output

This output is illustrative from a lab VM.

```text
$ ./guarded_report.sh
Report written: /var/tmp/guarded_report.txt

$ ./guarded_report.sh a b
Error: usage: ./guarded_report.sh [output_file]
```

The second command exits with status 2, which a caller can verify with `echo $?`.

### 6.3 Verification

Run `bash -n guarded_report.sh` to check syntax, then `shellcheck guarded_report.sh` for static analysis. Both are covered in [[Bash-Debugging]]. Trigger each error path deliberately in a lab to confirm the status codes and cleanup behaviour.

## 7. Advanced practice

For scripts with many failure modes, define a status table in the header comment and use named constants:

```bash
readonly E_USAGE=2
readonly E_INPUT=3
readonly E_PROCESS=5
```

Named constants make call sites self-documenting. Readonly variables are introduced in [[Bash-Variables]].

A central error logger that writes to syslog can be built with the `logger` command:

```bash
log_error() {
    logger -p local0.err -t audit-script -- "$*"
}
```

This integrates scripts into system logging, which is developed in [[Bash-Logging]].

For functions that must not exit the shell, use `return` and let the caller call `die`. This separation keeps libraries reusable, as discussed in [[Bash-Functions]].

## 8. Common mistakes

Relying solely on `set -e` misses failures in conditions, `&&` lists, inverted tests, and functions called in conditions. Add explicit checks for critical steps.

Checking `$?` after a `printf` or other intervening command reads the wrong status. Test the command directly with `if ! command; then`.

Using `|| true` to silence a failure that matters hides evidence. Suppress only classified, expected failures.

Registering a trap with double quotes causes immediate expansion, so variables hold their values at registration time rather than when the trap fires. Use single quotes.

Exiting from an EXIT trap without clearing it causes recursion. Use `trap - EXIT` before calling `exit`.

## 9. Error handling checklist

Before trusting a script, check it against this list. Each item corresponds to a failure mode described earlier.

1. Does the script begin with `set -euo pipefail`? If not, silent failures are possible.
2. Are all arguments validated with `${1:?}` or explicit checks before use?
3. Are all expansions quoted, with `--` used where options could be injected?
4. Are pipelines that use `grep`, `head`, or `sort` handled with an explicit condition where a non-zero status is normal?
5. Is every critical command's status checked directly with `if ! command; then`?
6. Are temporary files created with `mktemp` and removed by an EXIT trap?
7. Are failures logged with a timestamp and a clear message on stderr?
8. Does the script exit with a meaningful status rather than an unconditional zero?
9. Has `bash -n` and `shellcheck` been run on the final version?
10. Has each error path been triggered deliberately in a lab to confirm the message and status?

Applying the list to the guarded report script in section 6: it satisfies items 1 to 8 by construction. Item 9 is satisfied by running the two commands shown in the verification subsection. Item 10 requires deliberately calling the script with two arguments, with a missing passwd file simulation, and with an unwritable output path.

### A note on expected failures

Not every non-zero status is an error. `grep` returning 1 means "no match", which may be the expected result. `diff` returning 1 means "files differ", which for an integrity check is a finding rather than a script failure. `read` returning 1 at end of file is how a loop terminates. Treat these as data and branch accordingly:

```bash
if diff -q "$baseline" "$current" >/dev/null; then
    printf 'unchanged\n'
else
    status=$?
    if (( status == 1 )); then
        printf 'files differ\n'
    else
        printf 'diff failed with %d\n' "$status" >&2
        exit 5
    fi
fi
```

This distinguishes a real difference from a failure of `diff` itself, which is the kind of precision that makes an audit report trustworthy.

## References

- [GNU Bash Manual, "The Set Builtin"](https://www.gnu.org/software/bash/manual/bash.html#index-set) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [GNU Bash Manual, "The Trap Builtin"](https://www.gnu.org/software/bash/manual/bash.html#index-trap) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`bash(1)` man page](https://man7.org/linux/man-pages/man1/bash.1.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC2181: Check exit code directly with 'if mycmd;'"](https://www.shellcheck.net/wiki/SC2181) - ShellCheck contributors, current. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC2317: Command appears unreachable"](https://www.shellcheck.net/wiki/SC2317) - ShellCheck contributors, current. Accessed 2026-11-25.
- [`logger(1)` man page](https://man7.org/linux/man-pages/man1/logger.1.html) - util-linux project, current. Accessed 2026-11-25.
- [CWE-390, "Detection of Error Condition Without Action"](https://cwe.mitre.org/data/definitions/390.html) - MITRE, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: Exit and Exit Status"](https://tldp.org/LDP/abs/html/exit-status.html) - Mendel Cooper, current. Accessed 2026-11-25.
