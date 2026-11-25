---
title: Control-Flow Integrity
aliases:
  - CFI
  - Control Flow Integrity
tags:
  - operating-system-security
  - memory-protection
  - exploitation-defense
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Control-Flow Integrity

> [!info]+ Key idea
>
> Control-flow integrity restricts indirect jumps and calls so that they can only reach valid destinations. It blocks code-reuse attacks such as return-oriented programming even when an attacker can overwrite a function pointer.

## 1. Fundamentals of Control-Flow Integrity

Control-flow integrity (CFI) is a defence that checks whether a control transfer goes to an allowed destination. Programs contain direct transfers, whose target is fixed in the code, and indirect transfers, whose target is computed at run time. Examples of indirect transfers include virtual function calls, function pointers, and returns.

Attacks such as return-oriented programming work by changing an indirect transfer's target to a location the attacker chooses; see [[ROP-Concepts]]. CFI limits the set of legal targets. If an attacker changes a function pointer to a gadget at an unexpected address, the check fails and the program stops.

The idea has two parts:

- A control-flow graph (CFG) that describes which transfers are legal. This is usually built by the compiler or derived from source code.
- A runtime check that enforces the graph, often using a label or identifier placed at each legal destination.

> [!note]+
>
> CFI does not prevent the memory bug that changed the pointer. It prevents the corrupted pointer from redirecting execution to an invalid location.

### 1.1 Coarse-Grained and Fine-Grained CFI

Coarse-grained CFI allows a broad set of targets, such as any function with the same signature. Fine-grained CFI restricts each call site to the exact set of valid functions. Fine-grained protection is stronger but harder to implement because it needs precise type information and must handle indirect calls through libraries.

### 1.2 Forward and Backward Edge Protection

- Forward edge: indirect calls and jumps through function pointers or virtual tables.
- Backward edge: returns from functions, which use the return address on the stack.

Some CFI schemes protect only the forward edge. Shadow stacks protect the backward edge; see [[Shadow-Stacks]]. A complete design protects both.

## 2. Technical Internals: How CFI Is Implemented

### 2.1 Label-Based Checking

A common implementation inserts a unique identifier at each legal destination. At each indirect call, the compiler emits code that checks the target's identifier before jumping. If the identifier is not in the allowed set, the program aborts.

```mermaid
flowchart TD
    A["Indirect call through function pointer"] --> B["Read target address"]
    B --> C["Check target identifier"]
    C --> D["Identifier in allowed set"]
    D --> E["Transfer to target"]
    C --> F["Identifier invalid"]
    F --> G["Abort process"]
```

In this diagram the check is placed between computing the target and transferring control. It happens at run time on every protected indirect call.

### 2.2 Clang CFI

Clang supports several CFI schemes:

- `cfi-vptr`: checks C++ virtual calls against class hierarchy information.
- `cfi-icall`: checks indirect C function calls against function type information.
- `cfi-function`: checks that a function is entered only at its valid entry point.

These checks are enabled with compiler flags such as `-fsanitize=cfi` and require link-time optimisation with `-flto`. The compiler needs whole-program information to build the control-flow graph.

### 2.3 Microsoft Control Flow Guard

Windows implements CFI as Control Flow Guard (CFG). The compiler emits a check before each indirect call, and the operating system maintains a bitmap of valid targets. At run time the check consults the bitmap. A call to an address not in the bitmap is blocked. This is a coarse-grained scheme that works across modules; see the Control Flow Guard note in `06-Windows-Security/`.

### 2.4 Hardware Support

Intel control-flow enforcement technology adds hardware shadow stacks and indirect branch tracking; see [[Intel-CET]]. ARM pointer authentication signs return addresses and function pointers; see [[ARM-Pointer-Authentication]]. Hardware support reduces overhead and makes bypass harder because checks are not just ordinary software instructions.

### 2.5 Limitations of the Graph

