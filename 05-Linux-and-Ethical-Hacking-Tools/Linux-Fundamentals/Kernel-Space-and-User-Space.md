---
title: Kernel Space and User Space
aliases:
  - User space vs kernel space
  - Privilege rings
tags:
  - linux
  - architecture
  - memory
  - security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Kernel Space and User Space

> [!info]+ Key idea
>
> Linux divides memory and execution into kernel space, which runs with full privileges, and user space, where applications run with restricted privileges. A controlled transition through the system-call interface is the only normal path between them, and this boundary is the foundation of Linux security.

## Why the separation exists

If every program could read any memory and control hardware directly, a single crash or malicious program could destroy the whole machine. Modern CPUs therefore provide privilege levels, and Linux uses them to create two worlds. Kernel space is the privileged world where the kernel, drivers, and core subsystems run. User space is the restricted world where shells, servers, browsers, and security tools run.

The separation gives three benefits. It protects the kernel from user programs, it protects user programs from each other, and it creates a single, auditable gateway for requesting privileged services. That gateway is the system-call interface described in [[System-Calls]].

## The two address spaces

Each process has its own virtual address space, and that space is divided into a user portion and a kernel portion. On a typical 64-bit system using the common four-level page-table layout, user addresses occupy the lower portion and kernel addresses occupy the upper portion. The exact split is a kernel configuration choice; the important idea is that the kernel's code and data are mapped into every process's address space but are marked privileged so user-mode instructions cannot access them.

When a process switches context, the kernel part of the mapping changes to the kernel's own data while the user part stays with the process. This is why the kernel can serve any process without duplicating itself.

```mermaid
flowchart TD
    subgraph USER["User space: privilege ring 3"]
        APP["Applications: shell browser security tool"]
        LIB["Libraries: glibc and others"]
    end

    subgraph GATE["Controlled gateway"]
        SYS["System call instruction and trap handler"]
    end

    subgraph KERNEL["Kernel space: privilege ring 0"]
        SC["System call dispatcher and validation"]
        SUB["Kernel subsystems: scheduler memory filesystem network"]
        DRV["Device drivers"]
    end

    HW["Hardware: CPU memory disk network card"]

    APP --> LIB
    LIB --> SYS
    APP --> SYS
    SYS --> SC
    SC --> SUB
    SUB --> DRV
    DRV --> HW
    HW --> DRV
    DRV --> SUB
    SUB --> SC
    SC --> SYS
    SYS --> APP
```

The diagram shows the round trip. An application calls a library, which reaches the gateway, where the CPU raises its privilege level. The dispatcher validates the request and calls a kernel subsystem. A driver may perform hardware I/O. The result travels back the same path and the CPU drops back to user privilege. No arrow bypasses the gateway in normal operation.

## Privilege levels on real processors

The x86 family defines rings 0 through 3. Linux uses ring 0 for the kernel and ring 3 for user programs; rings 1 and 2 are not used. On ARM, the equivalent concept is exception levels: EL0 for user programs and EL1 for the kernel, with EL2 used by hypervisors and EL3 by secure firmware. Other architectures have their own terms, but the same two-world model applies.

The CPU prevents a user-mode instruction from reading kernel memory or executing privileged instructions. If a program tries, the CPU raises an exception, and the kernel usually delivers a segmentation fault to the program. This is a hardware-enforced rule, not a kernel convention, which is why it is strong.

## Crossing the boundary: the system-call path

A program crosses from user to kernel space through a system call. On x86-64, the `syscall` instruction transfers control to a fixed entry point; older 32-bit systems used the `int 0x80` software interrupt or the `sysenter` instruction. On ARM64, the `svc` instruction serves the same role. The kernel saves the user registers, identifies the requested call by a number held in a register, validates the arguments, and dispatches to the appropriate handler.

Common x86-64 numbers include `read` 0, `write` 1, `open` 2, `close` 3, `mmap` 9, `brk` 12, `execve` 59, `fork` 57, `clone` 56, `wait4` 61, and `exit` 60. These numbers are specific to x86-64; 32-bit x86 and ARM64 use different tables, and `fork` is not provided as a distinct call on ARM64. The numeric assignment is an interface detail that can differ, which is why portable programs call library functions rather than hard-coding numbers.

> [!note]+ Fast path for libraries
>
> Some operations never need a full context switch. The C library can satisfy certain requests using data mapped into user space, and the kernel uses vDSO (a small shared object mapped into every process) for very fast calls such as reading the clock. These are still legitimate kernel-provided mechanisms, not bypasses of the boundary.

## Observing the boundary in practice

