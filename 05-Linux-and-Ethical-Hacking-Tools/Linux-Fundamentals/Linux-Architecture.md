---
title: Linux Architecture
aliases:
  - Linux system architecture
  - Linux design overview
tags:
  - linux
  - architecture
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Architecture

> [!info]+ Key idea
>
> Linux architecture is the organization of a Linux system into layers: hardware, kernel space, the system-call boundary, user-space libraries and services, and applications. Each layer communicates through narrow, documented interfaces, which is what makes the system portable, inspectable, and secure.

## Why architecture matters to a security learner

Security work happens at the boundaries. An exploit crosses the boundary between user space and kernel space. A firewall operates at the boundary between a network interface and the kernel's networking stack. A sandbox confines a process at the boundary around its resources. If you understand the architecture, you can predict where a control applies, where an attack must pass, and what evidence each layer leaves behind.

This note gives the whole-system view. Individual components get their own notes: [[Linux-Kernel]], [[Kernel-Architecture]], [[Kernel-Space-and-User-Space]], [[System-Calls]], and the boot notes.

## The layered model

A Linux system can be viewed as five stacked layers.

```mermaid
flowchart TD
    L5["Layer 5 Applications: shell browser compiler security tools"]
    L4["Layer 4 User-space services and libraries: systemd glibc nss"]
    L3["Layer 3 System call interface: the controlled gateway"]
    L2["Layer 2 Kernel: scheduler memory filesystems networking drivers"]
    L1["Layer 1 Hardware: CPU memory disk network peripherals"]

    L5 --> L4
    L4 --> L3
    L3 --> L2
    L2 --> L1
```

Applications in layer 5 rarely call the kernel directly. They call library functions in layer 4, which package the request into a system call at layer 3. The kernel in layer 2 performs the work on layer 1. This indirection is deliberate: the kernel can change a device driver without changing an application, and the kernel can check permissions at the gateway.

> [!note]+ Where the shell fits
>
> The shell is an ordinary application in layer 5. It interprets commands, starts other programs, and connects their inputs and outputs. It has no special power. If a shell can do something, any program can do the same through system calls. This is a key idea for understanding both automation and malware.

## Kernel space and user space

The most important boundary is between kernel space and user space. Kernel space is memory and code that runs with full privileges. User space is where ordinary applications run, with restricted privileges enforced by the CPU and the kernel. A user-space program cannot read kernel memory or execute privileged instructions directly; it must ask through the system-call interface.

The CPU enforces this using privilege levels. On x86-64, user programs run in ring 3 and the kernel in ring 0. A controlled transition, often called a syscall instruction or a trap, switches to ring 0 at a fixed entry point. The kernel validates the request, performs it, and returns to ring 3. This mechanism is detailed in [[Kernel-Space-and-User-Space]] and [[System-Calls]].

## The bootstrap path from firmware to a running system

Architecture also describes how a machine becomes a usable system. The sequence is firmware, bootloader, kernel, init process, and services. Firmware finds a bootable disk and loads the bootloader. The bootloader loads the kernel image and an initial RAM filesystem into memory and hands control to the kernel. The kernel initialises hardware and mounts a root filesystem, then starts the first user-space process. That process, usually systemd, brings up services and eventually presents a login.

```mermaid
flowchart TD
    F["Firmware BIOS or UEFI"]
    B["Bootloader GRUB"]
    K["Kernel image and initramfs"]
    D["Hardware detection and root mount"]
    I["First process systemd PID 1"]
    S["Services and login prompt"]

    F --> B --> K --> D --> I --> S
```

Each arrow is a handoff with security implications. Firmware can be protected by Secure Boot, the bootloader can be password protected, the kernel can be verified by a signature, and the init process decides which services run. The full sequence is described in [[Linux-Boot-Process]], [[GRUB]], and [[systemd]].

## How programs and resources are handled

A program on disk is an executable file in a format such as ELF. When the shell starts it, the existing process calls `fork` to make a child, and the child calls `execve` to load the new program. On x86-64, `fork` is system call 57, `clone` is 56, `execve` is 59, `wait4` is 61, and `exit` is 60. The kernel reads the executable, sets up a new address space, maps the program's code and data, resolves its shared libraries, and begins execution. The chain is shown in [[Processes]] and [[Dynamic-Linking]].

Resources are handled through file descriptors. When a program opens a file or creates a socket, the kernel returns a small integer called a file descriptor that indexes a per-process table. Later operations pass that integer. The standard descriptors are 0 for input, 1 for output, and 2 for errors. On x86-64, `open` is system call 2, `openat` is 257, `read` is 0, `write` is 1, and `close` is 3. See [[File-Descriptors]], [[Standard-Input]], [[Standard-Output]], and [[Standard-Error]].

## The filesystem hierarchy as an architectural map

The directory tree is not arbitrary; several top-level directories reflect architectural roles.

