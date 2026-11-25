---
title: UndefinedBehaviorSanitizer
aliases:
  - UBSan
tags:
  - operating-system-security
  - memory-protection
  - tool
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# UndefinedBehaviorSanitizer

> [!info]+ Key idea
>
> UndefinedBehaviorSanitizer detects operations whose behaviour the C and C++ standards do not define, such as signed integer overflow and misaligned accesses. It complements AddressSanitizer, which focuses on memory accesses.

## 1. Fundamentals of UndefinedBehaviorSanitizer

UndefinedBehaviorSanitizer (UBSan) is a compiler tool that inserts checks for undefined behaviour. Undefined behaviour is an operation for which the language standard gives no defined result. The compiler may assume it never happens, which can lead to surprising optimisations and bugs.

UBSan detects many classes, including:

- Signed integer overflow.
- Division by zero.
- Out-of-bounds array indexing where bounds are known.
- Misaligned or invalid pointer use.
- Null pointer dereference in some cases.
- Invalid enum values and shifts.
- Floating-point conversion errors.

> [!note]+
>
> UBSan is a testing tool. It reports undefined behaviour on executed paths and can either print a message or abort. It is combined with ASan for broad coverage.

### 1.1 Why Undefined Behaviour Matters

When behaviour is undefined, the compiler is free to optimise under the assumption that it cannot occur. A check that appears correct in source can be removed if it depends on an undefined operation. UBSan reveals these situations during testing so they can be fixed.

### 1.2 UBSan and ASan

| Tool | Focus | Example finding |
|---|---|---|
| ASan | Memory access validity | Heap buffer overflow |
| UBSan | Undefined language operations | Signed overflow, bad shift |
| Both | Combined test build | Broad correctness checking |

## 2. Technical Internals: Checks and Runtime

### 2.1 Building with UBSan

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=undefined -fno-sanitize-recover=all -o ubsan_demo ubsan_demo.c
./ubsan_demo
```

Purpose: compile and run with UBSan. Explanation of options:

- `-fsanitize=undefined` enables the default set of undefined-behaviour checks.
- `-fno-sanitize-recover=all` makes the program abort after a report instead of continuing. This is useful in tests because it produces a clear failure.
- `-g` adds source information.

Expected output on clean code: normal program output. On a bug: a report naming the type and source line. Common errors: older compilers may not support all check kinds. Privileges: none. Security implication: findings point to code that needs correction.

### 2.2 A Local Educational Demo

```c
#include <stdio.h>
#include <limits.h>

int main(void) {
    int value = INT_MAX;
    int result = value + 1;
    printf("result: %d\n", result);
    return 0;
}
```

Compile and run.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=undefined -fno-sanitize-recover=all -o ubsan_overflow ubsan_overflow.c
./ubsan_overflow
```

Purpose: observe a signed overflow report. Expected output: a UBSan message naming signed integer overflow at the addition line, then abort. Common errors: at `-O2` the compiler may compute the result differently, but UBSan still instruments the operation. Security implication: the report identifies undefined behaviour that could otherwise cause logic errors; see [[Integer-Overflow]].

### 2.3 The Detection Path

```mermaid
flowchart TD
    A["Program performs an operation"] --> B["UBSan emitted a check"]
    B --> C["Operation is defined"]
    C --> D["Execution continues"]
    B --> E["Operation is undefined"]
    E --> F["UBSan prints diagnostic"]
    F --> G["Program aborts or continues by setting"]
```

The check sits directly at the operation. This differs from ASan, which checks memory accesses against shadow state.

### 2.4 Selecting Checks

UBSan allows individual check selection.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=undefined -fsanitize=integer -o ubsan_more ubsan_more.c
```

Purpose: add checks for unsigned overflow and other integer issues that are not in the default set. Note that unsigned overflow is defined, so these checks report potentially unintended wrapping rather than undefined behaviour. Expected output: reports for wrapping operations. Security implication: useful when auditing arithmetic that feeds sizes; see [[Integer-Overflow]].

### 2.5 Combining with ASan

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address,undefined -fno-sanitize-recover=all -o app_san app.c
./app_san
```

Purpose: detect memory errors and undefined behaviour in the same run. Expected output: reports from either tool. Security implication: this is a strong default for test builds.

## 3. Security Analysis

### 3.1 What UBSan Finds

- Arithmetic that can bypass bounds or size checks.
- Misaligned pointers that may fault on some architectures.
- Invalid shifts that produce implementation-specific results.
- Downcasts and enum values that violate program assumptions.

### 3.2 Limitations

- Only detects behaviour on executed paths.
- Some undefined behaviour is hard to instrument, such as certain lifetime violations.
- Unsigned overflow checks are optional because the behaviour is defined.
- Not intended for production in most builds, though some projects enable a low-cost subset.

### 3.3 Security Value

Undefined behaviour can cause security checks to be optimised away or produce unexpected values. Fixing it improves correctness and removes a source of unpredictable behaviour that attackers can exploit.

