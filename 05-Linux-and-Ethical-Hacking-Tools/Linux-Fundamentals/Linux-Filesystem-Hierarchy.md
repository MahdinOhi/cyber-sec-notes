---
title: Linux Filesystem Hierarchy
aliases:
  - Filesystem Hierarchy Standard
  - FHS
  - Linux Directory Structure
tags:
  - linux
  - filesystem
  - fhs
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Filesystem Hierarchy

> [!info]+ Key idea
>
> The Linux filesystem hierarchy is a single tree of directories rooted at `/`, standardised by the Filesystem Hierarchy Standard (FHS) so that users, programs, and administrators can find files in predictable places. Understanding this layout is the map you need before you can reason about permissions, storage, or security on a Linux system.

## Introduction

When you log in to a Linux system and type `ls /`, you are looking at the top of one big tree. Unlike Windows, which gives each disk a separate letter such as `C:` or `D:`, Linux presents every storage device, every partition, and even many kernel data structures as branches of one unified directory tree. There is no "C drive"; there is only the root directory `/`, and everything else lives somewhere underneath it.

This design is not accidental. It comes from Unix, where the idea of "everything is a file" means that documents, device drivers, running processes, and kernel settings are all reached through the same namespace using the same tools. Once you understand the tree, the same commands work everywhere: `cat`, `ls`, `cd`, and `stat` treat a text file, a disk partition, and a process's memory the same way.

This note gives you the map. It explains why the top-level directories exist, how the FHS defines them, and how the kernel actually turns a path such as `/etc/passwd` into bytes on a disk. It also shows you the practical commands for exploring the hierarchy and the security reasons the layout matters. Directory-specific notes such as [[Root-Directory]], [[etc-directory]], [[usr-directory]], and [[var-directory]] go deeper on individual branches.

## History and the Filesystem Hierarchy Standard

Early Unix systems in the 1970s had a small, informal layout: `/bin` for commands, `/dev` for devices, `/etc` for configuration, and `/usr` for user programs. As Unix spread to many vendors, the layouts drifted apart, which made software hard to port. In the 1990s the Linux community created the Filesystem Hierarchy Standard (FHS) to agree on a common layout. Version 3.0, published in 2015, is the current version and is maintained by the Linux Foundation.

The FHS does not dictate exactly what an operating system must do; it defines conventions. It answers questions such as: which directories must exist, what kind of data belongs in each, and which directories may be shared between machines or mounted read-only. A distribution that follows the FHS lets a program assume, for example, that configuration lives in `/etc` and that temporary files can be placed in `/tmp`.

> [!note]+ Why standards matter
>
> A standard is an agreed set of rules so that different systems behave the same way. The FHS is why a package built for Ubuntu can be installed on Debian or Fedora without the installer guessing where files should go. For a security analyst, the standard is equally useful: if a file appears in a place where it does not belong, that is often a sign of malware or a misconfiguration.

## The Single Root and the Tree Model

Every path in Linux starts at `/`, called the root directory. This is not the same as the root user's home directory (that is `/root`); it is the top of the entire namespace. Pathnames can be absolute or relative:

- An absolute path starts at `/` and is unambiguous, for example `/var/log/syslog`.
- A relative path starts from the current working directory, for example `../notes/file.txt`.

The kernel resolves a path one component at a time. For `/var/log/syslog`, it starts at the root directory object, looks up the name `var` among the root's entries, then `log` inside that directory, then `syslog`. Each lookup maps a name to an inode, as explained in [[Inodes]].

Separate filesystems are attached, or mounted, onto empty directories in this tree. When you plug in a USB drive, its filesystem might appear at `/media/usb`. From that point on, the contents of the drive are reachable as ordinary directories under that mount point. The mount mechanism is covered in [[Mounting]]. This is what makes the single-tree model work: many physical devices, one logical view.

## The Top-Level Directory Map

The diagram below shows the standard top-level directories defined by the FHS. Some of these directories are merged into `/usr` on modern distributions, a topic covered in the advanced section.

