---
title: File Descriptors
aliases:
  - file descriptors explained
  - fd table
tags:
  - linux
  - files
  - internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# File Descriptors

> [!info]+ Key idea
>
> A file descriptor is a small integer that a process uses to refer to an open file, socket, pipe, or device. The kernel keeps a per-process table mapping these integers to kernel objects, so the same calls work for many kinds of resource.

## What a file descriptor is

When a program opens a file, the kernel does not hand back a pointer to memory. It returns a small non-negative integer called a file descriptor. Later calls such as `read`, `write`, and `close` take that integer. The kernel looks it up in the process's descriptor table and finds the corresponding open file object, which in turn points to the underlying resource.

This indirection is the practical meaning of "everything is a file" on Linux. A regular file, a terminal, a pipe, a socket, and a device are all reached through descriptors and the same calls. A program often does not need to know which kind it has.

## The system calls involved

On x86-64:

- `open` (2) opens a path and returns a descriptor. `openat` (257) is the newer form that resolves relative paths against a directory descriptor.
- `read` (0) reads bytes from a descriptor, and `write` (1) writes bytes.
- `close` (3) releases a descriptor so the number can be reused.
- `lseek` (8) changes the offset of a seekable descriptor.
- `dup` (32) duplicates a descriptor onto the lowest free number, and `dup2` (33) duplicates it onto a chosen number. `dup3` (292) is the newer variant.
- `pipe` (22) creates two connected descriptors for a pipe.
- `fcntl` (72) performs operations such as changing flags.
- `select` (23), `poll` (7), and `epoll` allow a program to watch several descriptors for readiness.

On ARM64, `openat` is 56, `read` is 63, `write` is 64, `close` is 57, `dup3` is 24, and `pipe2` is 59. See [[System-Calls]].

## The standard descriptors

Every process starts with three descriptors already open.

| Number | Name | Usual destination |
|---:|---|---|
| 0 | Standard input | Keyboard or input stream |
| 1 | Standard output | Terminal or output stream |
| 2 | Standard error | Terminal or error stream |

These are conventions, not kernel rules, but they are followed almost universally. Shell redirection works by changing what these numbers refer to. See [[Standard-Input]], [[Standard-Output]], and [[Standard-Error]].

## How the kernel tracks descriptors

The kernel keeps three related structures. The descriptor table is a per-process array indexed by the integer; each slot points to an open file description. The open file description records the current offset, access mode, and status flags. It points to the inode or other object representing the actual resource. Multiple descriptors can refer to the same open file description, which is why `dup2` can make two numbers share an offset.

This design explains several behaviours. After a `fork`, the child inherits copies of the parent's descriptor table that point to the same open file descriptions, so parent and child share file offsets. After `execve`, descriptors normally survive, which is how redirection set up before exec affects the new program. Descriptors can be marked close-on-exec so they are automatically closed, which is important for avoiding accidental leakage of sensitive handles into child programs.

## Inspecting descriptors

```bash
# List descriptors of the current shell
ls -l /proc/self/fd

# Show where each descriptor points
for fd in /proc/self/fd/*; do printf '%s -> ' "$fd"; readlink "$fd"; done

# Count open descriptors for a process
ls /proc/self/fd | wc -l

# Show the descriptor limit for the current shell
ulimit -n

# Trace the open and close calls of a command
strace -e trace=openat,read,write,close /bin/cat /etc/hostname 2>&1 | head -n 15
```

The `/proc/PID/fd` directory contains a symbolic link for each open descriptor. `readlink` shows the target path or socket identifier. Counting entries gives a quick open-descriptor count. `ulimit -n` prints the soft limit. The `strace` line shows the calls that create, use, and release descriptors. These are read-only observations.

> [!warning]+ Illustrative output
>
> Descriptor numbers and targets depend on the process and the shell. Record real output from your lab rather than reproducing invented values.

## Redirection and duplication

Redirection is implemented with `dup2`. When a shell runs `command > output.txt`, it opens the file, then duplicates that descriptor onto number 1 in the child before calling `execve`. The program writes to descriptor 1 and never knows it is writing to a file. The pipeline `producer | consumer` creates a pipe and connects the producer's descriptor 1 to the write end and the consumer's descriptor 0 to the read end.

```bash
# Redirect output and error to different files
/bin/ls /nonexistent_lab_path > /tmp/lab_out.txt 2> /tmp/lab_err.txt

# Merge error into output
/bin/ls /nonexistent_lab_path > /tmp/lab_both.txt 2>&1

# Inspect the results
echo 'stdout file:'; cat /tmp/lab_out.txt
echo 'stderr file:'; cat /tmp/lab_err.txt
rm -f /tmp/lab_out.txt /tmp/lab_err.txt /tmp/lab_both.txt
```

The first command sends standard output and standard error to separate files. The second uses `2>&1`, which duplicates descriptor 1 onto descriptor 2, so errors travel with normal output. Order matters: `2>&1 > file` behaves differently from `> file 2>&1`. This is a classic source of confusion.

## Security analysis

