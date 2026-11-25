---
title: Memory Corruption Detection
aliases:
  - Detecting Memory Errors
tags:
  - operating-system-security
  - memory-protection
  - detection
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Memory Corruption Detection

> [!info]+ Key idea
>
> Memory corruption detection combines compiler warnings, runtime sanitizers, dynamic analysis, and production monitoring. Each method finds different bugs at different stages, so they are used together.

## 1. Fundamentals of Detection

Detection answers a simple question: did a program access memory incorrectly? The answer can come at compile time, at run time during testing, or in production after deployment.

Methods differ in what they find and what they cost:

- Compiler warnings find suspicious code patterns before execution.
- Sanitizers instrument code to check each access during testing.
- Dynamic analysis tools observe a program without recompiling it.
- Runtime checks such as canaries detect corruption at a critical moment.
- Monitoring catches crashes and violation reports in production.

> [!note]+
>
> Detection is not prevention. Finding a bug means it can be fixed. A canary that aborts a process limits damage but leaves the bug in place.

### 1.1 The Detection Timeline

| Stage | Method | Cost | Finds |
|---|---|---|---|
| Compile | Warnings and static analysis | Low | Suspicious patterns |
| Test | ASan, UBSan, MSan | Medium | Actual bad accesses |
| Test | Valgrind | High | Invalid accesses and leaks |
| Production | Canaries, allocator checks | Low | Corruption at checkpoints |
| Production | Crash monitoring | Low | Symptoms in the field |

## 2. Technical Internals: Detection Mechanisms

### 2.1 Shadow Memory

AddressSanitizer uses shadow memory, a parallel region that records the state of each byte of application memory. A byte marked as redzone or freed is poisoned. Every load and store is instrumented to consult the shadow state. If the state says the access is invalid, ASan reports an error; see [[AddressSanitizer]].

### 2.2 Instrumentation

Sanitizers insert checks during compilation. For each memory access, a small amount of code verifies the shadow state. This is why builds must be made with the sanitizer flag and why the overhead is significant.

### 2.3 Runtime Checkpoints

Canaries are checked at function return. Allocator checks run during `malloc` and `free`. Guard pages fault when touched. These checkpoints catch corruption only when execution passes them, so they are less complete than shadow memory but cheap enough for production.

```mermaid
flowchart TD
    A["Bug writes invalid memory"] --> B["Detection method depends on stage"]
    B --> C["Sanitizer checks each access"]
    C --> D["Immediate report"]
    B --> E["Canary checked at function return"]
    E --> F["Abort if value changed"]
    B --> G["Allocator check at free"]
    G --> H["Abort if metadata invalid"]
    B --> I["Guard page fault on boundary touch"]
    I --> J["Signal to process"]
```

This diagram shows that different detectors notice the same bug at different moments. Sanitizers give the most precise report; runtime checkpoints give a cheaper but narrower signal.

### 2.4 Static Analysis

Static analysers reason about code without running it. They find paths where a pointer may be null, a buffer too small, or a value uninitialised. They scale well but cannot know all run-time values, so they report possible issues rather than certainties.

### 2.5 Fuzzing

Fuzzing feeds many generated inputs to a program and watches for failures. Combined with sanitizers, it is highly effective for parsers and file formats. A crash found by fuzzing usually comes with a reproducer that developers can analyse.

## 3. Security Analysis

### 3.1 Choosing a Method

- During development, use compiler warnings and static analysis.
- During testing, use ASan and UBSan with a broad test suite.
- For programs that cannot be rebuilt, use Valgrind.
- For production, rely on canaries, allocator checks, and crash monitoring.
- For parsers exposed to untrusted input, add fuzzing.

### 3.2 False Positives and Negatives

Static analysis can over-report. Sanitizers can miss bugs on paths that tests do not reach. Canaries only cover some stack corruption. No single method is complete.

### 3.3 Value of Early Detection

The earlier a bug is found, the cheaper it is to fix. A warning during development costs minutes. A sanitizer report in testing costs hours. A crash in production costs much more and may mean data was exposed.

### 3.4 Monitoring Production

