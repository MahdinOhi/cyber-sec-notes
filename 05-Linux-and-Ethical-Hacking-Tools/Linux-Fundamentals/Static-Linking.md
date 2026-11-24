---
title: Static Linking
aliases:
  - static binaries
  - compile-time linking
tags:
  - linux
  - linking
  - compilation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Static Linking

> [!info]+ Key idea
>
> Static linking copies all required library code into the executable at build time, producing a self-contained binary that does not depend on shared libraries. It trades larger files and harder patching for portability and a smaller runtime attack surface.

## What static linking does

When a program is compiled, references to library functions must eventually be bound to real code. In static linking, the linker takes the needed object files from static libraries (archives with a `.a` name) and copies them into the executable. The result contains everything it needs, apart from the kernel's system-call interface. No dynamic loader and no shared libraries are required at runtime.

This is the older model and remains useful for specific cases: rescue tools that must run when libraries are broken, containers built from an empty base image, and programs deployed to systems with unknown library versions. Most Linux programs today are dynamically linked because that model saves space and allows central updates.

## How the linker resolves symbols

A compiler turns source files into object files containing machine code and a symbol table. The linker combines object files and libraries into an executable. For each undefined symbol, it searches the libraries listed on the command line. A static library is an archive of object files, and the linker includes only the members that resolve needed symbols, which keeps the executable from growing unnecessarily.

The order of libraries on the command line matters with static archives: a library must appear after the object files that need it. Getting the order wrong produces undefined-reference errors, a common beginner problem.

```bash
# Create a simple static library and link a program against it
gcc -c mylib.c -o mylib.o
ar rcs libmylib.a mylib.o
gcc main.c -L. -l:libmylib.a -o main_static
file main_static
ldd main_static 2>&1 | head -n 3
```

`gcc -c` compiles without linking. `ar rcs` creates a static archive. The link command uses `-l:libmylib.a` to request that specific archive. `file` reports whether the result is statically linked, and `ldd` on a static binary reports that it is not a dynamic executable. Use the `mylib.c` and `main.c` from [[Shared-Libraries]] for a working example.

> [!note]+ Fully static versus glibc
>
> Fully static binaries built against glibc are possible but have caveats: name service functions may still load shared modules at runtime, so such a binary is not perfectly self-contained. The musl C library is often preferred for clean fully static builds.

## Static and dynamic compared

| Property | Static linking | Dynamic linking |
|---|---|---|
| Executable size | Larger, includes library code | Smaller, references libraries |
| Runtime dependencies | None for pure static binaries | Requires loader and libraries |
| Library updates | Must rebuild the program | Replace the library once |
| Startup speed | Often faster | Slightly slower due to loading |
| Memory use | Code duplicated per process | Code pages shared physically |
| Security patching | Must rebuild each binary | Central patch helps all programs |
| Runtime injection | Not applicable to pure static | LD_PRELOAD and similar apply |

The choice is a trade-off, not a matter of one being universally better.

## Inspecting a static binary

```bash
# Check whether a binary is dynamic or static
file /bin/ls
readelf -l /bin/ls | grep -i interpreter

# Build a tiny fully static program and inspect it
printf '#include <stdio.h>\nint main(void){puts("static lab");return 0;}\n' > s.c
gcc -static s.c -o s_static 2>/dev/null || echo 'static glibc build unavailable'
file s_static 2>/dev/null
ldd s_static 2>&1 | head -n 3
rm -f s.c s_static
```

The first commands show that a normal `/bin/ls` is dynamically linked and has an interpreter. The tiny static build may fail if static glibc libraries are not installed, which is common on minimal systems; the message is expected in that case. `file` and `ldd` confirm the result when the build succeeds. These commands write only files in the lab directory and clean them up.

> [!warning]+ Illustrative output
>
> Whether a static build succeeds depends on installed development packages. Do not treat a failure as a system error; check whether the static libc archive is installed.

## Security analysis

Static linking has a mixed security profile. It removes the dynamic loader from the runtime attack surface, so `LD_PRELOAD`, library-path hijacking, and GOT overwrite against shared functions do not apply to a pure static binary. This makes static builds attractive for high-assurance tools and rescue environments.

The downside is patching. When a library vulnerability is discovered, every statically linked program that contains it must be rebuilt and redeployed. A static binary may silently carry an old vulnerable implementation for years. Attackers also favour static builds for malware because they reduce dependency traces on a target system. Defenders therefore inventory static binaries and check their embedded library versions.

## Detection and verification

