---
title: AddressSanitizer
aliases:
  - ASan
tags:
  - operating-system-security
  - memory-protection
  - tool
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# AddressSanitizer

> [!info]+ Key idea
>
> AddressSanitizer is a compiler-based tool that detects out-of-bounds accesses, use-after-free, double free, and other memory errors at run time by instrumenting loads and stores and tracking shadow memory.

## 1. Fundamentals of AddressSanitizer

AddressSanitizer (ASan) is a memory error detector built into GCC and Clang. It finds bugs that are hard to notice in ordinary runs, such as a small out-of-bounds write or a read of freed memory. It is widely used in testing and fuzzing.

ASan works by adding checks around memory operations. It maintains a shadow memory region that records whether each application byte is addressable, poisoned, or freed. When the program loads or stores, an inserted check consults the shadow memory. If the access is invalid, ASan prints a detailed report and aborts.

The tool detects:

- Heap buffer overflow and underflow.
- Stack buffer overflow and underflow.
- Global buffer overflow.
- Use-after-free.
- Double free.
- Use-after-return and use-after-scope, when enabled.
- Some lifetime and alignment errors.

> [!note]+
>
> ASan is a testing tool. It increases memory use and slows execution, so it is not normally enabled in production builds. Use it in development and continuous integration.

### 1.1 Why Shadow Memory

Shadow memory is a separate map where each byte represents the state of eight application bytes. Poisoned entries mark redzones (padding around objects) and freed regions. Because ASan knows the redzones, it can detect even a one-byte overflow that would otherwise go unnoticed. See [[Memory-Corruption-Detection]].

## 2. Technical Internals: Instrumentation and Report

### 2.1 The Detection Path

```mermaid
flowchart TD
    A["Program performs a memory access"] --> B["Instrumentation checks shadow state"]
    B --> C["Byte is addressable"]
    C --> D["Access proceeds"]
    B --> E["Byte is poisoned or freed"]
    E --> F["ASan prints report"]
    F --> G["Program aborts"]
```

The check happens on every instrumented access. This precision is why ASan finds bugs that canaries miss, but it is also why ASan is slower.

### 2.2 Building with ASan

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -fno-omit-frame-pointer -o demo_asan demo.c
./demo_asan
```

Purpose: compile and run with ASan. Explanation of options:

- `-fsanitize=address` enables ASan instrumentation and links the runtime.
- `-O1` keeps optimisation moderate; ASan works at other levels but `-O1` gives good diagnostics.
- `-g` includes debug information for readable stack traces.
- `-fno-omit-frame-pointer` keeps frame pointers for better backtraces.

Expected output on a clean program: normal program output. On a bug: an ASan report. Common errors: forgetting to link with the flag at link time; using an incompatible sanitizer combination. Privileges: none. Security implication: ASan finds the bug before deployment.

Clang uses the same flag:

```bash
clang -Wall -Wextra -O1 -g -fsanitize=address -fno-omit-frame-pointer -o demo_asan demo.c
```

### 2.3 Reading a Report

An ASan report contains:

- The error type, such as heap-buffer-overflow or use-after-free.
- The access type and size, such as WRITE of size 4.
- A stack trace of the faulty access.
- A stack trace of the allocation or free.
- Shadow memory bytes around the address.

For example, a heap overflow report names the function and line where the bad write occurred and the line where the buffer was allocated. Treat this output as diagnostic evidence, not as a guide to exploitation.

### 2.4 A Local Educational Demo

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    char *data = malloc(8);
    if (data == NULL) {
        return 1;
    }
    strcpy(data, "too long for eight bytes");
    printf("%s\n", data);
    free(data);
    return 0;
}
```

Compile and run.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -o asan_demo asan_demo.c
./asan_demo
```

Purpose: observe a heap-buffer-overflow report. Expected output: an ASan error naming the write and the allocation site. Common errors: the string length must exceed eight bytes to trigger. Security implication: this is a safe local demonstration of detection; it contains no exploit content.

### 2.5 Useful Environment Options

```bash
ASAN_OPTIONS=detect_leaks=1:abort_on_error=1 ./asan_demo
```

Purpose: configure ASan behaviour. `detect_leaks=1` enables leak detection at exit. `abort_on_error=1` calls abort on an error, useful with core dumps. Expected output: the report plus leak information if relevant. Security implication: integrate these settings into test pipelines.

## 3. Security Analysis

### 3.1 Strengths

- Finds small out-of-bounds errors that canaries miss.
- Gives precise source locations with debug information.
- Works on stack, heap, and global memory.
- Detects use-after-free and double free reliably.

### 3.2 Limitations

- Only finds bugs on executed paths.
- Adds overhead, roughly a slowdown and extra memory use.
- Some behaviours are undefined but not detected, especially non-memory undefined behaviour; use UBSan for those.
- MemorySanitizer is needed for uninitialised reads, and it requires all libraries to be instrumented.
- Not intended for production use in most projects.

### 3.3 Integration

Add an ASan build to continuous integration and run the full test suite under it. Combine with fuzzing for parsers exposed to untrusted input. Fix every report rather than suppressing it, unless a false positive is proven.

### 3.4 Relationship to Other Tools

- UBSan covers undefined behaviour beyond memory; see [[UndefinedBehaviorSanitizer]].
- Valgrind works without recompilation; see [[Valgrind]].
- GDB can inspect a crash in detail; see [[GDB-Basics]].

## 4. Practical Implementation: Full Workflow

### 4.1 Compile, Run, and Capture

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -fno-omit-frame-pointer -o app_asan app.c
./app_asan > asan_stdout.txt 2> asan_stderr.txt
```

