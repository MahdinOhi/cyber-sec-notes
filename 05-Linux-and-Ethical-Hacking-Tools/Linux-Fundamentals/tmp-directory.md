---
title: tmp Directory
aliases:
  - /tmp
  - Temporary Directory
tags:
  - linux
  - filesystem
  - fhs
  - security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# tmp Directory

> [!info]+ Key idea
>
> `/tmp` is a world-writable directory for short-lived files, protected by the sticky bit so users cannot delete each other's files. Its openness makes it a classic location for symlink and race-condition attacks, so safe file creation and clean-up are essential skills.

## Introduction

`/tmp` is the first place many programs look when they need a scratch space. Compilers write intermediate files there, installers unpack archives there, desktop environments drop screenshots there, and administrators use it to stash a file while they work. The Filesystem Hierarchy Standard says that `/tmp` must be writable by all users and that files in it may be removed at any time when no process is using them.

That openness is the source of its security character. Because everyone can create entries in `/tmp`, an attacker who shares the machine can watch for predictable filenames, create symbolic links in advance, or race a privileged program between checking a path and using it. This note explains how `/tmp` is designed, how the sticky bit protects it, how safe temporary files are created, and how to audit the directory. It connects to [[Sticky-Bit]], [[Symbolic-Links]], and [[Special-Permissions]].

## How /tmp Is Designed

On most modern distributions `/tmp` is either a directory on the root filesystem or a tmpfs mounted at boot. A tmpfs is a filesystem stored in RAM and swap rather than on disk, which makes it fast and automatically empty after a reboot. Check your system with:

```bash
df -hT /tmp
findmnt /tmp
```

If the type is `tmpfs`, files disappear at reboot. If it is an ext4 or xfs directory, files persist until a cleaner removes them. Systemd ships `systemd-tmpfiles`, which cleans `/tmp` and `/var/tmp` based on age through configuration in `/usr/lib/tmpfiles.d/` and `/etc/tmpfiles.d/`. The standard policy removes files from `/tmp` after a short idle period, such as ten days, and from `/var/tmp` after a longer one, such as thirty days, because `/var/tmp` is meant to survive reboots.

The permissions on `/tmp` are almost always `1777`:

```bash
stat -c '%a %A %U %G %n' /tmp
```

The mode breaks down as follows:

- The first digit `1` is the sticky bit, described in [[Sticky-Bit]].
- The next three digits `777` mean read, write, and execute for owner, group, and others.
- For a directory, write permission allows creating and deleting entries, and execute permission allows traversing it.

The sticky bit changes one rule: even though everyone can write to the directory, a user may delete or rename only files they own. Without it, any user could delete any other user's temporary files, which would be disruptive and would enable attacks.

> [!note]+ /tmp versus /var/tmp versus /run
>
> `/tmp` is for short-lived files and is often cleared at boot. `/var/tmp` is for files that must survive a reboot. `/run` is for data relevant only to the current boot and is always a tmpfs. The first two are world-writable with the sticky bit; `/run` is not world-writable as a whole.

## Why the Sticky Bit Matters

Imagine a shared directory without the sticky bit. A malicious user could create a file named `important.txt` there, wait for an administrator's tool to write a configuration file with the same name, and then delete or replace it. More damagingly, the attacker could remove another user's file and create a symbolic link with the same name pointing to `/etc/passwd`. If a privileged process then writes to that path, it may overwrite a sensitive system file.

The sticky bit stops the delete-and-replace step because the attacker does not own the victim's file. It does not stop all attacks, because a user can still create names that do not yet exist and can still replace files they own. That is why applications must also use safe creation routines. The full mechanism and audit commands are in [[Sticky-Bit]].

Verify the sticky bits on the temporary directories:

```bash
ls -ld /tmp /var/tmp /dev/shm
```

Expected modes are `1777` for all three on a typical system. `/dev/shm` is a tmpfs shared-memory area and deserves the same caution. An unexpected `777` without the sticky bit on any of these is a security finding.

## Safe Temporary File Creation

