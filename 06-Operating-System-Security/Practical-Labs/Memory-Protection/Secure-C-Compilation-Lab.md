---
title: Secure C Compilation Lab
aliases:
  - Hardened C Build Lab
  - Compiler Protection Flags Exercise
tags:
  - operating-system-security
  - memory-protection
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Secure C Compilation Lab

> [!info]+ Key idea
>
> The same C source can produce very different binaries depending on compiler and linker flags. In this lab you build one program several ways, inspect the resulting ELF metadata, and connect each flag to a concrete protection such as stack canaries, fortified library calls, full RELRO, non-executable stacks, and position-independent code.

## Title and Objective

This lab is titled "Building C programs with protective compiler flags". Its objective is to show exactly what each common hardening option changes. You will compile a small program with a weak default build and with a hardened build, compare warnings, inspect program headers and dynamic tags, and explain which protections appear in the output.

By the end of this lab you will be able to:

1. List the compiler and linker flags that enable common memory protections on Linux.
2. Read ELF markers that prove a protection is present.
3. Explain the difference between a compile-time warning and a runtime check.
4. Build with warnings treated as errors without breaking a correct program.
5. Describe the limitations of compiler-based protections.

The theory behind this lab is in [[Secure-C-Compilation]], [[Stack-Canaries]], [[NX-Bit]], and [[W-X]].

## Difficulty

Intermediate. You need to read tool output carefully, but no exploit or kernel work is involved.

## Learning Outcomes

After this lab you can produce a reproducible hardening flag set, verify each flag with `readelf`, explain what FORTIFY adds at optimisation time, and warn teammates that these flags reduce risk without removing bugs. You can also diagnose a build that fails when `-Werror` is enabled.

## Prerequisites

- An Ubuntu 24.04 LTS VM with snapshot support.
- `gcc` 13.x with `binutils`.
- Completion of [[Buffer-Boundary-Error-Lab]] is helpful.
- Basic understanding of ELF segments from [[Memory-Layout-Lab]].

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `gcc` | Build binaries with different flag sets | `gcc --version` |
| `readelf` | Inspect program headers, dynamic tags, and symbols | `readelf --version` |
| `file` | Identify PIE versus fixed-address executables | `file ./app-hardened` |
| `checksec` | Optional convenience scanner for ELF protections | `command -v checksec` |

`checksec` is optional. If it is absent, the `readelf` commands in this lab give the same evidence directly and no extra package is required.

## Lab Environment

> [!warning]+ Build experiments in a VM
>
> Take a snapshot named `securebuild-clean`. The commands only compile local files and read their metadata; they do not change system configuration. All output shown is illustrative and was not generated in the writing environment. Check the exact flag names against your compiler release, because some options changed between GCC major versions.

Work in `~/oslabs/secure-build`. The lab creates one source file and several binaries.

## Initial Configuration

Prepare the workspace and record versions:

```bash
# Purpose: create the build directory and record the toolchain baseline.
mkdir -p ~/oslabs/secure-build
cd ~/oslabs/secure-build
gcc --version | head -n 1
readelf --version | head -n 1
```

## Safety Requirements

- Compile and run as a normal user inside the VM.
- Do not replace any system binary with a lab build.
- Do not install packages from untrusted repositories; `checksec` is optional and can be skipped.
- Treat illustrative output as a shape to compare against, not as a literal expectation.
- Keep the vulnerable demonstration input short and harmless if you run the optional checks.

## Step-by-Step Procedure

1. Create `app.c` from the Commands and Scripts section.
2. Build the baseline with `gcc -O0 -o app-plain app.c`.
3. Build a warnings-first version with `gcc -O2 -Wall -Wextra -Wformat=2 -Werror -o app-werror app.c`. Fix any warning before continuing.
4. Build the hardened version with all flags listed in the Commands and Scripts section.
5. Compare ELF types with `file app-plain app-hardened` and `readelf -h`.
6. Inspect the stack permission with `readelf -lW app-hardened | grep GNU_STACK`.
7. Inspect relocation hardening with `readelf -dW app-hardened | grep -E 'BIND_NOW|FLAGS'`.
8. Inspect the canary with `readelf -sW app-hardened | grep stack_chk`.
9. Compare the dynamic symbol table of the plain and hardened builds and explain each difference.
10. Run both binaries with a short argument and confirm identical program behaviour, showing that hardening did not change correct functionality.

## Commands and Scripts

Save this as `app.c`:

```c
#include <stdio.h>
#include <string.h>

static void greet(const char *name)
{
    char line[32];
    snprintf(line, sizeof line, "hello %s", name);
    puts(line);
}

int main(int argc, char **argv)
{
    if (argc != 2) {
        fprintf(stderr, "usage: %s NAME\n", argv[0]);
        return 2;
    }
    greet(argv[1]);
    return 0;
}
```