Purpose: keep the report in a file for review. Expected output: an empty or normal stdout and a detailed stderr if a bug occurs. Security implication: reports can be attached to bug tickets.

### 4.2 Combine with UBSan

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address,undefined -fno-omit-frame-pointer -o app_san app.c
./app_san
```

Purpose: detect both memory errors and undefined behaviour in one run. Security implication: this is a strong default for test builds.

### 4.3 Verify a Clean Program

Use the safe example from [[C-Safe-Buffer-Example]] and build it with ASan.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -o safe_asan safe.c
./safe_asan test
```

Expected output: normal program output and no ASan report. Security implication: a clean run supports the fix.

### 4.4 Check Compiler Support

```bash
gcc --version | head -n 1
```

Purpose: confirm the compiler version. Expected output: a version line. ASan is available in modern GCC and Clang; very old versions may lack features.

## 5. Advanced Topics

### 5.1 How Redzones Work

ASan inserts padding around stack objects, heap chunks, and globals. The shadow memory marks this padding as poisoned. An access one byte past an object lands in a redzone and is caught immediately.

### 5.2 Quarantine

Freed heap chunks are placed in a quarantine so they are not reused quickly. A use-after-free therefore accesses memory that ASan still marks as freed. This improves detection but increases memory use.

### 5.3 ASan in Fuzzing

Fuzzers are commonly built with ASan so that any bad access found by generated input becomes a clear report. This combination has discovered thousands of bugs in real software.

### 5.4 Kernel AddressSanitizer

KASAN applies similar ideas inside the Linux kernel. It detects out-of-bounds and use-after-free in kernel code and is enabled in debug kernels. See [[Memory-Corruption-Detection]].

### 5.5 Hardware-Assisted Sanitizers

Research explores using hardware watchpoints and tagged memory to reduce sanitizer overhead. These approaches may allow some checks in production. See [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Purpose
AddressSanitizer is best understood as one layer in a larger defence system. It finds memory errors at run time by checking each instrumented access against a shadow map that marks valid, poisoned, and freed bytes. The idea exists because software written in languages such as C and C++ operates close to the hardware, where a small mistake can change the behaviour of a process without any visible warning. Protections such as this one turn a silent failure into a detectable one, or make an attack that depends on precise knowledge unreliable. They do not replace correct code, and they do not remove the underlying bug.

The practical importance of AddressSanitizer becomes clear when you consider scale. A single desktop program may have a bug that never matters. The same bug in a network service, a browser, or an operating system component can be reached by untrusted input from many users. At that point, a protection that raises the cost of exploitation protects a large number of people. This is why operating system vendors invest in mechanisms that many application developers never think about.

### Mechanism in Detail
When a program is compiled with `-fsanitize=address`, the compiler inserts a check before each load and store. The check consults shadow memory, a parallel region where a small state code represents several application bytes. Redzones are placed around stack objects, heap chunks, and globals. Freed heap blocks enter a quarantine so a stale pointer still points to poisoned memory. If an access touches a poisoned byte, the runtime prints a report with the error type, the access size, the stack trace of the access, and the stack trace of the allocation or free.

This design explains both the strengths and costs of the tool. It catches an overflow of a single byte because the redzone is adjacent to the object. It catches a use-after-free immediately because the quarantine preserves the freed state. It needs source-level instrumentation, so it cannot be applied to a binary that was built without the flag. It also increases memory use and slows execution, which is why it belongs in testing rather than production. A second sanitizer, UndefinedBehaviorSanitizer, covers arithmetic and other undefined operations; see [[UndefinedBehaviorSanitizer]]. Valgrind offers a slower alternative for binaries that cannot be rebuilt; see [[Valgrind]].

The mechanism depends on cooperation between several layers. Hardware provides the primitive, such as a permission bit or a dedicated instruction. The operating system configures that primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. An application developer chooses build options that activate the feature. If any layer is missing, the protection is absent even though the source code appears correct. This dependence explains why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]].

