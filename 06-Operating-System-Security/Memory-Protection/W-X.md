---
title: Write-Xor-Execute
aliases:
  - W^X
  - W-X
  - Write XOR Execute
tags:
  - operating-system-security
  - memory-protection
  - policy
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Write-Xor-Execute

> [!info]+ Key idea
>
> Write-xor-execute is a policy that forbids a memory page from being writable and executable at the same time. It removes the direct path from writing attacker-controlled data to running it as code.

## 1. Fundamentals of Write-Xor-Execute

Write-xor-execute, often written as W^X or W-X, is a security rule: a page may be writable or executable, but not both. The name comes from the logical XOR operation, which is true only when the two inputs differ. In memory protection it expresses a ban on the combination.

The rule is implemented with page permissions. A code page is mapped read and execute, but not write. A data page is mapped read and write, but not execute. The no-execute bit described in [[NX-Bit]] provides the hardware support, and the operating system or runtime applies the policy when creating mappings.

Why does the rule matter? Most memory corruption attacks involve two steps. First the attacker writes malicious bytes into memory. Then the attacker makes the processor execute those bytes. If no page is both writable and executable, step two cannot happen on the written page. The attacker must instead reuse existing code, which is harder and is addressed by other defences.

> [!note]+
>
> W^X is a policy, not a single feature. The hardware provides the bits; the compiler, linker, operating system, and runtime decide how to use them.

### 1.1 The Four Permission Combinations

| Permissions | Allowed under W^X | Typical use |
|---|---|---|
| Read only | Yes | Constants and read-only data |
| Read and write | Yes | Stack, heap, mutable data |
| Read and execute | Yes | Program code and libraries |
| Write and execute | No | Would allow self-modifying code, blocked |

The forbidden combination is the one attackers want. A page that can be written and executed is a ready-made place for injected code.

### 1.2 Historical Background

Early systems often mapped everything with all permissions. As buffer overflows became a common attack, operating systems introduced no-execute protection. The OpenBSD project promoted W^X as a clear policy and enforced it across the system. Other operating systems adopted similar rules, sometimes with exceptions for compatibility.

## 2. Technical Internals: Enforcing the Policy

### 2.1 Where the Policy Is Applied

W^X is applied at several points:

- When the loader maps program segments from an executable file.
- When a program calls `mmap` to create a new mapping.
- When a program calls `mprotect` to change permissions.
- When a just-in-time compiler switches a buffer from writable to executable.
- In the kernel when mapping module or driver memory.

At each point, the system should reject a request that would create a writable executable page, unless an explicit exception applies.

### 2.2 The Policy Diagram

```mermaid
flowchart TD
    A["Program requests memory mapping"] --> B["Requested permissions checked"]
    B --> C["Writable and executable together"]
    C --> D["Policy denies or logs request"]
    B --> E["Writable only"]
    E --> F["Mapping allowed as data"]
    B --> G["Executable only"]
    G --> H["Mapping allowed as code"]
    B --> I["Read only"]
    I --> J["Mapping allowed as constant data"]
```

This diagram shows that the combination is the deciding factor. A mapping that asks for both write and execute is denied or flagged, while the other combinations are allowed.

### 2.3 Linux Enforcement

Linux does not enforce W^X with a single switch. Several mechanisms contribute:

- The no-execute bit marks data pages non-executable.
- The ELF loader maps code read-execute and data read-write.
- The `mmap` and `mprotect` system calls set permissions from the program's request.
- Security modules can add policy checks.
- The kernel refuses some executable stack requests and warns about them.

Hardened distributions check binaries for executable stacks and for writable executable segments. A program that asks for both may be broken or malicious.

### 2.4 Windows Enforcement

Windows provides data execution prevention at the hardware level and marks code and data regions accordingly; see [[DEP-Windows]]. Windows also requires signed drivers on 64-bit systems, which limits the ability to load new kernel code. Exploit Protection settings add further controls on dynamic code generation.

### 2.5 Just-in-Time Compilation

Just-in-time compilers are the main legitimate exception. A browser engine writes machine code into a buffer, then wants to run it. A safe implementation uses two mappings of the same physical memory: one writable and non-executable, one executable and read-only. The runtime writes through the first mapping, then switches to the second. This respects W^X because no single virtual page has both permissions at the same time.

Some platforms provide a system call to change a region from writable to executable atomically. Using such an API is safer than leaving a page permanently writable and executable.

## 3. Security Analysis

### 3.1 What W^X Stops

- Stack and heap shellcode injection.
- Writing a payload into a data page and jumping to it.
- Many file format exploits that embed code in data.

### 3.2 What W^X Does Not Stop

- Return-oriented programming, which reuses existing executable pages. See [[ROP-Concepts]].
- Calls into existing library functions.
- Data-only attacks.
- Attacks that abuse a just-in-time compiler's legitimate executable memory.

### 3.3 Impact of Violations

A writable executable page is a strong indicator of risk. It may be a legacy program that needs fixing, or a live attempt to create a code injection site. Security tools can log such mappings. In a hardened environment, a program that requires them should be reviewed.

### 3.4 Detection

On Linux, scan `/proc/<pid>/maps` for mappings with permissions `rwxp`. On Windows, use Process Explorer or event logs to see dynamic code generation. This is a routine hardening check.

## 4. Practical Implementation: Checking the Policy

### 4.1 Find Writable Executable Mappings

```bash
grep -i 'rwxp' /proc/self/maps
```

Purpose: look for mappings that are both writable and executable in the current process. Expected output: normally no lines. Common errors: the pattern must match the exact permission string used by the kernel. Security implication: any match deserves investigation, though some runtimes create transient mappings.

