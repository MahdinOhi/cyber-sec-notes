---
title: Kernel Address Space Layout Randomisation
aliases:
  - KASLR
  - Kernel ASLR
tags:
  - operating-system-security
  - memory-protection
  - exploitation-defense
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Kernel Address Space Layout Randomisation

> [!info]+ Key idea
>
> Kernel address space layout randomisation shifts the kernel's code and data in virtual memory at boot. It hides kernel addresses from an attacker who needs them to exploit a kernel bug.

## 1. Fundamentals of KASLR

Kernel address space layout randomisation (KASLR) applies the idea of user-space randomisation to the operating system kernel. At boot, the kernel chooses a random offset for its own code and data. An attacker who wants to exploit a kernel vulnerability must then guess where the kernel function or data structure lives.

User ASLR and kernel ASLR differ in an important way. User ASLR changes on every process start. KASLR changes only on every boot, because the kernel is loaded once into memory. This means an attacker has a stable target until the machine restarts. To compensate, systems hide kernel pointers and limit what unprivileged users can learn about the kernel layout.

Why is hiding kernel addresses valuable? A kernel exploit often needs to call a specific kernel function or overwrite a specific structure. Without the address, the exploit cannot aim. Randomisation turns a precise operation into a guess that may crash the system.

> [!note]+
>
> KASLR does not fix kernel bugs. It raises the cost of exploiting them. A kernel information leak that reveals one address can defeat randomisation for the whole boot session.

### 1.1 What Is Randomised

Depending on the kernel and architecture, KASLR may shift:

- The base address of the kernel image.
- The location of loaded kernel modules.
- The linear mapping of physical memory in kernel virtual space.
- The virtual address of the kernel stack for each process.

Not all kernels randomise all of these. Linux KASLR mainly randomises the kernel image and the module area. Some distributions add extra patches for finer-grained layout changes.

### 1.2 KASLR and CPU Hardware

KASLR is a software technique built on virtual memory. The kernel is mapped at a virtual address chosen at boot, and page tables translate it to the physical address where the boot loader placed it. Because of this, moving the kernel virtually is cheap. Physical placement is usually fixed by the boot loader.

## 2. Technical Internals: Boot-Time Randomisation

### 2.1 The Boot Sequence

```mermaid
flowchart TD
    A["Firmware starts boot loader"] --> B["Boot loader reads kernel image"]
    B --> C["Boot loader passes random seed or kernel picks one"]
    C --> D["Kernel selects random virtual offset"]
    D --> E["Kernel maps itself at randomised virtual address"]
    E --> F["Kernel sets up page tables"]
    F --> G["Kernel hides pointers from unprivileged users"]
    G --> H["System runs with hidden kernel layout"]
```

This diagram shows that the random offset is chosen early and applied when the kernel builds its page tables. Pointer hiding is a separate but related step. Without it, a user could read `/proc/kallsyms` and learn the layout despite randomisation.

### 2.2 Linux Boot Parameter

Linux KASLR is controlled by a boot parameter.

```bash
cat /proc/cmdline
```

Purpose: show the kernel command line used for the current boot. Expected output: a single line with parameters such as `BOOT_IMAGE`, `root`, and possibly `nokaslr`. Privileges: none. Common errors: none on Linux. Security implication: the presence of `nokaslr` means KASLR is disabled for this boot. Removing it requires editing the boot loader configuration and rebooting, which should be done only in a lab snapshot.

### 2.3 Pointer Restriction

Even with KASLR, kernel addresses must be hidden from unprivileged users.

```bash
cat /proc/sys/kernel/kptr_restrict
```

Purpose: show how kernel pointers are exposed. Expected output: 0, 1, or 2. Value 0 exposes addresses; 1 hides them from unprivileged users; 2 hides them from all but privileged processes. Security implication: a hardened system uses 1 or 2. Combined with KASLR, this prevents easy layout discovery.

### 2.4 Kernel Symbols

```bash
cat /proc/kallsyms | head -n 5
```

Purpose: attempt to read kernel symbol addresses. Expected output: as an unprivileged user with pointer restriction, addresses show as zeros; as root, real addresses appear. Security implication: the zeros show that the kernel is hiding its layout. This is a defence against KASLR bypass.

### 2.5 Module Loading

Kernel modules are loaded at run time. With KASLR, their base addresses are also randomised. The module loader allocates memory from a randomised region. An attacker who can load a module or read module information may learn addresses, so module loading is usually restricted to privileged users.

## 3. Security Analysis

### 3.1 What KASLR Stops

- Kernel exploits that use fixed addresses for functions or data.
- Rootkits that patch a known kernel location.
- Some return-oriented programming chains in kernel mode that rely on known gadget addresses.

### 3.2 What KASLR Does Not Stop

- Information leaks that reveal kernel pointers.
- Attacks that do not need addresses, such as overwriting a data structure reached through a known pointer.
- Speculative execution side channels that can map kernel memory without a pointer.
- Timing attacks that probe the layout indirectly.

### 3.3 The Pointer Leak Problem

A single leaked kernel pointer can reveal the random offset, because the relative positions of kernel functions are fixed in the image. Once the offset is known, the attacker can compute all other addresses. This is why pointer restriction and removal of debug output matter as much as randomisation itself. Memory disclosure bugs are covered in [[Memory-Disclosure]].

### 3.4 Impact of Failure

A kernel exploit that succeeds gives full control of the machine. It bypasses all user-space protections, can disable security modules, and can hide processes. KASLR is one layer that makes reaching that state harder. It is not a substitute for fixing kernel bugs.

## 4. Practical Implementation: Checking KASLR State

