---
title: Stack Canaries
aliases:
  - stack protector
  - __stack_chk_fail
tags:
  - linux
  - security
  - exploit-mitigation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Stack Canaries

> [!info]+ Key idea
> A stack canary is a random value placed on the stack next to a function's local variables. Before the function returns, the program checks that the value is unchanged; if a buffer overflow overwrote it, execution stops instead of following a corrupted return address. Check for the protection with `readelf -s` and the `__stack_chk_fail` symbol.

## Fundamentals: detecting an overflow before return

A stack buffer overflow happens when a program writes more data into a local buffer than the buffer can hold. The extra bytes can overwrite the saved return address, which controls where execution continues after the function ends. This is one of the oldest and most studied software flaws.

Stack canaries add a guard value between local buffers and the saved return address. The value is generated randomly at program startup and stored in a special region, often thread-local storage, abbreviated TLS. A copy is written to the stack when a protected function begins. Just before returning, the function compares the stack copy with the trusted copy. A mismatch means memory was corrupted, and the program calls a failure routine that terminates it.

The name comes from the canary birds once used in coal mines: their distress signalled danger before it reached the workers.

> [!important]+ Canaries detect, not prevent
> A canary does not stop the overflow from happening and does not repair corrupted memory. It converts a reliable control-flow hijack into a process crash. That is valuable, because a crash is an available event for monitoring, but the underlying bug still needs a patch.

## Technical internals: implementation and compiler flags

### Where the canary lives

On Linux, the trusted copy of the canary is normally held in thread-local storage and accessed through a segment register. Each thread has its own value. On program startup, the C runtime obtains random bytes and initialises the canary. The stack copy is placed in the function frame adjacent to local variables and before the saved return address.

The layout of a protected stack frame is conceptually:

```text
higher addresses
  saved return address
  saved frame pointer
  canary copy
  local variables and buffers
lower addresses
```

An overflow that writes from a local buffer toward higher addresses must cross the canary before reaching the return address.

### The failure path

When the check fails, the compiled code calls `__stack_chk_fail`, a runtime function that prints a message such as `*** stack smashing detected ***` and aborts the process. Searching for this symbol in a binary is the standard verification method.

### Compiler options

GCC and Clang provide several levels:

- `-fno-stack-protector` disables canaries.
- `-fstack-protector` protects functions that contain arrays of eight bytes or more.
- `-fstack-protector-strong` protects functions with arrays, pointer-taking locals, or local variables used as register operands. This is the common distribution default.
- `-fstack-protector-all` protects every function, at a larger performance and code-size cost.
- `-fstack-protector-explicit` protects functions explicitly marked with an attribute.

Ubuntu enables `-fstack-protector-strong` by default in its compiler packages. Fedora and RHEL use similar hardening flags. Verify the default on your system rather than assuming.

Compile a demonstration:

```c
#include <stdio.h>
#include <string.h>

static void copy_input(const char *input) {
    char buf[16];
    strcpy(buf, input);
    puts(buf);
}

int main(int argc, char **argv) {
    if (argc > 1) copy_input(argv[1]);
    return 0;
}
```

This program intentionally uses `strcpy` without bounds checking. It is for lab demonstration only.

```bash
gcc -O0 -fno-stack-protector -o demo_nocanary demo.c
gcc -O0 -fstack-protector-all -o demo_canary demo.c
readelf -sW demo_nocanary | grep stack_chk || echo 'no canary'
readelf -sW demo_canary | grep stack_chk
```

Expected result: `demo_nocanary` shows no canary symbol, while `demo_canary` contains `UND __stack_chk_fail`. The `UND` tag means the symbol is referenced from the C runtime library rather than defined in the binary.

Trigger the check with a long argument:

```bash
./demo_nocanary AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
./demo_canary  AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
```

The first may crash with a segmentation fault or continue unpredictably. The second reports stack smashing detected and aborts. Behaviour of the unprotected binary is not reliable, so treat this as illustrative rather than a guaranteed outcome.

