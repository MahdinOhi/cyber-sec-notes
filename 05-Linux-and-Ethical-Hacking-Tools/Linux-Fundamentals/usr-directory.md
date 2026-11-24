---
title: usr Directory
aliases:
  - /usr
  - User Programs Directory
  - Unix System Resources
tags:
  - linux
  - filesystem
  - fhs
  - software
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# usr Directory

> [!info]+ Key idea
>
> `/usr` is the largest part of a Linux installation and holds shareable, mostly read-only programs, libraries, documentation, and data installed by the distribution. On modern systems it also absorbs the traditional `/bin`, `/sbin`, and `/lib` directories through the merged-/usr design.

## Introduction

The name `/usr` is often explained as "user" or "Unix System Resources". Historically it was the place for user programs, as distinct from the essential commands in `/bin` and `/sbin`. Today the Filesystem Hierarchy Standard defines `/usr` as the second major hierarchy after `/`: it contains data that is shareable across machines and normally read-only. Shareable means the files do not depend on the host, so the same `/usr` tree could be mounted by many clients over the network. Read-only means it should not change during normal operation; changes come from package installation or upgrades.

This distinction explains why `/usr` is structured the way it is and why it is separated from `/etc`, which is host-specific, and from `/var`, which changes at runtime. This note walks through the `/usr` subdirectories, explains the merged-/usr layout, shows how to inspect installed software, and discusses the security consequences of a large shared tree. See [[Linux-Filesystem-Hierarchy]] for the overall map and [[bin-directory]], [[sbin-directory]], and [[etc-directory]] for related branches.

## Subdirectories of /usr

The FHS requires several subdirectories under `/usr`, and most distributions add more. The table summarises them.

| Path | Contents | Notes |
|---|---|---|
| `/usr/bin/` | User commands | Essential and non-essential programs |
| `/usr/sbin/` | System administration commands | Often not in a normal user's PATH |
| `/usr/lib/` | Libraries and architecture-dependent data | Shared objects, firmware, modules |
| `/usr/lib64/` | 64-bit libraries on some distributions | Not present everywhere |
| `/usr/include/` | C and C++ header files | Needed for compiling software |
| `/usr/share/` | Architecture-independent data | Man pages, icons, locales, documentation |
| `/usr/local/` | Software installed by the administrator | Takes precedence over distribution paths |
| `/usr/src/` | Source code, mainly kernel headers | Used for building modules |
| `/usr/libexec/` | Helper programs invoked by other programs | Common on Red Hat systems |
| `/usr/games/` | Games on some distributions | Optional |

Inspect the layout on your system:

```bash
ls -la /usr
du -h --max-depth=1 /usr 2>/dev/null | sort -rh
```

The second command shows which subdirectories consume the most space. `/usr/lib` and `/usr/share` are usually the largest. `du` is explained in [[Disk-Usage]].

### /usr/share

`/usr/share` holds data that does not depend on the machine's processor architecture. Man pages live in `/usr/share/man`, translations in `/usr/share/locale`, desktop icons in `/usr/share/icons`, and default configuration templates in `/usr/share/` subdirectories. Because this data is architecture-independent, it can be shared between machines of different CPU types in a network setup, which is one reason the FHS keeps it separate from `/usr/lib`.

### /usr/local

`/usr/local` is reserved for software the administrator installs without using the distribution's package manager. The FHS gives it its own subtree with `bin`, `lib`, and `share` directories. The key rule is that files in `/usr/local` must not overwrite files managed by the package manager, because the next upgrade could clobber them or vice versa. The directory is searched early in `PATH` on many systems so local binaries take precedence.

A common practical pattern is to compile a tool from source and install it under `/usr/local/bin` with `make install`. Before doing so, check whether a maintained package already exists; using the package manager gives you updates and security patches. The style guide for this domain prefers maintained libraries over hand-built copies.

## The Merged /usr Design

Older Unix and Linux systems kept essential commands in `/bin` and `/sbin` at the top level so that the machine could boot and repair itself even if `/usr` was on a separate partition that failed to mount. Over time the distinction became less useful: modern boot processes use an initramfs, and few systems separate `/usr` in a way that makes top-level binaries necessary.

