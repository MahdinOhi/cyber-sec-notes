---
title: AddressSanitizer Lab
aliases:
  - ASan Lab
  - Memory Error Detection Lab
tags:
  - operating-system-security
  - memory-protection
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# AddressSanitizer Lab

> [!info]+ Key idea
>
> AddressSanitizer is a compiler instrumentation tool that detects out-of-bounds access, use-after-free, double-free, and leaks while a program runs. In this lab you compile small local programs with ASan, read its reports, and learn what redzones and shadow memory do, without writing a working exploit.

## Title and Objective

This lab is titled "Detecting memory errors with AddressSanitizer". Its objective is to make memory bugs visible at the exact line where they occur. You will build one small program with five selectable error modes, run each mode under ASan, compare the reports, and then fix one of the bugs and confirm the report disappears.

By the end of this lab you will be able to:

1. Compile a C program with `-fsanitize=address` and explain the required companion flags.
2. Recognise an ASan report for a heap overflow, a stack overflow, a use-after-free, a double-free, and a leak.
3. Explain redzones, quarantine, and shadow memory in plain language.
4. Use `ASAN_OPTIONS` to control leak detection and halt behaviour.
5. State why ASan is a development tool rather than a production defence.

The theory behind this lab is in [[AddressSanitizer]], [[Memory-Corruption-Detection]], [[Heap-Corruption]], and [[Use-After-Free]].

## Difficulty

Intermediate. The programs are short; the skill is reading the diagnostic output and mapping it back to source lines.

## Learning Outcomes

After this lab you can add ASan to a build, interpret the access type and allocation stack in a report, fix a detected bug, and explain the memory and speed overhead that makes ASan unsuitable for most production deployments. You can also distinguish a detector from a mitigation.

## Prerequisites

- An Ubuntu 24.04 LTS VM with snapshot support.
- `gcc` 13.x with the `libasan` runtime, normally included with `gcc`.
- Basic C knowledge: `malloc`, `free`, arrays, and command-line arguments.
- Completion of [[Buffer-Boundary-Error-Lab]] is recommended.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `gcc` | Compile with ASan instrumentation | `gcc --version` |
| `libasan` | Runtime library linked by `-fsanitize=address` | `gcc -print-file-name=libasan.so` |
| `ASAN_OPTIONS` | Environment variable controlling ASan behaviour | `printenv ASAN_OPTIONS` |
| `grep` | Filter report sections | `grep --version` |

No kernel changes and no root privileges are required.

## Lab Environment

> [!warning]+ Intentional bugs in an isolated VM
>
> Take a snapshot named `asan-clean` before starting. The programs contain deliberate memory errors and will abort. Run them only inside the VM with no arguments other than the documented mode names. Do not extend them into exploits. All reports shown below are illustrative examples and were not generated in the writing environment; line numbers, addresses, and build identifiers will differ on your system.

Work in `~/oslabs/asan-lab`. The lab produces one source file, one binary, and a text file of saved reports.

## Initial Configuration

Create the workspace and confirm that the ASan runtime is available:

```bash
# Purpose: prepare the lab directory and locate the ASan runtime.
mkdir -p ~/oslabs/asan-lab
cd ~/oslabs/asan-lab
gcc --version | head -n 1
gcc -print-file-name=libasan.so
ulimit -c 0
```

If `gcc -print-file-name=libasan.so` prints a path, the runtime is installed. If it prints `libasan.so`, run `sudo apt install libasan8` inside the VM.

## Safety Requirements

- Run as an ordinary user inside the VM.
- Keep `ulimit -c 0` active so aborted runs do not leave core files.
- Use only the five documented mode strings and never pass attacker-controlled data.
- Do not deploy an ASan-instrumented binary as a service; it is a diagnostic build.
- Treat every address and identifier in the sample reports as illustrative.

## Step-by-Step Procedure

1. Create `asan_demo.c` from the Commands and Scripts section.
2. Compile it with `gcc -g -O1 -fno-omit-frame-pointer -fsanitize=address -o asan_demo asan_demo.c`.
3. Run each mode once: `heap`, `stack`, `uaf`, `double`, and `leak`. Save each report with output redirection.
4. For the heap mode, identify the write size, the address, the distance from the allocated region, and the source line.
5. For the stack mode, confirm that ASan names the local variable and the function.
6. For use-after-free and double-free, find the section that shows where the memory was freed.
7. For the leak mode, confirm that a report appears only when leak detection is enabled.
8. Fix the heap bug in a copy of the source by changing `p[8]` to `p[7]` and adding a null terminator check, rebuild, and confirm no ASan report appears.
9. Rebuild the same source without `-fsanitize=address` and show that the original bug may pass silently, reinforcing that detection came from instrumentation.
10. Write a short table comparing the five report types.

## Commands and Scripts

