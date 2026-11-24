---
title: Linux Kernel
aliases:
  - The kernel
  - kernel internals overview
tags:
  - linux
  - kernel
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Kernel

> [!info]+ Key idea
>
> The Linux kernel is a monolithic, Unix-like kernel that runs in a privileged CPU mode and provides processes, memory, filesystems, networking, and device access to user programs through a controlled system-call interface. It is the single component that every Linux distribution shares.

## What the kernel is and why it exists

A computer's hardware is a collection of independent devices: CPUs, memory chips, disks, network cards, keyboards, and displays. Programs cannot safely talk to all of them directly, because one buggy program could freeze the whole machine, and two programs could fight over the same disk. The kernel solves this by being the single manager of hardware. It runs with full privileges, decides which process uses the CPU, maps memory, schedules disk and network operations, and enforces permissions.

The kernel provides an abstraction layer. A program asks to "open a file" without knowing whether that file lives on an SSD, a network filesystem, or a virtual directory under `/proc`. The kernel translates the request into device-specific operations. This abstraction is what makes programs portable across machines and is the reason Linux runs on everything from watches to supercomputers.

> [!note]+ Kernel versus operating system
>
> Strictly, Linux is only the kernel. A usable operating system also needs the C library, a shell, system utilities, and applications, most of which come from GNU. The combination is properly called GNU/Linux. See [[GNU-and-Linux]].

## Design philosophy: monolithic but modular

Linux is described as a monolithic kernel because the main kernel services (process scheduling, memory management, filesystems, networking, and device drivers) run together in one privileged address space. This is fast, because switching between components does not require a message-passing round trip, as it would in a microkernel. The trade-off is that a bug in any kernel component can crash the whole system.

Linux avoids the rigidity of a pure monolithic design by supporting loadable kernel modules. A driver or filesystem can be compiled as a module and inserted into a running kernel, so the kernel image stays small and hardware support can be added without a rebuild. Modules are covered in [[Kernel-Modules]]. The overall structure is examined further in [[Kernel-Architecture]].

## Where the kernel runs: privileged and unprivileged modes

Modern CPUs provide at least two execution modes. In user mode, a program cannot execute privileged instructions or access arbitrary memory or hardware. In kernel mode (often called supervisor mode), all instructions are allowed. On x86-64, these correspond to privilege rings, with user programs in ring 3 and the kernel in ring 0. When a program needs a kernel service, it executes a special instruction that safely transfers control to the kernel. The full boundary is described in [[Kernel-Space-and-User-Space]].

This split is the foundation of security. If a browser is compromised in user mode, the attacker still cannot read kernel memory or disable protections directly. They must find a bug in the kernel or abuse a legitimate privileged mechanism. That is why kernel security is a major research area and why features such as seccomp, Supervisor Mode Access Prevention, and kernel address randomisation matter.

## The major kernel subsystems

The kernel is organised into subsystems that cooperate closely.

```mermaid
flowchart TD
    SYSCALL["System call interface"]
    PM["Process management"]
    MM["Memory management"]
    VFS["Virtual filesystem layer"]
    NET["Networking stack"]
    SCHED["Scheduler"]
    DRV["Device drivers"]
    ARCH["Architecture specific code"]
    HW["Hardware"]

    SYSCALL --> PM
    SYSCALL --> MM
    SYSCALL --> VFS
    SYSCALL --> NET
    PM --> SCHED
    VFS --> DRV
    NET --> DRV
    MM --> DRV
    ARCH --> HW
    PM --> ARCH
    MM --> ARCH
```

Process management creates, schedules, and destroys processes and threads. Memory management maps virtual addresses to physical pages and handles allocation. The virtual filesystem layer presents one common interface to many filesystem types. The networking stack implements protocols such as TCP, IP, and UDP. Device drivers translate generic requests into device-specific commands. Architecture-specific code handles the details that differ between x86-64, ARM64, and other processors.

## Process and thread management

A process is an instance of a running program with its own address space and resources. The kernel represents each process with a structure called `task_struct`, which holds its state, identifiers, open files, memory map, and scheduling information. Threads are schedulable entities that share an address space; the kernel implements both processes and threads with the same structure, differing mainly in what they share. See [[Processes]] and [[Threads]].

