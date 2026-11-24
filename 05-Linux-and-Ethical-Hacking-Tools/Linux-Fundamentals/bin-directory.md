---
title: bin Directory
aliases:
  - /bin
  - User Binaries Directory
tags:
  - linux
  - filesystem
  - fhs
  - commands
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# bin Directory

> [!info]+ Key idea
>
> `/bin` contains the essential command binaries that Linux needs to boot and operate in single-user mode, and on modern distributions it is usually a symbolic link to `/usr/bin`. Understanding its role, its PATH position, and the security of command lookup is fundamental to using and defending a Linux system.

## Introduction

Type `ls`, `cat`, `cp`, or `bash` and the shell almost always runs a program from `/bin` or its modern equivalent. Historically `/bin` held the essential utilities needed to boot the system and repair it when nothing else was mounted: a shell, file manipulation tools, and core commands shared by all users. The Filesystem Hierarchy Standard still defines `/bin` this way, requiring commands such as `cat`, `chgrp`, `chmod`, `cp`, `date`, `ls`, `mkdir`, `mv`, `rm`, and `sh` to be present.

On current distributions the directory is typically a symbolic link to `/usr/bin`, so the files physically live in `/usr`. This merged layout is described in [[usr-directory]]. The name and the role remain useful because scripts and documentation still refer to `/bin`.

This note explains what "essential" means, how command lookup works through `PATH`, how `/bin` relates to `/usr/bin` and `/sbin`, and what security issues arise when commands can be shadowed or replaced. For the other command directory see [[sbin-directory]].

## Essential Commands and Why They Are Separate

The original reason for a separate `/bin` was reliability. Before initramfs and modern boot systems, if the partition holding `/usr` failed to mount, an administrator still needed a shell and basic tools at the root level to diagnose and fix the problem. The FHS captures this by defining `/bin` as holding commands that are:

- Needed in single-user mode, which is a minimal boot state used for repair.
- Usable by all users, not only the administrator.
- Required to bring the system up before other filesystems are mounted.

Examples include `sh` for a shell, `ls` and `cat` for inspection, `cp`, `mv`, and `rm` for file work, `mount` for attaching filesystems, and `login` for authentication. Administrative-only tools were placed in `/sbin`, discussed in [[sbin-directory]].

Check what is actually present and where it points:

```bash
ls -ld /bin
readlink -f /bin
ls /bin | head -n 20
```

On Ubuntu 24.04 the first command shows a symbolic link to `usr/bin`, and `readlink -f` resolves to `/usr/bin`. The listing then shows the same programs as `/usr/bin`. On a system where `/bin` is a real directory, the listing is smaller and contains only the essential set.

> [!note]+ Single-user mode today
>
> Modern systems use an initramfs that contains a minimal set of tools for early boot, so the practical need for a separate `/bin` is reduced. This is why merging was safe for most distributions.

## How Command Lookup Works

When you type a command name with no slash, the shell searches a colon-separated list of directories stored in the `PATH` environment variable. It tries each directory in order and runs the first executable file it finds. Inspect it with:

```bash
echo "$PATH"
```

A typical user path on Ubuntu might be `/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`. Notice that `/usr/local/bin` comes before `/usr/bin`, which lets locally installed programs take precedence. The root user's path may include `/usr/local/sbin` and `/usr/sbin` so administrative commands are reachable.

Find which file a command resolves to:

```bash
which ls
type -a ls
command -v ls
```

`which` searches `PATH` and reports the first match. `type -a` reports every match and also identifies shell builtins, functions, and aliases. `command -v` is the portable POSIX way to find what would be executed. These differences matter when debugging why a command behaves unexpectedly.

See the full detail of a resolved command:

```bash
ls -l "$(which ls)"
file "$(which ls)"
stat -c '%a %U %G %s %n' "$(which ls)"
```

`file` reports the binary format, and `stat` shows mode, owner, group, and size. On a typical system `/usr/bin/ls` is owned by root with mode `755`.

## PATH and Security

Command lookup is a security-sensitive process because the shell trusts the first match it finds. If an attacker can place a file in a directory that appears early in `PATH`, they can intercept commands run by other users, including root. This is called PATH hijacking or path interception.

