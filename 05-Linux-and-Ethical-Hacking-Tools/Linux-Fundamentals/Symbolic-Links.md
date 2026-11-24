---
title: Symbolic Links
aliases:
  - Symbolic Link
  - Symlink
  - Soft Link
  - ln -s
tags:
  - linux
  - filesystem
  - inodes
  - security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Symbolic Links

> [!info]+ Key idea
>
> A symbolic link is a small file that stores a path to another file, so it can cross filesystems, point to directories, and become broken when the target moves. Its flexibility makes it essential for system layout but also a classic tool in privilege-escalation attacks.

## Introduction

A symbolic link, often called a symlink or soft link, is a special file whose content is the pathname of another file. When a program opens a symlink, the kernel usually follows that path to reach the real target. This is different from a hard link, which is another name for the same inode, as explained in [[Hard-Links]].

Symlinks are everywhere in Linux. The merged `/usr` layout uses them for `/bin` and `/sbin`, as described in [[usr-directory]]. `/var/run` is a symlink into `/run`. `/proc/self` is a symlink to the current process. Shared libraries use symlinks to manage version numbers. The FHS itself recommends symbolic links in several places.

Because a symlink stores a path, it behaves like a pointer that can become stale. If the target is renamed or removed, the symlink remains but no longer resolves; it is then called dangling or broken. This same indirection is what makes symlinks useful in attacks, because an attacker who can create a symlink in a writable directory can redirect a privileged program's file operation to a sensitive target.

This note explains how symlinks are represented, how to create and inspect them, how path resolution treats them, and how to defend against symlink attacks. It connects to [[Inodes]], [[tmp-directory]], and [[Filesystem-Security]].

## How Symbolic Links Are Represented

A symbolic link has its own inode, with a type of symbolic link. The data stored in that inode is the target path string. This is why a symlink can point across filesystems: it holds a path, not an inode number, and the path is resolved when the link is used.

The diagram contrasts a symlink with a hard link. The symlink has its own inode containing a path, which is resolved to the target's inode, while a hard link points directly at the target inode.

```mermaid
flowchart LR
    D1["Directory entry: shortcut"] --> SLINK["Symlink inode: stores path etc target"]
    SLINK --> LOOKUP["Path resolution follows the stored path"]
    LOOKUP --> D2["Directory entry: target"]
    D2 --> TINODE["Target inode 12345"]
    TINODE --> DATA["Target data blocks"]
```

The length of a symlink's stored path is limited by the filesystem. On ext4, a fast symlink stores short paths directly inside the inode, while longer paths are stored in data blocks. This is an implementation detail that explains why `stat` reports a size equal to the number of characters in the target path.

Create a symlink and inspect it:

```bash
mkdir -p ~/lab-symlinks
cd ~/lab-symlinks
echo 'real content' > target.txt
ln -s target.txt shortcut.txt
ls -l
stat shortcut.txt
readlink shortcut.txt
readlink -f shortcut.txt
```

The `ln -s` option creates a symbolic link. In the listing, the type character for a symlink is `l`, and the target appears after an arrow. `readlink` prints the stored path; `readlink -f` resolves the full canonical path by following all links.

> [!tip]+ Absolute versus relative targets
>
> A symlink can store an absolute path such as `/etc/passwd` or a relative path such as `../target.txt`. Relative targets are interpreted from the directory containing the link, not from the current working directory. Relative links survive directory moves better, while absolute links are clearer when the location is fixed.

## Path Resolution and Link Following

When the kernel resolves a path containing a symlink, it replaces the link with its stored path and continues. Two details matter:

- Chains of symlinks are followed up to a kernel limit, currently 40 links on Linux. Exceeding it produces "Too many levels of symbolic links", which often indicates a loop.
- A trailing slash or the `..` component is interpreted after following the link, which can produce surprising results with relative targets.

Test link limits safely:

```bash
ln -s loop-a loop-b
ln -s loop-b loop-a
cat loop-a 2>&1 | head -n 2
```

This creates a two-link cycle. Reading it fails with a too-many-levels error. Clean up with `rm -f loop-a loop-b`.

