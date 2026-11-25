---
title: Stack Canaries
aliases:
  - Stack Protector
  - Stack Cookies
tags:
  - operating-system-security
  - memory-protection
  - compiler-defense
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Stack Canaries

> [!info]+ Key idea
>
> A stack canary is a random value placed between local variables and the saved return address. If a buffer overflow overwrites the return address, the canary changes first, and a check before the function returns detects the corruption and stops the program.

## 1. Fundamentals of Stack Canaries

A stack canary, also called a stack cookie, is a small random value stored on the stack near the saved return address. The compiler inserts code to write the canary when a function starts and to check it before the function returns. If the value has changed, the program aborts instead of continuing.

The idea comes from the canary in a coal mine. A miner used a bird as an early warning for dangerous gas. If the bird died, the miners left. A stack canary is an early warning for stack corruption: if the value is damaged, the program stops before the attacker can use the corrupted return address.

Stack canaries specifically target stack buffer overflows. In a typical stack frame, local buffers and the saved return address sit near each other. An overflow that writes past a buffer can reach the return address. With a canary in between, the overflow must pass through the canary first. The check catches it.

> [!note]+
>
> Canaries do not prevent the overflow itself. They detect it before control transfers. The memory may already be corrupted, so the safe response is to terminate the process.

### 1.1 Where the Canary Lives

The canary sits between local variables and the saved frame data, which includes the saved return address and saved registers. The exact position depends on the compiler and architecture. Some designs place it closer to the local variables so that any overflow that reaches control data must cross it.

The canary value is generated at program start from a random source. It is stored in a global location that is protected or thread-local, so an attacker cannot easily read it. On Linux the value comes from the kernel's random number generator and is placed in a special area of the process.

## 2. Technical Internals: Compiler Implementation

### 2.1 The Protected Function Sequence

The compiler adds three steps to a function that needs protection:

1. At function entry, load the canary value and store it on the stack.
2. Run the function body normally.
3. Before returning, compare the stored canary with the original value. If they differ, call a failure handler that terminates the process.

```mermaid
flowchart TD
    A["Function called"] --> B["Load canary from protected storage"]
    B --> C["Store canary on stack near return address"]
    C --> D["Run function body"]
    D --> E["Overflow occurs in a local buffer"]
    E --> F["Before return, compare canary"]
    F --> G["Canary unchanged"]
    G --> H["Return normally"]
    F --> I["Canary changed"]
    I --> J["Call failure handler and abort"]
```

This diagram shows that the check happens after the function body and before the return. If an overflow reached the canary, the abort prevents the corrupted return address from being used.

### 2.2 Compiler Flags

GCC and Clang support several stack protector modes:

- `-fstack-protector`: protects functions that have local arrays above a small size.
- `-fstack-protector-strong`: protects functions with local arrays, address-taken locals, or variable length arrays. This is the recommended default.
- `-fstack-protector-all`: protects every function. It has higher overhead.
- `-fno-stack-protector`: disables the feature, used only for comparison in a lab.

`-fstack-protector-strong` gives good coverage with modest performance cost, which is why most distributions use it.

### 2.3 Termination Handler

When the canary check fails, the program calls a handler such as `__stack_chk_fail`. The handler reports a stack smashing detected message and terminates the process. On glibc the message is written to standard error and the process exits with an abort status. This behaviour is a safe failure mode: it may crash a service, but it prevents code execution.

### 2.4 Limitations on Which Functions Are Protected

A function with no local arrays may not get a canary, because it is considered safe. However, an attacker can sometimes overflow a neighbouring frame into a less protected one. `-fstack-protector-strong` and `-fstack-protector-all` reduce this gap. Optimisation can also change stack layout, so the same source may behave differently at different optimisation levels.

### 2.5 Canaries and Threads

Each thread has its own canary value. The value is stored in thread-local storage so that one thread cannot influence another's canary. This matters because threads share an address space but have separate stacks.

## 3. Security Analysis

### 3.1 What Canaries Stop

