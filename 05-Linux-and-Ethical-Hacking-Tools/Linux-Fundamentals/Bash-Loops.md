---
title: Bash Loops
aliases:
  - Bash for Loop
  - Bash while Loop
tags:
  - bash
  - scripting
  - loops
  - iteration
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Loops

> [!info]+ Key idea
> Loops repeat a block of commands. Use `for` when you have a known list, `while` when you are reading a stream until it ends, and always read filenames with a NUL delimiter so spaces and newlines in names cannot corrupt your data.

## 1. Fundamentals: why scripts need repetition

Audit work is repetitive by nature. You want to inspect every user, every process, every log line, or every file in a tree. A loop is the construct that performs one action for each item in a set. Bash has three loop forms.

A `for` loop iterates over a list of words:

```bash
for service in ssh cron systemd-journald; do
    printf 'Checking %s\n' "$service"
done
```

The variable `service` takes each word in turn, and `done` closes the loop. The list can be literal words, an array expansion, the result of a glob, or positional parameters. Arrays are covered in [[Bash-Arrays]].

A C-style `for` loop uses arithmetic and is useful when you need an index:

```bash
for ((i = 0; i < 10; i++)); do
    printf 'attempt %d\n' "$i"
done
```

The three parts are initialisation, condition, and increment. The loop runs while the condition is true.

A `while` loop repeats as long as a command succeeds:

```bash
while IFS= read -r line; do
    printf 'line: %s\n' "$line"
done < logfile.txt
```

This is the standard way to process a file line by line. The loop continues until `read` fails, which happens at end of file. A `until` loop is the mirror image: it repeats while the condition is false.

`break` exits the loop immediately; `continue` skips the rest of the current iteration and starts the next one. Both accept an optional depth number for nested loops, such as `break 2`.

## 2. Technical internals: the subhell trap

One of the most important Bash details is that the right side of a pipeline runs in a subshell (a separate child process). Variables changed inside that subshell do not affect the parent. Consider this broken code:

```bash
count=0
cat file.txt | while IFS= read -r line; do
    count=$((count + 1))
done
printf 'count=%s\n' "$count"
```

This prints `count=0`, because the `while` loop is the last stage of a pipeline and therefore runs in a subshell. The increments happen in the child and are lost.

There are two fixes. The first is to redirect the file into the loop instead of piping into it:

```bash
count=0
while IFS= read -r line; do
    count=$((count + 1))
done < file.txt
printf 'count=%s\n' "$count"
```

The second is to use process substitution, which presents the output of a command as a temporary file path:

```bash
count=0
while IFS= read -r line; do
    count=$((count + 1))
done < <(grep 'error' file.txt)
```

Process substitution syntax is `<(command)` for input and `>(command)` for output. The loop now runs in the current shell. This pattern is used in the audit script below and is explained further in [[Bash-Redirection]].

A `for` loop over an unquoted expansion has a different problem. Writing `for file in $(find . -type f); do` subjects the output of `find` to word splitting and pathname expansion. A filename with a space becomes two items, and a filename containing an asterisk expands into many. Never iterate over command output this way. Use `while IFS= read -r -d ''` with `find -print0`, or use a glob with nullglob enabled. This is a central security rule for loops.

## 3. Security analysis

Loops process data, and data can be hostile. Three risks dominate.

First, filenames from untrusted sources must be NUL-delimited. The NUL character cannot occur in a Unix filename, so it is the only safe separator. `find -print0` emits NUL-delimited names and `read -d ''` consumes them. Newline-delimited processing breaks on filenames that contain newlines.

Second, an untrusted list can be enormous. A loop that spawns an external command on every iteration can thrash the system or become a denial of service. Prefer Bash built-ins where possible, and bound the input with `head` or a counter when the source is not trusted. The performance trade-off is discussed in [[Bash-Pipes]].

