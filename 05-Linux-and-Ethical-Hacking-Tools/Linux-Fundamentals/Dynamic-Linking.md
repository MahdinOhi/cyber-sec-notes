---
title: Dynamic Linking
aliases:
  - runtime linking
  - dynamic loader
tags:
  - linux
  - linking
  - internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Dynamic Linking

> [!info]+ Key idea
>
> Dynamic linking defers resolution of a program's library functions until load time or first use. The dynamic loader maps required shared objects, resolves symbols, and fills tables so calls reach the right code, which saves memory but adds a startup and security surface.

## What dynamic linking does

When a program is compiled with shared libraries, the executable contains references to functions whose addresses are not known yet. The linker records the names of needed libraries and the symbols it expects. At program startup, a small program called the dynamic loader reads this information, maps the libraries, and computes the addresses of the functions. This is dynamic linking.

The alternative is [[Static-Linking]], where all code is copied into the executable at build time. Dynamic linking produces smaller executables and allows libraries to be updated independently, at the cost of a dependency on the loader and the libraries being present at runtime.

## The startup sequence

The kernel's role ends once it has mapped the executable. The entry point of a dynamically linked program is actually the dynamic loader, not the program's `main`. The loader performs several steps before handing control over.

```mermaid
flowchart TD
    A["Kernel execve loads the ELF executable"]
    B["Kernel maps the dynamic loader and jumps to it"]
    C["Loader reads DT_NEEDED library names"]
    D["Loader searches paths and maps each library"]
    E["Loader relocates addresses and resolves symbols"]
    F["Loader runs initialization functions"]
    G["Loader jumps to the program entry point"]

    A --> B --> C --> D --> E --> F --> G
```

The diagram shows that the loader is a user-space program mapped by the kernel. It consults the cache and search paths described in [[Shared-Libraries]]. Relocation adjusts addresses in the program and libraries because they are loaded at unpredictable locations. Only after initialization functions run does the program's own code begin.

## ELF metadata the loader uses

An ELF executable contains several structures relevant to dynamic linking.

- The `.dynamic` section holds tags such as `DT_NEEDED`, which names required libraries, and `DT_SONAME`.
- The `.dynsym` section is the dynamic symbol table containing exported and imported symbol names.
- The `.dynstr` section holds the strings for symbol names.
- The `.rel` and `.rela` sections describe relocations, places where addresses must be filled in.
- The `.got` and `.plt` sections support indirect calls through the global offset table and procedure linkage table.

Tools such as `readelf` and `objdump` let you inspect these without executing the file, which is the safe choice for untrusted binaries.

```bash
# Show dynamic section entries including needed libraries
readelf -d /bin/ls | head -n 25

# Show imported dynamic symbols
readelf --dyn-syms /bin/ls | head -n 20

# Show relocations
readelf -r /bin/ls | head -n 15

# Show the interpreter, which is the dynamic loader path
readelf -l /bin/ls | grep -i interpreter
```

`readelf -d` prints the dynamic section, including `NEEDED` entries. `readelf --dyn-syms` shows the symbol table. `readelf -r` shows relocations. `readelf -l` with a grep for interpreter reveals the path of the loader, typically `/lib64/ld-linux-x86-64.so.2` on x86-64. These commands are read-only and safe on untrusted files.

## Lazy binding, PLT and GOT

Resolving every symbol at startup is slow, so most systems use lazy binding. The first time a program calls a library function, control goes through the procedure linkage table (PLT), which consults the global offset table (GOT). If the address is unresolved, the loader looks it up and fills the GOT entry; subsequent calls jump directly. The environment variable `LD_BIND_NOW` and the linker flag `-z now` force all symbols to be resolved at startup instead.

Lazy binding improves startup speed but has security consequences. Attackers have historically overwritten GOT entries to redirect calls, and lazy binding complicates some hardening schemes. Full relocation with read-only relocations, enabled by `-z relro -z now`, is a common defensive build option.

## LD_PRELOAD and interposition

The `LD_PRELOAD` environment variable names shared objects that the loader should load before all others. Because they come first, their symbols can override functions in later libraries. This is legitimate for debugging, compatibility shims, and testing, and it is also a well-known technique for hooking functions such as `open`, `read`, `malloc`, and authentication routines.

```bash
# Demonstrate LD_PRELOAD with a harmless library that prints on load
cat > preload_demo.c <<'EOF'
#define _GNU_SOURCE
#include <stdio.h>
__attribute__((constructor))
static void on_load(void) {
    fprintf(stderr, "preload demo loaded\n");
}
EOF
gcc -fPIC -shared preload_demo.c -o preload_demo.so
LD_PRELOAD=./preload_demo.so /bin/echo hello
rm -f preload_demo.c preload_demo.so
```

The constructor attribute runs the function when the library is loaded. The output line is written to standard error before `echo` prints its argument. This is a harmless demonstration in a lab directory; the same mechanism can hook security-sensitive functions, which is why privileged programs ignore `LD_PRELOAD`.

> [!warning]+ Authorized lab only
>
> Use interposition only on your own processes in a lab. Hooking functions in programs you do not own can violate policy and can break systems.

