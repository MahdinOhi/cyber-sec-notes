---
title: Processes
aliases:
  - Linux processes
  - process management
tags:
  - linux
  - processes
  - internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Processes

> [!info]+ Key idea
>
> A process is an instance of a running program with its own address space, resources, and identity. Linux creates processes with fork or clone, loads programs with execve, and lets parents collect results with wait4, all through system calls.

## What a process is

When you run a command, the operating system creates a process: a running instance of a program together with everything it needs. That includes its virtual address space, its open files and sockets, its user and group identity, its signal handlers, its scheduling state, and its parent and child relationships. The kernel tracks all of this in a structure called `task_struct`.

A program is passive; a process is active. The same executable can have many processes, each with its own memory and resources. Understanding processes is central to both administration and security, because everything a user or attacker does happens inside one.

> [!note]+ Process versus thread
>
> A thread is a schedulable unit of execution that shares an address space with other threads in the same process. Linux implements processes and threads with the same kernel structure; the difference is how much they share. See [[Threads]].

## The process creation and execution sequence

Linux deliberately separates creating a process from running a new program. A shell that runs `ls` does not ask the kernel to "start ls" in one step. Instead it forks a child, optionally adjusts the child's resources, and then the child execs the new program. The parent waits for the result. This separation gives shells the ability to set up redirection and pipelines before the new program runs.

```mermaid
flowchart TD
    A["Parent shell is running"]
    B["fork creates a child with a copied address space and file table"]
    C["Parent may call wait4 and block"]
    D["Child adjusts descriptors directory and environment"]
    E["Child calls execve with path arguments and environment"]
    F["Kernel replaces the address space and loads the ELF image"]
    G["Dynamic loader maps shared libraries"]
    H["New program runs as the child process"]
    I["Program calls exit or exit_group with a status"]
    J["Parent wakes from wait4 and reads the status"]

    A --> B
    B --> C
    B --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
```

The diagram is worth reading slowly. After `fork`, the child is a near copy of the parent, including open file descriptors, so redirecting a descriptor in the child changes where the soon-to-run program writes. After `execve`, the old program's code and memory are gone, but the process identifier, identity, and most descriptors remain. That continuity is why output redirection works.

## The system calls involved

On x86-64, the relevant numbers are:

- `fork` 57 creates a child with a new address space that is a copy-on-write copy of the parent's.
- `vfork` 58 creates a child that shares the parent's address space until it execs or exits; it is mostly historical.
- `clone` 56 creates a child with flags controlling exactly which resources are shared, and is what thread libraries use.
- `clone3` 435 is the modern extensible version of `clone`.
- `execve` 59 replaces the current process image with a new program.
- `wait4` 61 waits for a child to change state and returns its status.
- `exit` 60 terminates the calling thread, while `exit_group` 231 terminates all threads in the process.
- `getpid` 39 returns the process identifier, and `gettid` 186 returns the thread identifier.

These numbers are x86-64 specific. On 32-bit x86, `fork` is 2 and `execve` is 11. On ARM64, `fork` is not a separate call, `clone` is 220, and `execve` is 221. See [[System-Calls]].

> [!note]+ Copy-on-write
>
> A naive `fork` would copy all of a parent's memory, which is wasteful. Linux uses copy-on-write: parent and child initially share the same physical pages, marked read-only. When either writes, a page fault triggers the kernel to copy that page. This makes `fork` fast and is safe because the two address spaces remain logically separate.

## A small C example

The following program demonstrates the classic fork-exec-wait pattern. It is deliberately short and prints the identifiers so the relationships are visible.

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>
#include <stdlib.h>

int main(void) {
    pid_t child = fork();
    if (child < 0) {
        perror("fork");
        return 1;
    }
    if (child == 0) {
        printf("child: pid=%d ppid=%d\n", getpid(), getppid());
        char *argv[] = { "echo", "from child", NULL };
        execvp("echo", argv);
        perror("execvp");
        _exit(127);
    }
    int status = 0;
    waitpid(child, &status, 0);
    printf("parent: child %d finished, status=%d\n", child, status);
    return 0;
}
```

`fork` returns zero in the child and the child's identifier in the parent, which is how the two branches are distinguished. `getpid` and `getppid` return the process and parent identifiers. `execvp` is a library wrapper around `execve` that searches `PATH`. If it succeeds, the child becomes the `echo` program and never returns; if it fails, `perror` prints the error and `_exit` ends the child. The parent calls `waitpid` (a library wrapper over `wait4`) and prints the status. Compile with `gcc fork_demo.c -o fork_demo` in a lab directory.

> [!warning]+ Illustrative output
>
> The exact identifiers and order of lines depend on scheduling. Do not memorise a particular output; observe that the child has a different process identifier and that the parent reports the child's status.

## Process identifiers and the process tree

Every process has a unique process identifier, abbreviated PID, and a parent process identifier, abbreviated PPID. Linux arranges processes as a tree. Process 1 is the init system started by the kernel, and every other process descends from it. When a parent exits before its children, those children are reparented to process 1 or to a subreaper.

```bash
# Show the current process and its parent
echo "shell pid is $$"
ps -o pid,ppid,user,stat,cmd -p $$

