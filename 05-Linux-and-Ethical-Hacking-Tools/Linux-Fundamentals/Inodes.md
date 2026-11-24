---
title: Inodes
aliases:
  - Inode
  - Index Node
  - Inode Number
tags:
  - linux
  - filesystem
  - internals
  - forensics
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Inodes

> [!info]+ Key idea
>
> An inode is the filesystem object that stores a file's metadata and the addresses of its data blocks, but not its name. Names live in directory entries that point to inode numbers, which is why a file's identity is its inode rather than its path.

## Introduction

If you ask Linux what a file really is, the answer is not its name. A file is an inode: a numbered record that holds its type, permissions, owner, group, size, timestamps, link count, and the locations of its data blocks. The name you type is just a label in a directory that points to that number. This distinction explains hard links, why renaming a file preserves its identity, why deleting a file may not immediately free its space, and how forensic tools recover evidence.

The inode concept sits at the centre of the VFS model described in [[Linux-Filesystem-Hierarchy]]. The superblock, introduced there, records how many inodes a filesystem has and where its inode table lives. The dentry cache maps names to inodes for fast lookup, and the page cache holds the file data once it is read. This note deepens all four pieces, with a diagram showing how directory entries, inodes, and data blocks relate.

Understanding inodes is practical. `stat` reveals them, `find` can search by them, and `df -i` shows when a filesystem is running out of them. Security analysts use inode numbers to correlate a file across copies, name changes, and mount points. See [[Hard-Links]] and [[Symbolic-Links]] for the two kinds of link that build on this model.

## What an Inode Contains

Although the exact layout varies by filesystem, an inode generally stores:

- File type: regular file, directory, symbolic link, device node, FIFO, or socket.
- Permission bits and special bits, described in [[Filesystem-Permissions]] and [[Special-Permissions]].
- User ID and group ID of the owner, described in [[Ownership]].
- Size in bytes.
- Link count, which is how many directory entries point to the inode.
- Timestamps: access time, modification time, change time, and on some filesystems creation or birth time.
- Pointers to the data blocks, either direct block addresses or extents.
- Flags such as immutable or append-only, described in [[File-Attributes]].
- Space for extended attributes or pointers to them, used by ACLs and security labels.

Notably absent is the filename. That is stored in a directory entry, a structure that maps a name to an inode number. This separation is the key design decision.

On ext4, an inode is 256 bytes. The first part holds the metadata, and the rest holds block pointers. Older ext filesystems used a fixed scheme of twelve direct pointers, one singly indirect pointer, one doubly indirect pointer, and one triply indirect pointer, which allowed files up to a certain maximum size. Ext4 replaced this with extents, where an entry records a starting block and a length, greatly reducing metadata for large contiguous files.

Inspect an inode's contents indirectly with `stat`:

```bash
stat /etc/passwd
```

The output includes the inode number, the number of links, the device, the mode, the owner and group, the size in bytes and blocks, and the four timestamps. Read them carefully:

- Access time changes when the file is read.
- Modify time changes when the file's content changes.
- Change time changes when the inode's metadata changes, such as a permission change.
- Birth time, where supported, is when the inode was created.

The difference between modify and change time is a common source of confusion. A `chmod` command changes the metadata, so it updates the change time but not the modify time.

## The Relationship Between Names, Inodes, and Data

The diagram below shows the core relationship. Two directory entries with different names point to the same inode, and that inode points to data blocks on disk. This is the structure behind hard links, which are explained in [[Hard-Links]].

```mermaid
flowchart LR
    D1["Directory entry: report.txt"] --> INODE["Inode 12345"]
    D2["Directory entry: copy.txt"] --> INODE
    INODE --> META["Metadata: mode owner size times link count"]
    INODE --> EXT["Extent list: block ranges"]
    EXT --> B1["Data block A"]
    EXT --> B2["Data block B"]
```

Reading the diagram from left to right: names live in directories, a directory entry resolves a name to an inode number, the inode holds metadata and block information, and the block information locates the actual data. Note that both names reach the same inode and therefore the same data. Deleting one name only removes its directory entry; the inode and data persist as long as another name or an open file descriptor references them.

A directory is itself a file whose data is a list of directory entries. When you list a directory, the kernel reads that list and, for each entry, looks up the named inode to display its details. This is why `ls -li` shows the inode number of each entry:

```bash
ls -li /etc | head -n 15
```

The first column is the inode number. You will notice that `.` and `..` appear as entries with their own inode numbers, pointing to the current and parent directories.

## Directories, Dentries, and Lookups

When the kernel resolves a path such as `/var/log/syslog`, it performs a sequence of operations:

1. It starts from the root dentry, which refers to the root inode of the mounted filesystem.
2. It looks up the name `var` in the root directory's entry list, obtaining the inode number for `/var`.
3. It repeats for `log` and then `syslog`.
4. It returns the final inode and dentry to the caller.

The dentry cache stores the results of these lookups in memory. If the same path is resolved again, the kernel can often reuse cached dentries without reading directory blocks from disk. This is one reason repeated path operations are fast. The dentry object is distinct from the on-disk directory entry: the on-disk structure persists, while the dentry is an in-memory cache object managed by the VFS.

A negative dentry is a cached record that a name does not exist. This speeds up repeated failed lookups, but it can briefly delay visibility of a newly created file in unusual distributed-filesystem scenarios. That is an advanced concern beyond ordinary local use.

## Practical: Inspecting Inodes

The following commands are read-only and safe.

Show the inode number and link count of a file:

```bash
stat -c 'inode=%i links=%h size=%s mode=%a owner=%U group=%G' /etc/passwd
```

The `%i` placeholder prints the inode number and `%h` prints the hard link count. This compact form is useful in scripts.

Show inode numbers in a listing:

```bash
ls -li /bin/sh /usr/bin/sh 2>/dev/null
```

Compare the numbers to see when two paths are the same inode, which indicates a hard link or an alias. On merged systems, `/bin/sh` and `/usr/bin/sh` may share an inode.

Find a file by its inode number within a filesystem:

```bash
find /home -inum 12345 -ls 2>/dev/null
```

This is useful when a forensic hint gives you an inode number but not a path. Inode numbers are unique only within a filesystem, so restrict the search to the right mount point.

Show inode usage on all filesystems:

```bash
df -i
```

This reports the total inodes, used inodes, free inodes, and the percentage in use. A filesystem can run out of inodes while still having free disk space, especially if it holds millions of small files. See [[Disk-Usage]].

Count the inodes used in a directory tree:

```bash
find /var/log -type f | wc -l
```

This approximates how many file inodes a tree consumes. Actual usage also includes directories and other object types.

Trace system calls to see inode lookups:

```bash
strace -e trace=openat,statx,readlink cat /etc/hostname 2>&1 | head -n 20
```

`strace` intercepts system calls. Install it with `sudo apt install strace` if needed. This is an advanced way to observe how a program reaches a file; the output is illustrative and varies by kernel version and library.

> [!warning]+ Read-only inspection
>
> All commands here only read metadata. Do not modify inodes with low-level tools while learning. Filesystem repair utilities can destroy data if used carelessly.

## Inode Exhaustion

Because many filesystems allocate a fixed number of inodes at creation time, it is possible to fill the inode table while disk space remains. This typically happens with workloads that create huge numbers of tiny files, such as mail spools, cache directories, or uncontrolled temporary files.

Symptoms include errors saying "No space left on device" even though `df -h` shows free space. The diagnostic is `df -i`, which reveals a high inode usage percentage. Remediation options include:

- Removing the files that consume inodes, usually old cache or queue entries.
- Reformatting with a higher inode ratio, which is a destructive operation requiring a backup.
- Choosing a filesystem with dynamic inode allocation, such as XFS or Btrfs, for that workload.

This is a good example of why a security analyst needs to understand both space and inode accounting. An attacker who wants to cause denial of service can create many tiny files rather than large ones.

## Inodes and Deletion

Deleting a file with `rm` performs two main actions: it removes the directory entry and it decrements the inode's link count. When the link count reaches zero and no process has the file open, the filesystem marks the inode and its blocks as free. Until then, the data remains.

This has several consequences:

- A file with multiple hard links survives deletion of any one name. See [[Hard-Links]].
- A file that is still open by a process continues to exist even after its last name is removed. The process can still read and write it through its file descriptor. This is why updating a package while a service is running may leave the service using the old version until it restarts.
- Deleted data may remain recoverable until the blocks are reused. This is the basis of file recovery tools and a reason that secure deletion is difficult on modern filesystems, especially with copy-on-write and solid-state storage.

You can observe the open-but-deleted state in a lab:

```bash
sudo lsof +L1 2>/dev/null | head -n 20
```

The `+L1` option selects files with fewer than one link, which means deleted but still open. This is a useful troubleshooting and forensic check.

## Inodes, File Descriptors, and the VFS File Object

An inode represents a persistent file, but a process does not address inodes directly. When a program calls `open`, the kernel creates a file object and returns a file descriptor, a small integer that indexes a per-process table. The file object records the current offset, the access mode, and a pointer to the inode or dentry. Multiple file descriptors can refer to the same file object through duplication, and multiple processes can open the same inode independently.

