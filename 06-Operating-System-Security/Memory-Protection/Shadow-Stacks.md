---
title: Shadow Stacks
aliases:
  - Shadow Stack
  - Backward Edge Protection
tags:
  - operating-system-security
  - memory-protection
  - hardware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Shadow Stacks

> [!info]+ Key idea
>
> A shadow stack is a second, protected stack that stores a copy of each return address. On function return the CPU compares the normal return address with the shadow copy, so an overwrite on the normal stack is detected.

## 1. Fundamentals of Shadow Stacks

A shadow stack is a hidden stack used only for control-flow data. When a function is called, the CPU pushes the return address onto both the normal stack and the shadow stack. When the function returns, the CPU compares the two. If they differ, someone has modified the normal return address, and the processor raises an exception.

The shadow stack holds only return addresses, not local variables. It is protected by memory permissions that ordinary code cannot write. In hardware implementations, special instructions update it, and the memory is marked so that normal stores fail. This makes it much stronger than a canary, which relies on a random value stored next to the data it protects.

Shadow stacks protect the backward edge of control flow, meaning function returns. Return-oriented programming depends on modifying return addresses or the stack pivot; see [[ROP-Concepts]]. A shadow stack blocks the simplest forms of that attack.

> [!note]+
>
> A shadow stack is different from a stack canary. A canary is a random value checked by software. A shadow stack is a separate protected structure maintained by hardware or a runtime, holding the real return address.

### 1.1 Why a Separate Stack

The normal stack must be writable because functions store local variables there. That makes its return addresses writable too. Moving the return address to a separate structure with stricter permissions removes the problem. The separation follows the principle of write-xor-execute applied to control data: control data lives where ordinary code cannot write.

### 1.2 Hardware and Software Shadow Stacks

- Hardware shadow stacks: the CPU maintains the shadow stack and performs the comparison. Intel control-flow enforcement technology is an example; see [[Intel-CET]].
- Software shadow stacks: a compiler or runtime maintains a parallel stack in ordinary memory. It is cheaper to deploy but can be bypassed if an attacker can write the shadow copy.

Hardware implementations are preferred because the protection does not depend on a program following a convention.

## 2. Technical Internals: The Return Check

### 2.1 Call and Return Sequence

On a call, the CPU performs two pushes. The return address goes to the normal stack for ordinary use and to the shadow stack for protection. On a return, the CPU pops from both stacks and compares them.

```mermaid
flowchart TD
    A["Call instruction executes"] --> B["Push return address on normal stack"]
    B --> C["Push same return address on shadow stack"]
    C --> D["Function body runs"]
    D --> E["Return instruction executes"]
    E --> F["Pop return address from both stacks"]
    F --> G["Addresses match"]
    G --> H["Control transfers to caller"]
    F --> I["Addresses differ"]
    I --> J["Exception raised and process stops"]
```

This diagram shows the protection point at return time. If an overflow changed the normal return address, the comparison fails before control transfers.

### 2.2 Memory Protection for the Shadow Stack

The shadow stack area is mapped with special permissions. Ordinary store instructions are blocked. Only dedicated instructions such as shadow stack push and pop can modify it. The CPU also prevents a program from reading or writing the shadow stack through aliases.

On x86 with control-flow enforcement technology, the shadow stack is managed through a register that points to the current shadow stack. The memory is marked with a special page type. On ARM, pointer authentication provides a different mechanism that signs return addresses rather than storing duplicates; see [[ARM-Pointer-Authentication]].

### 2.3 Shadow Stack Management

Calls and returns must stay balanced. A program that uses longjmp, exceptions, or custom stack switching must update the shadow stack correctly. Hardware provides instructions to pop entries and to restore the shadow stack pointer. Runtime libraries must be updated to use them. This is one reason shadow stack support took time to appear in mainstream systems.

### 2.4 Interaction with Signal Handling