Save this as `asan_demo.c`. Each function contains one deliberate error for teaching.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static void heap_overflow(void)
{
    char *p = malloc(8);
    if (p == NULL) {
        return;
    }
    p[8] = 'x';
    printf("byte: %c\n", p[8]);
    free(p);
}

static void stack_overflow(void)
{
    char buf[8];
    buf[8] = 'x';
    printf("byte: %c\n", buf[8]);
}

static void use_after_free(void)
{
    char *p = malloc(8);
    if (p == NULL) {
        return;
    }
    free(p);
    p[0] = 'x';
}

static void double_free(void)
{
    char *p = malloc(8);
    if (p == NULL) {
        return;
    }
    free(p);
    free(p);
}

static void leak(void)
{
    char *p = malloc(32);
    if (p == NULL) {
        return;
    }
    p[0] = 'L';
    printf("byte: %c\n", p[0]);
}

int main(int argc, char **argv)
{
    if (argc != 2) {
        fprintf(stderr, "usage: %s heap|stack|uaf|double|leak\n", argv[0]);
        return 2;
    }
    if (strcmp(argv[1], "heap") == 0) {
        heap_overflow();
    } else if (strcmp(argv[1], "stack") == 0) {
        stack_overflow();
    } else if (strcmp(argv[1], "uaf") == 0) {
        use_after_free();
    } else if (strcmp(argv[1], "double") == 0) {
        double_free();
    } else if (strcmp(argv[1], "leak") == 0) {
        leak();
    } else {
        fprintf(stderr, "unknown mode\n");
        return 2;
    }
    return 0;
}
```

Compile, run, and save reports:

```bash
# Purpose: build the instrumented binary with symbols and frame pointers.
gcc -g -O1 -fno-omit-frame-pointer -fsanitize=address -o asan_demo asan_demo.c

# Purpose: collect one report per error class.
ASAN_OPTIONS=detect_leaks=1 ./asan_demo heap   > report-heap.txt   2>&1
ASAN_OPTIONS=detect_leaks=1 ./asan_demo stack  > report-stack.txt  2>&1
ASAN_OPTIONS=detect_leaks=1 ./asan_demo uaf    > report-uaf.txt    2>&1
ASAN_OPTIONS=detect_leaks=1 ./asan_demo double > report-double.txt 2>&1
ASAN_OPTIONS=detect_leaks=1 ./asan_demo leak   > report-leak.txt   2>&1

# Purpose: show the key lines of each report.
grep -E 'ERROR: AddressSanitizer|SUMMARY: AddressSanitizer|located|freed by thread' report-*.txt

# Purpose: show that leak detection can be turned off intentionally.
ASAN_OPTIONS=detect_leaks=0 ./asan_demo leak
```

`2>&1` sends standard error into the same file because ASan writes reports to standard error.

## Expected Output

Illustrative excerpt from `report-heap.txt`:

```text
=================================================================
==21847==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x602000000018
WRITE of size 1 at 0x602000000018 thread T0
    #0 0x4014b6 in heap_overflow /home/lab/oslabs/asan-lab/asan_demo.c:11
    #1 0x4016a2 in main /home/lab/oslabs/asan-lab/asan_demo.c:52

0x602000000018 is located 0 bytes to the right of 8-byte region
[0x602000000010,0x602000000018)
allocated by thread T0 here:
    #0 0x7f2c1a38b098 in malloc
    #1 0x40149d in heap_overflow /home/lab/oslabs/asan-lab/asan_demo.c:8

SUMMARY: AddressSanitizer: heap-buffer-overflow asan_demo.c:11 in heap_overflow
==21847==ABORTING
```

Illustrative summary lines from the other reports:

```text
ERROR: AddressSanitizer: stack-buffer-overflow on address 0x7ffd0a4b1c30
WRITE of size 1 at 0x7ffd0a4b1c30 thread T0
SUMMARY: AddressSanitizer: stack-buffer-overflow asan_demo.c:19 in stack_overflow

ERROR: AddressSanitizer: heap-use-after-free on address 0x602000000010
WRITE of size 1 at 0x602000000010 thread T0
freed by thread T0 here:
SUMMARY: AddressSanitizer: heap-use-after-free asan_demo.c:29 in use_after_free

ERROR: AddressSanitizer: double-free on address 0x602000000010
freed by thread T0 here:
SUMMARY: AddressSanitizer: double-free asan_demo.c:39 in double_free