```mermaid
flowchart TD
    ROOT["/ root"] --> BIN["/bin essential commands"]
    ROOT --> BOOT["/boot boot files"]
    ROOT --> DEV["/dev device files"]
    ROOT --> ETC["/etc configuration"]
    ROOT --> HOME["/home user homes"]
    ROOT --> LIB["/lib shared libraries"]
    ROOT --> MEDIA["/media removable media"]
    ROOT --> MNT["/mnt temporary mounts"]
    ROOT --> OPT["/opt added software"]
    ROOT --> PROC["/proc process and kernel data"]
    ROOT --> ROOTHOME["/root administrator home"]
    ROOT --> RUN["/run runtime data"]
    ROOT --> SBIN["/sbin system commands"]
    ROOT --> SRV["/srv served data"]
    ROOT --> SYS["/sys kernel device data"]
    ROOT --> TMP["/tmp temporary files"]
    ROOT --> USR["/usr user programs and data"]
    ROOT --> VAR["/var variable data"]
```

The diagram is a logical map, not a physical one. Several of these directories may live on the same disk partition, while others such as `/proc` and `/sys` are virtual filesystems that exist only in memory.

The table summarises the purpose of each top-level directory and points to the dedicated note where applicable.

| Directory | Purpose | Dedicated note |
|---|---|---|
| `/` | Root of the entire tree | [[Root-Directory]] |
| `/bin` | Essential user commands | [[bin-directory]] |
| `/boot` | Bootloader, kernel, initramfs | See this note |
| `/dev` | Device nodes | [[dev-directory]] |
| `/etc` | Host-specific configuration | [[etc-directory]] |
| `/home` | Ordinary user home directories | [[home-directory]] |
| `/lib` | Shared libraries for `/bin` and `/sbin` | See [[usr-directory]] |
| `/media` | Mount points for removable media | See [[Mounting]] |
| `/mnt` | Temporary administrative mounts | See [[Mounting]] |
| `/opt` | Optional or third-party software | See [[usr-directory]] |
| `/proc` | Process and kernel information | [[proc-directory]] |
| `/root` | Home directory of the root user | [[Root-Directory]] |
| `/run` | Runtime data since boot | [[run-directory]] |
| `/sbin` | Essential system administration commands | [[sbin-directory]] |
| `/srv` | Data served by the system | See [[var-directory]] |
| `/sys` | Kernel device and driver information | [[sys-directory]] |
| `/tmp` | Temporary files | [[tmp-directory]] |
| `/usr` | Shareable, read-only user data | [[usr-directory]] |
| `/var` | Variable data that changes at runtime | [[var-directory]] |

## How Linux Represents Files and Directories

To understand the hierarchy at more than a surface level, you need to know what the kernel keeps in memory and on disk. Linux uses four core objects in the Virtual File System (VFS) layer. These concepts run through nearly every note in this section, so they are introduced here and revisited in [[Inodes]], [[Mounting]], and [[Filesystem-Types]].

### The superblock

A superblock is a data structure that describes one mounted filesystem. It records the filesystem type, the total number of blocks and inodes, which blocks are free, the block size, and the location of key structures such as the inode table. When a filesystem is mounted, the kernel reads its superblock into memory. Think of it as the table of contents for a disk: before the kernel can find any file, it must first read this summary. If a superblock is corrupted, the filesystem may fail to mount, which is why filesystems keep backup superblocks.

### The inode

An inode (index node) is the on-disk object that holds a file's metadata: its type, permissions, owner, group, size, timestamps, link count, and the addresses of the data blocks. Every file and directory has an inode, but the inode does not store the filename. Names live in directory entries. The inode number is how the kernel identifies a file internally, which is why renaming a file does not change its identity. See [[Inodes]] for a full treatment.

### The dentry

A dentry (directory entry) is an in-memory object that connects a filename to an inode. When you open `/etc/passwd`, the VFS walks the path, creating or reusing dentry objects for `/`, `etc`, and `passwd`. Dentries are cached in the directory entry cache, often called the dcache, so that repeated lookups of the same path are fast. The dentry is the reason two hard links to the same file show the same inode number but have different names: there are two dentries pointing to one inode.