When a signal interrupts a program, the kernel builds a signal frame on the stack. With shadow stacks enabled, the kernel must also create a matching frame on the shadow stack. On return from the signal handler, both stacks are restored consistently. Kernel support is therefore required, not just compiler support.

### 2.5 Unwinding and Debuggers

Debuggers and exception unwinders walk the stack to produce a backtrace. With a shadow stack, they may use it as a trusted source of return addresses. This improves reliability when the normal stack is corrupted.

## 3. Security Analysis

### 3.1 What Shadow Stacks Stop

- Stack buffer overflows that overwrite a return address.
- Return-oriented programming chains that rely on fake return addresses.
- Stack pivots that move the stack pointer to attacker-controlled memory, because the shadow stack pointer does not move with it.

### 3.2 What Shadow Stacks Do Not Stop

- Corruption of function pointers used for indirect calls, which is the forward edge; control-flow integrity addresses this; see [[CFI]].
- Data-only attacks that change variables without altering control flow.
- Attacks on systems where the shadow stack is not enabled or where the runtime can be tricked into restoring a forged shadow pointer.

### 3.3 Comparison with Canaries

| Property | Stack canary | Shadow stack |
|---|---|---|
| Where the check value lives | On the normal stack | In a separate protected stack |
| Who checks | Compiler-inserted software | CPU hardware |
| Random secret needed | Yes | No |
| Detects non-return corruption | Sometimes | No |
| Overhead | Low | Low with hardware |

Shadow stacks are stronger for return addresses but do not replace canaries for other local data.

### 3.4 Impact of a Violation

A shadow stack violation raises a processor exception. The operating system usually terminates the process. Repeated violations are a useful detection signal in a monitored environment.

## 4. Practical Implementation: Observing Shadow Stack Support

### 4.1 Check CPU Feature Flags on Linux

```bash
grep -m 1 -o 'shstk' /proc/cpuinfo
```

Purpose: test whether the CPU advertises shadow stack support as part of control-flow enforcement technology. Expected output: `shstk` if supported, no output otherwise. Common errors: older kernels or CPUs omit the flag. Security implication: hardware support alone is not enough; the kernel and toolchain must also enable it.

### 4.2 Check Linux Kernel Support

```bash
cat /proc/cpuinfo | grep -m 1 flags
```

Purpose: display the full feature flags line, which may include `shstk` and `ibt`. `ibt` is indirect branch tracking, the forward-edge feature of the same technology. Expected output: a long line of feature names. Security implication: both flags together indicate full control-flow enforcement support on the processor.

### 4.3 Compile with CET in a Lab

```bash
gcc -Wall -Wextra -O2 -fcf-protection=full -o cet_demo cet_demo.c
```

Purpose: build a program with Intel control-flow enforcement instructions. `-fcf-protection=full` enables shadow stack and indirect branch tracking where the toolchain supports them. Expected output: a binary containing CET markers, verifiable with `readelf`. Common errors: older binutils may not recognise the flag. Security implication: the protection activates only if the CPU and kernel support the feature.

### 4.4 Inspect the Binary for CET Notes

```bash
readelf -n cet_demo | grep -i -A 2 cet
```

Purpose: look for control-flow enforcement notes in the ELF file. Expected output: notes describing shadow stack and indirect branch tracking if the toolchain inserted them. Common errors: no output if the feature was not enabled. Security implication: this confirms the build side of the protection.

### 4.5 A Safe Explanatory C Example

This program shows a normal function call and return. It is used to discuss where the shadow copy would be stored. It contains no exploit.

```c
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

int main(void) {
    int result = add(2, 3);
    printf("result: %d\n", result);
    return 0;
}
```

Compile and run with CET.

```bash
gcc -Wall -Wextra -O2 -fcf-protection=full -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o cet_add cet_add.c
./cet_add
```

Expected output: `result: 5`. Security implication: on a CET-enabled system, the return from `add` is checked against the shadow copy.

## 5. Advanced Topics

