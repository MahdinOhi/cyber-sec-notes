---
title: Valgrind
aliases:
  - Valgrind Memcheck
tags:
  - operating-system-security
  - memory-protection
  - tool
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Valgrind

> [!info]+ Key idea
>
> Valgrind is a dynamic analysis framework whose Memcheck tool detects invalid memory accesses, use of uninitialised values, and leaks in a running program without requiring recompilation.

## 1. Fundamentals of Valgrind

Valgrind is a virtual machine that runs a program on a simulated processor. Tools plug into this framework to observe behaviour. The most widely used tool is Memcheck, which tracks every memory access and the initialised state of every byte.

Because Valgrind works on the binary, it does not need source code or special compiler flags. It is useful for legacy programs, third-party libraries, and situations where rebuilding with sanitizers is not practical. The trade-off is a large slowdown, often ten to fifty times, so it is a testing tool rather than a production monitor.

Memcheck detects:

- Reads and writes to invalid addresses.
- Use of uninitialised values.
- Invalid frees, including double free.
- Memory leaks at program exit.
- Mismatched allocation and free functions in some cases.

> [!note]+
>
> Valgrind is not the same as AddressSanitizer. ASan instruments code at compile time and is faster; Valgrind works on unmodified binaries and is slower but needs no rebuild; see [[AddressSanitizer]].

### 1.1 The Tool Suite

Valgrind includes several tools:

- Memcheck: memory errors and leaks.
- Cachegrind: cache and branch profiling.
- Callgrind: call graph profiling.
- Helgrind: thread data races.
- DRD: another thread error detector.
- Massif: heap profiling.

This note focuses on Memcheck because it is the memory-corruption tool.

## 2. Technical Internals: How Memcheck Works

### 2.1 Binary Instrumentation

Valgrind translates the program's machine code into an intermediate form, inserts checks, and executes it on a synthetic CPU. It tracks for each byte whether it is valid, addressable, and initialised. A load from an uninitialised byte is reported when that byte influences program behaviour, such as a branch or a system call.

```mermaid
flowchart TD
    A["Program binary loaded into Valgrind"] --> B["Code translated to intermediate form"]
    B --> C["Memory access checks inserted"]
    C --> D["Program runs on synthetic CPU"]
    D --> E["Invalid access or uninitialised value found"]
    E --> F["Memcheck prints report with stack trace"]
```

This diagram shows that Valgrind observes the running binary rather than relying on compile-time instrumentation.

### 2.2 Basic Usage

```bash
valgrind --tool=memcheck --leak-check=full ./program arg1
```

Purpose: run a program under Memcheck with full leak reporting. Explanation of options:

- `--tool=memcheck` selects the memory checking tool; this is the default and may be omitted.
- `--leak-check=full` reports each leaked block with allocation details.
- `./program arg1` is the target program and its argument.

Privileges: none. Expected output: program output plus a Memcheck summary with counts of errors and bytes leaked. Common errors: the program must be executable; stripped binaries give less useful stack traces. Security implication: findings should be fixed before release.

### 2.3 Useful Options

```bash
valgrind --tool=memcheck --error-exitcode=1 --track-origins=yes ./program
```

Explanation:

- `--error-exitcode=1` makes Valgrind return 1 when errors occur, so CI can detect failure.
- `--track-origins=yes` traces where uninitialised values came from, at extra cost.

Expected output: reports with origin information. Security implication: this helps diagnose the root cause of uninitialised-memory bugs.

### 2.4 A Local Educational Demo

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *values = malloc(4 * sizeof(int));
    if (values == NULL) {
        return 1;
    }
    values[0] = 1;
    printf("second value: %d\n", values[1]);
    free(values);
    return 0;
}
```

Compile with debug information and run.

```bash
gcc -Wall -Wextra -O0 -g -o valgrind_demo valgrind_demo.c
valgrind --tool=memcheck --track-origins=yes ./valgrind_demo
```

Purpose: detect a read of an uninitialised allocation. Expected output: a report about a conditional jump or use of an uninitialised value, with an origin trace to the `malloc` call. Common errors: without `-g` the stack trace lacks line numbers. Security implication: the report points to the exact source line. This is a safe local demo with no exploit content.

### 2.5 Reading Leak Reports

A leak report classifies blocks as definitely lost, indirectly lost, possibly lost, still reachable, or suppressed. Definitely lost means no pointer to the block remains. Still reachable means a pointer exists at exit, which is often harmless. Fix definitely lost and indirectly lost blocks first.

## 3. Security Analysis

### 3.1 Strengths

- No recompilation required.
- Detects uninitialised memory use, which ASan alone does not.
- Gives detailed stack traces with debug information.
- Works on a wide range of Unix-like systems.

### 3.2 Limitations

- Slow execution limits use to tests and small workloads.
- Only finds bugs on executed paths.
- Some programs, especially those using custom memory managers or signal handling, can behave differently under Valgrind.
- Not available on all platforms; Windows users often rely on sanitizers or Microsoft tools.

### 3.3 Security Value

Uninitialised reads are a source of memory disclosure; see [[Memory-Disclosure]]. Valgrind can find them in binaries that cannot be rebuilt, which makes it valuable for legacy components.

### 3.4 Integration

Run Valgrind in a nightly test job on critical binaries with `--error-exitcode=1`. Keep suppression files small and reviewed, because broad suppressions hide real bugs.

## 4. Practical Implementation: Verification

### 4.1 Confirm a Clean Program

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *value = malloc(sizeof(int));
    if (value == NULL) {
        return 1;
    }
    *value = 7;
    printf("%d\n", *value);
    free(value);
    return 0;
}
```

