---
title: Sticky Bit
aliases:
  - Sticky Directory
  - chmod +t
  - 1777
tags:
  - linux
  - filesystem
  - permissions
  - security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Sticky Bit

> [!info]+ Key idea
>
> The sticky bit on a directory means that only the file owner, the directory owner, or root may delete or rename files inside it. It is what makes a world-writable directory such as `/tmp` usable without letting every user destroy every other user's files.

## Introduction

A world-writable directory is a problem. If everyone can create and delete entries, one user can remove another's work, and an attacker can delete a file and replace it with a symbolic link pointing somewhere sensitive. The sticky bit is the simple mechanism that makes shared scratch space safe enough: it keeps write access for everyone but restricts deletion to the owners.

You meet the sticky bit early in Linux because `/tmp`, `/var/tmp`, and `/dev/shm` all use it. A long listing shows the tell-tale `t` in the final execute position: `drwxrwxrwt`. The bit is one of the three special permissions introduced in [[Special-Permissions]], alongside setuid and setgid.

This note explains how the sticky bit works, why it exists, how to set and audit it, and what attacks it prevents and does not prevent. It connects to [[tmp-directory]], [[Filesystem-Permissions]], and [[Symbolic-Links]].

## What the Sticky Bit Changes

Recall from [[Filesystem-Permissions]] that deleting a file requires write and execute permission on the containing directory, not write permission on the file. In a directory with mode `777`, every user has those permissions, so everyone can delete every file.

The sticky bit adds one rule to that decision: deletion or renaming of an entry is allowed only if the requester is:

- the owner of the file being deleted, or
- the owner of the directory, or
- the root user.

Create a shared directory in a lab to demonstrate:

```bash
mkdir -p ~/lab-sticky/shared
chmod 1777 ~/lab-sticky/shared
stat -c '%a %A %U %n' ~/lab-sticky/shared
ls -ld ~/lab-sticky/shared
```

The mode `1777` includes the sticky bit. Verify the effect with two accounts in a disposable VM:

```bash
sudo useradd -m labuser1 2>/dev/null
sudo useradd -m labuser2 2>/dev/null
sudo -u labuser1 touch /home/$(whoami)/lab-sticky/shared/user1-file
sudo -u labuser2 rm /home/$(whoami)/lab-sticky/shared/user1-file 2>&1 | head -n 2
```

The removal should fail with "Operation not permitted" because labuser2 does not own the file. The directory owner or root can still remove it. Clean up the test users with `sudo userdel -r labuser1` and the same for labuser2 when finished. Only do this in a disposable lab.

> [!note]+ Ownership is the key
>
> The sticky bit does not check file permissions. It checks ownership. A file with mode `666` inside a sticky directory still cannot be deleted by another user, because deletion is governed by the directory and the sticky rule.

## Setting and Removing the Sticky Bit

Symbolic form:

```bash
chmod o+t shared
chmod +t shared
chmod o-t shared
```

Octal form:

```bash
chmod 1777 shared
chmod 1775 shared
chmod 0777 shared
```

The symbolic `+t` form is generally safer because it adds the bit without changing the ordinary permissions. The octal form sets the entire mode, so `chmod 1777` also makes the directory world-readable, writable, and executable.

A typical sticky directory mode is `1777`, which grants everyone full directory access while protecting ownership. A more restrictive sticky directory might be `1770`, where only the owner and group can work but deletion is still limited to owners within that group.

Verify with both tools:

```bash
stat -c '%a %A %n' shared
ls -ld shared
```

A lowercase `t` means the sticky bit and the other-execute bit are both set. An uppercase `T` means the sticky bit is set but other-execute is not, which is unusual because users need traversal to use the directory.

## Where the Sticky Bit Appears

```bash
ls -ld /tmp /var/tmp /dev/shm
```

On a typical system all three show mode `1777`. These directories are writable by everyone because many programs need scratch space, and the sticky bit keeps that openness from becoming chaos.

The history of the bit is interesting. On early Unix systems the sticky bit had a different meaning on regular files: it told the kernel to keep the program's text in memory after it exited, so it would start faster next time. Modern Linux ignores the sticky bit on regular files, and the term survives for the directory behaviour. This is why you may read old documentation that describes a performance feature that no longer applies.

> [!note]+ Not all shared directories need it
>
> A directory writable only by a single group, such as a project directory with mode `2775`, does not need the sticky bit because untrusted users cannot write there. The sticky bit is for directories where a broad set of users can create entries.

## Practical: Auditing the Sticky Bit

The following commands are read-only.

Find all sticky directories on a filesystem:

```bash
sudo find / -xdev -type d -perm -1000 -printf '%m %u %g %p\n' 2>/dev/null | sort -k4
```

The `-perm -1000` test matches directories with the sticky bit set. The `-xdev` option keeps the search within one filesystem, so run it per mount point if you need a full system view.

Find world-writable directories missing the sticky bit:

