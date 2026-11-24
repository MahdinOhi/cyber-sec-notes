---
title: sys Directory
aliases:
  - /sys
  - sysfs
  - System Filesystem
tags:
  - linux
  - filesystem
  - kernel
  - devices
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# sys Directory

> [!info]+ Key idea
>
> `/sys` is a virtual filesystem called sysfs that exposes the kernel's view of devices, drivers, buses, and subsystems as a structured tree of small files. Reading a sysfs file tells you about a kernel object, and writing to certain files can change how the kernel behaves.

## Introduction

Where [[proc-directory]] gives you a somewhat loose collection of kernel and process information, sysfs is deliberately tidy. It was created to replace the ad-hoc interfaces that had accumulated in `/proc` and to provide a consistent way to expose kernel objects and their attributes. The guiding rule is simple: each file contains one value, and directories represent objects such as a device or a bus.

You will use sysfs constantly without noticing it. Commands such as `lsblk`, `lspci`, `lsusb`, and `ip link` read from `/sys`. When you change a network interface's MTU or adjust screen brightness, you may be writing to a sysfs file. For a security analyst, sysfs is useful for understanding what hardware and drivers a machine has, what kernel subsystems are active, and which interfaces are writable and therefore part of the attack surface.

This note explains the structure of sysfs, how to inspect and modify it safely, how it relates to udev and device management, and what security controls apply. It connects to [[dev-directory]] for device nodes, [[proc-directory]] for the older information interface, and [[Filesystem-Security]] for protective measures.

## What sysfs Represents

Sysfs is mounted at `/sys` at boot and is backed by the kernel's object model. The key concepts behind it are:

- Kernel objects, often called kobjects, which represent entities such as a device or a bus.
- Attributes, which are small files that expose a single property of an object.
- Relationships, which appear as directories and symbolic links connecting objects.

The top-level directories describe major subsystems:

| Path | Contents |
|---|---|
| `/sys/devices/` | The canonical device tree as the kernel sees it |
| `/sys/class/` | Devices grouped by type, such as `block`, `net`, `tty` |
| `/sys/bus/` | Devices and drivers grouped by bus, such as `pci`, `usb` |
| `/sys/block/` | Block devices, often links into `/sys/devices` |
| `/sys/module/` | Loaded kernel modules and their parameters |
| `/sys/kernel/` | Kernel-wide attributes, including security settings |
| `/sys/fs/` | Mount points for filesystems such as cgroup, pstore, and securityfs |
| `/sys/firmware/` | Interfaces to firmware data such as ACPI and EFI |
| `/sys/power/` | Power management and sleep state controls |

Inspect the layout:

```bash
ls -la /sys
mount | grep 'on /sys'
df -hT /sys
```

The type is `sysfs` and the reported size is zero, like other virtual filesystems. The mount options usually include `nosuid,nodev,noexec`, which limit misuse of the files as executable or device entries.

> [!note]+ Why /sys/devices matters
>
> The device tree under `/sys/devices` is the authoritative hierarchy. Directories such as `/sys/class` and `/sys/block` contain symbolic links into it, organised for convenience. If you need the full path to a device object, resolve the link with `readlink -f`.

## Reading sysfs

Because each file holds one value, reading sysfs is straightforward. The values are usually short strings or numbers.

Inspect block devices:

```bash
ls -l /sys/block
cat /sys/block/sda/size
cat /sys/block/sda/queue/rotational
```

The `size` file gives the number of 512-byte sectors, and `rotational` indicates whether the device is a spinning disk (`1`) or solid state (`0`). Multiplying size by 512 gives the byte capacity. This is the kind of information `lsblk` gathers for you.

Inspect network interfaces:

```bash
ls /sys/class/net
cat /sys/class/net/eth0/address
cat /sys/class/net/eth0/mtu
cat /sys/class/net/eth0/operstate
```

These expose the MAC address, maximum transmission unit, and operational state. The `ip` command reads the same data through netlink sockets, but sysfs remains a reliable fallback.

Inspect CPU information:

```bash
ls /sys/devices/system/cpu
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor 2>/dev/null
```

The CPU directories expose frequency, topology, and online state. Availability depends on the kernel configuration and hardware.

Inspect kernel modules:

```bash
ls /sys/module | head -n 20
cat /sys/module/kernel/parameters/initcall_debug 2>/dev/null
```

Each loaded module gets a directory, and its parameters may appear under `parameters`. Some parameters are writable, which is a potential attack surface if an unprivileged user could change them.

## Writing to sysfs

Some sysfs files are writable and change kernel behaviour immediately. This is a powerful feature and a security consideration. Writes typically require root privileges and are validated by the kernel, but a mistake can break the system.

Common examples include:

- Screen brightness under `/sys/class/backlight/<device>/brightness`.
- CPU frequency controls under `/sys/devices/system/cpu/`.
- Enabling or disabling a device through `/sys/bus/usb/devices/.../authorized`.
- Power management under `/sys/power/state`, which can suspend the machine.

A safe read-only demonstration is to check permissions first:

```bash
ls -l /sys/class/net/eth0/mtu
stat -c '%a %U %G %n' /sys/class/net/eth0/mtu
```

Most sysfs files are mode `444` and owned by root, so ordinary users cannot change them. Writable files may be `644` or `664`. Check before writing, and record the original value.

A lab example that changes and restores an interface MTU:

```bash
original=$(cat /sys/class/net/eth0/mtu)
echo 1400 | sudo tee /sys/class/net/eth0/mtu
cat /sys/class/net/eth0/mtu
echo "$original" | sudo tee /sys/class/net/eth0/mtu
```

`tee` is used instead of a plain shell redirect because the redirect is processed by the unprivileged shell before `sudo` runs, while `tee` itself runs with root privileges. This is a common Bash gotcha worth remembering. Only do this in a disposable lab VM and confirm the interface name with `ip link` first.

> [!warning]+ Writes can break things
>
> Writing to the wrong sysfs file can disable a device, change boot behaviour, or suspend the machine. Always read the file first, confirm the target, and keep a snapshot or recovery path. All inspection commands above are read-only except the MTU example.

## sysfs and udev

Sysfs and udev work together. When a device appears, the kernel creates a directory and attributes under `/sys/devices`. Udev receives an event, reads attributes from sysfs, matches them against rules in `/etc/udev/rules.d/`, and creates the corresponding node in `/dev`. This pipeline is described in [[dev-directory]].

Inspect the attributes udev uses:

```bash
udevadm info --attribute-walk --name=/dev/sda 2>/dev/null | head -n 30
```

The `attribute-walk` option prints the sysfs attributes of a device and its parents, which is exactly the information udev rules match on. Seeing this connection makes device naming and permission rules much easier to understand.

Hotplug events can be watched with `udevadm monitor`, as shown in [[dev-directory]]. This shows the sequence of kernel and udev events when a device is added or removed.

## Security Analysis

Sysfs has several security implications.

- Writable attributes as an attack surface. A writable sysfs file can be abused if an attacker gains the ability to write to it. Examples include enabling a USB device that was previously unauthorised, changing CPU settings, or altering power state. Correct modes and ownership are important.
- USB authorization. The `authorized` and `authorized_default` attributes under `/sys/bus/usb/` relate to USB device authorization. Attackers with physical access or a malicious device may try to change these to enable a hidden interface. USBGuard uses this mechanism as a defence.
- Security filesystem. `/sys/kernel/security/` hosts securityfs, which exposes interfaces for LSMs such as SELinux, AppArmor, and integrity measurement. These files are security controls themselves, so changes to them are significant events.
- Kernel execution. Loading a module or changing module parameters through sysfs can alter kernel behaviour. Module loading should be restricted to privileged users. Kernel modules are covered in the planned Kernel-Modules note.
- Information disclosure. Sysfs reveals hardware details, MAC addresses, firmware versions, and driver names. This supports asset inventory but also helps an attacker profile a target.
- Container exposure. Container runtimes mount sysfs read-only and may mask sensitive paths. A container with a writable sysfs mount has a much larger attack surface and may be able to affect the host.

Detection engineering includes monitoring writes to security-relevant sysfs attributes and alerting on changes to USB authorization or module parameters. Remediation includes mounting sysfs read-only where possible, masking sensitive paths in containers, and using mandatory access controls to restrict writes.

