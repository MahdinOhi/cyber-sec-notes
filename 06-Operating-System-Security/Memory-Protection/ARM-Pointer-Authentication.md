---
title: ARM Pointer Authentication
aliases:
  - PAC
  - Pointer Authentication Codes
  - ARM PA
tags:
  - operating-system-security
  - memory-protection
  - hardware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ARM Pointer Authentication

> [!info]+ Key idea
>
> ARM pointer authentication adds a small cryptographic signature to a pointer. A corrupted pointer fails verification, so return addresses and function pointers cannot be forged without knowing the key.

## 1. Fundamentals of ARM Pointer Authentication

ARM pointer authentication (PAC) is a hardware feature that protects pointers by attaching a short authentication code. The processor computes the code from the pointer value, a context value, and a secret key. The code is stored in unused high bits of the pointer. Before the pointer is used for control flow, the processor verifies the code. If it does not match, the pointer is considered invalid.

The key idea is that an attacker who can write memory can change a pointer but cannot compute a valid signature without the key. A return address modified by a buffer overflow will fail verification. This protects the backward edge of control flow without needing a second stack; see [[Shadow-Stacks]] for the alternative.

PAC can protect:

- Return addresses on the stack.
- Function pointers stored in memory.
- Virtual table pointers in C++.
- Code pointers in kernel data structures.

> [!note]+
>
> The authentication code is short, so it is not a cryptographic defence against an attacker who can try many guesses. It is a practical integrity check that makes blind corruption fail. ARM documentation describes the exact code sizes and key management.

### 1.1 Where the Signature Lives

A 64-bit pointer does not use all 64 bits for an address. The upper bits are often unused or can be ignored by the translation hardware. PAC stores a short code in those bits. When the pointer is used, the code is checked and removed. The pointer that reaches the MMU is the original address.

This means PAC does not change the address space or page tables. It is a property of the pointer value itself, enforced by instructions that sign and verify.

### 1.2 Keys and Contexts

ARM defines several keys, typically for user and kernel code, with separate keys for instruction and data pointers. A context value can be mixed into the signature so that a pointer signed in one context is not valid in another. This prevents an attacker from taking a valid signed pointer from one location and reusing it elsewhere.

The operating system manages the keys and sets them during context switches. User code cannot read the keys directly.

## 2. Technical Internals: Signing and Verification

### 2.1 The Instruction Flow

The compiler inserts a signing instruction when a return address is stored and a verification instruction before it is used. The hardware computes the code with a key and context, stores it in the pointer, and later verifies it.

```mermaid
flowchart TD
    A["Function call begins"] --> B["Compute return address"]
    B --> C["Sign address with key and context"]
    C --> D["Store signed pointer on stack"]
    D --> E["Function body runs"]
    E --> F["Before return, load signed pointer"]
    F --> G["Verify signature"]
    G --> H["Signature valid"]
    H --> I["Strip code and return"]
    G --> J["Signature invalid"]
    J --> K["Processor fault and process stops"]
```

This diagram shows that the signature travels with the pointer. There is no separate stack. The check happens immediately before control transfer.

### 2.2 Signing Variants

ARM provides instructions that sign a pointer with or without a context value. A context value makes the signature specific to a location or purpose. Compilers use context where possible to prevent reuse of signed pointers. For example, a return address can be signed with the current stack pointer as context.

### 2.3 Authentication Modes

A verification failure either produces an invalid pointer that causes a fault when used, or raises an exception immediately, depending on the instruction used. Software can also deliberately fail authentication as a branch marker.

### 2.4 Compiler Support

GCC and Clang support pointer authentication through flags such as `-msign-return-address` on ARM64. The compiler inserts signing and verification instructions at function entry and exit. More complete schemes require compiler changes for function pointers and virtual tables.

### 2.5 Operating System Support

The kernel must save and restore key registers on context switches, set up keys for new processes, and handle authentication faults. Linux added pointer authentication support for ARM64 over several releases. The boot firmware must also enable the feature.

