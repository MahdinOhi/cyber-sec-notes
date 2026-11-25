---
title: Process and Thread Fundamentals in the Operating System
aliases:
  - Process and Thread Fundamentals OS
  - Process Fundamentals
tags:
  - operating-system-security
  - process-security
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process and Thread Fundamentals in the Operating System

> [!info]+ Key idea
>
> A process is a running instance of a program with its own address space and resources, while a thread is a unit of execution inside a process that shares that address space. Understanding the difference is the foundation of process security, because isolation protects processes from each other but not threads from each other.

## Introduction

When you start a program on a computer, the operating system does not simply run the file. It creates a controlled environment in which the program can execute. That environment is called a process. A process is an instance of a computer program that is being executed, together with the state needed to run it. The program itself is passive data stored on disk. The process is active: it has memory, open files, a current position in the code, and a set of permissions.

This distinction matters for security. A single program file can be started many times, producing many independent processes. Each process has its own memory and its own identity. The operating system uses that identity to decide what the process may read, write, and execute. If one process is compromised, the operating system tries to stop the attacker from reaching the others.

A thread is a smaller unit of execution inside a process. A process with a single thread executes one sequence of instructions. A process with multiple threads executes several sequences at the same time. All threads in the same process share the same memory address space and the same set of process-wide permissions. This sharing makes threads fast to create and cheap to communicate with, but it also means a flaw in one thread can affect every other thread in the process.

This note builds the vocabulary used throughout the Process Security chapter. It explains what processes and threads are, how the operating system represents them, and why the distinction matters for attacks and defences. Later notes expand on creation, states, scheduling, credentials, and isolation.

## What a Process Contains

A process is not just code. It is a collection of resources that the kernel manages as one unit. Understanding these parts helps you understand what an attacker gains when they control a process and what a defender must protect.

The main components of a process are:

- The address space. This is the set of virtual memory pages the process can access. It includes the program code, global variables, the heap, the stack, and mapped libraries. The address space is private to the process in a normal setup. Another process cannot read it without a special request.
- The program code and data. The code is the executable instructions. The data includes constants and global variables that have a fixed location in memory.
- The heap. This is memory allocated during runtime, for example when a program calls `malloc` in C or creates objects in high-level languages. The heap grows and shrinks while the program runs.
- The stack. Each thread has its own stack. The stack stores function call frames, local variables, and return addresses. It grows and shrinks as functions are called and return.
- Register values and program counter. The program counter, also called the instruction pointer, points to the next instruction to execute. Registers hold the current working values of the CPU for that thread.
- Open file descriptors or handles. These are references to files, sockets, pipes, and devices the process has opened. They are the gateway for input and output.
- Security attributes. These include the user and group identity, privileges, and (on Windows) the access token. They decide what the process may do.
- Process metadata. This includes the process identifier, the parent process identifier, scheduling information, and accounting data.

An easy analogy is a container at a shipping port. The container holds everything the worker needs. The worker is the thread. The container is the process. Multiple workers can share one container, but each container is sealed from the next.

## Processes versus Threads

The difference between a process and a thread comes down to what is shared and what is private. This distinction is central to security analysis.

| Property | Process | Thread |
|---|---|---|
| Address space | Private to the process | Shared with sibling threads |
| File descriptors | Owned by the process | Shared with sibling threads |
| Security credentials | Owned by the process | Inherited from the process |
| Stack | One per process by default | One private stack per thread |
| Registers and program counter | Held per thread | Held per thread |
| Scheduling unit | Not scheduled directly | The unit the scheduler dispatches |
| Cost of creation | Higher | Lower |
| Cost of communication | Higher, needs interprocess communication | Lower, shared memory is direct |

The table shows why threads are efficient and why they are dangerous. Two threads can read and write the same variable without any special mechanism. That makes communication fast. But if two threads change the same data at the same time, the result depends on timing. This is a race condition (a bug where the outcome depends on the order of events), explored in [[Race-Conditions]]. From a security point of view, a race condition inside a privileged process can let an attacker change a value between the moment it is checked and the moment it is used.

