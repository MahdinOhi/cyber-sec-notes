---
title: NX Bit
aliases:
  - No-Execute Bit
  - Execute Disable
  - Data Execution Prevention
tags:
  - operating-system-security
  - memory-protection
  - hardware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# NX Bit

> [!info]+ Key idea
>
> The no-execute bit marks a memory page as data-only so the CPU refuses to run instructions from it. It blocks the classic attack where an attacker places malicious code on the stack or heap and jumps to it.

## 1. Fundamentals of the NX Bit

The NX bit, short for no-execute bit, is a flag in a page table entry that tells the MMU whether instructions may be fetched from that page. If the bit is set, any attempt to execute code on the page causes a fault. The page can still be read and written; only execution is forbidden.

The feature is also called execute disable (XD) on Intel processors and execute never (XN) on ARM processors. The names differ but the idea is the same. It is a hardware feature, so the CPU enforces it even if the operating system has bugs in higher-level code.

Why is this useful? Many attacks work by putting attacker-controlled bytes into a buffer on the stack or heap, then changing the return address so the CPU jumps to those bytes. Without the NX bit, the CPU would happily run them. With the bit set on stack and heap pages, the jump causes a fault and the attack fails.

> [!note]+
>
> On 32-bit x86, the NX bit only exists when physical address extension is enabled and the processor supports it. This is a historical detail that explains early limitations of data execution prevention on old systems.

### 1.1 The Principle of Write-Xor-Execute

The NX bit implements a policy called write-xor-execute (W^X): a page should be writable or executable, never both. Program code is executable but read-only. Data pages are writable but non-executable. This policy removes the simplest path from "I can write memory" to "I can run my code". See [[W-X]] for a full discussion.

### 1.2 Real-World Names

| Platform | Name for the feature | Where configured |
|---|---|---|
| Intel and AMD x86 | XD (execute disable) bit in page table entry | Page table entry |
| ARM | XN (execute never) bit or UXN and PXN fields | Translation table entry |
| Windows | Data execution prevention (DEP) | Operating system policy plus hardware |
| Linux | NX bit support, exposed as `nx` in CPU flags | Page table entry plus kernel configuration |

## 2. Technical Internals: How Execution Is Blocked

### 2.1 The Execution Check

When the CPU fetches an instruction, the MMU checks the no-execute bit along with the other permissions. If the page is non-executable, an instruction fetch fault occurs. The kernel receives the fault and terminates the process with a segmentation fault signal. The data on the page remains readable and writable, so normal program behaviour is unaffected.

```mermaid
flowchart TD
    A["CPU attempts to fetch instruction"] --> B["MMU reads page table entry"]
    B --> C["NX bit set"]
    C --> D["Execution fault raised"]
    D --> E["Kernel sends segmentation fault"]
    B --> F["NX bit clear and other permissions valid"]
    F --> G["Instruction fetch succeeds"]
```

This diagram shows the decision at instruction fetch time. The check happens before the instruction runs. On a modern CPU the check is speculative in some cases, but the architectural rule is enforced before any lasting effect.

### 2.2 Setting the Bit in Linux

The Linux kernel marks different virtual memory areas with different permissions. Code mappings get execute permission and no write permission. Data, heap, and stack mappings get write permission but no execute permission. The `mmap` system call lets a program request `PROT_EXEC`, but security policies can refuse writable executable mappings.

The kernel also provides a protection flag called `READ_IMPLIES_EXEC` for legacy programs that expect executable memory. Modern programs should never rely on it. Some distributions removed this compatibility behaviour because it weakens protection.

### 2.3 Detecting Hardware Support

The CPU reports no-execute support through a feature flag. On Linux you can check `nx` in `/proc/cpuinfo`. On ARM the feature is architectural in ARMv7 and later with the right translation table format. The kernel logs whether it is using the feature during boot.

### 2.4 Interaction with Other Protections