A classic scenario looks like this: a script run as root calls `cp` without an absolute path, and the script's `PATH` includes a directory writable by an unprivileged user. The attacker creates a fake `cp` in that directory that runs their commands. When the privileged script executes `cp`, the fake program runs with root privileges.

Key defences include:

- Never include the current directory `.` in `PATH`, especially for privileged scripts.
- Use absolute paths such as `/usr/bin/cp` in scripts that run with elevated privileges.
- Set a known, minimal `PATH` at the start of privileged scripts.
- Ensure directories in `PATH` are not writable by untrusted users.
- Keep `/usr/bin` and `/bin` owned by root and not group- or world-writable.

Audit PATH directories for unsafe permissions in a lab:

```bash
echo "$PATH" | tr ':' '\n' | while read -r dir; do
  [ -d "$dir" ] && stat -c '%A %U %G %n' "$dir"
done
```

This splits `PATH` into lines, iterates over each directory, and prints its permissions and owner. Look for directories writable by group or other users. The `tr` command translates characters, and the loop is basic Bash covered in the planned scripting notes.

Audit the binary directories themselves:

```bash
stat -c '%a %U %G %n' /usr/bin /bin /usr/sbin /sbin
find /usr/bin -maxdepth 1 -type f -perm /022 -printf '%m %p\n' 2>/dev/null
```

The first command shows modes and owners; the second finds files with group-write or other-write bits set. Any writable command binary is a serious finding. See [[Filesystem-Permissions]] for how the permission bits work.

> [!warning]+ Use dummy scripts in a lab
>
> If you experiment with PATH hijacking, do it inside a disposable virtual machine with a harmless command such as `echo` and a dummy script. Never place a shadowing program on a shared or production system, and never use real credentials.

## Practical: Working with /bin

The following commands are read-only.

List essential commands and count them:

```bash
ls /bin | wc -l
```

Check whether a command exists and is executable:

```bash
test -x /bin/bash && echo 'bash is present and executable'
```

Compare the real and apparent paths of a command:

```bash
ls -l /bin/sh
readlink -f /bin/sh
```

On Debian-based systems `/bin/sh` is usually a symbolic link to `dash`, a small POSIX shell, while interactive login shells use `bash`. On Red Hat-based systems `/bin/sh` often links to `bash` running in POSIX mode. Scripts that assume `sh` is `bash` can break across distributions, which is why portable scripts use POSIX syntax.

Inspect the dynamic libraries a command uses:

```bash
ldd /bin/ls
```

`ldd` lists shared libraries and their resolved paths. It reveals where a command gets its code beyond the binary itself, which matters for library hijacking analysis. The planned Shared-Libraries and Dynamic-Linking notes cover this in depth.

Verify a binary's package and integrity:

```bash
dpkg -S /bin/ls
sudo debsums /bin/ls
```

On Red Hat systems use `rpm -qf /bin/ls` and `rpm -V coreutils`. These commands confirm that the file came from a trusted package and has not been modified.

## Security Analysis

`/bin` and its modern location `/usr/bin` are high-value targets.

- Command replacement. An attacker who can write to the directory can replace a trusted binary with a backdoor. Because everyone uses these commands, the effect is immediate and broad.
- PATH interception. A writable directory earlier in `PATH` can shadow trusted commands, as described above.
- Symbolic link manipulation. If an attacker can replace a binary with a symbolic link to a file they control, execution of the command runs their code. See [[Symbolic-Links]].
- Setuid commands. Some binaries in the command directories carry the setuid or setgid bit. These run with elevated privileges and are a major audit focus. See [[SUID]] and [[SGID]].
- Supply chain integrity. Packages are the normal source of these binaries, so repository signing and checksum verification matter. `debsums` and `rpm -V` are practical checks.

Detection engineering includes file-integrity monitoring on `/usr/bin`, alerting on writes by unexpected processes, and checking running processes whose executable path is outside the trusted directories. Remediation after a suspected change includes reinstalling the affected package and, for serious incidents, rebuilding the host.