### 3.4 Detection Workflow

Add a UBSan build to continuous integration, treat reports as build failures, and fix the root cause. Combine with fuzzing for code that processes untrusted input. Use `-fno-sanitize-recover` so failures are not silently ignored.

## 4. Practical Implementation: Verification

### 4.1 Run a Clean Program

```c
#include <stdio.h>

int add(int a, int b) { return a + b; }

int main(void) {
    printf("%d\n", add(2, 3));
    return 0;
}
```

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=undefined -fno-sanitize-recover=all -o ubsan_clean ubsan_clean.c
./ubsan_clean
```

Expected output: `5` with no report. Security implication: a clean run confirms the tool is not reporting false positives on this code.

### 4.2 Check Report Format

```bash
./ubsan_overflow 2>&1 | head -n 5
```

Purpose: view the first lines of a report. Expected output: a line naming the undefined behaviour and the source location. Security implication: reports can be captured in bug tracking.

### 4.3 Clang Equivalent

```bash
clang -Wall -Wextra -O1 -g -fsanitize=undefined -fno-sanitize-recover=all -o ubsan_clang ubsan_overflow.c
./ubsan_clang
```

Purpose: confirm the same behaviour with Clang. Expected output: a similar report. Security implication: both major compilers support UBSan.

### 4.4 Standard Hardened Build for Comparison

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o app app.c
```

Purpose: contrast a production build with a sanitizer build. Security implication: production hardening limits impact; UBSan finds bugs before release.

## 5. Advanced Topics

### 5.1 UBSan and Compiler Optimisation

Because undefined behaviour lets the compiler optimise aggressively, a bug may disappear at high optimisation or change form. UBSan at `-O1` or `-O2` reveals it. Testing only at `-O0` can miss issues.

### 5.2 Kernel UBSAN

The Linux kernel includes UBSAN support for debugging. It reports undefined behaviour in kernel code and is enabled in specific test configurations. It is not a production defence.

### 5.3 Trap Versus Print

UBSan can either print and continue or trap. Printing collects multiple issues in one run; trapping stops at the first. Use trapping in CI for clear failures and printing during exploratory debugging.

### 5.4 Relation to Memory-Safe Languages

Languages that define behaviour for all operations avoid many UBSan findings. Mixed-language projects still need UBSan on their C and C++ components.

### 5.5 Research Directions

Research explores cheaper checks suitable for production and better coverage of lifetime and pointer rules. See [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Importance
UndefinedBehaviorSanitizer is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It detects operations the language standard does not define, such as signed overflow and misaligned access. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study UndefinedBehaviorSanitizer, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
UBSan inserts checks at operations that can be undefined. It reports the type and source line and can either print and continue or abort. The default set covers signed overflow, division by zero, invalid shifts, and related errors. Adding integer checks reports defined but potentially unintended unsigned wrapping.

Undefined behaviour lets compilers optimise under assumptions that can remove security checks; see [[Integer-Overflow]]. UBSan complements AddressSanitizer, which checks memory accesses; see [[AddressSanitizer]]. It is a testing tool, and `-fno-sanitize-recover=all` makes findings fail a build in continuous integration.

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=undefined -fno-sanitize-recover=all -o ub ub.c && ./ub
```

Build a local demo that adds one to the maximum signed integer. UBSan reports signed integer overflow and aborts. Run a clean program with the same flags to confirm that no false report appears.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Testing only at `-O0`, where some issues are hidden.
- Treating unsigned wrapping as undefined behaviour.
- Ignoring reports from library code without investigating them.
- Using UBSan as a production hardening substitute.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A bounds check works in tests but fails in release. Build at `-O2` with UBSan and inspect arithmetic feeding the check. A signed overflow in the size calculation can make the compiler assume the check is unnecessary; see [[Integer-Overflow]]. Fix the arithmetic with a guarded comparison and add a regression test.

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
1. What problem does UndefinedBehaviorSanitizer solve, and which step of an attack does it block?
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
See [[Integer-Overflow]], [[AddressSanitizer]], [[Secure-C-Compilation]], and [[Memory-Corruption-Detection]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

UndefinedBehaviorSanitizer inserts checks for operations the language standard does not define, such as signed overflow and misaligned access. It complements AddressSanitizer by covering arithmetic and other undefined behaviour. Build with `-fsanitize=undefined`, use `-fno-sanitize-recover=all` in tests, and combine with ASan for broad coverage. It only finds exercised paths and is a testing tool, not a production defence. The next note covers Valgrind.

## References

- [Clang documentation: UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [GCC documentation: Instrumentation Options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html) — GNU Project. Accessed 2026-11-25.
- [Linux kernel documentation: UBSAN](https://www.kernel.org/doc/html/latest/dev-tools/ubsan.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Clang documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [C standard drafts: N3096](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3096.pdf) — ISO C working group. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