### Disassembly verification

```bash
objdump -d demo_canary | grep -A3 -B3 stack_chk
```

This shows the instructions that load the canary from TLS at function entry and compare it before return. A typical sequence loads a value from `%fs:0x28` on x86-64 into a register, stores it on the stack, and later compares and calls `__stack_chk_fail` on mismatch.

## Security analysis: effectiveness and weaknesses

Stack canaries are effective against sequential stack buffer overflows that overwrite the return address. They are a major reason such exploits became harder in the 2000s.

Known weaknesses include the following.

Information leaks can reveal the canary. If an application leaks stack memory through an error message or format-string bug, an attacker can include the correct canary value in the overflow payload and pass the check.

The canary value may be inherited across `fork`. A child process initially shares its parent's memory, including the canary. In a forking server, a leak in one child can reveal a value useful in another.

Non-stack memory is not protected. Heap overflows, global buffer overflows, and arbitrary-write primitives do not touch the canary. Use [[DEP-NX-Linux]] and [[ASLR-Linux]] as complementary protections.

Compilers may omit canaries for functions deemed safe. A function without arrays may not be protected under `-fstack-protector`, which is why `-fstack-protector-strong` is a better default.

The check happens only at return. An exploit that hijacks control before the function returns, for example by overwriting a function pointer, can bypass the check.

Detection and remediation:

Scenario one: a production binary lacks canaries. Detection uses `readelf -sW /usr/bin/id | grep __stack_chk_fail`. Remediation rebuilds with `-fstack-protector-strong` or the distribution's hardening flags.

Scenario two: the runtime library is missing the failure symbol. Detection uses `ldd` and `nm -D` on libc. Remediation fixes the toolchain or library installation.

Scenario three: stack smashing messages appear in production logs. Detection uses `journalctl -k` and application logs. This is evidence of a real memory error or an attack attempt; remediation is to identify and patch the vulnerable code, not to disable the canary.

> [!warning]+ Authorized practice only
> Overflow demonstrations belong in a disposable VM using the self-compiled program above. Do not run overflow payloads against systems you do not own. Use local processes and synthetic input only.

### Detection engineering

Alerts on termination messages are useful:

```bash
sudo journalctl --since today | grep -i 'stack smashing'
sudo dmesg | grep -i 'stack smashing'
```

A single event may be a benign bug, but repeated events from a network-facing process warrant investigation. Combine with core dump analysis where policy permits, noting that `fs.suid_dumpable=0` prevents dumps of privileged programs.

## Practical: verify canaries across a system

Commands assume Ubuntu 24.04 with `binutils` and `gcc` installed.

### Check a single system binary

```bash
readelf -sW /usr/bin/id | grep -i stack_chk
```

Expected output includes `__stack_chk_fail` for a normally built Ubuntu binary. No output suggests the binary was built without stack protection or is statically linked in an unusual way.

### Scan many binaries

```bash
for f in /usr/bin/ls /usr/bin/id /bin/bash /usr/bin/ssh; do
  if readelf -sW "$f" 2>/dev/null | grep -q stack_chk_fail; then
    printf '%s canary-present\n' "$f"
  else
    printf '%s canary-missing\n' "$f"
  fi
done
```

Purpose: produce a quick inventory. It reads files only and is safe on production hosts. Interpret results with care because some small utilities have no functions that qualify for protection even under strong defaults.

### Compare compiler defaults

```bash
gcc -Q --help=common 2>/dev/null | grep stack-protector
```

This prints the compiler's default stack-protector setting. On Ubuntu 24.04 it commonly shows `-fstack-protector-strong` enabled.

### Combine all three memory protections

```bash
readelf -sW /usr/bin/id | grep -i stack_chk
readelf -lW /usr/bin/id | grep GNU_STACK
readelf -h /usr/bin/id | grep 'Type:'
sysctl kernel.randomize_va_space
```

Interpretation: canary present, `GNU_STACK` flags `RW`, executable type `DYN` for PIE, and ASLR value 2 together describe a well-hardened binary on a hardened kernel.

