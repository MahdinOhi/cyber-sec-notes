---
title: dev Directory
aliases:
  - /dev
  - Device Directory
  - Device Nodes
tags:
  - linux
  - filesystem
  - devices
  - kernel
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# dev Directory

> [!info]+ Key idea
>
> `/dev` exposes hardware and kernel facilities as special files called device nodes, so programs can talk to disks, terminals, and random-number generators using ordinary file operations. This is the clearest example of the Unix idea that everything is a file.

## Introduction

On Linux you can read from a disk, write to a terminal, and draw randomness from the kernel using the same system calls: `open`, `read`, `write`, and `close`. The magic that makes this possible is the `/dev` directory. Each entry in it is a device node, a special file whose major and minor numbers tell the kernel which driver to invoke when the file is accessed. There is no ordinary data stored in these files; reading one triggers a driver.

The Filesystem Hierarchy Standard requires `/dev` to contain device files and special files. On modern systems the directory is populated by a temporary filesystem called devtmpfs, which the kernel mounts early in boot, and managed by the udev daemon, which creates nodes and applies permissions when devices appear. This note explains how device nodes work, how to inspect them, how udev and device mapper fit in, and what security issues arise from exposing hardware through the filesystem. It connects to [[proc-directory]] and [[sys-directory]], which expose other kinds of kernel information, and to [[Filesystem-Security]].

## Character Devices and Block Devices

There are two main kinds of device node, and the distinction matters for how data is accessed.

- Character devices deliver data as a stream of bytes, one character at a time, without buffering in fixed-size blocks. Terminals, serial ports, `/dev/null`, and `/dev/urandom` are character devices.
- Block devices deliver data in fixed-size blocks and support seeking, which makes them suitable for storage. Disks and partitions such as `/dev/sda` and `/dev/sda1` are block devices.

You can see the type in the first character of a `ls -l` listing: `c` for character and `b` for block.

```bash
ls -l /dev/null /dev/sda /dev/tty 2>/dev/null
```

The output also shows two numbers separated by a comma where the file size would normally be. These are the major and minor device numbers. The major number identifies the driver, and the minor number identifies a particular device handled by that driver. For example, `/dev/sda` might be major 8 minor 0, while `/dev/sda1` is major 8 minor 1. When a program opens the node, the kernel looks up the driver registered for that major number and passes the minor number to it.

```bash
stat -c '%F %t %T %n' /dev/null /dev/zero 2>/dev/null
```

The `%t` and `%T` fields print the major and minor numbers. This is a useful way to confirm that two nodes refer to the same driver.

> [!note]+ Device nodes are not regular files
>
> A device node has almost no size and stores no user data. Its purpose is to carry the numbers that route an operation to a kernel driver. This is why copying `/dev/sda` with `cp` would read the disk's raw bytes, not a small file containing the number 8.

## Common Device Files

The following entries appear on nearly every Linux system.

| Path | Type | Purpose |
|---|---|---|
| `/dev/null` | Character | Discards anything written; reads return end of file |
| `/dev/zero` | Character | Supplies an endless stream of zero bytes |
| `/dev/random` | Character | Supplies random bytes, may block when entropy is low |
| `/dev/urandom` | Character | Supplies random bytes without blocking on modern Linux |
| `/dev/tty` | Character | The controlling terminal of the current process |
| `/dev/pts/0` | Character | A pseudo-terminal slave device |
| `/dev/sda`, `/dev/nvme0n1` | Block | Whole disks |
| `/dev/sda1`, `/dev/nvme0n1p1` | Block | Partitions |
| `/dev/mapper/name` | Block | Device mapper targets such as LVM or LUKS volumes |
| `/dev/fd` | Link | Points to `/proc/self/fd`, the current process's file descriptors |

Practical uses illustrate the stream model:

```bash
echo 'discarded message' > /dev/null
dd if=/dev/zero of=./zero-file bs=1M count=1
head -c 16 /dev/urandom | xxd
```

The first line writes to the null device, which throws the data away. The second creates a one-megabyte file of zeros with `dd`; be careful because `dd` with the wrong output can destroy data. The third reads sixteen random bytes and displays them in hexadecimal with `xxd`. These are safe lab operations on a file you own.

