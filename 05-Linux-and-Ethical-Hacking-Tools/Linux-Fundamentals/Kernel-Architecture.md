---
title: Kernel Architecture
aliases:
  - Linux kernel architecture
  - kernel design internals
tags:
  - linux
  - kernel
  - internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Kernel Architecture

> [!info]+ Key idea
>
> The Linux kernel is a monolithic kernel organised into cooperating subsystems: process management, memory management, the virtual filesystem, networking, scheduling, and device drivers, all reached through a system-call interface and supported by architecture-specific code.

## Scope of this note

[[Linux-Kernel]] introduces the kernel's role and history. This note looks inside it at the major subsystems and how they connect. [[Linux-Architecture]] gives the whole-system view, and [[Kernel-Space-and-User-Space]] explains the privilege boundary. Read those first if the layer model is unfamiliar.

## Monolithic with modular extension

Linux is monolithic in the sense that core services execute in one privileged address space and call each other directly through function calls. This is efficient: a filesystem can ask the block layer for a disk block without a message round trip. The trade-off is that a fault in any subsystem can bring down the kernel.

Linux softens this with loadable kernel modules, which let drivers and filesystems be inserted at runtime. The kernel image can therefore remain small while support for many devices is available on demand. Modules are covered in [[Kernel-Modules]]. The kernel is also highly configurable at build time: hundreds of options decide which features and drivers are compiled in.

## The subsystem map

```mermaid
flowchart TD
    SC["System call interface and dispatcher"]
    PM["Process management and task structures"]
    SCH["Scheduler"]
    MM["Memory management and page tables"]
    VFS["Virtual filesystem layer"]
    BLK["Block layer and I/O scheduler"]
    NET["Networking stack and netfilter"]
    DRV["Device drivers"]
    IPC["Interprocess communication"]
    TIME["Timers and clocksource"]
    ARCH["Architecture specific layer"]

    SC --> PM
    SC --> MM
    SC --> VFS
    SC --> NET
    SC --> IPC
    SC --> TIME
    PM --> SCH
    VFS --> BLK
    NET --> DRV
    BLK --> DRV
    MM --> DRV
    SCH --> ARCH
    MM --> ARCH
    DRV --> ARCH
```

The system-call dispatcher at the top is the entrance for user requests. Each subsystem has a clear responsibility and exposes internal interfaces to the others. Architecture-specific code at the bottom hides differences between x86-64, ARM64, and other processors.

## Process management

The kernel represents every schedulable entity with a structure named `task_struct`. It contains the process state, identifiers, parent and child links, scheduling fields, a pointer to the memory descriptor, open file table, signal handlers, credentials, and namespace memberships. The kernel keeps a table of pointers to these structures so it can find any task by its process identifier.

Process creation is split between `fork` (57 on x86-64), `clone` (56), and `execve` (59). `fork` copies a task, `clone` creates one with fine-grained sharing flags for threads, and `execve` replaces an address space with a new program. Termination calls include `exit` (60) and `exit_group` (231), and parents reap children with `wait4` (61). These are examined in [[Processes]] and [[Threads]].

## Scheduling

The scheduler decides which runnable task occupies a CPU. Linux uses the Completely Fair Scheduler (CFS) for normal tasks, which tracks virtual runtime and picks the task that has received the least CPU time, approximating an ideal fair processor. Real-time policies take precedence and use different rules. The scheduler runs at scheduling points such as timer ticks, system-call returns, and when a task blocks. It also performs load balancing across multiple CPUs. See [[Process-Scheduling]].

## Memory management

Memory management maps each process's virtual address space to physical pages using page tables maintained with the memory management unit. It handles page faults, allocation of physical pages, swapping, and the out-of-memory killer. The main abstractions are the memory descriptor for a process, virtual memory areas describing regions, and page structures describing physical pages.

User-space requests arrive through `brk` (12), `mmap` (9), `mprotect` (10), and `munmap` (11) on x86-64. The kernel's buddy allocator manages physical pages, and the slab allocator handles small kernel objects. Filesystems and the page cache share memory through mapped pages. See [[Memory-Management]], [[Virtual-Memory]], and [[Paging]].

## The virtual filesystem layer

The virtual filesystem layer, abbreviated VFS, defines common objects and operations for all filesystems. Its main objects are the superblock (a mounted filesystem), the inode (a file or directory), the dentry (a directory entry naming an object), and the file (an open instance of a file). A filesystem driver implements operations such as lookup, read, and write on these objects, and VFS dispatches user calls to the correct implementation.

This is why `open`, `read`, and `write` work identically on ext4, XFS, NFS, and procfs. It also explains mount points: the kernel stitches separate superblocks into one directory tree. Device files under `/dev` are handled through the same layer with driver callbacks.

## Block layer and storage

The block layer sits between filesystems and storage devices. It receives block I/O requests, may merge and reorder them through an I/O scheduler, and passes them to device drivers. The page cache keeps recently used file data in memory, reducing disk access. Together these determine storage performance and influence how quickly changes reach disk, which matters for forensics and data integrity.

