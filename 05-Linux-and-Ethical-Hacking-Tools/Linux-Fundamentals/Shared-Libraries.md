---
title: Shared Libraries
aliases:
  - shared objects
  - .so files
tags:
  - linux
  - linking
  - memory
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Shared Libraries

> [!info]+ Key idea
>
> A shared library is a compiled code file that multiple programs load at runtime. On Linux these are ELF shared objects with a `.so` name. They save memory and disk space, allow updates without recompiling programs, and create a powerful extension and injection mechanism.

## What a shared library is

Programs rely on common code such as string handling, input and output, mathematics, and networking. If every program contained its own copy, the system would waste disk space and RAM, and a bug fix would require rebuilding every program. A shared library solves this by placing the common code in one file that programs load when they start.

On Linux, shared libraries are ELF (Executable and Linkable Format) shared objects, typically named `libname.so` with version suffixes such as `libc.so.6`. The kernel maps them into a process's address space as file-backed regions, so the read-only code pages can be physically shared among all processes using the library. See [[Dynamic-Linking]] for how they are located and bound, and [[Static-Linking]] for the alternative.

## Why shared libraries matter

There are four main benefits. Disk and memory are saved because one copy of the code serves many programs. Updates are easier because replacing a library fixes all programs that use it, provided the interface is compatible. Programs are smaller because they reference the library instead of embedding it. Extensibility improves because a program can load libraries at runtime, which is how plugins work.

The trade-off is dependency: a program will not start if its libraries are missing or incompatible. This is the origin of the familiar "error while loading shared libraries" message. Managing that dependency is a practical administration skill and a security concern, because an attacker who can influence which library is loaded can inject code.

## Naming and versioning

Linux shared libraries use a convention with three names.

- The real name is the actual file, such as `libc-2.39.so`.
- The soname is the name recorded inside the library and used at runtime, such as `libc.so.6`.
- The linker name is the unversioned name used when compiling, such as `libc.so`, often a symbolic link.

A symbolic link chain lets the linker name point to the soname, which points to the real file. This allows several versions to coexist while programs continue to request a stable soname. The `ldconfig` command maintains these links and a cache of available libraries.

```bash
# Show the C library symbolic link chain
ls -l /lib/x86_64-linux-gnu/libc.so* 2>/dev/null || ls -l /usr/lib/libc.so* 2>/dev/null

# Show the cached library mapping
ldconfig -p | head -n 15

# Show libraries used by a command
ldd /bin/ls

# Show library search path
echo "$LD_LIBRARY_PATH"
cat /etc/ld.so.conf 2>/dev/null
ls /etc/ld.so.conf.d/ 2>/dev/null
```

The `ls -l` command reveals the symbolic link chain. `ldconfig -p` prints the cache of sonames and paths. `ldd /bin/ls` lists the libraries that the loader would map for that program. The environment variable and configuration files show where the loader searches. Reading these is safe; changing the search path has security implications discussed below.

> [!warning]+ Distribution differences
>
> Library paths differ between distributions and architectures. Debian and Ubuntu commonly use `/lib/x86_64-linux-gnu`, while Fedora uses `/lib64`. Use `ldconfig -p` to discover the actual paths on your system rather than assuming.

## Where libraries live

Libraries are found in standard directories such as `/lib`, `/usr/lib`, and architecture-specific subdirectories. The dynamic loader consults `/etc/ld.so.cache`, built by `ldconfig` from the directories listed in `/etc/ld.so.conf` and its included files. The environment variable `LD_LIBRARY_PATH` can add directories ahead of the standard ones, and a program can carry a runpath recorded at link time.

The search order matters for security. An attacker who can place a malicious library in a directory that is searched early can have it loaded instead of the legitimate one. This is why privileged programs ignore `LD_LIBRARY_PATH` and why writable directories should not appear in library paths.

## A minimal shared library example

The following two files build a tiny shared library and a program that uses it.

```c
/* mylib.c */
#include <stdio.h>
void greet(const char *name) {
    printf("hello, %s\n", name);
}
```

```c
/* main.c */
void greet(const char *name);
int main(void) { greet("lab"); return 0; }
```

Build and run them in a lab directory:

```bash
gcc -fPIC -shared mylib.c -o libmylib.so
gcc main.c -L. -lmylib -o main
LD_LIBRARY_PATH=. ./main
ldd ./main | grep mylib
```

The `-fPIC` flag produces position-independent code, which is required for a shared object because it must work at any loaded address. `-shared` builds a library rather than an executable. The `-L.` option adds the current directory to the linker's search path and `-lmylib` links against `libmylib.so`. Running with `LD_LIBRARY_PATH=.` lets the loader find it at runtime. The final `ldd` confirms the dependency.

> [!note]+ Educational code
>
> This is a minimal demonstration. Real libraries use versioned sonames and a header file with declarations. Use `gcc -Wl,-soname,libmylib.so.1` to record a soname when building something you intend to keep.

## Security analysis

