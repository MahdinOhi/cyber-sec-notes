---
title: Buffer Overflow
aliases:
  - Buffer Overrun
  - Memory Corruption
tags:
  - operating-system-security
  - memory-protection
  - vulnerability
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Buffer Overflow

> [!info]+ Key idea
>
> A buffer overflow happens when a program writes more data into a fixed-size memory region than it can hold. The extra bytes corrupt neighbouring memory and can change program behaviour or enable code execution.

## 1. Fundamentals of Buffer Overflow

A buffer is a region of memory reserved for data, usually a fixed number of bytes. A buffer overflow, also called a buffer overrun, occurs when a program writes past the end of that region. The extra bytes land in adjacent memory that belongs to something else, such as another variable, a saved register, or a return address.

Buffer overflows are among the oldest and most important software vulnerabilities. They appear whenever a program copies input into a fixed-size buffer without checking the length. Languages such as C and C++ require the programmer to manage memory manually, so they are especially prone to this class of bug.

The root cause is a missing bounds check. A bounds check compares the amount of data to be written with the space available. Without it, the write is unconstrained.

> [!note]+
>
> A buffer overflow is a bug. Exploitation is the act of taking advantage of it. This note explains the bug and defences using local educational examples. It does not provide exploit instructions.

### 1.1 Overflow and Underflow

- Overflow: writing past the high end of a buffer.
- Underflow: writing before the low end of a buffer.

Both corrupt adjacent memory. Underflows are less common but follow the same principle.

### 1.2 Where Buffers Live

Buffers can be on the stack, on the heap, or in global data. The location determines what neighbouring memory is likely to be corrupted and which defences apply; see [[Memory-Segments]].

- Stack buffers: neighbours include local variables and saved return addresses.
- Heap buffers: neighbours include allocator metadata and other allocations.
- Global buffers: neighbours include other global variables.

## 2. Technical Internals: How Overflow Happens

### 2.1 The Unsafe Pattern

The classic unsafe pattern uses a function that copies without a length limit.

```c
#include <stdio.h>
#include <string.h>

void unsafe_copy(const char *input) {
    char buffer[8];
    strcpy(buffer, input);
    printf("copied: %s\n", buffer);
}

int main(int argc, char **argv) {
    if (argc < 2) {
        return 1;
    }
    unsafe_copy(argv[1]);
    return 0;
}
```

Compile as a local educational demo.

```bash
gcc -Wall -Wextra -O0 -o overflow_demo overflow_demo.c
```

`strcpy` copies bytes until it reaches a null terminator in the source. It does not know the size of `buffer`. If `input` is longer than seven characters plus the terminator, the copy writes past the buffer.

### 2.2 What Gets Corrupted

When `buffer` is on the stack, memory beyond it typically holds other locals, a saved frame pointer, and a saved return address. A long overflow can overwrite these values. If the return address changes, the function may jump to an unintended location when it finishes. This is the basis of stack corruption attacks; see [[Stack-Corruption]].

When the buffer is on the heap, the overflow may write into allocator metadata, which records the size and status of chunks. A later allocation or free then misbehaves; see [[Heap-Corruption]].

### 2.3 The Overflow Diagram

```mermaid
flowchart TD
    A["Function allocates an 8-byte buffer"] --> B["Input longer than 8 bytes supplied"]
    B --> C["Copy writes bytes into the buffer"]
    C --> D["Extra bytes pass the buffer end"]
    D --> E["Neighbouring local variables corrupted"]
    E --> F["Further bytes reach saved frame data"]
    F --> G["Return address corrupted"]
    G --> H["Function returns to an invalid address"]
    H --> I["Crash or control-flow violation"]
```

In this diagram the damage grows with the length of the copy. A short overflow may only corrupt a neighbouring variable. A longer one reaches control data. Defences aim to detect or block the write before step eight.

### 2.4 Common Unsafe Functions

Several standard C functions are dangerous when used with untrusted input:

- `strcpy`: copies a string with no length check.
- `strcat`: appends a string with no length check.
- `sprintf`: formats into a buffer with no length check.
- `gets`: reads input into a buffer with no length check.
- `scanf` with an unbounded `%s`: reads into a buffer with no length check.

Modern compilers warn about these functions, and `gets` was removed from the C standard. Safe alternatives use explicit sizes.

### 2.5 Safe Alternatives

```c
#include <stdio.h>
#include <string.h>

void safe_copy(const char *input) {
    char buffer[8];
    snprintf(buffer, sizeof(buffer), "%s", input);
    printf("copied: %s\n", buffer);
}

int main(int argc, char **argv) {
    if (argc < 2) {
        return 1;
    }
    safe_copy(argv[1]);
    return 0;
}
```

Compile with protections.

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o safe_copy safe_copy.c
```

`snprintf` takes the destination size and never writes more than that many bytes. It always terminates the string within the buffer. Expected output with a long argument: a truncated message. Security implication: the bug is removed, not merely detected.

## 3. Security Analysis

### 3.1 Root Cause

The root cause is trusting input length. Any code that copies data into a fixed region must know both the source length and the destination capacity. When they come from different places, a check is required.

### 3.2 Possible Impact

- Crash from corrupted data or invalid control flow.
- Incorrect computed results from silent variable corruption.
- Bypass of security checks if a flag variable is changed.
- Code execution if control data is redirected, though modern defences make this harder.

### 3.3 Detection

- Compiler warnings with `-Wall -Wextra`.
- Fortify source, which checks known buffer sizes at run time.
- Stack canaries, which detect stack corruption before return.
- AddressSanitizer, which detects out-of-bounds writes during testing; see [[AddressSanitizer]].
- Fuzzing, which feeds many inputs to find crashes.

### 3.4 Mitigation

Use bounded functions such as `snprintf`, `strncpy` with care, or length-aware APIs. Prefer memory-safe languages for new code. Apply compiler protections as a second layer. Fix the bug rather than relying only on defences.

## 4. Practical Implementation: Observing the Bug Safely

### 4.1 Trigger a Detected Overflow

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -o overflow_checked overflow_demo.c
./overflow_checked $(python3 -c 'print("A"*40)')
```