The NX bit stops simple code injection but not code reuse. An attacker can chain existing executable instructions instead of injecting new ones, a technique called return-oriented programming; see [[ROP-Concepts]]. Control-flow protections such as shadow stacks and control-flow integrity address code reuse; see [[Shadow-Stacks]] and [[CFI]]. The NX bit is therefore necessary but not sufficient.

## 3. Security Analysis

### 3.1 What NX Blocks

- Stack shellcode: malicious bytes placed in a stack buffer and executed by jumping to the stack.
- Heap shellcode: malicious bytes placed in a heap buffer and executed by jumping to the heap.
- Some just-in-time spray attacks: large areas of injected code are blocked if they are non-executable.

### 3.2 What NX Does Not Block

- Return-oriented programming, which reuses existing code.
- Return-to-library calls, which jump to functions in shared libraries.
- Data-only attacks that change security-relevant variables without executing injected code.
- Attacks against memory that is legitimately executable and writable, if such a mapping exists.

### 3.3 Limitations and Misconceptions

- NX is not the same as a stack canary. Canaries detect stack corruption before a return; NX blocks execution after a jump. See [[Stack-Canaries]].
- NX does not prevent buffer overflows. It only limits what an attacker can do after one.
- Some architectures require operating system support to actually set the bit. Hardware capability alone is not enough.
- Just-in-time compilers need executable memory, so they create specific writable-then-executable regions. Attackers try to abuse these; hardened runtimes use dual mappings or permission switching.

### 3.4 Detection and Monitoring

A process that faults by trying to execute data is strong evidence of an attack or a serious bug. Security tools can log these faults. On Windows, DEP violations are recorded in the event log and shown to the user in some configurations; see [[DEP-Windows]].

## 4. Practical Implementation: Verifying NX Protection

### 4.1 Check CPU Support

```bash
grep -m 1 -o 'nx' /proc/cpuinfo
```

Purpose: test whether the CPU advertises no-execute support. Syntax: `grep -o` prints only the matched text, and `-m 1` stops at the first line. Privileges: none. Expected output: `nx` if supported, no output otherwise. Common errors: none on Linux. Security implication: without this flag the kernel cannot enforce NX on x86.

### 4.2 Inspect Stack Permissions

```bash
grep '\[stack\]' /proc/self/maps
```

Purpose: show the permission string of the stack mapping. Expected output: a line ending with `[stack]` and permissions such as `rw-p`. The third character being `-` means non-executable. Security implication: this confirms NX is applied to the stack of the current process.

### 4.3 A Safe C Demo of Execution Attempt on the Stack

This local educational demo stores a harmless byte pattern in a stack array and then tries to call it as a function. It will fault where NX is active. It contains no exploit code and does no damage.

```c
#include <stdio.h>

int main(void) {
    unsigned char data[16] = {0};
    void (*func)(void) = (void (*)(void))data;
    printf("about to attempt execution from a stack array\n");
    func();
    printf("this line will not be reached\n");
    return 0;
}
```

Compile and run.

```bash
gcc -Wall -Wextra -O0 -o nx_demo nx_demo.c
./nx_demo
```

Purpose: observe that execution from writable memory is blocked. Expected output: the first message, then a segmentation fault, and the last message never appears. Common errors: on systems with weak or disabled NX the behaviour may differ; this is why the demo belongs in a lab. The zero bytes on the stack are not valid instructions on all CPUs, so a fault could occur even without NX, but with NX the fault is guaranteed by protection. Security implication: the demonstration shows the policy, not an exploit technique.

