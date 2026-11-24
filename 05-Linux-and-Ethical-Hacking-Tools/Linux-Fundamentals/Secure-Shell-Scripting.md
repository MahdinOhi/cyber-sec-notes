---
title: Secure Shell Scripting
aliases:
  - Defensive Bash
  - Secure Bash Practices
tags:
  - bash
  - scripting
  - security
  - secure-coding
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Secure Shell Scripting

> [!info]+ Key idea
> A secure shell script treats all input as hostile, quotes every expansion, validates before use, runs with the least privilege needed, uses safe temporary files, and is checked with ShellCheck before it is trusted.

## 1. Fundamentals: why shell scripts are risky

A shell script is both a program and a command language. It interprets strings, expands variables, and starts other programs. That flexibility is exactly what makes it dangerous: data can become code. If an attacker supplies a value that the shell later interprets as a command, option, or wildcard, the script performs actions the author never intended.

Security in scripting is a set of habits, not a single tool. The habits are: minimise privilege, validate input, quote output, avoid evaluation, use safe files, control the environment, check statuses, and review with a linter. Each habit removes one class of bugs. Together they make a script predictable even when its inputs are not.

This note consolidates practices introduced across the Bash notes in this domain. Variables and quoting are covered in [[Bash-Variables]], arguments in [[Bash-Arguments]], errors in [[Bash-Error-Handling]], temporary files in [[Bash-File-Handling]], and linting in [[Bash-Debugging]].

## 2. Principle one: least privilege

A script inherits the privileges of the user who runs it. If it does not need root, do not run it as root. If a task has two parts and only one needs elevation, isolate the elevated part into a small helper rather than running the whole script with `sudo`.

Check privileges explicitly when a task truly needs them:

```bash
require_root() {
    if [[ "$(id -u)" -ne 0 ]]; then
        printf 'Error: root required\n' >&2
        return 1
    fi
}
```

Do not embed `sudo` inside a script and assume it will work non-interactively. A scheduled job has no terminal to prompt for a password. Configure a narrow sudoers rule if delegation is genuinely required, and document it.

Restrict what the script can affect. Use a fixed root directory for all output, validate that paths stay under it, and never write to paths assembled directly from user input.

## 3. Principle two: quote everything

Unquoted expansions undergo word splitting and pathname expansion, as described in [[Bash-Variables]]. This turns one value into several arguments or into a list of files. The rule is simple: every expansion in a command argument should be double quoted unless you deliberately want splitting.

```bash
rm -f -- "$target"
cp -- "$src" "$dest"
printf '%s\n' "$value"
for item in "${items[@]}"; do ...
```

The `--` marks the end of options, so a filename beginning with a dash cannot be interpreted as a flag. It is supported by virtually all GNU coreutils and is an essential habit.

Single quotes prevent expansion entirely and are for literal text. `"$@"` forwards arguments as separate quoted words. `"$*"` joins them and is rarely correct. There is almost no secure reason to write an unquoted `$variable` in a command argument.

> [!important]+ Quoting does not solve every problem
> Quoting stops word splitting and globbing. It does not validate content, and it does not stop a command from interpreting a value as an option. Combine quoting with `--` and validation.

## 4. Principle three: validate input

Input arrives from arguments, environment variables, files, and network sources. Treat all of it as untrusted. Validation has four layers, developed in [[Bash-Arguments]]:

1. Presence: require the value to exist and be non-empty, using `${1:?message}`.
2. Type: require digits with `[[ "$value" =~ ^[0-9]+$ ]]` before arithmetic.
3. Range or set: check numeric bounds or match against an allowed list with `case`.
4. Path safety: prefer fixed roots, reject traversal sequences, and check with `-f` or `-d` before use.

An allowlist is stronger than a denylist. Instead of rejecting a few bad characters, accept only the exact forms you expect:

```bash
case "$action" in
    start|stop|status) ;;
    *) printf 'invalid action\n' >&2; exit 2 ;;
esac
```

A denylist that blocks semicolons and spaces misses other dangerous characters. An allowlist that permits only three known words cannot be bypassed.

