---
title: Integer Overflow
aliases:
  - Integer Wrapping
  - Arithmetic Overflow
tags:
  - operating-system-security
  - memory-protection
  - vulnerability
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Integer Overflow

> [!info]+ Key idea
>
> An integer overflow happens when an arithmetic result exceeds the range of its type and wraps or is truncated. When the value is used for a memory size or index, a bounds check can pass while the actual allocation is too small.

## 1. Fundamentals of Integer Overflow

An integer type has a fixed range. A 32-bit unsigned integer can hold values from 0 to 2 to the power of 32 minus one. If an operation produces a larger result, the value wraps around. For unsigned types this wrapping is defined: the result is taken modulo the range. For signed types, overflow is undefined behaviour in C, which makes it even harder to reason about.

An integer overflow becomes a security bug when the wrapped value is used for something important, such as an allocation size, an array index, or a loop bound. A wrapped size may be small, causing an undersized allocation, while a later copy uses the original large length. This leads to a buffer overflow; see [[Buffer-Overflow]].

> [!note]+
>
> The arithmetic itself is often legal in C for unsigned types. The bug is the mismatch between the wrapped number and the real quantity it was meant to represent.

### 1.1 Common Forms

- Overflow in addition: size A plus size B wraps to a small value.
- Overflow in multiplication: count times element size wraps.
- Signed to unsigned conversion: a negative value becomes a very large unsigned value.
- Truncation: a 64-bit result is stored in a 32-bit variable.
- Underflow: subtracting from zero wraps to a large unsigned value.

### 1.2 Why It Matters in Memory Safety

Memory sizes and indices are integers. If those integers are wrong, bounds checks and allocations are wrong. Integer overflow is therefore a frequent precursor to out-of-bounds access and heap corruption; see [[Out-of-Bounds-Access]] and [[Heap-Corruption]].

## 2. Technical Internals: Wrapping and Detection

### 2.1 A Local Educational Demo

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    unsigned int count = 4294967295u;
    unsigned int size = count + 1u;
    printf("count: %u, computed size: %u\n", count, size);
    char *buffer = malloc(size);
    if (buffer == NULL) {
        printf("allocation failed\n");
        return 1;
    }
    printf("allocation succeeded with wrapped size\n");
    free(buffer);
    return 0;
}
```

Compile with UndefinedBehaviorSanitizer and AddressSanitizer.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=undefined,address -o int_overflow_demo int_overflow.c
./int_overflow_demo
```

Purpose: observe a wrap in unsigned arithmetic. Expected output: the computed size is 0 because 4294967295 plus 1 wraps to 0. UBSan does not flag defined unsigned wrapping, but ASan may report allocation issues depending on the library. Security implication: a wrapped size can produce a tiny allocation while other code believes the object is huge.

### 2.2 The Wrap Diagram

```mermaid
flowchart TD
    A["Program computes a size from untrusted values"] --> B["Arithmetic result exceeds type range"]
    B --> C["Value wraps to a small number"]
    C --> D["Allocation uses wrapped small size"]
    D --> E["Copy uses original large length"]
    E --> F["Out-of-bounds write"]
    F --> G["Corruption or crash"]
```

This diagram shows how an arithmetic bug becomes a memory bug. The wrap happens before allocation, so later bounds checks based on the wrapped value are misleading.

### 2.3 Detection Tools

- UndefinedBehaviorSanitizer detects signed overflow and some conversions; see [[UndefinedBehaviorSanitizer]].
- AddressSanitizer detects the resulting out-of-bounds access; see [[AddressSanitizer]].
- GCC's `-ftrapv` traps signed overflow at run time.
- Static analysis tools can find suspicious arithmetic patterns.
- Code review should check all computations that feed sizes or indices.

### 2.4 Safe Arithmetic

Check before multiplying or adding.

```c
#include <stdio.h>
#include <stdlib.h>
#include <limits.h>

int main(void) {
    size_t count = 1024;
    size_t element = 8;
    if (count > SIZE_MAX / element) {
        printf("size computation would overflow\n");
        return 1;
    }
    size_t total = count * element;
    void *buffer = malloc(total);
    if (buffer == NULL) {
        return 1;
    }
    printf("allocated %zu bytes\n", total);
    free(buffer);
    return 0;
}
```

Compile with protections.

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o safe_math safe_math.c
```

Expected output: `allocated 8192 bytes`. Security implication: the division check prevents overflow before multiplication. C23 and newer compilers offer checked arithmetic helpers that simplify this.

### 2.5 Signed Versus Unsigned

Unsigned wrapping is defined, so it can be intentional. Signed overflow is undefined, so compilers may assume it never happens and optimise accordingly. This makes signed overflow particularly dangerous. Mixing signed and unsigned in comparisons can silently convert a negative value to a large unsigned one.

## 3. Security Analysis

### 3.1 Root Cause

The root cause is assuming arithmetic is exact. In a fixed-width type it is not. Code must check before operations that can exceed the range, especially when values come from input.

### 3.2 Impact

- Undersized allocation followed by overflow.
- Bounds check bypass from a wrapped index.
- Infinite loops when a counter wraps.
- Logic bypass when a negative value becomes large.

### 3.3 Detection and Mitigation

Use sanitizers in testing, checked arithmetic in code, and hardened builds in production. Validate input ranges at trust boundaries. Prefer larger types where appropriate, but do not assume 64-bit arithmetic is safe for all inputs.

### 3.4 Relationship to Other Bugs

Integer overflow is a cause, not a final effect. It commonly leads to [[Buffer-Overflow]] or [[Out-of-Bounds-Access]]. Fixing the arithmetic fix the downstream bug.

## 4. Practical Implementation: Verification

### 4.1 Observe the Wrap Clearly

```bash
printf '4294967295\n' | ./int_overflow_demo
```

The demo uses a fixed value, so this just runs it. Expected output: the wrap line showing computed size 0. Security implication: seeing the wrap makes the concept concrete.

### 4.2 Test the Safe Version with a Huge Count

```c
#include <stdio.h>
#include <stdint.h>
#include <limits.h>

