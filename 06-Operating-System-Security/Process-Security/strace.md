---
title: strace for Process and System Call Analysis
aliases:
  - strace
tags:
  - operating-system-security
  - process-security
  - linux-tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# strace for Process and System Call Analysis

> [!info]+ Key idea
>
> `strace` records the system calls a process makes and the signals it receives. Because every kernel service is reached through system calls, `strace` shows exactly how a program interacts with the operating system.

## Introduction

A system call is the controlled entry from user mode into the kernel, introduced in [[Process-and-Thread-Fundamentals-OS]]. Reading source code tells you what a program is supposed to do. Tracing system calls tells you what it actually does, including the behaviour of libraries and the kernel's responses.

`strace` uses the kernel's ptrace facility to observe another process. It can start a program and trace it from the first instruction, or attach to an existing process. Its output is a list of calls with arguments and return values.

This note explains how `strace` works, its important options, how to read its output, and how to use it safely. It also covers limitations and alternatives such as `ltrace` and eBPF tools. All examples use harmless commands in an isolated lab.

## Basic Usage

The simplest form runs a command and traces it:

```bash
strace /bin/echo hello
```

The expected output is a series of system call lines on standard error, followed by the word `hello` on standard output. Each line has the form `name(arguments) = return_value`. A typical sequence includes `execve`, `openat`, `read`, `write`, and `exit_group`.

### Choosing Calls

Tracing everything produces a lot of output. Filter by call name:

```bash
strace -e trace=openat,read,write,close /bin/cat /etc/hostname
```

`-e trace=` selects the listed calls. The expected output shows only those calls. This is much easier to read. Use `strace -c` for a summary count of calls by type.

Common families include `file`, `process`, `network`, `signal`, and `memory`. The special value `all` restores full tracing.

```bash
strace -c /bin/ls > /dev/null
```

The expected output is a table with columns for call name, count, time, and errors. `-c` counts calls and reports time spent.

### Following Children

By default `strace` traces only the program it starts. Add `-f` to follow children created by fork, clone, or exec:

```bash
strace -f -e trace=execve,fork,clone /bin/sh -c 'echo lab'
```

`-f` follows child processes. The expected output includes the shell's exec and the child's exec with process identifiers in the line prefix. This is useful for understanding shell behaviour. See [[Fork-and-Exec-OS]].

### Attaching to a Process

```bash
strace -p 1234
```

`-p` attaches to the process with the given identifier. Press Control-C to detach without terminating the target. Attaching requires permission: the tracer and target normally need the same user identity, or the tracer needs `CAP_SYS_PTRACE`. Yama ptrace scope may add restrictions. See [[Process-Permissions]].

> [!warning]+
>
> Attaching to a process pauses it briefly and can change timing. Avoid attaching to critical services on production systems. Use a lab.

## Reading the Output

A line such as:

```text
openat(AT_FDCWD, "/etc/hostname", O_RDONLY|O_CLOEXEC) = 3
```

means the program asked the kernel to open a file relative to the current working directory, with read-only and close-on-exec flags. The kernel returned descriptor number 3. A returned descriptor is a success; a negative value such as `-1 ENOENT` is an error with a named cause.

A line such as:

```text
--- SIGCHLD {si_signo=SIGCHLD} ---
```

reports a signal delivery. This connects directly to [[Signals-OS]].

A line such as:

```text
write(1, "hello\n", 6) = 6
```

shows a write to standard output of six bytes, and the kernel reports six bytes written. Short writes are possible, so the return value matters.

Useful options for readability:

- `-o file` writes output to a file instead of standard error.
- `-s N` sets the maximum string length displayed. The default truncates long strings.
- `-tt` adds timestamps with microseconds.
- `-T` shows time spent in each call.
- `-yy` prints protocol-specific details for sockets and paths for descriptors.
- `-k` adds a call stack, if supported.

## Security Uses

Observing file access. Trace a program to see which configuration files and libraries it reads. Unexpected paths may indicate tampering or a search-order problem.

Observing process creation. Trace with `-f -e execve,fork,clone` to see exactly what a script launches. This reveals living-off-the-land behaviour that a process listing would miss.

Observing network setup. Trace `socket`, `connect`, and `bind` calls to see how a program establishes communication. See [[IPC-OS]].

Observing credential changes. Trace `setuid`, `setgid`, and `capset` to understand privilege transitions. See [[Privilege-Escalation-Process]].

Understanding malware behaviour safely. In an isolated lab, tracing a sample reveals its system call pattern without executing it on a real network. This is a standard malware-analysis technique, covered more deeply in `10-Malware-Analysis/`.