When a program needs to operate on the link itself rather than its target, it uses system calls with the `l` prefix or flags. `lstat` returns information about the link, while `stat` follows it. `open` with the `O_NOFOLLOW` flag refuses to open a symlink. `unlink` removes the link itself. These distinctions are the foundation of symlink defences.

Compare the two:

```bash
stat target.txt
stat shortcut.txt
lstat shortcut.txt 2>/dev/null
```

`lstat` is available as a command on many systems and as a C library function everywhere. In Python, `os.stat` follows links and `os.lstat` does not.

## Practical: Creating and Inspecting Symlinks

The following commands are read-only except for the lab creation and cleanup steps.

Create a symlink to a directory:

```bash
ln -s /var/log ~/lab-symlinks/logs-link
ls -ld ~/lab-symlinks/logs-link
```

Traverse it:

```bash
ls ~/lab-symlinks/logs-link | head -n 5
```

Find all symlinks in a tree:

```bash
find /etc -type l -printf '%p -> %l\n' 2>/dev/null | head -n 30
```

The `-type l` test selects symbolic links and `%l` prints their stored targets. This reveals the FHS compatibility links and any unexpected links.

Find dangling symlinks:

```bash
find /etc -xtype l -printf '%p -> %l\n' 2>/dev/null
```

The `-xtype l` test matches links whose targets do not exist or are inaccessible. Dangling links are not always a problem, because some packages ship links to optional files, but unexpected ones deserve review.

Resolve the real location of a command or path:

```bash
readlink -f /bin/sh
realpath /var/run
```

`realpath` prints the canonical absolute path with all links resolved. These commands are useful when a script's apparent path differs from its physical location.

Show link targets with full detail:

```bash
ls -l /proc/self/fd
```

The file descriptors of a process appear as symlinks to the files they have open, as described in [[proc-directory]]. This is a direct demonstration of symlinks as kernel-provided views.

> [!warning]+ Clean up lab links
>
> Remove the lab links with `rm -f shortcut.txt logs-link loop-a loop-b` when finished. Removing a symlink with `rm` deletes the link, not the target. Adding a trailing slash to the link name can change behaviour, so be precise.

## Symlink Attacks

Symlink attacks exploit the gap between checking a path and using it, or trick a program into following a link to a sensitive file. The classic pattern is:

1. An attacker finds a directory writable by them that a privileged process also uses, such as a world-writable temporary directory.
2. The attacker predicts a filename the privileged process will use.
3. The attacker creates a symlink with that name pointing to a sensitive file such as `/etc/passwd` or a root-owned configuration file.
4. The privileged process writes to the path, follows the link, and modifies the sensitive file with root privileges.

This is related to the time-of-check to time-of-use race described in [[tmp-directory]]. The defences are:

- Use atomic, unpredictable file creation with `mktemp`, `mkstemp`, or `tempfile`, so the attacker cannot guess the name.
- Open with `O_NOFOLLOW` so the kernel refuses to follow a final symlink component.
- Use `O_EXCL` so creation fails if the path already exists.
- Work with file descriptors rather than paths after opening, so later operations cannot be redirected.
- Mount shared directories with `nosuid,nodev,noexec`, and enable `fs.protected_symlinks`.

Check the sysctl protection:

```bash
sysctl fs.protected_symlinks
cat /proc/sys/fs/protected_symlinks
```

A value of `1` means the kernel prevents following symlinks in sticky world-writable directories when the symlink owner differs from the directory or file owner. This blocks many classic attacks in `/tmp`, as discussed in [[Sticky-Bit]]. It is not a complete defence, so safe application code is still required.

A safe demonstration of `O_NOFOLLOW` in Python:

```python
import os

path = "/tmp/lab-target"
try:
    fd = os.open(path, os.O_WRONLY | os.O_CREAT | os.O_EXCL | os.O_NOFOLLOW, 0o600)
    with os.fdopen(fd, "w") as handle:
        handle.write("safe content\n")
except OSError as exc:
    print(f"refused to open: {exc}")
```

`O_EXCL` makes creation fail if the name exists, and `O_NOFOLLOW` makes opening fail if the final component is a symlink. Together they close the common race. Run this in a lab directory you own, and remove the file afterwards.

