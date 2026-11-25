---
title: Buffer Boundary Error Lab
aliases:
  - Buffer Overflow Detection Lab
  - Out of Bounds Write Exercise
tags:
  - operating-system-security
  - memory-protection
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Buffer Boundary Error Lab

> [!info]+ Key idea
>
> A buffer boundary error happens when a program writes past the end of an allocated object. In this lab you create that error on purpose in a local program, watch the compiler warn about it, watch a stack canary detect it at runtime, and then replace the unsafe code with a bounded alternative. No working exploit is built.

## Title and Objective

This lab is titled "Observing and detecting a buffer boundary error". Its objective is to show the full path from careless code to detection. You will write a function that copies input into an eight-byte array with an unbounded call, compile it with warnings and with stack protection, observe the runtime failure, and then rewrite the function so the copy cannot exceed the destination.

By the end of this lab you will be able to:

1. Define a buffer boundary error and name the C function calls that commonly cause one.
2. Explain why the compiler can warn about some unbounded copies at build time.
3. Describe how a stack canary detects an overwrite before a function returns.
4. Compare an unsafe copy with a bounded copy using `snprintf`.
5. List root causes, detection methods, and mitigations for this bug class.

The theory behind this lab is in [[Buffer-Overflow]], [[Stack-Corruption]], [[Stack-Canaries]], and [[Memory-Corruption-Root-Causes]].

## Difficulty

Intermediate. The code is short, but you must read compiler diagnostics and distinguish a detected failure from a silent corruption.

## Learning Outcomes

After this lab you can reproduce a boundary error safely in a VM, interpret a stack-smashing diagnostic, explain what a canary does and does not prevent, and write a bounded copy that preserves the intended string. You can also state why input length must be checked at the boundary where data enters the program.

## Prerequisites

- An Ubuntu 24.04 LTS VM with snapshot support.
- `gcc` 13.x with the standard C library.
- Basic C knowledge: arrays, strings, `argc` and `argv`, and the null terminator.
- Completion of [[Stack-Heap-Demo-Lab]] is recommended.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `gcc` | Compile vulnerable and safe variants with different flags | `gcc --version` |
| `readelf` | Confirm that a stack protector symbol is present | `readelf -sW ./boundary` |
| `ulimit` | Disable core files for the intentional crash | `ulimit -c 0` |
| `grep` | Filter compiler diagnostics and binary symbols | `grep --version` |

No debugger is required. If you want one for follow-up study, `gdb` is optional and is covered in [[GDB-Basics]].

## Lab Environment

> [!warning]+ Vulnerable code, isolated VM
>
> Take a snapshot named `boundary-clean` before starting. The program in this lab is intentionally unsafe so you can observe detection. Run it only inside the VM with short, harmless input strings such as `AAAA`. Do not use it outside the lab and do not extend it into an exploit. All commands and output shown are illustrative baselines prepared for the textbook and were not executed in the writing environment; verify the exact messages against your compiler version.

Work in `~/oslabs/boundary-error`. The lab produces one source file and three binaries.

## Initial Configuration

Create the workspace and confirm the toolchain:

```bash
# Purpose: prepare an isolated directory and record compiler details.
mkdir -p ~/oslabs/boundary-error
cd ~/oslabs/boundary-error
ulimit -c 0
gcc --version | head -n 1
```

## Safety Requirements

- Keep `ulimit -c 0` active so the detected failure does not create a core file.
- Use only short alphabetic strings as input. No shellcode, no address payloads, and no return-address manipulation.
- Run as an ordinary user. Do not use `sudo` for compilation or execution.
- Do not copy this program into a service, a container image, or production code.
- The objective is detection and understanding, not exploitation.

## Step-by-Step Procedure

1. Create `boundary.c` exactly as shown in the Commands and Scripts section.
2. Compile the default build with warnings enabled: `gcc -O0 -Wall -Wextra -o boundary-plain boundary.c`. Record any warning text.
3. Compile with stack protection: `gcc -O0 -fstack-protector-strong -o boundary-canary boundary.c`.
4. Run the safe path with a short string and confirm the truncated output.
5. Run the unsafe path with a string longer than eight bytes under the canary build. Record the runtime diagnostic.
6. Run the same unsafe path under the plain build. Note that the result may be a crash, a garbled string, or apparently normal output.
7. Confirm the canary symbol with `readelf -sW boundary-canary | grep stack_chk`.
8. Edit the unsafe function so it uses `snprintf` with `sizeof buf`, rebuild, and repeat the long-input test. Confirm the program no longer fails.
9. Add an explicit length check with `strlen` before any copy and explain why checking at the input boundary is better than relying on truncation alone.
10. Write a short report that lists the root cause, the detection mechanism, the impact, and the mitigation.

