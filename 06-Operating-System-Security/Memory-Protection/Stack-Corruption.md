---
title: Stack Corruption
aliases:
  - Stack Smashing
  - Stack Frame Corruption
tags:
  - operating-system-security
  - memory-protection
  - vulnerability
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Stack Corruption

> [!info]+ Key idea
>
> Stack corruption occurs when a write changes data in a function's stack frame. When it reaches saved return addresses or frame pointers, normal control flow can be redirected, so canaries and shadow stacks are used to detect or block it.

## 1. Fundamentals of Stack Corruption

The stack stores a frame for each active function call. A frame contains local variables, saved registers, a saved frame pointer, and a return address. The return address tells the CPU where to continue after the function ends.

Stack corruption happens when a program writes outside a local buffer and changes other parts of the frame. The most serious case is overwriting the return address, because the function will later jump to the value found there. Other cases include corrupting local variables, saved registers, or pointers stored in the frame.

Stack corruption is a subset of buffer overflow and a major cause of code execution attacks; see [[Buffer-Overflow]]. The stack is attractive to attackers because the return address sits near local buffers and is used automatically at function exit.

> [!note]+
>
> Corruption and exploitation are different. Corruption is the memory error. Exploitation is using it to change behaviour. This note explains the error and the defences using safe local demos.

### 1.1 What a Stack Frame Contains

A typical frame contains:

- Local variables and buffers.
- Saved callee-saved registers.
- A saved frame pointer, on architectures that use one.
- The return address placed by the call instruction.

The order varies with compiler, architecture, and optimisation level. Attackers must understand the exact layout, which is one reason address randomisation and canaries help.

### 1.2 Growth Direction

On most systems the stack grows from high addresses toward low addresses. A local buffer allocated in a frame sits at a lower address than the saved return address, so an overflow that writes toward higher addresses can reach the return address. This arrangement explains why classic stack overflows work; see [[Memory-Segments]].

## 2. Technical Internals: Frame Layout and Corruption

### 2.1 A Simplified Frame

```mermaid
flowchart TD
    A["Higher addresses: caller's frame"] --> B["Saved return address"]
    B --> C["Saved frame pointer"]
    C --> D["Saved registers"]
    D --> E["Local buffer"]
    E --> F["Other local variables"]
    F --> G["Lower addresses: next stack growth"]
```

In this layout an overflow from the local buffer toward higher addresses passes through saved registers and the frame pointer before reaching the return address. A canary is normally placed just below the saved control data so the overflow must cross it.

### 2.2 The Unsafe Pattern

```c
#include <stdio.h>
#include <string.h>

void vulnerable(const char *input) {
    char name[16];
    strcpy(name, input);
    printf("name: %s\n", name);
}

int main(int argc, char **argv) {
    if (argc < 2) {
        return 1;
    }
    vulnerable(argv[1]);
    return 0;
}
```

This local educational demo copies a command-line argument into a small stack buffer. A long argument overwrites memory beyond the buffer, eventually reaching saved frame data. Compile without protection only for comparison in a lab.

```bash
gcc -Wall -Wextra -O0 -fno-stack-protector -o stack_bad stack_corrupt.c
```

Expected behaviour with a long argument: undefined behaviour, often a crash. The exact result depends on the compiler and system, so it must not be relied on.

### 2.3 What Optimisation Changes

At high optimisation levels the compiler may remove the buffer, keep variables in registers, or reorder the frame. This is why security demos use `-O0` when showing layout. A real program is usually built with `-O2`, so its layout differs. Sanitizers help because they detect the logical error regardless of exact layout.

### 2.4 Canary Placement

With `-fstack-protector-strong`, the compiler places a random canary between local data and saved control data. Before returning, it compares the canary with the original value. A mismatch aborts the process; see [[Stack-Canaries]].

### 2.5 Shadow Stack Protection

A shadow stack stores a separate copy of the return address in protected memory. On return, the CPU compares the two values. An overflow that changes the normal return address is detected even if no canary is present; see [[Shadow-Stacks]].

## 3. Security Analysis

### 3.1 Impact Levels

- Low: a neighbouring local variable changes, causing wrong results.
- Medium: a saved register or frame pointer changes, causing a crash or incorrect control flow.
- High: the return address changes, allowing execution to be redirected.

Modern defences target the high-impact case but do not eliminate the low-impact ones. Non-control data attacks can change a security flag in the frame without touching the return address.

### 3.2 Detection Methods

- Stack canaries detect writes that cross the canary.
- Guard pages detect stack exhaustion at the outer boundary; see [[Guard-Pages]].
- AddressSanitizer detects out-of-bounds writes during testing.
- Debuggers show the frame layout and corrupted values; see [[GDB-Basics]].
- Compiler warnings identify unsafe functions before run time.

### 3.3 Mitigation

- Use bounded copies such as `snprintf`.
- Compile with `-fstack-protector-strong`.
- Use `-D_FORTIFY_SOURCE=2`.
- Enable no-execute stack with `-Wl,-z,noexecstack`.
- Use shadow stack hardware where available.
- Prefer memory-safe languages.

### 3.4 Limitations of Defences

Canaries are random but can be leaked. Shadow stacks protect only returns. No-execute protection blocks injected code but not code reuse. Address randomisation hides addresses but leaks defeat it. Combining them is essential; see [[Memory-Protection-Comparison]].

## 4. Practical Implementation: Observing Stack Corruption Safely