Purpose: observe a protection abort. Expected output: a stack smashing or fortify message and an aborted process. Common errors: the exact message depends on the compiler and library. Security implication: the abort prevents control hijack. This is a local detection demo, not an exploit.

### 4.2 Observe with AddressSanitizer

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -o overflow_asan overflow_demo.c
./overflow_asan $(python3 -c 'print("A"*40)')
```

Purpose: get a detailed diagnostic of the out-of-bounds write. Expected output: an AddressSanitizer report showing the write, the buffer, and the stack frame. Common errors: ASan must be linked at both compile and link time. Security implication: this is the preferred way to find the bug during development; see [[AddressSanitizer]].

### 4.3 Inspect Compiler Warnings

```bash
gcc -Wall -Wextra -O2 -D_FORTIFY_SOURCE=2 -o overflow_warn overflow_demo.c
```

Purpose: see what the compiler says about the unsafe copy. Expected output: a warning about `strcpy` or possible overflow. Security implication: warnings are free bug detection and should be treated as errors in builds.

### 4.4 Verify the Safe Version

```bash
./safe_copy $(python3 -c 'print("A"*40)')
```

Expected output: a truncated string beginning with seven A characters. Security implication: the bounded write prevents corruption.

## 5. Advanced Topics

### 5.1 Off-by-One Errors

An off-by-one overflow writes just one byte past the buffer. It is easy to miss and can be enough to corrupt a length field or the null terminator of an adjacent string. Bounds checks must account for the terminating byte.

### 5.2 Integer Overflow Leading to Overflow

If a length calculation wraps, a bounds check may pass while the actual copy is huge. This links buffer overflows to integer overflow; see [[Integer-Overflow]]. Safe code uses checked arithmetic for sizes.

### 5.3 Stack Versus Heap Exploitability

Historically stack overflows were easier to exploit because the return address is nearby. Heap overflows are harder because allocator layout is complex. Both are serious, and modern protections have narrowed the difference.

### 5.4 Memory-Safe Languages

Rust prevents buffer overflows in safe code through ownership and bounds checks. Unsafe blocks still allow them. Migrating critical parsers to such languages reduces the attack surface substantially.

### 5.5 Historical Examples

Many major incidents involved buffer overflows, including worms that spread by overflowing network service buffers. These events drove the adoption of ASLR, no-execute protection, and safer coding practices. They are studied in `13-Security-Research-and-Case-Studies/`.


## 5.6 Extended Study Notes

### Context and Importance
Buffer overflow is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It writes past a fixed-size region and corrupts adjacent memory, which can change results or control flow. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Buffer overflow, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
A buffer is a region reserved for data. Functions such as `strcpy` copy until a terminator and do not know the destination size. When the source is longer than the buffer, extra bytes land in neighbouring storage. On the stack they may reach local variables, saved registers, and a return address. On the heap they may reach allocator metadata or another allocation; see [[Stack-Corruption]] and [[Heap-Corruption]].

The root cause is a missing length check, not a particular function. Any copy that trusts input length is a candidate. The fix is a bounded operation such as `snprintf` with `sizeof(buffer)`, plus checked arithmetic for computed sizes. Canaries and no-execute protection limit impact but do not remove the bug; see [[Stack-Canaries]] and [[NX-Bit]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -o demo demo.c && ./demo LONG_INPUT
```

Compile a local demo with a small buffer and an unbounded copy. AddressSanitizer reports the out-of-bounds write with the allocation site. Rebuild the safe version with `snprintf` and confirm that no report appears. Do not extend the demo into an exploit exercise.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Forgetting the terminating byte in a bounds calculation.
- Assuming a canary prevents the write.
- Using the fixed size from a different buffer in the copy.
- Testing only with short input.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A program crashes on a long file name. Build it under ASan and replay the failing name. The report names the copy and the buffer size. Check whether the size was hard-coded and whether the input length was validated. Replace the copy with a bounded operation and add the failing name as a regression test; see [[C-Safe-Buffer-Example]].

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
1. What problem does Buffer overflow solve, and which step of an attack does it block?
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
See [[Stack-Corruption]], [[Heap-Corruption]], [[Out-of-Bounds-Access]], and [[AddressSanitizer]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

A buffer overflow writes past a fixed-size region and corrupts adjacent memory. The root cause is a missing length check, common in C functions such as `strcpy`. Impact ranges from crashes to control hijack, and detection uses canaries, fortify, and sanitizers. The fix is bounded copying such as `snprintf`, plus compiler protections as a second layer. The next note examines stack corruption in detail.

## References

- [man7.org: strcpy(3)](https://man7.org/linux/man-pages/man3/strcpy.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [man7.org: snprintf(3)](https://man7.org/linux/man-pages/man3/snprintf.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [GCC documentation: Option Summary](https://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html) — GNU Project. Accessed 2026-11-25.
- [Clang documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [Microsoft Learn: /GS Buffer Security Check](https://learn.microsoft.com/en-us/cpp/build/reference/gs-buffer-security-check) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
