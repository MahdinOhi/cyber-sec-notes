---
title: Root Directory
aliases:
  - The Root Filesystem
  - Slash Directory
  - /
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

# Root Directory

> [!info]+ Key idea
>
> The root directory, written as a single `/`, is the top of the entire Linux directory tree and the place where the kernel attaches the root filesystem during boot. Every absolute path begins there, so understanding how it is mounted and protected is essential to understanding the whole system.

## Introduction

If you type `cd /` and then `pwd`, the shell prints `/`. You are now in the root directory, the single point from which every absolute pathname in Linux begins. It is easy to confuse this with the root user's home directory, `/root`, or with the concept of root privileges. These are three different ideas:

- `/` is the root directory, the top of the filesystem tree.
- `/root` is the home directory of the user account named root.
- "root privileges" means the all-powerful account with user ID 0.

This note focuses on the first. It explains what the root directory contains, how the kernel finds and mounts it during boot, how `chroot` and mount namespaces can change what a process sees as root, and why the distinction matters for security. For the overall map, see [[Linux-Filesystem-Hierarchy]].

## What Lives in the Root Directory

The Filesystem Hierarchy Standard requires certain directories to exist directly under `/`. Running `ls -la /` on Ubuntu 24.04 shows entries such as `bin`, `boot`, `dev`, `etc`, `home`, `lib`, `media`, `mnt`, `opt`, `proc`, `root`, `run`, `sbin`, `srv`, `sys`, `tmp`, `usr`, and `var`. Each is described in its own note in this section, for example [[etc-directory]], [[home-directory]], and [[var-directory]].

Two regular files may also appear at the top level on some systems. `/init` or `/sbin/init` is the first userspace process, and files such as `/vmlinuz` or `/initrd.img` may be linker artifacts. On most modern distributions the kernel image lives under `/boot`, which is described in [[Linux-Filesystem-Hierarchy]], rather than at the root, so check with `ls /boot`.

The root directory itself has a mode that allows everyone to list and traverse it, typically `drwxr-xr-x`. It must be searchable by every user, because every path resolution starts there. If `/` were not executable by a user, that user could not reach anything at all.

> [!note]+ Directory permissions recap
>
> For a directory, read permission means you can list names, write permission means you can add or remove entries, and execute permission means you can traverse it to reach children. The root directory needs execute permission for all users. Details are in [[Filesystem-Permissions]].

## How the Kernel Mounts the Root Filesystem

The root directory is not magic; it is the mount point of a filesystem that the kernel chooses at boot. The sequence is worth following because it explains why the tree looks the way it does:

1. Firmware loads the bootloader, typically GRUB, from the disk. GRUB is configured in `/boot/grub` or the EFI system partition.
2. The bootloader loads the kernel image and an initial RAM disk, called initramfs or initrd, into memory.
3. The kernel starts and unpacks the initramfs into a temporary root filesystem in RAM. This small filesystem contains drivers and tools needed to find the real disk.
4. The initramfs locates the real root device, often by UUID, and mounts it at a temporary location such as `/new_root`.
5. The kernel switches the root of the filesystem tree to that device, a step called `pivot_root` or historically `chroot`. The initramfs is then discarded.
6. The first real process, `systemd` or `init`, starts and brings up the rest of the system.

Before `pivot_root`, the only filesystem is the initramfs in memory. After it, the root directory is backed by the real disk or by whatever device the administrator selected. This is why the kernel command line contains parameters such as `root=UUID=...`; they tell the kernel which device should become `/`.

You can inspect the root device and mount options at runtime:

```bash
findmnt /
```

The output shows the source device, filesystem type, and options such as `rw`, `relatime`, and `errors=remount-ro`. The `errors=remount-ro` option means that if serious filesystem errors occur, the kernel remounts the root filesystem read-only to prevent further damage.

```bash
cat /proc/cmdline
```

This prints the exact kernel command line the bootloader passed, including the root device specification. See [[proc-directory]] for more on `/proc`.

## Inspecting the Root Directory Practically

The following commands are read-only and safe on any system.

Identify the root directory's own inode and permissions:

```bash
stat /
```

The output reports the inode number, usually 2 on ext filesystems, the link count, the mode, and the device. On ext4 the root directory traditionally has inode number 2, while inode 1 is reserved for lost and found. This detail is filesystem-specific and should not be assumed on XFS or Btrfs.

List the top level with types visible:

```bash
ls -la /
```

Symbolic links such as `/bin -> usr/bin` on merged systems appear with an arrow. Confirm with:

```bash
readlink -f /bin
```

See [[bin-directory]] and [[usr-directory]] for the merged `/usr` design.

Check how much space the root filesystem has:

```bash
df -h /
```

This reports size, used space, available space, and the mount point. If `/` fills up, the whole system can fail because logs, temporary files, and package operations all need space. See [[Disk-Usage]].

Find files in the root directory that are writable by everyone:

```bash
find / -maxdepth 1 -xdev -perm -o=w -ls 2>/dev/null
```

The `-maxdepth 1` limits the search to the root directory itself, `-xdev` avoids crossing into other mounted filesystems, and `-perm -o=w` matches entries with the "other write" bit set. Errors such as permission-denied messages are sent to `/dev/null`. This kind of check is a basic hardening step.

> [!warning]+ Read-only exploration
>
> These commands only read data. Do not change permissions or remove entries at the root level while learning. Work in a virtual machine and take a snapshot before exercises that modify system state.

## Chroot and the Apparent Root

The root a process sees is not fixed. The `chroot` system call changes the root directory and current directory of a process and its children to a specified directory. After a process calls `chroot("/var/jail")`, a path such as `/etc/passwd` inside that process refers to `/var/jail/etc/passwd` on the real system. The process cannot name anything outside the jail using ordinary paths because there is no `..` above the new root.

This mechanism is used by:

- Package build tools that need a clean environment.
- Recovery environments that mount a broken installation under `/mnt` and then chroot into it to repair it.
- Services that are deliberately confined, such as older FTP daemons.
- Container runtimes as one part of a larger isolation strategy.

Chroot is not a security boundary on its own. A process with root privileges inside the jail can often escape by creating device nodes, using `ptrace`, or exploiting kernel interfaces. Historically, many escapes were documented, which is why containers pair chroot with namespaces, capabilities, seccomp, and mandatory access controls. Those mechanisms are covered in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` notes such as Linux-Namespaces and Linux-Capabilities.

You can see a process's apparent root through its procfs entry:

```bash
sudo readlink /proc/self/root
```

This resolves the root directory of the current process. For a process inside a container it may show a path different from the host's `/`.

## Mount Namespaces and Private Roots

A mount namespace gives a set of processes its own view of the mount table. Unlike chroot, namespaces can hide entire mounted filesystems and allow private mounts that do not affect the host. Containers use a mount namespace so that each container sees its own root filesystem and its own `/proc`, while the host sees all of them.

A practical demonstration in a lab uses the `unshare` command, which is available on most distributions:

```bash
sudo unshare -m bash
mount --bind /tmp /mnt
findmnt /mnt
exit
```

Inside the new namespace, `/mnt` points at `/tmp`. After `exit`, the host's `/mnt` is unchanged because the mount was private to the namespace. The `mount --bind` form is a bind mount, which is explained in [[Mounting]].

This shows why "the root directory" is a per-process concept in modern Linux. The kernel maintains a root for each process, and a process can change its view if it has the right privileges.

## Security Analysis

The root directory sits at the centre of several security concerns:

- Traversal requires execute permission. Because every path starts at `/`, any misconfiguration that removes execute permission on `/` breaks access for users. Hardening guides therefore treat the permissions of `/` and its main branches as critical.
- The root filesystem may be read-only. Embedded devices and hardened servers sometimes mount `/` read-only and keep only specific directories writable. This limits the damage an attacker can do, but requires careful planning for logs and temporary data.
- Initramfs integrity. Since the kernel trusts the initramfs to mount the real root, an attacker who can modify the bootloader or initramfs can control what becomes `/`. Secure Boot is designed to protect this chain, discussed in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` notes on Secure-Boot-Linux.
- Escape detection. A process whose `/proc/<pid>/root` differs from the host root, or whose mount namespace differs, may be containerised. Conversely, a process unexpectedly calling `chroot` can be a sign of an attacker building a hidden environment. The audit framework can record `chroot` and `pivot_root` syscalls.
- Bind mount abuse. An attacker with mount privileges can bind-mount a sensitive directory into a place they control, bypassing some path-based checks. Mount capabilities and namespaces matter here.

> [!important]+ Root is a concept, not a place
>
> When an analyst says "the root of the system", they may mean the filesystem `/`, the root user, or the root of a container namespace. Always clarify which is meant before acting.

## Advanced Topics

### Why inode 2 is the root on ext filesystems

On ext2, ext3, and ext4, inode number 1 is reserved for bad blocks, and inode number 2 is the root directory. The superblock stores the inode number of the root directory so the kernel knows where to start path resolution once the filesystem is mounted. This is a concrete example of how the superblock and inode concepts from [[Inodes]] work together.

### The root directory and the page cache

Directory entries for `/` are cached in the dentry cache, and directory contents may be cached in the page cache. When a process resolves `/etc`, the kernel usually finds the dentry in memory rather than reading the directory blocks from disk. This is one reason path resolution is fast despite being done for every component of every path.

### Root on network and special filesystems

The root filesystem does not have to be local disk. Diskless machines mount their root over NFS, and live USB systems use a read-only squashfs image combined with an overlay. In each case the kernel still presents one unified tree rooted at `/`, which is the whole point of the VFS abstraction described in [[Linux-Filesystem-Hierarchy]].

## Common Misconceptions

