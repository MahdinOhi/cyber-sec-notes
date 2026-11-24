---
title: Hard Links
aliases:
  - Hard Link
  - ln
  - Link Count
tags:
  - linux
  - filesystem
  - inodes
  - commands
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Hard Links

> [!info]+ Key idea
>
> A hard link is an additional directory entry that points to an existing inode, so two names refer to exactly the same file with no copy of the data. Hard links cannot cross filesystems or normally point to directories, and they survive deletion of the original name.

## Introduction

Suppose you want two names for the same file without using extra disk space. A hard link gives you that: it adds a new name in a directory that points to the same inode as the original. Editing through either name changes the same data, deleting one name leaves the other working, and both names share the same permissions, owner, and timestamps because all of those live in the shared inode.

This behaviour follows directly from the inode model described in [[Inodes]]. A filename is a directory entry mapping a name to an inode number, so creating a hard link simply adds another mapping. There is no special file type involved and no extra metadata beyond the new directory entry.

Hard links are used for package management efficiency, backup systems, and deduplication, and they are a common forensic topic because an attacker can use them to hide a file behind an innocent name. This note explains how hard links work, how to create and find them, how they differ from symbolic links, and what security issues they raise. See [[Symbolic-Links]] for the other kind of link.

## How Hard Links Work

Every inode has a link count, which records how many directory entries point to it. Creating a hard link increments the count; deleting a name decrements it. When the count reaches zero and no process holds the file open, the filesystem frees the inode and its data blocks.

The diagram shows two directory entries pointing to one inode. Both names reach the same metadata and the same data blocks.

```mermaid
flowchart LR
    D1["Directory entry: original.txt"] --> INODE["Inode 12345 link count 2"]
    D2["Directory entry: alias.txt"] --> INODE
    INODE --> META["Shared metadata: mode owner size times"]
    INODE --> DATA["Shared data blocks on disk"]
```

A quick experiment makes this concrete:

```bash
mkdir -p ~/lab-hardlinks
cd ~/lab-hardlinks
echo 'shared content' > original.txt
ln original.txt alias.txt
ls -li
stat -c '%n inode=%i links=%h' original.txt alias.txt
```

The `ln` command with two arguments creates a hard link. The `-i` option of `ls` prints inode numbers, and the output shows that both names have the same number and a link count of 2. Editing `alias.txt` changes the content visible through `original.txt`, because there is only one set of data blocks.

Delete one name and the other continues to work:

```bash
rm original.txt
cat alias.txt
stat -c '%n inode=%i links=%h' alias.txt
```

The link count drops to 1. The data was not deleted because a name still points to the inode.

> [!note]+ No original and copy
>
> After creating a hard link, neither name is more important than the other. They are equal references to the same inode. Calling one "the original" is just a human habit.

## Constraints on Hard Links

Hard links have two important restrictions that follow from their design.

- They cannot cross filesystem boundaries. An inode number is meaningful only within one filesystem, so a directory entry on another mount cannot refer to it. Attempting to link across filesystems produces an error such as "Invalid cross-device link". This is why `ln /home/file /tmp/file` often fails when `/tmp` is a tmpfs.
- Ordinary users cannot hard-link directories. The kernel normally forbids this to prevent cycles in the directory tree, which would break path resolution and cleanup tools. Root may be able to create directory hard links on some filesystems with low-level tools, but this is strongly discouraged. Note that `.` and `..` are special directory entries that behave like internal links and are handled by the kernel.

Check which filesystem a target is on before linking:

```bash
findmnt -T /home/user/file
findmnt -T /tmp
```

If the two paths resolve to different filesystems, a symbolic link is the appropriate tool. See [[Symbolic-Links]] and [[Mounting]].

## Practical: Creating and Finding Hard Links

The following commands are read-only except for the lab creation steps shown earlier.

Create a hard link with a specific name:

```bash
ln target.txt newname.txt
```

Syntax is `ln source destination`, where the destination does not yet exist. If the destination exists, `ln` fails unless you use `-f` to force replacement, which removes a name and should be done carefully.

Show link counts in a listing:

```bash
ls -l ~/lab-hardlinks
```

The second column in a long listing is the link count. A regular file with a count above 1 has hard links.

Find all files with more than one link:

```bash
sudo find /home /var -xdev -type f -links +1 -printf '%n %i %p\n' 2>/dev/null | head -n 30
```

The `-links +1` test matches files with a link count greater than one, and `-xdev` keeps the search on one filesystem at a time. This is a useful audit for unexpected hard links.

Find other names for a known inode:

```bash
inode=$(stat -c '%i' ~/lab-hardlinks/alias.txt)
sudo find /home -xdev -inum "$inode" -ls 2>/dev/null
```