### Worked Example
The following local demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -fno-omit-frame-pointer -o demo_asan demo.c && ./demo_asan
```

`-fsanitize=address` enables instrumentation and links the runtime. `-O1` keeps optimisation moderate so line numbers remain meaningful. `-g` includes debug information for readable stack traces. `-fno-omit-frame-pointer` preserves frame pointers for better backtraces. Run the program with a long argument to trigger an overflow in a local educational demo. The report identifies the exact source line and the allocation site.

Expected output varies with the platform, so treat a sample as illustrative rather than guaranteed. If the result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report.

### Common Mistakes and Troubleshooting
- Forgetting to link with the sanitizer flag, which produces unresolved runtime symbols.
- Disabling frame pointers, which makes stack traces hard to read.
- Treating a report from an unexecuted path as proof that code is correct.
- Enabling ASan in a production build without measuring memory and performance cost.

Each of these mistakes has the same root pattern: assuming that a protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap.

### Scenario: Investigating an Unexpected Result
A test suite passes, but a fuzzing job reports a heap-buffer-overflow in a parser. Build the parser with ASan and replay the failing input. The report names the copy operation and the line where the destination buffer was allocated. Compare the requested size with the input length. If the size was computed with arithmetic that can wrap, check it with UndefinedBehaviorSanitizer as well; see [[Integer-Overflow]]. Fix the size calculation, add the failing input as a regression test, and rerun both sanitizer builds.

The response to such a finding follows a consistent order. Confirm the observation with a second tool. Check the configuration that controls the behaviour. Reproduce the result in an isolated environment. Identify the root cause before changing any setting. Fix the cause, add a regression test, and verify the fix with the same tools that found the problem. Avoid the temptation to disable a protection to make a symptom disappear, because that trades a visible failure for a hidden weakness; see [[Memory-Protection-Limitations]].

### Verification Checklist
1. Confirm the platform and tool versions before testing.
2. Confirm that the mechanism is supported by the hardware where relevant.
3. Confirm that the build includes the necessary compiler or linker options.
4. Confirm the runtime state with an operating system interface such as a `/proc` file.
5. Confirm that the expected failure or protection behaviour occurs in a lab.
6. Record the exact commands and observations for later comparison.
7. Restore any temporary configuration change before finishing.
8. Remove generated binaries and test files during cleanup.

### Related Notes
See [[Memory-Corruption-Detection]], [[Buffer-Overflow]], [[Use-After-Free]], and [[Secure-C-Compilation]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together.


### Historical Context and Evolution
AddressSanitizer did not appear all at once. Early systems gave programs direct access to physical memory with little or no protection, so a single mistake could corrupt the operating system itself. The move to virtual memory created a place where permission checks could be applied, and hardware vendors added bits and instructions specifically for security. Compilers then learned to insert checks automatically, so protections could be applied without rewriting every program. Understanding this order helps explain why modern systems need cooperation across so many layers: each generation added a mechanism on top of the assumptions of the previous one.

### Review Questions
1. What problem does AddressSanitizer solve, and which attack step does it block?
2. Which layers must cooperate for it to work, and what happens if one is missing?
3. How would you verify that it is active on a system you are authorised to inspect?
4. What class of attack remains possible even when it is enabled?
5. Which bug classes are prevented rather than merely detected?
6. How does it interact with address randomisation and no-execute protection?
7. What would you record in a lab report to make the result reproducible?
8. Where would you look first if a test showed the protection was absent?

Answering these questions from memory is a useful self-test. If an answer is unclear, return to the relevant section of this note and to the related notes listed above. The goal is not to memorise names but to explain the mechanism, its scope, and its limits to another person.

## Summary

AddressSanitizer detects memory errors by instrumenting accesses and tracking shadow memory. It finds out-of-bounds, use-after-free, and double-free bugs with precise reports. Build with `-fsanitize=address`, `-g`, and frame pointers, and run in testing or fuzzing. It has overhead and does not catch non-memory undefined behaviour, so combine it with UBSan. The next note covers UndefinedBehaviorSanitizer.

## References

- [Clang documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [GCC documentation: Instrumentation Options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html) — GNU Project. Accessed 2026-11-25.
- [AddressSanitizer wiki](https://github.com/google/sanitizers/wiki/AddressSanitizer) — Google. Accessed 2026-11-25.
- [Linux kernel documentation: KASAN](https://www.kernel.org/doc/html/latest/dev-tools/kasan.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Clang documentation: MemorySanitizer](https://clang.llvm.org/docs/MemorySanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