Third, an infinite loop can consume CPU indefinitely. A `while true` loop needs an explicit exit path. Under strict mode, a failed `read` in a `while` loop does not trigger errexit because command status is being tested by the loop; this is intentional. But a loop with a missing increment, such as `while (( i < 10 ));` without `i++`, never ends. Always verify loop termination with `bash -n` and a controlled test run.

> [!warning]+ Authorized lab only
> The process inventory below reads `/proc`, a virtual filesystem that reflects the running system. It is read-only. Run it on a host you own or are authorized to audit. Process command lines may contain sensitive arguments such as tokens; handle the output accordingly.

## 4. Practical: a running process inventory script

The `/proc` directory is a virtual filesystem created by the kernel. Each numbered subdirectory represents a process ID, or PID. Inside it, the file `comm` holds the process name, `status` holds state information, and `cmdline` holds the command line with arguments separated by NUL characters. This script walks those directories and produces an inventory.

```bash
#!/usr/bin/env bash
# process_inventory.sh - list running processes from /proc
# Version 1.0 - 2026-11-25
# Usage: ./process_inventory.sh [name_filter]
# Read-only. Run only on systems you are authorized to audit.

set -euo pipefail

PROC_ROOT="/proc"
FILTER="${1:-}"

read_field() {
    local status_file="$1"
    local field="$2"
    awk -v key="$field:" '$1 == key { $1=""; sub(/^ /, ""); print; exit }' "$status_file"
}

main() {
    local pid_dir pid name uid state cmdline
    local total=0

    printf '%-8s %-12s %-8s %-6s %s\n' "PID" "NAME" "UID" "STATE" "COMMAND"
    printf '%s\n' "--------------------------------------------------------------------------"

    for pid_dir in "$PROC_ROOT"/[0-9]*; do
        [[ -d "$pid_dir" ]] || continue
        pid="${pid_dir##*/}"

        [[ -r "$pid_dir/comm" ]] || continue
        name="$(< "$pid_dir/comm")"

        if [[ -n "$FILTER" && "$name" != *"$FILTER"* ]]; then
            continue
        fi

        if [[ -r "$pid_dir/status" ]]; then
            uid="$(read_field "$pid_dir/status" "Uid")"
            state="$(read_field "$pid_dir/status" "State")"
        else
            uid="?"
            state="?"
        fi

        if [[ -r "$pid_dir/cmdline" ]]; then
            cmdline="$(tr '\0' ' ' < "$pid_dir/cmdline")"
        else
            cmdline="(not readable)"
        fi

        printf '%-8s %-12s %-8s %-6s %s\n' \
            "$pid" "$name" "${uid%% *}" "$state" "$cmdline"
        total=$((total + 1))
    done

    printf '\nTotal processes: %d\n' "$total"
}

main "$@"
exit 0
```

### 4.1 Line-by-line explanation

Line 7 enables strict mode. Lines 9 and 10 set the `/proc` root and an optional name filter from the first argument, defaulting to an empty string.

Lines 12 to 17 define `read_field`. It takes a `status` file path and a field label such as `Uid`. The `awk` command sets a variable `key` to the label plus a colon. For each line, `$1` is the first whitespace-separated column. When it matches the key, `awk` clears that column, removes the leading space with `sub`, prints the remaining value, and exits. Using `awk` here avoids a fragile chain of `grep` and `cut`.

Lines 19 to 52 define `main`. Line 20 declares all variables used, including the counter. Line 23 prints column headers and line 24 a separator.

Line 26 is the loop. The glob `"$PROC_ROOT"/[0-9]*` expands to every numbered directory under `/proc`. Quoting the variable part keeps the path intact while the `[0-9]*` part is still expanded as a glob. If no matching directory exists, the literal pattern remains; the next line handles that.

Line 27 uses `[[ -d "$pid_dir" ]] || continue` to skip anything that is not a directory. This handles the no-match case and any unexpected entries. Line 28 extracts the PID from the directory name with `${pid_dir##*/}`, which removes everything up to the last slash. Parameter expansion is covered in [[Bash-Variables]].

