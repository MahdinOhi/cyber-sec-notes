---
title: Memory Protection Comparison
aliases:
  - Memory Protection Mechanisms Compared
tags:
  - operating-system-security
  - memory-protection
  - comparison
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Memory Protection Comparison

> [!info]+ Key idea
>
> Memory protections work at different layers and stop different attack steps. No single mechanism is enough, so modern systems combine hardware permissions, randomisation, canaries, and control-flow checks.

## 1. Fundamentals of Comparing Memory Protections

This note brings together the mechanisms explained earlier in the chapter and compares them. The purpose is to show which attack step each defence blocks and why they must be layered.

Memory corruption attacks follow a rough sequence:

1. A bug lets an attacker write outside intended bounds.
2. The write changes data or control information.
3. The program uses the corrupted value.
4. Execution or data becomes attacker-controlled.

Different defences act at different points. Some prevent step one, some detect step two, some make step three unreliable, and some block step four. A defence that acts early is generally stronger, but no defence covers every bug class.

> [!note]+
>
> A defence that stops one attack step does not repair the bug. The attacker may find a different step or a different bug. Layering raises the overall cost.

### 1.1 The Layers

- Hardware permissions: no-execute bit, user and supervisor bit, write-xor-execute.
- Address randomisation: user ASLR and kernel ASLR.
- Detection: stack canaries and guard pages.
- Control-flow enforcement: control-flow integrity, shadow stacks, pointer authentication, Intel CET.
- Testing and diagnostics: sanitizers and debuggers, covered later in the chapter.

## 2. Technical Internals: Mechanism by Mechanism

### 2.1 Comparison Table

| Mechanism | Layer | Attack step blocked | Needs hardware | Overhead |
|---|---|---|---|---|
| NX bit | Page permission | Execution of injected code | Yes | Very low |
| User and supervisor bit | Page permission | Access to kernel memory | Yes | Very low |
| Write-xor-execute | Policy | Writable executable pages | Partly | Very low |
| ASLR | Layout | Address guessing | No | Low |
| KASLR | Boot layout | Kernel address guessing | No | Low |
| Stack canary | Compiler check | Return address overwrite | No | Low |
| Guard page | Page permission | Stack exhaustion and large overflows | Yes | Low |
| CFI | Runtime check | Invalid indirect transfers | Sometimes | Low to medium |
| Shadow stack | Hardware state | Return address overwrite | Yes | Low |
| Intel CET | Hardware | Returns and indirect jumps | Yes | Low |
| ARM PAC | Hardware signature | Forged pointers | Yes | Low |
| ASan | Instrumentation | Many memory errors in testing | No | High in testing |
| UBSan | Instrumentation | Undefined behaviour in testing | No | Medium |

### 2.2 What Each Protects Against

- NX bit and DEP: stop stack and heap shellcode. See [[NX-Bit]] and [[DEP-Windows]].
- ASLR: stops blind address guessing. See [[ASLR-OS]] and [[KASLR]].
- Canaries: stop return address overwrites on the stack. See [[Stack-Canaries]].
- Guard pages: stop stack exhaustion from becoming silent corruption. See [[Guard-Pages]].
- W^X: stops creating a writable executable code page. See [[W-X]].
- CFI: stops indirect calls to invalid targets. See [[CFI]].
- Shadow stacks and CET: stop return address overwrites and jumps into function middles. See [[Shadow-Stacks]] and [[Intel-CET]].
- Pointer authentication: stops forged pointers on ARM. See [[ARM-Pointer-Authentication]].

### 2.3 Matching Defences to Bug Classes

| Bug class | Best early defence | Detection | Last-resort defence |
|---|---|---|---|
| Stack buffer overflow | Bounded copies, canary | ASan, canary abort | NX, ASLR, shadow stack |
| Heap overflow | Bounded copies, allocator hardening | ASan | ASLR, CFI |
| Use-after-free | Lifetime discipline | ASan | ASLR |
| Double free | Ownership discipline | ASan | Allocator checks |
| Format string | Avoid user format strings | Fortify warnings | NX, ASLR |
| Integer overflow | Checked arithmetic | UBSan | Bounds checks |
| Out-of-bounds access | Bounds checking | ASan, UBSan | Page permissions |

