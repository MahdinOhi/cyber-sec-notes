---
title: GNU and Linux
aliases:
  - GNU/Linux
  - GNU project and Linux
tags:
  - linux
  - gnu
  - open-source
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# GNU and Linux

> [!info]+ Key idea
>
> A working Linux operating system is a combination: the Linux kernel manages hardware, while the GNU project supplies the shell, C library, compiler, and core utilities. This is why the accurate name for the complete system is GNU/Linux.

## Two projects, one system

When someone says they "use Linux," they usually mean a full operating system such as Ubuntu, Debian, or Fedora. That system has two distinct origins. The kernel comes from the Linux kernel project, started by Linus Torvalds in 1991. Most of the programs that surround it come from the GNU project, started by Richard Stallman in 1983. GNU is a recursive acronym standing for "GNU is Not Unix," a humorous way of saying that GNU is Unix-compatible but is not Unix and contains no Unix code.

The GNU project's goal was to build a complete operating system made entirely of free software. By the time Linux appeared, GNU had already produced a C compiler, a C library, a shell, a debugger, an editor, and the core command-line utilities. What it lacked was a kernel. Linux supplied that missing piece. The combination was, in a very real sense, the first complete free operating system.

## Why the distinction matters

The names are not merely a matter of preference. They describe different components with different maintainers, licences, and roles. Confusing them leads to wrong conclusions in security work. For example, a bug in `bash` is a GNU bug, not a kernel bug; a bug in `fork` is a kernel bug. The fix comes from different projects and reaches users through different channels. When you read a security advisory, knowing whether it concerns the kernel or a GNU utility tells you what to patch and where to look for the fix.

> [!note]+ Terminology in this textbook
>
> This vault uses "Linux" as the common, short name for the whole operating system because that is how documentation and tools refer to it. Where precision matters, such as in a security advisory, the note names the exact component.

## The GNU components you use every day

The following GNU components are present on nearly every Linux system.

- GNU Bash, the Bourne Again Shell, is the default interactive shell on many distributions. It interprets commands, expands variables, manages pipelines, and runs scripts.
- GNU Coreutils is a package containing over a hundred small utilities including `ls`, `cat`, `cp`, `mv`, `rm`, `echo`, `date`, `sort`, `grep` is actually from GNU grep, and `head`. These implement the Unix philosophy of small, composable tools.
- GNU C Library, called glibc, is the standard C library on most Linux distributions. It provides functions such as `printf`, `malloc`, `open`, and `read`, and is the layer that wraps system calls.
- GCC, the GNU Compiler Collection, compiles C, C++, and other languages. It is used to build the kernel and most system software.
- GNU Emacs is an editor, and GNU Make is a build automation tool.
- GNU binutils provides tools such as `ld` (the linker) and `objdump` (for inspecting binaries).

On a minimal system, an alternative C library called musl and an alternative core utilities set called BusyBox may replace the GNU versions. Alpine Linux uses musl and BusyBox, which is one reason it is small. The linking notes later in this module explain how glibc is used at runtime.

## A quick verification on a live system

```bash
# Identify the shell and its version
echo "$SHELL"
bash --version | head -n 1

# Identify the C library
ldd --version | head -n 1

# See the linker used to start a program
ls -l /lib64/ld-linux-x86-64.so.2 2>/dev/null || true

# Show coreutils version
ls --version | head -n 1
```

The `echo "$SHELL"` command prints the path to your login shell. `bash --version` prints the shell version. `ldd --version` reports the C library version on glibc systems; on musl systems the command reports musl instead. The `ls -l` of the dynamic loader shows that a compiled program is launched by a separate loader program, which is covered in [[Dynamic-Linking]]. `ls --version` confirms that the installed `ls` is the GNU version.

> [!warning]+ Illustrative output
>
> Versions differ between distributions. The commands are stable; the printed versions are not. Record your own lab output and state the VM version in any report.

## The GNU General Public License

GNU software is released under the GNU General Public License, abbreviated GPL. The central idea is copyleft: you may use, modify, and redistribute the software, but if you distribute a modified version, you must make the corresponding source available under the same licence. This is different from permissive licences such as BSD or MIT, which allow redistribution without sharing source.

The Linux kernel is released under GPL version 2. In 1992 Linus Torvalds relicensed it from a restrictive licence to GPLv2, a decision that allowed the kernel and GNU tools to be distributed together as one free system. The GNU tools use various GPL versions, and some GNU libraries use the Lesser General Public License, abbreviated LGPL, which permits linking from non-free programs under conditions. These licensing ideas are developed in [[Open-Source-Software]].

> [!important]+ Licensing and security work
>
> Licence terms do not restrict authorized security testing, but they do affect how you may redistribute modified tools. If you modify a GPL tool during a lab, you do not have to publish it unless you distribute it. When in doubt, keep modifications inside your lab.