Descriptors are powerful capabilities. Possessing a descriptor to a file allows access even if the file's path is later renamed or its permissions change, because the descriptor refers to the underlying object. Passing a descriptor to an untrusted child can leak access. SUID programs are especially careful to close descriptors before running user-supplied code, and the close-on-exec flag exists for this purpose.

File descriptor exhaustion is a denial-of-service condition. If a process opens files without closing them, it eventually reaches its limit and further opens fail with the error "too many open files." Attackers intentionally trigger this against services. Defences include raising limits carefully, auditing code for leaks, and monitoring descriptor counts.

An attacker may also use `/proc/PID/fd` to reopen a descriptor of another process with permission, which is why file permissions and process ownership matter. Container runtimes restrict access to these directories as part of isolation.

## Advanced topics

The `sendmsg` system call can pass a file descriptor to another process through a Unix domain socket using the `SCM_RIGHTS` control message, which lets a privileged service grant a specific connection to a worker without broader access. `epoll` scales to large numbers of descriptors and underlies high-performance servers. The `close_range` call, number 436 on x86-64, closes many descriptors efficiently. The `pidfd_getfd` call can duplicate a descriptor from another process, subject to permission checks, and is relevant to both debugging and security research.

## Common misconceptions

A common misconception is that a file descriptor is a file name; it is an index into a table. Another is that closing one descriptor invalidates all references; other descriptors pointing to the same open file description remain valid. A third is that descriptors are inherited across `execve` automatically in every case; they are unless marked close-on-exec, and many runtimes set that flag.

## Related notes

See [[Standard-Input]], [[Standard-Output]], [[Standard-Error]], [[System-Calls]], [[Inter-Process-Communication]], and [[Processes]].

## The three-structure model in detail

The kernel's descriptor machinery has three layers, and understanding them explains behaviours that otherwise seem strange. The descriptor table is an array owned by a process; index numbers are the integers programs see. Each occupied slot points to an open file description, which records the current offset, the access mode, status flags, and any asynchronous notification settings. The open file description points to the inode or socket object representing the resource.

Because two descriptors can point to the same open file description, they share an offset. A `dup` or `dup2` call creates exactly this situation. After a `fork`, the child's table is a copy whose slots point to the same open file descriptions as the parent's, so a write in the child advances the offset seen by the parent. After `execve`, descriptors survive unless the close-on-exec flag is set, which is why a shell can set up redirection before launching a program.

```bash
# Demonstrate shared offsets between parent and child
python3 -c '
import os
r, w = os.pipe()
pid = os.fork()
if pid == 0:
    os.close(r)
    os.write(w, b"from child\n")
    os._exit(0)
os.close(w)
print(os.read(r, 100).decode().strip())
os.waitpid(pid, 0)
'
```

This example uses a pipe rather than a file, but the same description sharing applies. The child writes through its descriptor and the parent reads through theirs. The kernel coordinates the two ends.

## Descriptor limits and exhaustion

Each process has a soft and hard limit on the number of open descriptors. The soft limit is enforced and can be raised up to the hard limit by the process. Exhaustion produces an error often seen as "too many open files", and it can stop a service from accepting connections because a socket needs a descriptor.

```bash
# Show soft and hard descriptor limits
ulimit -n
ulimit -Hn

# Show current usage for the shell
ls /proc/self/fd | wc -l

# Show system-wide limits
cat /proc/sys/fs/file-max
cat /proc/sys/fs/file-nr
```

`ulimit -n` reports the soft limit and `-Hn` the hard limit. Counting `/proc/self/fd` gives current usage. `file-nr` reports allocation system-wide. Raising limits is a common fix for busy servers, but a leak should be found and fixed rather than hidden by a larger limit.

## Non-blocking descriptors and readiness

A descriptor can be marked non-blocking with the `O_NONBLOCK` flag through `fcntl`. Reads and writes then return immediately with an error indicating that the operation would wait, rather than suspending the process. A program combines non-blocking descriptors with `select`, `poll`, or `epoll` to watch many of them efficiently. This is how high-performance servers handle thousands of connections in one thread.

```bash
# Show epoll and eventfd entries in a process's descriptors
ls -l /proc/self/fd 2>/dev/null | grep -E 'anon_inode|socket' | head -n 10

# Show the poll limit for the system
cat /proc/sys/fs/epoll/max_user_watches 2>/dev/null || true
```

Descriptors backed by kernel objects appear as `anon_inode` entries. These checks are read-only. Understanding that descriptors can represent readiness sources as well as files broadens the mental model considerably.

## Descriptor passing and privilege separation

Passing a descriptor over a Unix domain socket transfers a reference to the same open file description. This supports a powerful security pattern: a privileged process opens a sensitive resource and passes only that descriptor to an unprivileged worker, which can then use the resource without ever having the privilege to open it. The worker receives a capability-like handle rather than broad access.

```bash
# Look for Unix sockets that may be used for descriptor passing
ss -xl | head -n 10

# Show a service's descriptor table if permitted
sudo ls -l /proc/1/fd 2>/dev/null | head -n 10 || true
```

