---
title: Memory Disclosure
aliases:
  - Information Disclosure from Memory
  - Pointer Leak
tags:
  - operating-system-security
  - memory-protection
  - vulnerability
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Memory Disclosure

> [!info]+ Key idea
>
> Memory disclosure is the unintended exposure of data from a process's memory. Leaked addresses or secrets can defeat randomisation and turn a limited bug into a serious attack.

## 1. Fundamentals of Memory Disclosure

Memory disclosure happens when a program reveals memory contents it should keep private. Common sources include uninitialised buffers, out-of-bounds reads, format string bugs, and error messages that print pointers. The exposed data may be ordinary application data, cryptographic keys, or addresses of code and libraries.

Address disclosure is especially important. Address space layout randomisation hides where code and libraries live; see [[ASLR-OS]]. If a bug reveals one valid address, an attacker can compute other addresses from the fixed offsets inside a binary. This defeats randomisation for that process.

> [!note]+
>
> This note explains disclosure as a bug class and how to observe it safely. It does not provide instructions for using leaked data in an attack.

### 1.1 What Can Leak

- Stack values including return addresses and canaries.
- Heap contents from freed or neighbouring allocations.
- Pointers to libraries, the stack, or the heap.
- Secrets such as keys, tokens, or passwords held in memory.
- Kernel addresses from kernel memory disclosure bugs.

### 1.2 Common Causes

- Out-of-bounds reads; see [[Out-of-Bounds-Access]].
- Format string vulnerabilities; see [[Format-String-Vulnerability]].
- Use-after-free reads; see [[Use-After-Free]].
- Uninitialised memory returned to a user.
- Debug output or log messages that include pointers.
- Core dumps and crash reports shared without restriction.

## 2. Technical Internals: How Leaks Happen

### 2.1 Uninitialised Memory

If a program allocates a buffer and sends it to a user without filling it, the old contents are exposed. The allocator does not clear memory by default for performance. This is a classic source of disclosure.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    char *buffer = malloc(32);
    if (buffer == NULL) {
        return 1;
    }
    strncpy(buffer, "short", 32);
    fwrite(buffer, 1, 32, stdout);
    free(buffer);
    return 0;
}
```

This local educational demo writes 32 bytes even though the string is short. The remaining bytes may contain old data. Compile with a sanitizer to detect uninitialised reads.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -o leak_demo leak_demo.c
./leak_demo | head -c 64 | od -An -tx1
```

Purpose: show that bytes beyond the string may be present. Expected output: hexadecimal bytes including the string characters and possibly other values. Security implication: sending such a buffer over a network would disclose those bytes. Do not add exploit content.

### 2.2 The Disclosure Path

```mermaid
flowchart TD
    A["Bug reads memory outside intended data"] --> B["Extra bytes placed in output"]
    B --> C["Attacker observes output"]
    C --> D["Data reveal case: secrets exposed"]
    C --> E["Address reveal case: layout computed"]
    E --> F["Randomisation weakened"]
```

The diagram shows that disclosure is only complete when the data reaches an observer. Logs, network replies, and files are all output channels.

### 2.3 Safe Alternative

Initialise the buffer and write only the intended length.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    const char *text = "short";
    size_t length = strlen(text);
    char *buffer = calloc(length + 1, 1);
    if (buffer == NULL) {
        return 1;
    }
    memcpy(buffer, text, length);
    fwrite(buffer, 1, length, stdout);
    free(buffer);
    return 0;
}
```

Compile with protections.

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o leak_safe leak_safe.c
```

Expected output: only the five bytes of `short`. Security implication: no extra bytes are exposed.

### 2.4 Detection Tools

- AddressSanitizer detects out-of-bounds reads; see [[AddressSanitizer]].
- MemorySanitizer from Clang detects use of uninitialised values.
- Valgrind Memcheck tracks uninitialised memory; see [[Valgrind]].
- Code review of output paths finds accidental exposure.

## 3. Security Analysis

### 3.1 Root Cause

The root cause is a mismatch between what a program intends to reveal and what it actually reveals. Bugs that read too much data or fail to initialise memory create the gap.

### 3.2 Impact

- Loss of confidentiality for secrets.
- Defeat of address randomisation.
- Pixel or byte leaks in graphics and network protocols.
- Kernel pointer leaks that weaken [[KASLR]].

### 3.3 Defences

- Initialise buffers before output.
- Bound all reads to intended lengths.
- Remove pointers from logs and error messages visible to users.
- Restrict core dumps and crash reports.
- Use pointer restriction settings such as `kptr_restrict`.
- Use memory-safe languages for parsing code.

### 3.4 Relationship to Other Defences

Disclosure is a force multiplier. It defeats randomisation, can reveal canaries, and supplies addresses for code reuse; see [[ROP-Concepts]]. Preventing leaks is therefore part of making all other defences work.