Canary failures, allocator aborts, and guard faults should be logged and aggregated. A single event may be a bug; a pattern may indicate attempted exploitation. Crash reports should be protected because they can contain memory-derived data.

## 4. Practical Implementation: Detection Workflow

### 4.1 Step One: Warnings

```bash
gcc -Wall -Wextra -Wformat=2 -Werror -O2 -o app app.c
```

Purpose: fail the build on suspicious code. Expected output: compiler errors listing the offending lines. Security implication: this is the cheapest detection layer.

### 4.2 Step Two: ASan and UBSan

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address,undefined -fno-omit-frame-pointer -o app_san app.c
./app_san
```

Purpose: instrument the program for memory and undefined-behaviour checks. `-fno-omit-frame-pointer` improves stack traces. Expected output: detailed reports for triggered bugs. Security implication: run the full test suite with this build.

### 4.3 Step Three: Valgrind

```bash
valgrind --tool=memcheck --leak-check=full --error-exitcode=1 ./app
```

Purpose: check an unmodified binary. Expected output: reports of invalid accesses and leaks, and a non-zero exit if errors occur. Security implication: integration into test pipelines makes detection automatic.

### 4.4 Step Four: Production Hardening

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o app app.c
```

Purpose: enable runtime checkpoints. Security implication: violations terminate the process and can be monitored.

### 4.5 Step Five: Fuzzing Setup Concept

A fuzzer such as libFuzzer or AFL can be built with ASan and run on a target function. This note does not provide a full harness. The key idea is automated input generation plus sanitizer detection.

## 5. Advanced Topics

### 5.1 Sanitizer Combinations

ASan and UBSan can be combined in one build as shown above. MemorySanitizer detects uninitialised reads but requires all libraries to be instrumented, which limits its use. ThreadSanitizer finds data races rather than memory errors.

### 5.2 Sanitizers in Continuous Integration

Many projects run a sanitizer build alongside the normal build in CI. Bugs are caught as soon as a test triggers them. This shifts detection left in the development cycle.

### 5.3 Kernel Sanitizers

The Linux kernel has KASAN for out-of-bounds and use-after-free detection, UBSAN for undefined behaviour, and KMSAN for uninitialised memory. They are enabled in debug and fuzzing kernels, not typically in production.

### 5.4 Detection in Memory-Safe Languages

Rust removes many memory errors at compile time, but unsafe code still needs sanitizers. Sanitizers support mixed-language projects to some extent.

### 5.5 Research Directions

Research aims to lower sanitizer overhead so some checks can run in production, and to improve static analysis precision. See [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Purpose
Memory corruption detection is best understood as one layer in a larger defence system. It combines warnings, sanitizers, dynamic analysis, runtime checkpoints, and production monitoring. The idea exists because software written in languages such as C and C++ operates close to the hardware, where a small mistake can change the behaviour of a process without any visible warning. Protections such as this one turn a silent failure into a detectable one, or make an attack that depends on precise knowledge unreliable. They do not replace correct code, and they do not remove the underlying bug.

The practical importance of Memory corruption detection becomes clear when you consider scale. A single desktop program may have a bug that never matters. The same bug in a network service, a browser, or an operating system component can be reached by untrusted input from many users. At that point, a protection that raises the cost of exploitation protects a large number of people. This is why operating system vendors invest in mechanisms that many application developers never think about.

### Mechanism in Detail
Detection happens at several stages. Compiler warnings identify suspicious source patterns before execution. Sanitizers instrument code so that each memory access or arithmetic operation is checked at run time. Valgrind observes an unmodified binary on a synthetic processor and tracks the state of memory. Runtime checkpoints such as canaries and allocator consistency checks fire at function returns and allocation calls. Crash monitoring collects the failures that reach users.

The stages trade cost against precision. A warning costs nothing at run time but sees only patterns. A sanitizer gives a precise report with source lines but slows the program and only sees executed paths. Valgrind needs no rebuild but is much slower. Canaries and allocator checks are cheap enough for production but notice corruption only at checkpoints. Production monitoring sees the final symptom without necessarily knowing the cause. A mature project applies all of them: warnings in every build, sanitizers in continuous integration, Valgrind for legacy components, and monitoring after deployment; see [[Memory-Corruption-Root-Causes]].

The mechanism depends on cooperation between several layers. Hardware provides the primitive, such as a permission bit or a dedicated instruction. The operating system configures that primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. An application developer chooses build options that activate the feature. If any layer is missing, the protection is absent even though the source code appears correct. This dependence explains why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]].

