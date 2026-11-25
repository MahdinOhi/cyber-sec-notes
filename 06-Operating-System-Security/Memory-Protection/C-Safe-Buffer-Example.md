---
title: Safe C Buffer Example
aliases:
  - Safe Buffer Handling
tags:
  - operating-system-security
  - memory-protection
  - lab
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Safe C Buffer Example

> [!info]+ Key idea
>
> Safe buffer handling means passing a destination size to every copy and checking that size before writing. A small set of bounded patterns removes the buffer overflows that protections can only detect.

## 1. Fundamentals of Safe Buffer Handling

Buffer overflows happen when code copies without knowing the destination size; see [[Buffer-Overflow]]. The fix is to treat size as a first-class value and check it before every write.

Three rules cover most cases:

1. Know the destination capacity.
2. Limit the write to that capacity.
3. Account for a terminating byte when handling strings.

> [!note]+
>
> Protections such as canaries and fortify are a second layer. They detect or limit damage but do not replace correct code.

### 1.1 Unsafe Versus Safe Patterns

| Unsafe | Safe |
|---|---|
| `strcpy(dst, src)` | `snprintf(dst, sizeof dst, "%s", src)` |
| `strcat(dst, src)` | `strncat` with remaining space, or `snprintf` |
| `sprintf(dst, fmt, ...)` | `snprintf(dst, sizeof dst, fmt, ...)` |
| `gets(buf)` | `fgets(buf, sizeof buf, stdin)` |
| `scanf("%s", buf)` | `scanf("%<width>s", buf)` |

## 2. Technical Internals: The Safe Program

### 2.1 Full Source

```c
#include <stdio.h>
#include <string.h>

#define BUFFER_SIZE 16

int main(int argc, char **argv) {
    char buffer[BUFFER_SIZE];

    if (argc < 2) {
        fprintf(stderr, "usage: %s <text>\n", argv[0]);
        return 1;
    }

    snprintf(buffer, sizeof(buffer), "%s", argv[1]);
    printf("stored : %s\n", buffer);
    printf("length : %zu\n", strlen(buffer));
    return 0;
}
```

Explanation:

- `BUFFER_SIZE` defines the capacity in one place.
- `snprintf` writes at most `sizeof(buffer)` bytes including the terminator.
- The argument check prevents reading a missing argument.
- `strlen` reports the resulting length, which is at most fifteen.

### 2.2 Building and Running

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o safe_buffer safe_buffer.c
./safe_buffer "a short string"
./safe_buffer "$(python3 -c 'print("A"*60)')"
```

Purpose: compile and test with both short and long input. Expected output: the stored text truncated to fifteen characters and a length of at most fifteen. Common errors: forgetting to include `string.h` produces a warning for `strlen`. Security implication: the long input cannot overflow the buffer.

### 2.3 The Copy Diagram

```mermaid
flowchart TD
    A["Input string of arbitrary length"] --> B["snprintf receives destination size"]
    B --> C["Copy stops at size minus one"]
    C --> D["Terminating null byte written"]
    D --> E["No bytes beyond buffer touched"]
```

This diagram shows that the destination size controls the copy. The terminator is always inside the buffer.

### 2.4 Reading Input Safely

For standard input, use `fgets`.

```c
#include <stdio.h>

#define LINE_SIZE 64

int main(void) {
    char line[LINE_SIZE];
    if (fgets(line, sizeof(line), stdin) == NULL) {
        return 1;
    }
    printf("read: %s", line);
    return 0;
}
```

`fgets` reads at most `sizeof(line) - 1` characters and terminates the string. A long line is split across calls, which the program must handle if it expects a full line.

### 2.5 Allocating from Length

When the size is not fixed, compute it from the input.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(int argc, char **argv) {
    if (argc < 2) {
        return 1;
    }
    size_t length = strlen(argv[1]);
    char *copy = malloc(length + 1);
    if (copy == NULL) {
        return 1;
    }
    memcpy(copy, argv[1], length + 1);
    printf("copy: %s\n", copy);
    free(copy);
    return 0;
}
```

The allocation uses the actual length plus one for the terminator. Add an upper limit on `length` if input is untrusted to prevent excessive allocation.

## 3. Security Analysis

### 3.1 What This Prevents

- Stack buffer overflow from long input.
- Missing null terminator that causes over-read.
- Off-by-one errors when the terminator is forgotten.

### 3.2 What It Does Not Prevent

- Logic errors that use truncated data incorrectly.
- Integer overflow in size computations for huge inputs; see [[Integer-Overflow]].
- Format string bugs if the format argument is user-controlled; see [[Format-String-Vulnerability]].
- Use-after-free in code that manages dynamic buffers.

### 3.3 Verification with Tools

Run the safe program under AddressSanitizer and Valgrind. Both should report no errors for long inputs. This confirms that the bounds are respected.

## 4. Practical Implementation: Verification

