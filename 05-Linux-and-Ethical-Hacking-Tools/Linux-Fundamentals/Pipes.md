---
title: Pipes in the Shell
aliases:
  - Shell Pipes
  - Pipeline
tags:
  - linux
  - shell
  - process
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Pipes in the Shell

> [!info]+ Key idea
>
> A pipe connects the standard output of one process to the standard input of another through a kernel-managed byte stream. The shell creates all stages of a pipeline first, wires their file descriptors together, and runs each stage in its own process, which is why pipelines are powerful and why variables changed inside them do not persist.

## Introduction and purpose

Pipes are one of the defining ideas of Unix. Instead of building one large program that does everything, you build small programs that do one thing well and connect them. A pipeline such as `cat /var/log/syslog | grep error | wc -l` passes data through three programs, each transforming it, and produces a count. This composability is a major reason the command line remains productive decades after its invention.

A pipe is not a file on disk and not a shell-only trick. It is a kernel object with a read end and a write end, created by the `pipe` system call. Data written to the write end can be read from the read end in order, and the kernel buffers it between the two processes. The shell's `|` operator arranges this wiring automatically as part of command execution.

Pipes matter everywhere in cybersecurity tooling: analysts pipe scan output into filters, attackers combine commands to extract data, and defenders build pipelines for log analysis. They also have subtle consequences for buffering, exit status, and process scope, which are explained here and in [[Command-Execution]], [[Redirection]], [[Exit-Codes]], and [[Background-Processes]].

## How a pipeline is built

When the shell sees `command1 | command2`, it performs several steps:

1. It parses the line into two simple commands separated by a pipeline operator.
2. It calls `pipe` to create a kernel pipe with a read file descriptor and a write file descriptor.
3. It forks a child for each command.
4. In the first child, it uses `dup2` to make the pipe's write descriptor become standard output, then closes the unused descriptors and calls `execve` for command1.
5. In the second child, it makes the pipe's read descriptor become standard input, then execs command2.
6. The parent closes its copies of the pipe descriptors and waits for the children to finish.

The result is a one-way stream. Anything command1 writes to standard output goes into the pipe and can be read by command2 on standard input. Standard error is not redirected by `|` unless explicitly requested, which is why error messages often appear on the terminal even when output is piped.

Because each stage runs in a forked child, variables changed inside a pipeline do not affect the parent shell. This is the explanation for the classic puzzle:

```bash
count=0
printf 'a\nb\n' | while read -r line; do count=$((count+1)); done
echo "$count"
```

Illustrative output:

```text
0
```

The `while` loop runs in a subshell, so the increment is lost. Newer Bash versions offer `lastpipe` to run the last element in the current shell under certain conditions, but relying on it reduces portability. The usual fix is to avoid the pipeline by redirecting input into the loop:

```bash
count=0
while read -r line; do count=$((count+1)); done < <(printf 'a\nb\n')
echo "$count"
```

Illustrative output:

```text
2
```

Process substitution, described in [[Redirection]], creates a pipe-like file descriptor without a subshell around the loop.

## Practical: using pipelines

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

Count lines containing a pattern:

```bash
grep -c 'root' /etc/passwd
```

An equivalent pipeline:

```bash
grep 'root' /etc/passwd | wc -l
```

Both produce the same number, but the first is more efficient because grep counts internally. Prefer built-in options when available, as discussed in [[Command-Execution]].

Sort and count unique values:

```bash
cut -d: -f7 /etc/passwd | sort | uniq -c | sort -rn
```

Illustrative output:

```text
     20 /usr/sbin/nologin
     12 /bin/bash
      3 /bin/false
```

Each stage receives the previous stage's standard output. `cut` extracts shells, `sort` groups identical values, `uniq -c` counts them, and the final `sort -rn` sorts numerically in reverse order.

Send standard error into the pipe as well:

```bash
grep -R 'pattern' /etc 2>&1 | less
```

The `2>&1` duplication sends error output to the same place as standard output before the pipe is set up. Ordering matters; see [[Redirection]] for why `2>&1` must come after the redirection it copies.

View and save output simultaneously:

```bash
cat /var/log/syslog | tee /tmp/syslog-copy.txt | grep -i error
```

`tee` writes its input to a file and also to standard output, so the pipeline continues. This is useful for preserving evidence while filtering.

Use a pipe in a lab-only analysis of a generated file:

```bash
seq 1 10 | awk '$1 % 2 == 0'
```

Illustrative output:

```text
2
4
6
8
10
```

This generates numbers and filters even ones, demonstrating a simple producer-consumer pipeline.

> [!warning]+ Authorized use only
>
> Practise pipelines on local files in a lab VM. Do not pipe data from systems you are not authorized to access, and avoid sending sensitive logs to unencrypted destinations. Use generated data for tests.