Reading process 1's descriptors requires privilege and may still be restricted. The pattern is worth understanding because it appears in container runtimes, display servers, and privileged helpers.

## Security analysis continued

Descriptors are capabilities in practice. Holding one grants access to the underlying object regardless of later path changes or permission changes. This is why passing descriptors to untrusted children is dangerous and why the close-on-exec flag exists. File descriptor exhaustion is a denial-of-service vector, and unexpected descriptors in a process can reveal a leak or an injected handle.

An analyst inspects `/proc/PID/fd` to see what a process can reach. A network service with a descriptor to a sensitive file it should not need is a finding. A baseline of expected descriptors per service makes anomalies visible. Remediation involves closing unnecessary descriptors, setting close-on-exec consistently, and fixing leaks.

## Summary and study path

A file descriptor is an integer indexing a per-process table that points to an open file description and ultimately to a resource. This model unifies files, pipes, sockets, and devices and underpins redirection and privilege separation. Continue with [[Standard-Input]], [[Standard-Output]], [[Standard-Error]], [[System-Calls]], and [[Inter-Process-Communication]].

## Descriptors in shells and pipelines

A shell creates pipelines entirely with descriptors and processes. For `producer | consumer`, it creates a pipe with two descriptors, forks two children, and in each child uses `dup2` to connect the appropriate pipe end to descriptor 1 or 0. It then closes the unused ends so that end-of-file is detected correctly when a process exits. If a child keeps a copy of the write end open, the reader will never see end-of-file and will hang, which is a classic bug in pipeline implementations.

```bash
# Trace descriptor manipulation for a simple pipeline
strace -f -e trace=pipe2,dup2,close,execve /bin/sh -c 'echo hello | cat' 2>&1 | head -n 30
```

The trace shows the pipe creation, duplication onto the standard descriptors, closing of unused ends, and execution of each program. Reading it once makes shell pipelines clear at the system-call level.

## Filesystem event monitoring with descriptors

The `inotify` API provides a descriptor that reports filesystem events. A program creates an inotify instance, adds watches on directories, and reads events from the descriptor. This is how tools watch for configuration changes and how some security agents detect file modification. Because events arrive on a descriptor, they can be integrated into a poll or epoll loop alongside sockets.

```bash
# Show inotify limits for the current user
cat /proc/sys/fs/inotify/max_user_watches
cat /proc/sys/fs/inotify/max_user_instances

# Watch a lab directory for a few seconds if inotifywait is installed
timeout 3 inotifywait -q /tmp 2>/dev/null || echo 'inotifywait not installed'
```

`inotifywait` is part of the inotify-tools package and may not be installed; the fallback handles that. Reading the limits is safe. Inotify is a practical example of a kernel service exposed entirely through a descriptor.

## Eventfd, timerfd and signalfd

The kernel exposes several event sources as descriptors. `eventfd` provides a counter that can be read or written and used for signalling between threads or with an event loop. `timerfd` turns a timer into a descriptor that becomes readable when it expires. `signalfd` turns signals into readable descriptors. Together they let a program handle time, signals, and cross-thread events through one readiness mechanism.

```bash
# Look for these kernel-provided descriptors in a running service
sudo ls -l /proc/1/fd 2>/dev/null | grep -i anon_inode | head -n 10 || true
```

Entries labelled `anon_inode` often include these special descriptors. Understanding that a descriptor need not refer to a file on disk is essential for reading `/proc/PID/fd` correctly.

## Security analysis continued

Descriptors are a form of authority. A program holding a descriptor can use it even after the path is renamed or permissions are tightened. This is useful for safe file updates, where a program opens a file, writes a replacement, and renames it, and dangerous when a descriptor leaks to an untrusted process. The close-on-exec flag prevents accidental inheritance across `execve`, and careful review of `fork` and `exec` code prevents deliberate leakage.

File descriptor exhaustion is both a reliability and a security issue. A leak can be triggered remotely by opening many connections, so servers set limits and monitor descriptor counts. Detection compares current counts against a baseline and looks for processes holding unusual descriptors, such as a web server with a descriptor to a sensitive file.

## Summary continued

Descriptors unify access to files, pipes, sockets, devices, and kernel event sources. They are created by `open` and friends, duplicated by `dup2`, inherited across `fork`, and observable through `/proc/PID/fd`. Continue with [[Standard-Input]], [[Standard-Output]], [[Standard-Error]], [[System-Calls]], and [[Inter-Process-Communication]].

## References

- [open(2) — Linux manual page](https://man7.org/linux/man-pages/man2/open.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [dup(2) — Linux manual page](https://man7.org/linux/man-pages/man2/dup.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [fcntl(2) — Linux manual page](https://man7.org/linux/man-pages/man2/fcntl.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [bash(1) — Linux manual page, redirection section](https://man7.org/linux/man-pages/man1/bash.1.html) — GNU Project, current. Accessed 2026-11-25.
- [The Linux Programming Interface](https://man7.org/tlpi/) — Michael Kerrisk, current. Accessed 2026-11-25.