## Commands and Scripts

Save this as `boundary.c`. The function `copy_unsafe` contains a deliberate boundary error for teaching. The function `copy_safe` is the corrected version used in step 8.

```c
#include <stdio.h>
#include <string.h>

#define BUF_SIZE 8

static void copy_unsafe(const char *src)
{
    char buf[BUF_SIZE];
    sprintf(buf, "%s", src);
    printf("unsafe buf: %s\n", buf);
}

static void copy_safe(const char *src)
{
    char buf[BUF_SIZE];
    snprintf(buf, sizeof buf, "%s", src);
    printf("safe buf:   %s\n", buf);
}

int main(int argc, char **argv)
{
    if (argc != 3) {
        fprintf(stderr, "usage: %s safe|unsafe TEXT\n", argv[0]);
        return 2;
    }
    if (strcmp(argv[1], "safe") == 0) {
        copy_safe(argv[2]);
    } else if (strcmp(argv[1], "unsafe") == 0) {
        copy_unsafe(argv[2]);
    } else {
        fprintf(stderr, "choose safe or unsafe\n");
        return 2;
    }
    return 0;
}
```

Compile, inspect, and run:

```bash
# Purpose: build a warnings-only version and a canary-protected version.
gcc -O0 -Wall -Wextra -o boundary-plain boundary.c
gcc -O0 -fstack-protector-strong -o boundary-canary boundary.c

# Purpose: show whether the compiler spots the unbounded copy.
gcc -O2 -Wall -Wextra -Wformat-overflow=2 -c boundary.c -o /dev/null

# Purpose: confirm the canary runtime check is linked into the binary.
readelf -sW boundary-canary | grep -i stack_chk

# Purpose: exercise the safe path with a short and a long string.
./boundary-canary safe ABC
./boundary-canary safe AAAAAAAAAAAAAAAA

# Purpose: exercise the unsafe path; the long input should be detected.
./boundary-canary unsafe ABC
./boundary-canary unsafe AAAAAAAAAAAAAAAA

# Purpose: compare behaviour without the canary.
./boundary-plain unsafe AAAAAAAAAAAAAAAA
```

The third compile sends the object file to `/dev/null` because you only want the diagnostic text, not another binary.

## Expected Output

Illustrative compiler warning from the `-Wformat-overflow=2` build:

```text
boundary.c: In function 'copy_unsafe':
boundary.c:10:5: warning: 'sprintf' writing 16 bytes into a region of size 8
   10 |     sprintf(buf, "%s", src);
      |     ^~~~~~~~~~~~~~~~~~~~~~~~
```

Warnings depend on optimisation level and compiler release. At `-O0` GCC may not emit this warning, which is one reason production builds use `-O2` with warnings enabled.

Illustrative successful runs:

```text
$ ./boundary-canary safe ABC
safe buf:   ABC
$ ./boundary-canary safe AAAAAAAAAAAAAAAA
safe buf:   AAAAAAA
```

`snprintf` writes at most seven characters plus the terminating null byte, so the eight-byte array is never exceeded.

Illustrative detected failure:

```text
$ ./boundary-canary unsafe AAAAAAAAAAAAAAAA
unsafe buf: AAAAAAAAAAAAAAAA
*** stack smashing detected ***: terminated
Aborted
```

The exact wording varies by glibc release. The important part is that the process terminates because the canary value changed before the function returned.

Illustrative plain build behaviour:

```text
$ ./boundary-plain unsafe AAAAAAAAAAAAAAAA
unsafe buf: AAAAAAAAAAAAAAAA
```

A silent result is the danger. The write corrupted memory beyond `buf`, but nothing checked it, so the program continued. In a different build the same bug could crash or produce corrupted data.

## Technical Explanation

A buffer is a region of memory with a fixed length. C does not store that length with the array, so functions such as `sprintf`, `strcpy`, and `gets` cannot know when to stop. An unbounded copy writes until it meets a null byte in the source. If the source is longer than the destination, the extra bytes land in adjacent memory. This is a buffer overflow, more precisely an out-of-bounds write.

On the stack, adjacent memory often contains saved registers and the return address used by the `ret` instruction. Historically an attacker could overwrite that return address to redirect execution. The lab deliberately avoids going that far; it writes only harmless letters and relies on the canary to stop the function.

A stack canary is a random value placed between the local buffers and the saved control data. At function entry the compiler stores the canary; just before return it reads and compares it. If an overflow changed the canary, the program calls a failure routine and terminates. The canary does not fix the bug and does not stop the overwrite. It converts a possible control-flow hijack into a controlled abort.