```bash
gcc -Wall -Wextra -O0 -g -o vg_clean vg_clean.c
valgrind --tool=memcheck --leak-check=full --error-exitcode=1 ./vg_clean
```

Expected output: the number 7 and a Memcheck summary with zero errors and zero bytes lost. Security implication: a clean report supports correctness.

### 4.2 Compare with ASan

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -o vg_asan vg_clean.c
./vg_asan
```

Purpose: confirm both tools agree on a clean program. Security implication: using both tools increases confidence.

### 4.3 Check Valgrind Availability

```bash
valgrind --version
```

Expected output: a version line. Common errors: "command not found" if not installed; install via the distribution package manager. Security implication: include the version in test records.

### 4.4 Use Suppressions Carefully

```bash
valgrind --tool=memcheck --suppressions=known.supp ./program
```

Purpose: ignore known false positives from libraries. Security implication: each suppression should be justified and documented, because suppressions can hide bugs.

## 5. Advanced Topics

### 5.1 Helgrind and Thread Errors

Helgrind detects data races and lock misuse. Race conditions can cause memory corruption indirectly. They belong to process security and concurrency topics; see `06-Operating-System-Security/Process-Security/` notes where available.

### 5.2 Valgrind and Optimised Binaries

Valgrind works on optimised binaries, but high optimisation can make reported line numbers confusing. Keep a debug build with symbols for analysis, or use separate debug information files.

### 5.3 Valgrind on macOS and Windows

Valgrind has limited support on newer macOS versions. Windows users typically use AddressSanitizer, Application Verifier, or Microsoft's debugging tools instead. Check current platform support before relying on it.

### 5.4 Massif for Heap Profiling

Massif reports which functions allocate the most memory. It helps find excessive allocation that could enable memory exhaustion denial of service.

### 5.5 Research Directions

Research explores faster dynamic analysis through hardware support and better static-dynamic hybrid tools. See [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Importance
Valgrind is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It observes an unmodified binary on a synthetic CPU and reports invalid accesses and leaks. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Valgrind, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
Valgrind translates machine code into an intermediate form and inserts checks. Memcheck tracks whether memory is addressable and initialised. A load from an uninitialised byte is reported when that byte influences behaviour. Leak classification at exit distinguishes definitely lost, indirectly lost, possibly lost, and still reachable blocks.

The tool needs no recompilation, which makes it valuable for legacy binaries and third-party components; see [[AddressSanitizer]] for the faster compiled alternative. It is much slower than native execution, so it belongs in tests. Suppressions should be small and reviewed, because broad suppressions hide real bugs.

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O0 -g -o demo demo.c && valgrind --tool=memcheck --leak-check=full --error-exitcode=1 ./demo
```

Compile with debug information for useful stack traces. The Valgrind options enable full leak reporting and a non-zero exit code on errors so a test pipeline can detect failure. Run only test workloads under Valgrind because of the slowdown.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Running performance-sensitive workloads under Valgrind.
- Using broad suppression files that hide findings.
- Forgetting `-g`, which removes line numbers.
- Treating still-reachable blocks as critical leaks.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A legacy binary shows intermittent wrong output. Run it under Memcheck with origin tracking to find where an uninitialised value came from. If the report points to a buffer that was partially filled, fix the output path so only intended bytes are written; see [[Memory-Disclosure]].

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
1. What problem does Valgrind solve, and which step of an attack does it block?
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
See [[AddressSanitizer]], [[UndefinedBehaviorSanitizer]], [[Memory-Disclosure]], and [[Memory-Corruption-Detection]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

Valgrind is a dynamic analysis framework; its Memcheck tool finds invalid accesses, uninitialised values, and leaks in unmodified binaries. It uses binary instrumentation and a synthetic CPU, so it is slow but needs no rebuild. Run it with `--leak-check=full` and `--error-exitcode=1` in tests. It complements AddressSanitizer, especially for uninitialised memory. The next note covers GDB basics for inspecting crashes.

## References

- [Valgrind documentation: Memcheck manual](https://valgrind.org/docs/manual/mc-manual.html) — Valgrind Developers. Accessed 2026-11-25.
- [Valgrind documentation: Valgrind manual](https://valgrind.org/docs/manual/manual.html) — Valgrind Developers. Accessed 2026-11-25.
- [Clang documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [GCC documentation: Debugging Options](https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html) — GNU Project. Accessed 2026-11-25.
- [man7.org: malloc(3)](https://man7.org/linux/man-pages/man3/malloc.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