> [!warning]+ Authorized lab only
>
> Practise symlink concepts in a disposable virtual machine using dummy files. Never target real systems, never use real credentials, and never place symlinks in shared production directories. Any demonstration must be paired with the fix, as shown above.

## Security Analysis

Symlinks are a dual-use feature: essential for system layout and powerful in attacks.

- Privilege escalation. A privileged process that writes to a predictable path in a writable directory can be redirected to a sensitive file. This is a common local privilege escalation class.
- Persistence. An attacker can replace a symlink used at startup so that a legitimate service loads a malicious target. Links in `/etc` and service configuration deserve monitoring.
- Information disclosure. A symlink to a sensitive file may expose content if a web server or backup tool follows it. Web servers can be configured to refuse to follow symlinks outside the document root.
- Broken links and denial of service. Replacing a symlink with a dangling link can break services that depend on it, such as library links or configuration aliases.
- Container escapes. Bind mounts and symlinks can combine to expose host paths inside a container if a mount is misconfigured. See [[Mounting]].
- Forensics. Symlinks record a target path, which can reveal attacker intent or where a tool was staged. The inode and timestamps of the link itself are separate from the target's.

Detection engineering includes alerting on new symlinks in sensitive directories, monitoring links whose targets are outside an expected tree, and checking for symlinks with root-owned targets created by unprivileged users. Remediation includes removing malicious links, fixing the vulnerable code path to use safe creation, and enabling kernel protections.

## Hard Links Versus Symbolic Links

The table provides a quick comparison; [[Hard-Links]] covers the other side in depth.

| Property | Hard link | Symbolic link |
|---|---|---|
| What it is | Another name for the same inode | A file holding a target path |
| Own inode | No, shares the target's | Yes, distinct from the target |
| Crosses filesystems | No | Yes |
| Can point to directories | Normally no | Yes |
| Survives target deletion | Yes | No, becomes dangling |
| Survives target rename | Yes | Link must be updated or breaks |
| Permissions | Shared with target | Own mode mostly irrelevant |
| Security risk | Hiding files behind names | Redirecting privileged operations |

## Advanced Topics

### Fast and slow symlinks

On ext filesystems, short target strings are stored directly inside the inode, which is called a fast symlink and avoids an extra data block read. Longer targets are stored in a data block, called a slow symlink. This is an optimisation detail, but it explains why the reported size of a symlink equals the length of its target path and why very long targets have a filesystem-specific limit.

### Symlinks and the page cache

Because reading a symlink requires path resolution, the dentry cache described in [[Inodes]] plays a role. Resolved paths may be cached, so repeated use of a symlink is fast. If the target changes, cached entries are invalidated by the filesystem. Distributed filesystems may have weaker cache coherence, which is one reason symlink behaviour can differ over NFS.

### Symlink races and TOCTOU in depth

A race attack repeatedly swaps a symlink between a program's check and its open. Defences must be atomic: the check and the use have to happen in one kernel operation. `O_NOFOLLOW` plus `O_EXCL`, `openat2` with resolution flags on newer kernels, and descriptor-based operations are the reliable answers. Application-level checks such as `if not os.path.islink(path)` are not sufficient because an attacker can change the path immediately after the check.

### /proc/self/fd as symlinks

The file descriptor entries under `/proc/<pid>/fd` are symlinks whose targets are the open files. Some tools use them to reopen a file by path, but doing so can be unsafe: the path may have changed since the file was opened. Prefer passing the descriptor itself or using `/proc/<pid>/fd/<n>` directly with care.

## Common Misconceptions

- "A symlink always works." It breaks if the target is moved or removed.
- "A symlink has the target's permissions." It has its own inode, but access is determined by the target's permissions after resolution.
- "Removing a symlink removes the target." It removes only the link.
- "Relative symlink targets are relative to where you run the command." They are relative to the directory containing the link.
- "Kernel protections make symlink attacks impossible." They reduce the attack surface but safe application code is still necessary.

## Symbolic Links in System Layout

The FHS uses symlinks deliberately, and recognising the pattern helps you read a system quickly. Common examples include the merged binary directories described in [[usr-directory]], the `/var/run` compatibility link described in [[run-directory]], the `/proc/self` link described in [[proc-directory]], and the versioned shared-library links described in the planned Dynamic-Linking note.