## Security analysis

Dynamic linking introduces several attack surfaces. A writable library path or a controlled `LD_LIBRARY_PATH` can lead to malicious library loading. `LD_PRELOAD` can override functions to bypass checks or capture data. GOT overwrite attacks redirect library calls. Because the loader runs before the program, vulnerabilities in the loader itself are high impact.

Defences include ignoring environment variables for privileged executables, avoiding writable entries in the loader path, building with full RELRO and bind-now, using address-space randomisation, verifying library integrity with package tools, and confining processes with mandatory access control. An analyst can inspect a running process's mapped libraries through `/proc/PID/maps` and compare against a baseline to detect unexpected injection.

## Detection and troubleshooting

```bash
# Show the loader search trace for a program
LD_DEBUG=libs /bin/echo debug 2>&1 | head -n 20

# Show preload and search path variables in the environment
env | grep -E 'LD_PRELOAD|LD_LIBRARY_PATH' || true

# Verify that a privileged program ignores these variables
sudo env LD_PRELOAD=/tmp/evil.so /bin/id 2>&1 | head -n 5
```

`LD_DEBUG=libs` makes the loader report its search and mapping decisions, which is useful for diagnosing missing libraries. Checking the environment reveals whether injection variables are set. Running a privileged command with a preload attempts to demonstrate that the loader ignores such variables for security; the exact message varies. Do not create an actual malicious library; use a harmless stub if you test this.

## Advanced topics

The `dlopen`, `dlsym`, and `dlclose` family loads libraries at runtime and looks up symbols by name, enabling plugins. Symbol versioning lets multiple implementations coexist. The `audit` interface allows audit libraries to observe loads. Static position-independent executables and fully static binaries avoid the loader entirely, trading flexibility for a larger file. Alternatives such as musl implement the same ideas with different details.

## Common misconceptions

A common misconception is that dynamic linking happens at compile time; it happens at load time or first call. Another is that `LD_PRELOAD` requires root; it works for ordinary user processes, which is why it is both useful and dangerous. A third is that the kernel performs symbol resolution; it does not, the loader does.

## Related notes

See [[Shared-Libraries]], [[Static-Linking]], [[Processes]], [[Memory-Management]], [[System-Calls]], and [[GNU-and-Linux]].

## Relocations and why they happen

A program and its libraries cannot know their load addresses in advance, so references to global data and functions must be adjusted after mapping. These adjustments are relocations. The linker records relocation entries in the executable and shared objects, and the dynamic loader processes them at startup. Some relocations write an absolute address into a data slot, while others fill entries in the global offset table.

Two build options change how much relocation happens. Full relocation with read-only relocations, enabled by `-Wl,-z,relro,-z,now`, processes everything at startup and then marks the tables read-only. Lazy binding, the default on many systems, defers function resolution until first use and leaves some tables writable. The first is slower to start but harder to attack; the second is faster but exposes writable function pointers.

```bash
# Inspect relocation and protection flags of a binary
readelf -d /bin/ls 2>/dev/null | grep -Ei 'RELRO|BIND_NOW|FLAGS'

# Show the count of relocation entries
readelf -r /bin/ls 2>/dev/null | grep -c 'R_X86_64' || true
```

`readelf -d` shows whether full RELRO and bind-now are set. Counting relocation entries gives a sense of how much work the loader performs. These checks are useful when comparing a hardened build with a default one.

## Symbol lookup scope and interposition

When resolving a symbol, the loader searches a scope that normally starts with the executable, then preloaded objects, then needed libraries in order. This means a definition in the executable can override one in a library, and a preloaded object can override both. Interposition is the name for this behaviour. It is used for tracing, for compatibility shims, and for testing, and it is also the basis of library-based hooking attacks.

```bash
# List the dynamic dependencies in load order
ldd /bin/ls

# Show symbols defined by the executable that could interpose
readelf --dyn-syms /bin/ls 2>/dev/null | awk '$4 == "FUNC" && $7 != "UND" {print $8}' | head -n 10
```

`ldd` shows the dependency list, which approximates search order. The `awk` command lists defined functions that could interpose on libraries. A privileged program should avoid exporting symbols that could be abused, and should ignore preload variables.

## Runtime loading with dlopen

A program can load a shared object during execution with `dlopen`, look up a symbol with `dlsym`, and unload it with `dlclose`. This is how plugins work. The library can be given a full path or a name searched through the usual paths. A full path is safer because it removes ambiguity, but it requires the program to trust where the path came from.

```c
#include <dlfcn.h>
#include <stdio.h>

int main(void) {
    void *handle = dlopen("libm.so.6", RTLD_LAZY);
    if (!handle) { fprintf(stderr, "%s\n", dlerror()); return 1; }
    double (*cosine)(double) = dlsym(handle, "cos");
    if (cosine) printf("cos(0)=%.1f\n", cosine(0.0));
    dlclose(handle);
    return 0;
}
```

This program loads the mathematics library at runtime and calls `cos` through a function pointer obtained with `dlsym`. Compile with `gcc dlopen_demo.c -o dlopen_demo -ldl`. It illustrates the plugin mechanism in a few lines.

