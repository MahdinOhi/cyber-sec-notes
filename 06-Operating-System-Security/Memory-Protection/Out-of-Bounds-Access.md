---
title: Out-of-Bounds Access
aliases:
  - OOB Access
  - Out-of-Bounds Read
  - Out-of-Bounds Write
tags:
  - operating-system-security
  - memory-protection
  - vulnerability
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Out-of-Bounds Access

> [!info]+ Key idea
>
> An out-of-bounds access reads or writes memory outside the intended region of an array or object. Reads can disclose neighbouring data, and writes can corrupt it, so both are serious memory safety errors.

## 1. Fundamentals of Out-of-Bounds Access

An out-of-bounds access occurs when code uses an index or pointer that falls outside the valid range of an object. The object might be an array, a struct field, or an allocation. If the index is too large, the access reads past the high end. If it is negative or too small, it reads before the low end.

Out-of-bounds access is a broad category. Buffer overflows are out-of-bounds writes; see [[Buffer-Overflow]]. Out-of-bounds reads are a separate concern because they leak data rather than corrupt it. Both arise from the same root cause: trusting an index or pointer without validating it against the object's bounds.

Languages such as C do not check array bounds at run time. The compiler trusts the programmer. This makes bounds errors common in parsing, indexing, and arithmetic code.

> [!note]+
>
> This note explains the bug class using local educational programs and safe alternatives. It does not describe how to exploit out-of-bounds access.

### 1.1 Read Versus Write

- Out-of-bounds read: the program reads memory it should not. The result may be leaked through output, logs, or network replies. See [[Memory-Disclosure]].
- Out-of-bounds write: the program writes memory it should not. The result is corruption of neighbouring data or control information.

Reads are often quieter because they do not crash. A program can keep running while exposing data byte by byte.

### 1.2 Where Bounds Errors Come From

- Loop counters that run one past the end.
- Indices from user input used without validation.
- Length computed from an untrusted field.
- Signed and unsigned comparisons that behave unexpectedly.
- Pointer arithmetic that crosses an object boundary.

## 2. Technical Internals: Bounds and Indexing

### 2.1 The Indexing Model

For an array of N elements, valid indices are 0 through N minus one. A bounds check compares the index with N before accessing. If the check is missing, or if the comparison is wrong, an invalid index reaches memory.

```c
#include <stdio.h>

int main(void) {
    int values[4] = {10, 20, 30, 40};
    int index;
    printf("enter an index from 0 to 3: ");
    if (scanf("%d", &index) != 1) {
        return 1;
    }
    printf("value: %d\n", values[index]);
    return 0;
}
```

This local educational demo reads an index from input and uses it without checking. Compile with a sanitizer.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address,undefined -o oob_demo oob_demo.c
printf '7\n' | ./oob_demo
```

Purpose: detect an out-of-bounds read. Expected output: a sanitizer report showing the invalid index and the array bounds. Common errors: `scanf` requires an integer; non-numeric input returns without a value. Security implication: the report identifies the exact source line.

### 2.2 The Access Diagram

```mermaid
flowchart TD
    A["Program computes an index"] --> B["Index within 0 to N minus 1"]
    B --> C["Access valid element"]
    A --> D["Index outside range"]
    D --> E["Read case: neighbouring data leaked"]
    D --> F["Write case: neighbouring data corrupted"]
    E --> G["Possible information disclosure"]
    F --> H["Possible crash or logic change"]
```

This diagram separates the two outcomes. A read leaks data; a write corrupts data. Both begin with an unvalidated index.

### 2.3 The Safe Version

```c
#include <stdio.h>

int main(void) {
    int values[4] = {10, 20, 30, 40};
    int index;
    printf("enter an index from 0 to 3: ");
    if (scanf("%d", &index) != 1) {
        return 1;
    }
    if (index < 0 || index >= 4) {
        printf("index out of range\n");
        return 1;
    }
    printf("value: %d\n", values[index]);
    return 0;
}
```

Compile with hardening.

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o oob_safe oob_safe.c
```

Expected output with index 7: "index out of range". Security implication: the explicit check prevents invalid access. Use `sizeof(values) / sizeof(values[0])` instead of a literal 4 in real code.

### 2.4 Pointer Arithmetic

Pointer arithmetic has the same risk. Adding an offset to a pointer produces a new pointer; C does not check whether it still points inside the object. Code that walks a buffer must track the remaining length and stop at the boundary.

### 2.5 Compiler and Hardware Help

- AddressSanitizer detects many out-of-bounds accesses during testing; see [[AddressSanitizer]].
- UndefinedBehaviorSanitizer detects some invalid pointer arithmetic; see [[UndefinedBehaviorSanitizer]].
- Guard pages catch accesses far outside an allocation; see [[Guard-Pages]].
- Static analysis and fuzzing find paths that reach bad indices.

## 3. Security Analysis

### 3.1 Root Cause

The root cause is trusting an index, length, or pointer without validating it against the object's size. Untrusted input makes this worse because an attacker can choose extreme values.

### 3.2 Impact

- Information disclosure from out-of-bounds reads.
- Data corruption from out-of-bounds writes.
- Crashes from unmapped addresses.
- Bypass of checks when a neighbouring flag is changed.

### 3.3 Detection

Run with ASan and UBSan in testing. Use Valgrind for binaries that cannot be recompiled. Add assertions on indices in debug builds. Fuzz parsing code with many inputs.

