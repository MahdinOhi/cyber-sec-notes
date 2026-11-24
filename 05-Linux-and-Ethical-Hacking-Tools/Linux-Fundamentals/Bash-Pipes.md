---
title: Bash Pipes
aliases:
  - Shell Pipelines
  - Pipeline Processing
tags:
  - bash
  - scripting
  - pipes
  - filters
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Pipes

> [!info]+ Key idea
> A pipe connects the standard output of one command to the standard input of the next. Chaining small tools with pipes is the core Unix design pattern, but a pipeline hides failures unless `pipefail` is enabled and runs its stages in subshells.

## 1. Fundamentals: the pipeline concept

A pipeline is two or more commands separated by the vertical bar character `|`. Each command is called a stage. The shell connects the stages so that data flows left to right:

```bash
grep 'Failed password' /var/log/auth.log | wc -l
```

The first stage, `grep`, reads the log and writes matching lines. The second stage, `wc -l`, reads those lines and counts them. The output of the pipeline is the output of the final stage.

This design comes from the early Unix principle that a program should do one thing well and communicate through text streams. Small tools such as `grep`, `awk`, `sort`, `uniq`, `cut`, and `head` are filters: they read text from standard input, transform it, and write to standard output. Combining them is often faster to write and easier to read than a large custom program.

A pipeline is a single job in shell terms. All stages start at roughly the same time and run concurrently. The shell waits for all of them to finish before returning. The exit status of a pipeline is normally that of the last stage, which creates a significant problem discussed below.

## 2. Technical internals: how a pipe works

A pipe is a kernel object with a read end and a write end. Data written to the write end is buffered by the kernel and can be read from the read end. It is a first-in, first-out stream: bytes arrive in the order written.

When Bash builds a pipeline, it creates one pipe per adjacent pair of stages. It then forks a process for each stage. In each child, it redirects standard input from the previous pipe and standard output to the next pipe before executing the command. The first stage keeps the shell's standard input; the last stage keeps the shell's standard output. Standard error is not redirected by `|`, so error messages from any stage still appear on the terminal.

Because each stage runs in a child process, variables changed inside a pipeline stage do not survive. This is the subshell trap explained in [[Bash-Loops]]. A counter incremented in a `while read` loop at the end of a pipeline is lost; use process substitution instead.

Pipes have a fixed buffer size, typically 64 kilobytes on Linux. If a stage writes faster than the next stage reads, the writer blocks when the buffer fills. This is useful backpressure: a slow consumer naturally slows a fast producer, preventing memory exhaustion. It also means a stage that never reads can stall the whole pipeline.

When a downstream stage exits early, such as `head -n 10` closing after ten lines, the upstream writer receives SIGPIPE and terminates. This is normal and is why `grep ... | head` does not read an entire large file. Pipelines that ignore SIGPIPE may report status 141, which is 128 plus signal 13.

## 3. pipefail and error propagation

By default a pipeline's status is that of its last stage. Consider this failing example:

```bash
grep 'pattern' missing_file.txt | wc -l
```

`grep` fails because the file does not exist, but `wc` reads zero lines and succeeds, so the pipeline returns 0. A script that trusts this status reports a clean result despite a failed search.

Strict mode enables `pipefail`, which changes the rule: the pipeline returns the rightmost non-zero status, or zero if every stage succeeded. With `set -o pipefail`, the example above returns 2 from grep. This is why strict mode is enabled in every script in this domain.

To enable it in isolation:

```bash
set -o pipefail
```

To inspect current options, use `set -o`, which lists all shell options and their state. To disable, use `set +o pipefail`.

> [!important]+ pipefail and expected failures
> Some pipelines legitimately produce non-zero statuses. `grep ... | head` often yields 141 from grep after head exits. Under pipefail this becomes a pipeline failure and can stop a strict-mode script. Handle it with a condition such as `if grep ... | head ...; then` or by avoiding head in critical pipelines.

## 4. Common filters and their roles

| Command | Role | Useful flags |
|---|---|---|
| `grep` | Select lines matching a pattern | `-v` invert, `-i` ignore case, `-E` extended regex, `-q` quiet |
| `awk` | Pattern scanning and field processing | `-F` field separator, `-v` pass variable |
| `sort` | Sort lines | `-n` numeric, `-r` reverse, `-k` key field, `-u` unique |
| `uniq` | Collapse adjacent duplicate lines | `-c` count occurrences |
| `cut` | Extract fields or characters | `-d` delimiter, `-f` fields |
| `head` / `tail` | First or last lines | `-n` number of lines, `-f` follow for tail |
| `tee` | Write to file and standard output | `-a` append |
| `tr` | Translate or delete characters | `-d` delete, `-s` squeeze repeats |