CFI is only as good as the control-flow graph. If the graph includes too many targets, an attacker still has useful gadgets. If it misses a legitimate target, the program breaks. Dynamic code loading and just-in-time compilation complicate graph construction.

## 3. Security Analysis

### 3.1 What CFI Stops

- Return-oriented programming that relies on jumping to arbitrary instruction sequences.
- Corrupted virtual table pointers in C++.
- Overwritten function pointers used to redirect execution.
- Some virtual machine and browser exploits that depend on code reuse.

### 3.2 What CFI Does Not Stop

- Attacks that reuse targets allowed by the graph, such as calling a legitimate function with bad arguments.
- Data-only attacks that do not change control flow.
- Memory disclosure, which can still leak secrets.
- Backward-edge attacks unless shadow stacks or return address signing are also used.

### 3.3 Impact and Detection

A CFI violation usually terminates the process, similar to a canary failure. In an enterprise, repeated violations can indicate exploitation attempts. Windows logs some CFG violations through event tracing; endpoint tools may collect them.

### 3.4 Comparison with Other Defences

| Defence | Protects against | Mechanism |
|---|---|---|
| No-execute protection | Injected code on data pages | Page permission bit |
| Stack canaries | Return address overwrite on stack | Random value check |
| Address randomisation | Guessing addresses | Layout shifting |
| CFI | Invalid indirect control transfers | Target validation |
| Shadow stacks | Return address overwrite | Separate protected copy |

These defences are complementary, not substitutes.

## 4. Practical Implementation: Observing CFI

### 4.1 Build with Clang CFI in a Lab

This program uses a function pointer. It is a local educational demo with no exploit payload.

```c
#include <stdio.h>

typedef int (*operation)(int);

int increment(int value) { return value + 1; }
int decrement(int value) { return value - 1; }

int main(void) {
    operation op = increment;
    printf("result: %d\n", op(5));
    op = decrement;
    printf("result: %d\n", op(5));
    return 0;
}
```

Compile with Clang CFI.

```bash
clang -Wall -Wextra -O2 -flto -fsanitize=cfi -fno-sanitize-trap=cfi -o cfi_demo cfi_demo.c
./cfi_demo
```

Purpose: build and run a program with CFI checks. `-flto` enables link-time optimisation needed for whole-program analysis. `-fsanitize=cfi` enables the checks. `-fno-sanitize-trap=cfi` prints a diagnostic instead of trapping on failure. Expected output: two result lines, 6 and 4. Common errors: linking without LTO produces an error about missing CFI support. Security implication: the checks are invisible on valid control flow but stop invalid targets.

Build with full hardening for comparison:

```bash
clang -Wall -Wextra -O2 -flto -fsanitize=cfi -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o cfi_demo cfi_demo.c
```

### 4.2 Check Windows CFG Support

```powershell
Get-Process -Id $PID | Select-Object ProcessName, Id
```

Purpose: identify a process for further inspection in a Windows lab. Expected output: a small table. To check CFG settings, use the Exploit Protection panel or `Set-ProcessMitigation` with `Get-ProcessMitigation` where available. Security implication: CFG can be enabled system-wide or per executable.

### 4.3 View CFG Status with PowerShell

```powershell
Get-ProcessMitigation -Name notepad.exe
```

Purpose: show exploit protection settings for a named process, where the cmdlet is available. Expected output: a list of mitigations with status values. Common errors: the cmdlet may not exist on all Windows versions; it belongs to the Microsoft Defender for Endpoint tooling. Security implication: CFG status is one part of an exploit protection audit.

### 4.4 Inspect a Binary for CFI Symbols

```bash
nm cfi_demo | grep -i cfi
```

Purpose: look for compiler-inserted CFI symbols or checks. Expected output: symbols may appear depending on the scheme and stripping. Common errors: a stripped binary hides them. Security implication: presence of checks confirms the build used CFI.

## 5. Advanced Topics

### 5.1 CFI and C++ Virtual Calls