## 5. Principle four: avoid evaluation

The `eval` command concatenates its arguments into a string and parses that string again as shell code. If any part of the string came from input, the attacker controls code. There is no safe way to use `eval` with untrusted data.

Never write patterns like these:

```bash
# UNSAFE examples
eval "grep $pattern $file"
eval "$user_command"
cmd="rm -rf $path"; $cmd
```

The safe alternative is to build an array of fixed command words and append validated data:

```bash
safe_grep() {
    local pattern="$1"
    local file="$2"
    local -a cmd=(grep -q -- "$pattern" "$file")
    "${cmd[@]}"
}
```

The array holds the command name and flags as constants and the two data values as single elements. Expanding with `"${cmd[@]}"` produces exactly the intended arguments. No second parse occurs. Arrays are covered in [[Bash-Arrays]].

A related mistake is placing untrusted data in the `command` position of `$(...)` without fixing the command name. Always choose the command yourself and pass data only as arguments.

## 6. Principle five: control the environment

Environment variables are inherited by every child process. An attacker who can set `LD_PRELOAD` (a shared library loaded into every new process) or manipulate `PATH` can alter what your commands do. When a script runs with elevated privileges, this becomes a privilege escalation path.

Set a known PATH at the top of privileged scripts:

```bash
PATH=/usr/sbin:/usr/bin:/sbin:/bin
export PATH
```

Unset variables that can affect loaders and interpreters:

```bash
unset LD_PRELOAD LD_LIBRARY_PATH PYTHONPATH IFS
```

Resolve critical commands to absolute paths once at startup, as done throughout this domain. Do not accept a command name from input and execute it.

Environment variables used as configuration must be validated just like command-line arguments. A cron job is a special case where the environment is minimal and must be set explicitly, as explained in [[Cron-Jobs]].

## 7. Principle six: safe files and cleanup

Use `mktemp` for every temporary file and directory, set `umask 077`, write to the temporary file, and move it atomically into place. Register an EXIT trap to remove temporary files on every exit path. These practices are fully explained in [[Bash-File-Handling]] and [[Bash-Signal-Handling]].

Avoid symbolic link attacks by checking `-L` before writing to a path you did not create, and prefer atomic rename over in-place writes. Use `flock` to prevent overlapping instances of scheduled scripts.

## 8. Principle seven: check statuses and log failures

Strict mode is the first line of defence:

```bash
set -euo pipefail
```

It stops on failures, catches unset variables, and propagates pipeline errors. But it has exceptions covered in [[Bash-Error-Handling]], so check critical commands explicitly with `if ! command; then`. Log failures with timestamps as taught in [[Bash-Logging]], and never silence an error that affects the validity of your results.

## 9. Principle eight: run ShellCheck

ShellCheck is a static analysis tool for shell scripts. It reads the script without executing it and reports suspicious constructs: unquoted variables, useless `cat`, unreachable code, deprecated syntax, and many security-relevant patterns. It is available as a package on Ubuntu and Kali:

```bash
sudo apt install shellcheck
shellcheck script.sh
```

Each warning has a code, such as SC2086 for unquoted variables, and a wiki page explaining the problem and fix. ShellCheck does not understand every runtime condition, so it produces occasional false positives. Suppress a warning with a directive only when you have confirmed it is safe, and include a comment explaining why:

```bash
# shellcheck disable=SC2086
```

The `shellcheck source=/dev/null` directive is used when sourcing a file the linter cannot see, as in [[Bash-Script-Structure]]. ShellCheck is covered further in [[Bash-Debugging]].

> [!warning]+ Authorized lab only
> The script below audits local accounts and permissions. Run it only on a system you own or are explicitly authorized to audit, such as a lab VM. Do not use it to gather credentials or data from third-party systems.

## 10. Practical: a hardened audit script

This script combines all eight principles in a complete, runnable program. It validates its target directory, refuses unsafe paths, uses absolute commands, builds no dynamic commands, writes safely, logs with timestamps, and cleans up through a trap.

