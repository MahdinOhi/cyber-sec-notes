---
title: Double Free
aliases:
  - Double-Free Vulnerability
  - Repeated Free
tags:
  - operating-system-security
  - memory-protection
  - vulnerability
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Double Free

> [!info]+ Key idea
>
> A double free happens when a program frees the same allocation more than once. The allocator's bookkeeping becomes inconsistent, so later allocations can return overlapping regions or the process aborts.

## 1. Fundamentals of Double Free

The `free` function tells the allocator that a block is no longer needed and may be reused. Calling `free` twice on the same pointer breaks this contract. The allocator may add the block to its free list twice, so two later allocations can receive the same address. Writes through one allocation then affect the other.

A double free is a lifetime error, like use-after-free; see [[Use-After-Free]]. The difference is the operation: use-after-free reads or writes stale memory, while double free repeats the deallocation itself.

Modern allocators detect many double frees and abort the process with an error message. This is a safe failure, but detection is not guaranteed for every allocator or every sequence.

> [!note]+
>
> This note explains the bug and its detection using local educational programs. It does not provide instructions for exploiting allocator behaviour.

### 1.1 How the Allocator Sees It

When a block is freed, the allocator records it as available. A second free of the same address makes the allocator treat an already-available block as newly freed. Depending on the allocator, this may create a loop in a free list, corrupt a size field, or trigger a consistency check that aborts.

### 1.2 Common Causes

- Error paths that free an object and then fall through to a normal path that frees it again.
- Containers that hold the same pointer twice.
- Unclear ownership between functions about who releases memory.
- Signal handlers or callbacks that free an object during an operation that will free it.
- Reusing a pointer variable after free without clearing it.

## 2. Technical Internals: Allocator Bookkeeping

### 2.1 The Sequence

```mermaid
flowchart TD
    A["Allocate block at address X"] --> B["Free X once"]
    B --> C["Allocator marks X available"]
    C --> D["Free X again through stale pointer"]
    D --> E["Allocator records X as available twice"]
    E --> F["Consistency check may abort"]
    E --> G["Later allocations may overlap"]
    G --> H["Writes to one alias affect the other"]
```

The diagram shows two outcomes. A checking allocator aborts at the second free. An allocator without checks may produce overlapping allocations, which is a correctness and security problem.

### 2.2 A Local Educational Demo

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *value = malloc(sizeof(int));
    if (value == NULL) {
        return 1;
    }
    *value = 42;
    printf("value: %d\n", *value);
    free(value);
    free(value);
    printf("second free returned\n");
    return 0;
}
```

Compile with AddressSanitizer.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -o double_free_demo double_free.c
./double_free_demo
```

Purpose: detect the repeated free. Expected output: an AddressSanitizer double-free report showing the second free and the original allocation site. Common errors: without ASan the glibc allocator may abort with a message about freeing an invalid pointer. Security implication: the detection prevents inconsistent allocator state from being used.

### 2.3 Detection Tools

- AddressSanitizer reports the exact location of the second free; see [[AddressSanitizer]].
- Valgrind Memcheck reports invalid frees; see [[Valgrind]].
- glibc prints a diagnostic such as "free(): double free detected" and aborts.
- Static analysis can find some obvious repeated frees.

### 2.4 The Fix

Clear the pointer after freeing and structure code so each object has one clear owner.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *value = malloc(sizeof(int));
    if (value == NULL) {
        return 1;
    }
    *value = 42;
    printf("value: %d\n", *value);
    free(value);
    value = NULL;
    if (value != NULL) {
        free(value);
    }
    printf("single free completed\n");
    return 0;
}
```

Compile with protections.

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o double_free_safe double_free_safe.c
```

Expected output: the value and the completion message. Security implication: the null check prevents the second free. Better still is to avoid holding stale pointers at all.

## 3. Security Analysis

### 3.1 Root Cause

The root cause is unclear ownership. When more than one code path believes it may free an object, repeated frees become likely. Good designs assign one owner and transfer ownership explicitly.

### 3.2 Impact