## Networking stack

Packets enter through a network device driver, pass through the protocol layers, and reach a socket that a user process owns. Outgoing packets travel the reverse path. The socket layer implements the BSD socket interface exposed through calls such as `socket` (41), `bind` (49), `listen` (50), `accept` (43), `connect` (42), `sendto` (44), and `recvfrom` (45) on x86-64.

Netfilter provides hooks at key points in the packet path, allowing iptables and nftables to filter or translate packets. Because these hooks are in the kernel, firewall rules apply to all processes and cannot be bypassed by a normal application. Connection tracking underlies stateful filtering and network address translation.

## Device drivers and the device model

Drivers are the code that controls hardware. The kernel's device model provides a uniform way to describe devices, drivers, buses, and their relationships, visible to user space through sysfs under `/sys`. A driver registers itself with a bus, matches devices, and exposes operations. Drivers may be compiled in or loaded as modules. Because drivers parse data from hardware and often from user space, they are a major source of kernel bugs. See [[Device-Drivers]].

## Interprocess communication and time

The kernel provides pipes, signals, message queues, shared memory, semaphores, and sockets for communication between processes. Pipes and sockets are used most heavily in practice. The interprocess communication note covers them in [[Inter-Process-Communication]], and signals in [[Signals-Linux]].

Timekeeping is handled through clock sources and timers. The kernel maintains a monotonic clock for measuring intervals and a real-time clock for wall time, and it delivers timer events used by scheduling and by calls such as `nanosleep`. Accurate timekeeping matters for logs, authentication tokens, and performance analysis.

## Observing kernel internals

```bash
# Kernel build configuration for key subsystems
grep -E 'CONFIG_SCHED|CONFIG_MMU|CONFIG_NET|CONFIG_EXT4_FS' /boot/config-$(uname -r) 2>/dev/null | head -n 15

# Kernel symbol table, requires privilege and often hidden
sudo cat /proc/kallsyms 2>/dev/null | head -n 10

# Loaded modules with sizes and dependencies
lsmod | head -n 10

# Kernel subsystems statistics
cat /proc/stat | head -n 12

# Virtual filesystem mount points and their types
findmnt -o TARGET,FSTYPE,SOURCE | head -n 15
```

`grep` on the kernel config shows which options were enabled at build time; the file may be compressed or absent on some systems. `/proc/kallsyms` lists kernel symbols, though addresses are often hidden from unprivileged users. `lsmod` reads loaded modules. `/proc/stat` exposes CPU and scheduling counters. `findmnt` shows mounted filesystems and their types. These are read-only observations.

> [!warning]+ Illustrative output
>
> Configuration and symbol lists are build-specific and machine-specific. Do not copy another system's output into a report. Only the command syntax is portable.

## Security analysis

Each subsystem presents an attack surface. The system-call dispatcher must validate arguments from user space. Filesystem code parses untrusted on-disk structures. Network protocol code parses untrusted packets. Drivers interact with hardware and often with user-controlled buffers. Bugs in these areas can yield privilege escalation because the code runs in kernel space.

Defences are layered. The compiler and kernel configuration enable protections such as stack canaries, control-flow hardening, and address-space randomisation. Seccomp limits which calls a process may make at the gateway. Mandatory access control checks operations inside kernel handlers. Module signing limits which code can be loaded. Keeping the kernel patched remains the single most effective measure. These controls appear in the security notes later in this module and in `06-Operating-System-Security/`.

## Performance and tuning

Kernel behaviour is tuned through `/proc/sys` and `/sys`. Scheduler knobs, virtual memory parameters, and network buffer sizes all live there. Tools such as `perf`, `ftrace`, and eBPF observe internal behaviour with less disturbance than a full trace of every system call. Understanding the subsystem map tells you which parameter affects which path, which is essential before changing anything.

## Common misconceptions

A common misconception is that subsystems are separate processes; they are cooperating code in one privileged address space. Another is that a monolithic kernel cannot be modular; Linux's loadable modules show that these are independent choices. A third is that architecture-specific code is only about booting; in reality it affects memory management, scheduling, and system-call entry on every operation.

## Current status

The kernel architecture continues to evolve. New filesystems, schedulers, and networking features are added each release, and newer mechanisms such as io_uring and eBPF change how user programs interact with kernel subsystems. The broad structure described here has been stable for many years and remains a reliable mental model.

## Related notes

See [[Linux-Kernel]], [[Kernel-Space-and-User-Space]], [[System-Calls]], [[Processes]], [[Memory-Management]], [[Kernel-Modules]], [[Device-Drivers]], and [[Linux-Architecture]].

## The virtual filesystem layer in operation

