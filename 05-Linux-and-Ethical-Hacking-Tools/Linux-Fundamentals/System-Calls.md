---
title: System Calls
aliases:
  - Syscalls
  - Linux system call interface
tags:
  - linux
  - kernel
  - syscalls
  - internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# System Calls

> [!info]+ Key idea
>
> System calls are the controlled entry points through which user programs request kernel services such as starting processes, opening files, reading and writing data, and mapping memory. On x86-64 the interface has stable numeric identifiers that differ on other architectures.

## What a system call is

A user program cannot open a disk file or send a packet by itself; those actions require privileged hardware access. Instead, the program executes a special instruction that transfers control to the kernel at a fixed, well-defined entry point. The kernel checks the request, performs the operation, and returns a result. This mechanism is a system call, often shortened to syscall.

System calls are the boundary described in [[Kernel-Space-and-User-Space]]. They are more fundamental than library functions: a function such as `printf` is implemented in user space and eventually calls `write` for output. Programs normally reach syscalls through the C library, which supplies wrapper functions and places arguments in the required registers.

## How a call travels

The path from a program to the kernel and back involves several steps.

```mermaid
flowchart TD
    P["User program calls library function such as fopen"]
    W["Library wrapper places syscall number and arguments in registers"]
    I["syscall instruction switches CPU to kernel mode"]
    D["Kernel dispatcher validates number and arguments"]
    H["Kernel handler performs the operation"]
    R["Handler returns a result or negative error code"]
    B["CPU returns to user mode and library returns to program"]

    P --> W --> I --> D --> H --> R --> B
```

The diagram shows that the library wrapper is still user space; only the instruction at the centre changes privilege. The dispatcher uses the syscall number to pick a handler from a table. Arguments are passed in registers on x86-64 rather than on the stack, which is why there is a limit on how many arguments a syscall can take. A return value of zero or positive usually means success; a negative value encodes an error, which the library converts into the standard error variable.

## Program execution: fork, exec and wait

The most important sequence for understanding how Linux runs programs combines three calls. `fork` creates a child process by duplicating the caller. `execve` replaces a process's address space with a new program. `wait4` lets a parent collect a child's exit status. The shell uses exactly this sequence every time you run a command.

```mermaid
flowchart TD
    A["Shell process running"]
    B["fork creates a child with a copy of the address space"]
    C["Parent calls wait4 and blocks"]
    D["Child calls execve with a program path arguments and environment"]
    E["Kernel loads new program image and maps libraries"]
    F["Child executes program instructions"]
    G["Child calls exit with a status code"]
    H["Parent wakes from wait4 and reads the status"]

    A --> B
    B --> C
    B --> D
    D --> E
    E --> F
    F --> G
    G --> H
```

This split design is powerful. Between `fork` and `execve`, a child can change file descriptors, working directory, and environment, which is how shells implement redirection and pipelines. On x86-64, `fork` is 57, `clone` is 56, `vfork` is 58, `execve` is 59, `wait4` is 61, `exit` is 60, and `exit_group` is 231. The `clone3` call, number 435, is the modern, extensible interface used by thread libraries. These details are expanded in [[Processes]].

## File and descriptor calls

Files and devices are accessed through a small set of calls. `open` (2) opens a path and returns a file descriptor. `openat` (257) is the newer relative-path variant and is what modern libraries use. `read` (0) reads bytes from a descriptor, `write` (1) writes bytes, and `close` (3) releases the descriptor. `lseek` (8) changes the file offset, `dup2` (33) duplicates a descriptor onto a specific number, and `pipe` (22) creates a pair of connected descriptors. These calls are the basis of [[File-Descriptors]] and the standard streams.

## Memory calls

`brk` (12) extends or shrinks the program's heap by moving a break address. `mmap` (9) maps a region of virtual memory, either anonymous or backed by a file, and `munmap` (11) removes a mapping. `mprotect` (10) changes a region's permissions. These calls underpin heap allocation, shared libraries, and memory-mapped files, and are examined in [[Memory-Management]] and [[Virtual-Memory]]. On 32-bit x86 the older `mmap2` call with number 192 is used, and on ARM64 `mmap` is 222; these differences are why user programs call library wrappers.

## Stable x86-64 numbers and architecture differences

The table lists common calls with their x86-64 numbers. The 32-bit x86 and ARM64 columns show that the same operation has different identifiers on different architectures. Blank entries mean the call is not provided under that name on that platform.