- Process abort from allocator detection, a denial of service.
- Overlapping allocations that cause data corruption.
- Incorrect program results when aliases are written.
- In older systems, control-flow changes through corrupted allocator structures. No exploitation procedure is given here.

### 3.3 Detection in Practice

Run programs under ASan during testing and under Valgrind when recompilation is not possible. Treat any double-free report as a bug to fix, not noise. In production, allocator aborts should be logged and crash reports collected.

### 3.4 Mitigation

- Set pointers to null after free.
- Use ownership-tracking types in C++, such as `unique_ptr`.
- Avoid global pointers to owned objects.
- Use memory-safe languages where possible.
- Enable hardened allocator checks.

### 3.5 Limitations

Nulling one pointer does not clear other copies. Allocator checks detect only some sequences. Testing tools find only exercised paths.

## 4. Practical Implementation: Verification

### 4.1 View the ASan Report

```bash
./double_free_demo 2>&1 | head -n 15
```

Purpose: see the key lines of the report. Expected output: a double-free header and stack traces. Security implication: this is evidence for a bug report.

### 4.2 Verify with Valgrind

```bash
gcc -Wall -Wextra -O0 -g -o double_free_vg double_free.c
valgrind --tool=memcheck --error-exitcode=1 ./double_free_vg
```

Purpose: confirm detection without sanitizers. Expected output: a report of an invalid free. Security implication: Valgrind is useful for legacy binaries; see [[Valgrind]].

### 4.3 Confirm the Safe Build

```bash
./double_free_safe
valgrind --tool=memcheck --error-exitcode=1 ./double_free_safe
```

Expected output: the messages and no errors. Security implication: both tools should pass before release.

### 4.4 Standard Hardened Compile

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o app app.c
```

Purpose: apply standard hardening to a real program. Security implication: canaries and relocation hardening reduce impact of other bugs but do not fix double free.

## 5. Advanced Topics

### 5.1 Double Free in C++

C++ smart pointers manage ownership automatically. `unique_ptr` allows one owner and frees once. `shared_ptr` uses reference counting, but cycles can leak. Mixing raw and smart pointers reintroduces the risk.

### 5.2 Allocator Safe Linking

Modern glibc uses safe linking to obscure pointers stored in free chunks. This makes many classic heap manipulation techniques unreliable. It is a defence layer, not a fix for the double-free bug.

### 5.3 Kernel Double Free

Kernel code uses `kfree`, and a repeated free can corrupt slab caches. Kernel developers use sanitizers such as KASAN in testing. Kernel exploit mitigations include freelist hardening.

### 5.4 Double Free Versus Invalid Free

An invalid free releases a pointer that was never allocated or an interior pointer rather than the start of a block. Both break allocator state. Detectors report them separately but the fix is similar: track valid ownership.

### 5.5 Research Directions

Research focuses on ownership inference, automatic pointer invalidation, and tagged memory that marks freed regions. See [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Purpose
Double free is best understood as one layer in a larger defence system. It repeats deallocation of the same block and leaves the allocator bookkeeping inconsistent. The idea exists because software written in languages such as C and C++ operates close to the hardware, where a small mistake can change the behaviour of a process without any visible warning. Protections such as this one turn a silent failure into a detectable one, or make an attack that depends on precise knowledge unreliable. They do not replace correct code, and they do not remove the underlying bug.

The practical importance of Double free becomes clear when you consider scale. A single desktop program may have a bug that never matters. The same bug in a network service, a browser, or an operating system component can be reached by untrusted input from many users. At that point, a protection that raises the cost of exploitation protects a large number of people. This is why operating system vendors invest in mechanisms that many application developers never think about.

### Mechanism in Detail
The `free` function records a block as available so it can be reused. A second call with the same pointer makes the allocator treat an already available block as newly freed. Depending on the implementation, this can create a loop in a free list, corrupt a size field, or trigger a consistency check that aborts the process. Modern glibc prints a diagnostic and terminates. AddressSanitizer keeps freed chunks in quarantine and reports the exact location of the second free together with the original allocation site.

The bug class differs from a use-after-free, where the stale pointer is read or written; see [[Use-After-Free]]. In a double free the deallocation itself is the invalid operation. The usual cause is unclear ownership: two code paths believe they may release the same object. Error paths are a common source, because a function may free an object on failure and then fall through to a shared cleanup block that frees it again. Good designs assign one owner and transfer ownership explicitly. In C++, a `unique_ptr` expresses single ownership in the type system. Setting a pointer to null after free helps only when every stale copy is found, so ownership discipline is the stronger fix.

The mechanism depends on cooperation between several layers. Hardware provides the primitive, such as a permission bit or a dedicated instruction. The operating system configures that primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. An application developer chooses build options that activate the feature. If any layer is missing, the protection is absent even though the source code appears correct. This dependence explains why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]].

### Worked Example
The following local demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -o df_demo df_demo.c && ./df_demo
```