int main(void) {
    size_t count = SIZE_MAX;
    size_t element = 8;
    if (count > SIZE_MAX / element) {
        printf("overflow prevented\n");
        return 0;
    }
    return 1;
}
```

Compile and run.

```bash
gcc -Wall -Wextra -O2 -o check_overflow check_overflow.c
./check_overflow
```

Expected output: `overflow prevented`. Security implication: the guard works even at the largest input.

### 4.3 Run UBSan on a Signed Overflow Example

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

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=undefined -o signed_overflow signed_overflow.c
./signed_overflow
```

Expected output: a UBSan report naming signed integer overflow, possibly followed by the result. Security implication: UBSan catches undefined behaviour that compilers may otherwise exploit.

### 4.4 Standard Hardened Build

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o app app.c
```

Purpose: production hardening. Security implication: these flags reduce impact but do not replace checked arithmetic.

## 5. Advanced Topics

### 5.1 Compiler Optimisation and Undefined Behaviour

Because signed overflow is undefined, the compiler may remove checks that assume it cannot happen. This has led to real bugs where security checks were optimised away. UBSan helps reveal such code.

### 5.2 Integer Underflow

Subtracting from an unsigned value wraps to a large number. Code that computes remaining length as `used - needed` can underflow if `needed` is larger. Check both directions.

### 5.3 Conversion Bugs

Casting a large unsigned value to a signed type can produce a negative number. Casting a negative number to unsigned produces a large value. These conversions often bypass checks that compare against small limits.

### 5.4 Safe Libraries and Languages

C23 adds checked arithmetic functions in `<stdckdint.h>`. Rust detects overflow in debug builds and offers explicit wrapping operations when intended. These tools reduce the chance of silent bugs.

### 5.5 Research Directions

Research includes automatic integer range analysis, sanitizer improvements, and language designs that make overflow detection cheap in production. See [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Importance
Integer overflow is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It wraps an arithmetic result so a size or index no longer represents the real quantity. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Integer overflow, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
A fixed-width integer type has a limited range. Unsigned arithmetic wraps around; signed overflow is undefined behaviour in C. When a wrapped value is used as an allocation size or array index, a bounds check may pass while the underlying operation is far larger. A small wrapped size can produce an undersized allocation followed by a heap overflow.

Unsigned wrapping is defined, so it can be intentional, but a wrapped size is still a bug. Signed overflow is especially dangerous because compilers may optimise under the assumption it cannot occur. UndefinedBehaviorSanitizer detects signed overflow; check helpers and division guards prevent it before it happens; see [[UndefinedBehaviorSanitizer]]. Integer overflow is usually a cause that leads to buffer overflow or out-of-bounds access; see [[Buffer-Overflow]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=undefined,address -o math_demo math_demo.c && ./math_demo
```

Build a local demo that adds one to the largest value of an unsigned type and prints the result. Observe the wrap. Build a second demo that checks a multiplication against the maximum before allocating and confirm that the guard rejects an oversized count.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Assuming 64-bit arithmetic cannot overflow.
- Mixing signed and unsigned values in comparisons.
- Forgetting that `strlen` plus one can overflow at extreme values.
- Treating defined unsigned wrapping as safe for a size field.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A parser allocates too little memory for a large record. Inspect the size calculation with UBSan and check whether a product of count and element size wraps. Add a guard that compares the count with the maximum divided by the element size, then add a regression test with a count near the boundary; see [[Out-of-Bounds-Access]].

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
1. What problem does Integer overflow solve, and which step of an attack does it block?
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
See [[Out-of-Bounds-Access]], [[Heap-Corruption]], [[UndefinedBehaviorSanitizer]], and [[C-Safe-Buffer-Example]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

An integer overflow wraps a value beyond its type range. When the value is a size or index, the wrap can cause an undersized allocation and an out-of-bounds write. Unsigned wrapping is defined; signed overflow is undefined and especially dangerous. UndefinedBehaviorSanitizer and AddressSanitizer detect related errors, and checked arithmetic prevents them. You can observe wrapping with a small local C demo. The next note covers format string vulnerabilities.

## References

- [Clang documentation: UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [Clang documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [GCC documentation: Option Summary](https://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html) — GNU Project. Accessed 2026-11-25.
- [man7.org: malloc(3)](https://man7.org/linux/man-pages/man3/malloc.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [C standard drafts: N3096](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3096.pdf) — ISO C working group. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