Line 30 checks that `comm` is readable, skipping processes that disappeared between the glob and the read. Such races are normal in `/proc` because processes come and go. Line 31 reads the entire file into `name` using the `$(< file)` form, which is a faster built-in alternative to `cat file`.

Lines 33 to 36 apply the optional filter using the pattern `*"$FILTER"*`, as in [[Bash-Variables]].

Lines 38 to 46 read `Uid` and `State` from the `status` file via `read_field`. If the file is not readable, the script uses `?` rather than failing, because a process may exit at any moment. Lines 48 to 52 read `cmdline`, replacing NUL separators with spaces using `tr '\0' ' '`. The `tr` command translates characters; here it turns each NUL byte into a space so the arguments become readable.

Line 54 prints one aligned row. `${uid%% *}` takes only the first UID from the `status` line, because `Uid` in `/proc` lists real, effective, saved, and filesystem UIDs separated by spaces. The `%%` operator removes the longest matching suffix, leaving the first field. Line 55 increments the counter with arithmetic expansion.

Lines 57 to 58 call `main` and exit successfully.

### 4.2 Illustrative output

This output is illustrative from a lab VM and is shortened for space.

```text
PID     NAME         UID      STATE  COMMAND
--------------------------------------------------------------------------
1       systemd      0        S      /sbin/init splash
412     sshd         0        S      sshd: /usr/sbin/sshd -D
889     bash         1000     S      -bash
1042    awk          1000     R      awk -v key=Uid: ...
1043    tr           1000     R      tr \0

Total processes: 143
```

Running `./process_inventory.sh bash` filters to processes whose name contains `bash`.

### 4.3 Verification

Compare the total with `ps -e --no-headers | wc -l`. The numbers may differ by one or two because processes start and stop during execution. That difference is expected and is a useful lesson about live system data.

## 5. Advanced practice

The `mapfile` built-in, also called `readarray`, reads all lines of input into an indexed array in one operation:

```bash
mapfile -t lines < logfile.txt
printf 'read %d lines\n' "${#lines[@]}"
```

The `-t` flag strips the trailing newline from each element. `mapfile` is fast because it stays inside the shell, but it loads everything into memory, so it is unsuitable for very large files.

For parallel work, Bash can start several loop iterations in the background with `&` and wait for them with `wait`. Process management is covered in [[Bash-Process-Management]]. Be aware that too many background jobs can overwhelm a system, and that output from parallel jobs can interleave.

Nested loops are common when comparing sets, for example each user against each group. Keep them shallow: an O(n squared) loop over thousands of items becomes slow. Use associative arrays for lookups instead, as in [[Bash-Arrays]].

## 6. Common mistakes

Writing `for item in $(command)` is the most damaging loop mistake. Use a `while read` loop with process substitution instead.

Forgetting `|| continue` when iterating a glob leaves the literal pattern in the loop when no file matches, causing confusing errors. Enable `shopt -s nullglob` to make non-matching globs expand to nothing, but remember that it changes glob behaviour for the whole script.

Reading with `read line` instead of `IFS= read -r line` strips leading and trailing whitespace and interprets backslashes. Always use both `IFS=` and `-r` for exact line preservation.

Modifying a counter inside a piped `while` loop and expecting the value to survive, as described earlier, produces a silent bug. Use redirection or process substitution.

Using `while true` without a sleep or a break can consume a full CPU core. Add `sleep 1` inside monitoring loops to poll once per second.

## 8. Loop control and common patterns

Three control statements change the normal flow of a loop. `break` exits the loop immediately. `continue` skips the rest of the current iteration. `break 2` and `continue 2` act on an outer loop when loops are nested. These statements are useful for skipping irrelevant records or stopping when a condition is met.

```bash
for file in "$@"; do
    [[ -f "$file" ]] || continue
    if [[ "$file" == *.tmp ]]; then
        break
    fi
    printf 'processing %s\n' "$file"
done
```