```bash
#!/usr/bin/env bash
# hardened_audit.sh - secure local permission inventory
# Version 1.0 - 2026-11-25
# Usage: ./hardened_audit.sh [directory]
# Exit codes: 2 usage/input, 3 unsafe path, 5 processing error
# Run only on systems you are authorized to audit.

set -euo pipefail
umask 077
PATH=/usr/bin:/bin
export PATH
unset LD_PRELOAD LD_LIBRARY_PATH PYTHONPATH IFS

TARGET="${1:-/home}"
ALLOWED_ROOT="/home"
LOG="/var/tmp/hardened_audit.log"
TMP="$(mktemp /var/tmp/hardened.XXXXXX)"

FIND_CMD="$(command -v find)"
STAT_CMD="$(command -v stat)"

cleanup() {
    rm -f -- "$TMP"
}
trap cleanup EXIT

log() {
    printf '%s %s\n' "$(date -u '+%Y-%m-%dT%H:%M:%SZ')" "$*" >> "$LOG"
}

die() {
    local status="$1"
    shift
    log "ERROR $*"
    printf 'Error: %s\n' "$*" >&2
    exit "$status"
}

validate_target() {
    if [[ $# -gt 1 ]]; then
        die 2 "usage: $0 [directory]"
    fi
    if [[ "$TARGET" != "$ALLOWED_ROOT" && "$TARGET" != "$ALLOWED_ROOT"/* ]]; then
        die 3 "target must be under $ALLOWED_ROOT"
    fi
    if [[ "$TARGET" == *".."* ]]; then
        die 3 "target contains traversal sequence"
    fi
    [[ -d "$TARGET" ]] || die 2 "not a directory: $TARGET"
}

main() {
    validate_target "$@"
    log "audit started for $TARGET"
    {
        printf '=== Hardened permission inventory ===\n'
        printf 'Generated: %s\n' "$(date -u '+%Y-%m-%dT%H:%M:%SZ')"
        printf 'Target: %s\n' "$TARGET"
        printf '\nWorld-writable regular files:\n'
        if ! "$FIND_CMD" "$TARGET" -xdev -type f -perm -o+w -print0 \
            | while IFS= read -r -d '' path; do
                printf '%s | %s\n' "$("$STAT_CMD" -c '%A %U:%G' -- "$path")" "$path"
              done; then
            die 5 "find or stat failed"
        fi
    } > "$TMP"
    mv -f -- "$TMP" /var/tmp/hardened_audit.txt
    log "audit completed"
}

main "$@"
exit 0
```

### 10.1 Line-by-line explanation

Line 7 enables strict mode. Line 8 sets umask 077. Lines 9 and 10 set and export a known PATH. Line 11 unsets loader and interpreter variables that could hijack child processes; `IFS` is also cleared so later `read` commands set it explicitly rather than inheriting a modified value.

Line 13 sets the target to the first argument or `/home`. Line 14 defines the only allowed root. Lines 15 and 16 set log and temporary paths.

Line 17 creates a unique temporary file. Lines 19 to 22 register cleanup on EXIT.

Lines 24 to 26 define `log` with UTC timestamps. Lines 28 to 34 define `die`, which logs the failure, prints to stderr, and exits with the given status.

Lines 36 to 46 define `validate_target`. It rejects extra arguments, then checks that the target is exactly the allowed root or begins with the allowed root followed by a slash. This prefix check prevents a value such as `/homework` from passing. It then rejects any `..` sequence and confirms the path is a directory.

Lines 48 to 63 define `main`. It validates, logs the start, and writes a report to the temporary file. The find pipeline uses NUL-delimited output and `read -d ''` to handle any filename. The `stat` command uses `--` before the path. The pipeline is checked explicitly with `if ! ...; then` so a failure produces a clear log entry and status 5. Finally the temporary file is moved atomically and completion is logged.

Lines 65 and 66 call `main` and exit successfully. On any `die`, the EXIT trap removes the temporary file.

### 10.2 Illustrative output

This output is illustrative from a lab VM.

