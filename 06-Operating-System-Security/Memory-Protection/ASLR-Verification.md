---
title: ASLR Verification
aliases:
  - Verifying Address Randomisation
tags:
  - operating-system-security
  - memory-protection
  - verification
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ASLR Verification

> [!info]+ Key idea
>
> This lab verifies that address space layout randomisation is active by comparing memory addresses across repeated runs of a small program and by checking the relevant Linux settings.

## 1. Fundamentals of the Lab

Address space layout randomisation shifts code, libraries, heap, and stack to different addresses on each program start; see [[ASLR-OS]]. This lab confirms the behaviour using only read-only observation and a harmless local program. No exploit code is involved.

The lab runs in an isolated Ubuntu 24.04 virtual machine or container. Take a snapshot before starting. Do not disable protections on a host system.

### 1.1 What You Will Observe

- Function, global, heap, library, and stack addresses across runs.
- The global ASLR setting.
- The effect of building with and without position-independent code.

## 2. Technical Internals: The Mechanism Under Test

When a program starts, the kernel draws random offsets and applies them while building its mappings. Two runs of the same program should show different addresses for randomisable regions. The relative order of segments stays similar; see [[Process-Address-Space]].

The key control is the sysctl value `kernel.randomize_va_space`:

- 0 disables randomisation.
- 1 randomises stack and libraries.
- 2 adds heap randomisation and is the hardened default.

Position-independent executables are needed for the main code to move. A non-PIE binary has a fixed code address even when the setting is 2.

```mermaid
flowchart TD
    A["Program starts"] --> B["Kernel reads randomize_va_space"]
    B --> C["Value 2 enables full randomisation"]
    C --> D["Draw offsets for stack heap libraries and PIE code"]
    D --> E["Build page tables"]
    E --> F["Program prints its addresses"]
    F --> G["Next run draws new offsets"]
```

This diagram links the control setting to the observable addresses. The lab measures the final step.

## 3. Security Analysis

### 3.1 Why Verification Matters

A hardening control that is assumed active but is not gives false assurance. Verifying ASLR confirms that one layer of the defence stack is present. Randomisation reduces the reliability of address-dependent attacks; see [[ROP-Concepts]].

### 3.2 Limits of the Test

Seeing different addresses proves randomisation happened, not how strong it is. Entropy depends on the platform and address space size. A single leak can defeat the defence regardless of the observed shift; see [[Memory-Disclosure]].

### 3.3 Safety

The lab only reads memory addresses from a program that prints them itself. It does not write outside buffers or attempt control hijack. Temporarily changing the sysctl value must be done only in the isolated VM and restored immediately.

## 4. Practical Implementation: Step by Step

### 4.1 Check the Setting

```bash
cat /proc/sys/kernel/randomize_va_space
```

Purpose: read the current ASLR policy. Expected output: 2 on a hardened system. Privileges: none. Security implication: any lower value should be investigated.

### 4.2 Create the Test Program

```c
#include <stdio.h>
#include <stdlib.h>

int global_value = 5;

int main(void) {
    int local = 1;
    int *heap = malloc(sizeof(int));
    if (heap == NULL) {
        return 1;
    }
    printf("code  : %p\n", (void *)&main);
    printf("global: %p\n", (void *)&global_value);
    printf("heap  : %p\n", (void *)heap);
    printf("stack : %p\n", (void *)&local);
    free(heap);
    return 0;
}
```

Purpose: print four addresses from different regions. Compile as a position-independent executable.

```bash
gcc -Wall -Wextra -O2 -fPIE -pie -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o aslr_probe aslr_probe.c
```

Explanation of flags: `-fPIE -pie` allows the code to move; the remaining flags are standard hardening from [[Secure-C-Compilation]].

### 4.3 Run Repeatedly

```bash
for i in 1 2 3 4 5; do ./aslr_probe; echo "---"; done
```

Purpose: collect five samples. Expected output: five groups where most addresses differ between runs. Common errors: if addresses repeat, check the sysctl value and whether the binary is PIE. Security implication: variation confirms randomisation.

### 4.4 Confirm with the maps File

```bash
./aslr_probe & pid=$!; sleep 1; grep '\[stack\]' /proc/$pid/maps; wait
```

Purpose: observe the stack mapping of a live run. Expected output: an address range that changes between runs. Security implication: connects the printed addresses to kernel mappings.

### 4.5 Compare a Non-PIE Build (Lab Only)

```bash
gcc -Wall -Wextra -O2 -fno-pie -no-pie -o aslr_fixed aslr_probe.c
./aslr_fixed
./aslr_fixed
```

Purpose: show that the code address stays fixed without PIE. Expected output: identical code addresses across runs while heap and stack still change. Security implication: PIE is required for randomising the main program.

### 4.6 Restore State

If you changed the sysctl value in the lab, restore it:

```bash
sudo sysctl -w kernel.randomize_va_space=2
```

Verify with the first command. Security implication: never leave a system with randomisation disabled.

## 5. Advanced Topics

### 5.1 Measuring Entropy

Repeating the probe many times and collecting the distribution of addresses gives a rough entropy estimate. This is a research activity, not a production check.

### 5.2 ASLR on Windows

Windows randomises executables, libraries, heap, and stack. Inspect with Process Explorer or Exploit Protection settings; see [[DEP-Windows]] and [[Windows-Memory-Protection]].

### 5.3 Interaction with KASLR

Kernel randomisation is separate and changes only at boot; see [[KASLR]]. This lab does not test kernel layout.

### 5.4 Bypass Considerations

A program that leaks its own addresses is safe, but a real application that leaks pointers to an attacker defeats randomisation. This lab uses printing intentionally for education.

### 5.5 Reporting

Record the sysctl value, compiler version, and sample addresses in the lab report. Note that exact values are illustrative and vary by system.

