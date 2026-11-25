---
title: GDB Basics for Memory Inspection
aliases:
  - GDB
  - GNU Debugger
tags:
  - operating-system-security
  - memory-protection
  - tool
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# GDB Basics for Memory Inspection

> [!info]+ Key idea
>
> GDB is the GNU debugger. It lets you stop a program at a chosen point, inspect variables and memory, and examine a crash, which makes it useful for understanding memory layout and diagnosing faults.

## 1. Fundamentals of GDB

GDB, the GNU debugger, runs a program under controlled conditions. You can set breakpoints, step through code, print values, and inspect raw memory. It works with programs compiled with debug information and supports many languages, including C and C++.

For memory protection study, GDB helps you see what a process address space really looks like: where variables sit, how a stack frame is arranged, and what a faulting address was. It is a learning and diagnostic tool. This note uses only safe local programs and does not describe building exploit payloads.

### 1.1 Preparing a Program

Compile with debug information and low optimisation for clear results.

```bash
gcc -Wall -Wextra -O0 -g -o gdb_demo gdb_demo.c
```

Explanation: `-g` adds debug information, and `-O0` keeps optimisation off so source lines match machine code. Privileges: none. Expected output: an executable with symbols. Security implication: production binaries are often stripped, which limits debugging; keep separate debug information if needed.

### 1.2 Starting GDB

```bash
gdb -q ./gdb_demo
```

Purpose: start GDB quietly without the banner. Expected output: a `(gdb)` prompt. Common errors: "No such file" if the path is wrong. Security implication: GDB can attach to processes only with suitable permissions; inspecting other users' processes requires privileges.

## 2. Technical Internals: Core Commands

### 2.1 A Sample Program

```c
#include <stdio.h>
#include <stdlib.h>

int global = 10;

int add(int a, int b) {
    int local = a + b;
    return local;
}

int main(void) {
    int x = 3;
    int y = 4;
    int *heap = malloc(sizeof(int));
    if (heap == NULL) {
        return 1;
    }
    *heap = add(x, y);
    printf("result: %d\n", *heap);
    free(heap);
    return 0;
}
```

### 2.2 Inspection Flow Diagram

The following diagram shows how a debugger session supports memory analysis. Each step uses a command explained below.

```mermaid
flowchart TD
    A["Compile with debug information"] --> B["Set a breakpoint or watchpoint"]
    B --> C["Run the program under GDB"]
    C --> D["Stop at the chosen point"]
    D --> E["Print variables and frame information"]
    D --> F["Examine raw memory with x"]
    E --> G["Compare addresses with proc maps"]
    F --> G
    G --> H["Explain the observation"]
    D --> I["On a fault inspect the backtrace"]
    I --> H
```

This diagram shows that a debugger supplies two kinds of evidence: source-level values and raw memory bytes. Comparing both with the process maps connects the program view to the operating system view; see [[proc-Memory-Inspection]].

### 2.3 Essential Commands

| Command | Purpose |
|---|---|
| `break main` | Set a breakpoint at the start of `main` |
| `run` | Start the program |
| `next` | Execute the next line, stepping over calls |
| `step` | Execute the next line, stepping into calls |
| `print x` | Show the value of variable `x` |
| `info frame` | Show current frame details |
| `backtrace` | Show the call stack |
| `x/16gx $rsp` | Examine sixteen 8-byte words at the stack pointer |
| `continue` | Resume execution |
| `quit` | Exit GDB |

### 2.3 A Guided Session

```bash
gdb -q -batch -ex 'break main' -ex run -ex 'print x' -ex 'print &x' -ex 'backtrace' ./gdb_demo
```

Purpose: run a scripted GDB session without interactive input. `-batch` runs commands and exits. Each `-ex` supplies one command. Expected output: breakpoint information, the value of `x`, its address, and a backtrace. Common errors: a variable must be in scope at the breakpoint. Security implication: this is a safe way to learn how addresses appear.

### 2.4 Examining Memory

The `x` command prints memory. Its syntax is `x/<count><format><size> <address>`.

```text
x/16gx $rsp
```

- `16` is the number of units.
- `g` means giant, an 8-byte unit.
- `x` means hexadecimal format.
- `$rsp` is the stack pointer register on x86-64.

Expected output: sixteen hexadecimal words with addresses. Security implication: this shows stack contents, including possible return addresses. Use it to understand layout, not to build attacks.

### 2.5 Breakpoint on a Function