The root cause fixes in the left columns are always most effective. Defences in later columns reduce impact.

### 2.4 A Layered Diagram

```mermaid
flowchart TD
    A["Memory bug occurs"] --> B["Can bug write out of bounds"]
    B --> C["Canary or guard page detects"]
    C --> D["Randomisation hides targets"]
    D --> E["NX and W-X block execution"]
    E --> F["CFI and shadow stack block control transfer"]
    F --> G["Attack stopped or unreliable"]
    B --> H["Safe code prevents the bug"]
    H --> I["No corruption occurs"]
```

This diagram shows the layered idea. Each layer can stop an attack that passed the previous one. Safe code is the ideal first layer, but defences remain necessary because bugs are inevitable.

## 3. Security Analysis

### 3.1 Why No Single Defence Is Enough

NX stops injected code, but code reuse bypasses it. ASLR hides addresses, but leaks reveal them. Canaries detect stack writes, but heap bugs remain. CFI restricts control transfers, but data-only attacks remain. Each defence has a defined scope, and attackers adapt to the gap.

### 3.2 How Defences Interact

Some defences reinforce one another. NX forces code reuse, which makes ASLR more valuable. ASLR makes canary leaks harder because addresses are unknown. CFI and shadow stacks cover the forward and backward edges of control flow. This is why a hardened build uses several flags together; see [[Secure-C-Compilation]].

### 3.3 Trade-offs

- Performance: hardware features have low cost; instrumentation in testing is slower.
- Compatibility: strict W^X and CFI can break old programs and just-in-time compilers.
- Complexity: some defences require support across CPU, firmware, kernel, loader, and compiler.
- False sense of security: enabling a flag does not remove the underlying bug.

### 3.4 Choosing a Defence Set

For a Linux server, a practical baseline is a no-execute stack, full ASLR, stack protector, fortify source, read-only relocations, and a compiler with CFI where supported. For a Windows client, the baseline is DEP, ASLR, Control Flow Guard, and hardware-enforced stack protection where available. Add sanitizers in testing and fix the bugs they find.

## 4. Practical Implementation: Auditing a Defences Set

### 4.1 Check Linux User ASLR

```bash
cat /proc/sys/kernel/randomize_va_space
```

Expected output: 2 for full randomisation. Security implication: lower values weaken defence.

### 4.2 Check Kernel Pointer Hiding

```bash
cat /proc/sys/kernel/kptr_restrict
```

Expected output: 1 or 2 on a hardened system. Security implication: this complements [[KASLR]].

### 4.3 Check a Binary's Hardening Flags

```bash
readelf -l /bin/ls | grep -E 'GNU_STACK|GNU_RELRO'
```

Purpose: check for a non-executable stack and read-only relocation segment. Expected output: GNU_STACK with RW flags and a GNU_RELRO entry. Security implication: absence of these suggests weaker hardening.