### 4.2 Check an Executable's Segments

```bash
readelf -l /bin/ls | grep -E 'LOAD|GNU_STACK'
```

Purpose: inspect program header flags. Expected output: LOAD lines with `R E` flags for code and `RW` for data, and a GNU_STACK line with `RW` but not `RWE`. Security implication: an `RWE` stack or a writable executable LOAD segment violates W^X.

### 4.3 A Safe C Demo of a Denied Mapping

This program asks for a writable executable anonymous mapping. On a hardened system the kernel may still allow it, because Linux does not universally block the request. The demo prints the result instead of assuming.

```c
#include <stdio.h>
#include <sys/mman.h>

int main(void) {
    void *region = mmap(NULL, 4096, PROT_READ | PROT_WRITE | PROT_EXEC,
                        MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (region == MAP_FAILED) {
        perror("mmap denied writable executable mapping");
        return 1;
    }
    printf("mapping created at %p with write and execute permissions\n", region);
    munmap(region, 4096);
    return 0;
}
```

Compile and run.

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o wx_demo wx_demo.c
./wx_demo
```

Purpose: observe whether the environment permits a writable executable mapping. Expected output: either the success message or a denial from `perror`. Common errors: none. Security implication: the result depends on kernel policy and security modules. Do not write code to the mapping; the demo only asks for permissions and then releases them.

### 4.4 Harden a Program Link

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,noexecstack -Wl,-z,relro,-z,now -o safe_program safe_program.c
```

Purpose: build a program with a non-executable stack and hardened relocations. `-Wl,-z,noexecstack` marks the stack non-executable. `-Wl,-z,relro,-z,now` makes relocation tables read-only at start-up. Expected output: a binary with no `RWE` GNU_STACK flag. Security implication: these flags are standard hardening; see [[Secure-C-Compilation]].

## 5. Advanced Topics

### 5.1 W^X on ARM

ARM64 uses execute-never bits in translation table entries. User execute-never and privileged execute-never fields let the kernel mark pages non-executable for user mode, supervisor mode, or both. The ARM architecture manual defines these fields. W^X is implemented by setting the appropriate execute-never bit on writable pages.

### 5.2 W^X in Virtual Machines

A hypervisor can enforce W^X on guest memory using nested page tables. Even if the guest marks a page writable and executable, the host can clear the execute permission. This provides a layer below a compromised guest kernel.

### 5.3 Self-Modifying Code and Legacy Software

Some old programs generate or patch their own code. W^X breaks them. Workarounds include explicit permission changes around the write, or running the program in a compatibility mode. Hardened environments prefer fixing or replacing such software.

### 5.4 W^X and Control-Flow Integrity

W^X stops new code, while control-flow integrity restricts where existing code may jump; see [[CFI]]. Together they cover injection and reuse. Shadow stacks add protection for return addresses; see [[Shadow-Stacks]].

### 5.5 Research and Debate

Researchers debate how strictly W^X should be enforced because of just-in-time compilers and dynamic instrumentation. Some systems allow temporary exceptions with auditing. Others enforce the rule absolutely and require runtimes to adapt. See [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Importance
Write-xor-execute is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It forbids a page from being writable and executable at the same time. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Write-xor-execute, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
The policy is implemented with page permissions. Code is mapped read-execute and data is mapped read-write but not executable. The MMU enforces the rule using the no-execute bit. Loaders, system calls, and runtimes should reject or log a request that creates a writable executable page.

W^X blocks the direct path from writing attacker data to running it. It does not stop code reuse, which executes existing pages; see [[ROP-Concepts]]. Just-in-time compilers are the main legitimate exception and use dual mappings or permission switching to respect the policy. ARM implements the rule with execute-never bits; see [[ARM-Pointer-Authentication]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
grep -i 'rwxp' /proc/self/maps && readelf -l /bin/ls | grep -E 'LOAD|GNU_STACK'
```

Look for writable executable mappings and check that program headers show read-execute code and read-write data with a non-executable stack. Any `rwxp` mapping should be explained by the process role.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Confusing the policy with a single hardware bit.
- Assuming Linux blocks every writable executable mapping request.
- Ignoring just-in-time compilers when auditing.
- Treating an `RWE` GNU_STACK flag as harmless.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
An audit finds a writable executable anonymous mapping in a browser-like process. Check whether the process generates code and whether the mapping is transient. If it is expected, document it. If not, capture the finding with timestamps and investigate with a lab reproduction; see [[Memory-Mapping-Inspection]].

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
1. What problem does Write-xor-execute solve, and which step of an attack does it block?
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
See [[NX-Bit]], [[DEP-Windows]], [[ROP-Concepts]], and [[Intel-CET]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

Write-xor-execute forbids a page from being both writable and executable. It is implemented with page permissions and enforced by loaders, system calls, and runtime policies. It blocks code injection but not code reuse, so it works with no-execute protection, randomisation, and control-flow integrity. You can check it with `/proc/self/maps`, `readelf`, a permission-request C demo, and hardening link flags. The next note covers control-flow integrity, which restricts indirect control transfers.

## References

- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [man7.org: mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [GCC documentation: Link Options](https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html) — GNU Project. Accessed 2026-11-25.
- [Microsoft Learn: Data Execution Prevention](https://learn.microsoft.com/en-us/windows/win32/memory/data-execution-prevention) — Microsoft. Accessed 2026-11-25.
- [ARM Architecture Reference Manual, ARMv8-A](https://developer.arm.com/documentation/ddi0487/latest) — Arm Limited. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