A typical counting pipeline combines several:

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -n 10
```

The first stage extracts the first field, typically an IP address. `sort` groups identical addresses together, which is required because `uniq` only compares adjacent lines. `uniq -c` counts each group. `sort -rn` sorts numerically in reverse so the largest count is first. `head -n 10` keeps the top ten. Each stage is explained by its role; the whole pipeline answers "which addresses appear most often".

`tee` is the one filter that writes to two places:

```bash
./audit.sh | tee -a audit_history.log
```

The script's output appears on the terminal and is appended to the log. `tee` writes to standard output as well as the named file, so downstream stages still receive the data.

## 5. Security analysis

Pipes pass text, and text can be hostile. A log line containing a newline embedded in a quoted field can be split into two records by line-oriented filters. NUL-delimited processing with `find -print0` and `read -d ''` is the safe alternative for filenames, as shown in [[Bash-Loops]].

A second risk is the injection of control characters into logs. Terminal escape sequences in a log line can manipulate the display when printed. Use `cat -v` or `sed -n l` to reveal non-printing characters when inspecting untrusted logs, and avoid printing raw log lines to a terminal you care about.

A third risk is hidden failures, addressed by pipefail. A pipeline that appears to produce a report but silently lost its first stage is a reliability failure with security consequences when the report is used as evidence.

A fourth risk is resource use. A pipeline with many stages spawns many processes. On a constrained lab VM, a pipeline processing a large file can consume memory in each stage. Streaming with `awk` in a single process is often more efficient than five stages.

> [!warning]+ Authorized lab only
> The examples below reference local logs and a local vulnerable lab address in `192.168.56.0/24`. Use them only on systems you own or are authorized to audit. Do not scan public systems.

## 6. Practical: a pipeline-based report builder

This short script builds a report of the top talkers in a lab web server log. It demonstrates pipefail handling, explicit status checks, and safe variable use. It is complete and runnable if the log file exists.

```bash
#!/usr/bin/env bash
# top_talkers.sh - report most frequent source addresses in a lab access log
# Version 1.0 - 2026-11-25
# Usage: ./top_talkers.sh [logfile]
# Read-only analysis of a log you are authorized to inspect.

set -euo pipefail

LOG_FILE="${1:-/var/log/nginx/access.log}"
AWK_CMD="$(command -v awk)"
SORT_CMD="$(command -v sort)"
UNIQ_CMD="$(command -v uniq)"
HEAD_CMD="$(command -v head)"

if [[ ! -r "$LOG_FILE" ]]; then
    printf 'Error: cannot read %s\n' "$LOG_FILE" >&2
    exit 3
fi

printf '=== Top source addresses ===\n'
printf 'Source: %s\n' "$LOG_FILE"
printf '%s\n' "-----------------------------"

if ! "$AWK_CMD" '{print $1}' "$LOG_FILE" \
    | "$SORT_CMD" \
    | "$UNIQ_CMD" -c \
    | "$SORT_CMD" -rn \
    | "$HEAD_CMD" -n 10; then
    printf 'Error: pipeline failed\n' >&2
    exit 5
fi

printf '=== End of report ===\n'
exit 0
```

### 6.1 Line-by-line explanation

Line 7 enables strict mode including pipefail. Line 9 sets the log path from the first argument or a default. Lines 10 to 13 resolve filters to absolute paths.

Lines 15 to 18 validate readability and exit with status 3 on failure.

Lines 20 to 22 print the report header.

Lines 24 to 30 are the pipeline. `if ! pipeline; then` inverts the pipeline status so the error branch runs when it fails. With pipefail active, a failure in any stage triggers the branch. The awk stage prints the first field of each line; the remaining stages sort, count, rank, and limit as described above. Each filter path is quoted because it came from `command -v`, and each is a single word.

Lines 31 and 32 report the error and exit with status 5. Line 34 prints the footer and line 35 exits successfully.

### 6.2 Illustrative output

This output is illustrative from a lab web server log.

```text
=== Top source addresses ===
Source: /var/log/nginx/access.log
-----------------------------
    142 192.168.56.20
     37 192.168.56.21
      8 192.168.56.30
=== End of report ===
```

### 6.3 Verification

Verify the top count independently with `grep -c '192.168.56.20' "$LOG_FILE"`. If the numbers differ, the log format may place the address in a different field; adjust the awk expression.

## 7. Advanced practice

Process substitution is an alternative to a pipeline when you need the loop to stay in the current shell:

```bash
while IFS= read -r line; do
    count=$((count + 1))