Compile a local demo that allocates an integer, frees it, and frees it again. AddressSanitizer reports a double-free with stack traces for the second free and the allocation. Run this only in a lab. Do not extend the demo into an allocator manipulation exercise.

Expected output varies with the platform, so treat a sample as illustrative rather than guaranteed. If the result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report.

### Common Mistakes and Troubleshooting
- Nulling one pointer while other copies still refer to the freed block.
- Assuming that allocator checks always detect the error.
- Freeing an interior pointer rather than the address returned by malloc.
- Ignoring a crash in an error path because the success path is tested more often.

Each of these mistakes has the same root pattern: assuming that a protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap.

### Scenario: Investigating an Unexpected Result
A service aborts with a glibc message about freeing an invalid pointer. Run the failing request under ASan to get a precise location. The report points to a cleanup routine called from both a success path and an error path. Add a single cleanup label and ensure each object is released once. Add a regression test that exercises the error path, then verify with ASan and Valgrind; see [[Valgrind]].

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
See [[Heap-Corruption]], [[Use-After-Free]], [[Memory-Disclosure]], and [[AddressSanitizer]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together.


### Historical Context and Evolution
The double-free defence set did not appear all at once. Early systems gave programs direct access to physical memory with little or no protection, so a single mistake could corrupt the operating system itself. The move to virtual memory created a place where permission checks could be applied, and hardware vendors added bits and instructions specifically for security. Compilers then learned to insert checks automatically, so protections could be applied without rewriting every program. Understanding this order helps explain why modern systems need cooperation across so many layers: each generation added a mechanism on top of the assumptions of the previous one.

### Review Questions
1. What problem does The double-free defence set solve, and which attack step does it block?
2. Which layers must cooperate for it to work, and what happens if one is missing?
3. How would you verify that it is active on a system you are authorised to inspect?
4. What class of attack remains possible even when it is enabled?
5. Which bug classes are prevented rather than merely detected?
6. How does it interact with address randomisation and no-execute protection?
7. What would you record in a lab report to make the result reproducible?
8. Where would you look first if a test showed the protection was absent?

Answering these questions from memory is a useful self-test. If an answer is unclear, return to the relevant section of this note and to the related notes listed above. The goal is not to memorise names but to explain the mechanism, its scope, and its limits to another person.

## Summary

A double free repeats deallocation of the same block and makes allocator bookkeeping inconsistent. It often aborts the process or creates overlapping allocations. The root cause is unclear ownership. AddressSanitizer and Valgrind detect it, and clear ownership plus nulling pointers fix it. You can observe detection with a small local C demo. The next note covers out-of-bounds access.

## References

- [man7.org: free(3)](https://man7.org/linux/man-pages/man3/free.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [Clang documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [Valgrind documentation: Memcheck](https://valgrind.org/docs/manual/mc-manual.html) — Valgrind Developers. Accessed 2026-11-25.
- [GCC documentation: Option Summary](https://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html) — GNU Project. Accessed 2026-11-25.
- [Microsoft Learn: Smart pointers](https://learn.microsoft.com/en-us/cpp/cpp/smart-pointers-modern-cpp) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