### 5.7 Extended Discussion: What the Samples Really Show

The loop in step 4.3 prints four addresses per run. It is tempting to conclude that any changing line proves randomisation and any fixed line proves a flaw. Neither conclusion is justified without care. The heap and stack addresses usually change because the kernel applies random offsets. The code address changes only if the binary is position-independent. The address of an uninitialised global may appear similar across runs because the loader places globals relative to the image base, so it changes when the base changes but stays at a constant offset from it. Library addresses come from a separate randomisation pool.

A more careful analysis compares differences between addresses within one run. The distance between `main` and a global should stay constant, because they are part of the same image. The distance between the stack and the heap varies because each region has its own offset. If distances that should be constant start changing, something unusual is happening, such as a runtime patch or a loader feature. Record both absolute addresses and relative distances in the lab report.

Another subtlety is process reuse. A service that forks from a long-running parent inherits its parent's layout, so repeated connections may show the same addresses. ASLR randomises at process creation through `execve`, not at fork. To see fresh randomisation, the program must be executed again, not forked. This distinction matters when evaluating a network service.

### 5.8 Worked Scenario: An Unexpected Result

Imagine the lab produces identical addresses on every run. Work through the possible causes in order. First, read `/proc/sys/kernel/randomize_va_space`; if it is 0, randomisation is disabled. If it is 1, the heap may not be randomised, which explains a fixed heap line. Second, check `file ./aslr_probe`; if the output says `executable` rather than `pie executable`, the code cannot move. Rebuild with `-fPIE -pie`. Third, check for a wrapper that sets an `LD_...` environment variable or a personality flag that disables randomisation for the process. Fourth, confirm you are running the binary you think you are running by printing its path.

If only one region stays fixed, the result is expected. A non-PIE binary has a fixed code address but a random stack and heap. A program that calls `mmap` with a fixed address hint may also get a stable mapping. The kernel is permitted to ignore the hint, so this behaviour varies. Recording the exact binary type and the setting makes these cases easy to explain.

Now imagine the addresses change but a database of previous observations shows a small set of repeated values. This suggests low entropy. Entropy depends on how many bits the kernel randomises and on the address space. A 32-bit system has far fewer possibilities than a 64-bit one; see [[ASLR-OS]]. Treat this as a research observation, not a failure of the lab.

### 5.9 Troubleshooting Table

| Observation | Likely cause | Next check |
|---|---|---|
| All addresses identical | ASLR disabled or non-PIE binary | Read sysctl and run `file` |
| Code fixed, stack and heap changing | Binary built without PIE | Rebuild with `-fPIE -pie` |
| Heap fixed with setting 1 | Partial randomisation mode | Set value 2 in the lab |
| Addresses repeat across children | Fork inherits layout | Re-execute rather than fork |
| Permission denied reading sysctl | Container or restricted environment | Inspect within an authorised VM |

### 5.10 Verification Checklist and Cleanup

Record the sysctl value, the output of `file`, the compiler version, and at least five sample runs. Confirm that the stack mapping in `/proc` changes between runs. If you changed the sysctl, restore it and verify the restored value. Remove generated binaries and text files, or keep them in a labelled lab directory for the report. Never leave a system with `kernel.randomize_va_space=0`.

The lab demonstrates one layer of the defence stack. It does not test kernel randomisation, which changes only at boot; see [[KASLR]]. It does not measure how a leak would defeat randomisation; see [[Memory-Disclosure]]. Those are separate topics with their own verification methods.


## 5.6 Extended Study Notes

### Context and Importance
ASLR verification is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It confirms that address randomisation is active by comparing addresses across repeated runs. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study ASLR verification, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
The lab reads the kernel sysctl setting, builds a small position-independent program, and prints addresses from code, globals, heap, and stack in several runs. Differences between runs indicate that randomisation is applied. A non-PIE comparison build shows a fixed code address while the stack and heap continue to move.

The observation proves that randomisation happened, not how strong it is. Entropy depends on the platform, and a leak can defeat the defence regardless of the observed shift. The lab also teaches that fork inherits a layout, so fresh randomisation requires re-execution; see [[ASLR-OS]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
for i in 1 2 3; do ./aslr_probe; done
```

This loop runs the probe three times. Compare the address groups. If all lines are identical, check the sysctl value and the binary type with `file`. Record the compiler version and flags with the results.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Comparing runs of different binaries and drawing conclusions.
- Forgetting to restore a changed sysctl value.
- Treating illustrative addresses as guaranteed values.
- Running the lab on a host instead of an isolated VM.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A test shows identical addresses on every run. Check the sysctl, then run `file` to see whether the binary is PIE. If the setting is 1, the heap may be fixed by design. If the addresses repeat across children of a long-running parent, the layout was inherited rather than randomised; see [[ASLR-OS]] for the distinction.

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
1. What problem does ASLR verification solve, and which step of an attack does it block?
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
See [[ASLR-OS]], [[KASLR]], [[proc-Memory-Inspection]], and [[Stack-Heap-Demonstration]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

This lab verifies ASLR by reading the sysctl setting and comparing addresses from a PIE test program across runs. Different addresses confirm randomisation; a non-PIE build shows a fixed code address. Work in an isolated VM, restore any changed setting, and treat the results as evidence of randomisation, not a measure of entropy. The next note demonstrates stack and heap behaviour.

## References

- [Linux kernel documentation: sysctl kernel settings](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/kernel.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [GCC documentation: Code Gen Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html) — GNU Project. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Microsoft Learn: Address Space Layout Randomization](https://learn.microsoft.com/en-us/windows/security/threat-protection/microsoft-defender-atp/address-space-layout-randomization) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: proc filesystem](https://www.kernel.org/doc/html/latest/filesystems/proc.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