## 3. Security Analysis

### 3.1 What PAC Stops

- Stack return address overwrites, because the forged address has no valid signature.
- Function pointer corruption in memory.
- Reuse of a signed pointer in a different context, when context values are used.
- Some code-reuse attacks that rely on forging control data.

### 3.2 What PAC Does Not Stop

- Data-only attacks that do not use pointers for control flow.
- Reuse of a pointer that was legitimately signed and leaked.
- Attacks that can sign pointers through a confused deputy, if signing instructions are reachable.
- Systems where the feature is present in hardware but disabled in software.

### 3.3 Comparison with Intel CET

| Property | ARM pointer authentication | Intel CET |
|---|---|---|
| Mechanism | Cryptographic signature on pointer | Separate shadow stack plus target markers |
| Extra memory | None for basic return protection | Shadow stack region |
| Forward edge | Can sign function pointers | Indirect branch tracking |
| Key management | Hardware keys managed by OS | No keys needed |
| Deployment complexity | Requires key and instruction support | Requires shadow stack mapping and markers |

Both approaches aim to stop code reuse. PAC is compact; CET is simpler conceptually.

### 3.4 Impact of a Violation

An authentication failure faults the process. Like other control-flow protections, this is a safe failure that may cause a denial of service if triggered repeatedly. Monitoring these faults gives an exploitation signal.

## 4. Practical Implementation: Checking PAC Support

Commands in this section apply to ARM64 Linux systems. On x86 the feature flags will be absent.

### 4.1 Check CPU Support

```bash
grep -m 1 flags /proc/cpuinfo | tr ' ' '\n' | grep -i 'paca'
```

Purpose: test for ARM pointer authentication support. `tr` splits flags, and `grep -i` ignores case. Expected output: `paca` or a related flag if supported, no output otherwise. Common errors: the flag name differs by kernel version. Security implication: hardware support is only the first requirement.

### 4.2 Check Kernel Configuration

```bash
grep -i 'ARM64_PTR_AUTH' /boot/config-$(uname -r)
```

Purpose: check whether the running kernel was built with pointer authentication support. Expected output: a configuration line such as `CONFIG_ARM64_PTR_AUTH=y` if enabled. Common errors: the configuration file may not be present on all distributions. Security implication: the kernel must enable the feature for user programs to use it.

### 4.3 Compile with Pointer Authentication

```bash
clang --target=aarch64-linux-gnu -Wall -Wextra -O2 -msign-return-address=all -o pac_demo pac_demo.c
```

Purpose: compile an ARM64 program with return address signing. `-msign-return-address=all` signs all return addresses. Expected output: an ARM64 binary containing signing and verification instructions. Common errors: this requires an ARM64 toolchain and cannot run on x86. Security implication: the compiler side of the protection is active.

### 4.4 Inspect the Instructions

```bash
aarch64-linux-gnu-objdump -d pac_demo | grep -E 'pac|aut' | head -n 5
```

Purpose: find pointer authentication instructions in the binary. Expected output: lines with `pac` for signing and `aut` for verification. Common errors: the cross toolchain may not be installed. Security implication: presence of these instructions confirms the feature was compiled in.

### 4.5 A Safe Explanatory C Example

```c
#include <stdio.h>

int multiply(int a, int b) {
    return a * b;
}

int main(void) {
    printf("result: %d\n", multiply(3, 4));
    return 0;
}
```

On an ARM64 system with PAC enabled, the return from `multiply` is verified against its signature. Expected output: `result: 12`. This program is a normal function call demo with no exploit content.

## 5. Advanced Topics

### 5.1 Pointer Authentication and C++ Virtual Calls

C++ virtual tables store function pointers in writable or partially writable memory. Signing those pointers prevents an attacker from replacing them with arbitrary code addresses. This is a major use case because virtual table corruption is a common exploitation path.

### 5.2 Kernel Pointer Authentication