Shared libraries are a classic control point and attack surface. At startup, the dynamic loader reads the list of needed libraries from the executable. If it can be influenced through `LD_LIBRARY_PATH`, a malicious library can be loaded. Set-user-identifier (SUID) programs ignore this variable to prevent exactly that attack. The `LD_PRELOAD` mechanism can inject a library before all others and is used both legitimately for interposition and by attackers to hook functions such as `open` or `read`.

Defensive measures include avoiding writable directories in library paths, verifying library permissions and ownership, using full paths where possible, and monitoring for unexpected libraries in processes. Linux distributions sign packages so that replacing a system library requires root and is detectable by package verification tools.

## Detection and verification

```bash
# Verify package-owned files have not been modified
dpkg -V libc6 2>/dev/null | head -n 10 || rpm -V glibc 2>/dev/null | head -n 10

# List libraries loaded by a running process
cat /proc/$$/maps | grep '\.so' | head -n 10

# Check permissions on a library directory
ls -ld /usr/lib /lib /lib64 2>/dev/null
```

`dpkg -V` or `rpm -V` verifies installed files against package metadata and reports changes. Grep on `/proc/PID/maps` shows shared-object regions currently mapped. Checking directory permissions finds world-writable locations that could allow library planting. These checks form a simple integrity baseline.

## Advanced topics

Symbol versioning lets a library provide several implementations of a function so old programs keep working after an update. The `runpath` and `rpath` embedded in an executable provide a per-program search path, with security trade-offs. Interposition allows one library to override functions from another, which underlies tools such as `LD_PRELOAD` shims and some sandboxing systems. The `dlopen` family lets a program load a library at runtime by path, which is how plugins work but also how malware can stage additional code.

## Common misconceptions

A common misconception is that shared libraries are copied into each program at compile time; that is static linking. Another is that `ldd` is safe to run on untrusted binaries; it may execute code in some circumstances, so prefer readelf inspection for untrusted files. A third is that a library update never breaks programs; incompatible interface changes do break them, which is why versioning exists.

## Related notes

See [[Dynamic-Linking]], [[Static-Linking]], [[Memory-Management]], [[Virtual-Memory]], [[Paging]], and [[GNU-and-Linux]].

## The ABI and why libraries break programs

A shared library and its callers agree on an application binary interface, abbreviated ABI. The ABI defines function names, argument layouts, structure sizes, and the order of fields. As long as the ABI stays stable, a library can be updated without recompiling programs. When the ABI changes, older programs can call a function with the wrong argument layout and fail or crash. This is why libraries use sonames: a changed interface gets a new soname, so programs continue to load the older compatible library.

The C library is a clear example. glibc maintains compatibility across many releases, which is why a binary built years ago still runs on a current system. Other libraries are less careful, and a program compiled against one version may fail with a symbol lookup error on another. Checking `ldd` and the required symbol versions is a standard troubleshooting step.

```bash
# Show versioned symbols required by a program
readelf --dyn-syms /bin/ls 2>/dev/null | grep '@' | head -n 10

# Show the version definitions provided by the C library
readelf --version-info /lib/x86_64-linux-gnu/libc.so.6 2>/dev/null | head -n 15
```

The `@` notation in symbol names identifies a versioned symbol, such as `memcpy@GLIBC_2.14`. This is the mechanism that lets several versions coexist in one library file.

## Library search order and security

The dynamic loader searches for libraries in a defined order. A runpath recorded in the executable is consulted, then the environment variable `LD_LIBRARY_PATH`, then the cache built by `ldconfig`, and finally default directories. Because earlier locations win, an attacker who can write to a directory in the search path may substitute a malicious library. Privileged executables ignore environment-based paths to prevent this.

```bash
# Show the runpath recorded in a binary if any
readelf -d /bin/ls 2>/dev/null | grep -i 'RPATH\|RUNPATH' || true

# Show the loader cache entries for the C library
ldconfig -p | grep -E 'libc\.so|libm\.so' | head -n 5
```

`readelf -d` reveals embedded runpaths, which should be avoided in security-sensitive programs because they can point to writable locations. The cache shows which file the loader will choose. Investigating a mismatch between expected and actual library paths is a common debugging and detection task.

## Position-independent code

A shared library cannot know where it will be loaded, so its code must work at any address. Position-independent code, abbreviated PIC, achieves this by using relative addressing and an indirection table for global data. The compiler flag `-fPIC` produces it. Executables built as position-independent executables, abbreviated PIE, use the same idea and are loaded at a random address, which supports address-space randomisation.

```bash
# Check whether a binary is a position-independent executable
readelf -h /bin/ls 2>/dev/null | grep -i 'Type:'

# Compare with a non-PIE build if one exists
file /bin/ls
```

ELF type DYN indicates a position-independent executable or a shared object, while EXEC indicates a fixed-address executable. Most modern distributions build PIE by default because randomisation makes exploitation harder.

## Summary and study path

Shared libraries are ELF objects loaded by many programs, saving space and enabling updates. Their ABI, soname, search path, and position-independent code determine whether programs keep working and whether loading can be subverted. Continue with [[Dynamic-Linking]], [[Static-Linking]], [[Memory-Management]], and [[Paging]].

## Building and versioning a shared library properly