Process creation on Linux is deliberately split. The `fork` system call creates a near copy of the calling process, and `execve` replaces that copy's address space with a new program. On x86-64, `fork` is number 57, `clone` is 56, `vfork` is 58, `execve` is 59, `wait4` is 61, and `exit` is 60. The more general `clone` call is what thread libraries use, because flags control exactly which resources are shared. These details are expanded in [[System-Calls]].

The scheduler decides which runnable task uses a CPU. Linux uses a Completely Fair Scheduler, abbreviated CFS, for normal tasks and a real-time scheduler for tasks with real-time policies. CFS aims to give each task a fair share of CPU time using a tree of runnable tasks ordered by virtual runtime. See [[Process-Scheduling]].

## Memory management

Each process sees a private, contiguous virtual address space. The kernel, together with the memory management unit (the hardware that translates virtual to physical addresses), maintains page tables that map virtual pages to physical frames. A page is a fixed-size block of memory, commonly 4096 bytes on x86-64. When a program needs more heap memory, it calls `brk` (number 12 on x86-64) to extend the heap, or `mmap` (number 9) to map a region. The `munmap` call, number 11, removes a mapping.

Memory is allocated lazily. A call to `mmap` creates a virtual mapping but does not necessarily allocate physical pages immediately. When the program first touches the memory, a page fault occurs; the kernel then decides whether to map a zero-filled page, read a page from a file, or kill the process for an invalid access. Demand paging and the rest of the machinery are examined in [[Virtual-Memory]] and [[Paging]].

The kernel also overcommits memory: it may promise more virtual memory than is physically available, betting that not all pages will be used. This improves efficiency but can lead to the out-of-memory killer terminating processes when pressure becomes severe.

## Filesystems and the virtual filesystem layer

The virtual filesystem layer, abbreviated VFS, is an abstraction that lets the kernel support many filesystem types through one interface. Programs call `open` (number 2 on x86-64), `read` (number 0), `write` (number 1), and `close` (number 3) without knowing whether the target is ext4, XFS, NFS, or the proc filesystem. Each filesystem implements a common set of operations, and VFS dispatches to the right one.

Everything is represented as a file-like object, including devices under `/dev`, process information under `/proc`, and kernel parameters under `/sys`. This is a direct inheritance from Unix and is one of the most useful ideas in Linux for security work, because it makes system state inspectable with ordinary tools.

## Networking

The Linux networking stack implements the TCP/IP protocol family in kernel space. Applications use the BSD socket interface through system calls such as `socket` (number 41 on x86-64), `connect` (42), `bind` (49), `listen` (50), `accept` (43), `sendto` (44), and `recvfrom` (45). The kernel handles packet construction, checksums, routing, congestion control, and retransmission.

Netfilter is the kernel framework for packet filtering and network address translation. It provides the hooks that iptables and nftables use to implement firewalls. Understanding that the firewall rules live in the kernel explains why they apply to all processes and why they require privilege to change. Networking foundations are in `01-Networking-Fundamentals/`.

## Device drivers

Device drivers are kernel components that know how to control particular hardware. They present a generic interface to the rest of the kernel and translate operations into device commands. Drivers may be built into the kernel image or loaded as modules at runtime. A large share of the kernel source tree consists of drivers, and a large share of kernel security bugs are found in them. See [[Device-Drivers]].

## Inspecting the kernel on a live system

```bash
# Kernel release, version and architecture
uname -r
uname -v
uname -m

# Kernel identity as reported through procfs
cat /proc/version
cat /proc/sys/kernel/ostype

# Kernel command line and loaded modules
cat /proc/cmdline
lsmod | head -n 15

# Kernel messages, requires root on many systems
dmesg | tail -n 20

# Kernel configuration available on many distributions
grep CONFIG_SCHED_DEBUG /boot/config-$(uname -r) 2>/dev/null
```

`uname -r` prints the release string, such as `6.8.0-45-generic`. `uname -v` prints the build version and date. `uname -m` prints the machine architecture, such as `x86_64`. The file `/proc/version` reports the kernel version string and the compiler used. `/proc/cmdline` shows the parameters passed to the kernel at boot, which matter because options such as `quiet` hide boot messages and security options can enable extra checks. `lsmod` lists loaded modules from `/proc/modules`. The `dmesg` command reads the kernel ring buffer, which records hardware detection and driver events; it may be restricted to root. The last command reads the kernel configuration file if present and looks for one scheduler option.