The kernel has separate keys for kernel pointers. Kernel code pointers can be signed to prevent kernel code-reuse attacks. The kernel must manage keys carefully across user and kernel transitions.

### 5.3 PAC Bypass Research

Researchers have shown that PAC can be bypassed when an attacker can call a signing gadget to sign a chosen pointer, or when authentication failures are treated as data rather than exceptions. Defences include removing signing gadgets and using context values. See [[Memory-Protection-Research]].

### 5.4 Pointer Authentication on Apple Platforms

Apple introduced pointer authentication on ARM64e devices, including a variant that uses a context value derived from the stack pointer. This hardened return addresses and function pointers in user space. Documentation from Apple and ARM describes the deployment model.

### 5.5 Performance

Pointer authentication adds a few instructions per protected pointer. The cost is low, and the absence of a shadow stack saves memory. This makes PAC attractive for mobile and large-scale deployments.


## 5.6 Extended Study Notes

### Context and Importance
ARM pointer authentication is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It signs pointers with a secret key so a forged return address or function pointer fails verification. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study ARM pointer authentication, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
The processor computes a short authentication code from the pointer, a context value, and a key, then stores the code in unused bits of the pointer. A verification instruction recomputes the code before the pointer is used for control flow. A corrupted pointer fails the check and faults. Keys are managed by the operating system and are not visible to user code.

Unlike a shadow stack, pointer authentication does not need a second memory region. It works within the existing pointer representation, which makes it compact. It can protect return addresses, function pointers, and virtual table pointers. It requires hardware, kernel key management, and compiler support, and it can be bypassed if an attacker can call a signing gadget; see [[Shadow-Stacks]] and [[Intel-CET]] for alternative approaches.

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
grep -m 1 flags /proc/cpuinfo | tr ' ' '\n' | grep -i paca
```

This command checks ARM64 feature flags for pointer authentication support on a system where the feature is available. On x86 there will be no match. Combine it with a kernel configuration check and an inspection of compiled instructions to confirm the whole stack.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Assuming a CPU flag means the feature is enabled for processes.
- Ignoring compiler and loader support, which are also required.
- Forgetting that a leaked signed pointer remains valid in its context.
- Running ARM64 commands on an x86 host and misreading the empty result.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A program faults on return on an ARM64 lab system. Check the CPU flags and kernel configuration first. Disassemble the function and look for signing and authentication instructions. If they are present, inspect the exception type and determine whether a corrupted return address failed verification. Review nearby code for an overflow into the saved frame and fix it with bounded copies; see [[Stack-Corruption]].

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
1. What problem does ARM pointer authentication solve, and which step of an attack does it block?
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
See [[Intel-CET]], [[Shadow-Stacks]], [[CFI]], and [[Memory-Protection-Limitations]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

ARM pointer authentication signs pointers with a secret key and context, so corrupted control data fails verification. It protects return addresses and function pointers without a second stack. It requires hardware, kernel key management, and compiler support, and it can be bypassed if signing gadgets are available. You can check CPU flags, kernel configuration, and compiled instructions on ARM64 systems. The next note compares the memory protection mechanisms covered so far.

## References

- [ARM Architecture Reference Manual, ARMv8-A](https://developer.arm.com/documentation/ddi0487/latest) — Arm Limited. Accessed 2026-11-25.
- [Arm: Pointer Authentication documentation](https://developer.arm.com/documentation/100076/latest) — Arm Limited. Accessed 2026-11-25.
- [GCC documentation: AArch64 options](https://gcc.gnu.org/onlinedocs/gcc/AArch64-Options.html) — GNU Project. Accessed 2026-11-25.
- [Clang documentation: AArch64 command line options](https://clang.llvm.org/docs/ClangCommandLineReference.html) — LLVM Project. Accessed 2026-11-25.
- [Linux kernel documentation: ARM64 pointer authentication](https://www.kernel.org/doc/html/latest/arch/arm64/pointer-authentication.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