C++ virtual calls are a common attack target because their targets come from tables in writable memory. CFI checks that the target belongs to a valid class hierarchy. Attackers have responded with counterfeit object-oriented programming, which uses valid virtual functions with corrupted object state. This shows that precise graphs are not enough against data-only attacks.

### 5.2 CFI in the Kernel

Applying CFI to kernel code is harder because of dynamic module loading and assembly code. Clang CFI can be enabled for parts of the Linux kernel with suitable configuration. The checks add overhead but raise the cost of kernel exploits.

### 5.3 CFI Performance

Fine-grained checks cost more than coarse-grained ones. Browser vendors measure overhead carefully and often enable CFI only in sensitive components. Hardware support such as indirect branch tracking reduces the cost.

### 5.4 CFI and Just-in-Time Code

Just-in-time generated code may not be in the static control-flow graph. Runtimes must register valid targets with the CFI mechanism. Failure to do so either breaks execution or creates unchecked regions.

### 5.5 Research Directions

Research focuses on more precise graphs, protecting backward edges without hardware, and combining CFI with data-flow integrity. See [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Importance
Control-flow integrity is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It restricts indirect calls and jumps to valid destinations, blocking code-reuse attacks. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Control-flow integrity, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
The compiler builds a control-flow graph describing legal targets for each indirect transfer. It inserts a check that runs before the transfer and compares the target with the allowed set. Clang supports virtual call checks, indirect call checks, and function entry checks. Windows implements a coarse-grained version called Control Flow Guard that consults a bitmap of valid entry points at run time.

CFI blocks jumps into the middle of functions and corrupt function pointers, but it allows any target that the graph considers legal. An attacker who calls a valid function with bad arguments may still succeed. Data-only attacks do not change control flow and are outside its scope; see [[Memory-Protection-Limitations]]. Forward-edge protection is complemented by shadow stacks for returns; see [[Shadow-Stacks]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
clang -Wall -Wextra -O2 -flto -fsanitize=cfi -o cfi_demo cfi_demo.c && ./cfi_demo
```

Link-time optimisation is required so the compiler can see whole-program type information. The demo uses a function pointer and should run normally. Inspect the binary for CFI metadata with `readelf` or `nm`. A violation in a lab build aborts the process.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Building without LTO and expecting CFI checks to appear.
- Assuming CFI covers return addresses.
- Ignoring libraries that were not built with CFI metadata.
- Treating a coarse-grained check as a precise guarantee.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A program fails only when a plugin is loaded. The plugin may not have CFI metadata, so its entry points are not in the allowed set. Rebuild the plugin with the same toolchain and flags, or isolate it in a separate process. Do not disable CFI globally to accommodate one component; see [[Memory-Protection-Comparison]].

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
1. What problem does Control-flow integrity solve, and which step of an attack does it block?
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
See [[ROP-Concepts]], [[Shadow-Stacks]], [[Intel-CET]], and [[Windows-Memory-Protection]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

Control-flow integrity restricts indirect calls and jumps to valid destinations, blocking code-reuse attacks. It works by building a control-flow graph and checking targets at run time. Clang offers several CFI schemes, Windows provides Control Flow Guard, and hardware support comes from Intel CET and ARM pointer authentication. CFI does not stop data-only attacks or targets that are legal in the graph. You can build a small C demo with Clang CFI and inspect exploit protection on Windows. The next note covers shadow stacks, which protect return addresses.

## References

- [Clang documentation: Control Flow Integrity](https://clang.llvm.org/docs/ControlFlowIntegrity.html) — LLVM Project. Accessed 2026-11-25.
- [Microsoft Learn: Control Flow Guard](https://learn.microsoft.com/en-us/windows/win32/secbp/control-flow-guard) — Microsoft. Accessed 2026-11-25.
- [Intel Control-Flow Enforcement Technology Specification](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-control-flow-enforcement-technology.html) — Intel Corporation. Accessed 2026-11-25.
- [GCC documentation: Code Gen Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html) — GNU Project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