The loop skips anything that is not a regular file and stops entirely at the first temporary file. Under strict mode, `[[ -f "$file" ]] || continue` works because a failed test in an `||` list does not trigger errexit.

A common pattern is accumulating a total while reading a stream. The counter must stay in the current shell, so use redirection or process substitution rather than a pipe:

```bash
total=0
while IFS= read -r -d '' file; do
    size="$(stat -c %s -- "$file")"
    total=$((total + size))
done < <(find /var/log -xdev -type f -print0)
printf 'total bytes: %d\n' "$total"
```

Each path is NUL-delimited, `stat -c %s` returns its size in bytes, and arithmetic expansion adds it. This pattern is the basis of disk usage audits.

### Worked example: summarising failed logins per address

The following script reads an authentication log, counts failures per source address with an associative array, and prints only addresses above a threshold. It is complete and runnable.

```bash
#!/usr/bin/env bash
# failure_summary.sh - count failed SSH logins per source address
# Version 1.0 - 2026-11-25
# Usage: ./failure_summary.sh [logfile] [threshold]
# Read-only analysis of a log you are authorized to inspect.

set -euo pipefail

LOG="${1:-/var/log/auth.log}"
THRESHOLD="${2:-5}"
AWK_CMD="$(command -v awk)"

if [[ ! -r "$LOG" ]]; then
    printf 'Error: cannot read %s\n' "$LOG" >&2
    exit 3
fi
if [[ ! "$THRESHOLD" =~ ^[0-9]+$ ]]; then
    printf 'Error: threshold must be digits\n' >&2
    exit 2
fi

declare -A counts
while IFS= read -r ip; do
    [[ -n "$ip" ]] || continue
    counts["$ip"]=$(( ${counts["$ip"]:-0} + 1 ))
done < <("$AWK_CMD" '/Failed password/ {for (i=1;i<=NF;i++) if ($i=="from") print $(i+1)}' "$LOG")

printf '%-18s %s\n' "ADDRESS" "FAILURES"
printf '%s\n' "-----------------------"
for ip in "${!counts[@]}"; do
    if (( counts["$ip"] >= THRESHOLD )); then
        printf '%-18s %s\n' "$ip" "${counts[$ip]}"
    fi
done
exit 0
```

Line 13 defaults the log path and line 14 the threshold. Lines 16 to 22 validate both inputs before use, following the validation layers in [[Bash-Arguments]]. Line 25 declares an associative array. Lines 26 to 29 read source addresses from an awk filter through process substitution and count each one. The key is quoted in the subscript so an unusual address cannot break the expression. Lines 33 to 36 iterate over the keys and print only those meeting the threshold using arithmetic comparison.

### Illustrative output

This output is illustrative from a lab log.

```text
ADDRESS            FAILURES
-----------------------
192.168.56.20      18
192.168.56.21      6
```

Threshold values of zero or one produce every address seen. A value of five or higher usually highlights brute-force attempts in a lab exercise.

## References

- [GNU Bash Manual, "Looping Constructs"](https://www.gnu.org/software/bash/manual/bash.html#Looping-Constructs) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [GNU Bash Manual, "Compound Commands"](https://www.gnu.org/software/bash/manual/bash.html#Compound-Commands) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`proc(5)` man page](https://man7.org/linux/man-pages/man5/proc.5.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [`find(1)` man page](https://man7.org/linux/man-pages/man1/find.1.html) - GNU Findutils, current. Accessed 2026-11-25.
- [`tr(1)` man page](https://man7.org/linux/man-pages/man1/tr.1.html) - GNU Coreutils, current. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC2162: Read without -r will mangle backslashes"](https://www.shellcheck.net/wiki/SC2162) - ShellCheck contributors, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: Loops"](https://tldp.org/LDP/abs/html/loops1.html) - Mendel Cooper, current. Accessed 2026-11-25.
- [Ubuntu 24.04 Documentation, "Command Line"](https://help.ubuntu.com/stable/ubuntu-help/terminal.html) - Canonical, 2024. Accessed 2026-11-25.
