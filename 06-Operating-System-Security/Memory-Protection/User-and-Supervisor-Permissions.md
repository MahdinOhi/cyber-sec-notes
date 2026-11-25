---
title: User and Supervisor Permissions
aliases:
  - User Mode and Kernel Mode Memory
  - Ring 0 and Ring 3
  - Privilege Levels
tags:
  - operating-system-security
  - memory-protection
  - hardware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# User and Supervisor Permissions

> [!info]+ Key idea
>
> User and supervisor permissions split memory into a privileged kernel area and a restricted user area. The MMU enforces the split so that ordinary programs cannot read or write kernel memory, even though kernel code shares their address space.

## 1. Fundamentals of User and Supervisor Permissions

Modern processors define at least two execution privilege levels. On x86 they are called ring 0 for the kernel and ring 3 for user programs. On ARM they are called exception levels, with EL0 for user applications and EL1 for the kernel. The CPU tracks the current level, and the MMU uses that level when checking memory accesses.

The page table entry for each page has a user or supervisor bit. When the CPU runs at a user privilege level, it may only access pages marked user. Pages marked supervisor are inaccessible. When the CPU runs at a supervisor level, it can access both. This simple rule creates the protection boundary between the operating system and applications.

Why does this matter? The kernel holds the most sensitive data in the system: credentials, security policy, device state, and the page tables themselves. If a user program could read kernel memory, it could steal secrets. If it could write kernel memory, it could change security rules and gain full control. User and supervisor permissions block both.

> [!note]+
>
> Kernel and user code often live in the same virtual address space. The split is not two separate address spaces but two permission zones inside one space. On Linux the kernel occupies the upper portion of every process's address space; see [[Process-Address-Space]].

### 1.1 The Two CPU Modes

- User mode: the mode in which normal applications run. Instructions that control hardware or change memory management are forbidden. Any attempt raises an exception.
- Supervisor mode: the mode in which the kernel runs. All instructions are available, and all memory is accessible. Device drivers and core kernel code run here.

The transition from user to supervisor happens through controlled entry points: system calls, interrupts, and exceptions. The CPU switches privilege level and jumps to a fixed kernel address. It does not let a user program simply choose to become supervisor.

## 2. Technical Internals: Enforcement and Transitions

### 2.1 The Permission Check

Every memory access carries the current privilege level. The MMU compares it with the user or supervisor bit in the page table entry. If a user-mode access targets a supervisor page, the MMU raises a fault. The kernel receives the fault and usually terminates the offending process with a segmentation fault signal.

```mermaid
flowchart TD
    A["Program accesses a virtual address"] --> B["MMU reads page table entry"]
    B --> C["Check user or supervisor bit"]
    C --> D["CPU in user mode"]
    D --> E["Page marked user"]
    E --> F["Access allowed"]
    C --> G["CPU in supervisor mode"]
    G --> F
    E --> H["Page marked supervisor"]
    H --> I["Fault raised"]
    I --> J["Kernel sends segmentation fault"]
```

This diagram shows that a supervisor-mode access is always allowed, while a user-mode access is only allowed to user pages. The check happens in hardware on every access, so software cannot skip it.

### 2.2 System Call Entry

When a program calls a system service, it executes a special instruction that switches to supervisor mode. On x86 this may be the `syscall` instruction; on ARM it is the `svc` instruction. The CPU saves the user state, changes privilege, and jumps to a handler address defined at boot. The kernel then performs the requested service and returns to user mode.

The kernel validates all arguments from user memory. It uses special copy routines that check whether a user pointer is valid before reading or writing. A kernel bug that dereferences an unchecked user pointer can allow an attacker to read or write kernel memory, defeating the permission boundary.

### 2.3 Kernel Address Visibility

On Linux, kernel code and data are mapped into every process at high virtual addresses. This is convenient because system calls do not need a full address space switch. The mappings are marked supervisor-only. A user program that tries to read those addresses triggers a fault. The exact address range is part of the kernel configuration and is randomised when kernel address space layout randomisation is enabled; see [[KASLR]].

Some hardened systems remove most kernel mappings from user page tables, a technique called page table isolation. This defends against speculative execution attacks that could read kernel memory despite the permission bit; see [[Memory-Protection-Limitations]].

### 2.4 The Supervisor Memory Access Protection

Some architectures add a control bit that blocks supervisor code from accessing user pages. On ARM this is the PAN (privileged access never) bit; on x86 a similar feature is called supervisor mode access prevention (SMAP). When enabled, kernel code that accidentally dereferences a user pointer faults. This closes a common bug class where kernel code is tricked into reading or writing user memory with supervisor privileges.

### 2.5 Instruction Restrictions

Privilege levels also control which instructions may run. Instructions that change control registers, flush caches, or configure the MMU are supervisor-only. A user program attempting one raises an illegal instruction exception. This complements memory permissions: even if a user program could reach a device register, it could not run the instructions needed to control hardware.

## 3. Security Analysis

### 3.1 The Core Kernel Boundary