# Show the process tree from this shell upward
ps -o pid,ppid,comm -p $$ --forest

# Show process 1
ps -p 1 -o pid,comm,args

# Inspect a process through procfs
cat /proc/$$/status | head -n 12
```

The shell variable `$$` expands to the shell's process identifier. The `ps` option `-o` selects columns, and `--forest` shows the tree. Process 1 confirms the boot handoff described in [[Linux-Boot-Process]]. Reading `/proc/PID/status` shows live kernel data for that process, including its name, state, identifiers, memory usage, and thread count.

## Process states in brief

A process is not always running. It may be runnable, sleeping, stopped, or a zombie. Its current state appears in the `STAT` column of `ps` and in `/proc/PID/status`. States are examined fully in [[Process-States]]. The key idea here is that a process spends most of its life waiting for something: input, a timer, or a child.

## Observing process creation live

```bash
# Trace the fork and exec calls made by a shell command
strace -f -e trace=clone,fork,vfork,execve,wait4 /bin/sh -c 'echo traced' 2>&1 | head -n 25

# Watch processes appear and disappear in real time
ps -eo pid,ppid,stat,comm --sort=pid | tail -n 15

# Show all threads of a process
ps -L -p $$ -o pid,tid,stat,comm | head -n 10
```

The `strace` command with `-f` follows children and reports process-creation calls. This is the clearest way to see the abstract sequence as real kernel activity. The `ps -eo` command lists all processes sorted by identifier. The `ps -L` option lists threads of the given process, showing that threads have identifiers distinct from the process identifier.

## Security analysis

Processes are both the unit of legitimate work and the unit attackers manipulate. Malware commonly forks child processes, spawns shells, and uses `execve` to run tools. Security monitoring looks for unusual parent-child relationships, such as a web server process spawning a shell, or a document viewer launching a network tool. On Linux, process ancestry can be inspected through `/proc/PID/stat` and via audit events.

Privilege boundaries are attached to processes. Each has real and effective user identifiers, group identifiers, capabilities, and namespace memberships. A set-user-identifier (SUID) executable changes the effective identity of the process that runs it, which is why SUID binaries are a classic privilege-escalation target. Containers are processes isolated with namespaces and control groups, not separate kernels.

## Detection and remediation in a lab

A useful lab exercise is to record a baseline process list on a clean VM, introduce a harmless test process, and then compare. Detection consists of noticing the new process and its parent. Remediation consists of terminating it with a signal and identifying what started it so the cause can be removed. Never terminate processes on a system you do not own. See [[Signals-Linux]] for the relevant commands.

## Advanced topics

The kernel's scheduler treats processes and threads uniformly, and modern programs often use many threads. High-performance servers use pools of worker processes to avoid the cost of forking on every request. Container runtimes use `clone` with namespace flags and `pivot_root` to build isolated environments. Tracing tools such as `perf`, `ftrace`, and eBPF observe process behaviour at low overhead. Debuggers use the `ptrace` system call to stop a process and inspect its memory.

## Common misconceptions

A common misconception is that `fork` and `execve` are one operation. Another is that a child inherits a parent's memory forever; copy-on-write means the two diverge as soon as either writes. A third is that killing a parent kills its children; they are reparented, not terminated. A fourth is that a process equals a program; many processes can run one program, and one process can become many programs through `execve`.

## Related notes

See [[System-Calls]], [[Threads]], [[Process-States]], [[Process-Scheduling]], [[Signals-Linux]], [[Inter-Process-Communication]], and [[Linux-Boot-Process]].

## Process trees, groups and sessions

Processes do not exist in isolation; they are organised into trees, groups, and sessions. The tree is defined by parent-child relationships created by `fork`. A process group is a collection of processes that usually form a pipeline or a job, and it is identified by a process group identifier. A session is a collection of process groups, typically created when a user logs in and led by a session leader. Job control in a shell relies on these structures: when you press Control-C, the shell sends a signal to the foreground process group, so every member of a pipeline receives it.

```bash
# Show process identifier, parent, group and session for the shell
ps -o pid,ppid,pgid,sid,stat,comm -p $$