```text
break add
run
info args
```

Purpose: stop inside `add` and display its arguments. Expected output: values of `a` and `b`. Security implication: helps connect source variables to memory locations.

## 3. Security Analysis: Using GDB on Faults

### 3.1 Investigating a Segmentation Fault

If a program crashes, GDB stops at the faulting instruction.

```bash
gcc -Wall -Wextra -O0 -g -o gdb_fault gdb_fault.c
gdb -q -batch -ex run -ex 'backtrace' -ex 'info frame' ./gdb_fault
```

Purpose: see where the fault occurred. Expected output: a backtrace naming the function and line, and frame details. Security implication: a fault at a write instruction with a corrupted address indicates memory corruption.

### 3.2 Core Dumps

A core dump is a file that records a crashed process's memory and registers.

```bash
ulimit -c unlimited
./program
```

Purpose: allow core dumps. Security implication: core dumps may contain secrets, so store them securely and restrict access. On many systems the core pattern is controlled by `/proc/sys/kernel/core_pattern`.

```bash
cat /proc/sys/kernel/core_pattern
```

Expected output: a path or pipeline command. Security implication: a core dump sent to an external handler may leave the machine.

### 3.3 Watching Memory Changes

```text
watch global
continue
```

Purpose: stop when the value of `global` changes. Expected output: old and new values. Security implication: a useful technique for finding unexpected writes that cause corruption.

### 3.4 Limitations

- GDB changes timing, so it can hide race conditions.
- Optimised code may not map cleanly to source lines.
- GDB itself is a powerful tool; restrict its use to authorised systems.

## 4. Practical Implementation: Verification

### 4.1 Confirm Build Has Symbols

```bash
file ./gdb_demo
```

Expected output: a line containing `not stripped` and debug information. Security implication: stripped binaries require separate symbol files for useful debugging.

### 4.2 Check a Clean Run

```bash
gdb -q -batch -ex run ./gdb_demo
```

Expected output: the program output and normal exit. Security implication: no faults means no crash to analyse.

### 4.3 Inspect a Variable's Address

```bash
gdb -q -batch -ex 'break main' -ex run -ex 'print/x &x' ./gdb_demo
```

Expected output: a hexadecimal address. Security implication: comparing this with `/proc/<pid>/maps` connects a variable to its segment; see [[proc-Memory-Inspection]].

### 4.4 Compare with ASan Report

Run the same faulty program under ASan and GDB. ASan identifies the bug; GDB shows the state. Together they give both diagnosis and context.

## 5. Advanced Topics

### 5.1 Remote Debugging

GDB can connect to a remote target through `gdbserver`. This is useful for embedded systems. Security implication: the debug protocol is not encrypted by default, so use it only on trusted networks.

### 5.2 Python Scripting

GDB supports Python scripting for automated analysis. Scripts can walk data structures and print summaries. Security implication: useful for large investigations, but scripts run with debugger privileges.

### 5.3 Debugging Hardened Binaries

Stack protector and relocation hardening do not prevent debugging, but they can change failure behaviour. A canary abort produces a different backtrace from an ordinary crash.

### 5.4 Kernel Debugging

Kernel debugging uses specialised tools such as KGDB or crash dumps with the `crash` utility. It requires a separate kernel build and is beyond basic user-space debugging.

### 5.5 Research Direction

Researchers use debuggers and tracers to study real exploits and to validate sanitizer reports. This is part of empirical security research; see [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Purpose
GDB is best understood as one layer in a larger defence system. It stops a program at chosen points so you can inspect variables, memory, and the state at a crash. The idea exists because software written in languages such as C and C++ operates close to the hardware, where a small mistake can change the behaviour of a process without any visible warning. Protections such as this one turn a silent failure into a detectable one, or make an attack that depends on precise knowledge unreliable. They do not replace correct code, and they do not remove the underlying bug.

The practical importance of GDB becomes clear when you consider scale. A single desktop program may have a bug that never matters. The same bug in a network service, a browser, or an operating system component can be reached by untrusted input from many users. At that point, a protection that raises the cost of exploitation protects a large number of people. This is why operating system vendors invest in mechanisms that many application developers never think about.

### Mechanism in Detail
GDB controls a program through breakpoints, watchpoints, and signals. A breakpoint stops execution at a source line or function address. At that point you can print variables, examine raw memory with the `x` command, and walk the call stack with `backtrace`. A watchpoint stops when a memory location changes, which helps find unexpected writes. When a program faults, GDB stops at the faulting instruction and reports the signal, giving you the address and the frame that caused the failure.

For memory work, the debugger connects source-level variables to the address-space layout. Printing the address of a local variable and then finding which mapping in `/proc/<pid>/maps` contains it shows the stack region directly; see [[proc-Memory-Inspection]]. Examining words at the stack pointer reveals frames and return addresses. This is a learning technique for understanding layout. It must not be used to construct exploit payloads. Debugging changes timing, so race conditions may disappear under GDB. High optimisation also breaks the clean mapping between source lines and machine code, which is why a debug build with `-O0 -g` is used for teaching.

The mechanism depends on cooperation between several layers. Hardware provides the primitive, such as a permission bit or a dedicated instruction. The operating system configures that primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. An application developer chooses build options that activate the feature. If any layer is missing, the protection is absent even though the source code appears correct. This dependence explains why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]].