## GNU tools as security tooling

The Unix philosophy that GNU tools inherit, where each program does one thing and programs connect through text streams, is exactly what makes them useful in analysis. A few real examples:

```bash
# List listening sockets, then show only established SSH connections
ss -tunap | grep ESTAB | grep ':22'

# Count failed login lines in a log file
grep -c 'Failed password' /var/log/auth.log 2>/dev/null || true

# Combine several small tools to find large files
du -ah /var 2>/dev/null | sort -h | tail -n 10
```

The first pipeline uses `ss` to list sockets and `grep` to filter the text. The second counts matching lines in an authentication log, a common task when investigating brute-force attempts. The third combines `du`, `sort`, and `tail` to find the largest files under `/var`, useful when a log fills a disk. Each tool is simple; the combination is powerful. None of these are kernel features; they are user-space programs reading text produced by the kernel or by services.

## Common misconceptions

A frequent misconception is that GNU was written after Linux and depends on it. The opposite is true: GNU predates Linux by eight years. Another is that all Linux tools are GNU tools; many are not, including `ssh` from OpenSSH and the systemd service manager. A third is that the GPL means software cannot be sold; the licence permits selling copies, provided recipients receive the source rights.

## Current status

The GNU project continues to maintain its core packages, with regular releases of glibc, GCC, Bash, and Coreutils. Some GNU components have been replaced by alternatives in particular distributions, but GNU tools remain the default on Ubuntu, Debian, Fedora, and most server distributions. The Linux kernel and GNU packages are developed independently and released on independent schedules.

## Related notes

See [[History-of-Unix-and-Linux]], [[Open-Source-Software]], [[Linux-Kernel]], [[Linux-Distributions]], and the linking notes [[Shared-Libraries]] and [[Dynamic-Linking]].

## How the pieces fit at startup

When a machine boots, the handoff between kernel and GNU user space is visible. The kernel starts an init process, which is usually systemd rather than a GNU program, but almost everything it starts is GNU or uses the GNU C library. A login shell is typically GNU Bash. When you type a command, Bash uses library functions to parse the line, then calls `fork` and `execve` through the C library. The program that runs is usually linked against glibc, and its standard output passes through library buffering before `write` reaches the kernel.

This chain means a bug can be located by identifying which component misbehaved. A wrong expansion of a wildcard is a shell behaviour. A wrong result from a string function is a library behaviour. A permission denial is a kernel decision communicated through the library. Security advisories follow the same split: a CVE in Bash, a CVE in glibc, and a CVE in the kernel each require different patching.

```bash
# Identify each component in the startup chain
ps -p 1 -o comm=
echo "$SHELL"
ls -l /lib/x86_64-linux-gnu/libc.so.6 2>/dev/null || ls -l /lib64/libc.so.6 2>/dev/null
readelf -l /bin/ls 2>/dev/null | grep -i interpreter

# See the libraries actually mapped by a running shell
grep -E 'libc\.so|ld-linux' /proc/self/maps | head -n 5
```

The commands show process 1, the login shell, the C library file, the interpreter recorded in a binary, and the library mappings in the current process. Together they make the abstract chain concrete.

## The GNU tool philosophy in security work

The Unix and GNU philosophy of small composable tools is more than nostalgia; it is a practical security advantage. A tool that does one thing has a smaller code base, which means fewer bugs and easier review. Text output can be inspected, logged, and parsed by independent tools. A pipeline lets an analyst combine a discovery tool, a filter, and a formatter without writing new software.

Consider a typical triage task on a lab VM.

```bash
# Find recently modified configuration files, then inspect their permissions
find /etc -type f -mmin -60 2>/dev/null | sort | head -n 20

# Count listening sockets per state
ss -tan 2>/dev/null | awk 'NR>1 {print $1}' | sort | uniq -c | sort -rn

# List set-user-identifier programs for a privilege baseline
find /usr/bin -perm -4000 -type f 2>/dev/null | sort | head -n 20
```

The first pipeline uses `find`, `sort`, and `head`. The second uses `ss`, `awk`, `sort`, and `uniq`. The third uses `find` to locate SUID programs, a classic privilege-escalation check. None of these require a special security product; they are ordinary GNU and system utilities combined through text.

> [!note]+ Parsing caution
>
> Text pipelines are convenient but fragile when filenames contain spaces or newlines. For robust scripts, use null-delimited output with `find -print0` and `xargs -0`, or use a structured format such as JSON with a proper parser.

## Licences of common GNU packages

GNU packages do not all use the same licence. The kernel is GPL version 2. Bash, Coreutils, and GCC are generally GPL version 3 or later, depending on the release. The GNU C library uses the GNU Lesser General Public License, which permits linking from programs that are not GPL. This distinction explains why a proprietary application can link against glibc without being required to release its own source.