- "`/` and `/root` are the same." They are not: one is the top of the tree, the other is the administrator's home.
- "Chroot makes a process harmless." It restricts paths but does not stop a privileged process from escaping.
- "The root directory must be writable." It does not; a read-only root is a valid and often safer configuration.
- "Every system's root lives on the same partition." It may be on a separate partition, a RAM disk, a network share, or an overlay.

## Recovery and chroot Workflow

One of the most practical uses of the root directory concept is system recovery. When a machine cannot boot, an administrator starts a live USB, mounts the damaged root filesystem, and changes into it. The following sequence is a standard pattern. It is safe only as a procedure to learn; run it on a disposable virtual machine.

```bash
sudo mkdir -p /mnt/recovery
sudo mount /dev/sda1 /mnt/recovery
sudo mount --bind /dev /mnt/recovery/dev
sudo mount --bind /proc /mnt/recovery/proc
sudo mount --bind /sys /mnt/recovery/sys
sudo chroot /mnt/recovery /bin/bash
```

After the chroot, paths such as `/etc/fstab` refer to the damaged installation rather than to the live USB. You can reinstall a bootloader, edit configuration, or reset a password. Device, process, and system filesystems are bind-mounted into the jail so that tools inside it can see hardware and processes.

Exit and clean up in the reverse order:

```bash
exit
sudo umount /mnt/recovery/proc
sudo umount /mnt/recovery/sys
sudo umount /mnt/recovery/dev
sudo umount /mnt/recovery
```

Leaving a bind mount behind can confuse the live environment, and mounting a filesystem read-write on a failing disk can make damage worse. If disk failure is suspected, work from an image copy instead.

> [!warning]+ Recovery is high risk
>
> Every command in this workflow can affect a real installation. Practise on a disposable virtual machine, confirm device names with `lsblk -f`, and stop if you are unsure which disk is the target.

## Kernel Command Line and Root Selection

The kernel learns which device should become `/` from the command line passed by the bootloader. Inspect the live value:

```bash
cat /proc/cmdline
```

A typical entry contains something like `root=UUID=1234-ABCD ro quiet splash`. The `root` parameter identifies the device, often by UUID rather than by name, for the reasons described in [[Mounting]]. If the UUID is wrong or the filesystem is damaged, the initramfs cannot mount the real root and the boot fails.

The initial RAM disk contains the drivers and tools needed to find that device. Inspect its contents on a Debian-based system:

```bash
lsinitramfs /initrd.img | head -n 40
```

On Red Hat-based systems the equivalent tool is `lsinitrd`. If a required driver is missing from the initramfs, the kernel may see the disk but fail to mount the root. Rebuilding the initramfs with `update-initramfs -u` or `dracut -f` after changing storage drivers is a common recovery step.

Boot parameters also influence security. Parameters such as `quiet` hide boot messages, while `init=` selects a different first process. Anyone who can edit the bootloader configuration can change what becomes root, which is why Secure Boot and bootloader passwords matter. These topics connect to the planned Secure-Boot-Linux and GRUB notes.

## Troubleshooting Root Mount Failures

A root mount failure usually appears as a kernel panic or a drop into an emergency shell. Work through these checks in order:

1. Confirm that the UUID in `/etc/fstab` and in the bootloader configuration matches the output of `blkid`. A stale UUID is a common cause after cloning a disk, because a clone may retain the same UUID as the original.
2. Check that the initramfs contains the driver for the controller and filesystem. Missing drivers are common after a kernel update or when moving a disk to new hardware.
3. Run a filesystem check from a live environment with `fsck` on an unmounted device. Never run `fsck` on a mounted filesystem.
4. Inspect boot messages with `journalctl -b -1` if the system reached systemd, or read the console output captured by the virtual machine.
5. Verify that the bootloader points at the correct kernel and initramfs files under `/boot`.

After any change, reboot into the normal system and confirm with `findmnt /` that the intended device is mounted and that its options include `rw`. A root filesystem that silently mounts read-only can allow a system to appear healthy while no changes persist.

## Summary

The root directory `/` is the anchor of the Linux filesystem tree and the mount point of the root filesystem chosen at boot. It is distinct from the root user and from `/root`. The kernel reaches it through the initramfs and `pivot_root`, and processes can see different roots through chroot and mount namespaces. Its permissions and integrity are foundational to both normal operation and system security.

## References

- [Filesystem Hierarchy Standard 3.0 — Root Directory](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03s02.html) — Linux Foundation, 2015. Accessed 2026-11-25.
- [man page: chroot(2)](https://man7.org/linux/man-pages/man2/chroot.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: pivot_root(2)](https://man7.org/linux/man-pages/man2/pivot_root.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: mount_namespaces(7)](https://man7.org/linux/man-pages/man7/mount_namespaces.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — initramfs](https://www.kernel.org/doc/Documentation/driver-api/initramfs.rst) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — VFS](https://docs.kernel.org/filesystems/vfs.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [man page: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