User and supervisor permissions are the main boundary between untrusted applications and the trusted kernel. Almost every kernel security mechanism assumes this boundary holds. Access control checks, capabilities, and security modules all run in supervisor mode and rely on the MMU to keep user code out.

### 3.2 Threats and Failure Modes

- Confused deputy: kernel code performs an operation on user-supplied data without validating it. Supervisor mode access prevention reduces this risk.
- Kernel pointer leaks: if the kernel prints a pointer to user space, an attacker learns a kernel address and can bypass randomisation. This is a memory disclosure issue; see [[Memory-Disclosure]].
- Return-oriented programming in the kernel: an attacker who gains supervisor execution can chain existing instructions. Control-flow protections help; see [[CFI]] and [[Intel-CET]].
- Speculative bypass: speculation may read supervisor data before the permission check completes. Hardware and software mitigations are needed.

### 3.3 Impact of a Boundary Failure

If user code can write kernel memory, it can disable security modules, change credentials, and install rootkits. This is why kernel vulnerabilities that break user-supervisor separation are rated highly. Defensive work focuses on making the boundary hard to cross: minimal kernel attack surface, strict input validation, and hardware features such as supervisor mode access prevention.

## 4. Practical Implementation: Observing the Boundary

### 4.1 Reading a Kernel Address Is Forbidden

```bash
cat /proc/kallsyms | head -n 5
```

Purpose: attempt to read kernel symbol addresses. Syntax: `/proc/kallsyms` lists kernel symbols. `head` shows the first five lines. Privileges: as an unprivileged user, kernel addresses are shown as zeros on systems with `kptr_restrict` enabled. Expected output: lines such as `0000000000000000 T _stext`. As root, real addresses appear. Common errors: none; the file exists on all Linux systems. Security implication: hiding kernel addresses from users is a defence against randomisation bypass. This is part of [[KASLR]].

### 4.2 Checking Kernel Pointer Restriction

```bash
cat /proc/sys/kernel/kptr_restrict
```

Purpose: show the setting that controls exposure of kernel pointers. Expected output: a number, commonly 1 or 2. A value of 0 means no restriction; 1 hides addresses from unprivileged users; 2 hides them from all users except those with specific capabilities. Security implication: a higher value reduces information leakage.

### 4.3 A Safe C Demo of a Kernel-Address Access

This program tries to read a high address typical of the kernel region. It will fault. It is a local educational demonstration only and does not attempt exploitation.

```c
#include <stdio.h>

int main(void) {
    volatile int *kernel_like = (int *)0xffff888000000000UL;
    printf("about to attempt a kernel-range read\n");
    printf("value: %d\n", *kernel_like);
    return 0;
}
```

Compile and run.

```bash
gcc -Wall -Wextra -O0 -o kernel_read_demo kernel_read_demo.c
./kernel_read_demo
```

Purpose: show that user code cannot access supervisor memory. Expected output: the first message, then a segmentation fault, and the second message never appears. Common errors: on a 32-bit system the literal address is too large and causes a compiler warning; use a smaller address there. Security implication: the fault is the permission boundary working. The exact address used here is illustrative and may be unmapped on some systems; either way the access fails. Do not run this outside a lab because the behaviour depends on the kernel build.

Compile safely with protections; the fault is unchanged:

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o kernel_read_demo kernel_read_demo.c
```

### 4.4 Checking CPU Privilege Feature Flags

```bash
grep -m 1 -o 'smap\|pku\|sme' /proc/cpuinfo
```

Purpose: look for hardware features related to supervisor access control. Expected output: one or more feature names if present, or no output if the CPU lacks them. Security implication: these flags tell you which hardware protections the platform supports.

## 5. Advanced Topics

### 5.1 Ring 1 and Ring 2

x86 architecture defines four privilege rings, but most operating systems use only ring 0 and ring 3. Rings 1 and 2 were intended for device drivers. Modern kernels run drivers in ring 0 for performance, which is why a driver bug can compromise the whole system. Research operating systems have explored running drivers at lower privilege.

### 5.2 Virtualisation and a New Privilege Layer

Hardware virtualisation adds a hypervisor layer below the kernel. On x86 this is often called root mode or VMX root; on ARM it is EL2. The hypervisor controls machine memory, and the guest kernel runs at a less privileged level. A compromised guest kernel cannot reach the host if nested page tables are correct. This is the basis of virtual machine isolation.

### 5.3 enclaves and Opposite Direction Protection

Trusted execution environments such as Intel Software Guard Extensions reverse the usual model. They protect a user-mode enclave from the kernel and hypervisor by encrypting its memory and controlling entry points. This shows that user and supervisor protection is a design choice, not an absolute law of nature.

### 5.4 Supervisor Mode Access Prevention Trade-offs

Supervisor mode access prevention improves security but requires kernel code to use explicit access helpers for user pointers. A kernel that forgets to use them will fault, so enabling the feature can reveal bugs. It is now standard on most systems because the security gain is large.

### 5.5 Cross-Privilege Communication

User and kernel exchange data through system call arguments, shared buffers, and copy routines. Each transfer is a trust boundary. The kernel must copy data in and out carefully, checking lengths and validating pointers. This is why kernel APIs use dedicated functions rather than direct pointer dereference.


## 5.6 Extended Study Notes

### Context and Importance
User and supervisor permissions is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. They split memory into a restricted user zone and a privileged kernel zone enforced by the MMU. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study User and supervisor permissions, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
Processors define at least two privilege levels. The page table entry has a user or supervisor bit that the MMU checks against the current level on every access. User mode cannot access supervisor pages or run privileged instructions. Transitions to supervisor mode occur only through system calls, interrupts, and exceptions.

The kernel is mapped into every process at high addresses with supervisor-only permission. Hardware features such as supervisor mode access prevention stop kernel code from accidentally dereferencing user pointers; see [[MMU]]. Kernel pointer hiding complements KASLR by preventing address discovery; see [[KASLR]]. A confused deputy bug in the kernel can still undermine the boundary if arguments are not validated.

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
cat /proc/sys/kernel/kptr_restrict && cat /proc/kallsyms | head -n 3
```