> [!tip]+ Canaries are one leg of a three-legged defence
> Canaries detect overwrite, NX prevents executing injected code, and ASLR hides addresses. Removing any one makes exploitation more likely to succeed.

## Advanced: custom canaries and runtime details

Some projects implement custom stack guards or use compiler plugins such as those from the grsecurity and PaX traditions. These may place the canary differently or add additional checks. They are outside mainstream distributions and should be identified explicitly during assessment.

Thread-local storage access has a small cost. `-fstack-protector-all` increases both code size and runtime overhead because every function performs a load and comparison. `-fstack-protector-strong` is the usual compromise. Performance impact is generally low, a few percent at most in canary-heavy workloads.

Containers inherit binary properties from the image. A container running an old statically built binary may lack all three memory protections even on a hardened host. Scan images as part of a supply-chain review.

## Summary

Stack canaries are random guard values placed between local buffers and saved return addresses. A modified canary triggers `__stack_chk_fail` and terminates the process. GCC and Clang provide several `-fstack-protector` levels, with `-fstack-protector-strong` the common distribution default. Verify with `readelf -sW /usr/bin/id | grep stack_chk_fail`. Canaries stop straightforward stack overflows but are weakened by information leaks, inherited values, and non-stack memory corruption, so combine them with [[ASLR-Linux]] and [[DEP-NX-Linux]]. Investigate stack smashing messages rather than suppressing them.

## Worked example: adding a canary check to a build pipeline

A build pipeline can verify memory protections automatically. The following Bash snippet inspects a compiled artifact and reports missing protections. It reads files only and is safe in CI.

```bash
check_artifact() {
  local bin="$1"
  if readelf -sW "$bin" 2>/dev/null | grep -q __stack_chk_fail; then
    printf 'canary: present\n'
  else
    printf 'canary: MISSING\n'
  fi
  if readelf -lW "$bin" 2>/dev/null | grep GNU_STACK | grep -q RWE; then
    printf 'stack: executable\n'
  else
    printf 'stack: non-executable\n'
  fi
  if readelf -h "$bin" 2>/dev/null | grep -q 'Type:.*DYN'; then
    printf 'pie: yes\n'
  else
    printf 'pie: no\n'
  fi
}
check_artifact /usr/bin/id
```

Purpose: turn three manual checks into a repeatable gate. A release build that fails any check should be investigated before deployment.

Add the compiler flags explicitly to remove ambiguity:

```bash
gcc -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=3 \
    -Wl,-z,relro,-z,now -pie -fPIE -o labdaemon labdaemon.c
```

`-fstack-protector-strong` enables canaries, `_FORTIFY_SOURCE=3` adds bounds checks for common library calls, `-z relro -z now` makes relocation tables read-only, and `-pie -fPIE` supports ASLR. Check each with the corresponding `readelf` query. Note that `_FORTIFY_SOURCE` requires optimisation enabled with `-O`.

### Verifying the canary check in assembly

```bash
objdump -d demo_canary | grep -B6 -A4 __stack_chk_fail
```

The lines before the call load the canary from thread-local storage, compare it with the stack copy, and branch to the failure routine only on mismatch. Seeing this sequence is stronger evidence than a symbol reference alone, because some binaries link the symbol without using it in every function.

## Troubleshooting canary findings

A symbol lookup can produce false negatives. A statically linked binary may contain the failure routine under a different name, and a very small program compiled with `-fstack-protector` may have no function that qualifies for protection. Confirm with disassembly before reporting a missing canary.

A program that reports stack smashing in production should be treated as a security event. The canary did its job, but the overflow also corrupted adjacent local variables before detection. Investigate the triggering input, identify the vulnerable function from the core dump or backtrace where policy permits, and patch it.

Common mistakes include disabling the canary to make a crashing service stop, which removes the signal without fixing the bug, and assuming canaries protect heap allocations. They do not. Heap metadata corruption needs separate defences from the allocator and from [[DEP-NX-Linux]].