## Buffering and its effects

A pipe is a byte stream with a finite kernel buffer, typically 64 KiB on Linux. If the writer produces data faster than the reader consumes it, the writer blocks until space is available. If the reader is faster, it blocks waiting for data. This flow control is automatic and is one reason pipelines handle large files without loading everything into memory.

Buffering in the programs themselves causes visible effects. Standard output is line-buffered when connected to a terminal but fully buffered when connected to a pipe. This is why a program printing progress messages may appear to produce no output when piped: the messages sit in the buffer until it fills or the program exits. Tools such as `stdbuf` can change this:

```bash
stdbuf -oL tail -f /var/log/syslog | grep -i sshd
```

The `-oL` option forces line buffering so each line is flushed immediately. This is useful when following logs through a pipeline.

Another consequence is that a pipeline can finish before all data is processed if the reader exits early. For example:

```bash
seq 1 1000000 | head -3
```

`head` exits after three lines, closing the read end. The writer receives SIGPIPE on its next write and terminates. Bash reports the pipeline's status as that of the last command, so this normally appears successful. This is a useful behaviour for large-data searches but can mask errors in earlier stages. [[Exit-Codes]] covers `pipefail`, which makes any stage's failure visible.

## Exit status of pipelines

By default, the exit status of a pipeline is the status of its last command. If earlier stages fail, the failure is discarded. Consider:

```bash
nonexistent_command | echo done
```

Illustrative output:

```text
done
```

The shell reports success because `echo` succeeded, even though the first command was not found. This is dangerous in scripts. Enable `pipefail`:

```bash
set -o pipefail
nonexistent_command | echo done
echo "status: $?"
```

Illustrative output:

```text
done
status: 127
```

Now the pipeline reports the rightmost non-zero status. This is why strict-mode scripts use `set -euo pipefail`, as introduced in [[Shell-Scripts-Introduction]].

## Named pipes

A named pipe, or FIFO, is a pipe with a pathname in the filesystem. It can be created with:

```bash
mkfifo /tmp/mypipe
```

One process writes to it and another reads from it:

```bash
echo "hello" > /tmp/mypipe
cat < /tmp/mypipe
```

If you run these in the wrong order, the first blocks until a reader opens the FIFO. This blocking behaviour is expected: a pipe has no storage beyond its buffer and requires both ends to be open. Named pipes are used in scripts and service integration where anonymous shell pipes are insufficient. They appear as `p` in `ls -l` output.

Named pipes have security implications. A FIFO in a world-writable directory can be used to intercept data if a privileged process writes to a predictable path. Prefer private directories with restrictive permissions, and remove FIFOs when no longer needed with `rm`.

## Security analysis

Pipes are involved in several security scenarios:

- Command injection often relies on chaining commands with `|` so that attacker input controls a later stage. Quoting and validation prevent this.
- The `|&` operator in Bash sends standard error as well as standard output into the next stage, which can leak error details containing paths or credentials if the pipeline output is shared.
- `tee` writes data to a file with default permissions, which may be too permissive for sensitive logs. Use `umask` or explicit permissions.
- A pipeline's status hides earlier failures unless `pipefail` is set, which can cause automation to report success after partial failure.
- Monitoring pipelines may capture secrets present in command output, so their destinations must be protected.

Detection and hygiene commands:

```bash
shopt -p lastpipe
set -o | grep pipefail
find /tmp -type p -ls 2>/dev/null
```

Checking `pipefail` in scripts is a good audit practice. Finding unexpected FIFOs in shared directories can reveal interception attempts. Review scripts for unquoted variables near pipe characters. [[Privilege-Escalation-Misconfigurations]] and [[Shell-Scripts-Introduction]] discuss the broader context.

## Advanced: pipe internals and performance

The `pipe` system call returns two file descriptors: one open for reading and one for writing. The shell's `dup2` system call then duplicates these onto descriptors 0 and 1 in the child processes. This is the same file descriptor manipulation used for redirection, described in [[Redirection]]. Because the descriptors refer to the same kernel pipe object, closing a duplicate does not close the underlying pipe until all references are gone.

A pipeline of N commands creates N-1 pipes and N processes. The kernel schedules them concurrently, so a slow reader naturally throttles a fast writer through the buffer. This is efficient and avoids temporary files, but it means all stages run at once and share CPU and memory. Very long pipelines can be harder to debug because errors from intermediate stages may be hidden.

Performance can sometimes be improved by replacing several pipeline stages with a single `awk` or Python program. Each external command in a pipeline requires a fork and exec, as described in [[Command-Execution]], while a single process can perform multiple transformations in memory. This matters in log-processing workloads with large volumes. As always, measure before optimising.

