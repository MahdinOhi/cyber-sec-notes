---
title: Intel Control-Flow Enforcement Technology
aliases:
  - Intel CET
  - CET
  - Shadow Stack and IBT
tags:
  - operating-system-security
  - memory-protection
  - hardware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Intel Control-Flow Enforcement Technology

> [!info]+ Key idea
>
> Intel control-flow enforcement technology provides hardware support for a shadow stack and indirect branch tracking. Together they protect function returns and indirect calls from code-reuse attacks.

## 1. Fundamentals of Intel CET

Intel control-flow enforcement technology (CET) is a set of processor features that harden control flow. It is a direct response to return-oriented programming and jump-oriented programming, which reuse existing instructions; see [[ROP-Concepts]]. CET has two main parts:

- Shadow stack protection (SSP): a protected second stack holds return addresses and checks them on return; see [[Shadow-Stacks]].
- Indirect branch tracking (IBT): a check ensures that an indirect jump or call lands on an approved instruction.

The goal is to make code reuse unreliable even when an attacker can write memory. CET is hardware, so the checks are not ordinary instructions that software can skip. It requires support from the processor, the operating system, the loader, and the compiler.

> [!note]+
>
> CET is an Intel technology. AMD implements a compatible shadow stack feature in its processors, often under the name shadow stack. Software support is shared where the interfaces align.

### 1.1 Why Hardware Help Is Needed

Software-only control-flow integrity adds checks as instructions. An attacker who can change control flow may be able to skip those checks or forge their results. Hardware CET puts the shadow stack pointer in a special register and the check in the return instruction itself. Indirect branch tracking uses a dedicated instruction marker. This makes bypass significantly harder.

### 1.2 The Two Features at a Glance

| Feature | Protects | Mechanism |
|---|---|---|
| Shadow stack protection | Returns | Second protected stack with return addresses |
| Indirect branch tracking | Indirect calls and jumps | Target must begin with an endbr instruction |

## 2. Technical Internals: CET Operation

### 2.1 Shadow Stack Protection Details

The processor uses a shadow stack pointer register. On a call, it pushes the return address to the normal stack and to the shadow stack. On a return, it pops both and compares them. A mismatch raises a control protection exception.

The shadow stack memory is mapped with a special page type. Ordinary stores to it are blocked. Dedicated instructions manage the shadow stack for special cases such as longjmp and signal handling. The operating system must set up the mapping and handle the exceptions.

### 2.2 Indirect Branch Tracking

IBT requires that every valid indirect call or jump target begin with a special instruction, commonly written as `endbr64` or `endbr32`. When an indirect transfer lands on such an instruction, the CPU marks the transfer as valid. If the target does not begin with the marker, the CPU raises a control protection exception.

Compilers insert the marker at function entries when CET is enabled. Libraries and hand-written assembly must also include it. Old binaries without markers break when IBT is enforced, which is why operating systems enable IBT gradually and provide compatibility controls.

```mermaid
flowchart TD
    A["Indirect call instruction executes"] --> B["CPU reads target address"]
    B --> C["First instruction is an endbr marker"]
    C --> D["Transfer allowed"]
    B --> E["First instruction is not a marker"]
    E --> F["Control protection exception"]
    F --> G["Process terminated"]
```

This diagram shows the IBT check. It is a coarse check: any marked function entry is allowed, so it stops jumps into the middle of functions but not calls to a marked function the attacker chooses.

### 2.3 The Control Protection Exception

A CET violation raises a control protection exception, a specific processor exception type. The kernel handler decides how to respond. Usually it delivers a signal that terminates the process. The event may be logged for monitoring.

### 2.4 Toolchain and Loader Support

GCC and Clang support CET through the `-fcf-protection` flag. The linker writes notes into the ELF file that declare CET support. The dynamic loader checks these notes and enables the features when all loaded modules are compatible. If a library lacks the notes, the system may disable IBT for that process.

### 2.5 Operating System Support

The kernel must map shadow stack memory, manage the shadow stack pointer on context switches, and build correct frames for signals. Linux added user shadow stack support over several kernel releases. Windows exposes hardware-enforced stack protection through exploit protection settings.

## 3. Security Analysis

### 3.1 What CET Stops

- Return address overwrites and return-oriented programming through shadow stack protection.
- Jumps into the middle of functions through indirect branch tracking.
- Stack pivots, because the shadow stack pointer does not follow the normal stack pointer.

### 3.2 What CET Does Not Stop

- Calls to valid marked functions with malicious arguments, because IBT allows any marked target.
- Data-only attacks that do not change control flow.
- Attacks that exploit a bug in shadow stack management, such as manipulating the restore instruction.
- Systems where CET is present in hardware but disabled in software.

### 3.3 Comparison with ARM Pointer Authentication

CET uses a separate stack and target markers. ARM pointer authentication signs pointers cryptographically; see [[ARM-Pointer-Authentication]]. CET is generally simpler to deploy but requires a second memory region. Pointer authentication needs hardware keys and works within the existing pointer. Both defend against code reuse.

### 3.4 Impact of a Violation

A CET violation terminates the process. This is a safe failure but can cause denial of service if an attacker can trigger it repeatedly. Monitoring tools can collect these events as exploitation signals.

## 4. Practical Implementation: Checking CET

### 4.1 Check CPU Support

```bash
grep -m 1 flags /proc/cpuinfo | tr ' ' '\n' | grep -E 'shstk|ibt'
```