```bash
# Find statically linked executables in a lab directory
find /usr/local/bin -maxdepth 1 -type f -exec file {} \; 2>/dev/null | grep -i 'statically linked' | head

# Check package verification for a static tool
dpkg -V busybox-static 2>/dev/null | head || true

# Look for embedded version strings
strings /bin/busybox 2>/dev/null | grep -i 'busybox v' | head -n 3
```

`find` with `file` identifies static executables, though the scan can be slow on large directories. Package verification checks integrity. `strings` extracts readable text that may reveal a version. These are read-only checks useful for building an inventory.

## Advanced topics

Partial static linking combines a static library for selected functions with dynamic linking for the rest. Position-independent executables, abbreviated PIE, are usually dynamically linked but can be built statically. Static musl builds are common in small container images because they avoid a C library dependency in the final image. Build systems such as Go and Rust commonly produce mostly static binaries by default, changing the operational security picture because library versions are baked into each binary. Software composition analysis tools exist to find vulnerable code inside such binaries.

## Common misconceptions

A common misconception is that a static binary never touches shared libraries; in practice some glibc functions may still load modules, so use musl for a truly self-contained result. Another is that static binaries are always more secure; they avoid loader attacks but make patching harder. A third is that static linking means no operating-system dependency; the binary still depends on the kernel and its system-call interface.

## Related notes

See [[Dynamic-Linking]], [[Shared-Libraries]], [[System-Calls]], [[GNU-and-Linux]], and [[Memory-Management]].

## Archives, symbols and link order

A static library is an archive of object files created with `ar`. When the linker encounters an undefined symbol, it scans the archives listed on the command line and includes the members that define it. Because the scan is one pass in command-line order, an archive must appear after the objects that need it. Putting `-lmylib` before the source or object file that uses it is a classic cause of an undefined-reference error.

```bash
# Inspect an archive's members
ar t libmylib.a 2>/dev/null | head -n 10

# List symbols defined in an archive
nm -g libmylib.a 2>/dev/null | head -n 15

# Compare link order outcomes in a lab directory
gcc main.o -L. -lmylib -o main_ok 2>/dev/null || true
gcc -L. -lmylib main.o -o main_bad 2>/dev/null || echo 'link order matters'
```

`ar t` lists members, and `nm -g` shows global symbols. The two link commands show that order can determine success. These commands assume the example objects from the earlier section exist in the lab directory.

## Static binaries and portability

A fully static binary carries its own library code and needs no shared objects. This makes it useful in rescue environments, minimal containers, and systems whose libraries may be broken. The cost is size and patching: a fix to a library must be rebuilt into every static binary that contains it. Some glibc functions may still load modules at runtime, so a truly self-contained result usually uses musl.

```bash
# Compare the size of static and dynamic builds
ls -lh /bin/busybox /bin/ls 2>/dev/null

# Show dynamic dependencies of each
ldd /bin/busybox 2>/dev/null | head -n 5 || true
ldd /bin/ls 2>/dev/null | head -n 5
```

`busybox` is often statically linked on smaller systems, while `/bin/ls` is usually dynamic. Comparing sizes and dependencies illustrates the trade-off directly.

## Security analysis continued

Static linking removes the dynamic loader from the runtime attack surface, so preloading and library-path attacks do not apply to a pure static binary. This is useful for high-assurance tools and rescue programs. The drawback is that vulnerability remediation requires rebuilding each binary, and an old static binary may contain a vulnerable library implementation indefinitely. Malware authors also favour static builds because they leave fewer dependency traces.

Inventory and version tracking are the defences. Record the source and version of every static binary you deploy, check advisories for the libraries embedded in it, and rebuild when needed. In a lab, examine any static executable you find with `file` and `strings` to identify its version and provenance.

## Summary and study path

Static linking copies library code into the executable at build time, producing a self-contained file that is larger and harder to patch. Dynamic linking is the default for general systems, while static builds serve rescue, container, and high-assurance cases. Continue with [[Dynamic-Linking]], [[Shared-Libraries]], [[System-Calls]], and [[GNU-and-Linux]].

## Linker scripts and section placement

The linker decides where each section of a program is placed using a linker script. A default script is built into the toolchain, but an embedded project may supply a custom one to place code in flash and data in RAM. Understanding that a program is assembled from sections explains why a static binary can be large and why position-independent and non-position-independent builds differ.

```bash
# Show the sections of a compiled object and executable
readelf -S main.o 2>/dev/null | head -n 20
readelf -S ./main_static 2>/dev/null | grep -E '\.text|\.data|\.bss|\.rodata' | head -n 10

# Show the default linker script used by the toolchain
ld --verbose 2>/dev/null | head -n 25
```

`readelf -S` lists sections with addresses and sizes. `ld --verbose` prints the default script, which can be long; only the beginning is shown. These are read-only inspections useful for understanding layout.