Build the three variants. Each command is a single line; the backslashes in the hardened build make it easier to read in a shell script.

```bash
# Purpose: baseline build with no warnings and no protections beyond distribution defaults.
gcc -O0 -o app-plain app.c

# Purpose: strict warning build; -Werror turns any warning into a failed build.
gcc -O2 -Wall -Wextra -Wformat=2 -Werror -o app-werror app.c

# Purpose: hardened build combining stack, FORTIFY, PIE, RELRO, and NX related flags.
gcc -O2 \
  -Wall -Wextra -Wformat=2 -Werror \
  -fstack-protector-strong \
  -D_FORTIFY_SOURCE=3 \
  -fPIE -pie \
  -Wl,-z,relro,-z,now \
  -Wl,-z,noexecstack \
  -o app-hardened app.c

# Purpose: confirm ELF type and build policy markers.
file app-plain app-hardened
readelf -h app-hardened | grep Type
readelf -lW app-hardened | grep GNU_STACK
readelf -lW app-hardened | grep GNU_RELRO
readelf -dW app-hardened | grep -E 'BIND_NOW|FLAGS'
readelf -sW app-hardened | grep -i stack_chk

# Purpose: confirm behaviour is unchanged.
./app-plain LabUser
./app-hardened LabUser
```

Flag meanings are summarised in this table:

| Flag | Effect | Where to verify |
|---|---|---|
| `-Wall -Wextra -Wformat=2` | Report suspicious code and format-string mistakes | Compiler output |
| `-Werror` | Make any warning fail the build | Compiler exit status |
| `-fstack-protector-strong` | Add canaries to functions with local arrays or address-taken locals | `readelf -sW` |
| `-D_FORTIFY_SOURCE=3` | Replace some library calls with checked variants at `-O2` or higher | `readelf -sW` |
| `-fPIE -pie` | Build a position-independent executable | `file` and `readelf -h` |
| `-Wl,-z,relro` | Mark relocation tables read-only after startup | `readelf -lW` |
| `-Wl,-z,now` | Resolve all dynamic symbols at startup, giving full RELRO | `readelf -dW` |
| `-Wl,-z,noexecstack` | Request a non-executable stack | `readelf -lW` |

## Expected Output

Illustrative `file` output:

```text
app-plain:    ELF 64-bit LSB pie executable, x86-64, dynamically linked
app-hardened: ELF 64-bit LSB pie executable, x86-64, dynamically linked
```

On many modern distributions the default already produces PIE, so both builds may show `pie executable`. That is expected. The comparison still shows differences in canaries, fortification, and RELRO.

Illustrative verification output:

```text
$ readelf -lW app-hardened | grep GNU_STACK
  GNU_STACK      0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000  RW     0x10

$ readelf -lW app-hardened | grep GNU_RELRO
  GNU_RELRO      0x002d80 0x0000000000403d80 0x0000000000403d80 0x000280 0x000280  R      0x1

$ readelf -dW app-hardened | grep -E 'BIND_NOW|FLAGS'
 0x000000000000001e (FLAGS)              BIND_NOW
 0x000000006ffffffb (FLAGS_1)            Features: NOW

$ readelf -sW app-hardened | grep -i stack_chk
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND __stack_chk_fail@GLIBC_2.4
```

`GNU_STACK` showing `RW` without `E` is the expected modern result: the stack is writable but not executable. `BIND_NOW` together with `GNU_RELRO` means the global offset table is made read-only after the dynamic loader finishes relocations, which blocks a common overwrite target.

Illustrative behaviour check:

```text
$ ./app-plain LabUser
hello LabUser
$ ./app-hardened LabUser
hello LabUser
```

The two binaries produce the same output for valid input. Hardening should not change correct behaviour.

## Technical Explanation

Compiler hardening works at three stages. Warnings act during parsing and optimisation. Instrumentation such as stack canaries and FORTIFY inserts extra code into the binary. Linker options change ELF metadata so the loader and kernel apply stronger permissions at startup.

Stack canaries rely on a value supplied by the C runtime at process start. The compiler places a copy in each protected frame and compares it on return. The `-fstack-protector-strong` variant protects more functions than the basic form because it covers functions with local arrays and functions that take the address of a local variable.

FORTIFY_SOURCE uses compile-time knowledge of buffer sizes. When the source length is known and too large, the compiler can replace a call such as `sprintf` with a checked variant that aborts safely. It requires optimisation, which is why `-D_FORTIFY_SOURCE=3` is paired with `-O2`. Level 3 covers more cases than level 2 but depends on a recent toolchain and glibc.