> [!important]+ Absolute paths are your friend
>
> In privileged automation, calling `/usr/bin/cp` instead of `cp` removes an entire class of PATH attacks. It is a small change with a large security benefit.

## Advanced Topics

### /bin/sh and the shell song and dance

The symbolic link chain for `/bin/sh` varies by distribution and has security implications. A script with a `#!/bin/sh` shebang runs under the POSIX shell, which on Debian is `dash`. Dash is deliberately small and lacks features such as arrays, so a script written for bash that uses those features fails. Use `#!/usr/bin/env bash` when you specifically need bash, or stick to POSIX syntax for portability.

### Static versus dynamically linked binaries

Most commands in `/bin` are dynamically linked, meaning they load shared libraries at runtime. A few are static, carrying all their code in one file. Dynamic linking saves space and allows library updates to fix bugs across many programs, but it creates a dependency on library paths and loaders. Static binaries are simpler to deploy but larger and must be rebuilt when a library vulnerability is fixed.

### The initramfs copy of essential tools

The initramfs contains its own copy of essential commands needed before the real root is mounted. A change to `/usr/bin` may not affect the initramfs copy until it is regenerated with `update-initramfs` or `dracut`. This matters when debugging boot failures and when assessing how long a compromised binary might persist.

## Common Misconceptions

- "`/bin` always contains the binaries." On merged systems it is a symbolic link to `/usr/bin`.
- "Everything in `/bin` is essential." The FHS defines a specific essential subset; merged systems place all user commands there.
- "The shell ignores `PATH` when you type a command." It searches `PATH` unless you give a path with a slash.
- "`/bin` and `/sbin` hold the same kind of tools." `/sbin` is for administrative commands, covered in [[sbin-directory]].

## The Evolution of Command Lookup

The way a shell finds commands has been stable for decades but is often misunderstood. Early shells searched a fixed list of directories. Modern shells use the `PATH` environment variable, which is inherited from the login session and can be changed by scripts. The shell reads `PATH` at the time it resolves a command, so a change made earlier in a script affects later lookups.

Hashing adds a wrinkle. Bash caches the resolved path of each command it has run, so installing a new program earlier in `PATH` may not take effect until the hash table is cleared:

```bash
hash -l
hash -r
type -a toolname
```

`hash -l` lists cached commands and `hash -r` clears the cache. This explains a classic puzzle where a newly installed tool appears not to exist even though `ls` shows it. Starting a new shell also clears the cache.

Command resolution also distinguishes builtins, functions, aliases, and external programs. Bash checks aliases and functions before searching `PATH`, which is why an alias can shadow a real command:

```bash
type -a ls
unalias ls 2>/dev/null
```

When diagnosing surprising behaviour, `type -a` is more informative than `which` because it shows every match and its kind. Security-sensitive scripts can bypass aliases and functions with `command` or by giving an absolute path.

## Worked Example: Securing a Privileged Script

A script that runs as root should not rely on a caller-controlled `PATH`. The following template demonstrates a defensive pattern suitable for a lab.

```bash
#!/bin/bash
set -euo pipefail
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
umask 077

CP=$(command -v cp)
LOGGER=$(command -v logger)

"$CP" /etc/hosts /tmp/lab-copy 2>/dev/null || true
"$LOGGER" -t lab 'copy attempted'
```

The script sets a known `PATH`, resolves each command once into a variable, and calls it by absolute path. `set -euo pipefail` makes the script fail on errors and undefined variables, which is covered in the planned Bash-Error-Handling and Secure-Shell-Scripting notes. Even though it runs as root in this example, it avoids the most common interception routes.

Test the script in a lab and verify with `bash -x script.sh`, which prints each expanded command. Check the resulting file mode with `stat -c '%a %n' /tmp/lab-copy` to confirm the umask worked.

> [!warning]+ Keep privileged scripts tiny
>
> The more code a privileged script contains, the larger its attack surface. Keep the privileged portion minimal and pass untrusted data through strict validation.

## Troubleshooting Command Problems

If a command behaves differently from documentation, check which binary is actually running with `type -a` and `readlink -f "$(command -v tool)"`. A wrapper or a locally installed version may take precedence.