### 4.1 Build with Sanitizers

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address,undefined -o safe_buffer_san safe_buffer.c
./safe_buffer_san "$(python3 -c 'print("B"*100)')"
```

Expected output: truncated text and no sanitizer report. Security implication: the write stays in bounds.

### 4.2 Build with Warnings as Errors

```bash
gcc -Wall -Wextra -Werror -O2 -D_FORTIFY_SOURCE=2 -o safe_buffer_w safe_buffer.c
```

Expected output: a binary with no warnings. Security implication: treating warnings as errors prevents unsafe patterns from entering code.

### 4.3 Compare with an Unsafe Version

Use the demo from [[Buffer-Overflow]] under ASan. Expected output: an overflow report. Security implication: comparing outputs shows the value of bounded copying.

### 4.4 Check Hardening Flags

```bash
nm safe_buffer | grep stack_chk
readelf -l safe_buffer | grep GNU_RELRO
```

Expected output: a canary symbol and a relocation segment. Security implication: confirms the second layer is present.

## 5. Advanced Topics

### 5.1 Truncation Policy

Silent truncation can be unsafe if the truncated value changes meaning, for example in a file path. Treat truncation as an error for critical data by comparing lengths before copying.

### 5.2 Safe APIs in Modern C

C23 introduces `memset_explicit` and checked arithmetic helpers. Some libraries provide length-aware string functions such as `strlcpy` and `strlcat`, though they are not standard C.

### 5.3 C++ Alternatives

`std::string` and `std::vector` manage sizes automatically and perform bounds checks in debug builds. They remove most manual buffer handling from new C++ code.

### 5.4 Memory-Safe Languages

Rust's `String` and slices enforce bounds in safe code. Mixed projects can move parsers to such languages while keeping C components behind narrow interfaces.

### 5.5 Secure Coding Standards

Standards such as CERT C and MISRA C provide rules for safe memory use. They are referenced in security standards notes in `12-Security-Standards-and-Frameworks/`.


## 5.6 Extended Study Notes

### Context and Importance
Safe C buffer handling is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It passes the destination size to every copy so a write cannot pass the buffer boundary. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Safe C buffer handling, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
The safe program uses `snprintf` with `sizeof(buffer)` to copy input into a fixed array. The function writes at most the array size including the terminator. For input from standard input it uses `fgets` with the array size. When the destination size is not fixed, the program derives it from the input length with a checked calculation before calling `malloc` and `memcpy`.

Bounded copies remove the buffer overflow at the source. They do not fix truncation policy, logic errors, integer overflow in size calculations, or use-after-free elsewhere. Treat truncation as an error for critical data such as file paths, and check computed sizes before allocation; see [[Integer-Overflow]]. Build all code with warnings as errors and apply the standard hardening flags; see [[Secure-C-Compilation]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -Werror -O2 -D_FORTIFY_SOURCE=2 -o safe safe.c && ./safe LONG_INPUT
```

The build treats warnings as errors so unsafe patterns fail the build. Running with a long input should produce a truncated result and no crash. Rebuild with AddressSanitizer and run the same input to confirm that no out-of-bounds write occurs.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Assuming truncation is harmless for all data types.
- Forgetting that `sizeof` gives bytes, not characters for wide strings.
- Computing a size with an operation that can wrap.
- Freeing a buffer while a pointer to it is still used.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A program truncates a file path and opens the wrong file. Compare the input length with the destination size before copying and reject inputs that would be truncated. This is a correctness fix as well as a security fix; see [[Memory-Disclosure]] for the related problem of revealing too much data.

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
1. What problem does Safe C buffer handling solve, and which step of an attack does it block?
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
See [[Buffer-Overflow]], [[Secure-C-Compilation]], [[Integer-Overflow]], and [[AddressSanitizer]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.


### Final Practical Note
When you finish a study session on this topic, write a short summary in your own words that covers three things: what the mechanism protects, what it does not protect, and how you would verify it. This habit turns reading into understanding. Test the summary by explaining it to someone who has not read the note. If you cannot answer a question without looking, revisit that section. Keep a small lab directory with the commands you ran and the observations you recorded, because memory behaviour depends on exact versions and settings, and a result without that context is hard to reuse.

## Summary

Safe buffer handling passes the destination size to every copy and checks lengths before writing. Use `snprintf`, `fgets`, and length-derived allocations instead of unbounded functions. Build with warnings as errors and sanitizers in testing, plus canaries and relro in production. Truncation must be handled deliberately for critical data. The next note covers inspecting memory from Python.

## References

- [man7.org: snprintf(3)](https://man7.org/linux/man-pages/man3/snprintf.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [man7.org: fgets(3)](https://man7.org/linux/man-pages/man3/fgets.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [man7.org: malloc(3)](https://man7.org/linux/man-pages/man3/malloc.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [GCC documentation: Warning Options](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html) — GNU Project. Accessed 2026-11-25.
- [Clang documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