| Directory | Architectural role |
|---|---|
| `/boot` | Bootloader and kernel images |
| `/dev` | Device nodes representing hardware |
| `/proc` | Kernel-generated process and system information |
| `/sys` | Kernel-generated device and driver information |
| `/lib` | Shared libraries needed by core programs |
| `/usr` | Most installed programs and libraries |
| `/var` | Changing data such as logs and spool files |
| `/etc` | Host-specific configuration |
| `/run` | Runtime data that does not survive reboot |

Directories such as `/proc` and `/sys` are virtual: they exist only because the kernel implements filesystem operations that generate their contents on demand. This is why reading a file under `/proc` is a live query, not a disk read.

## Users, groups, and the security architecture

Every process runs with a user identifier and a group identifier, and the kernel uses these when checking access to files and other resources. The root user has user identifier 0 and bypasses many checks. Modern systems reduce root's power by splitting privileges into capabilities, and confine processes with mandatory access control systems such as SELinux and AppArmor.

Privilege boundaries are also implemented with namespaces and control groups, the building blocks of containers. A namespace makes a set of processes see a separate view of a resource, such as process identifiers or network interfaces. A control group limits resource use. Together they let one kernel host many isolated environments. These mechanisms belong to the security notes later in this module.

## Observing the architecture live

```bash
# Show the system's architecture and endian-related identity
uname -m
cat /proc/sys/kernel/arch 2>/dev/null || true

# Show the currently running kernel's loaded modules
lsmod | head

# Show process one, the init system, and its command line
ps -p 1 -o pid,comm,args

# Show the mount points that make the filesystem tree
findmnt -o TARGET,SOURCE,FSTYPE | head -n 20

# Show the memory map of the current shell
cat /proc/self/maps | head -n 10
```

The `uname -m` command prints the machine architecture. `lsmod` reads loaded modules from the kernel. `ps -p 1` shows process identifier 1, which is the init system, confirming the final step of the boot handoff. `findmnt` shows how separate filesystems are attached to form one tree, which illustrates the VFS abstraction. `cat /proc/self/maps` shows the current process's virtual memory regions, each with its address range, permissions, and backing file or anonymous designation.

> [!warning]+ Illustrative output
>
> Mount points, module lists, and memory maps are machine specific. The field layout is stable; the values are not. Do not fabricate these in a report. Capture them from the lab VM.

## Architecture differences across processors

Linux runs on many instruction set architectures. The broad design is the same, but details differ: page sizes, register sets, the system-call instruction, and the numeric assignment of system calls. On x86-64 a 32-bit compatibility mode also exists, with a different system-call table. For example, `read` is 0 on x86-64 but 3 on 32-bit x86, and `fork` is 57 on x86-64 but 2 on 32-bit x86. On ARM64 the kernel uses the generic system-call numbering, so `read` is 63 and `write` is 64, and `fork` is not provided as a separate call; `clone` at 220 is used instead. Treat any bare system-call number as valid only for the named architecture.

## Security analysis

From a security perspective, each layer has a distinct attack surface. Applications face untrusted input. Libraries have parsing bugs. The system-call gateway is where user requests are validated; missing validation here is a classic source of kernel vulnerabilities. Kernel subsystems such as drivers and filesystems handle complex data and are frequent bug locations. Firmware and bootloaders are increasingly targeted, which is why measured boot and Secure Boot exist.

Defence follows the same layering: input validation in applications, library patching, syscall filtering with seccomp, kernel hardening options, driver restrictions, and verified boot. An incident investigator likewise works layer by layer, starting with application logs and ending with kernel messages and firmware state.

## Advanced topics built on this foundation

Container runtimes combine namespaces, control groups, and a kernel feature that changes a process's view of the filesystem. Virtual machines add a hypervisor layer beneath the guest kernel. Live patching replaces kernel functions without rebooting. Tracing frameworks such as ftrace, perf, and eBPF observe kernel behaviour from inside the kernel. Each of these is a variation on the layered model introduced here.

## Related notes

Read [[Kernel-Space-and-User-Space]], [[System-Calls]], [[Linux-Kernel]], [[Linux-Boot-Process]], and [[Memory-Management]]. Filesystem detail belongs in the Filesystem section of this module.

## Following one command across every layer

A concrete trace makes the layer model tangible. Suppose you type `grep error /var/log/syslog | wc -l` at a shell. The shell is an application in layer 5. It reads your text, splits it at the pipe character, and prepares two children. Using `fork` and `pipe` system calls at layer 3, it creates a pipe and connects the first child's output descriptor to the write end and the second child's input descriptor to the read end. It calls `execve` to load `grep` and `wc`.