### Worked Example
The following local demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address,undefined -fno-omit-frame-pointer -o app_san app.c && ./app_san
```

This builds one test binary with both memory and undefined-behaviour checks. `-g` provides source lines and `-fno-omit-frame-pointer` improves backtraces. Run the full test suite with this build. Any report should produce a bug ticket with the compiler version, flags, and the exact input that triggered it.

Expected output varies with the platform, so treat a sample as illustrative rather than guaranteed. If the result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report.

### Common Mistakes and Troubleshooting
- Running sanitizer builds only on a small subset of tests.
- Treating a clean test run as proof that untested paths are safe.
- Suppressing reports instead of fixing the underlying cause.
- Forgetting that production hardening flags are different from sanitizer flags.

Each of these mistakes has the same root pattern: assuming that a protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap.

### Scenario: Investigating an Unexpected Result
A new release passes unit tests but produces more crash reports than the previous one. Compare the crash signatures and look for repeated faulting functions. Build the affected component with ASan and UBSan and run the integration tests. If a report appears, fix the cause and add the input to the test suite. If no report appears, run the component under Valgrind to catch uninitialised reads, which ASan does not detect; see [[Valgrind]]. Deploy the fix and confirm that the crash rate returns to its previous level.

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
See [[AddressSanitizer]], [[UndefinedBehaviorSanitizer]], [[Valgrind]], and [[Memory-Corruption-Mitigation]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together.


### Historical Context and Evolution
Memory corruption detection did not appear all at once. Early systems gave programs direct access to physical memory with little or no protection, so a single mistake could corrupt the operating system itself. The move to virtual memory created a place where permission checks could be applied, and hardware vendors added bits and instructions specifically for security. Compilers then learned to insert checks automatically, so protections could be applied without rewriting every program. Understanding this order helps explain why modern systems need cooperation across so many layers: each generation added a mechanism on top of the assumptions of the previous one.

### Review Questions
1. What problem does Memory corruption detection solve, and which attack step does it block?
2. Which layers must cooperate for it to work, and what happens if one is missing?
3. How would you verify that it is active on a system you are authorised to inspect?
4. What class of attack remains possible even when it is enabled?
5. Which bug classes are prevented rather than merely detected?
6. How does it interact with address randomisation and no-execute protection?
7. What would you record in a lab report to make the result reproducible?
8. Where would you look first if a test showed the protection was absent?

Answering these questions from memory is a useful self-test. If an answer is unclear, return to the relevant section of this note and to the related notes listed above. The goal is not to memorise names but to explain the mechanism, its scope, and its limits to another person.


### One More Practical Note
When you apply this material to a real project, start by writing down the exact build and test commands. A command recorded without its compiler version, optimisation level, and platform is difficult to reproduce. Keep a small lab directory with the source, the build script, and the reports, and label each run. Over time this record becomes a baseline that makes regressions visible. It also prevents the common mistake of comparing results from different configurations as though they were the same experiment. Share the record with teammates so that a finding can be reviewed independently.

## Summary

Memory corruption detection spans warnings, sanitizers, dynamic analysis, runtime checkpoints, and monitoring. Sanitizers give precise reports during testing; canaries and allocator checks give cheap signals in production; Valgrind works on unmodified binaries. A layered workflow applies each method at the right stage. The next note explains mitigation, which limits the impact of bugs that remain.

## References

- [Clang documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [Clang documentation: UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [Valgrind documentation](https://valgrind.org/docs/manual/manual.html) — Valgrind Developers. Accessed 2026-11-25.
- [GCC documentation: Warning Options](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html) — GNU Project. Accessed 2026-11-25.
- [Linux kernel documentation: KASAN](https://www.kernel.org/doc/html/latest/dev-tools/kasan.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