- Classic stack buffer overflow that overwrites a return address with a code address.
- Overflows that corrupt saved frame pointers or other control data next to the canary.
- Many automated exploit attempts that assume a contiguous overwrite path.

### 3.2 What Canaries Do Not Stop

- Overflows that stop before the canary, such as overwriting only a neighbouring variable.
- Heap overflows, because canaries are a stack feature.
- Attacks that leak the canary and then write it back, preserving the original value.
- Non-control data attacks that change a security flag without touching control data.
- Attacks that bypass the return address entirely, such as overwriting a function pointer stored far from the canary.

### 3.3 Canary Leaks

If a program prints stack contents or lets an attacker read beyond a buffer, the canary can be leaked. A careful attacker can include the original canary in the overflow payload so the check passes. This is why canaries are combined with address randomisation and why information disclosure bugs are serious. See [[Memory-Disclosure]].

### 3.4 Impact of a Failed Canary

A failed canary aborts the process. In a server this can be a denial of service, but it is far better than code execution. Monitoring repeated canary failures is useful: they may indicate a scanning attempt or a bug that needs fixing.

## 4. Practical Implementation: Observing Canaries

### 4.1 Compile a Vulnerable Local Demo

This program has a deliberately unsafe buffer copy. It is a local educational demo only. Do not use it outside a lab.

```c
#include <stdio.h>
#include <string.h>

void vulnerable(const char *input) {
    char buffer[16];
    strcpy(buffer, input);
    printf("buffer contains: %s\n", buffer);
}

int main(int argc, char **argv) {
    if (argc < 2) {
        return 1;
    }
    vulnerable(argv[1]);
    return 0;
}
```

Compile with the stack protector.

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -o canary_demo canary_demo.c
```

Purpose: build a program where a long argument overflows a local buffer. `strcpy` copies without a length check. Expected behaviour on a long argument: the canary check fails and the program aborts with a stack smashing detected message. Common errors: the compiler may warn about `strcpy` under fortify; that warning is useful. Security implication: the abort prevents control hijack, but the bug still exists. The safe version below fixes it.

### 4.2 Trigger the Detection Safely

```bash
./canary_demo $(python3 -c 'print("A"*40)')
```

Purpose: pass a long string to the demo so the overflow crosses the canary. The Python command prints forty letter A characters, which the shell passes as one argument. Expected output: a stack smashing detected message and an aborted process. Common errors: the shell may interpret special characters, so only use plain letters. Security implication: this is a local detection demonstration, not an exploit. Do not replace the payload with addresses or shellcode.

### 4.3 Compile Without Protection for Comparison

```bash
gcc -Wall -Wextra -O0 -fno-stack-protector -o canary_demo_noprot canary_demo.c
```

Purpose: build the same program without canaries so you can compare behaviour. Expected output: on a long argument the program may crash differently or appear to work with corrupted memory. Security implication: this comparison shows why the protection matters. Run it only in the lab.

### 4.4 Inspect the Binary for the Canary Check

```bash
nm canary_demo | grep stack_chk
```

Purpose: check whether the binary references the stack check failure function. Expected output: a symbol such as `U __stack_chk_fail`. Common errors: a stripped binary hides symbols. Security implication: presence of the symbol confirms the canary was compiled in.

### 4.5 The Safe Alternative

```c
#include <stdio.h>
#include <string.h>

void safe_copy(const char *input) {
    char buffer[16];
    snprintf(buffer, sizeof(buffer), "%s", input);
    printf("buffer contains: %s\n", buffer);
}

int main(int argc, char **argv) {
    if (argc < 2) {
        return 1;
    }
    safe_copy(argv[1]);
    return 0;
}
```

Purpose: show the correct fix. `snprintf` limits the write to `sizeof(buffer)` bytes and always terminates the string. Expected output: a truncated message rather than an overflow. Compile with full protections:

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o safe_copy safe_copy.c
```

Each flag adds a layer: canaries, library fortification, and read-only relocation tables.

## 5. Advanced Topics

### 5.1 Canary Values and Randomness