The core problem is the time-of-check to time-of-use race, often shortened to TOCTOU. A naive program might check that `/tmp/myfile` does not exist, then open it for writing. Between the check and the open, an attacker can create a symbolic link at that path pointing somewhere sensitive. The program then follows the link and writes to the target.

Safe creation avoids the gap by asking the operating system to create the file atomically with exclusive ownership. The key ideas are:

- Use a unique, unpredictable name rather than a fixed one.
- Ask the kernel to fail if the name already exists.
- Avoid following symbolic links when creating or opening.
- Set restrictive permissions from the moment of creation.

### In shell scripts

The `mktemp` utility creates a unique file or directory with mode `600` for files and `700` for directories:

```bash
tmpfile=$(mktemp /tmp/report.XXXXXXXX)
echo "working data" > "$tmpfile"
ls -l "$tmpfile"
rm -f "$tmpfile"
```

The template must contain at least three consecutive `X` characters, which `mktemp` replaces with random characters. Use `mktemp -d` to create a directory instead. Always remove the temporary file when finished, ideally with a shell trap:

```bash
trap 'rm -f "$tmpfile"' EXIT
```

The trap runs the cleanup command when the script exits, including on errors.

### In C programs

The POSIX `mkstemp` function creates a unique file and returns an open file descriptor with mode `0600`:

```c
#include <stdlib.h>
#include <unistd.h>
#include <stdio.h>

int main(void) {
    char template[] = "/tmp/reportXXXXXX";
    int fd = mkstemp(template);
    if (fd == -1) {
        perror("mkstemp");
        return 1;
    }
    printf("created %s\n", template);
    dprintf(fd, "working data\n");
    close(fd);
    unlink(template);
    return 0;
}
```

The six trailing `X` characters are replaced with a unique suffix. Because `mkstemp` opens the file atomically, no attacker can insert a symbolic link between name selection and creation. On Linux, `O_TMPFILE` is an even stronger option because the file has no name at all until it is linked, but it is Linux-specific.

### In Python

The standard-library `tempfile` module follows the same principles:

```python
import os
import tempfile

fd, path = tempfile.mkstemp(prefix="report-", dir="/tmp")
try:
    with os.fdopen(fd, "w") as handle:
        handle.write("working data\n")
finally:
    os.unlink(path)
```

`mkstemp` returns a file descriptor and a path, creates the file with mode `0600`, and never follows a symbolic link during creation. The `NamedTemporaryFile` wrapper is convenient but has different delete behaviour across platforms, so check its documentation if portability matters.

> [!warning]+ Never trust a predictable name
>
> A script that writes to `/tmp/output.txt` with a fixed name is vulnerable on a multi-user system. Use `mktemp`, `mkstemp`, or `tempfile`, and set a cleanup trap. This applies to any directory shared with untrusted users, not only `/tmp`.

## Practical: Auditing /tmp

The following commands are read-only and safe on any system.

Verify the sticky bit and ownership:

```bash
stat -c '%a %A %U %G %n' /tmp /var/tmp
```

Find files in `/tmp` that are not owned by the current user:

```bash
find /tmp -maxdepth 1 ! -user "$(id -u)" -printf '%u %g %m %p\n' 2>/dev/null
```

This reveals other users' files and helps you understand what is active. On a shared machine, unexpected root-owned files with loose permissions may be interesting.

Find world-writable files inside `/tmp`:

```bash
find /tmp -type f -perm -o=w -printf '%m %u %p\n' 2>/dev/null
```

Files writable by everyone can be modified by an attacker even with the sticky bit, because the bit only restricts deletion and renaming. This check is a common hardening step.

Find symbolic links in `/tmp`:

```bash
find /tmp -type l -ls 2>/dev/null
```

Symbolic links are normal in `/tmp`, but a link pointing to a sensitive path such as `/etc/passwd` or a root-owned directory deserves investigation. Resolve a specific link with `readlink -f /tmp/name`.

Show which processes have open files under `/tmp`:

```bash
sudo lsof +D /tmp 2>/dev/null
```

`lsof` lists open files; `+D` searches a directory tree. This helps identify what is using a file before cleaning up. Install it with `sudo apt install lsof` if needed.