### 4.1 Confirm KASLR Is Active

Use the two checks together.

```bash
cat /proc/cmdline
cat /proc/sys/kernel/kptr_restrict
```

Purpose: check for `nokaslr` in the command line and read pointer restriction. Expected output: no `nokaslr` and a value of 1 or 2. Common errors: on some distributions pointer restriction is 0 by default, which is weaker. Security implication: both checks must pass for KASLR to be effective.

### 4.2 Compare Kernel Symbol Output Across Users

Run the symbol read as a normal user and as root in a lab.

```bash
cat /proc/kallsyms | head -n 3
sudo cat /proc/kallsyms | head -n 3
```

Purpose: see how pointer restriction changes output. Expected output: zeros for the normal user and real addresses for root. Security implication: this demonstrates that hiding pointers complements randomisation. Do not run the root version on a production machine as a routine check.

### 4.3 Check for Kernel Hardening Boot Parameters

```bash
cat /proc/cmdline | tr ' ' '\n' | grep -E 'kaslr|kptr|slab'
```

Purpose: split the command line into words and look for hardening-related parameters. `tr` replaces spaces with newlines; `grep -E` matches several patterns. Expected output: any matching parameters, or no output. Security implication: this is a quick audit step for a host review.

### 4.4 A Safe Local Note on Rebooting

Changing KASLR requires a boot parameter change and a reboot. Do this only in a virtual machine with a snapshot. Record the original command line so you can restore it. There is no safe way to toggle KASLR at runtime.

## 5. Advanced Topics

### 5.1 KASLR and Speculative Execution

Speculative execution attacks can read kernel memory regardless of KASLR because they exploit hardware behaviour rather than pointers. Page table isolation was introduced partly to defend against these attacks. KASLR remains useful against ordinary exploits but is not a defence against speculation side channels; see [[Memory-Protection-Limitations]].

### 5.2 KASLR Entropy

The number of possible kernel offsets depends on the virtual address space available to the kernel and on alignment constraints. A 64-bit kernel has much more entropy than a 32-bit one. Some kernels randomise more regions than others, which increases entropy. Low entropy makes brute force feasible.

### 5.3 Fine-Grained Kernel Randomisation

Research systems randomise function order inside the kernel image, not just the base address. This defeats attacks that compute a target from a single leaked pointer. These designs are complex because kernel code has many fixed address references; see [[Memory-Protection-Research]].

### 5.4 KASLR in Windows

Windows randomises the kernel image and drivers as part of its address randomisation policy. The mechanism differs from Linux but the goal is the same: force an attacker to guess kernel addresses. Windows also signs drivers, which limits the ability to introduce new kernel code. See the Kernel-Mode and User-Mode note in `06-Windows-Security/`.

### 5.5 Common Mistakes

- Assuming KASLR alone protects the kernel. It must be paired with pointer hiding and bug fixes.
- Leaving `nokaslr` in a boot configuration used for debugging and forgetting to remove it.
- Ignoring leaked pointers in kernel log messages visible to users.


## 5.6 Extended Study Notes

### Context and Importance
Kernel address space layout randomisation is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It shifts the kernel image at boot so exploits cannot rely on fixed kernel addresses. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Kernel address space layout randomisation, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
At boot the kernel selects a random virtual offset for its code and data and builds page tables accordingly. Unlike user ASLR, the layout changes only at reboot. Pointer restriction settings hide kernel addresses from unprivileged users, because a single leaked pointer reveals the offset and therefore every other kernel address.

KASLR raises the cost of kernel exploits but does not fix kernel bugs. It is defeated by information leaks and does not stop speculative execution side channels; see [[Memory-Disclosure]] and [[Memory-Protection-Limitations]]. User ASLR changes at every process start, while kernel randomisation changes only at boot; see [[ASLR-OS]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
cat /proc/cmdline && cat /proc/sys/kernel/kptr_restrict
```

The first command checks for `nokaslr` in the boot parameters. The second shows whether kernel pointers are hidden. Read `/proc/kallsyms` as an unprivileged user to see zeroed addresses when restriction is active. Do not change boot configuration outside a lab snapshot.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Leaving `nokaslr` in a debugging boot entry.
- Assuming pointer hiding is unnecessary when KASLR is on.
- Treating a kernel address leak as harmless.
- Changing boot settings without a snapshot and a way to restore them.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A report includes real kernel addresses from an unprivileged process. Check `kptr_restrict` and the boot parameters. If restriction is off, enable it in a lab and verify that addresses become zeroed. Investigate the logging path that exposed the pointer, because a leak defeats KASLR for the whole boot session; see [[Memory-Disclosure]].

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
1. What problem does Kernel address space layout randomisation solve, and which step of an attack does it block?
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
See [[ASLR-OS]], [[Memory-Disclosure]], [[User-and-Supervisor-Permissions]], and [[Memory-Protection-Limitations]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

Kernel address space layout randomisation shifts the kernel image at boot so an exploit cannot rely on fixed kernel addresses. It changes only at boot, so pointer hiding through `kptr_restrict` is essential to keep the layout secret. It blocks address-dependent kernel exploits but not information leaks or speculation attacks. You can check it with `/proc/cmdline`, `/proc/sys/kernel/kptr_restrict`, and `/proc/kallsyms`. The next note covers stack canaries, which detect stack corruption before an attacker can redirect control.

## References

- [Linux kernel documentation: kernel command line parameters](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Linux kernel documentation: sysctl kernel settings](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/kernel.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Microsoft Learn: Kernel-mode and user-mode](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/user-mode-and-kernel-mode) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