## Relationship to exploit mitigations

| Attack technique | Canary effect | Needed companion defence |
|---|---|---|
| Sequential stack overflow to return address | Detected and aborted | None for the overwrite itself |
| Canary leaked through format string | Bypassed | Patch the leak, fuzz input handling |
| Heap overflow | No effect | Allocator hardening, bounds checks |
| Function pointer overwrite before return | No effect | Control-flow protections, careful coding |
| Return-oriented programming | No direct effect | ASLR and control-flow integrity |

The table makes an important point: canaries address one specific path from overflow to control-flow hijack. They are necessary but not sufficient.

> [!tip]+ Check the final artifact
> Distribution build flags and local overrides can change protection levels after compilation. Always inspect the shipped binary rather than trusting the documented build configuration.

## Common mistakes checklist

- Reporting a canary as missing based only on a symbol lookup in a small statically linked program. Confirm with disassembly.
- Assuming canaries protect heap metadata or global buffers. They protect stack frames only.
- Disabling the canary to stop a crashing service. The crash is a signal that needs investigation, not noise to suppress.
- Building with `-fstack-protector` when `-fstack-protector-strong` is available. The strong form covers more functions.
- Forgetting optimisation when using `_FORTIFY_SOURCE`, which requires `-O` to take effect.
- Assuming a PIE binary has canaries. Position independence and stack protection are independent build options.

A compact artifact check:

```bash
printf 'canary=%s stack=%s pie=%s\n' \
  "$(readelf -sW /usr/bin/id | grep -c __stack_chk_fail)" \
  "$(readelf -lW /usr/bin/id | awk '/GNU_STACK/ {print $6}')" \
  "$(readelf -h /usr/bin/id | grep -c 'Type:.*DYN')"
```

Expected values are a positive canary count, `RW`, and PIE count of 1. Include this in build reviews so regressions are caught automatically.

### Further reading path

Memory protection is a layered topic. Continue with [[ASLR-Linux]] for address unpredictability, [[DEP-NX-Linux]] for non-executable memory, and [[Seccomp]] for syscall reduction. The vault section `06-Operating-System-Security/` covers deeper exploit-mechanism theory that builds on these notes.

## Final assessment notes

A canary finding should be reported with the exact command output that produced it. State the binary path, the symbol count from `readelf`, and the `GNU_STACK` flags. When a binary lacks a canary, check whether the source is available and whether the build system overrides distribution flags before recommending a rebuild. A third-party binary shipped without source cannot be fixed locally; the practical mitigation is to reduce its exposure through network controls and sandboxing.

Treat repeated stack smashing reports as an incident signal. The canary stopped control-flow hijack on those occasions, but the overflow also wrote beyond a buffer boundary, and a different input might bypass the check through an information leak. Preserve the triggering input in a lab, analyse the crash with a debugger where policy permits, and patch the root cause. Do not close the finding simply because the process aborted safely.

## References

- [GCC documentation on stack protection options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html) — GNU Project, current. Accessed 2026-11-25.
- [Clang documentation on stack protector](https://clang.llvm.org/docs/ClangCommandLineReference.html) — LLVM Project, current. Accessed 2026-11-25.
- [readelf man page](https://man7.org/linux/man-pages/man1/readelf.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [objdump man page](https://man7.org/linux/man-pages/man1/objdump.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Ubuntu toolchain hardening flags](https://wiki.ubuntu.com/ToolChain/CompilerFlags) — Canonical, current. Accessed 2026-11-25.
- [Fedora hardening flags documentation](https://fedoraproject.org/wiki/Changes/HardeningFlags27) — Fedora Project, current. Accessed 2026-11-25.
- [CERT C secure coding standard on bounds checking](https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard) — Carnegie Mellon University, current. Accessed 2026-11-25.
- [MITRE CWE-121 Stack-based Buffer Overflow](https://cwe.mitre.org/data/definitions/121.html) — MITRE, current. Accessed 2026-11-25.