Verifying security controls. Trace a program inside a seccomp sandbox and observe blocked calls returning errors. See [[Seccomp-Process]].

## How strace Works

`strace` calls `ptrace` to attach to a target. On each system call entry and exit, the kernel stops the traced process and notifies the tracer. `strace` reads the call number and arguments from registers, converts them to names and values, then resumes the target.

This design has a cost. A traced process runs much slower because every call causes two stops. Timing-sensitive behaviour may change, which is why a race that appears only under tracing needs careful interpretation.

The output depends on kernel and library versions. A call present in one kernel may not exist in another. Architecture matters too because system call numbers differ. Record the version when documenting a trace.

## The Tracing Diagram

```mermaid
flowchart TD
    A["Tracer starts"] --> B["Attach with ptrace"]
    B --> C["Target executes system call"]
    C --> D["Kernel stops target"]
    D --> E["Tracer reads call and arguments"]
    E --> F["Tracer resumes target"]
    F --> G["Kernel performs call"]
    G --> H["Kernel stops target on return"]
    H --> I["Tracer reads return value"]
    I --> F
```

The diagram shows that tracing inserts stops at entry and exit. This explains both the detail of the output and the performance cost.

## Common Mistakes and Misconceptions

`strace` does not show function calls inside a program. It shows system calls. For library calls, use `ltrace`. For deeper analysis, use a debugger.

A missing call does not mean the action did not happen. A library may cache a result, or the kernel may perform the work inside another call.

Tracing changes timing. A program that behaves differently under `strace` may be reacting to the slowdown rather than hiding something. Confirm findings with a second method.

## Additional Lab Exercise

In an isolated Linux virtual machine, trace a harmless shell command that starts a child. Use `-f` and filter to `execve` and `clone`. Identify each exec and note the arguments. Next, trace a program that reads a file and confirm the `openat` and `read` sequence. Finally, run `strace -c` on a command and compare counts. Clean up output files.

## Comparison with Other Tools

`ltrace` traces library calls and is useful when the program logic matters more than kernel interaction.

`perf` uses performance counters and is better for profiling many events with low overhead.

eBPF tools such as `bpftrace` can trace system calls across many processes with less disruption, because they run programs in the kernel rather than stopping each process. They need privilege and a recent kernel.

Audit rules record selected system calls for security monitoring. Unlike `strace`, audit is designed for continuous collection. See [[Linux-proc-Process]] and [[EDR-Telemetry]].

## Historical Background

`strace` originated in the 1990s on Linux and was inspired by similar tracing tools on Unix systems. It became a standard debugging utility because it required no special kernel patches and no cooperation from the program being traced. System administrators used it to diagnose why an application failed to open a file or connect to a service.

Security practitioners adopted it for behavioural analysis. Tracing a suspicious program revealed which files it touched and which addresses it contacted, which was valuable before endpoint agents were common. Malware analysts still use it as a quick first look, though they pair it with safer isolated environments.

The tool has been ported and extended over time. Support for threads, timestamps, stack traces, and decoding of socket details was added gradually. Modern alternatives such as eBPF tools provide lower-overhead tracing across many processes, but `strace` remains useful because it is simple and available almost everywhere.

## Interpreting Errors

A return value of `-1` with an error name is often the most informative part of a trace. `ENOENT` means the path did not exist. `EACCES` means permission was denied. `EPERM` means the operation was not permitted, which may be the result of a security policy such as seccomp. `EINTR` means the call was interrupted by a signal, which is normal in signal-heavy programs.

A sequence of failed calls can reveal the program's search strategy. A program trying several library paths and failing until one succeeds shows how dynamic loading resolves a name. That pattern is relevant to DLL or library search-order issues.

When a trace ends with `exit_group(0)`, the program finished normally. When it ends with a signal such as `SIGSEGV`, it crashed. The calls immediately before the crash often identify the cause.

## Common Mistakes and Misconceptions

Tracing a set-user-identification program may be restricted or may cause the program to drop privilege. The dumpable flag, described in [[Process-Permissions]], often prevents an ordinary user from attaching.

Output on standard error can mix with the program's own error messages. Use `-o` to keep the trace separate.

A call shown as successful does not guarantee the intended outcome. A `read` may return fewer bytes than requested, and a `write` may be partial. Always inspect the return value.

## Additional Lab Exercise

