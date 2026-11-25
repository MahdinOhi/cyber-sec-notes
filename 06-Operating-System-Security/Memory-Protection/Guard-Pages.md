---
title: Guard Pages
aliases:
  - Guard Page
  - Protection Page
tags:
  - operating-system-security
  - memory-protection
  - detection
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Guard Pages

> [!info]+ Key idea
>
> A guard page is a page of memory with no access permission placed next to a stack or allocation. Any read or write that crosses the boundary hits the guard page and causes a fault, turning silent memory corruption into a detectable event.

## 1. Fundamentals of Guard Pages

A guard page is a deliberately inaccessible page. It is mapped in the address space but has neither read nor write nor execute permission. The operating system places it at the edge of a region that should not be crossed. If a program tries to touch it, the MMU raises a fault and the process usually terminates.

Guard pages are a detection mechanism, not a prevention mechanism. They do not stop a buffer overflow from happening. They make sure that an overflow which runs far enough to leave its region is caught immediately, rather than quietly corrupting neighbouring data.

The most common placement is at the low end of the stack. The stack grows downward toward lower addresses. A guard page below the stack means that a stack that grows too far, due to deep recursion or large local arrays, hits the guard page and faults. This is called stack overflow detection.

### 1.1 Why a Whole Page

Permissions in a page table apply to a whole page, usually 4096 bytes. The smallest region the MMU can protect is therefore one page. You cannot mark half a page as a guard. This is why guard regions are page-sized and why large pages make guard protection coarser.

> [!note]+
>
> A guard page is different from a canary. A canary detects an overflow inside a stack frame before a return. A guard page detects growth past the boundary of an entire stack or mapped region. They operate at different scales; see [[Stack-Canaries]].

### 1.2 Where Guard Pages Are Used

- Stack boundaries: to detect stack exhaustion.
- Thread stacks: to detect one thread's stack overflowing into another.
- Allocator regions: some allocators place guard pages around large allocations to catch overflows and underflows.
- Sandboxes: to create hard borders between trusted and untrusted regions.
- Kernel stacks: to catch kernel stack overflows.

## 2. Technical Internals: How Guards Are Created

### 2.1 Creating a Guard with mmap

A program can create a guard using the `mmap` system call with no access permission. The following pattern allocates two pages and makes the first one a guard.

```c
#include <stdio.h>
#include <sys/mman.h>

int main(void) {
    size_t page = 4096;
    char *region = mmap(NULL, page * 2, PROT_NONE,
                        MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (region == MAP_FAILED) {
        perror("mmap");
        return 1;
    }
    char *usable = region + page;
    if (mprotect(usable, page, PROT_READ | PROT_WRITE) != 0) {
        perror("mprotect");
        return 1;
    }
    printf("guard at %p, usable at %p\n", (void *)region, (void *)usable);
    usable[0] = 1;
    printf("write to usable page succeeded\n");
    munmap(region, page * 2);
    return 0;
}
```

Compile and run.

```bash
gcc -Wall -Wextra -O0 -o guard_demo guard_demo.c
./guard_demo
```

Purpose: show how a guard page is set up. `PROT_NONE` creates an inaccessible page. `mprotect` changes the second page to read-write. Expected output: the two addresses and the success message. Common errors: `mprotect` fails if the address is not page aligned; here the offset is exactly one page. Security implication: the demo is a safe local example of building a guarded region.

Compile safely:

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o guard_demo guard_demo.c
```

### 2.2 The Protection Diagram

```mermaid
flowchart TD
    A["Allocated region of two pages"] --> B["First page mapped PROT_NONE guard"]
    B --> C["Second page mapped read and write"]
    C --> D["Program writes inside second page"]
    D --> E["Access succeeds"]
    C --> F["Program writes past start of second page"]
    F --> G["MMU sees guard page with no permissions"]
    G --> H["Fault raised"]
    H --> I["Process terminated or signal delivered"]
```

This diagram shows that a write inside the usable page succeeds, while a write that crosses into the guard faults. The guard has no permissions, so any access type is blocked.

### 2.3 Stacks and Guard Growth

The kernel places a guard page at the stack's low boundary. When a program uses more stack than allowed, the stack pointer reaches the guard and a fault occurs. The kernel checks whether the fault is a legitimate stack expansion request within the process stack limit. If it is, the kernel may add another page. If the limit is reached, the process receives a segmentation fault.

The `ulimit -s` command sets the stack size limit. A larger limit allows deeper recursion but uses more address space.

### 2.4 Thread Stacks

Threads have separate stacks placed within the same address space. The runtime places guard pages between them. A thread stack overflow hits the guard instead of silently corrupting another thread's stack. Some runtimes also add a small guard at the top of each thread stack.

### 2.5 Allocator Guards

Some debugging allocators surround allocations with guard pages. This catches overflows and underflows at the cost of significant memory overhead and many page faults. It is useful in testing, not in production. AddressSanitizer uses a related idea with redzones; see [[AddressSanitizer]].

## 3. Security Analysis

### 3.1 What Guard Pages Detect

- Stack exhaustion from deep recursion or large local arrays.
- Thread stack overflows that would corrupt neighbouring stacks.
- Large buffer overflows that pass completely out of their region.
- Underflows in guarded allocator regions.

### 3.2 What Guard Pages Do Not Detect

- Small overflows that stay inside the current page.
- Writes to valid neighbouring pages.
- Non-memory corruption such as logic errors.
- Attacks that stop before reaching the guard.

### 3.3 Security Value

The main value is turning silent corruption into a crash. Silent corruption is dangerous because an attacker can keep the program running while making small changes. A crash ends the attempt and produces evidence. In a monitored environment, repeated guard faults are a signal worth investigating.

### 3.4 Trade-offs

Guard pages consume address space and page table entries. Too many guards increase translation lookaside buffer pressure. Guard pages also turn what might have been a recoverable condition into a process termination. This is usually the right trade-off for security.

## 4. Practical Implementation: Observing Guard Behaviour

### 4.1 View the Stack Guard in the Map

```bash
grep '\[stack\]' /proc/self/maps
```

Purpose: show the stack mapping. The line just before the stack in the map often shows an address gap with no permissions, which is the guard region. Expected output: a line ending in `[stack]` with permissions `rw-p`. Security implication: the gap below the stack indicates an unmapped guard area.

### 4.2 Trigger a Safe Stack Overflow

This recursive program consumes stack until it hits the guard. It does no damage.

```c
#include <stdio.h>