# Show the process tree around the current shell
ps -o pid,ppid,pgid,sid,stat,comm --forest -g $(ps -o sid= -p $$ | tr -d ' ') | head -n 20
```

The columns show the process identifier, parent, group, session, state, and command. Reading them reveals which processes belong together. This is useful during incident response because a malicious pipeline or a chain of spawned shells becomes visible as a group with an unusual parent.

## Identifiers, reuse and pidfd

Process identifiers are small integers allocated by the kernel and eventually reused. A program that stores a process identifier and uses it later can act on the wrong process if the original exited and the number was reassigned. This is a classic race condition and a security concern for supervisors. The `pidfd_open` system call, number 434 on x86-64, creates a file descriptor that refers to a specific process instance and remains valid even if the identifier is reused. Sending a signal through that descriptor with `pidfd_send_signal` avoids the race.

```bash
# Observe identifier allocation and the current maximum
cat /proc/sys/kernel/pid_max
echo "my pid: $$"

# Show a small process tree created by the shell
sh -c 'sleep 60 & echo "child pid: $!"; wait' &
wait
```

`pid_max` is the upper bound for identifiers. The small shell example prints a child identifier. In a long-running system, identifiers climb and wrap, which is why relying on a bare number is unsafe in robust automation.

## Orphans, zombies and reparenting

When a parent exits before its child, the child is reparented to process 1 or to a designated subreaper. This matters for daemons that spawn workers: if the supervisor dies, workers do not become uncontrolled, they gain a new parent that will reap them. A subreaper is a process that has opted to adopt orphans in its ancestry tree, which containers use to manage process lifecycles.

When a child exits, it becomes a zombie until its parent reaps it with `wait4`. The kernel keeps a small entry with the exit status. A parent that never calls wait accumulates zombies. The entry consumes almost no memory, but the process table slot is finite, so a malfunctioning parent can exhaust it.

```bash
# Show any zombies currently on the system
ps -eo pid,ppid,stat,comm | awk '$3 ~ /Z/ {print}' | head -n 10

# Show process 1 and its children
ps -o pid,ppid,stat,comm --ppid 1 | head -n 10
```

Finding zombies points to a buggy parent. The remedy is to fix the parent or, if it cannot be fixed, reparent the zombies so process 1 reaps them. In a lab you can observe this by writing a small program that forks a child and then sleeps instead of waiting.

## Observing creation with tracing and auditing

The strace tool shows fork and exec calls as they happen, which is the clearest way to learn the sequence. For persistent monitoring, the kernel audit framework can record process-creation events across the whole system. An audit rule on `execve` records the program path, the user, and the parent process for every execution, which is a foundation for detection engineering.

```bash
# Trace process creation for a simple shell command
strace -f -e trace=clone,fork,vfork,execve,wait4,exit_group /bin/sh -c 'echo observed' 2>&1 | head -n 25

# Check whether auditd is present and running
systemctl status auditd 2>/dev/null | head -n 8 || true
sudo auditctl -s 2>/dev/null | head -n 5 || true
```

The trace shows the calls and their return values. The audit commands report whether the audit daemon is active. If it is not installed, it can be added from the distribution repository in a lab. Audit rules are a defensive topic developed further in the logging notes later in this module.

## Security analysis continued

Process ancestry is a rich detection signal. A web server process spawning a shell is suspicious because web servers normally spawn worker processes, not interactive shells. A document viewer launching a network tool is suspicious for the same reason. These patterns are visible through parent-child relationships and the program path in `execve` events.

Memory-corruption exploits often end by spawning a shell through `execve`, so monitoring for shells with unusual parents is a high-value rule. Conversely, attackers try to break this detection by breaking the parent link or injecting into an existing process, which is why multiple signals should be correlated.

In an authorized lab, create a baseline of normal parent-child pairs on a clean VM, then run a harmless test that spawns a shell from an unrelated process and verify that the change is visible. Remediation is to remove the cause and restore the baseline.

## Summary and study path

Linux creates processes with `fork` or `clone`, replaces their image with `execve`, and lets parents collect results with `wait4`. Processes form trees, groups, and sessions, and their identifiers and relationships are observable through `/proc`, `ps`, tracing, and auditing. Continue with [[Threads]] for shared execution, [[Process-States]] for lifecycle conditions, and [[Process-Scheduling]] for how tasks receive CPU time.

## References

- [fork(2) — Linux manual page](https://man7.org/linux/man-pages/man2/fork.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [execve(2) — Linux manual page](https://man7.org/linux/man-pages/man2/execve.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [wait(2) — Linux manual page](https://man7.org/linux/man-pages/man2/wait.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [clone(2) — Linux manual page](https://man7.org/linux/man-pages/man2/clone.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ps(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [The Linux Programming Interface](https://man7.org/tlpi/) — Michael Kerrisk, current. Accessed 2026-11-25.