```bash
find / -xdev -maxdepth 3 -type l -printf '%p -> %l\n' 2>/dev/null | head -n 40
```

The output shows both intentional layout links and application-specific ones. An unexpected link is not automatically malicious, but a link whose target lies outside the expected tree deserves review. For example, a symlink under a web document root pointing to `/etc` could expose sensitive files if the server follows it.

## Worked Example: Resolving a Broken Link

A broken symlink is a common troubleshooting case. The following workflow identifies it and decides what to do.

```bash
link=/srv/app/current
ls -l "$link"
readlink "$link"
readlink -f "$link"
find /srv/app -xtype l -printf '%p -> %l\n' 2>/dev/null
```

`ls -l` shows the stored target. `readlink` prints the raw string, while `readlink -f` tries to resolve it fully and may fail if the target is missing. `find -xtype l` lists all broken links in the tree. Once you know the intended target, decide whether to restore the target, repair the link, or remove it. Do not blindly remove links in system directories, because some are intentionally broken until an optional component is installed.

Relative links add a trap: a link created as `ln -s ../data file` in one directory points somewhere different if it is copied to another directory. Use `realpath` to confirm what a relative link resolves to in its current location.

## Defensive Coding Patterns

The safe pattern for opening a file in a shared directory is to combine several kernel features rather than relying on checks in user code.

```python
import os

flags = os.O_WRONLY | os.O_CREAT | os.O_EXCL | os.O_NOFOLLOW
try:
    fd = os.open("/tmp/lab-safe-file", flags, 0o600)
    with os.fdopen(fd, "w") as handle:
        handle.write("safe\n")
except FileExistsError:
    print("name already exists, refusing to proceed")
except OSError as exc:
    print(f"refused to open: {exc}")
```

`O_EXCL` makes creation fail if the name already exists, and `O_NOFOLLOW` makes opening fail if the final component is a symlink. The descriptor is then used directly, so a later change to the path cannot redirect the write. These ideas are expanded in [[tmp-directory]] and [[Hard-Links]].

In C, `open` with the same flags and `mkstemp` provide the equivalent guarantees. At the shell level, `mktemp` is the practical tool because no language-level flag is available. Where newer kernel interfaces exist, `openat2` can constrain path resolution more tightly, but it is beyond the needs of most lab exercises.

## Limitations of Kernel Protections

The `fs.protected_symlinks` sysctl blocks a specific case: following a symlink in a sticky world-writable directory when the symlink owner differs from the directory or file owner. It is valuable, but it does not protect a private directory that an attacker can write to, and it does not fix a program that deliberately follows a user-supplied path.

Likewise, `O_NOFOLLOW` protects only the final component of a path. An attacker who controls an earlier directory component can still redirect resolution through a symlink in the middle. Defences must therefore consider the whole path, and privileged programs should avoid accepting user-controlled path components where possible. See [[SUID]] for how these issues appear in privileged programs.

## Summary

A symbolic link is a file that stores a target path, which the kernel follows during path resolution. Unlike hard links, symlinks can cross filesystems, point to directories, and break when the target moves. Their flexibility underpins much of the FHS layout, but it also enables redirection and race attacks, so safe creation with `O_NOFOLLOW` and `O_EXCL`, kernel sysctls, and careful monitoring are essential.

## References

- [man page: symlink(7)](https://man7.org/linux/man-pages/man7/symlink.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: ln(1)](https://man7.org/linux/man-pages/man1/ln.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — protected_symlinks and protected_hardlinks](https://docs.kernel.org/admin-guide/sysctl/fs.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [man page: open(2)](https://man7.org/linux/man-pages/man2/open.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Python Documentation — os.open flags](https://docs.python.org/3/library/os.html#os.open) — Python Software Foundation, current. Accessed 2026-11-25.
- [MITRE CWE-59 — Improper Link Resolution Before File Access](https://cwe.mitre.org/data/definitions/59.html) — MITRE, current. Accessed 2026-11-25.
- [MITRE CWE-367 — Time-of-check Time-of-use Race Condition](https://cwe.mitre.org/data/definitions/367.html) — MITRE, current. Accessed 2026-11-25.