### The page cache

The page cache is a region of RAM where the kernel copies file data as it is read. When a program reads a file, the kernel first checks whether the relevant pages are already cached; if so, it returns them without touching the disk. Writes are also buffered in the page cache and flushed to disk later, which is why unmounting or syncing matters. The page cache explains why the second read of a large file is much faster than the first and why the `free` command shows a large "buffers/cache" figure that is actually available memory.

> [!tip]+ Putting the four together
>
> Imagine a library. The superblock is the catalogue describing the whole collection. An inode is the record card for one book, listing its subject and shelf locations but not its title on the spine. A dentry is the label on the spine that maps a title to a record card. The page cache is a reading desk where popular books are kept out so you do not have to walk to the shelves each time.

## The Virtual File System Layer

The VFS is an abstraction layer inside the kernel that presents all these different filesystem types through one interface. Whether a file lives on ext4, NFS, or the virtual `/proc` filesystem, user programs call the same system calls: `open()`, `read()`, `write()`, `stat()`, and `close()`. The VFS translates those calls into filesystem-specific operations.

This abstraction is why you can inspect a process with `cat /proc/1/status` even though no real file exists on disk. The procfs driver generates the content on the fly when you read it. The same idea applies to sysfs in [[sys-directory]] and device files in [[dev-directory]].

For a security analyst, the VFS matters because it creates a single enforcement point. Permissions, access control lists, and security modules such as SELinux and AppArmor are all checked when the VFS resolves an operation, regardless of the underlying filesystem. That is why a well-placed permission check protects files on many different filesystem types at once. These controls are explored in [[Filesystem-Permissions]], [[ACLs]], and [[Filesystem-Security]].

## Shareable, Static, and Variable Data

The FHS classifies directories along two axes, and this classification explains why the layout is shaped the way it is:

- Shareable versus non-shareable. Shareable data can be stored on one machine and used by others over a network; non-shareable data is specific to one host. `/usr` is shareable, while `/etc` and `/var` are not.
- Static versus variable. Static data does not normally change without administrator action, such as binaries in `/usr/bin`. Variable data changes at runtime, such as logs in `/var/log` and files in `/tmp`.

Combining these axes produces a useful rule of thumb: `/usr` is shareable and static, `/etc` is non-shareable and static, `/var` and `/run` are non-shareable and variable, and `/home` is shareable but variable. This is why `/usr` is often mounted read-only in hardened environments while `/var` must be writable.

## Practical: Inspecting the Hierarchy

The following commands are safe to run on any Linux system and help you explore the tree they are reading about. Assume Ubuntu 24.04 or Kali 2025.x unless noted.

List the top level with details:

```bash
ls -la /
```

The `-l` flag produces a long listing with permissions, link count, owner, group, size, and modification time. The `-a` flag includes hidden entries. The first character of each line is the file type: `d` for directory, `-` for regular file, `l` for symbolic link. This output format is explained fully in [[Filesystem-Permissions]].

Show the tree as a diagram on the terminal:

```bash
tree -L 1 /
```

If `tree` is not installed, install it with `sudo apt install tree`. The `-L 1` option limits depth to one level.

Identify what filesystem each directory belongs to:

```bash
df -hT
```

The `-h` flag prints sizes in human-readable units, and `-T` adds the filesystem type column. This command reveals that `/proc` and `/sys` report sizes of zero because they are virtual filesystems, and that `/boot` may be a separate partition. See [[Disk-Usage]] and [[Mounting]] for more.

Inspect a specific entry's internal numbers:

```bash
stat /etc/passwd
```

`stat` prints the inode number, link count, block count, and the access, modify, change, and birth times. The change time is when metadata changed; the modify time is when content changed. This command is examined in [[Inodes]].

Find where directories are mounted:

```bash
findmnt
```

`findmnt` reads the kernel mount table and prints a tree of mount points, which makes it clear which top-level directories are real partitions and which are part of the root filesystem.

> [!warning]+ Explore, do not change
>
> The commands above are read-only. Do not create, delete, or move files in system directories while learning. Take a virtual machine snapshot before any exercise that writes to the filesystem, and work inside your home directory or a dedicated lab folder.