```bash
sudo find / -xdev -type d -perm -o=w ! -perm -o=t -printf '%m %u %g %p\n' 2>/dev/null | head -n 40
```

This is one of the most common hardening checks. A world-writable directory without the sticky bit allows any user to delete or rename any file in it. Some legitimate exceptions exist, so investigate rather than blindly changing modes.

Check files inside a sticky directory:

```bash
find /tmp -maxdepth 1 -printf '%m %u %p\n' 2>/dev/null | head -n 20
```

Look for files owned by unexpected users or with loose permissions. The sticky bit protects against deletion, but it does not stop other users from reading files whose own modes permit it.

Verify kernel protection for symlinks:

```bash
sysctl fs.protected_symlinks
```

A value of `1` prevents following symlinks in sticky world-writable directories in certain cases, adding a second layer of defence against symlink attacks. See [[Symbolic-Links]] and [[proc-directory]].

> [!warning]+ Audit within scope
>
> Run system-wide checks only on machines you own or are authorised to assess. Output can be long and may expose user activity, so store it securely.

## Security Analysis

The sticky bit prevents a specific and important class of attacks, but it is not a general protection.

### What it prevents

- Deletion of another user's files. Without the sticky bit, any user with write access to `/tmp` could delete every other user's temporary files.
- Delete-and-replace symlink attacks. An attacker who cannot delete a victim's file cannot replace it with a symlink of the same name pointing to `/etc/passwd`. This closes a classic privilege-escalation step.
- Denial of service through removal. Users cannot sabotage each other's work simply by deleting entries in shared space.

### What it does not prevent

- Reading files. The sticky bit says nothing about read access. A file with mode `644` in `/tmp` is readable by everyone.
- Writing to files. If a file's own mode allows others to write, anyone can modify it. The sticky bit only restricts deletion and renaming.
- Creating many files. Users can still fill the directory or filesystem, which is why quotas and tmpfs size limits matter. See [[Disk-Usage]].
- Attacks on files they own. A user can delete and replace their own files freely, so applications must still use safe creation routines. See [[tmp-directory]].

The combination of sticky bit, noexec/nosuid/nodev mount options, and kernel symlink protections gives a much stronger result than any single control. See [[Mounting]] and [[Filesystem-Security]].

Detection engineering includes checking that shared directories retain their sticky bit, alerting on new world-writable directories without it, and monitoring deletion attempts that fail with permission errors. Remediation includes restoring the bit with `chmod +t` and reviewing application code that relies on shared paths.

## Advanced Topics

### Sticky bit and rename operations

Renaming a file is treated like deletion from the old directory plus creation in the new one. In a sticky directory, a user can rename only files they own. This means an attacker cannot rename a victim's file out of the way to make room for a malicious replacement. It also means a user cannot move someone else's file into a different directory from the sticky one.

### Sticky directories and quotas

Because the sticky bit does not limit creation, a user can still consume space or inodes in shared temporary directories. Filesystem quotas and tmpfs size limits are the controls for that. See [[Disk-Usage]] and [[run-directory]] for tmpfs behaviour.

### Sticky bit on files

On modern Linux the sticky bit on a regular file is ignored. Older Unix systems used it to pin executable text in memory. If you encounter documentation describing that behaviour, recognise it as historical. Some systems still use the bit on files for other purposes, so check platform documentation before assuming it is always meaningless.

### Interactions with ACLs

If a sticky directory also has an ACL, deletion decisions still respect the sticky rule. A named ACL entry that grants write access does not override the ownership requirement for deletion. See [[ACLs]] for how ACLs interact with ordinary permissions.

## Common Misconceptions

- "The sticky bit stops others reading files." It only restricts deletion and renaming.
- "`chmod 777 /tmp` is fine because everyone needs access." It removes the sticky bit and creates a serious vulnerability. Use `1777`.
- "The sticky bit is the same as immutable." Immutable prevents modification, as described in [[File-Attributes]]; sticky protects entries in a directory.
- "All world-writable directories should be sticky." It is appropriate for shared scratch space, but a directory used by a single service may have a different, tighter design.

## Sticky Directories in Shared Services

The sticky bit is not limited to `/tmp`. Any directory where many users create files benefits from it. Shared upload directories, drop boxes, and scratch spaces for build systems are common examples. The rule remains the same: only the file owner, the directory owner, or root may delete or rename an entry.

A moodle-style drop box might combine sticky and setgid:

```bash
sudo groupadd dropbox 2>/dev/null
sudo mkdir -p /srv/dropbox
sudo chgrp dropbox /srv/dropbox
sudo chmod 3770 /srv/dropbox
stat -c '%a %A %U %G %n' /srv/dropbox
```

The leading `3` is setgid plus sticky. New files inherit the group, and users cannot delete each other's submissions. Group members can list the directory because the group has read and execute, while others have no access. This design is useful when a reviewer needs to see everything but submitters should not interfere with one another.

> [!warning]+ Sticky does not stop reading
>
> If files in the drop box are mode `644`, any group member can read them. Set file modes and umask appropriately when confidentiality matters, as described in [[Umask]].