> [!warning]+ Illustrative output
>
> Version strings, module lists, and kernel messages are specific to the machine. They are not reproduced here. Run the commands on your own lab VM and record the real output. Do not copy another machine's kernel log into a report as if it were your evidence.

## Security analysis of the kernel

The kernel is the trusted computing base: if it is compromised, every security control above it fails. Attackers target it through vulnerable drivers, race conditions, and integer errors. Defences include a read-only kernel text region, restricted access to `/proc/kcore`, address-space layout randomisation for kernel memory, stack protector, control-flow hardening, and mandatory access control frameworks such as SELinux and AppArmor.

Kernel updates are among the most important patching priorities. A local privilege-escalation exploit commonly abused in penetration tests is a kernel bug that lets an unprivileged process write into kernel memory. Keeping the kernel current and limiting which modules can load are therefore practical defences. Security mechanism notes later in this module and `06-Operating-System-Security/` cover these controls in depth.

## Performance and tuning

Kernel behaviour can be observed and tuned through `/proc/sys` and `/sys`, which are virtual files exposing kernel parameters. For example, `vm.swappiness` controls how eagerly the kernel swaps pages, and `net.ipv4.ip_forward` controls whether the machine routes packets. Changes made by writing to these files last until reboot unless persisted in configuration.

```bash
# Read a tunable parameter
cat /proc/sys/vm/swappiness
sysctl vm.swappiness

# Read whether IP forwarding is enabled
sysctl net.ipv4.ip_forward
```

The `sysctl` command reads and sets kernel parameters at runtime. Reading a parameter is safe; changing one can alter system behaviour and should be done only in a lab after understanding the effect. Tools such as `perf` and `ftrace` provide deeper performance tracing and are introduced in later notes.

## Current status and development model

Linux is maintained by Linus Torvalds with a team of subsystem maintainers. Development uses Git, and changes flow from subsystem trees into a mainline release roughly every nine to ten weeks. Long-term support releases are selected and maintained for years by volunteers and vendors. The stable tree receives point releases with fixes. As of late 2026 the project continues this cadence; check kernel.org for the current stable and long-term versions rather than relying on a remembered number.

## Common misconceptions

A common misconception is that the kernel is the whole operating system. Another is that a newer kernel is always better; enterprise distributions deliberately keep older kernels and backport security fixes to preserve stability. A third is that all distributions run identical kernels; in reality each applies patches and configuration that change behaviour.

## Related notes

See [[Kernel-Architecture]], [[Kernel-Space-and-User-Space]], [[System-Calls]], [[Processes]], [[Memory-Management]], [[Kernel-Modules]], and [[Device-Drivers]].

## A closer look at the process path

It is worth following one complete operation through the kernel to see how subsystems cooperate. Consider a shell that runs a command, and suppose the command writes a line to a file. Four subsystems participate.

Process management creates the child with `fork` or `clone` and later reaps it. Memory management gives the child a copy-on-write address space and, after `execve`, maps the new program's code and libraries. The virtual filesystem layer resolves the output path to an inode, creates or locates an open file description, and returns a file descriptor through `openat`. When the program calls `write`, VFS dispatches to the specific filesystem, which may place the data in the page cache; a block layer and device driver eventually write it to storage. Networking is not involved in this example, but a socket write would follow a similar dispatch through the protocol stack to a network driver.

```mermaid
flowchart TD
    A["User calls write with a file descriptor"]
    B["System call dispatcher validates arguments"]
    C["Virtual filesystem layer locates the open file"]
    D["Filesystem updates the page cache"]
    E["Block layer queues a write request"]
    F["Device driver sends commands to storage"]
    G["Status returns to the user program"]

    A --> B --> C --> D --> E --> F --> G
```

The diagram shows why the kernel is described as layered even though it is monolithic. Each subsystem calls the next through ordinary function calls in the same privileged address space. A bug in any box can affect the whole path, which is why kernel code is carefully reviewed.

## Kernel threads and background work

Not all kernel activity is triggered by a user process. The kernel creates its own threads, visible in `ps` with names in square brackets, to perform background work such as flushing dirty pages, handling block requests, and balancing workloads across CPUs. These threads have no user address space and cannot be killed from user space.