The planned File-Descriptors note in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` covers this in detail. The important point here is the layering: a name resolves to a dentry, a dentry points to an inode, an open creates a file object, and the process holds a descriptor. Understanding these layers makes tools such as `lsof` and `/proc/<pid>/fd`, described in [[proc-directory]], much easier to interpret.

## Security Analysis

Inodes are relevant to security in several ways.

- Identity tracking. Because an inode number identifies a file within a filesystem, analysts can track a file through renames and hard links. An attacker who renames a malicious binary cannot change its inode number.
- Link-count anomalies. A file with an unexpectedly high link count may have hard links planted in multiple locations, a persistence technique that survives deletion of the original path. Audit with `find -links +1`.
- Inode exhaustion attacks. Creating millions of small files can deny service by exhausting inodes. Monitoring `df -i` and setting quotas are the defences.
- Timestamp forensics. The access, modify, change, and birth times help reconstruct activity. Attackers may try to alter them with tools such as `touch`, though the change time is difficult to set directly. See [[File-Attributes]] for related metadata controls.
- Immutable protection. Setting the immutable flag modifies the inode's flags and prevents modification or deletion of the file even by root until the flag is removed. See [[File-Attributes]].
- Extended attributes and labels. SELinux and ACL information is stored in extended attributes associated with the inode. Filesystems without xattr support cannot carry these controls. See [[ACLs]].

Detection engineering uses inode numbers in alerts, monitors link counts, and watches for unusual inode creation rates. Remediation includes removing unexpected hard links, restoring flags, and applying quotas.

## Advanced Topics

### Inode allocation and locality

When a file is created, the filesystem chooses a free inode, often near its parent directory to improve locality. Ext4 uses block groups, each with its own inode table and bitmap, which speeds allocation and keeps related data close. Understanding locality matters for performance tuning and for forensic carving, because related files may be physically near one another.

### Inode reuse and forensic limits

When an inode is freed, its number can later be assigned to a different file. An inode number alone is therefore not a permanent identifier. Stronger correlation uses the pair of device number and inode number, plus the creation time where available. Even then, a reboot or filesystem repair may change details.

### Large files and indirect blocks

Classic ext filesystems used direct and indirect block pointers: twelve direct pointers for small files, then singly, doubly, and triply indirect pointers for larger ones. Each indirect block contains a list of addresses, adding a level of indirection and an extra disk read. Ext4 extents replaced this scheme with ranges, which reduces the number of pointers needed for large contiguous files and improves performance.

### Inodes on non-ext filesystems

XFS allocates inodes dynamically in allocation groups, so it does not suffer from the fixed-count exhaustion problem in the same way. Btrfs uses a different object model and does not expose traditional inode numbers identically for all objects. Virtual filesystems such as procfs create inodes on the fly when a directory is read. These differences are why `stat` output should be interpreted with the filesystem type in mind, which you can check with `findmnt -T`.

## Common Misconceptions

- "The inode stores the filename." It does not; names live in directory entries.
- "An inode number is unique across the whole system." It is unique only within a filesystem.
- "`rm` immediately erases data." It removes a name and decrements the link count; data persists until no references remain.
- "Changing a filename changes the inode." Renaming changes a directory entry, not the inode.
- "A directory is not a file." A directory is a special file whose contents are name-to-inode mappings.

## Worked Example: Investigating an Inode

A single file can tell you a great deal when you combine the right commands. Use a lab file and inspect it from several angles.

```bash
cd ~/lab-attrs 2>/dev/null || mkdir -p ~/lab-inodes && cd ~/lab-inodes
echo 'inode demonstration' > sample.txt
ino=$(stat -c '%i' sample.txt)
echo "inode=$ino"
stat -c 'device=%d inode=%i links=%h blocks=%b size=%s mode=%a' sample.txt
find /home -xdev -inum "$ino" -printf '%p\n' 2>/dev/null
ls -li sample.txt
```

The device number plus the inode number forms the identity of the file within the system. The link count tells you how many names point to it. The block count tells you how much storage it occupies, which may differ from the apparent size for sparse files, as described in [[Disk-Usage]].

Now observe what renaming does:

```bash
mv sample.txt renamed.txt
stat -c 'inode=%i links=%h %n' renamed.txt
```

The inode number is unchanged. This is why an application that holds the file open continues to write to the same object after a rename, and why atomic replacement uses rename as a building block. A text editor that saves by creating a new temporary file and renaming it over the original does change the inode, which is why it can break hard links, as described in [[Hard-Links]].

Delete the file and observe that the inode number can later be reused by a different file. This is why forensic tools combine inode number with timestamps and content rather than relying on the number alone.

## Inodes and File Recovery

Understanding inodes clarifies what recovery tools actually do. When a file is deleted, its directory entry is removed and its inode is marked free, but the data blocks often remain unchanged until reused. A recovery tool scans free inodes or raw blocks looking for recognisable structures and reconstructs names where possible. The chance of success drops as the filesystem continues to allocate blocks, which is why the first response to accidental deletion is to stop writing to that filesystem.

On copy-on-write filesystems and solid-state storage, the picture is more complicated. Old versions may persist in snapshots, and the flash translation layer may have already erased physical blocks. Encryption also changes the recovery equation, because without the key the recovered blocks are unreadable. These limits are why backups, described in [[Disk-Usage]], are a more reliable answer than recovery tools.

## Inode Metadata in Security Investigations

Inode fields are useful evidence. The link count can reveal hidden hard links planted by an attacker. The change time records metadata changes even when content is untouched, which can expose a permission change made during an intrusion. The birth time, where the filesystem supports it, can show when a file was first created.

Collect the metadata before modifying anything:

```bash
stat suspicious-file
find /home -xdev -samefile suspicious-file -printf '%p\n' 2>/dev/null
sudo lsof suspicious-file 2>/dev/null
```

The `-samefile` test finds all hard links to the same inode without manually copying the number. `lsof` shows whether a process still has the file open. Record these details in an incident log before removing anything, because deletion destroys the evidence.

Attackers sometimes use `touch` to manipulate access and modification times. The change time is harder to set directly, so a mismatch between modification time and change time can be a useful clue. Interpret it carefully, because legitimate tools also update metadata.

## Inode Tables and Allocation Bitmaps

The inode table is a fixed region on traditional ext filesystems, and a bitmap records which inode entries are free. When a file is created, the kernel searches the bitmap for a free entry, initialises it, and returns its number. When a file is deleted, the entry is marked free and can later be reused. This is why inode numbers are recycled and why a number alone is not a permanent identifier.

Ext filesystems group blocks and inodes into block groups. Each group has its own inode table and bitmaps, which reduces contention and keeps related files close together. The superblock, described in [[Linux-Filesystem-Hierarchy]], records how many inodes exist in total and where the tables begin. Backup superblocks repeat this information so that recovery is possible after damage.

```bash
sudo dumpe2fs -h /dev/sda1 2>/dev/null | grep -i 'inode count\|free inodes\|inode size\|blocks per group'
df -i /
```

The output shows the fixed inventory. Compare the free inode count with `df -i`; if free inodes are close to zero, creating files will fail even when blocks are available, as described in [[Disk-Usage]].

## Extents and Large Files

Older ext filesystems stored a list of block addresses in each inode: twelve direct pointers, then singly, doubly, and triply indirect blocks. A file of a few megabytes needed only direct pointers, but a large file needed extra blocks dedicated to address lists, and reading a block far into the file could require several disk reads just to find its address.

Ext4 introduced extents. An extent records a starting block and a length, so a contiguous file needs only a few entries even when it is very large. This improves both space efficiency and read performance. It also changes what a forensic analyst sees when examining raw inode structures, because the data is not a simple pointer list.

The inode still stores the file's size and block count, which is why `stat` can report both. The apparent size may be much larger than the allocated blocks for a sparse file, as described in [[Disk-Usage]].

## Inodes and Hard Links in Backup Systems

Backup systems that preserve hard links must track inode identity. If a backup tool copies each name independently, it creates separate files with separate inodes and loses the link relationship. Restoring such a backup doubles the storage used and changes the semantics of the data.

Tools that support link preservation record the device and inode numbers of each file and recreate links on restore. When evaluating a backup solution, test this explicitly:

```bash
echo 'dedup test' > /tmp/lab-original
ln /tmp/lab-original /tmp/lab-linked
stat -c '%d:%i %h %n' /tmp/lab-original /tmp/lab-linked
```

Both lines should show the same device and inode with a link count of two. After a backup and restore, repeat the check. If the numbers differ, the tool did not preserve links. This matters for deduplicated backups and for any workflow that relies on hard links, as described in [[Hard-Links]].

## Summary

An inode is the numbered metadata record that defines a file's identity, permissions, ownership, timestamps, link count, and data locations. Names are separate directory entries that point to inode numbers, a design that enables hard links and explains deletion behaviour. Tools such as `stat`, `ls -li`, `find -inum`, and `df -i` make the model visible, and the concept underpins permissions, links, forensics, and inode-exhaustion attacks.

## References

- [man page: inode(7)](https://man7.org/linux/man-pages/man7/inode.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — VFS](https://docs.kernel.org/filesystems/vfs.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [ext4 Documentation — Inodes](https://docs.kernel.org/filesystems/ext4/inodes.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [man page: stat(1)](https://man7.org/linux/man-pages/man1/stat.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: find(1)](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: df(1)](https://man7.org/linux/man-pages/man1/df.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: lsof(8)](https://man7.org/linux/man-pages/man8/lsof.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