This resolves every name pointing to the same inode within the filesystem. It is a practical forensic technique.

Compare copies with hard links:

```bash
cp --link ~/lab-hardlinks/alias.txt ~/lab-hardlinks/third.txt
ls -li ~/lab-hardlinks
```

The `--link` option of `cp` creates a hard link instead of copying data. By contrast, a normal `cp` creates a new inode with the same content.

Hard links and backups interact in a subtle way. A backup tool that reads every name may store the same data multiple times unless it recognises shared inodes. Conversely, restoring from a backup usually breaks hard-link relationships, producing independent copies. Deduplicating backup systems deliberately use hard links to store one copy of identical data.

> [!warning]+ Editing through one name affects all
>
> A text editor that saves by writing to a temporary file and renaming it will break the hard link, because the new file gets a new inode. Other editors write in place and preserve the link. This behaviour matters when you expect changes to propagate.

## Hard Links in the System

Hard links appear in ordinary system design:

- Package managers may hard-link duplicate files between packages to save space.
- `/usr/bin` sometimes contains hard-linked aliases for the same tool, where different names change program behaviour based on `argv[0]`. BusyBox-style utilities use this pattern, though symbolic links are more common on modern distributions.
- Snapshot and deduplication tools use hard links to represent unchanged files across snapshots.
- Git object stores and content-addressable storage avoid duplication through hashing rather than hard links, but similar ideas apply.

Web servers and sandboxes sometimes use hard links as a lightweight copy mechanism. Because a hard link grants access to the same inode, permissions are shared; changing the mode through one name changes it for all names.

## Security Analysis

Hard links have several security implications.

- Hiding files. An attacker can create a hard link to a malicious binary under an innocuous name in a directory that is not closely monitored. Because the inode is shared, the file remains accessible even if the original path is deleted.
- Persistence across deletion. Security tools that delete a known malicious path may miss hard links elsewhere. The file survives while any link remains, and it can be restored by creating a new name.
- Access through a permitted path. If a user cannot read a file directly but can create a hard link to it in a directory they control, the link still points to the same inode and still obeys the inode's permissions, so this does not bypass read protection. However, it can change the apparent path and confuse path-based controls. This is why some systems restrict hard links to files the user owns, using the `fs.protected_hardlinks` sysctl.
- Link-count anomalies. An unexpected link count above one on a sensitive file deserves investigation. Audit with `find -links +1`.
- Forensics. Inode numbers and link counts help analysts connect artefacts across locations and track attacker tools through renames.

The `fs.protected_hardlinks` sysctl is a defence that prevents users from hard-linking files they do not own or cannot read. Check it with:

```bash
sysctl fs.protected_hardlinks
cat /proc/sys/fs/protected_hardlinks
```

A value of `1` means the protection is active, which is the default on modern distributions. This sysctl is documented in [[proc-directory]] and the kernel sysctl documentation.

Detection engineering includes alerting on new links to sensitive binaries, auditing link counts, and correlating inode numbers across endpoints. Remediation includes removing all links to a malicious inode, not just the known path, and verifying that no process still holds the file open, which you can check with `lsof +L1`.

## Hard Links Versus Symbolic Links

The table summarises the differences, which are examined further in [[Symbolic-Links]].

| Property | Hard link | Symbolic link |
|---|---|---|
| What it is | Another name for the same inode | A file containing a path to another file |
| Inode number | Same as target | Different from target |
| Crosses filesystems | No | Yes |
| Can point to directories | Normally no | Yes |
| Works if target is renamed | Yes | No, link breaks |
| Works if target is deleted | Yes, while any link remains | No, becomes dangling |
| Permissions | Shared with target | Own permissions are mostly irrelevant |
| Link count effect | Increments target's link count | Does not change target's link count |

## Advanced Topics

### Hard links and rename operations

Renaming a file changes a directory entry, not the inode. The inode number and link count stay the same, and any hard links continue to work. Atomic renames on the same filesystem are a key building block of safe file replacement: write a new file, then rename it over the old one so that readers see either the old or the new version, never a partial file. This pattern is used by package managers and editors.

### Hard links on copy-on-write filesystems

On Btrfs and some other copy-on-write filesystems, a hard link may behave differently when one name is later modified. The filesystem may break the sharing through copy-on-write so that the other name retains the old content, which differs from traditional Unix semantics. Always test behaviour on the specific filesystem before relying on hard links for sharing.

### Link counts and open descriptors

A file can be kept alive by either a directory entry or an open file descriptor. The link count counts only directory entries, so a file with link count zero can still exist if a process has it open. This is why `lsof +L1` is the right tool for detecting deleted-but-open files, as described in [[Inodes]].