## Summary and study path

Dynamic linking defers binding to load time or first use, using the loader, relocations, symbol tables, and lazy binding. Its flexibility creates an injection surface through search paths, preloading, and interposition. Continue with [[Shared-Libraries]], [[Static-Linking]], [[Processes]], and [[Memory-Management]].

## The loader's initialization and finalization work

Beyond mapping libraries and resolving symbols, the loader runs initialization functions in a defined order. Constructors in shared objects run before the program's `main`, and destructors run after it exits. The order follows dependency relationships, so a library's dependencies are initialized before the library itself. This is why a global object in a library can rely on its dependencies being ready.

```c
/* init_demo.c: constructor and destructor functions */
#include <stdio.h>
__attribute__((constructor)) static void start(void) { puts("library constructor"); }
__attribute__((destructor)) static void stop(void) { puts("library destructor"); }
```

Building this as a shared object and preloading it with `LD_PRELOAD` makes the constructor run before the program's first instruction. This is the same mechanism used by profiling tools and by some instrumentation frameworks. It also explains why running an untrusted library can execute code even if no symbol from it is ever called.

## The dynamic section in detail

The `.dynamic` section is an array of tags and values that the loader interprets. Important tags include NEEDED for dependencies, SONAME for the library's own name, RPATH and RUNPATH for embedded search paths, SYMTAB and STRTAB for symbol information, RELA and REL for relocations, JMPREL for the lazy binding table, and PLTGOT for the global offset table. Reading it is the most direct way to understand what the loader will do.

```bash
readelf -d /bin/ls | head -n 30
readelf -S /bin/ls | grep -E 'dynsym|dynstr|rela|plt|got' | head -n 10
```

The first command lists dynamic tags, and the second lists relevant sections. Comparing a default build with one using `-z relro -z now` shows how build options change the entries and segment protections.

## Lazy binding and GOT overwrite attacks

With lazy binding, a call to a library function goes through the procedure linkage table. On the first call the entry jumps to a resolver that looks up the symbol and writes its address into the global offset table. Later calls jump directly. The writable global offset table is therefore a target: if an attacker can overwrite a function pointer there, the next call to that function runs attacker-chosen code.

Full RELRO with bind-now resolves every symbol at startup and then marks the tables read-only, removing this target. The cost is a slower start, which is why some programs still use lazy binding.

```bash
# Compare RELRO status of two binaries if available
readelf -l /bin/ls 2>/dev/null | grep -i GNU_RELRO || true
readelf -d /bin/ls 2>/dev/null | grep -i BIND_NOW || true
```

A GNU_RELRO segment with BIND_NOW indicates full protection. A GNU_RELRO segment without BIND_NOW indicates partial protection, where some tables remain writable.

## Auditing and tracing loads

The loader provides a debugging interface that reports its decisions, and the dynamic audit interface allows libraries to observe loads. These facilities are useful for diagnosing why a program picks a particular library and for detecting suspicious loading behaviour in a controlled environment.

```bash
# Trace library search and resolution for a trusted program
LD_DEBUG=libs,versions /bin/echo audit_demo 2>&1 | head -n 30

# Show the loader's own path
readelf -l /bin/ls 2>/dev/null | grep -i interpreter
```

The output names each attempted path and the chosen file. For a program you do not trust, prefer `readelf` inspection over executing it, because loading can run constructors.

## Security analysis continued

The loader runs before the program's security checks, so its configuration is part of the trusted computing base. Environment variables, embedded paths, and the cache all influence which code runs. A privileged executable must ignore untrusted environment input; distributions enforce this for set-user-identifier programs. Embedded runpaths pointing to writable directories are a defect. Full RELRO, bind-now, and symbol visibility restrictions reduce the post-load attack surface.

In an authorized lab, build two versions of a small program with different linker options and inspect their dynamic sections and protections. Then create a harmless preload library and observe which environment variables affect an ordinary process versus a privileged one. Record the exact commands and outputs as evidence.

## Summary continued

Dynamic linking relies on the loader, relocations, symbol scope, and lazy binding to connect programs to libraries at runtime. Its flexibility creates a meaningful attack surface around search paths, preloading, and writable tables. Continue with [[Shared-Libraries]], [[Static-Linking]], [[Processes]], and [[Memory-Management]].

## References

- [ld.so(8) — Linux manual page](https://man7.org/linux/man-pages/man8/ld.so.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [elf(5) — Linux manual page](https://man7.org/linux/man-pages/man5/elf.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [readelf(1) — Linux manual page](https://man7.org/linux/man-pages/man1/readelf.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [GCC documentation: Link Options](https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html) — GNU Project, current. Accessed 2026-11-25.
- [Oracle: Dynamic Linking Guide](https://docs.oracle.com/cd/E23824_01/html/819-0690/chapter6-54811.html) — Oracle, current. Accessed 2026-11-25.
- [The Linux Programming Interface](https://man7.org/tlpi/) — Michael Kerrisk, current. Accessed 2026-11-25.