Many distributions therefore adopted a merged layout. In this design:

- `/bin` is a symbolic link to `/usr/bin`.
- `/sbin` is a symbolic link to `/usr/sbin`.
- `/lib` is a symbolic link to `/usr/lib`.
- `/lib64` is a symbolic link to `/usr/lib64` where it exists.

Check your system:

```bash
ls -ld /bin /sbin /lib /lib64 2>/dev/null
readlink -f /bin
readlink -f /sbin
```

On Ubuntu 24.04 and current Fedora, these are symbolic links. On some embedded or minimal systems the directories may still be real. A script that assumes `ls -l /bin` shows a directory will break on a merged system, so use `readlink -f` when you need the physical path. See [[bin-directory]] and [[sbin-directory]] for the command directories themselves.

> [!note]+ Why the change matters
>
> The merged layout means that the "essential" and "non-essential" distinction is now mostly nominal. A compromise of `/usr/bin` affects commands that used to be in the protected top-level `/bin`. This is one reason immutable or verified `/usr` mounts are attractive in hardened systems.

## Inspecting Installed Software

A large part of system administration is finding out what is installed and where it came from. The following commands are read-only.

Identify which package owns a file:

```bash
dpkg -S /usr/bin/ls
```

On Red Hat-based systems:

```bash
rpm -qf /usr/bin/ls
```

List all files in a package:

```bash
dpkg -L coreutils | head -n 20
```

Find a command in the search path:

```bash
which python3
type -a python3
```