If a command fails with a "permission denied" error despite being executable, check mount options with `findmnt -T "$(command -v tool)"`. A `noexec` mount prevents execution even when the file mode allows it, as described in [[Mounting]].

If a command works interactively but fails in cron or a service, the environment differs. Daemons and cron jobs often have a minimal `PATH`, so use absolute paths in their commands. This is a frequent cause of scripts that work by hand and fail on a schedule.

If a command suddenly changes behaviour after an update, check for package-provided alternatives with `update-alternatives --display toolname` on Debian-based systems. Alternatives are symbolic-link systems that switch a generic name between several implementations, and they are a legitimate reason for multiple targets of one command name.

## Command Names and Multiple Implementations

A single command name may have several implementations on one system. Debian's alternatives system is the most common reason. It maintains symbolic links such as `/usr/bin/editor` that point to one of several real programs, chosen by priority or administrator preference.

```bash
update-alternatives --display editor 2>/dev/null
readlink -f /usr/bin/editor
```

Other causes include aliases defined in shell startup files, functions loaded from a user's configuration, and locally installed binaries earlier in `PATH`. When documentation describes behaviour you cannot reproduce, check all of these with `type -a` before concluding that the documentation is wrong.

Multiple implementations matter in security work because an attacker may exploit an older or less secure one. If a command can be invoked through an alternative path, know which binary actually runs for privileged users. Use absolute paths in privileged automation to remove ambiguity.

## Practical Checklist for Command Security

A short checklist is useful when reviewing a system that runs privileged automation:

- Ensure every directory in `PATH` for privileged processes is owned by root and not writable by other users.
- Remove `.` and empty entries from `PATH`, which would include the current directory.
- Use absolute paths for commands called by root-run scripts and cron jobs.
- Verify that `/usr/bin` and `/usr/sbin` are owned by root with no group or other write bits.
- Check for unexpected setuid binaries with the audit in [[SUID]].
- Confirm that mount options on binary directories do not permit `noexec` bypasses elsewhere, as described in [[Mounting]].

```bash
echo "$PATH" | tr ':' '\n' | while read -r d; do
  [ -n "$d" ] && [ -d "$d" ] && stat -c '%A %U %G %n' "$d"
done
```

This loop reveals directories that are writable by unexpected users. An empty field in `PATH` means the current directory, which is why the `-n` check is included.

## Why the Distinction Still Appears

Even on a merged system, documentation and package metadata continue to distinguish essential and non-essential commands. The FHS requires certain paths to exist, and some boot and recovery tools still reference `/bin/sh` or `/sbin/init` explicitly. Symbolic links keep those references working.

When you see a path such as `/bin/bash` in a script, it is rarely wrong. It resolves through the symbolic link to `/usr/bin/bash`. The question to ask is whether the script depends on the physical location, which is usually a sign of an old assumption. Rewrite such scripts to use the PATH-based name or a verified absolute path discovered with `command -v`.

## Summary

`/bin` holds the essential user commands and, on most current distributions, resolves to `/usr/bin`. The shell finds commands by searching `PATH` in order, which creates a real risk of shadowing when a writable directory appears early in that list. Protecting binary directories, using absolute paths in privileged scripts, and verifying package integrity are the core defences.

## References

- [Filesystem Hierarchy Standard 3.0 — /bin](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03s04.html) — Linux Foundation, 2015. Accessed 2026-11-25.
- [man page: environ(7)](https://man7.org/linux/man-pages/man7/environ.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: which(1)](https://man7.org/linux/man-pages/man1/which.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Bash Reference Manual — Command Search and Execution](https://www.gnu.org/software/bash/manual/bash.html#Command-Search-and-Execution) — Free Software Foundation, current. Accessed 2026-11-25.
- [man page: ld.so(8)](https://man7.org/linux/man-pages/man8/ld.so.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Hijack Execution Flow: Path Interception by PATH Order](https://attack.mitre.org/techniques/T1574/007/) — MITRE, current. Accessed 2026-11-25.
- [Debian Policy Manual — Commands](https://www.debian.org/doc/debian-policy/ch-opersys.html) — Debian Project, current. Accessed 2026-11-25.