A small demonstration builds a library, but a reusable one needs a soname and versioned symbolic links. The soname is recorded inside the library with the linker option `-Wl,-soname,libmylib.so.1`. When a program links against it, the dynamic section of the program records that soname rather than the file name used at build time. At runtime the loader looks for the soname in its cache. A typical installation creates the real file `libmylib.so.1.2`, a symbolic link `libmylib.so.1` pointing to it, and a development link `libmylib.so` pointing to the soname link.

```bash
# Build a versioned shared library in a lab directory
gcc -fPIC -shared -Wl,-soname,libmylib.so.1 mylib.c -o libmylib.so.1.2
ln -sf libmylib.so.1.2 libmylib.so.1
ln -sf libmylib.so.1 libmylib.so
ls -l libmylib.so*

# Record the soname inside the file
readelf -d libmylib.so.1.2 | grep SONAME

# Show the NEEDED entry in a program linked against it
gcc main.c -L. -lmylib -o main_versioned
readelf -d main_versioned | grep NEEDED
```

`ldconfig` can be pointed at a directory to rebuild links and cache entries. In a lab, keep these experiments in a dedicated folder rather than installing into system directories.

## How libraries are shared physically

A shared library is loaded once per machine in terms of physical pages, even though many processes map it. The read-only code pages of the library are file-backed and can be shared, so ten processes using the C library do not need ten copies of its code. Writable data pages use copy-on-write: each process sees private data while sharing the original until it writes. This is why shared memory accounting distinguishes shared and private pages.

```bash
# Compare shared and private memory for a mapped library
grep -E 'libc\.so' /proc/self/smaps | head -n 12

# Show the mapping with permissions
grep 'libc\.so' /proc/self/maps | head -n 4
```

The `smaps` entry for a library shows fields such as Rss, Pss, Shared_Clean, and Private_Dirty. Pss divides shared pages among users, giving a fairer measure of memory attributable to a process. Understanding these numbers prevents the common mistake of summing resident sizes across processes and concluding the machine is out of memory.

## Weak and strong symbols

A library can define a weak symbol that a program may override with a strong definition. Weak symbols let a library provide a default implementation that can be replaced at link time. This mechanism is used by allocators and runtimes to allow customisation. A duplicate strong definition produces a linker error, while duplicate weak definitions are resolved by choosing one. The distinction is part of the ABI and can affect which function actually runs.

```c
/* weak_demo.c: a weak default that an executable may override */
#include <stdio.h>
__attribute__((weak)) void greet(void) { puts("default greeting"); }
```

```c
/* weak_main.c: a strong definition that overrides the weak one */
#include <stdio.h>
void greet(void) { puts("custom greeting"); }
int main(void) { greet(); return 0; }
```

Building these together demonstrates that the strong definition wins. This is educational code for a lab directory, not a pattern to use casually in production.

## Troubleshooting library problems

The most common library failure is a missing dependency, reported with a message naming the library and soname. The next most common is a version mismatch, reported as a missing symbol version. A third is an unexpected library chosen because of a search path. Each is diagnosed with a small set of tools.

```bash
# Identify missing dependencies without executing the program
ldd ./my_program 2>&1 | grep -i 'not found' || true

# Show required versioned symbols
readelf --dyn-syms ./my_program 2>/dev/null | grep '@' | head -n 10

# Ask the loader to explain its search decisions
LD_DEBUG=libs ./my_program 2>&1 | head -n 25
```

`ldd` reports not-found entries. `readelf` shows version requirements. `LD_DEBUG=libs` makes the loader print each search, which is the definitive way to see why a particular file was chosen. Use it only on trusted binaries, because the loader may execute initialization code.

## Security analysis continued

Library loading is a privileged-adjacent operation because the loaded code runs with the process's privileges and often hooks security-sensitive functions. Threats include planting a library in a writable search directory, hijacking a runpath, using preloading to intercept authentication calls, and replacing a library file on disk. Integrity verification with package tools catches the last case; restrictive directory permissions and careful path configuration address the others.

Detection involves comparing mapped libraries against a baseline, checking file ownership and permissions, and monitoring for changes to loader configuration. In a lab, record `ldd` output and `/proc/PID/maps` for a clean process, then introduce a harmless preload library and observe the difference. Remediation is to remove the injection point and restore the original configuration.

## Summary continued

Shared libraries are versioned ELF objects whose code pages can be physically shared among processes. Their ABI, soname, search path, and symbol rules determine compatibility and security. Continue with [[Dynamic-Linking]] for the loading process, [[Static-Linking]] for the alternative, and [[Paging]] for how mappings become physical pages.

## References

- [ld.so(8) — Linux manual page](https://man7.org/linux/man-pages/man8/ld.so.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ldconfig(8) — Linux manual page](https://man7.org/linux/man-pages/man8/ldconfig.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ldd(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ldd.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [elf(5) — Linux manual page](https://man7.org/linux/man-pages/man5/elf.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [GCC documentation: shared libraries](https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html) — GNU Project, current. Accessed 2026-11-25.
- [The Linux Programming Interface](https://man7.org/tlpi/) — Michael Kerrisk, current. Accessed 2026-11-25.