| Call | Purpose | x86-64 | i386 32-bit | ARM64 or generic |
|---|---|---:|---:|---:|
| read | Read from a descriptor | 0 | 3 | 63 |
| write | Write to a descriptor | 1 | 4 | 64 |
| open | Open a path | 2 | 5 | not provided; use openat |
| close | Close a descriptor | 3 | 6 | 57 |
| lseek | Change file offset | 8 | 19 | 62 |
| mmap | Map memory | 9 | 90 or mmap2 192 | 222 |
| mprotect | Change mapping permissions | 10 | 125 | 226 |
| munmap | Remove a mapping | 11 | 91 | 215 |
| brk | Change heap break | 12 | 45 | 214 reserved but not wired on arm64 |
| rt_sigaction | Install a signal handler | 13 | 174 | 134 |
| rt_sigprocmask | Block or unblock signals | 14 | 175 | 135 |
| ioctl | Device control | 16 | 54 | 29 |
| readv | Vectored read | 19 | 145 | 65 |
| writev | Vectored write | 20 | 146 | 66 |
| pipe | Create a pipe | 22 | 42 | use pipe2 59 |
| dup2 | Duplicate a descriptor | 33 | 63 | use dup3 24 |
| getpid | Get process identifier | 39 | 20 | 172 |
| socket | Create a socket | 41 | 359 | 198 |
| connect | Connect a socket | 42 | 362 | 203 |
| accept | Accept a connection | 43 | 363 | 202 |
| sendto | Send on a socket | 44 | 365 | 206 |
| recvfrom | Receive on a socket | 45 | 367 | 207 |
| clone | Create a child with flags | 56 | 120 | 220 |
| fork | Duplicate the process | 57 | 2 | not provided |
| vfork | Fork with shared address space | 58 | 190 | not provided |
| execve | Replace the program image | 59 | 11 | 221 |
| exit | Terminate the process | 60 | 1 | 93 |
| wait4 | Wait for a child | 61 | 114 | 260 |
| kill | Send a signal | 62 | 37 | 129 |
| uname | Get kernel information | 63 | 122 | 160 |
| fcntl | File control | 72 | 55 | 25 |
| getcwd | Get working directory | 79 | 183 | 17 |
| chdir | Change working directory | 80 | 12 | 49 |
| mkdir | Create a directory | 83 | 39 | use mkdirat 34 |
| futex | Fast user-space locking | 202 | 240 | 98 |
| tgkill | Send a signal to a thread | 234 | 270 | 131 |
| openat | Open relative to a directory | 257 | 295 | 56 |
| seccomp | Install a call filter | 317 | 353 | 277 |
| clone3 | Extensible clone | 435 | 435 | 435 |

> [!note]+ Verify numbers before using them
>
> Numbers are stable for a given architecture's ABI but are not universal. The ARM64 values above were checked against the kernel's generic `include/uapi/asm-generic/unistd.h` table and are accurate for arm64. Where a call is marked not provided, the C library implements the operation using a different call, such as `openat`, `pipe2`, `dup3`, or `mkdirat`. Treat this table as a reference for common x86-64 calls and verify against the kernel source for any other architecture.

## Observing system calls

```bash
# Trace all system calls made by a short command
strace /bin/echo hello 2>&1 | head -n 25

# Trace only file-related calls
strace -e trace=openat,read,write,close /bin/cat /etc/hostname 2>&1 | head -n 20

# Trace process creation made by a shell command
strace -f -e trace=clone,fork,vfork,execve,wait4 /bin/sh -c 'echo child' 2>&1 | head -n 30

# Count and summarise calls instead of printing each one
strace -c /bin/ls /tmp >/dev/null 2>strace_summary.txt 2>&1 || true
cat strace_summary.txt 2>/dev/null | head -n 15
```

The `strace` command attaches to a program and reports each system call with arguments and return value. The `-e trace=` option limits output to selected calls, and `-f` follows child processes. The `-c` option produces a summary table with call counts and time spent. Reading such a trace is the most direct way to see the interface in action. If `strace` is missing, install it in the lab with the package manager.

> [!warning]+ Illustrative output
>
> Exact traces depend on the dynamic loader, library version, and architecture. Do not reproduce invented traces in a report; capture real output from the lab VM and label it accordingly.

## Security analysis

Because every privileged action passes through syscalls, the interface is a natural control point. A seccomp filter can deny specific calls, which is how sandboxes reduce a compromised process's options. Mandatory access control systems check permissions inside kernel handlers. Auditing frameworks can record selected calls for later investigation. Conversely, attackers need syscalls to spawn shells, open sockets, and write files, so exploit payloads are built from them, and security monitoring looks for unusual sequences such as a web server calling `execve` on a shell.

Kernel vulnerabilities often arise when a handler fails to validate an argument from user space. A classic bug class is a missing bounds check that lets a program pass a pointer to kernel memory or an out-of-range length. The fix belongs in the shared handler, which is why kernel patches are high priority.

## Advanced topics

Modern kernels add extensible calls so that new options do not require new numbers; `clone3` and `openat2` are examples. The vDSO and vsyscall mechanisms provide fast paths for calls that need no privilege change. Tracing frameworks such as ftrace, perf, and eBPF can observe calls with less overhead than ptrace-based tools. Container runtimes combine seccomp filters with namespaces and capabilities to shape the interface available to a process.

## Common misconceptions

A common misconception is that every library function maps to one system call. Many are implemented entirely in user space, and some system calls have several library wrappers. Another is that system-call numbers never change; they are stable within an architecture's ABI but differ across architectures. A third is that system calls are the same as functions in the kernel source; the numbers index a dispatch table of handlers, which in turn call internal kernel functions.

## Related notes