### Worked Example
The following local demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O0 -g -o gdb_demo gdb_demo.c && gdb -q -batch -ex 'break main' -ex run -ex 'print/x &x' -ex backtrace ./gdb_demo
```

`-g` adds debug information and `-O0` keeps the source mapping simple. In GDB, `break main` sets a breakpoint, `run` starts the program, `print/x &x` shows the address of a variable in hexadecimal, and `backtrace` lists active frames. The `-batch` form runs without interaction, which is useful in scripts. Expected output includes the breakpoint, the address, and the call stack.

Expected output varies with the platform, so treat a sample as illustrative rather than guaranteed. If the result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report.

### Common Mistakes and Troubleshooting
- Debugging a stripped binary with no symbols, which removes line information.
- Using an optimised build and misreading the source-to-code mapping.
- Storing core dumps without access controls when they may contain secrets.
- Attaching to processes on systems where you lack authorisation.

Each of these mistakes has the same root pattern: assuming that a protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap.

### Scenario: Investigating an Unexpected Result
A program crashes with a segmentation fault. Build it with `-O0 -g`, load it in GDB, and run. At the stop, use `backtrace` to see the call chain and `info frame` to inspect the current frame. Use `x/16gx $rsp` to view stack words and identify the return address. If the faulting address lies near the stack, compare it with the guard boundary in `/proc`; see [[Guard-Pages]]. If it lies in a library, consider a corrupted function pointer and check control-flow protections; see [[CFI]].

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
See [[proc-Memory-Inspection]], [[Stack-Corruption]], [[Memory-Disclosure]], and [[Valgrind]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together.


### Historical Context and Evolution
Debugger-based memory inspection did not appear all at once. Early systems gave programs direct access to physical memory with little or no protection, so a single mistake could corrupt the operating system itself. The move to virtual memory created a place where permission checks could be applied, and hardware vendors added bits and instructions specifically for security. Compilers then learned to insert checks automatically, so protections could be applied without rewriting every program. Understanding this order helps explain why modern systems need cooperation across so many layers: each generation added a mechanism on top of the assumptions of the previous one.

### Review Questions
1. What problem does Debugger-based memory inspection solve, and which attack step does it block?
2. Which layers must cooperate for it to work, and what happens if one is missing?
3. How would you verify that it is active on a system you are authorised to inspect?
4. What class of attack remains possible even when it is enabled?
5. Which bug classes are prevented rather than merely detected?
6. How does it interact with address randomisation and no-execute protection?
7. What would you record in a lab report to make the result reproducible?
8. Where would you look first if a test showed the protection was absent?

Answering these questions from memory is a useful self-test. If an answer is unclear, return to the relevant section of this note and to the related notes listed above. The goal is not to memorise names but to explain the mechanism, its scope, and its limits to another person.

## Summary

GDB lets you stop a program, inspect variables and memory, and analyse crashes. Compile with `-g` and `-O0` for clear results, and use commands such as `break`, `run`, `print`, `backtrace`, and `x`. It helps connect source variables to addresses and segments. Use it on authorised local programs and handle core dumps carefully because they may contain secrets. The next note covers `/proc` memory inspection.

## References

- [GDB documentation](https://www.gnu.org/software/gdb/documentation/) — GNU Project. Accessed 2026-11-25.
- [GCC documentation: Debugging Options](https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html) — GNU Project. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [man7.org: core(5)](https://man7.org/linux/man-pages/man5/core.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Clang documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