The canary usually starts with a null byte so that string-based overflows cannot easily overwrite it without also terminating the string. The remaining bytes are random. A strong random source is essential; a predictable canary can be guessed or derived.

### 5.2 Stack Protector and Shape Inference

Recent compiler work explores inferring the stack frame layout to place canaries more effectively and to reduce overhead. Clang and GCC differ in which functions they protect under `-strong`. Always check the generated binary rather than assuming.

### 5.3 Canaries Versus Shadow Stacks

Canaries detect overflow of the local frame. Shadow stacks protect the return address by keeping a separate copy; see [[Shadow-Stacks]]. Shadow stacks are stronger because they do not rely on a random value, but they need hardware support such as Intel control-flow enforcement technology; see [[Intel-CET]].

### 5.4 Canaries in the Kernel

The Linux kernel has its own stack protector implementation. It uses a per-thread canary and checks it on return from kernel code. Kernel canaries help detect stack corruption in drivers and system call handlers.

### 5.5 Limitations Under Real Load

Canary failures terminate processes. In a service, repeated failures can be triggered by an attacker to cause denial of service. The response is to fix the bug and to use restart policies, not to disable the canary. Monitoring crash reports is part of a mature defence.


## 5.6 Extended Study Notes

### Context and Importance
Stack canaries is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. They place a random value before control data and check it before a function returns. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Stack canaries, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
The compiler stores a random canary on the stack when a function starts and compares it with the original value before returning. A mismatch calls a failure handler that terminates the process. `-fstack-protector-strong` protects functions with arrays, address-taken locals, or variable-length arrays, giving good coverage with modest cost.

Canaries detect an overflow that reaches control data but do not prevent the write. A leak can reveal the canary, and heap bugs are outside their scope; see [[Memory-Disclosure]] and [[Heap-Corruption]]. Shadow stacks provide a stronger backward-edge defence without relying on a secret; see [[Shadow-Stacks]]. Fix the underlying bug with bounded copies such as `snprintf`; see [[C-Safe-Buffer-Example]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -o demo demo.c && ./demo LONG_INPUT && nm demo | grep stack_chk
```

Build a local demo with a small stack buffer and an unbounded copy. A long argument triggers the canary and aborts the process. The `nm` command confirms the runtime check was linked in. Do not extend the demo into an exploit exercise.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Assuming a canary prevents the overflow itself.
- Building with `-fno-stack-protector` during a comparison and forgetting to rebuild.
- Treating a canary abort as a fix rather than a symptom.
- Compiling at high optimisation and expecting the same frame layout.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A service aborts with a stack smashing message on a specific request. Replay under ASan to find the exact write and buffer size. Check whether the destination size was hard-coded and replace the copy with a bounded operation; see [[Buffer-Overflow]]. Add the request as a regression test.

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
1. What problem does Stack canaries solve, and which step of an attack does it block?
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
See [[Stack-Corruption]], [[Buffer-Overflow]], [[Shadow-Stacks]], and [[Secure-C-Compilation]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

Stack canaries are random values placed between local buffers and control data on the stack. The compiler checks them before a function returns, aborting the process if they changed. They stop classic return-address overwrites but not leaks, heap bugs, or non-control data attacks. Compile with `-fstack-protector-strong` and fix the underlying bug with bounded copies such as `snprintf`. The next note describes guard pages, which detect stack growth past its boundary.

## References

- [GCC documentation: Code Gen Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html) — GNU Project. Accessed 2026-11-25.
- [Clang documentation: Control Flow Integrity and stack protection](https://clang.llvm.org/docs/ClangCommandLineReference.html) — LLVM Project. Accessed 2026-11-25.
- [man7.org: strcpy(3)](https://man7.org/linux/man-pages/man3/strcpy.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [man7.org: snprintf(3)](https://man7.org/linux/man-pages/man3/snprintf.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [Microsoft Learn: /GS (Buffer Security Check)](https://learn.microsoft.com/en-us/cpp/build/reference/gs-buffer-security-check) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