`which` reports the first match in `PATH`, while `type -a` reports all matches, including shell functions and aliases. Multiple matches matter because an attacker who can write to an earlier `PATH` directory can shadow a trusted command. See the planned Command Line notes in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` for `PATH` details.

Verify package integrity on Debian-based systems:

```bash
sudo debsums -c
```

`debsums` compares installed files with checksums recorded by the package manager. A modified file may indicate an administrator's change or a compromise. Install it with `sudo apt install debsums` if needed. On Red Hat systems use `rpm -Va`.

Check for files in `/usr` that do not belong to any package:

```bash
sudo dpkg -S /usr/bin/suspicious-tool 2>&1
```

The "no path found matching pattern" message means the file was installed outside the package manager, which deserves investigation. This is a simple but effective audit step.

## Security Analysis

`/usr` is trusted by nearly every process, which makes its integrity important.

- Binary replacement. If an attacker can write to `/usr/bin`, they can replace a trusted command with a malicious one. Because the directory is used by everyone, this is a powerful persistence and privilege technique.
- Library hijacking. Shared objects in `/usr/lib` are loaded by dynamically linked programs. Replacing or preloading a library can alter the behaviour of many applications at once. The `LD_PRELOAD` mechanism and dynamic linking are covered in the planned Dynamic-Linking note.
- PATH shadowing. A writable directory early in `PATH` lets an attacker intercept commands run by other users, particularly root. Combining a writable path with a scheduled task is a classic local privilege escalation route.
- Merged tree exposure. With `/bin` pointing into `/usr/bin`, the protection once implied by the top-level location is gone. Hardening focuses on making `/usr` read-only or verified.
- Supply chain. Packages come from repositories; if a repository is compromised or a weak signing key is used, malicious code arrives through the legitimate update path. Use official repositories and verify signatures.

Detection engineering for `/usr` centres on file-integrity monitoring, package checksum verification, and alerting on unexpected writes to binary and library directories. Remediation after a suspected compromise includes reinstalling affected packages from trusted media and, for serious incidents, rebuilding the host.

> [!important]+ Do not hand-edit managed files
>
> Changing a file under `/usr` that belongs to a package is usually undone at the next upgrade. Put local changes in `/etc` for configuration or `/usr/local` for software, and record them in your configuration management system.

## Advanced Topics

### Read-only and immutable /usr

Some hardened and embedded systems mount `/usr` read-only. This prevents both accidental and malicious changes to binaries and libraries. The cost is that updates require remounting read-write or replacing the whole image, which fits an immutable-infrastructure model. The mount options are discussed in [[Mounting]] and [[Filesystem-Security]].

### Overlay layers in containers

Container images are built from layers that look like a `/usr` tree. A container process sees a union of read-only image layers and a writable upper layer. Because the base layers are shared, a compromised container cannot normally change them for other containers. This is one reason containers can safely run many instances from one image. See [[Filesystem-Types]] for overlayfs.

### Architecture and multiarch

On Debian-based systems, multiarch support allows 32-bit and 64-bit libraries to coexist in directories such as `/usr/lib/i386-linux-gnu` and `/usr/lib/x86_64-linux-gnu`. The dynamic linker knows which paths to search. This matters when auditing library hijacking because there may be more than one copy of a library.

### /usr and the page cache

Because `/usr` is read-heavy, its contents are quickly cached in the page cache described in [[Linux-Filesystem-Hierarchy]]. Program startup after the first run is fast because the binaries and libraries are already in memory. This also means that a change to a binary on disk may not be seen by a running process until it restarts.

## Common Misconceptions

- "`/usr` stands only for user home directories." User homes live in `/home`; `/usr` holds programs and shared data.
- "`/bin` and `/usr/bin` are always different directories." On merged systems `/bin` is a symbolic link to `/usr/bin`.
- "`/usr` never changes." It changes during package upgrades, even though it is read-only during normal operation.
- "Installing to `/usr/bin` is the best way to add a tool." `/usr/local/bin` avoids conflicts with package-managed files.

## History and the Usrmerge Transition

The modern `/usr` layout is the result of a long transition. In early Unix, `/usr` was a separate area that held user accounts and programs while the minimal commands needed for boot stayed in `/` under `/bin` and `/sbin`. This mattered when `/usr` could be on a separate disk that was not mounted during recovery. The Filesystem Hierarchy Standard preserved that distinction, requiring a small set of essential commands at the top level.

Over time the practical reason for the split disappeared. Boot loaders and initramfs images provide their own minimal environment, and almost every system mounts `/usr` early. Maintaining two parallel sets of directories became a nuisance: package maintainers had to decide whether a binary was essential, and users were confused when a command appeared in one place but not the other. Distributions therefore agreed on a merged layout in which `/bin`, `/sbin`, `/lib`, and `/lib64` are symbolic links into `/usr`.

The transition had real consequences. Scripts that compared `/bin` and `/usr/bin` as different directories started to fail. Tools that hard-coded a physical path had to be updated. Security assumptions that treated top-level commands as specially protected became obsolete, because the files are now one shared tree. If you work with an older distribution or an embedded system that has not merged, check with `ls -ld /bin /usr/bin` before assuming either model.

## Worked Example: Installing Software Without Conflicts

A frequent mistake is installing a compiled program directly into `/usr/bin`, where a future package upgrade may overwrite or conflict with it. The supported approach is to use `/usr/local` for software outside the package manager.

```bash
mkdir -p ~/src && cd ~/src
curl -O https://example.org/tool-1.0.tar.gz
tar -xzf tool-1.0.tar.gz
cd tool-1.0
./configure --prefix=/usr/local
make
sudo make install
which tool
readlink -f "$(which tool)"
```

The `--prefix=/usr/local` option tells the build system to place binaries in `/usr/local/bin`, libraries under `/usr/local/lib`, and documentation under `/usr/local/share`. Because the package manager does not manage that tree, no upgrade will overwrite the files. The trade-off is that you must track and remove the software manually.

> [!note]+ Example URL
>
> The download address above is illustrative. Use the official project site for any real software and verify checksums or signatures before building. Never download tools from untrusted mirrors in a lab or production system.

Before building, check whether a maintained package exists. `apt search toolname` or `dnf search toolname` often finds one. A package gives you updates, dependency handling, and integration with security patching, which hand-built software lacks.

## Troubleshooting /usr Issues

When a command is missing, first determine whether the file exists at all:

```bash
find /usr/bin /usr/sbin /usr/local/bin -maxdepth 1 -name 'toolname' -ls 2>/dev/null
echo "$PATH"
```

If the file exists but the shell cannot find it, `PATH` is the cause. If it does not exist, the package may not be installed: `apt-file search bin/toolname` can identify the owning package on Debian-based systems.

When a program fails with a missing library error, use `ldd` to see which shared objects it expects and whether they resolve:

```bash
ldd /usr/bin/toolname 2>/dev/null
sudo ldconfig -p | grep 'libname'
```

A library in an unexpected location may indicate a local installation or a hijacking attempt. See [[bin-directory]] and the planned Dynamic-Linking note.

When a system appears to have two versions of the same program, check for hard links and symbolic links with `ls -li`. Different inode numbers mean separate files, while the same number means aliases. On merged systems, `/bin/tool` and `/usr/bin/tool` usually resolve to the same file.

## Shared /usr and Network Clients

The shareable nature of `/usr` is not merely academic. In a network setup, many diskless workstations or thin clients can mount the same read-only `/usr` tree from a server. Because the tree is static and does not contain host-specific data, every client can use it safely. Host-specific configuration stays in `/etc`, and changing data stays in `/var` and the user's home. This separation is exactly what the FHS intends.

The same idea appears in container images. An image layer is a shareable, read-only tree with programs and libraries, while each container adds a writable layer for its own state. When several containers start from one image, they share the lower layer without duplicating it. Understanding that `/usr` is the shareable part makes this design familiar rather than strange.

```bash
findmnt -no FSTYPE,OPTIONS -T /usr
```

A hardened server may show `/usr` mounted read-only. If that is the case, package installation requires remounting it read-write or rebuilding the image, which is a deliberate operational choice.

## Auditing /usr Integrity

Because every program depends on `/usr`, its integrity is a high-value check. Combine package verification with a filesystem baseline where possible.

```bash
sudo debsums -c 2>/dev/null
sudo dpkg -V 2>/dev/null
find /usr/bin /usr/sbin -maxdepth 1 -type f -perm /022 -printf '%m %p\n' 2>/dev/null
```

The first two commands compare installed files with package records on Debian-based systems. The third finds executables writable by group or other users, which can allow a user to replace a command. On Red Hat-based systems use `rpm -Va`.

Interpret results carefully. A locally installed tool under `/usr/local` will not appear in package verification by design. A modified file may be an intentional administrator change, but it should be recorded. In a security investigation, an unexpected change to a binary or shared library in `/usr` is a strong indicator of compromise, and the machine should be treated as untrusted until rebuilt from known media.

## Common Mistakes When Working in /usr

Three mistakes recur. The first is editing a configuration file in `/usr/share` expecting it to persist; a package upgrade overwrites it. The correct location for local configuration is `/etc`. The second is compiling software with a prefix of `/usr` and then losing track of which files belong to the build; use `/usr/local` instead. The third is assuming `/bin` is a real directory on a merged system; always use `readlink -f` when a script needs physical paths.

A fourth mistake is deleting files under `/usr/lib` to free space. Those files may be shared libraries required by programs, and removing them can break the system in subtle ways. Use the package manager to remove software, and consult `dpkg -S` or `rpm -qf` before changing any managed file.

## Summary

`/usr` is the shareable, mostly read-only half of the filesystem that contains installed programs, libraries, headers, and documentation. Its subdirectories separate architecture-dependent from architecture-independent data and reserve `/usr/local` for administrator-installed software. The modern merged layout folds the traditional top-level binary and library directories into `/usr`, which raises the value of integrity checks and read-only mounts.

## References

- [Filesystem Hierarchy Standard 3.0 — /usr](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03s19.html) — Linux Foundation, 2015. Accessed 2026-11-25.
- [man page: hier(7)](https://man7.org/linux/man-pages/man7/hier.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Debian Policy Manual — Filesystem Hierarchy](https://www.debian.org/doc/debian-policy/ch-opersys.html) — Debian Project, current. Accessed 2026-11-25.
- [Fedora Documentation — UsrMerge](https://fedoraproject.org/wiki/Features/UsrMerge) — Fedora Project, current. Accessed 2026-11-25.
- [man page: dpkg(1)](https://man7.org/linux/man-pages/man1/dpkg.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: debsums(1)](https://manpages.debian.org/testing/debsums/debsums.1.en.html) — Debian man-pages, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Hijack Execution Flow: Path Interception by PATH Order](https://attack.mitre.org/techniques/T1574/007/) — MITRE, current. Accessed 2026-11-25.