Purpose: check for shadow stack and indirect branch tracking support. `tr` splits the flags line into words, and `grep -E` matches either feature. Expected output: `shstk` and `ibt` if both are supported, or one of them, or no output. Common errors: no output on older CPUs. Security implication: hardware support is the first requirement; software support must also be present.

### 4.2 Build a CET-Enabled Program

```bash
gcc -Wall -Wextra -O2 -fcf-protection=full -o cet_program cet_program.c
```

Purpose: compile with both CET features. `-fcf-protection=full` asks for shadow stack and indirect branch tracking. Expected output: a binary with endbr markers and CET notes. Common errors: an older assembler may not support the markers. Security implication: the protection is active only when loaded on a supporting system.

### 4.3 Inspect CET Notes

```bash
readelf -n cet_program | grep -i -A 3 'cet\|ibt\|shstk'
```

Purpose: display ELF notes that describe CET features. Expected output: notes naming shadow stack and indirect branch tracking if present. Common errors: no output if the toolchain did not emit notes. Security implication: this confirms the binary is marked as CET compatible.

### 4.4 Disassemble to See the Marker

```bash
objdump -d cet_program | grep -m 3 endbr
```

Purpose: find indirect branch tracking markers in machine code. Expected output: lines containing `endbr64` on x86-64. Common errors: no output on a build without `-fcf-protection`. Security implication: markers at function entries are what IBT checks for.

### 4.5 Windows Check

On Windows, use the Exploit Protection panel or `Get-ProcessMitigation` to view hardware-enforced stack protection for a process. This requires a compatible CPU and a supported Windows version. Do not change system settings outside a lab snapshot.

## 5. Advanced Topics

### 5.1 CET and Just-in-Time Compilers

Runtimes that generate code must emit endbr markers and manage shadow stack entries. Browser vendors have updated their just-in-time compilers accordingly. Failure to do so either breaks execution or leaves gaps an attacker can use.

### 5.2 CET in the Kernel

Applying shadow stack protection to kernel code is more complex because kernel stacks switch frequently. Research and kernel development continue in this area. User-mode CET is the first deployed stage.

### 5.3 Compatibility and Gradual Deployment

Because old binaries lack markers, operating systems cannot enforce IBT everywhere immediately. They use notes to decide which processes get protection. Over time, distributions rebuild packages with CET support.

### 5.4 CET Bypass Research

Researchers have identified techniques that use valid marked functions and controlled stack pivots to bypass coarse IBT. Finer control-flow integrity is needed for stronger guarantees; see [[CFI]]. Shadow stack restore instructions are also studied for misuse. See [[Memory-Protection-Research]].

### 5.5 Performance

CET adds a small cost. Shadow stack pushes and pops use memory, and IBT adds a check at indirect transfers. Most workloads see low single-digit overhead, which is acceptable for the security gain.


## 5.6 Extended Study Notes

### Context and Importance
Intel control-flow enforcement technology is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It adds a hardware shadow stack and indirect branch tracking to block code reuse. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Intel control-flow enforcement technology, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
Shadow stack protection pushes return addresses to a protected stack and compares them on return. Indirect branch tracking requires indirect call and jump targets to begin with an endbr marker. A control protection exception is raised on a mismatch or an unmarked target. The compiler inserts markers and the linker records CET support in the binary.

CET needs CPU, kernel, loader, and compiler support. Old binaries without markers may not run with indirect branch tracking enforced, so operating systems enable it gradually using ELF notes. CET stops returns to forged addresses and jumps into function middles but allows calls to any marked function, so fine-grained control-flow integrity is still useful; see [[CFI]]. ARM uses pointer authentication instead; see [[ARM-Pointer-Authentication]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
grep -m 1 flags /proc/cpuinfo | tr ' ' '\n' | grep -E 'shstk|ibt'
```

Check whether the processor advertises shadow stack and indirect branch tracking. Compile a test program with `-fcf-protection=full` and inspect the binary with `readelf -n` and `objdump -d` to find CET notes and endbr markers.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Assuming a CPU flag means CET is active for processes.
- Building without `-fcf-protection=full` and expecting markers.
- Ignoring loader behaviour when a library lacks CET notes.
- Comparing x86 CET commands with ARM64 pointer authentication commands.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A program faults with a control protection exception. Check CPU flags and the binary notes first. If CET is active, inspect the faulting indirect call or return. A forged return address is blocked by the shadow stack; an indirect call into a function middle is blocked by indirect branch tracking. Fix the memory corruption that changed the control data; see [[Stack-Corruption]].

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
1. What problem does Intel control-flow enforcement technology solve, and which step of an attack does it block?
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
See [[Shadow-Stacks]], [[CFI]], [[ARM-Pointer-Authentication]], and [[Secure-C-Compilation]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

Intel CET adds hardware shadow stack protection and indirect branch tracking. The shadow stack checks return addresses, while IBT requires indirect transfer targets to start with an endbr marker. CET blocks many code-reuse attacks but not calls to valid functions with bad arguments or data-only attacks. You can check CPU flags, compile with `-fcf-protection=full`, and inspect ELF notes and markers. The next note describes ARM pointer authentication, a different hardware approach.

## References

- [Intel Control-Flow Enforcement Technology Specification](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-control-flow-enforcement-technology.html) — Intel Corporation. Accessed 2026-11-25.
- [Intel 64 and IA-32 Architectures Software Developer's Manual, Volume 3A](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel Corporation. Accessed 2026-11-25.
- [GCC documentation: Instrumentation Options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html) — GNU Project. Accessed 2026-11-25.
- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Control Flow Guard](https://learn.microsoft.com/en-us/windows/win32/secbp/control-flow-guard) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