## Security Analysis

The hierarchy has direct security consequences:

- World-writable directories. `/tmp` and `/var/tmp` are writable by every user, so applications must create temporary files safely. The sticky bit and safe creation routines are covered in [[Sticky-Bit]] and [[tmp-directory]].
- Sensitive configuration. `/etc/shadow` stores password hashes and is readable only by root. A misplaced permission here is a serious vulnerability, discussed in [[etc-directory]] and [[Filesystem-Permissions]].
- Privileged executables. Programs with the setuid bit, such as `/usr/bin/passwd`, run with elevated privileges. Their location in `/usr/bin` and their audit are covered in [[SUID]].
- Virtual filesystem leakage. `/proc/<pid>/environ` can expose credentials and tokens belonging to processes of the same user. See [[proc-directory]] for the `hidepid` mitigation.
- Removable media. Automatically mounted devices under `/media` may carry untrusted filesystems. Mount options such as `noexec`, `nosuid`, and `nodev` limit the damage, as explained in [[Mounting]].

An attacker who gains a foothold often starts by mapping the hierarchy, reading `/etc/passwd`, listing `/home`, and searching for writable directories. Knowing the standard layout lets you recognise when something is out of place and helps you build detections for that behaviour.

## Advanced Topics

### Merged /usr

Many modern distributions, including current Fedora and Debian installations, use a "merged /usr" layout. In this design, `/bin`, `/sbin`, `/lib`, and `/lib64` are symbolic links to their counterparts inside `/usr`. The files physically live in `/usr/bin` and `/usr/lib`, and the top-level names remain for compatibility. This matters when you interpret output from `ls -l /` or when a script assumes a file is physically in `/bin`. Always resolve such links with `readlink -f /bin`.

### Container layers and overlay filesystems

Containers do not mount a fresh copy of the hierarchy for each instance. They use an overlay filesystem that stacks a read-only image layer under a writable container layer. The result still looks like the FHS tree to the process inside, but the files come from several layers. This is why deleting a file in a container does not remove it from the underlying image, and why `df` inside a container often reports host storage. See [[Filesystem-Types]] for overlayfs.

### Mount namespaces