```bash
# Show the address-space split of the current shell
cat /proc/self/maps | head -n 12

# Show the vDSO mapping specifically
grep -i 'vdso' /proc/self/maps

# Trace the transition for a single write call
strace -e trace=write /bin/echo boundary_test 2>&1 | head -n 10

# Show kernel-space memory information reported to user space
grep -E 'MemTotal|DirectMap' /proc/meminfo
```

`cat /proc/self/maps` lists virtual memory regions of the current process with addresses and permissions. The vDSO line shows a special mapping the kernel places in user space. The `strace` command intercepts the `write` system call, showing the transition at the user-visible level; on a typical run `echo` writes its argument and a newline. The final grep reads memory totals and direct-map values, which describe how the kernel maps physical memory.

> [!warning]+ Illustrative output
>
> Addresses change on every run because of address-space randomisation, and they differ between architectures. Only the structure is stable. Record real output from your lab; do not invent addresses.

## Security implications

The boundary is the main line of defence in Linux. A compromised browser cannot read the password hashes in kernel memory because the CPU blocks user-mode access. It cannot sniff all network traffic by reading memory; it must ask through a socket, which the kernel can filter. It cannot install a driver without privilege. Security controls exploit this by placing checks at the gateway: a firewall filters packets in kernel space, seccomp restricts which system calls a process may make, and mandatory access control checks file access at the kernel level.

Attacks against this boundary aim to cross it illegally. Kernel exploits take a bug in a driver or subsystem and trick the kernel into writing to privileged memory, thereby escaping user space. Speculative-execution attacks such as Spectre and Meltdown exploited hardware behaviour to leak information across the boundary; mitigations combine microcode, kernel changes, and page-table strategies. Defensive research therefore focuses on reducing kernel attack surface and hardening the transition.

> [!important]+ Why root is not the same as kernel
>
> The root user has broad privileges in user space and can load modules or change configuration, but root code still runs in ring 3. Root must still use the system-call interface. This is why kernel hardening and module signing can constrain even a root-level attacker, and why capabilities split root's powers into pieces.

## Advanced details

Several mechanisms refine the simple two-world picture. Supervisor Mode Access Prevention (SMAP) stops the kernel from accidentally reading user memory while in kernel mode, and Supervisor Mode Execution Prevention (SMEP) stops it from executing user code; both close classes of exploit. Kernel page-table isolation keeps kernel mappings mostly hidden while user code runs, mitigating certain side channels. The kernel also randomises its own address layout. A seccomp filter attached to a process can block specific system-call numbers at the gateway, which is how browser sandboxes and container runtimes reduce attack surface. These topics reappear in the security-mechanism notes later in this module.

## Common misconceptions

A common misconception is that the kernel is a separate process. It is not; it is code and data that run in the context of whichever process is currently executing in kernel mode. Another is that system calls are function calls in the normal sense. They are a controlled trap that changes privilege level. A third is that user space is unprivileged in every sense; a process with root identity has powerful user-space privileges even though it remains outside kernel space.

## Related notes

See [[System-Calls]], [[Linux-Architecture]], [[Kernel-Architecture]], [[Memory-Management]], [[Processes]], and the security controls notes later in this module.

## A walk through the transition in detail

It is worth following one system call across the boundary in fine detail, because the mechanics explain both performance and security. Consider a process that calls `write(1, "hi\n", 3)`. The program reaches this through the C library, which places the call number 1 and the three arguments in the registers specified by the x86-64 ABI. It then executes the `syscall` instruction. The CPU saves the user-mode instruction pointer and state, switches to kernel mode, and jumps to an entry point recorded at boot.

The kernel's first task is preservation: it saves the remaining user registers so it can restore them later. It then reads the call number and checks it against the dispatch table. If the number is invalid, the kernel returns an error. If valid, it checks the arguments. For `write`, this means verifying that the descriptor is valid for this process and that the buffer address refers to user memory of the claimed length. Passing a kernel address as a user buffer must be rejected; this check is a classic source of vulnerabilities when omitted.

The handler then performs the write. If descriptor 1 refers to a terminal, the kernel sends characters to the terminal driver; if it refers to a file, the virtual filesystem layer writes through the page cache; if it refers to a pipe, the kernel copies bytes into the pipe buffer. The return value, the number of bytes written, is placed in a register. The kernel restores the saved state and executes the return instruction, which drops privilege back to user mode. The library wrapper converts a negative return into an error indication.

```bash
# Observe the transition at the user-visible level
strace -e trace=write /bin/echo boundary 2>&1 | head -n 10

# Show the ABI-relevant machine and libc
uname -m
ldd --version 2>/dev/null | head -n 1

# Show the special mapping the kernel places in user space
grep -i 'vdso' /proc/self/maps
```

The `strace` output shows the call and its return without exposing the internal register details, which are architecture specific. `uname -m` confirms the ABI, and the vDSO mapping is a small region the kernel maps into user space to provide fast access to certain information without a full switch.