In Linux, the kernel does not sharply distinguish processes and threads at the lowest level. Both are represented by a task structure. A thread is simply a task that shares its address space and other resources with another task. The `clone` system call (a kernel service that creates a new task) can be told which resources to share and which to copy. When `clone` is called with the flag to share memory, the result is what we call a thread. When it is called without that flag, the result is what we call a process. This is why Linux threads are sometimes called lightweight processes.

On Windows, processes and threads are separate kernel objects managed by the process manager. A process owns one or more threads. The process object holds the address space and the access token. Each thread object holds its own stack, registers, and scheduling state.

## Kernel Representation

The kernel needs a data structure to track every task. On Linux this structure is called the task descriptor or `struct task_struct`. It lives in kernel memory and is never directly visible to user programs. It contains, among many other fields:

- The process state, such as running, sleeping, or stopped. See [[Process-States-and-Lifecycle-OS]].
- The process identifier and thread group identifier. See [[Process-Identifiers]].
- A pointer to the memory descriptor that describes the address space.
- A pointer to the credentials structure that holds user and group identities. See [[Process-Credentials-Process]].
- A list of open file descriptors.
- Scheduling fields such as priority and the time slice remaining.
- A pointer to the parent task and a list of child tasks. See [[Parent-and-Child-Processes]].
- A signal table describing how signals are handled. See [[Signals-OS]].

Because this structure is in kernel memory, a user program cannot edit it directly. It can only change it through system calls. That restriction is a security boundary. A bug that lets a user program read or write kernel memory is a serious vulnerability, because it breaks the boundary between user mode and kernel mode.

Windows uses a similar design with an executive process object and executive thread objects. These objects are managed by the object manager (the Windows kernel component that names and protects kernel objects). User programs refer to them through handles (integer-like references that name kernel objects). The kernel validates each handle before allowing an operation.

## Modes of Execution

Modern CPUs support at least two privileged modes. User mode is the restricted mode in which ordinary applications run. Kernel mode is the privileged mode in which the operating system kernel runs. Code in kernel mode can execute any instruction and access any memory. Code in user mode cannot.

The CPU switches between modes through a controlled entry point. On Linux this happens through system calls (a controlled mechanism that lets user code request kernel services). On Windows it happens through the native system call interface and interrupts. Each transition is a chance for the kernel to check the request.

This split is the hardware foundation of process isolation. Even if a process is malicious, it cannot directly read another process's memory, because the memory management unit (the hardware that translates virtual addresses to physical addresses and checks permissions) enforces the boundary. It must ask the kernel, and the kernel applies the access-control policy.

> [!note]+
>
> A process running in user mode may still hold powerful credentials. Credentials decide what the kernel allows. Mode decides what the hardware allows. Both layers matter. A root process is still a user-mode process and still cannot bypass the memory management unit.

## The Process Lifecycle in Brief

Every process moves through a series of states. It is created, becomes ready to run, runs on a CPU, may wait for an event, and finally exits. The kernel tracks these transitions and reclaims resources when the process ends.

The following diagram shows the core lifecycle. Each node has an identifier and each label is quoted. This diagram is deliberately simple; [[Process-States-and-Lifecycle-OS]] adds detail.

```mermaid
flowchart TD
    A["Program on disk"] --> B["fork creates child"]
    B --> C["exec loads new program"]
    C --> D["Ready state"]
    D --> E["Running on CPU"]
    E --> F["Waiting for event"]
    F --> D
    E --> G["Exited"]
    G --> H["Parent reaps child"]
```

The diagram shows that creation and loading are separate steps on Unix-like systems. `fork` duplicates a process and `exec` replaces its program. This separation is the basis of many security controls, discussed in [[Fork-and-Exec-OS]]. On Windows, creation is handled by `CreateProcess`, which combines these steps.

When a process exits, it does not vanish immediately. It enters a zombie state (a state where the process has ended but its entry remains until the parent collects its exit status). The parent must call `wait` or an equivalent. If the parent fails to do so, the entry remains and consumes a small amount of kernel memory. See [[Process-States-and-Lifecycle-OS]].

## Practical Inspection

The best way to understand processes is to look at them. Linux exposes process information through the `/proc` filesystem (a virtual filesystem that reports kernel data as files). Windows exposes it through Task Manager, PowerShell cmdlets, and the Windows API.

On Linux, start by listing processes:

```bash
ps -eo pid,ppid,user,stat,comm
```

This command uses `ps` (process status utility) with options: `-e` selects every process, `-o` chooses the output columns, `pid` is the process identifier, `ppid` is the parent process identifier, `user` is the effective user, `stat` is the state, and `comm` is the command name. The expected result is a table, one row per process. The column `STAT` shows letters such as `R` for running, `S` for sleeping, and `Z` for zombie.

To inspect a single process in detail:

```bash
cat /proc/self/status
```

The path `/proc/self` always refers to the current process. The file `status` reports the process name, state, identifiers, user and group identifiers, memory usage, and capability sets. Reading it needs no special privilege for your own process. Reading another user's process may be restricted by kernel settings. See [[Linux-proc-Process]].

On Windows, the equivalent is a PowerShell command:

```powershell
Get-Process | Select-Object Id, ProcessName, Path
```

`Get-Process` returns process objects. `Select-Object` keeps the identifier, name, and executable path. The path field is useful because it shows where the executable lives. An executable running from a temporary folder is a common warning sign. See [[Windows-Process-PowerShell]].

> [!warning]+
>
> Do not terminate processes you do not own on a production system. Ending a critical system process can crash the machine. Practice only in a virtual machine or an isolated lab.

## Security Relevance

Why does a security student need this detail? Three reasons.

First, access control is applied to processes, not to files in the abstract. When a program reads a file, the kernel checks the credentials of the process making the request. If an attacker can make a trusted process perform the read, the attacker inherits that process's authority. This is the idea behind many process injection attacks, discussed in [[Process-Injection-Concepts]].

Second, process boundaries are the main unit of containment. Sandboxes, containers, and application isolation all rely on separating processes. When that separation fails, one compromised program can reach others. [[Process-Isolation]] explains the mechanisms that keep the boundary strong.

Third, monitoring is built on process data. Detection tools collect process creation events, command lines, parent-child relationships, and memory operations. Without a clear mental model of what a process is, the telemetry is hard to interpret. [[Process-Tree-Analysis]] and [[EDR-Telemetry]] build on this foundation.

Common misconceptions are worth naming. A process identifier is not a security token; it is a label. An attacker cannot gain privilege by guessing a process identifier alone, but a weak permission on a process handle can allow interference. A thread is not a separate process; it shares memory, so an infected thread can read every secret in the process. A program name is not proof of identity; an attacker can copy a trusted name. Name-based trust is the subject of [[Process-Masquerading]].

## Advanced Perspective

At the advanced level, the process model connects to hardware and to the kernel design. The memory management unit maps each process's virtual addresses to physical memory through page tables (data structures that record the mapping and permissions for each page). Switching from one process to another requires changing the active page tables, an operation called a context switch. See [[Context-Switching]]. The kernel must also save and restore registers and flush or tag translation caches so that the new process does not see stale address mappings.

The cost of a context switch is why threads are attractive. Threads share page tables, so switching between threads of the same process avoids the expensive page table change. This performance benefit explains why modern applications use thread pools and asynchronous runtimes. It also explains why attackers like to live inside a legitimate process: running as a thread of a trusted process avoids creating a new process that monitoring tools would log.

Security researchers study the process model to find weaknesses in isolation. Spectre and Meltdown, two families of hardware side-channel attacks published in 2019, showed that speculative execution (a CPU optimisation that runs instructions before it is certain they are needed) can leak data across isolation boundaries despite correct software checks. The response involved both microcode updates and kernel changes such as kernel page-table isolation. This history teaches an important lesson: process isolation is a cooperation between hardware and software, and a flaw in either layer can weaken it.

## Summary

A process is a running program plus its resources. A thread is a unit of execution inside a process. Processes are isolated from each other by virtual memory and credentials. Threads share memory and credentials, which makes them fast but risky. The kernel represents tasks in protected structures and changes them only through system calls. Inspection through `/proc`, `ps`, and PowerShell makes the model visible. Everything else in this chapter builds on these ideas.

## References

- [Processes and Threads (Windows) — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/procthread/processes-and-threads) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: process management](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [clone(2) — Linux manual page](https://man7.org/linux/man-pages/man2/clone.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [ps(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [Get-Process — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: Process Injection, T1055](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-25.