A mount namespace gives a process a private view of the mount table. Containers rely on this to present their own root. The `chroot` system call changes the apparent root directory for a process, which is a weaker isolation mechanism because a privileged process can escape it. Both topics connect to [[Root-Directory]] and to the security mechanisms in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`.

## Common Misconceptions

- "The root directory is the root user's home." They are different: `/` is the top of the tree, while `/root` is the home of the administrator.
- "A directory is a container that holds files." In Linux a directory is itself a file whose contents are a list of names and inode numbers.
- "Deleting a file removes its data immediately." It removes a directory entry and decrements the link count. The data remains until no links and no open file descriptors reference the inode.
- "Every top-level directory is a separate disk." Most are directories on the root filesystem; only some are separate mounts, and `/proc` and `/sys` are not on disk at all.

## Historical Evolution of the Unix Tree

The layout you see today was shaped by decades of practical pressure. The first Unix systems had a handful of directories created as needs arose. There was no standard, and each research group added directories where it seemed convenient. When Unix was commercialised, vendors diverged, and software could no longer assume where a file lived. The GNU project and the Linux community addressed this with the Filesystem Hierarchy Standard, first published in the 1990s and reaching version 3.0 in 2015.

Several shifts are visible in the modern tree. The original split between essential commands in `/bin` and the rest in `/usr/bin` made sense when `/usr` could be a separate filesystem that might not be mounted during early boot. Once initramfs became standard, that split lost its practical purpose, and the merged layout made `/bin` a symbolic link into `/usr/bin`. A similar change turned `/var/run` into a link to `/run`, because runtime state is now understood as a distinct category from persistent variable data.

The current trend in server and container deployments is toward immutable images. In such systems the filesystem tree is built once, verified, and then changed only by replacing the whole image. Writable state is confined to specific directories such as `/var` and `/etc`, or mounted from outside. This approach is a direct descendant of the FHS idea of separating shareable static data from host-specific variable data. When you understand why `/usr` is shareable and `/var` is not, immutable infrastructure becomes a natural extension rather than a mysterious trend.

## Worked Example: Tracing a Path End to End

It helps to follow one real path through all the layers described in this note. Consider `/var/log/auth.log` on an Ubuntu system. The following commands reveal each step.

```bash
namei -l /var/log/auth.log
findmnt -T /var/log/auth.log
stat /var/log/auth.log
```

`namei` prints each component of the path and its mode and owner. Starting at `/`, it shows `var`, then `log`, then the file, and it reveals where a symbolic link intervenes. If any component lacks execute permission for your account, resolution stops there and you get a permission error even though the final file may be readable.

`findmnt -T` shows which mount governs the path. On a system with a separate `/var` partition, this tells you that the file lives on that partition and that its mount options apply. If `/var` were mounted read-only, a service trying to write the log would fail regardless of the file's own mode.

`stat` shows the inode number, link count, and timestamps of the file. If the path is a symbolic link, `stat` follows it by default, while `stat -L` and `lstat` behaviour differ by version, so use `readlink -f` when you need the canonical target.

Now consider what happens on the first read. The VFS walks the dentries for `/`, `var`, and `log`, which are likely cached in memory from earlier operations. It resolves `auth.log` to an inode, checks the permission bits and any ACL, and then asks the underlying filesystem for the data blocks. The kernel reads those blocks into the page cache. The second read of the same region returns cached pages without touching the disk, which is why repeated greps of a log are much faster than the first.

```bash
strace -e trace=openat,read,statx tail -n 5 /var/log/auth.log 2>&1 | head -n 20
```

`strace` shows the system calls behind the command. The exact output depends on the kernel and library versions, so treat it as illustrative. What matters is the pattern: name resolution, permission checks, then reads.

## Troubleshooting the Hierarchy

Common problems in the tree have recognisable signatures.

A directory that appears empty but should have content is often a mount point where the mount failed. The original directory still exists beneath the mount point and becomes visible only if the mount is absent. Check with `findmnt` and `cat /etc/fstab`, then look at boot logs with `journalctl -b` for mount errors.

A path that returns "Too many levels of symbolic links" indicates a link loop. This can happen when a merged-`/usr` migration is applied incorrectly, for example if `/usr/bin` is accidentally linked back to `/bin`. Resolve each link with `readlink -f` and check for a cycle.

A read-only filesystem produces "Read-only file system" errors. Find the affected mount with `findmnt -T path` and check its options. Remounting read-write is possible with `sudo mount -o remount,rw /mount/point`, but do this only after understanding why it was read-only, because a filesystem may be read-only to protect against hardware errors.

A full filesystem reports "No space left on device". Distinguish block exhaustion from inode exhaustion with `df -h` and `df -i`, as described in [[Disk-Usage]]. Both failures look identical to applications.

Finally, a permission error deep in a path may be caused by an ancestor directory, not the target. Walk the path with `namei -l` and check each execute bit. This is faster and more reliable than guessing which chmod to run.

## Summary

The Linux filesystem hierarchy is a single tree rooted at `/`, standardised by the FHS so that software and people can find things reliably. The kernel implements it with superblocks, inodes, dentries, and the page cache, all unified by the VFS. The top-level directories separate configuration, user data, variable data, device access, and kernel information, and that separation supports both portability and security. With this map in place, the rest of the filesystem notes can focus on individual branches and mechanisms.

## References

- [Filesystem Hierarchy Standard 3.0](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html) — Linux Foundation, 2015. Accessed 2026-11-25.
- [The Linux Documentation Project — Filesystem Hierarchy Standard](https://www.tldp.org/LDP/Linux-Filesystem-Hierarchy/html/) — TLDP, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — VFS](https://docs.kernel.org/filesystems/vfs.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [man page: inode(7)](https://man7.org/linux/man-pages/man7/inode.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: mount(8)](https://man7.org/linux/man-pages/man8/mount.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Ubuntu Server Documentation — Filesystem](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-25.