## 4. Practical Implementation: Verification

### 4.1 Check Kernel Pointer Exposure

```bash
cat /proc/sys/kernel/kptr_restrict
cat /proc/kallsyms | head -n 3
```

Expected output: a restriction value of 1 or 2 and zeroed addresses in the symbol file for unprivileged users. Security implication: this is a standard defence against kernel address disclosure.

### 4.2 Detect Uninitialised Reads with Valgrind

```bash
gcc -Wall -Wextra -O0 -g -o leak_vg leak_demo.c
valgrind --tool=memcheck ./leak_vg > /dev/null
```

Purpose: see whether Valgrind reports uninitialised bytes used in output. Expected output: conditional jump or write warnings depending on the path. Security implication: Valgrind is useful when sanitizer builds are unavailable.

### 4.3 Verify the Safe Output Length

```bash
./leak_safe | wc -c
```

Expected output: 5. Security implication: only intended bytes are written. This is a simple verification step for output discipline.

### 4.4 Harden the Build

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o app app.c
```

Purpose: apply standard hardening. Security implication: these flags reduce impact but do not replace careful output handling.

## 5. Advanced Topics

### 5.1 Side Channels as Disclosure

Timing, cache behaviour, and power consumption can reveal information without reading memory directly. These are side channels, discussed in [[Memory-Protection-Limitations]]. They are harder to fix than ordinary disclosure bugs.

### 5.2 Kernel Memory Disclosure

A kernel bug that copies uninitialised kernel memory to user space can reveal kernel pointers and bypass KASLR. Kernel developers use initialisation checks and sanitizers such as KMSAN to find these issues.

### 5.3 Disclosure in Browsers

Browsers are a rich target because they render untrusted content. A disclosure bug in a parser can reveal addresses needed for a later code-reuse stage. Vendors treat even small leaks as serious.

### 5.4 Secret Management

Secrets in memory can be protected with guarded buffers, memory protection keys, and erasure after use. These measures reduce the impact of disclosure but do not eliminate bugs that read too much.

### 5.5 Research Directions

Research includes automatic detection of output paths that expose too much data and hardware support for secret memory regions. See [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Importance
Memory disclosure is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It exposes data a program meant to keep private, including secrets and addresses. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Memory disclosure, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
Disclosure comes from out-of-bounds reads, format string bugs, use-after-free reads, uninitialised buffers, and debug output that prints pointers. The extra bytes reach an observer through output, logs, network replies, or files. Address disclosure defeats randomisation because relative offsets inside a binary are fixed; see [[ASLR-OS]].

The root cause is a mismatch between what a program intends to reveal and what it actually reveals. Defences include initialising buffers, bounding reads, removing pointers from user-visible logs, restricting core dumps, and using kernel pointer restriction. Disclosure is a force multiplier because it supplies the addresses that code-reuse attacks need; see [[ROP-Concepts]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address,undefined -o leak_demo leak_demo.c && ./leak_demo
```

Build a local demo that writes fewer bytes than it outputs and run it under sanitizers. Use MemorySanitizer from Clang when available to find uninitialised reads. Check kernel pointer exposure with `cat /proc/sys/kernel/kptr_restrict` and a read of `/proc/kallsyms`.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Assuming a read bug is harmless because it does not crash.
- Leaving pointers in error messages visible to users.
- Sharing core dumps without access controls.
- Treating zeroed symbols as a kernel bug rather than a protection.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A network reply contains bytes that were never part of the intended response. Replay under ASan and MemorySanitizer to find the source. If the output included a pointer, check whether randomisation for that process is now defeated and review all paths that expose addresses; see [[Memory-Protection-Comparison]].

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
1. What problem does Memory disclosure solve, and which step of an attack does it block?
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
See [[Out-of-Bounds-Access]], [[Format-String-Vulnerability]], [[ASLR-OS]], and [[ROP-Concepts]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

Memory disclosure exposes data a program meant to keep private, including secrets and addresses. Common causes are out-of-bounds reads, format strings, use-after-free, and uninitialised buffers. Address leaks defeat randomisation and help code-reuse attacks. Defences include initialising buffers, bounding reads, hiding pointers, and using sanitizers. You can observe the concept with a small local C demo and check kernel pointer settings. The next note examines the root causes behind all these bug classes.

## References

- [Clang documentation: MemorySanitizer](https://clang.llvm.org/docs/MemorySanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [Clang documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [Valgrind documentation: Memcheck](https://valgrind.org/docs/manual/mc-manual.html) — Valgrind Developers. Accessed 2026-11-25.
- [Linux kernel documentation: sysctl kernel settings](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/kernel.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [man7.org: malloc(3)](https://man7.org/linux/man-pages/man3/malloc.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