## Worked Example: Observing the Sticky Rule

A safe lab demonstration uses two local accounts and files they own.

```bash
sudo useradd -m sticky1 2>/dev/null
sudo useradd -m sticky2 2>/dev/null
mkdir -p /tmp/lab-sticky-demo
sudo chown sticky1:sticky1 /tmp/lab-sticky-demo
sudo chmod 1777 /tmp/lab-sticky-demo
sudo -u sticky1 touch /tmp/lab-sticky-demo/owned-by-1
sudo -u sticky2 rm /tmp/lab-sticky-demo/owned-by-1 2>&1 | head -n 2
sudo -u sticky1 rm /tmp/lab-sticky-demo/owned-by-1
ls -la /tmp/lab-sticky-demo
```

The second user's removal fails, and the owner's removal succeeds. Now repeat without the sticky bit:

```bash
sudo chmod 0777 /tmp/lab-sticky-demo
sudo -u sticky1 touch /tmp/lab-sticky-demo/owned-by-1
sudo -u sticky2 rm /tmp/lab-sticky-demo/owned-by-1
ls -la /tmp/lab-sticky-demo
```

The file is now removed by the non-owner, which shows exactly what the bit prevents. Clean up the directory and users after the exercise.

## Troubleshooting Sticky Directory Issues

If users cannot delete their own files in a sticky directory, check ownership with `stat`. The sticky rule keys on the file owner, so a file created by a service account cannot be deleted by a user who merely has write access to the directory.

If a world-writable directory lacks the sticky bit, restore it with `chmod +t`. Verify with `ls -ld` that the final character is `t`, not `T`. An uppercase `T` means the other-execute bit is missing, which prevents ordinary users from traversing the directory and makes it useless for its purpose.

If an application cannot replace a file in `/tmp` because it uses a fixed path, the problem is usually not the sticky bit but a file owned by a different user. Use a unique name from `mktemp`, as described in [[tmp-directory]], instead of reusing a shared name.

Finally, remember that the sticky bit does not restrict reading or writing to files whose own modes allow it. Audit those modes separately with `find -perm`, as described in [[Filesystem-Permissions]].

## Sticky Bit and Directory Planning

When designing a shared directory, decide whether the sticky bit belongs there based on who can create entries. If only one trusted group can write, the bit adds little. If a broad set of users can write, it is essential. The classic world-writable scratch directory uses mode `1777`; a group-only drop box might use `3770` to combine setgid inheritance with sticky protection.

```bash
stat -c '%a %A %U %G %n' /tmp /var/tmp /dev/shm /srv/dropbox 2>/dev/null
```

Look at the final character of the symbolic mode. A lowercase `t` means sticky and other-execute are both set. An uppercase `T` means sticky is set but other-execute is not, which usually prevents the intended users from traversing the directory. Fix it with `chmod o+x` rather than changing the whole mode.

## Sticky Bit in Incident Response

An attacker who wants to maintain a foothold in a shared directory may create files with names that other users are expected to use. The sticky bit prevents deletion of those files by non-owners, which can be inconvenient during cleanup. An administrator or directory owner can remove them, which is one reason shared directories should have a clearly identified owner.

```bash
ls -ld /tmp
sudo find /tmp -maxdepth 1 ! -user root -printf '%u %p\n' 2>/dev/null | head -n 20
sudo lsof +D /tmp 2>/dev/null | head -n 20
```

Check whether suspicious files belong to a real account or a deleted user ID. Files with no matching account may be leftover attacker artifacts. Inspect open files before removal, because a running process may still be using them, as described in [[Inodes]].

During cleanup, prefer quarantining files over deleting them if they may be evidence. Move them to a protected directory owned by the responder, record the original path and metadata, and then investigate. See [[Filesystem-Security]] for the broader response workflow.

## Summary

The sticky bit changes a shared directory so that only a file's owner, the directory's owner, or root can delete or rename entries. It is what makes `/tmp` and similar world-writable directories safe enough for multi-user systems, and it blocks classic delete-and-replace symlink attacks. Set it with `chmod +t`, audit with `find -perm -1000` and checks for world-writable directories lacking `1000`, and remember that it does not protect confidentiality or integrity of file contents.

## References

- [man page: chmod(1)](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: inode(7)](https://man7.org/linux/man-pages/man7/inode.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Filesystem Hierarchy Standard 3.0 — /tmp](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03s18.html) — Linux Foundation, 2015. Accessed 2026-11-25.
- [Linux Kernel Documentation — protected_symlinks](https://docs.kernel.org/admin-guide/sysctl/fs.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [man page: find(1)](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [MITRE CWE-59 — Improper Link Resolution Before File Access](https://cwe.mitre.org/data/definitions/59.html) — MITRE, current. Accessed 2026-11-25.
- [MITRE ATT&CK — File and Directory Permissions Modification](https://attack.mitre.org/techniques/T1222/) — MITRE, current. Accessed 2026-11-25.