```bash
# List kernel threads, which are shown with bracketed names
ps -eo pid,stat,comm | grep '^ *[0-9]*' | grep '\[' | head -n 15

# Show the total number of processes and threads
ps -eLf | wc -l
```

Kernel threads appear with names such as `[kworker/0:1]`. Seeing them is normal; a sudden increase in worker threads may indicate heavy I/O. Understanding that the kernel does work on its own avoids confusion when a process listing shows activity that no user program started.

## Kernel version numbers in practice

The version string returned by `uname -r` contains more than a number. On Ubuntu, a release such as `6.8.0-45-generic` encodes the upstream base, an ABI revision, and a flavour. On Fedora, the string may include the architecture and build date. Distributions backport fixes, so the upstream version alone does not tell you whether a particular vulnerability is patched. Security advisories therefore name a distribution-specific package version.

When reporting, record the exact string from `uname -a` and the distribution package version of the kernel. That combination is what a defender needs to determine exposure.

## Building and configuring a kernel

Although most users never build a kernel, doing so once in a lab is educational. The kernel source tree contains a configuration file selected through `make menuconfig` or a distribution config. Thousands of options decide which drivers, filesystems, and security features are compiled in or available as modules. Building produces a compressed image and a set of modules, which are installed under `/boot` and `/lib/modules`.

```bash
# Show the configuration used by the running kernel if available
ls -l /boot/config-$(uname -r) 2>/dev/null || true
zgrep CONFIG_MODULE_SIG /proc/config.gz 2>/dev/null || true

# Show compiled-in and module options of interest
grep -E 'CONFIG_STRICT_KERNEL_RWX|CONFIG_STACKPROTECTOR|CONFIG_SECURITY' /boot/config-$(uname -r) 2>/dev/null | head -n 10
```

`CONFIG_STRICT_KERNEL_RWX` marks kernel memory read-only or non-executable where possible. `CONFIG_STACKPROTECTOR` enables stack canaries. `CONFIG_SECURITY` enables the security hook framework used by SELinux and AppArmor. These options are part of the kernel's defence in depth.

## Security analysis continued

The kernel is the trusted computing base, and its attack surface is large because it handles complex untrusted input. Filesystems parse on-disk structures that may be attacker-controlled, network protocols parse packets from anywhere, and drivers interact with hardware and user buffers. A single missing bounds check in such code can yield privilege escalation.

Defences operate at several levels. Compile-time options reduce exploitable patterns, including stack protection, read-only kernel text, and control-flow hardening. Runtime options randomise kernel addresses and restrict access to sensitive interfaces. Seccomp limits the system calls available to a process. Mandatory access control adds checks inside handlers. Module signing prevents unauthorised kernel code. Patch management closes known bugs. No single measure is sufficient; the combination is what matters.

Detection focuses on the kernel's own outputs. Unexpected kernel messages in `journalctl -k`, new loaded modules, suspicious `dmesg` entries, and changes to `/proc/sys` parameters can all indicate an attack. Because a kernel-level attacker can suppress local evidence, forward logs to an independent system.

## Advanced topics continued

Live patching replaces kernel functions while the system keeps running, which reduces reboot-driven downtime but requires careful correctness. eBPF allows verified programs to run in a restricted kernel environment for tracing and networking, which is transforming observability. Kernel control groups limit resource use per workload and underpin containers. Tracing with ftrace, perf, and eBPF provides deep visibility into kernel behaviour without stopping the system. Each topic is a natural extension of the architecture described here.

## References

- [Linux Kernel Archives](https://www.kernel.org/) — Linux kernel community, current. Accessed 2026-11-25.
- [Linux Kernel Documentation](https://docs.kernel.org/) — Linux kernel community, current. Accessed 2026-11-25.
- [Linux Insides: A Guided Tour of the Linux Kernel](https://0xax.gitbooks.io/linux-insides/) — Kobylyansky, current. Accessed 2026-11-25.
- [sysctl(8) — Linux manual page](https://man7.org/linux/man-pages/man8/sysctl.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [uname(1) — Linux manual page](https://man7.org/linux/man-pages/man1/uname.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [The Linux Kernel Developer's Handbook](https://kernel.org/doc/html/latest/process/development-process.html) — Linux kernel community, current. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