> [!important]+ Cleaning is destructive
>
> Do not delete files in `/tmp` on a production system. Use the distribution's cleaner and its age policy. The commands above only inspect.

## Security Analysis

`/tmp` appears in many attack techniques, and understanding the mechanism helps you both reproduce and defend them.

- Symlink attacks. An attacker guesses a filename a privileged tool will use and places a symbolic link there pointing to a sensitive file. If the tool follows the link and writes, the target is damaged or replaced. Defences are atomic creation and the `O_NOFOLLOW` flag. See [[Symbolic-Links]].
- TOCTOU races. An attacker repeatedly swaps a file between a program's check and use. Defences include operating on file descriptors rather than paths and using atomic system calls.
- Persistence. Malware often drops components in `/tmp` because it is writable and may be excluded from some monitoring. Because it can be cleared at reboot, it is often paired with persistence elsewhere.
- Credential exposure. Temporary files containing secrets may be left with loose permissions. Clear them promptly and avoid writing secrets to disk where possible.
- Information leakage. File names and contents in `/tmp` can reveal what software a user runs or what an administrator is working on.
- Denial of service. Filling `/tmp` can prevent applications from creating needed files, especially when `/tmp` shares the root filesystem.

Detection engineering includes monitoring for symbolic links whose targets are outside `/tmp`, alerting on root-owned processes writing to predictable `/tmp` paths, and watching for unusual file creation rates. Remediation includes fixing vulnerable scripts to use safe creation routines, enabling `PrivateTmp` for services, and separating `/tmp` onto its own filesystem.

Systemd's `PrivateTmp=yes` directive gives a service a private `/tmp` namespace, so a compromise of that service cannot see other services' temporary files. This is a strong defence for daemons. Configure it in a unit drop-in under `/etc/systemd/system/service.d/`, as discussed in [[etc-directory]].

## Advanced Topics

### tmpfs and memory pressure

When `/tmp` is a tmpfs, files consume RAM and swap. A large temporary file can push the system into memory pressure and trigger the out-of-memory killer. Unlike disk space, tmpfs usage is visible in the `shared` column of `free -h` and in the tmpfs line of `df`. Set size limits with the `size=` mount option if needed.

### noexec, nosuid, and nodev on /tmp

Many hardening guides mount `/tmp` with `noexec,nosuid,nodev`. These options prevent executing binaries, honouring setuid bits, and using device nodes from that filesystem. They blunt common attack chains where malware is dropped into `/tmp` and executed. The trade-off is that legitimate applications that execute temporary helpers may break. See [[Mounting]] and [[Filesystem-Security]].

### Secure deletion and backups

Deleting a temporary file removes its directory entry but does not immediately erase the data blocks. On tmpfs the data simply vanishes when pages are freed, but on disk it may persist until overwritten. Encryption at rest, discussed in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`, is a stronger answer than repeated overwriting, especially on solid-state drives and copy-on-write filesystems.

## Common Misconceptions

- "The sticky bit encrypts files." It only restricts deletion and renaming within the directory.
- "`/tmp` is always emptied at reboot." It depends on whether it is tmpfs or a disk directory with a cleaner policy.
- "A hidden file in `/tmp` is safe from other users." Hidden just means the name starts with a dot; permissions are what matter.
- "Any user can delete any file in `/tmp`." The sticky bit prevents deleting files owned by someone else.

## Safe Temporary Files in Shell and Python

The principles in this note become concrete in real scripts. A shell script that needs several temporary files should create a private directory and clean it up unconditionally:

```bash
workdir=$(mktemp -d /tmp/report.XXXXXXXX)
cleanup() { rm -rf -- "$workdir"; }
trap cleanup EXIT
echo 'stage one' > "$workdir/stage1.txt"
echo 'stage two' > "$workdir/stage2.txt"
ls -la "$workdir"
```

The `trap ... EXIT` line runs the cleanup function on normal exit and on most error exits. The directory name is unpredictable and created atomically by `mktemp`, so an attacker cannot pre-create it. Quoting the variable and using `--` with `rm` protects against names that begin with a dash.

In Python, the same pattern uses `tempfile.TemporaryDirectory`:

```python
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory(prefix="report-") as directory:
    stage = Path(directory) / "stage1.txt"
    stage.write_text("stage one\n")
    print(stage)