In an isolated Linux virtual machine, trace a harmless program that reads a configuration file. Use `-e trace=file` to see path resolution. Then trace the same program as a different user so that a permission denial occurs, and observe the `EACCES` result. Next, run `strace -f -e trace=execve` on a shell script and list every program launched. Clean up output files.

## Defensive Checklist

- Use `-f` when tracing anything that may create children.
- Filter with `-e trace=` to keep output readable.
- Use `-o` to separate trace data from program output.
- Record kernel and tool versions with any saved trace.
- Attach to production processes only with authorisation.
- Confirm important findings with a second telemetry source.
- Prefer audit rules for continuous security monitoring.

## Limitations and Alternatives

`strace` stops the target at every system call boundary, which makes it slow. A program that normally finishes in a second may take much longer. This rules it out for continuous monitoring of busy systems.

It also sees only the system call interface. A program that performs work in user space, such as parsing data or computing a hash, leaves no trace. Decisions made inside libraries are invisible unless they lead to a system call.

For library-level detail, `ltrace` intercepts dynamic library calls. For low-overhead system-wide tracing, eBPF programs run in the kernel and avoid stopping each process. For long-term security records, audit rules and endpoint agents are the right tools.

## Defensive Checklist

- Trace in an isolated lab unless the investigation is authorised on a live host.
- Use `-f` for anything that can create children.
- Filter calls with `-e trace=` to keep output readable.
- Save output with `-o` and record timestamps with `-tt`.
- Read return values, not just call names.
- Confirm findings with a second telemetry source.
- Use audit or eBPF for continuous collection.

## Building a Trace Report

A useful trace report includes the command traced, the tool version, the kernel version, the user identity, and the options used. It then summarises the important calls in order, with return values and any errors. Finally, it states what the trace proves and what it does not prove.

Avoid pasting thousands of raw lines into a report. Select the segment that answers the question. A short extract with context is more useful to a reviewer than a complete log that hides the signal.

When a trace is used as evidence, record how it was collected and where the output was stored. Traces can contain sensitive data such as file paths, environment variables, and network addresses. Handle them according to your organisation's data policy.

## Comparing Trace and Audit Data

A trace is detailed but short. Audit data is selective but continuous. Use `strace` to understand how a specific program behaves; use audit rules to record selected events over weeks or months. The two are complementary.

When an audit rule reports a suspicious call, a trace in a lab can reproduce the sequence and explain it. When a trace reveals a suspicious pattern, an audit rule can be written to watch for it across the fleet. This loop between detailed analysis and broad monitoring is a core detection-engineering practice.

## Common Mistakes and Misconceptions Revisited

A system call that returns an error may still have side effects. A `connect` that fails after a timeout did attempt the network. A `write` that returns a short count wrote part of the data. Read the whole line before judging success.

Tracing a multi-threaded process without `-f` misses calls made by other threads. Add `-f` whenever the target may use threads. The thread identifier appears in the prefix of each line, so thread behaviour can be separated.

## Key Takeaways

System calls are the boundary between a program and the kernel, so tracing them reveals real behaviour rather than intended behaviour.

Return values matter as much as call names. Errors explain why a program took a different path.

Tracing changes timing and requires privilege. Confirm important findings with audit data or endpoint telemetry.

## Final Note on Scope

Every example in this note uses harmless commands. Attaching to arbitrary processes outside an authorised investigation is not appropriate. Keep tracing practice inside a disposable lab, and treat saved traces as sensitive data because they may contain paths, arguments, and network addresses.

## Summary

`strace` reports the system calls and signals of a process. Start a program with `strace command`, filter with `-e trace=`, follow children with `-f`, and attach with `-p`. Read lines as call, arguments, and return value. Security uses include observing file access, process creation, network setup, credential changes, and sandbox effects. Tracing uses ptrace, adds overhead, and changes timing, so confirm important findings with a second source.

## References

- [strace(1) — Linux manual page](https://man7.org/linux/man-pages/man1/strace.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [strace official documentation](https://strace.io/docs/) — strace project. Accessed 2026-11-25.
- [ptrace(2) — Linux manual page](https://man7.org/linux/man-pages/man2/ptrace.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [syscalls(2) — Linux manual page](https://man7.org/linux/man-pages/man2/syscalls.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [signal(7) — Linux manual page](https://man7.org/linux/man-pages/man7/signal.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [Yama — Linux kernel documentation](https://www.kernel.org/doc/Documentation/security/Yama.txt) — Linux Kernel Organization. Accessed 2026-11-25.
- [bpftrace documentation](https://bpftrace.org/) — bpftrace project. Accessed 2026-11-25.
- [MITRE ATT&CK: T1055 Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-25.