Check pointer restriction and observe zeroed kernel addresses for unprivileged users. Read CPU flags for supervisor access prevention. Do not attempt to access kernel addresses from user code outside a controlled lab.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Assuming kernel and user code occupy separate address spaces.
- Treating pointer restriction as a substitute for fixing kernel bugs.
- Dereferencing user pointers directly in kernel code.
- Ignoring privilege transitions when analysing a crash.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A kernel oops occurs when a driver dereferences a user pointer. Check whether supervisor access prevention is enabled, then review the driver's argument validation. Fix the code to use the dedicated copy helpers rather than disabling the protection; see [[Memory-Protection-Limitations]].

The response to such a finding follows a consistent order. Confirm the observation with a second, independent tool. Check the configuration that controls the behaviour. Reproduce the result in an isolated environment. Identify the root cause before changing any setting. Fix the cause, add a regression test, and verify the fix with the same tools that found the problem. Avoid the temptation to disable a protection to make a symptom disappear, because that trades a visible failure for a hidden weakness; see [[Memory-Protection-Limitations]]. Once the fix is deployed, confirm that the original observation no longer occurs and keep the evidence for the record.

### Verification Checklist
1. Record the platform, operating system version, and tool versions before testing.
2. Confirm that the mechanism is supported by the hardware where relevant.
3. Confirm that the build includes the necessary compiler or linker options.
4. Confirm the runtime state with an operating system interface such as a `/proc` file.
5. Confirm that the expected protection or failure behaviour occurs in a controlled lab.
6. Record the exact commands and observations so the result can be compared later.
7. Restore any temporary configuration change before finishing the session.
8. Remove generated binaries and test output during cleanup.
9. Add a regression test so the finding cannot silently return in a future release.

### Historical Context
Early systems offered little protection against memory mistakes. Programs addressed memory directly, and a single error could corrupt the operating system. Virtual memory introduced a level of indirection that made permission checks possible. Hardware vendors then added dedicated bits and instructions, and compilers learned to insert checks automatically so protections could be applied without rewriting every program. Understanding this order explains why modern systems need cooperation across many layers. Each generation added a mechanism on top of assumptions established by the previous one, and those assumptions still shape the design today.

### Review Questions
1. What problem does User and supervisor permissions solve, and which step of an attack does it block?
2. Which layers must cooperate for it to work, and what happens when one is missing?
3. How would you verify that it is active on a system you are authorised to inspect?
4. What class of attack remains possible even when it is enabled?
5. Which bug classes does it prevent, and which does it only detect?
6. How does it interact with address randomisation and no-execute protection?
7. What would you record in a lab report to make the result reproducible?
8. Why is a detected failure not the same as a fixed bug?
9. How does the mechanism behave under optimisation or in a multithreaded program?
10. Where would you look first if a test showed the protection was absent?

Answering these questions from memory is a useful self-test. If an answer is unclear, return to the relevant section and to the related notes. The goal is not to memorise names but to explain the mechanism, its scope, and its limits to another person.

### Related Notes
See [[MMU]], [[KASLR]], [[Page-Tables]], and [[Windows-Memory-Protection]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

User and supervisor permissions divide memory into a restricted user zone and a privileged kernel zone. The MMU checks a bit in each page table entry on every access, and transitions to supervisor mode happen only through controlled system calls and exceptions. Hardware features such as supervisor mode access prevention close accidental bypasses. You can observe the boundary with `/proc/kallsyms`, `kptr_restrict`, a safe faulting C demo, and CPU feature flags. The next note covers no-execute protection, which is another bit in the same page table entry.

## References

- [Intel 64 and IA-32 Architectures Software Developer's Manual, Volume 3A: System Programming Guide](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel Corporation. Accessed 2026-11-25.
- [ARM Architecture Reference Manual, ARMv8-A](https://developer.arm.com/documentation/ddi0487/latest) — Arm Limited. Accessed 2026-11-25.
- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Microsoft Learn: Kernel-mode and user-mode](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/user-mode-and-kernel-mode) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