The practical implication for a learner is modest but real. You may study, modify, and redistribute these tools under their licences, and you must preserve notices when you do. During a lab, modifications remain private unless you distribute them. When you publish a script or a tool based on GPL code, check the licence obligations first.

## Common misconceptions continued

It is sometimes claimed that GNU tools are slower or less capable than proprietary equivalents. For system administration and security analysis, the opposite is often true because the tools are scriptable and transparent. Another misconception is that the GNU project still lacks a kernel; it does, but Linux fills that role, and the combination is complete. A third is that the name GNU/Linux is a political statement about naming rather than a technical description; it names two distinct bodies of work that together form the operating system.

## Current status continued

GNU components remain actively maintained. glibc, GCC, Bash, and Coreutils publish regular releases, and security fixes are coordinated with distributions. Most mainstream Linux systems still use the GNU toolchain by default, while niche systems use musl and BusyBox. The security community depends on this continuity because many tools assume GNU behaviour in their build scripts.

## The GNU build toolchain

When you install software from source, you meet several GNU tools in sequence. A source package contains a `configure` script generated by the GNU Autotools family. Running it checks the system for compilers, libraries, and headers, then writes a Makefile tailored to the machine. Running `make` compiles the source according to that Makefile, and `make install` copies the results into system directories. The compiler is usually GCC, and the linker is `ld` from GNU binutils.

This chain explains several things a security learner will encounter. A configure failure usually means a missing development package, because headers are needed to compile against a library. A link failure usually means a library is present at runtime but not available at build time, which is why separate development packages exist. Reproducible builds require fixing versions of all these tools, which is why distributions prefer to build packages in a controlled environment rather than on user machines.

```bash
# See which compiler and make are installed
gcc --version | head -n 1
make --version | head -n 1

# Inspect a program's build metadata if present
readelf -p .comment /bin/ls 2>/dev/null | head -n 10

# Show linker-related tools available
command -v ld objdump readelf strip
```

`readelf -p .comment` often reveals the compiler version used to build a binary, which is useful when comparing a local build with a distributed one. The final command lists the binutils tools used to build and inspect executables.

## Shell features worth knowing early

Bash provides several features that are easy to overlook and that appear constantly in security workflows.

- Globbing expands patterns such as `*.log` into matching pathnames before a command runs.
- Quoting controls expansion. Single quotes prevent all expansion, while double quotes allow variable expansion but suppress word splitting and globbing.
- Command substitution with `$(...)` inserts the output of a command into another command line.
- Variables hold text and are expanded with a dollar sign. Environment variables are exported so child processes inherit them.
- Exit status from the previous command is available as `$?`.
- Job control with `&`, `jobs`, `fg`, and `bg` manages background work.

```bash
# Illustrate quoting and expansion in the lab
lab_value='hello world'
echo "$lab_value"
echo '$lab_value'
echo "$(echo nested)"

# Show how globbing expands before the command runs
printf '%s\n' /etc/host* 2>/dev/null | head -n 5
```

The three `echo` lines show double quotes expanding the variable, single quotes preserving the literal text, and command substitution inserting output. The glob example expands to matching files under `/etc`. These behaviours are implemented by the shell in user space and do not require kernel involvement until the command is started.

## Man pages and documentation culture

GNU and Unix documentation is maintained as manual pages, grouped into sections. Section 1 covers commands, section 2 covers system calls, section 3 covers library functions, section 5 covers file formats, and section 8 covers administration commands. The `man` command displays them, and `apropos` searches by keyword.

```bash
man 2 fork | head -n 20
man 5 proc | head -n 20
apropos 'file descriptor' | head -n 10
```

`man 2 fork` shows the system-call manual page, `man 5 proc` shows the proc filesystem format, and `apropos` finds related pages. Learning to read these pages is more valuable than memorising command flags, because the pages are authoritative and installed on the system you are working on. Many notes in this series cite man pages for exactly that reason.

## Current status continued

The GNU toolchain remains the default on mainstream Linux systems and is maintained by the Free Software Foundation and contributing communities. Some components have been replaced in minimal systems, but the skills described here transfer because the interfaces are standard. Whether you work on Ubuntu, Debian, Fedora, or a security distribution, the same shell expansions, libraries, and documentation conventions apply.

## References

- [GNU Operating System: About the GNU Project](https://www.gnu.org/gnu/about-gnu.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [The GNU Manifesto](https://www.gnu.org/gnulist/manifesto.html) — Richard Stallman, 1985. Accessed 2026-11-25.
- [GNU General Public License version 2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html) — Free Software Foundation, 1991. Accessed 2026-11-25.
- [GNU C Library documentation](https://www.gnu.org/software/libc/manual/) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/) — Free Software Foundation, current. Accessed 2026-11-25.
- [Linux Kernel Archives](https://www.kernel.org/) — Linux kernel community, current. Accessed 2026-11-25.