RELRO has two levels. Partial RELRO makes some sections read-only. Full RELRO, requested with `-z relro -z now`, resolves every dynamic symbol before the program starts and then marks the relocation tables read-only. The cost is a slightly longer startup, which matters for programs with many imports.

PIE and a non-executable stack complete the common set. PIE randomises the code base under ASLR. A non-executable stack prevents injected bytes on the stack from running. These protections overlap with NX hardware support and with the operating system's own policies.

```mermaid
flowchart TD
    A["C source app.c"] --> B["Warnings -Wall -Wextra -Werror"]
    A --> C["Instrumentation canary and FORTIFY"]
    A --> D["PIE at compile and link time"]
    D --> E["Linker options RELRO NOW NOEXECSTACK"]
    B --> F["Binary with diagnostics and runtime checks"]
    C --> F
    E --> F
    F --> G["Verify with file and readelf"]
```

## Security Analysis

Hardened flags raise the cost of several exploitation techniques. Canaries make a straightforward stack overwrite noisy. FORTIFY catches some oversized library copies. Full RELRO removes a writable global offset table. PIE makes code addresses unpredictable. A non-executable stack blocks direct code execution from stack data.

These are mitigations, not repairs. A program with an out-of-bounds write is still wrong, and a determined attacker may find a path that avoids every check. Information leaks can defeat PIE. Canaries do not protect heap objects. FORTIFY covers only a subset of calls and only when the compiler can prove sizes. The correct priority is to write bounds-checked code first, then use compiler flags as a second layer.

Operational considerations matter. `-Werror` can block builds after a toolchain upgrade because new warnings appear; pin the compiler version in a reproducible build environment. FORTIFY level 3 may be unavailable on older distributions; fall back to level 2 and document it. Full RELRO increases startup time and memory use slightly, which is acceptable for most desktop and server applications but worth measuring in performance-sensitive services.

## Verification

- `app-werror` builds cleanly with no warnings from the correct source.
- `file app-hardened` reports a PIE executable.
- `readelf -lW app-hardened` shows `GNU_STACK` without the `E` flag.
- `readelf -lW app-hardened` shows a `GNU_RELRO` segment.
- `readelf -dW app-hardened` shows `BIND_NOW`.
- `readelf -sW app-hardened` shows `__stack_chk_fail`.
- Both binaries print the same greeting for a valid argument.
- Introducing an unused variable temporarily causes `-Werror` to fail the build, proving the flag works.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `-Werror` fails on an unmodified correct program | A new warning was added in this compiler release | Read the diagnostic and fix the source; do not simply drop the flag |
| `_FORTIFY_SOURCE` warning about optimisation | `-O0` was used with the macro | Use `-O2` or `-O3` with FORTIFY |
| No `__stack_chk_fail` symbol | Function has no arrays or address-taken locals | Add a local array as in the sample, or check with `-fstack-protector-all` |
| No `BIND_NOW` tag | Linker options were placed before the source file | Put `-Wl,-z,relro,-z,now` after the source in the command |
| `GNU_STACK` shows `RWE` | An assembly object requested an executable stack | Rebuild without that object or add a GNU-stack note |
| `checksec` reports fewer protections than `readelf` | Tool version or scanning rules differ | Trust direct `readelf` evidence and note the version difference |

## Cleanup

1. Remove the build directory: `rm -rf ~/oslabs/secure-build`.
2. Confirm no lab binary is left in the path with `command -v app-hardened`.
3. Shut down the VM and restore the `securebuild-clean` snapshot.
4. Keep your flag comparison table as the assessment artefact.

## Review Questions

1. Why must FORTIFY_SOURCE be combined with optimisation?
2. What is the difference between partial RELRO and full RELRO?
3. How does `-fstack-protector-strong` differ from the basic stack protector?
4. Which ELF marker proves that the stack is not executable?
5. Why does a hardened binary still need bounds-checked source code?
6. What operational risk does `-Werror` introduce after a compiler upgrade?

## References

- [GCC Instrumentation Options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html) — GNU Project, GCC 13.x. Accessed 2026-11-25.
- [GCC Warning Options](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html) — GNU Project, GCC 13.x. Accessed 2026-11-25.
- [ld(1) man page](https://man7.org/linux/man-pages/man1/ld.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ELF(5) man page](https://man7.org/linux/man-pages/man5/elf.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [readelf(1) man page](https://man7.org/linux/man-pages/man1/readelf.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [NIST SP 800-153](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-25.
- [CWE-119: Improper Restriction of Operations within the Bounds of a Memory Buffer](https://cwe.mitre.org/data/definitions/119.html) — MITRE, current. Accessed 2026-11-25.