### 5.1 Shadow Stacks in the Linux Kernel

The Linux kernel has supported user shadow stacks on x86 with suitable hardware and glibc versions. Enabling it requires CPU, kernel, loader, and application support. This layered requirement shows why hardware security features take years to become default.

### 5.2 Shadow Stacks in Windows

Windows supports hardware-enforced stack protection on compatible processors. It is exposed through exploit protection settings and requires the program to be compiled with the appropriate flags. See the Exploit Protection note in `06-Windows-Security/` and [[Intel-CET]].

### 5.3 Return Address Signing as an Alternative

ARM pointer authentication signs return addresses and stores the signature with the pointer. A corrupted return address fails signature verification. This avoids a second stack but requires hardware support; see [[ARM-Pointer-Authentication]].

### 5.4 Shadow Stack Bypass Research

Researchers have shown that shadow stacks can be bypassed if an attacker can call a function that pops shadow stack entries, or if a signal handler can be manipulated. Defences include restricting those instructions and careful runtime design. See [[Memory-Protection-Research]].

### 5.5 Performance

Hardware shadow stacks add little overhead because push, pop, and compare are simple operations. Some workloads see a small cost from extra memory traffic. The security benefit is considered worth it.


## 5.6 Extended Study Notes

### Context and Importance
Shadow stacks is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. They keep a protected copy of return addresses and check it on function return. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Shadow stacks, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
On a call the CPU pushes the return address to the normal stack and to a shadow stack stored in protected memory. On return it pops both and compares them. Ordinary stores cannot modify the shadow stack. Hardware implementations use a dedicated pointer register and special instructions, while software implementations maintain a parallel stack in ordinary memory and are weaker.

Shadow stacks protect the backward edge of control flow but not indirect calls, which need control-flow integrity; see [[CFI]]. Signal handling and stack switching require careful management so both stacks stay consistent. ARM provides pointer authentication as an alternative that signs pointers instead of duplicating them; see [[ARM-Pointer-Authentication]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
grep -m 1 flags /proc/cpuinfo | tr ' ' '\n' | grep -E 'shstk|ibt'
```

Check CPU support for shadow stacks and indirect branch tracking. Compile with `-fcf-protection=full` and inspect ELF notes with `readelf -n`. Confirm that the kernel and loader support the feature before drawing conclusions about runtime protection.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Assuming the CPU flag means the feature is active for a process.
- Ignoring runtime and signal-handler support.
- Treating a shadow stack as protection for function pointers.
- Comparing hardware and software shadow stacks as equally strong.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A CET-enabled process faults on return. Check CPU flags, binary notes, and loader behaviour. If shadow stack protection is active, the fault likely means a return address was modified; find the stack corruption with ASan and fix it; see [[Stack-Corruption]].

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
1. What problem does Shadow stacks solve, and which step of an attack does it block?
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
See [[Intel-CET]], [[CFI]], [[ARM-Pointer-Authentication]], and [[Stack-Canaries]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

A shadow stack keeps a protected copy of return addresses so a return can be checked against it. It blocks return-address overwrites and return-oriented programming without relying on a random secret. It needs hardware support, kernel changes, and compiler flags, and it protects only the backward edge of control flow. You can check support with CPU flags, build with `-fcf-protection=full`, and inspect ELF notes. The next note covers Intel control-flow enforcement technology in detail.

## References

- [Intel Control-Flow Enforcement Technology Specification](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-control-flow-enforcement-technology.html) — Intel Corporation. Accessed 2026-11-25.
- [Intel 64 and IA-32 Architectures Software Developer's Manual, Volume 3A](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel Corporation. Accessed 2026-11-25.
- [GCC documentation: Code Gen Options, -fcf-protection](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html) — GNU Project. Accessed 2026-11-25.
- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Hardware-enforced Stack Protection](https://learn.microsoft.com/en-us/windows/security/threat-protection/microsoft-defender-atp/hardware-enforced-stack-protection) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