void recurse(int depth) {
    char local[1024];
    local[0] = (char)depth;
    recurse(depth + 1);
    (void)local;
}

int main(void) {
    printf("starting recursion\n");
    recurse(1);
    return 0;
}
```

Compile and run.

```bash
gcc -Wall -Wextra -O0 -o stack_overflow_demo stack_overflow_demo.c
./stack_overflow_demo
```

Purpose: observe a stack exhaustion fault. Expected output: the starting message followed by a segmentation fault. Common errors: with high optimisation the compiler may turn recursion into a loop, so `-O0` is used. Security implication: the fault is the guard and stack limit protecting the rest of the address space. Run this only in a lab because it crashes the process.

### 4.3 Check the Stack Limit

```bash
ulimit -s
```

Purpose: show the stack size limit in kilobytes. Expected output: a number such as `8192`. Security implication: this value determines when the guard is reached.

### 4.4 Verify the Fault Type

```bash
dmesg | tail -n 5
```

Purpose: show recent kernel messages, which may include a stack guard fault report. Privileges: often requires root. Expected output: kernel lines that may mention a segmentation fault at a particular address. Common errors: permission denied on some systems. Security implication: these messages help confirm that a fault occurred at the guard boundary. This relates to [[GDB-Basics]] for deeper analysis.

## 5. Advanced Topics

### 5.1 Guard Pages and Stack Clash

Stack clash attacks try to jump over the guard page by making a large stack allocation in one step, so the stack pointer skips the guard. Modern compilers add probes that touch each page when a large stack frame is created. This closes the gap. It is a good example of a defence that requires compiler and kernel cooperation.

### 5.2 Guard Pages in the Linux Kernel

The kernel uses guard pages around kernel stacks and vmalloc allocations. A kernel stack overflow hits a guard and causes an oops rather than silent corruption. Kernel hardening work has expanded guard use over time.

### 5.3 Guards and Memory Protection Keys

Memory protection keys can create finer-grained guards than a full page, by changing permissions for a group of pages without a system call. However, a key still applies to whole pages, so the granularity is similar. The advantage is speed of switching; see [[Page-Tables]].

### 5.4 Guard Pages in Managed Runtimes

Java and Go runtimes place guard pages at goroutine or thread stack boundaries. Go grows stacks dynamically by copying them, but still uses guards at limits. This shows the technique is general, not limited to C.

### 5.5 Research Directions

Researchers study guard placement to catch more overflows with fewer pages. Randomised guard sizes and hidden guards make bypass harder. These designs are covered in [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Importance
Guard pages is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. They place an inaccessible page at a region boundary so crossing it faults immediately. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Guard pages, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
A guard page is mapped with no permissions. The MMU blocks any read, write, or execute attempt on it. The kernel places a guard at the low end of the stack, and runtimes place guards between thread stacks. A program can create a guard with `mmap` using `PROT_NONE` and then make a neighbouring page accessible with `mprotect`.

A guard detects growth past a boundary but does not stop an overflow inside the current page. Permissions apply to whole pages, so a 4096-byte page is the smallest guard. Guard pages turn silent corruption into a crash, which is valuable for detection and monitoring; see [[Memory-Corruption-Detection]]. Stack clash attacks try to jump over a guard with a very large frame, which compilers address with stack probes.

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O0 -g -o guard_demo guard_demo.c && ./guard_demo
```

Build a local demo that creates a guard page and writes to the accessible neighbour. Confirm that the write succeeds. In a separate lab demo, recurse deeply until the stack guard is reached and observe the fault. Do not attempt to bypass the guard.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Expecting a guard to catch a small overflow inside the page.
- Using an address that is not page aligned with `mprotect`.
- Assuming every runtime places guards between all thread stacks.
- Running the recursion demo outside a lab because it crashes the process.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A thread crashes near a stack boundary. Check the thread stack size and the mappings around the faulting address. If the address lies in an inaccessible page adjacent to a stack, stack exhaustion is likely. Review the recursion depth or large local arrays and fix the cause; see [[Stack-Corruption]].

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
1. What problem does Guard pages solve, and which step of an attack does it block?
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
See [[Stack-Canaries]], [[Stack-Corruption]], [[Memory-Segments]], and [[Paging-and-Memory-Mapping]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

A guard page is an inaccessible page placed at the edge of a stack or allocation. A write that crosses the boundary faults, turning silent corruption into a detectable crash. Guards can be created with `mmap` and `mprotect`, are placed at stack boundaries by the kernel and runtime, and are checked by the MMU. They detect stack exhaustion and large overflows but not small ones. You can observe them with `/proc/self/maps`, a recursive C demo, `ulimit -s`, and kernel logs. The next note explains the write-xor-execute policy that underlies no-execute protection.

## References

- [man7.org: mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [man7.org: mprotect(2)](https://man7.org/linux/man-pages/man2/mprotect.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [GCC documentation: Code Gen Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html) — GNU Project. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