## Static linking in embedded and minimal systems

Embedded firmware and minimal container images often use static linking because there is no package manager and no library set to depend on. A single static binary can be copied into an empty filesystem and run. The musl C library is popular in this role because it produces clean static binaries without the runtime loading caveats of glibc. BusyBox combines many utilities into one static executable, which is why it appears in rescue environments.

```bash
# Look for static binaries in a lab filesystem
find /bin /usr/bin -maxdepth 1 -type f -exec file {} \; 2>/dev/null | grep -i 'statically linked' | head -n 10
```

The scan can be slow on large systems, hence the restricted depth. Finding a static binary explains why it works in a minimal environment where dynamic programs fail.

## Reproducible builds and supply chain

Static binaries bundle dependency code, which makes provenance important. A reproducible build produces bit-identical output from the same source and toolchain, allowing a consumer to verify that a distributed binary matches its source. Achieving this requires fixing timestamps, paths, and tool versions. Projects that publish reproducible builds let a user confirm that no malicious code was inserted during packaging.

```bash
# Compare two locally built binaries byte for byte
sha256sum ./main_static ./main_static_copy 2>/dev/null || true

# Show build metadata embedded in a binary
readelf -p .comment ./main_static 2>/dev/null | head -n 10
```

The checksum comparison requires two builds. The `.comment` section usually records compiler versions. These checks are part of a supply-chain verification habit, which matters more for static binaries because their dependencies are hidden inside them.

## Security analysis continued

A static binary has no loader attack surface but may carry old library code for years. An analyst should inventory static executables, identify their embedded library versions, and track advisories. Malware authors favour static builds because a target need not have specific libraries installed, so an unexpected static executable in a service directory deserves investigation.

Defensive actions include building from trusted source with pinned toolchains, recording checksums, scanning for known vulnerable embedded versions, and removing unnecessary static binaries from production images. In a lab, examine a static utility with `file`, `strings`, and `readelf`, record what you find, and compare with the dynamic equivalent.

## Summary continued

Static linking produces self-contained executables by copying library code at build time. It is valuable for rescue systems, minimal containers, and embedded devices, but it complicates patching and hides dependency versions. Continue with [[Dynamic-Linking]], [[Shared-Libraries]], [[System-Calls]], and [[GNU-and-Linux]].

## Verification checklist

Determine whether a binary is static, record its embedded compiler information, and identify any version strings that reveal its provenance. Compare with a dynamic equivalent to see the size and dependency difference.

```bash
file ./main_static 2>/dev/null
ldd ./main_static 2>&1 | head -n 2
readelf -p .comment ./main_static 2>/dev/null | head -n 6
ls -lh ./main_static /bin/ls 2>/dev/null
```

A common mistake is assuming that a static binary needs no operating-system services at all; it still uses system calls. Another is treating static linking as automatically more secure; it removes loader attacks but complicates patching. A third is building static binaries against glibc and expecting perfect self-containment, whereas musl gives a cleaner result.

## Study path

See [[Dynamic-Linking]], [[Shared-Libraries]], [[System-Calls]], and [[GNU-and-Linux]] for the surrounding build and runtime model.

## Summary and further context

Static linking copies library code into the executable at build time, so the resulting file needs no shared libraries to run. It is a useful choice for rescue tools, minimal container images, and embedded systems, where a missing library would be fatal. The cost is a larger file, slower rebuilds, and a patching burden: a security fix to an embedded library must be rebuilt into every static binary that contains it.

Three points deserve emphasis. First, static does not mean independent of the operating system; the binary still uses system calls. Second, glibc static builds can still load runtime modules for some functions, so musl is preferred when true self-containment matters. Third, the security profile is mixed: loader-based injection attacks disappear, but vulnerability remediation becomes harder, and malware authors also favour static builds because they leave fewer dependency traces.

In a lab, record the compiler version, the source, and a checksum for any static binary you build or use. When you find an unexpected static executable on a system, identify its embedded library versions before trusting it. These habits connect this note to the supply-chain and reporting themes developed elsewhere in the series.

## References

- [ld(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ld.1.html) — GNU Binutils, current. Accessed 2026-11-25.
- [ar(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ar.1.html) — GNU Binutils, current. Accessed 2026-11-25.
- [file(1) — Linux manual page](https://man7.org/linux/man-pages/man1/file.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [GCC documentation: Link Options](https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html) — GNU Project, current. Accessed 2026-11-25.
- [musl libc](https://musl.libc.org/) — musl community, current. Accessed 2026-11-25.
- [The Linux Programming Interface](https://man7.org/tlpi/) — Michael Kerrisk, current. Accessed 2026-11-25.