### 4.1 Build with Canaries

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -o stack_protected stack_corrupt.c
./stack_protected $(python3 -c 'print("A"*40)')
```

Purpose: see the canary detect the overflow. Expected output: a stack smashing detected message and an aborted process. Common errors: high optimisation may alter the layout, but the canary still triggers for this demo. Security implication: the abort prevents control hijack.

### 4.2 Build with AddressSanitizer

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -o stack_asan stack_corrupt.c
./stack_asan $(python3 -c 'print("A"*40)')
```

Purpose: get a precise report of the out-of-bounds write. Expected output: an ASan report naming `strcpy`, the buffer, and its size. Common errors: forgetting `-g` reduces source information. Security implication: ASan is the fastest way to find this bug during development; see [[AddressSanitizer]].

### 4.3 Inspect the Frame in GDB

```bash
gcc -Wall -Wextra -O0 -g -fno-stack-protector -o stack_gdb stack_corrupt.c
gdb -q ./stack_gdb
```

Purpose: prepare a debug build for exploring the stack frame. Inside GDB, useful commands include:

```text
break vulnerable
run AAAAAAAAAAAAAAAAAAAA
info frame
x/40gx $rsp
```

Explanation: `break vulnerable` sets a breakpoint at the function. `run` starts the program with an argument. `info frame` shows frame information. `x/40gx $rsp` examines forty 8-byte words from the stack pointer in hexadecimal. Expected output: a view of local storage and the saved return address. Security implication: this is a learning exercise to understand layout, not an exploit. Do not use GDB to construct exploit payloads.

### 4.4 The Safe Version

```c
#include <stdio.h>

void safe_function(const char *input) {
    char name[16];
    snprintf(name, sizeof(name), "%s", input);
    printf("name: %s\n", name);
}

int main(int argc, char **argv) {
    if (argc < 2) {
        return 1;
    }
    safe_function(argv[1]);
    return 0;
}
```

Compile with full hardening:

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,noexecstack -Wl,-z,relro,-z,now -o safe_stack safe_stack.c
```

Expected output with a long argument: a truncated name. Security implication: the frame is never overwritten.

## 5. Advanced Topics

### 5.1 Stack Pivoting

A stack pivot changes the stack pointer to point at attacker-controlled memory, often on the heap. Shadow stacks resist this because the shadow stack pointer does not move. Canaries do not resist it because the new frame may include a copied canary.

### 5.2 Return-Oriented Programming

Code-reuse attacks chain short instruction sequences ending in return. Stack corruption supplies the chain of addresses. No-execute protection forces attackers toward this technique, and shadow stacks plus control-flow integrity defend against it; see [[ROP-Concepts]].

### 5.3 Frame Pointer Omission

Compilers may omit the frame pointer register to free a register for other use. This changes frame layout and makes manual analysis harder. Debugging builds often keep the frame pointer with `-fno-omit-frame-pointer`.

### 5.4 Kernel Stack Corruption

Kernel stacks are smaller and shared in older kernels. Corruption there can overwrite thread information and credentials. The kernel uses its own stack canary and guard pages. Kernel exploits often target stack corruption in drivers.

### 5.5 Research Directions

Research examines automatic stack layout randomisation, hardware tagging of control data, and formal verification of compiler-inserted checks. See [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Importance
Stack corruption is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It changes data in a function frame and can reach the saved return address. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Stack corruption, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
A frame holds local variables, saved registers, and a return address. The stack grows toward lower addresses, so an upward overflow from a local buffer can reach saved control data. A canary placed before that data is checked at return, and a shadow stack compares the return address against a protected copy.

Not all corruption reaches the return address. A small overflow can change a neighbouring variable and alter results without any crash; see [[Memory-Corruption-Root-Causes]]. Canaries detect crossing writes, guard pages detect exhaustion, and no-execute plus randomisation reduce exploitation; see [[Guard-Pages]] and [[NX-Bit]]. Use `-O0 -g` when studying layout because optimisation changes frames.

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O0 -g -fno-stack-protector -o demo demo.c && gdb -q -batch -ex 'break vulnerable' -ex run -ex 'info frame' ./demo
```

Build a debug program with a stack buffer and inspect its frame in GDB. Use `x/16gx $rsp` to view stack words. This is a learning exercise about layout; do not construct payloads with it.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Using high optimisation and misreading the frame.
- Assuming every stack write is detected.
- Treating a canary abort as a complete fix.
- Running a crashing demo outside a lab.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A crash report points to a return instruction with an invalid address. Check the canary and shadow stack state in a lab reproduction. If the return address was changed, find the overflow with ASan and fix the copy; see [[Stack-Canaries]]. If returns are protected, consider a corrupted function pointer and review CFI; see [[CFI]].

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
1. What problem does Stack corruption solve, and which step of an attack does it block?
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
See [[Buffer-Overflow]], [[Stack-Canaries]], [[Shadow-Stacks]], and [[GDB-Basics]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

Stack corruption changes data in a function frame and can reach saved return addresses. The stack grows downward, so an upward overflow from a local buffer reaches control data. Canaries detect the write, shadow stacks protect the return, and no-execute plus randomisation reduce exploitation. You can observe detection with canaries and ASan and inspect layout with GDB, using only local demos. The next note covers heap corruption.

## References

- [GCC documentation: Code Gen Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html) — GNU Project. Accessed 2026-11-25.
- [Clang documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [GDB documentation](https://www.gnu.org/software/gdb/documentation/) — GNU Project. Accessed 2026-11-25.
- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Intel Control-Flow Enforcement Technology Specification](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-control-flow-enforcement-technology.html) — Intel Corporation. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