### 3.4 Mitigation

- Validate every index against the object size before use.
- Use container types that perform bounds checks where possible.
- Compute sizes with checked arithmetic; see [[Integer-Overflow]].
- Prefer memory-safe languages for new code.
- Keep hardening flags in production builds.

### 3.5 Relationship to Other Bugs

Out-of-bounds access is the parent category for buffer overflows and underflows. It differs from use-after-free, where the location is valid but the lifetime is wrong.

## 4. Practical Implementation: Verification

### 4.1 Test the Safe Version

```bash
printf '7\n' | ./oob_safe
printf '2\n' | ./oob_safe
```

Purpose: compare an invalid and a valid index. Expected output: an out-of-range message and the value 30. Security implication: the check works in both directions.

### 4.2 Detect with Valgrind

```bash
gcc -Wall -Wextra -O0 -g -o oob_vg oob_demo.c
printf '7\n' | valgrind --tool=memcheck --error-exitcode=1 ./oob_vg
```

Purpose: confirm detection without sanitizers. Expected output: a report of an invalid read. Security implication: Valgrind is slower but works on unmodified binaries; see [[Valgrind]].

### 4.3 Inspect with GDB

```bash
printf '7\n' | gdb -q -batch -ex run -ex 'print index' ./oob_demo
```

Purpose: observe the index value in a debugger. Expected output: GDB output showing the value 7 at the point of failure. Security implication: this is a debugging technique for finding the source of bad indices.

### 4.4 Standard Hardened Build

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o app app.c
```

Purpose: apply production hardening. Security implication: this reduces exploitability but does not replace bounds checks.

## 5. Advanced Topics

### 5.1 Spatial Memory Safety

Spatial safety means every access stays within the bounds of its object. Out-of-bounds access violates spatial safety. Temporal safety, violated by use-after-free, means memory is used only during its lifetime. Most memory bugs fall into one of these two groups.

### 5.2 Array versus Object Bounds

C arrays decay to pointers, so a function receiving an array does not know its length. APIs must pass the length separately. Many bugs come from losing that length information across interfaces.

### 5.3 Out-of-Bounds Reads in Padding

Struct padding can contain uninitialised bytes. An out-of-bounds read of a struct field may expose padding rather than meaningful data. Sanitizers may not flag such reads if they stay within the allocation, which is a known limitation.

### 5.4 Hardware Bounds Checking

Some research architectures attach bounds to pointers in hardware, so an out-of-bounds access faults automatically. Capability machines are a prominent example. They remain mostly research systems; see [[Memory-Protection-Research]].

### 5.5 Fuzzing for Bounds Bugs

Fuzzers generate many inputs and watch for sanitizer reports. They are especially effective for parsers where indices come from file formats. Integrating sanitizers with fuzzing is a standard modern practice.


## 5.6 Extended Study Notes

### Context and Importance
Out-of-bounds access is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It reads or writes memory outside an object's valid range, causing disclosure or corruption. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Out-of-bounds access, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
For an array of N elements the valid indices are zero through N minus one. An index outside that range reaches neighbouring memory. A read exposes data that should not be revealed; a write changes data that belongs to another object. Missing bounds checks, wrong loop limits, and signed versus unsigned comparisons are common causes.

Out-of-bounds writes are buffer overflows; out-of-bounds reads are a source of disclosure; see [[Buffer-Overflow]] and [[Memory-Disclosure]]. AddressSanitizer detects many such accesses with redzones, and UndefinedBehaviorSanitizer catches related arithmetic errors; see [[AddressSanitizer]] and [[UndefinedBehaviorSanitizer]]. The fix is an explicit check against the object size before access, using `sizeof` where possible.

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address,undefined -o oob oob.c && printf '7\n' | ./oob
```

Build a local demo that reads an index from input without checking it. The sanitizer reports the invalid access with the source line. Rebuild the safe version with a check against `sizeof(values)/sizeof(values[0])` and confirm no report.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Forgetting that terminating bytes consume space.
- Using a signed index with an unsigned size in a comparison.
- Assuming the compiler checks array bounds automatically.
- Testing only valid indices.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A program returns unexpected bytes from a record. Build it under ASan and replay the failing input. If the report points to an array index, add a bounds check and a regression test. If the leaked bytes include a pointer, review randomisation and pointer hiding; see [[Memory-Disclosure]].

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
1. What problem does Out-of-bounds access solve, and which step of an attack does it block?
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
See [[Buffer-Overflow]], [[Integer-Overflow]], [[AddressSanitizer]], and [[Memory-Disclosure]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

An out-of-bounds access uses an index or pointer outside an object's valid range. Reads leak data and writes corrupt it. The root cause is a missing bounds check, often on untrusted input. AddressSanitizer, UndefinedBehaviorSanitizer, and Valgrind detect these bugs; explicit checks and memory-safe languages fix them. You can observe detection with a small local C demo. The next note covers integer overflow, which often causes bounds checks to fail.

## References

- [Clang documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [Clang documentation: UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [Valgrind documentation: Memcheck](https://valgrind.org/docs/manual/mc-manual.html) — Valgrind Developers. Accessed 2026-11-25.
- [GCC documentation: Option Summary](https://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html) — GNU Project. Accessed 2026-11-25.
- [man7.org: scanf(3)](https://man7.org/linux/man-pages/man3/scanf.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