> [!important]+ Read-only by default is a good policy
>
> Unless a system genuinely needs to change a setting at runtime, mounting sysfs read-only removes a whole class of abuse. This is common in hardened and embedded systems.

## Practical: Comparing /proc and /sys

It helps to know which interface to use. The table summarises the practical differences.

| Aspect | `/proc` | `/sys` |
|---|---|---|
| Primary purpose | Process and kernel information | Kernel objects, devices, and drivers |
| Structure | Mixed, some files hold many values | Strict tree, one value per file |
| Age and design | Older, grew organically | Newer, designed for consistency |
| Writable files | Many under `/proc/sys` | Some device and kernel attributes |
| Typical tools | `ps`, `top`, `free` | `lsblk`, `lspci`, `ip` |
| Security view | Process list, environment, namespaces | Hardware inventory, securityfs, USB authorization |

A useful exercise is to find the same fact through both interfaces:

```bash
grep MemTotal /proc/meminfo
cat /sys/devices/system/cpu/online
nproc
```

The first reads memory from procfs, the second reads the online CPU range from sysfs, and the third reports the CPU count through a higher-level utility. Understanding which layer a tool uses helps you troubleshoot when a tool shows surprising results.

## Advanced Topics

### Kobjects, ksets, and attributes

Sysfs is a view of the kernel's object model. A kobject provides reference counting, naming, and a place in the hierarchy; a kset groups related kobjects; and attributes define the files that appear in sysfs. When a driver registers a device, the kernel creates the corresponding directories and default attributes automatically. This design is why sysfs stays consistent across many subsystems.

### cgroups and the unified hierarchy

Control groups, or cgroups, are mounted under `/sys/fs/cgroup` in modern systems. They manage resource limits for processes and are a foundation of containers and systemd services. Reading and writing files in this subtree controls CPU, memory, and I/O limits. Cgroups are covered in the planned Control-Groups note.

### sysfs in containers

A container sees a sysfs mount that may be filtered by the runtime. Many sensitive paths are masked with read-only empty files or bind mounts, and securityfs is usually not exposed. This prevents a container from changing host kernel settings. Checking which sysfs paths are visible is part of container hardening reviews.

### Firmware interfaces

`/sys/firmware/` exposes data supplied by ACPI, EFI, and device trees. It can reveal boot mode, secure boot state, and firmware configuration. Security tooling uses these interfaces to verify that Secure Boot is active and to read measured boot values.

## Common Misconceptions

- "`/sys` stores configuration files like `/etc`." It is a kernel-generated view, not persistent configuration.
- "All sysfs files are writable." Most are read-only, and writable ones usually need root.
- "`/sys/class` and `/sys/devices` are separate copies of information." Class entries are mostly symbolic links into the device tree.
- "Sysfs replaced all of procfs." Process-specific information remains in `/proc`; the two interfaces coexist.

## Worked Example: Inspecting Hardware and Drivers

Sysfs is the quickest way to answer questions about hardware without special tools. The following commands are read-only.

```bash
ls /sys/class/net
cat /sys/class/net/eth0/address
cat /sys/class/net/eth0/operstate
ls /sys/block
cat /sys/block/sda/queue/rotational 2>/dev/null
ls /sys/bus/usb/devices | head -n 20
lspci -k | head -n 30
```

The network address and state come from the kernel's networking subsystem. The block device listing shows storage, and the `rotational` value hints at whether the device is spinning or solid state. USB devices appear under the bus directory with identifiers that encode bus and port numbers. `lspci -k` adds the driver bound to each PCI device, which corresponds to entries under `/sys/bus/pci/drivers`.

When a device misbehaves, compare what the kernel exposes with what the user-space tool reports. If `ip link` shows an interface but the sysfs entry is missing, the tool may be reading cached or namespace-scoped information. If sysfs shows the device but no driver is bound, check `dmesg` for a driver error.

## Safe Writes and Verification

Although most sysfs files are read-only, some are deliberately writable. The safe pattern is always read, record, write, verify, and restore.

```bash
path=/sys/class/net/eth0/mtu
original=$(cat "$path")
echo "original=$original"
echo 1400 | sudo tee "$path"
cat "$path"
echo "$original" | sudo tee "$path"
cat "$path"
```