> [!warning]+ dd is powerful
>
> `dd` copies raw bytes and will happily overwrite a disk if you confuse `if` (input file) and `of` (output file). Double-check both arguments before pressing Enter, and practise only on a dummy file or a disposable lab disk.

## How Devices Are Created: devtmpfs and udev

At boot, the kernel mounts a tmpfs at `/dev` and populates it with device nodes for hardware it detects. This early population is handled by devtmpfs, a filesystem built into the kernel. Later, the udev daemon takes over and applies rules that decide names, ownership, permissions, and symbolic links.

udev rules live in `/usr/lib/udev/rules.d/` and `/etc/udev/rules.d/`. They can, for example, give a USB device a stable name based on its serial number, or set the group of a serial port so a particular user can access it. Inspect them with:

```bash
ls /usr/lib/udev/rules.d | head -n 20
udevadm info --query=all --name=/dev/sda 2>/dev/null | head -n 20
```

`udevadm info` shows the attributes the kernel knows about a device, including the subsystem, driver, and any matching rules. This is the standard way to understand why a device got a particular name or permission.

Watch device events in a lab with:

```bash
udevadm monitor
```

This prints events as devices are added or removed. Press Ctrl-C to stop. It is harmless and useful for understanding what happens when you plug in a USB drive.

The kernel also exposes device information through sysfs at `/sys/devices`, which is described in [[sys-directory]]. udev reads sysfs to make its decisions.

## Device Mapper and Logical Volumes

Not every block device corresponds directly to hardware. The device mapper is a kernel framework that creates virtual block devices by mapping one block device onto another. It underpins Linux Logical Volume Management (LVM), disk encryption with LUKS, and some RAID setups. The resulting nodes appear under `/dev/mapper/`.

Inspect them with:

```bash
ls -l /dev/mapper
dmsetup ls
```