ERROR: LeakSanitizer: detected memory leaks
SUMMARY: AddressSanitizer: 32 byte(s) leaked in 1 allocation(s)
```

Addresses, process identifiers, and line numbers are examples. The stable teaching points are the error category, the access type, the source line, and the allocation or free stack.

## Technical Explanation

ASan instruments memory accesses at compile time. It reserves a shadow region that records whether each application byte is addressable. For every load or store, the generated code consults the shadow memory first. If the byte is marked invalid, ASan calls its report routine instead of performing the access.

Around each allocation, ASan inserts redzones (small padding regions marked invalid). An access just past the end of a heap block lands in a redzone and is reported immediately. For stack objects, redzones are placed between locals. For freed heap blocks, ASan puts the block in quarantine so the memory is not reused quickly; a later access is then recognised as use-after-free rather than silently reading new data.

The following diagram shows the decision path for a single memory access:

```mermaid
flowchart TD
    A["Program performs load or store"] --> B["Instrumented code reads shadow byte"]
    B --> C{"Shadow marks address valid?"}
    C -->|"yes"| D["Access proceeds normally"]
    C -->|"no"| E["ASan classifies error"]
    E --> F["Print stack trace and cause"]
    F --> G["Process aborts by default"]
```

Leak detection is a companion component called LeakSanitizer. It scans for heap allocations that are still reachable or unreachable at exit and reports them. It is controlled separately through `detect_leaks` inside `ASAN_OPTIONS`, which is why the same `leak` mode produces a report in one run and silence in the other.

## Security Analysis

ASan is a detector, not a mitigation. It finds bugs during testing and fails loudly so the bug can be fixed. It does not make a deployed program safe by itself, and an ASan build is slower and uses substantially more memory because of shadow memory and redzones. That overhead is the reason it belongs in development, continuous integration, and fuzzing rather than in most production services.

The five error classes map to real risk. Heap and stack overflows can corrupt adjacent data and control information. Use-after-free can let an attacker control the contents of a reused object. Double-free can corrupt allocator metadata. Leaks are usually availability and privacy issues rather than direct control-flow issues, but they still matter in long-running services.

ASan does not find every memory problem. It is less effective on uninitialised reads, which are the domain of MemorySanitizer, and on integer overflows that do not lead to an invalid access, which are the domain of UndefinedBehaviorSanitizer. It also depends on the code path being exercised; a bug in a rarely used branch stays hidden until a test reaches it. Combining ASan with good test coverage and fuzzing is the practical approach.

## Verification

- The instrumented binary builds without errors.
- Five report files exist and each contains the correct ASan error category.
- Each report includes a source file and line number from `asan_demo.c`.
- The heap report states the access is outside an eight-byte region.
- The use-after-free and double-free reports include a `freed by thread` section.
- The leak report appears with `detect_leaks=1` and not with `detect_leaks=0`.
- The fixed source produces no ASan report for the heap mode.
- No core files are present after the aborted runs.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `cannot find -lasan` at link time | ASan runtime not installed | Install `libasan8` inside the VM with `sudo apt install` |
| No report for a deliberate bug | Optimisation removed the access | Keep `-O1` and ensure the written value is printed |
| Report has no line numbers | `-g` was omitted | Rebuild with `-g -O1 -fno-omit-frame-pointer` |
| Leak report missing | Leak detection disabled by default or by environment | Set `ASAN_OPTIONS=detect_leaks=1` |
| Program reports a leak for a mode you expected to abort | The error path returned before allocating | Check the mode string and the `argc` guard |
| Reports hard to read in the terminal | Stack traces scroll past | Redirect to a file and use `grep` as shown |

## Cleanup

1. Delete the lab directory: `rm -rf ~/oslabs/asan-lab`.
2. Check for core files with `find ~/oslabs -name 'core*' -print` and remove any that appear.
3. Confirm no `asan_demo` process remains with `pgrep -a asan_demo`.
4. Shut down the VM and restore the `asan-clean` snapshot.

## Review Questions

1. What is stored in ASan shadow memory and why is it consulted before each access?
2. How do redzones make an off-by-one write visible?
3. Why does quarantine help detect use-after-free?
4. Why is leak detection controlled separately from access checking?
5. Give two reasons ASan is not a production mitigation.
6. Which sanitizer would you add to detect uninitialised reads, and why?

## References

- [AddressSanitizer — official documentation](https://github.com/google/sanitizers/wiki/AddressSanitizer) — Google, current. Accessed 2026-11-25.
- [AddressSanitizer flags — Clang documentation](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project, current. Accessed 2026-11-25.
- [GCC Instrumentation Options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html) — GNU Project, GCC 13.x. Accessed 2026-11-25.
- [LeakSanitizer — official documentation](https://github.com/google/sanitizers/wiki/AddressSanitizerLeakSanitizer) — Google, current. Accessed 2026-11-25.
- [CWE-416: Use After Free](https://cwe.mitre.org/data/definitions/416.html) — MITRE, current. Accessed 2026-11-25.
- [CWE-415: Double Free](https://cwe.mitre.org/data/definitions/415.html) — MITRE, current. Accessed 2026-11-25.
- [CWE-401: Missing Release of Memory after Effective Lifetime](https://cwe.mitre.org/data/definitions/401.html) — MITRE, current. Accessed 2026-11-25.