Compile with standard protections:

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o nx_demo nx_demo.c
```

### 4.4 Checking ELF Segment Flags

```bash
readelf -l /bin/ls | grep -A 1 GNU_STACK
```

Purpose: show whether the executable requires an executable stack. Expected output: a GNU_STACK line whose flags are `RW`, not `RWE`. Security implication: `RWE` indicates a program that asks for an executable stack and weakens protection. Hardened distributions reject such binaries or warn about them.

## 5. Advanced Topics

### 5.1 NX and Just-in-Time Compilers

Browsers and language runtimes compile code at run time. They need memory that is writable during compilation and executable afterwards. Safe implementations map the same physical memory twice: once writable and non-executable, once executable and read-only. They switch which mapping is visible. Attackers target mistakes in this switching, which is why major browsers invest heavily in just-in-time hardening.

### 5.2 ARM Execute-Never and Privileged Execute-Never

ARM64 provides separate execute-never bits for user and privileged access. The user execute-never bit blocks user execution; the privileged execute-never bit blocks kernel execution from user pages. This pair supports both no-execute protection and kernel isolation. The ARM architecture manual defines these fields.

### 5.3 NX in Virtualised Environments

A hypervisor can enforce no-execute protection for guest memory using nested page tables. If the guest marks a page writable, the hypervisor can still mark it non-executable at the host level. This adds a second layer of defence against guest escapes.

### 5.4 NX Bypass Research

Researchers have shown that NX can be bypassed by changing a page's permission through a kernel bug, or by using code reuse. These findings drove the development of control-flow integrity and shadow stacks. See [[Memory-Protection-Research]] and [[Memory-Protection-Limitations]].

### 5.5 Performance

The no-execute bit adds essentially no runtime cost. The check is part of the existing permission logic in the MMU. This is one reason NX became universal quickly: strong protection with negligible performance loss.


## 5.6 Extended Study Notes

### Context and Importance
The no-execute bit is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It marks a page as data-only so the CPU refuses to fetch instructions from it. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study The no-execute bit, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
The no-execute bit is a flag in a page table entry. On instruction fetch the MMU checks the flag and raises a fault when the page is non-executable. Intel calls it XD and ARM calls it execute never. The operating system sets the bit on stack, heap, and data pages while leaving code pages executable.

The bit implements write-xor-execute and blocks injected shellcode; see [[W-X]]. It does not stop code reuse, which executes existing instructions in legitimate code pages; see [[ROP-Concepts]]. Just-in-time compilers need executable memory and use dual mappings or permission switching to respect the policy. Hardware support appears as the `nx` flag on x86.

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
grep -m 1 -o 'nx' /proc/cpuinfo && grep '\[stack\]' /proc/self/maps
```

The first command checks hardware support and the second shows the stack permission string. A third character of `-` confirms a non-executable stack. Check an executable with `readelf -l` for a GNU_STACK segment without RWE flags.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Assuming NX prevents buffer overflows.
- Treating a non-executable stack as proof that all data pages are protected.
- Ignoring just-in-time compilers that legitimately create executable memory.
- Building a test program at high optimisation so the invalid call is removed.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A program faults when it attempts to execute from a data array. Confirm the stack permission and hardware support. If both are correct, the fault is the protection working; find and fix the bug that redirected execution; see [[Stack-Corruption]]. Do not attempt to change the page permission to make the program run; see [[W-X]].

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
1. What problem does The no-execute bit solve, and which step of an attack does it block?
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
See [[W-X]], [[DEP-Windows]], [[ROP-Concepts]], and [[Page-Tables]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

The no-execute bit marks pages as data-only so the CPU refuses to run instructions from them. It is called XD on Intel, XN on ARM, and is exposed as data execution prevention in Windows. It blocks stack and heap shellcode but not code reuse, so it works best alongside canaries, address randomisation, and control-flow protections. You can verify it with `/proc/cpuinfo`, `/proc/self/maps`, a safe faulting C demo, and `readelf`. The next note explains the Windows implementation.

## References

- [Intel 64 and IA-32 Architectures Software Developer's Manual, Volume 3A: System Programming Guide](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel Corporation. Accessed 2026-11-25.
- [ARM Architecture Reference Manual, ARMv8-A](https://developer.arm.com/documentation/ddi0487/latest) — Arm Limited. Accessed 2026-11-25.
- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [man7.org: mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [Microsoft Learn: Data Execution Prevention](https://learn.microsoft.com/en-us/windows/win32/memory/data-execution-prevention) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