`dmsetup ls` lists device mapper targets and their major and minor numbers. A LUKS-encrypted volume appears as a mapper device once unlocked, and the filesystem is mounted from that device rather than from the raw partition. Disk encryption is covered in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` notes on LUKS.

## Practical: Inspecting /dev

The following commands are read-only.

List block devices and how they are arranged:

```bash
lsblk
```

`lsblk` prints a tree of block devices, showing disks, partitions, and their mount points. Add `-f` to include filesystem types and labels. See [[Mounting]] and [[Disk-Usage]] for related commands.

List character and block nodes with their numbers:

```bash
ls -l /dev | less
```

Find nodes owned by a particular user or group:

```bash
find /dev -type c -o -type b 2>/dev/null | head -n 20
```

Show which devices a process has open:

```bash
sudo lsof /dev/urandom 2>/dev/null
```

Check permissions on sensitive memory devices:

```bash
ls -l /dev/mem /dev/kmem /dev/port 2>/dev/null
```

On modern hardened systems these either do not exist or are restricted to root, because they expose physical memory and I/O ports. A world-readable `/dev/mem` is a serious security finding.

> [!important+] Do not write to raw devices
>
> Writing to `/dev/sda` or a partition can destroy the filesystem. All commands here are inspections. Any experiment with raw devices belongs on a disposable virtual disk.

## Security Analysis

`/dev` is a security boundary because it exposes hardware to userspace.

- Device node permissions. A world-writable block device would let any user overwrite the disk. Correct ownership and modes, usually root-owned and `660` or `600` for storage devices, are essential.
- Memory devices. `/dev/mem` and `/dev/kmem` provide access to kernel and physical memory. They can leak secrets or allow kernel modification. Modern kernels restrict or disable them, often via `CONFIG_STRICT_DEVMEM` and `CONFIG_IO_STRICT_DEVMEM`.
- Randomness quality. Predictable random numbers weaken keys and tokens. Linux's random subsystem is designed to be safe for cryptographic use, and `/dev/urandom` is appropriate for almost all applications. See the planned Cryptography notes in `04-Cryptography/`.
- Terminal devices. Pseudo-terminals at `/dev/pts` are how shells and remote sessions work. Their permissions decide who can attach to a session.
- USB and hotplug. Automatically created nodes for removable devices may be assigned to a desktop user. Rules must avoid granting overly broad access to storage that could be used to exfiltrate data or execute code.
- Container device exposure. Passing a host device into a container grants the container direct access to it. Passing `/dev/mem` or a disk device effectively escapes the container's isolation.

Detection engineering includes monitoring changes to udev rules, alerting on unexpected device nodes, and checking that memory devices are not readable by ordinary users. Remediation includes correcting udev rules, removing unnecessary device access, and applying kernel configuration options that restrict low-level interfaces.

## Advanced Topics

### devtmpfs versus devfs and mdev

Older Linux used a filesystem called devfs, and embedded systems sometimes use mdev from BusyBox. Modern desktop and server distributions use devtmpfs plus udev. The practical difference is where rules live and how events are processed. Recognising which system is in use prevents you from looking for rules in the wrong place.

### Major and minor number allocation

The kernel maintains a registry of major numbers, with some reserved for common drivers. Dynamic allocation assigns a major number at load time, which is why the number for a device can change between boots. udev rules use stable attributes such as serial numbers rather than device names precisely because `/dev/sda` is not guaranteed to be the same disk every boot.

### Static device nodes and mknod

An administrator can create a device node manually with `mknod`, specifying the type and numbers. This is rarely needed on modern systems because devtmpfs and udev do it automatically, but it appears in recovery scenarios and minimal containers. Use it only when you know the exact major and minor numbers, since a wrong node routes operations to the wrong driver.

## Common Misconceptions

- "`/dev` files contain device data." They contain only numbers that route operations to drivers; the data comes from the device or driver at access time.
- "`/dev/null` and `/dev/zero` are the same." null discards writes and returns end of file on reads; zero returns endless zero bytes.
- "`/dev/sda` is always the first disk." Names can change; use stable identifiers such as UUIDs for mounts.
- "Reading `/dev/urandom` blocks." On modern Linux it does not block after startup; the older blocking behaviour is associated with `/dev/random`.

## The Device Pipeline from Hardware to /dev

Understanding how an entry appears in `/dev` makes device management much clearer. When hardware is detected, the kernel creates a device object and registers it with a driver. That object appears in sysfs under `/sys/devices`, as described in [[sys-directory]]. Devtmpfs then creates a basic node in `/dev` with a major and minor number. Udev receives an event, reads attributes from sysfs, and applies rules that may rename the node, create symbolic links, or set ownership and permissions.

You can observe each stage:

```bash
lsblk -f
udevadm info --query=path --name=/dev/sda
udevadm info --attribute-walk --name=/dev/sda 2>/dev/null | head -n 25
ls -l /dev/disk/by-id | head -n 10
```

The `by-id` and `by-uuid` symbolic links are created by udev rules and provide stable names for disks. Using them in `/etc/fstab` avoids the problem of device names changing when hardware is added. See [[Mounting]] for why UUIDs are preferred.

When a device does not appear, check the pipeline in order: does the kernel see it (`dmesg | tail`), is a driver bound (`lspci -k` or `lsusb -t`), does the sysfs entry exist, and do udev rules assign the expected permissions. A permission problem at the end of the pipeline is common when a device is meant to be accessible to a non-root user.

## Worked Example: Stable Disk Names and Mounting

A practical use of `/dev/disk/by-id` is mounting a disk whose name might otherwise change.

```bash
ls -l /dev/disk/by-id | head -n 20
readlink -f /dev/disk/by-id/ata-LAB_DISK_123
sudo mkdir -p /mnt/labdata
sudo mount /dev/disk/by-id/ata-LAB_DISK_123-part1 /mnt/labdata
findmnt -T /mnt/labdata
```

The exact device identifier is illustrative; use the one present on your lab system. After mounting, `findmnt` shows the resolved device and options. Prefer the `by-id` path or a UUID in `/etc/fstab`, never a bare `/dev/sdb1`, because kernel naming order depends on detection order.

Clean up with `sudo umount /mnt/labdata`. Never format or mount a device until `lsblk -f` confirms which one it is.

## Troubleshooting Device Access

Several symptoms are common.

If a program reports "permission denied" on a device, check the node's mode and owner with `ls -l`. Serial ports often require membership in the `dialout` group, and storage devices may need root. Add the user to the appropriate group and start a new session for the change to apply, as described in [[Ownership]].

If a device node is missing entirely, check whether the module is loaded with `lsmod | grep driver` and whether the kernel reported an error with `dmesg | grep -i error`. Rebuilding an initramfs may be needed if the driver is required at boot.

If `/dev/random` appears to block, remember that modern Linux uses a different blocking model than older documentation describes. For almost all cryptographic uses, `/dev/urandom` is appropriate and does not block after the kernel has initialised its pool. See the planned Cryptography material in `04-Cryptography/`.

If a container cannot access a device, the runtime must explicitly pass it through. Merely creating a node inside the container is not enough, because the container lacks the host device and the necessary cgroup permissions.

## Device Nodes in Containers and Namespaces

A container does not automatically receive the host's devices. The runtime decides which nodes to create inside the container and which cgroup rules permit access. This is a meaningful isolation boundary: a container with no disk device nodes cannot easily inspect or modify host storage.

```bash
ls -l /dev | head -n 20
ls -l /dev/mapper 2>/dev/null
cat /proc/self/cgroup
```

Passing a device such as `/dev/sda` into a container effectively grants access to that disk. Passing `/dev/mem` is even more serious because it can expose physical memory. Treat device pass-through as a privileged operation and review it in container hardening.

Device nodes are also affected by mount namespaces, described in [[Root-Directory]]. A process in a private namespace may see a different `/dev` from the host, which is how containers present a minimal device set.

## Understanding Device Numbers in Practice

The major and minor numbers are the actual identity of a device to the kernel; the path is a convenience. Two nodes with the same numbers refer to the same device even if their names differ.

```bash
stat -c '%n type=%F major=%t minor=%T' /dev/null /dev/zero /dev/sda 2>/dev/null
find /dev -xdev -type b -printf '%t:%T %p\n' 2>/dev/null | sort -n | head -n 20
```

This can reveal multiple names for one device, which is common with device-mapper and disk-by-id links. It also helps when a device node seems missing: if the numbers are known from `dmesg`, an administrator can recreate a node with `mknod`, though modern systems normally do this automatically.

## Safety Rules for Device Work

Three rules prevent most accidents. First, never write to a raw block device unless you intend to destroy or duplicate its contents. Second, always verify with `lsblk -f` and `findmnt` before running tools that accept a device path. Third, test destructive commands on a loop-mounted image file rather than on a real disk.

```bash
dd if=/dev/zero of=./dummy.img bs=1M count=16
mkdir -p mnt
mkfs.ext4 dummy.img
sudo mount -o loop dummy.img mnt
ls -la mnt
sudo umount mnt
```

This sequence builds a disposable 16 MiB filesystem and mounts it through a loop device. It is safe because the target is a file in your lab directory. Replace `dummy.img` with a disk path and the same commands become destructive, so double-check every argument.

## Summary

`/dev` turns hardware and kernel services into files through device nodes identified by major and minor numbers. Character devices deliver streams, block devices support seeking, and special files such as `/dev/null` and `/dev/urandom` provide useful kernel facilities. devtmpfs and udev create and manage nodes at boot and on hotplug, while device mapper adds virtual volumes. Correct permissions and kernel configuration keep this powerful interface safe.

## References

- [Filesystem Hierarchy Standard 3.0 — /dev](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03s07.html) — Linux Foundation, 2015. Accessed 2026-11-25.
- [Linux Kernel Documentation — devices](https://docs.kernel.org/admin-guide/devices.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [udev man page: udev(7)](https://man7.org/linux/man-pages/man7/udev.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: udevadm(8)](https://man7.org/linux/man-pages/man8/udevadm.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — random(7)](https://man7.org/linux/man-pages/man7/random.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — device-mapper](https://docs.kernel.org/admin-guide/device-mapper/) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [man page: lsblk(8)](https://man7.org/linux/man-pages/man8/lsblk.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