```text
$ ./hardened_audit.sh /home/labuser
$ cat /var/tmp/hardened_audit.txt
=== Hardened permission inventory ===
Generated: 2026-11-25T12:20:41Z
Target: /home/labuser

World-writable regular files:
-rw-rw-rw- labuser:labuser | /home/labuser/shared/drop.txt

$ ./hardened_audit.sh /etc
Error: target must be under /home
```

The second command exits with status 3, demonstrating the allowlist.

### 10.3 Verification

Run `shellcheck hardened_audit.sh` and confirm there are no warnings. Run `bash -n hardened_audit.sh` to check syntax. Test each rejection path with a lab directory and confirm the status codes with `echo $?`.

## 11. Advanced practice

For scripts that handle secrets, pass them through a file descriptor or a protected file rather than an environment variable or argument, because arguments are visible in the process listing. Read from a file with mode `600` and avoid tracing that section.

Use `printf '%q'` when writing untrusted values to error messages so control characters are escaped, as discussed in [[Bash-Logging]].

For automated review in a repository, add ShellCheck to a pre-commit hook or CI pipeline. A script that fails linting is not merged. This turns secure habits into an enforced process rather than a matter of memory.

Where stronger isolation is needed, run the script in a container or a dedicated low-privilege account. Shell hardening reduces risk but cannot protect against a malicious interpreter or a compromised kernel.

## 12. Common mistakes

Relying on strict mode as a complete defence. It does not validate input or stop option injection.

Using `eval` to "simplify" command construction. This is the single most dangerous pattern in shell scripting.

Forgetting `--` with commands that accept options. A filename like `-rf` can change behaviour.

Placing secrets in arguments or exported variables. Both are visible beyond the script.

Suppressing warnings with ShellCheck directives before understanding them. Read the wiki page first.

Running a privileged script from a directory writable by other users. Place it in a root-owned directory such as `/usr/local/bin`.

## 13. Secure script review checklist

Use this checklist when reviewing a script before running it with elevated privileges or on a system you are responsible for.

1. Shebang is explicit and the interpreter path is correct.
2. `set -euo pipefail` appears before any operational code.
3. `umask 077` is set if the script writes files containing audit data.
4. PATH is fixed and exported; loader variables are unset.
5. Every argument is validated for presence, type, and allowed values.
6. Every expansion in a command argument is double quoted.
7. Commands that accept options receive `--` before file operands.
8. No `eval` is used with data derived from input.
9. Temporary files come from `mktemp` and are removed by an EXIT trap.
10. Output is written to a temporary file and moved atomically.
11. Critical commands are checked explicitly with `if ! command; then`.
12. Failures are logged with timestamps and reported on stderr.
13. The script exits with a meaningful status.
14. `bash -n` and `shellcheck` both pass.
15. The script has been tested in an authorized lab with dummy data.

A script that fails any item is not automatically unsafe, but each failure needs a written justification. Item 14 is especially useful because ShellCheck catches quoting and status-check mistakes that are easy to miss during manual review. The linter is described in [[Bash-Debugging]].

## References

- [GNU Bash Manual, "Security Considerations"](https://www.gnu.org/software/bash/manual/bash.html#Security-Considerations) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [ShellCheck project, "ShellCheck](https://github.com/koalaman/shellcheck) - shell script analysis tool" — ShellCheck contributors, current. Accessed 2026-11-25.
- [ShellCheck Wiki](https://www.shellcheck.net/wiki/) - ShellCheck contributors, current. Accessed 2026-11-25.
- [CWE-78, "Improper Neutralization of Special Elements used in an OS Command"](https://cwe.mitre.org/data/definitions/78.html) - MITRE, current. Accessed 2026-11-25.
- [CWE-377, "Insecure Temporary File"](https://cwe.mitre.org/data/definitions/377.html) - MITRE, current. Accessed 2026-11-25.
- [OWASP, "Command Injection Prevention Cheat Sheet"](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html) - OWASP Foundation, current. Accessed 2026-11-25.
- [`ld.so(8)` man page](https://man7.org/linux/man-pages/man8/ld.so.8.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: Security Issues"](https://tldp.org/LDP/abs/html/security.html) - Mendel Cooper, current. Accessed 2026-11-25.