## Why kernel memory is protected from user code

The CPU checks privilege on every memory access. A page table entry for kernel memory is marked supervisor-only, so an instruction running in ring 3 cannot read or write it even though the pages are mapped into the process's address space. Attempting to do so raises a fault that the kernel reports to the process, usually as SIGSEGV. This protection is what allows the kernel to share its mapping with every process without exposing its data.

It also explains why certain optimisations are delicate. Meltdown-style attacks exploited speculative execution to observe data before the privilege check took effect. Mitigations required changes to page tables and CPU microcode. Supervisor Mode Access Prevention and Execution Prevention prevent the kernel from accidentally reading or executing user memory while in kernel mode, closing different exploit paths.

## The root account is still user space

A recurring confusion is that root runs in kernel space. It does not. Root executes in ring 3 like any other program; it simply has user identifier zero and broad permissions checked by the kernel. Root can request module loading or raw socket access through system calls, but those requests still pass through the gateway. This is why capabilities can split root's powers, why seccomp can restrict a root process, and why module signing can stop even root from loading arbitrary code.

```bash
# Confirm that root processes are still user-space tasks
sudo sh -c 'echo "ring view:"; grep -E "^(Uid|CapEff)" /proc/self/status'

# Show the capability set of a normal process for comparison
grep -E '^(Uid|CapEff)' /proc/self/status
```

The output shows effective user identifier and the capability bitmask. A root process has identifier zero and a large capability set; a normal process has a non-zero identifier and a small or empty set. Neither runs in kernel mode.

## Security implications continued

The boundary is where hardware enforcement and software policy meet. Hardware prevents direct access; the kernel decides which requests are allowed. Attackers try to cross the boundary illegally through kernel bugs, or to misuse legitimate privileged interfaces through stolen credentials. Defenders reduce the privileged surface with several tools.

- Seccomp filters the system calls a process may issue.
- Capabilities divide root's powers so a service receives only what it needs.
- Namespaces limit what a process can see, even when it has privilege inside its namespace.
- Mandatory access control adds policy checks inside kernel handlers.
- Module signing prevents unauthorised code from entering kernel space.
- Address randomisation and non-executable memory make exploitation harder.

Each control is examined in the security-mechanism notes later in this module. The important idea here is that they all operate around or inside the same boundary.

## Advanced topics continued

Paravirtualised and virtualised environments add another privilege layer: a hypervisor below the guest kernel. In such systems the guest kernel runs at a less privileged hardware level than on bare metal, and transitions between guest and hypervisor add cost. The vDSO reduces transition cost for simple calls. Kernel page-table isolation keeps kernel mappings mostly hidden while user code runs. Tracing tools such as ftrace and eBPF run inside kernel space with verification to observe behaviour safely.

## Summary and study path

Kernel space and user space are separated by hardware privilege, and the system-call interface is the controlled gateway between them. Every security control that depends on process isolation relies on this boundary. Continue with [[System-Calls]] for the interface itself, [[System-Calls]] again for the numeric table, [[Processes]] for how programs are created, and [[Memory-Management]] for the mappings involved.

## Verification checklist

You can observe the boundary from user space even though you cannot cross it legitimately. Check the machine architecture, look at the kernel region in a process map, confirm that signal and descriptor interfaces are present, and inspect the privilege-related fields in procfs.

```bash
uname -m
cat /proc/self/maps | tail -n 5
grep -E '^(Uid|CapEff|Seccomp)' /proc/self/status
readelf -l /bin/ls 2>/dev/null | grep -i interpreter
```

A common mistake is thinking that raising privileges moves a process into kernel space. Root still runs in user mode and must use the system-call gateway. Another is assuming that a library call is a system call; many are implemented entirely in user space.

## Study path

The boundary is the foundation of process isolation, memory protection, and every security control that depends on them. See [[System-Calls]], [[Processes]], [[Memory-Management]], and [[Kernel-Architecture]].

## References

- [Linux Kernel Documentation: System call interface](https://docs.kernel.org/) — Linux kernel community, current. Accessed 2026-11-25.
- [syscalls(2) — Linux manual page](https://man7.org/linux/man-pages/man2/syscalls.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [seccomp(2) — Linux manual page](https://man7.org/linux/man-pages/man2/seccomp.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Intel: Supervisor Mode Access Prevention documentation](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel, current. Accessed 2026-11-25.
- [ARM Architecture reference material](https://developer.arm.com/documentation) — Arm, current. Accessed 2026-11-25.
- [Linux Insides: User and Kernel Space](https://0xax.gitbooks.io/linux-insides/content/Theory/) — Kobylyansky, current. Accessed 2026-11-25.