### 4.4 Compile a Hardened Program

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o hardened_program program.c
```

Purpose: apply a standard hardening set. Each flag adds a layer described in [[Secure-C-Compilation]]. Expected output: a compiled binary. Security implication: this reduces exploitability but does not fix logic bugs.

### 4.5 Check Windows Exploit Protection

```powershell
Get-ProcessMitigation -Name notepad.exe
```

Purpose: view exploit protection settings where the cmdlet is available. Expected output: a table of mitigations. Security implication: confirm DEP, ASLR, and control-flow settings on managed systems.

## 5. Advanced Topics

### 5.1 Defence-in-Depth Metrics

 Researchers measure how many defences a binary has and how strong each is. Checksec is a common tool for this on Linux. A high score is useful but not proof of safety, because configuration and runtime behaviour matter.

### 5.2 Attack Surface Reduction

Removing unnecessary code is as important as adding protections. A smaller program has fewer bugs. Static linking, minimal libraries, and seccomp filters reduce what an attacker can reach. This is a theme across the Operating System Security domain.

### 5.3 The Role of Memory-Safe Languages

Languages such as Rust remove whole classes of memory errors at compile time. They do not eliminate logic errors or unsafe blocks. Mixed codebases still need the protections in this chapter for components written in C and C++.

### 5.4 Hardware Roots of Trust

Secure boot and measured boot protect the code that establishes memory protections. If the kernel is replaced at boot, all later defences can be disabled. This connects the Memory Protection chapter to the Boot Security chapter.

### 5.5 Research Frontier

Research explores finer-grained randomisation, data-flow integrity, capability machines, and formal verification of isolation. See [[Memory-Protection-Research]] and [[Memory-Protection-Limitations]].


## 5.6 Extended Study Notes

### Context and Importance
Comparison of memory protections is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It shows that each protection blocks a different attack step and that layering is essential. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Comparison of memory protections, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
Hardware permissions block access and execution, randomisation hides addresses, canaries and guard pages detect corruption, and control-flow checks block reuse. Each mechanism has a defined scope and gaps. No-execute protection forces attackers toward code reuse, which makes randomisation more valuable. Randomisation hides addresses, which makes canary leaks harder.

Choosing a defence set means prioritising low-cost, high-coverage controls first and adding stronger mechanisms where the platform supports them. A Linux baseline uses stack protector, fortify, PIE, and relocations; a Windows baseline uses DEP, ASLR, Control Flow Guard, and hardware stack protection; see [[Secure-C-Compilation]] and [[Windows-Memory-Protection]]. Memory-safe languages remove many bugs at the source but do not eliminate logic errors.

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
readelf -l ./app | grep -E 'GNU_STACK|GNU_RELRO' && cat /proc/sys/kernel/randomize_va_space
```

These commands check two layers at once: binary hardening and system randomisation. Add `nm ./app | grep stack_chk` for canaries and `grep 'rwxp' /proc/self/maps` for mapping policy. Record all results together.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Treating a high hardening score as proof of safety.
- Ignoring runtime configuration that can disable a compiled-in feature.
- Assuming one platform's tools apply unchanged to another.
- Omitting the underlying bug fix while adding layers.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A binary passes every hardening check but still crashes on malformed input. Layers reduce exploitability but do not fix the bug. Run the failing input under sanitizers, find the root cause, and fix it; see [[Memory-Corruption-Root-Causes]]. Then re-verify the layers to confirm they remain active.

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
1. What problem does Comparison of memory protections solve, and which step of an attack does it block?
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
See [[Memory-Protection-Limitations]], [[Secure-C-Compilation]], [[Memory-Protection-Summary]], and [[Memory-Protection-Research]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

Memory protections form layers that stop different steps of an attack. Hardware permissions block access and execution, randomisation hides targets, canaries and guards detect corruption, and control-flow enforcement blocks reuse. No single mechanism is sufficient, and each has trade-offs. A practical baseline combines several flags and hardware features, with sanitizers used during testing. The next note begins the vulnerability section with buffer overflow.

## References

- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [GCC documentation: Option Summary](https://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html) — GNU Project. Accessed 2026-11-25.
- [Microsoft Learn: Exploit Protection](https://learn.microsoft.com/en-us/windows/security/threat-protection/microsoft-defender-atp/exploit-protection) — Microsoft. Accessed 2026-11-25.
- [Intel 64 and IA-32 Architectures Software Developer's Manual, Volume 3A](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel Corporation. Accessed 2026-11-25.
- [ARM Architecture Reference Manual, ARMv8-A](https://developer.arm.com/documentation/ddi0487/latest) — Arm Limited. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