The dynamic loader maps the C library at layer 4 before each program's first instruction. When `grep` calls library functions to read the file, the library issues `openat` and `read` system calls at layer 3. The kernel's virtual filesystem layer at layer 2 resolves `/var/log/syslog`, the filesystem driver reads blocks, and the device driver at the hardware boundary fetches them from disk. `grep` writes matching lines to its output descriptor, which is the pipe; the kernel copies them into the pipe buffer. `wc` reads from its input descriptor, counts lines, and writes a number to its standard output, which points to the terminal device.

Every arrow in that description crosses a documented interface. The programs never know what disk holds the file, and the kernel never interprets the text being searched. This separation is why a tool can be replaced without changing the others and why the same commands work on different hardware.

## Interfaces between the layers

Each boundary has a name and a set of rules.

- Applications reach libraries through function calls defined by the C standard and POSIX.
- Libraries reach the kernel through the system-call ABI, which defines numbers, registers, and argument layouts for each architecture.
- The kernel reaches filesystems through the virtual filesystem operations table, which defines functions such as lookup and readpage.
- The kernel reaches devices through driver operations registered with each subsystem.
- The kernel reaches hardware through bus-specific protocols such as PCI and USB.

Knowing which interface a problem occurs at dramatically narrows troubleshooting. A missing library fails before the program runs; a denied system call fails at the gateway; a bad driver fails when hardware is used.

```bash
# Identify the ABI and library layer
uname -m
getconf GNU_LIBC_VERSION 2>/dev/null || ldd --version | head -n 1

# Confirm the interpreter that maps libraries for a program
readelf -l /bin/ls 2>/dev/null | grep -i interpreter

# Show which filesystem backs a path
stat -f -c '%T' / 2>/dev/null
stat -f -c '%T' /proc 2>/dev/null
```

`uname -m` gives the architecture, which determines the system-call ABI. `getconf` or `ldd --version` reports the C library. `readelf` shows the program's interpreter. `stat -f -c '%T'` reports the filesystem type of a path; the root is usually a disk filesystem while `/proc` reports procfs. These are read-only checks.

## The init layer and what it adds

Process 1 sits at the top of user space and completes the architecture. It is not part of the kernel, but it is the component that turns a booted kernel into a usable system. It mounts filesystems, starts services, and provides the login environment. Because everything else descends from it, it is also the natural place to apply resource limits and supervision.

This is why architecture diagrams often show a separate layer for services between the libraries and applications. On a server, most long-running processes are services started by systemd, not programs typed by a user. See [[systemd]] and [[Init-Systems]].

## Resource accounting across layers

Linux exposes resource accounting at several layers, which is useful for both performance work and security monitoring.

| Resource | Where to observe it | Layer it reflects |
|---|---|---|
| CPU time per process | `/proc/PID/stat`, `top` | Scheduler and processes |
| Memory per process | `/proc/PID/status`, `smaps` | Memory management |
| Open descriptors | `/proc/PID/fd` | VFS and driver layer |
| Network sockets | `ss -tunap` | Networking stack |
| Kernel events | `journalctl -k`, `dmesg` | Kernel and drivers |
| Service state | `systemctl status` | Init layer |

An analyst who can read all six has a complete picture of a machine. A single source can be misleading; for example, a process may hide threads from one view but not from `/proc`.

## Security analysis continued

The layered model maps directly onto defence in depth. Untrusted input enters at the application layer, where validation should happen first. Library bugs can bypass application checks, so libraries must be patched. The system-call gateway can be narrowed with seccomp. Kernel subsystems apply permission checks and mandatory access control. Drivers and firmware are increasingly protected by signature verification and hardware isolation.

An exploit crosses layers in the opposite direction: from an application bug to a library or syscall, then into kernel code, then into privileged state. Each layer that applies a check raises the cost of the attack. Understanding the architecture tells you which check is responsible for which protection and where a control is missing.

## Advanced topics continued

Containers are a variation on the architecture: the same kernel, but namespaces reshape what a process sees and control groups limit what it can consume. Virtual machines add a hypervisor below the guest kernel. eBPF adds a verified, restricted execution environment inside the kernel. Live patching changes kernel code without rebooting. Each variation keeps the layered structure but shifts where a boundary sits.

## References

- [Linux Kernel Documentation](https://docs.kernel.org/) — Linux kernel community, current. Accessed 2026-11-25.
- [The Linux Documentation Project: Linux Intro](https://www.tldp.org/HOWTO/Intro-Linux-HOWTO/) — TLDP, current. Accessed 2026-11-25.
- [Linux Insides: A Guided Tour of the Linux Kernel](https://0xax.gitbooks.io/linux-insides/) — Kobylyansky, current. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [findmnt(8) — Linux manual page](https://man7.org/linux/man-pages/man8/findmnt.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [The Linux Kernel: System Call Manual](https://man7.org/linux/man-pages/man2/syscalls.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Boot Linux: Linux Boot Process documentation](https://docs.kernel.org/admin-guide/bootconfig.html) — Linux kernel community, current. Accessed 2026-11-25.