The virtual filesystem layer is a good example of how kernel subsystems cooperate. When a process calls `openat` on a path, the kernel walks the path one component at a time. For each component it consults the directory entry cache, abbreviated dcache, to see whether the name has been resolved recently. If not, it calls the parent directory's lookup operation, which asks the specific filesystem to find the inode for that name. Each filesystem implements lookup in its own way: ext4 reads directory blocks, procfs generates entries on demand, and NFS sends a request to a server.

Once the final inode is found, the kernel creates or reuses an inode object, attaches a file structure to the calling process's descriptor table, and returns the descriptor. Later `read` calls follow the file structure to the inode and invoke the filesystem's read operation. For a regular file on a disk filesystem, data may already be in the page cache; otherwise a block request is built and passed to the block layer. For procfs, the read operation calls a handler that formats the requested data as text at the moment of reading.

```bash
# Compare a regular file with a virtual file through the same interface
stat /etc/hostname
stat /proc/version

# Read both with the same command
head -n 2 /etc/hostname
head -n 2 /proc/version

# Show filesystem types through VFS
stat -f -c '%T' /etc/hostname /proc/version
```

The two files are reached with identical commands, but one is stored on disk and one is generated by the kernel. `stat -f -c '%T'` reveals the different filesystem types. This is the practical meaning of the VFS abstraction.

## Memory descriptors and address spaces

Process management and memory management meet in the memory descriptor, often called `mm_struct`. It records the list of virtual memory areas, page table root, and statistics. Each virtual memory area describes a region with its start and end addresses, permissions, and backing object. When a process forks, the kernel creates a new descriptor and copies the area list while sharing physical pages copy-on-write. When a process execs, most areas are discarded and new ones are created for the program, libraries, heap, and stack.

```bash
# View the virtual memory areas of the current shell
cat /proc/self/maps | head -n 15

# Summarise memory accounting for the same process
grep -E '^(VmSize|VmRSS|VmData|VmStk)' /proc/self/status
```

The map listing shows each area with an address range, permission string, and backing file or anonymous label. Reading it alongside the summary fields makes the abstraction concrete. The permission strings include read, write, execute, and private or shared flags, which are the same flags the MMU enforces.

## Scheduling and interrupt handling

The scheduler does not run continuously; it is invoked at defined points. A timer interrupt marks that a task has used its share of time. A blocking call puts a task to sleep and triggers a reschedule. A wake-up makes a task runnable and may preempt the current one. When a system call returns to user space, the kernel checks whether a reschedule is needed. These points keep the scheduler cheap while maintaining fairness.

Hardware interrupts are handled by the kernel and can arrive at any time. The kernel runs an interrupt handler at high priority, performs the minimum necessary work, and defers longer processing to a bottom half or work queue. Network drivers, for example, acknowledge the interrupt quickly and process packets in a deferred context. This design keeps the system responsive under load.

```bash
# Show interrupt counts and their sources
cat /proc/interrupts | head -n 15

# Show softirq and context-switch statistics
grep -E 'cxsw|softirq' /proc/stat 2>/dev/null | head -n 3 || cat /proc/stat | head -n 5
```

`/proc/interrupts` shows how many interrupts each source has delivered and on which CPU. A rapidly increasing count on a device can indicate heavy traffic or a malfunctioning device.

## Security analysis continued

The subsystem map is also an attack map. The system-call dispatcher validates user input; the VFS layer checks permissions on every access; the networking stack parses untrusted packets; filesystems parse untrusted stored structures; drivers handle hardware and user buffers. Every one of these is complex code with a history of vulnerabilities.

Hardening follows the map. Restrict the system-call surface with seccomp. Apply mandatory access control at the VFS and socket layers. Reduce the attack surface by removing filesystems and protocols you do not use. Require signed modules so kernel code cannot be added casually. Enable compiler and runtime protections that make memory bugs harder to exploit. Patch promptly because fixes land in the specific subsystem where the bug lives.

## Summary and study path

The kernel is a set of cooperating subsystems in one privileged address space, reached through a system-call interface and supported by architecture-specific code. Processes, memory, filesystems, networking, and drivers each expose internal interfaces to the others. Continue with [[Processes]], [[Memory-Management]], [[Kernel-Modules]], and [[Device-Drivers]] for the individual subsystems.

## References

- [Linux Kernel Documentation](https://docs.kernel.org/) — Linux kernel community, current. Accessed 2026-11-25.
- [Linux Insides: A Guided Tour of the Linux Kernel](https://0xax.gitbooks.io/linux-insides/) — Kobylyansky, current. Accessed 2026-11-25.
- [Linux source: include/linux/sched.h](https://github.com/torvalds/linux/blob/master/include/linux/sched.h) — Linux kernel community, current. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Documentation on the Linux VFS](https://docs.kernel.org/filesystems/vfs.html) — Linux kernel community, current. Accessed 2026-11-25.
- [Linux networking documentation](https://docs.kernel.org/networking/) — Linux kernel community, current. Accessed 2026-11-25.
- [The Linux Kernel Development Process](https://docs.kernel.org/process/development-process.html) — Linux kernel community, current. Accessed 2026-11-25.