The use of `tee` rather than a shell redirect matters: with `sudo echo 1400 > "$path"`, the redirect is performed by the unprivileged shell before sudo starts, so it fails. With `tee`, the process that writes the file runs as root. This is a general Bash lesson that appears in many administrative contexts.

Only change attributes that you understand. Writing to a power-state file can suspend the machine, and changing an `authorized` attribute can enable or disable a device. In a lab, verify the interface name with `ip link` and keep a console connection if you are working remotely.

## Troubleshooting sysfs Observations

If a sysfs file is missing, the kernel may not expose that attribute for your hardware or kernel version. Check `uname -r` and the driver documentation rather than assuming a uniform layout.

If a write is refused with "permission denied", check the file mode with `ls -l` and your identity with `id`. Most writable attributes require root. Mandatory access controls may also deny the write even when the mode allows it, as described in [[Filesystem-Security]].

If a container shows different sysfs values from the host, that is by design. Container runtimes mount a filtered sysfs and mask sensitive paths, as described in [[sys-directory]]. Compare from the host only when you are authorised to inspect it.

Finally, remember that sysfs values reflect current kernel state. A value may change after a driver reload or a hardware event, so read it again at the moment you need it rather than relying on a saved snapshot.

## Sysfs in Troubleshooting Practice

Sysfs is particularly useful when a subsystem appears healthy at the user level but behaves incorrectly. The trick is to compare the kernel's view with the tool's view.

If a network interface is up according to `ip link` but cannot pass traffic, check `operstate`, `carrier`, and statistics under `/sys/class/net/<interface>/`. A missing carrier indicates a physical or virtual link problem.

```bash
ip link show eth0
for f in operstate carrier mtu address; do
  printf '%s = ' "$f"
  cat "/sys/class/net/eth0/$f" 2>/dev/null
done
```

If a disk appears slow, check `/sys/block/<device>/queue/` for scheduler and rotational settings. If a device is not detected, check `/sys/bus/` for its bus and the driver directory for a binding. In each case sysfs shows the kernel's authoritative state, while user tools may apply formatting and filtering.

## Writing Attributes with Care

Some sysfs files are writable because they represent controls. Examples include device authorization, CPU frequency policy, and power management. A safe edit always follows the same pattern.

```bash
path=/sys/bus/usb/devices/1-1/authorized
[ -w "$path" ] && echo "writable: $path"
[ -f "$path" ] && cat "$path"
```

The `-w` test checks writability before any change. If the value must be changed, record the original and restore it after the test. Keep a console session available if the change affects networking or power state, because a mistake can cut your connection.

Mandatory access controls may deny a write even when the file mode allows it. If a write fails unexpectedly, check audit logs and SELinux or AppArmor denials before concluding that the file is read-only. See [[Filesystem-Security]] for the layered model.

## Comparing procfs and sysfs in Automation

Scripts that gather system information often need both filesystems. A practical rule is to use sysfs for hardware and device topology, procfs for process state and kernel-wide counters, and higher-level tools where they exist. Higher-level tools are usually more portable across kernel versions.

```bash
nproc
getconf _NPROCESSORS_ONLN
cat /sys/devices/system/cpu/online
grep -c '^processor' /proc/cpuinfo
```

All four commands relate to CPUs, but they may report slightly different values in containers because of affinity masks and namespaces. When writing automation, document which source you use so results can be interpreted consistently.

## Summary

`/sys` is the sysfs virtual filesystem that presents kernel objects, devices, drivers, and subsystems as a structured tree of one-value files. It is the data source behind tools such as `lsblk` and `ip`, and it works with udev to populate `/dev`. Most files are read-only, but writable attributes can change kernel behaviour, so permissions and container masking are important controls.

## References

- [Linux Kernel Documentation — sysfs](https://docs.kernel.org/filesystems/sysfs.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — kobject and sysfs](https://docs.kernel.org/core-api/kobject.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [Filesystem Hierarchy Standard 3.0 — /sys](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03s16.html) — Linux Foundation, 2015. Accessed 2026-11-25.
- [man page: udev(7)](https://man7.org/linux/man-pages/man7/udev.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — cgroups](https://docs.kernel.org/admin-guide/cgroup-v2.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — USB authorization](https://docs.kernel.org/driver-api/usb/power-management.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — Kernel Parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