See [[Kernel-Space-and-User-Space]], [[Processes]], [[File-Descriptors]], [[Memory-Management]], and [[Signals-Linux]]. Seccomp and auditing are covered in the security controls notes later in this module.

## How to read a system-call trace

A trace is the clearest evidence of the interface in action. Reading it well takes a little practice. Each line reports the call name, its arguments as the tracer could interpret them, and the return value. A return of zero often means success for calls such as `open`, while `read` and `write` return a byte count. A return of -1 with an error name such as ENOENT or EACCES indicates failure. Calls that block show a waiting period before returning.

```bash
# Trace a short command and annotate mentally each line
strace -tt -e trace=openat,read,write,close /bin/echo trace_demo 2>&1 | head -n 20

# Trace with relative timestamps to see where time is spent
strace -r -e trace=read,write /bin/cat /etc/hostname 2>&1 | head -n 15

# Follow a shell that forks and execs a child
strace -f -e trace=clone,execve,wait4,exit_group /bin/sh -c 'echo child' 2>&1 | head -n 25
```

The `-tt` option prefixes each line with a timestamp. `-r` shows the time elapsed since the previous call. `-f` follows children. When reading a trace, focus first on the sequence of operations rather than every argument. For an `execve`, identify the program path. For a socket call, identify the family and type. For file calls, identify the path and flags.

> [!warning]+ Illustrative output
>
> Trace lines vary with library versions, architecture, and kernel configuration. Record real output from your lab instead of reproducing a memorised trace.

## Calling conventions and ABIs

The system-call number is passed in a register, and arguments are passed in a fixed set of registers defined by the architecture's application binary interface. On x86-64 a syscall takes up to six arguments in registers, which is why calls needing more data pass a pointer to a structure. The C library provides wrappers that place values correctly, which is why application code uses function names rather than raw numbers.

On 32-bit x86, older calls used the `int 0x80` mechanism, which was slower, while newer systems used `sysenter`. On ARM64, the `svc` instruction is used. The generic syscall table used by ARM64 and several other architectures assigns different numbers from x86-64, and some calls are absent because the C library implements them through newer ones. These differences are why the numeric table in this note is architecture specific and why portable programs never hard-code numbers.

## Seccomp and filtering

The `seccomp` system call, number 317 on x86-64 and 277 on the generic ARM64 table, installs a filter that decides which calls a process may make. A filter is a small program in a restricted language that examines the call number and arguments. Browsers use seccomp to limit what a compromised renderer can do, and container runtimes use it to narrow the kernel interface exposed to workloads.

```bash
# Check whether seccomp is enabled for the current process
grep -i seccomp /proc/self/status

# Look at seccomp mode in a process's status
grep -E '^(Name|Seccomp)' /proc/self/status
```

The `Seccomp` field reports the mode. A value of 0 means no filter, 1 means strict mode, and 2 means a filter is installed. Checking it is a quick way to see whether a sandbox is active.

## Common errors and their meanings

Beginners often misinterpret syscall errors. EACCES means permission denied, which may come from file modes or mandatory access control. ENOENT means a path component did not exist. EPERM means the operation is not permitted, often because privilege is missing. EBADF means a bad file descriptor, usually one already closed. EAGAIN means an operation would block and the descriptor is non-blocking. ENOMEM indicates allocation failure. Knowing these codes turns a confusing tool failure into a specific diagnosis.

```bash
# Demonstrate a few errors safely in the lab
ls /definitely_missing_lab_file 2>&1 | head -n 2
python3 -c 'import os; 
try:
    os.open("/definitely_missing_lab_file", os.O_RDONLY)
except OSError as e:
    print(e.errno, e.strerror)'
```

The Python snippet prints the numeric errno and its text, which corresponds to the value returned by the kernel through the library wrapper.

## Summary and study path

System calls are the controlled gateway between user programs and the kernel. The x86-64 numbers used throughout this textbook are stable for that ABI but differ on other architectures. Process creation, file access, and memory mapping all pass through this interface. Continue with [[Processes]] for the fork-exec-wait sequence, [[File-Descriptors]] for the file calls, and [[Kernel-Space-and-User-Space]] for the privilege boundary.

## References

- [syscalls(2) — Linux manual page](https://man7.org/linux/man-pages/man2/syscalls.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux source: arch/x86/entry/syscalls/syscall_64.tbl](https://github.com/torvalds/linux/blob/master/arch/x86/entry/syscalls/syscall_64.tbl) — Linux kernel community, current. Accessed 2026-11-25.
- [Linux source: include/uapi/asm-generic/unistd.h](https://github.com/torvalds/linux/blob/master/include/uapi/asm-generic/unistd.h) — Linux kernel community, current. Accessed 2026-11-25.
- [strace(1) — Linux manual page](https://man7.org/linux/man-pages/man1/strace.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [seccomp(2) — Linux manual page](https://man7.org/linux/man-pages/man2/seccomp.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [The Linux Programming Interface, chapter on system calls](https://man7.org/tlpi/) — Michael Kerrisk, current. Accessed 2026-11-25.
- [fork(2), execve(2), wait(2) — Linux manual pages](https://man7.org/linux/man-pages/man2/fork.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