### Hard link limits and quotas

Because a hard link adds a directory entry but no data blocks, quotas based on disk blocks are not affected by creating links. Quotas based on inode counts are affected only if the link requires a new inode, which it does not. Some filesystems enforce a maximum link count per inode, for example 65,000 on ext4, which is rarely reached in practice.

## Common Misconceptions

- "A hard link is a shortcut." It is another name for the same inode, not a pointer with its own metadata.
- "Hard links can point anywhere." They cannot cross filesystems and cannot normally point to directories.
- "Deleting the original deletes the data." Data survives until the last link and last open descriptor are gone.
- "A hard link has its own permissions." Permissions live in the shared inode, so all names see the same mode.

## Hard Links in Package and Backup Systems

Hard links are a quiet workhorse of storage efficiency. Package managers sometimes use them when two packages install identical files, so the data is stored once. Backup tools use them to represent unchanged files across snapshots: a new snapshot can consist mostly of directory entries pointing to existing inodes, which makes it fast and space-efficient.

```bash
sudo find /usr/share -xdev -type f -links +1 -printf '%n %i %p\n' 2>/dev/null | head -n 20
```

A link count above one is common in these trees. It is not a security finding by itself. Investigate when the links point somewhere unexpected or when a sensitive file has links in locations you do not recognise.

The deduplication use has a downside. Because all names share one inode, changing the content through one name changes all of them unless the filesystem uses copy-on-write semantics. A backup system that wants to preserve an old version must break the link deliberately. On Btrfs, copy-on-write can break sharing automatically when one name is modified, which differs from traditional Unix behaviour, as described in [[Filesystem-Types]].

## Worked Example: Finding Every Name of a File

This workflow is useful in an incident investigation. Suppose a suspicious binary is found at one path and you need to know whether it is linked elsewhere.

```bash
suspect=/home/labuser/suspicious-tool
ino=$(stat -c '%i' "$suspect")
dev=$(stat -c '%d' "$suspect")
echo "device=$dev inode=$ino"
sudo find / -xdev -inum "$ino" -printf '%p\n' 2>/dev/null
sudo find / -xdev -samefile "$suspect" -printf '%p\n' 2>/dev/null
```

Run the search once per mount point because inode numbers are only unique within a filesystem. The `-samefile` form is more readable and avoids handling the numbers directly. Record every path, check each one, and remove all of them during cleanup. Removing only the first path leaves the file alive through the other names.

Check whether a process holds it open:

```bash
sudo lsof "$suspect" 2>/dev/null
sudo lsof +L1 2>/dev/null | head -n 20
```

If a process has it open, stop the process before or after removal depending on your response plan. A running process continues to use the inode even after all names are removed, as described in [[Inodes]].

> [!warning]+ Investigation scope
>
> Only investigate systems you are authorised to assess. Collect evidence before removal and follow your organisation's incident response procedure.

## Hard Links and Security Controls

Some systems set the `fs.protected_hardlinks` sysctl to prevent a user from creating a hard link to a file they do not own or cannot read. This closes a class of attacks where a link is used to change a file's apparent path in order to confuse a path-based control.

```bash
sysctl fs.protected_hardlinks 2>/dev/null
cat /proc/sys/fs/protected_hardlinks 2>/dev/null
```

A value of `1` means the protection is active. It does not stop a user from linking their own files, and it does not stop root, so it is a layer rather than a complete answer. See [[proc-directory]] for the procfs interface and [[Filesystem-Security]] for the layered model.

Another control is to avoid path-based security rules where possible. A rule that protects `/home/labuser/bin/tool` may not protect a hard link at `/tmp/tool` pointing to the same inode. Identity-based controls such as ownership and mandatory access labels follow the file rather than the path.

## Summary

A hard link adds a directory entry that points to an existing inode, creating a second name for the same file with no duplicated data. The link count tracks how many names exist, and the file survives until the count reaches zero and no descriptor remains open. Hard links cannot cross filesystems or normally reference directories, which is why symbolic links exist for those cases. Their identity-preserving behaviour is useful for deduplication and important in forensics and hardening.

## References

- [man page: link(2)](https://man7.org/linux/man-pages/man2/link.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: ln(1)](https://man7.org/linux/man-pages/man1/ln.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: inode(7)](https://man7.org/linux/man-pages/man7/inode.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — protected_hardlinks and protected_symlinks](https://docs.kernel.org/admin-guide/sysctl/fs.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [man page: find(1)](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: lsof(8)](https://man7.org/linux/man-pages/man8/lsof.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Masquerading](https://attack.mitre.org/techniques/T1036/) — MITRE, current. Accessed 2026-11-25.