```

The context manager removes the directory when the block exits, including on an exception. For a single file, `tempfile.mkstemp` returns a descriptor and a path, as shown in [[tmp-directory]]. Avoid `NamedTemporaryFile` with `delete=False` unless you handle cleanup yourself.

When a privileged service must write into a shared directory, systemd's `PrivateTmp=yes` gives it a private view of `/tmp`, as described in [[tmp-directory]]. This is a strong defence because an attacker in another service cannot see or replace the files at all.

## Worked Example: Understanding a Symlink Race

This demonstration is safe because it uses only files you own in a lab. It shows why predictable names are dangerous.

```bash
cd ~/lab-symlinks
echo 'legitimate' > victim.txt
ln -s victim.txt predictable.txt
echo 'attacker content' > attacker.txt
rm predictable.txt
ln -s attacker.txt predictable.txt
cat predictable.txt
```

The sequence swaps what the name `predictable.txt` points to. A program that checked the path earlier and then opened it later could be redirected. No privilege is involved here, which makes it safe to explore. The real attack becomes dangerous only when a privileged process performs the check and use, as described in [[Symbolic-Links]].

The fix is to remove the gap entirely:

```bash
safe=$(mktemp /tmp/predictable.XXXXXXXX)
echo 'safe content' > "$safe"
ls -l "$safe"
rm -f "$safe"
```

There is no moment when an attacker can insert a link, because the name is chosen and created in one atomic operation with a restrictive mode.

> [!warning]+ Keep demonstrations local
>
> This example uses only your own files in your home directory. Never place predictable files in a shared `/tmp` path on a system used by others, and never involve a privileged process in a local experiment.

## Troubleshooting Temporary File Issues

When an application cannot create a temporary file, check four things. First, run `df -h /tmp` and `df -i /tmp` to see whether space or inodes are exhausted. Second, run `ls -ld /tmp` to confirm the mode is still `1777`. Third, check whether the application runs with a private tmp namespace and therefore cannot see the file you placed manually. Fourth, inspect SELinux or AppArmor denials if those systems are active, because a policy may deny writes to `/tmp` for a particular service.

Stale files in `/tmp` are normal and are handled by the system cleaner. Do not write a custom cleaner that deletes files by age without checking whether processes still hold them open; `lsof +L1`, described in [[Inodes]], reveals deleted-but-open files. On a system where `/tmp` is a tmpfs, large temporary files consume memory rather than disk, so check `free -h` as well.

## Summary

`/tmp` is a shared, world-writable scratch space whose `1777` mode is made safe enough by the sticky bit. It is fast and often memory-backed, but its openness creates symlink and race-condition risks that require atomic, unpredictable file creation with `mktemp`, `mkstemp`, or `tempfile`. Auditing its permissions and links and applying mount options such as `noexec` complete a practical defence.

## References

- [Filesystem Hierarchy Standard 3.0 — /tmp](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03s18.html) — Linux Foundation, 2015. Accessed 2026-11-25.
- [man page: mktemp(1)](https://man7.org/linux/man-pages/man1/mktemp.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: mkstemp(3)](https://man7.org/linux/man-pages/man3/mkstemp.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Python Documentation — tempfile](https://docs.python.org/3/library/tempfile.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [systemd Documentation — systemd-tmpfiles](https://www.freedesktop.org/software/systemd/man/latest/systemd-tmpfiles.html) — freedesktop.org, current. Accessed 2026-11-25.
- [MITRE CWE-377 — Insecure Temporary File](https://cwe.mitre.org/data/definitions/377.html) — MITRE, current. Accessed 2026-11-25.
- [MITRE CWE-367 — Time-of-check Time-of-use Race Condition](https://cwe.mitre.org/data/definitions/367.html) — MITRE, current. Accessed 2026-11-25.