Another advanced detail is that Bash creates pipeline elements in subshells, including builtins. Thus even a builtin such as `read` in a pipeline runs in a child. Zsh and other shells differ in some cases, which affects portability of scripts that rely on variable changes inside pipelines.

## Common mistakes and misconceptions

Expecting a variable changed inside a pipeline to persist is wrong because stages run in child processes.

Assuming standard error is piped is wrong; `2>&1` is needed to include it.

Assuming a pipeline succeeds if the last command succeeds is wrong unless `pipefail` is set.

Forgetting that a reader closing early sends SIGPIPE to the writer can hide errors.

Using a pipeline where a single tool option would do, such as `grep | wc -l` instead of `grep -c`, wastes processes.

## Pipelines and process groups

In an interactive shell, every stage of a pipeline belongs to the same process group. This is why pressing Ctrl-C terminates all stages at once: the terminal driver sends SIGINT to the foreground process group, not to a single process. [[Job-Control]] explains process groups and [[Signals-Linux-Job]] explains signal delivery. A pipeline can therefore be suspended and resumed as a unit with Ctrl-Z and `bg`.

```bash
cat /etc/passwd | grep bash | wc -l
# press Ctrl-Z here
jobs -l
```

Illustrative output:

```text
[1]+  Stopped                 cat /etc/passwd | grep bash | wc -l
```

The job appears as one entry even though three processes exist. Sending a signal to the job's process group reaches all three. Using a PID would reach only one, which is why job specifications are useful interactively.

## Replacing pipelines with single processes

Pipelines are elegant but not always efficient. Each stage requires a fork and an exec, as described in [[Command-Execution]], and data is copied through the pipe buffer. For large inputs, a single process that performs all transformations in memory is often faster. Compare:

```bash
cat file | grep -v '^#' | awk '{print $1}' | sort | uniq -c
```

with:

```bash
awk '!/^#/ {count[$1]++} END {for (k in count) print count[k], k}' file
```

Both produce a count of first fields excluding comments, but the second uses one process. The first is more readable when each step is familiar; the second is faster on large files. Choosing between them is a trade-off between clarity and performance that should be informed by measurement. [[Regular-Expressions]] covers the patterns used by grep and awk.

## Pipelines in scripts and error handling

A pipeline in a script should be written with `pipefail` so failures in early stages are visible, as described in [[Exit-Codes]]. Without it, a script can report success when the first stage failed and later stages processed nothing. A robust pattern is:

```bash
set -euo pipefail
grep 'error' /var/log/syslog | wc -l > /tmp/error-count.txt
```

If grep finds no matches it exits with status 1, which under pipefail makes the pipeline fail. If a no-match is expected and acceptable, use `|| true` deliberately or use awk instead. Silently adding `|| true` to everything disables the protection. [[Shell-Scripts-Introduction]] discusses strict mode.

Another scripting consideration is that each pipeline stage runs in a subshell in Bash, so variable assignments do not persist. The workaround using process substitution was shown earlier. When a script needs to accumulate a result while reading data, prefer redirecting input into a `while` loop rather than piping into it.

## Named pipes in automation

A named pipe is useful when two processes must communicate but cannot be started in the same pipeline, for example when one is a long-running service. Create it with `mkfifo` in a private directory:

```bash
mkdir -p /tmp/labfifo
chmod 700 /tmp/labfifo
mkfifo /tmp/labfifo/input
```

One process writes, another reads:

```bash
printf 'hello\n' > /tmp/labfifo/input &
cat /tmp/labfifo/input
```

Illustrative output:

```text
hello
```

The writer blocks until a reader opens the FIFO, so start it in the background or in a separate terminal. FIFOs in world-writable directories can be abused to intercept data, so use a directory that only the intended users can access. [[Privilege-Escalation-Misconfigurations]] discusses symlink and FIFO attacks.
## Summary

A pipe is a kernel byte stream that carries standard output from one process to standard input of another. The shell builds pipelines by creating pipes, forking stages, and duplicating file descriptors before exec. Because stages are separate processes, variable changes do not persist, buffering affects output timing, and exit status reports only the last stage unless pipefail is enabled. Understanding these mechanics makes pipelines predictable and scriptable.

## References

- [pipe(7) — Linux manual page](https://man7.org/linux/man-pages/man7/pipe.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [pipe(2) — Linux manual page](https://man7.org/linux/man-pages/man2/pipe.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [dup2(2) — Linux manual page](https://man7.org/linux/man-pages/man2/dup2.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [stdbuf(1) — Linux manual page](https://man7.org/linux/man-pages/man1/stdbuf.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [mkfifo(1) — Linux manual page](https://man7.org/linux/man-pages/man1/mkfifo.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