The diagram shows the sequence of checks in this lab:

```mermaid
flowchart TD
    A["Program receives TEXT from argv"] --> B{"Path chosen"}
    B -->|"safe"| C["snprintf with sizeof destination"]
    B -->|"unsafe"| D["sprintf with no length limit"]
    C --> E["Truncated string, no overflow"]
    D --> F["Bytes written past buf"]
    F --> G{"Stack protector enabled?"}
    G -->|"yes"| H["Canary mismatch, process aborts"]
    G -->|"no"| I["Silent corruption or crash"]
```

## Security Analysis

The root cause is a missing length relationship between source and destination. The input is untrusted even when it comes from a command line. A robust program checks length at the point where data enters, then uses a bounded copy so that later mistakes cannot exceed the buffer. Truncation with `snprintf` prevents the overflow but may silently lose data, so an explicit check on the source length is often better when losing data is unacceptable.

Impact depends on what sits next to the buffer. A overwritten local variable can change program logic. A overwritten return address or function pointer can redirect execution. A overwritten heap object can corrupt allocator metadata. Even when no attacker is present, the same bug causes crashes and wrong results, which is why it is a correctness issue as well as a security issue.

Detection has three layers in this lab. The compiler warns when it can prove the destination size and the source length. The stack canary detects a stack overwrite at runtime. Sanitizers such as AddressSanitizer detect the exact out-of-bounds access at the moment it happens and are the subject of [[AddressSanitizer-Lab]]. Mitigation also includes compiler flags such as `-D_FORTIFY_SOURCE=3`, position-independent executables, non-executable stacks, and careful language choice. None of these replace bounds checks in the source.

## Verification

- The `-Wformat-overflow=2` build reports a warning for `copy_unsafe`.
- `readelf -sW boundary-canary` shows a `__stack_chk_fail` reference.
- The safe path prints at most seven characters for a sixteen-character input.
- The unsafe path under the canary build terminates with a stack-smashing diagnostic.
- The plain build shows that the same bug can pass unnoticed.
- After the rewrite, the long-input safe test completes with exit status zero.
- No core files exist in the lab directory.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No compiler warning appears | Optimisation too low or warning level too low | Use `-O2 -Wformat-overflow=2` as shown |
| `grep stack_chk` finds nothing | Protector flags not passed or optimiser removed the function | Rebuild with `-fstack-protector-strong -O0` and confirm the source is unchanged |
| No stack-smashing message | Input too short to reach the canary | Use at least sixteen characters; confirm `BUF_SIZE` is eight |
| Program crashes without a canary message | Canary build was not the one executed | Check the binary name in the command |
| Core file created | `ulimit -c 0` not applied | Remove the core file and set the limit before running again |
| Safe output is truncated | Expected behaviour of `snprintf` | Add an explicit `strlen(src) >= BUF_SIZE` check if truncation is unacceptable |

## Cleanup

1. Remove the binaries and source: `rm -rf ~/oslabs/boundary-error`.
2. Confirm no core files remain with `find ~/oslabs -name 'core*' -print`.
3. Shut down the VM and restore the `boundary-clean` snapshot.
4. Keep only the written report and any diagnostic text needed for assessment.

## Review Questions

1. Why can `sprintf` not know the size of its destination buffer?
2. What exactly does a stack canary detect, and what does it not prevent?
3. Why did the plain build appear to work with an overflowing input?
4. How does `snprintf` differ from `sprintf` with respect to the null terminator?
5. When would you prefer an explicit length check over silent truncation?
6. Name three defence layers shown in this lab and state which layer acts earliest.

## References

- [CERT C Coding Standard: STR31-C](https://wiki.sei.cmu.edu/confluence/display/c/STR31-C.+Guarantee+that+storage+for+strings+has+sufficient+space+for+character+data+and+the+null+terminator) — Carnegie Mellon University, current. Accessed 2026-11-25.
- [snprintf(3) — Linux man-pages](https://man7.org/linux/man-pages/man3/snprintf.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [GCC Instrumentation Options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html) — GNU Project, GCC 13.x. Accessed 2026-11-25.
- [GCC Warning Options](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html) — GNU Project, GCC 13.x. Accessed 2026-11-25.
- [Control-Flow Integrity — NIST SP 800-153](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-25.
- [CWE-120: Buffer Copy without Checking Size of Input](https://cwe.mitre.org/data/definitions/120.html) — MITRE, current. Accessed 2026-11-25.
- [Stack Smashing Protector — GCC documentation](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html) — GNU Project, GCC 13.x. Accessed 2026-11-25.