done < <(grep 'error' app.log)
```

This looks like a pipeline but the loop is the final command with a file path as input, so it does not run in a subshell. The difference is explained in [[Bash-Loops]] and [[Bash-Redirection]].

Named pipes, also called FIFOs, are filesystem entries that behave like pipes and can be created with `mkfifo`. They allow two unrelated processes to communicate. They are rarely needed in simple audit scripts and introduce blocking behaviour that must be handled carefully.

Parallel pipelines can use `xargs -P` to run several instances of a filter on chunks of input. This is discussed in [[Bash-Process-Management]]. Ordering of results is not guaranteed, so include an identifier in each output line and sort at the end.

## 8. Common mistakes

Assuming the pipeline status reflects all stages is wrong without pipefail. Enable it.

Putting `grep` in the middle of a pipeline without `-q` or an output-consuming stage can flood the terminal. Think about what each stage emits.

Using `uniq` without sorting first only removes adjacent duplicates, so most duplicates remain.

Running `cat file | grep pattern` uses an unnecessary process. Write `grep pattern file` instead; this is called a useless use of cat.

Placing a variable assignment in a pipeline stage, such as `echo data | read var`, loses the value because `read` runs in a subshell. Use a here-string: `read -r var <<< "data"`.

## 8. Building a pipeline step by step

A reliable way to construct a pipeline is to run each stage alone, inspect its output, then add the next stage. Consider the question: which source addresses produced the most failed SSH logins in a lab auth log?

Start with the raw selection:

```bash
grep 'Failed password' auth.log
```

Inspect a few lines and confirm the address appears after the word `from`. Then extract it:

```bash
grep 'Failed password' auth.log | awk '{for (i=1;i<=NF;i++) if ($i=="from") print $(i+1)}'
```

If the output contains only addresses, add grouping and counting:

```bash
grep 'Failed password' auth.log \
  | awk '{for (i=1;i<=NF;i++) if ($i=="from") print $(i+1)}' \
  | sort \
  | uniq -c
```

The `sort` is required because `uniq` only compares adjacent lines. Without it, repeated addresses separated by other addresses are counted multiple times. Finally rank the counts:

```bash
grep 'Failed password' auth.log \
  | awk '{for (i=1;i<=NF;i++) if ($i=="from") print $(i+1)}' \
  | sort \
  | uniq -c \
  | sort -rn \
  | head -n 10
```

`sort -rn` sorts numerically in reverse, so the largest count is first. `head -n 10` limits the output. Building the pipeline in this order makes it obvious which stage introduced a problem.

### Illustrative intermediate output

After the `uniq -c` stage, illustrative output might be:

```text
      3 192.168.56.20
      1 192.168.56.21
      3 192.168.56.20
```

Seeing the same address twice proves that `sort` is missing. After adding it, the output becomes:

```text
      6 192.168.56.20
      1 192.168.56.21
```

These examples are constructed for teaching, not captured from a real system.

### When to replace a pipeline with one process

A five-stage pipeline creates five processes, each with its own buffers. A single `awk` program can perform selection, extraction, counting, and ranking with less overhead and no subshell issues:

```bash
awk '/Failed password/ {for (i=1;i<=NF;i++) if ($i=="from") c[$(i+1)]++}
     END {for (ip in c) printf "%6d %s\n", c[ip], ip}' auth.log \
  | sort -rn | head -n 10
```

This uses an associative array inside awk to count addresses. For a small log the difference is negligible; for a large log it can be significant. Pipelines remain valuable because each stage is simple and independently testable, which often matters more than raw speed in an audit script.

## 10. Pipeline safety rules

Four rules keep pipelines predictable in scripts.

First, enable `pipefail`. Without it, a failure in an early stage is invisible. This is part of strict mode, introduced in [[Bash-Script-Structure]].

Second, do not put state changes in a pipeline stage. A counter, an array update, or a variable assignment in the last stage happens in a subshell and is lost. Use process substitution or redirection instead, as shown in [[Bash-Loops]].

Third, avoid reading and writing the same file in one pipeline. ShellCheck warns about this with SC2094. A command such as `sort file > file` can truncate the input before `sort` reads it. Write to a temporary file and move it into place.

Fourth, be explicit about expected non-zero statuses. `grep` returning 1, `diff` returning 1, and `head` causing SIGPIPE upstream are normal outcomes that pipefail turns into failures. Wrap them in a condition or use a different tool. Section 3 covers the mechanism and [[Bash-Error-Handling]] shows how to distinguish a real difference from a real failure.

## References

- [GNU Bash Manual, "Pipelines"](https://www.gnu.org/software/bash/manual/bash.html#Pipelines) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [GNU Bash Manual, "The Set Builtin"](https://www.gnu.org/software/bash/manual/bash.html#index-set) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`pipe(7)` man page](https://man7.org/linux/man-pages/man7/pipe.7.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [`grep(1)`, `sort(1)`, `uniq(1)` man pages](https://www.gnu.org/software/coreutils/manual/html_node/uniq-invocation.html) - GNU project and Coreutils, current. Accessed 2026-11-25.
- [`awk(1)` man page](https://man7.org/linux/man-pages/man1/awk.1.html) - GNU awk project, current. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC2002: Useless cat"](https://www.shellcheck.net/wiki/SC2002) - ShellCheck contributors, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: Pipelines"](https://tldp.org/LDP/abs/html/pipelines.html) - Mendel Cooper, current. Accessed 2026-11-25.
- [POSIX Shell Command Language, "Pipelines"](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html#tag_18_09_02) - IEEE and The Open Group, IEEE Std 1003.1-2017, 2017. Accessed 2026-11-25.
