---
title: Device Drivers
aliases:
  - Linux device drivers
  - drivers
tags:
  - linux
  - kernel
  - hardware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Device Drivers

> [!info]+ Key idea
>
> A device driver is kernel code that knows how to control a specific piece of hardware and presents a generic interface to the rest of the kernel. Drivers translate ordinary operations into device commands and are a major part of both kernel functionality and kernel attack surface.

## What a device driver does

Hardware devices are diverse: disks, network cards, graphics processors, keyboards, sensors, and wireless adapters all have different registers, command sets, and timing requirements. A device driver is the translator that hides this diversity. It registers with the kernel, claims the devices it can control, and implements operations the rest of the kernel expects, such as reading a block, sending a packet, or reporting a temperature.

User programs reach drivers indirectly through files under `/dev`, through the networking stack, or through sysfs attributes under `/sys`. When a program reads from `/dev/sda`, the kernel dispatches the request to the storage driver, which issues commands to the disk controller. See [[Kernel-Architecture]] and [[Kernel-Modules]].

## The device model

The Linux device model provides a uniform way to describe hardware. Its core concepts are devices, drivers, buses, and classes.

- A device represents a hardware or virtual device and appears under `/sys/devices`.
- A driver is code that can bind to compatible devices.
- A bus is the channel through which devices connect, such as PCI, USB, or I2C.
- A class groups devices by function, such as block devices, network interfaces, or input devices.

When a device is detected, the kernel creates a representation and looks for a driver whose identifier matches the device's vendor and product codes. Binding connects them; the driver then initialises the hardware. sysfs exposes these relationships as directories and symbolic links, which is why exploring `/sys` is a practical way to understand the hardware the kernel sees.

```bash
# List detected PCI devices
lspci 2>/dev/null | head -n 15

# List USB devices
lsusb 2>/dev/null | head -n 10

# Explore the sysfs device tree
ls /sys/devices 2>/dev/null | head -n 15

# Show block and network class devices
ls /sys/class/block 2>/dev/null | head -n 10
ls /sys/class/net 2>/dev/null

# Show which driver a network interface uses
readlink -f /sys/class/net/eth0/device/driver 2>/dev/null || true
```

`lspci` and `lsusb` list devices on those buses. `/sys/devices` is the kernel's device tree. `/sys/class` groups devices by function. The final `readlink` shows which driver module controls an interface, if the path exists; interface names vary, so `eth0` may need replacement on your system. These commands are read-only.

## Types of drivers

Drivers are commonly grouped by the subsystem they serve.

- Block drivers handle storage devices that transfer data in blocks, such as disks, and appear as files under `/dev` with names such as `sda`.
- Character drivers handle devices that transfer data as a stream, such as terminals and serial ports, and also appear under `/dev`.
- Network drivers send and receive packets and appear as interfaces such as `eth0` or `wlan0`.
- Wireless drivers add configuration for monitor mode and packet injection, which matters for the wireless labs in Module 8.
- Graphics, sound, input, and sensor drivers serve their respective subsystems.
- Virtual drivers implement devices that exist only in software, such as loopback devices, virtual network interfaces, and the device nodes used by virtual machines.

The same principles apply to each: register with a subsystem, bind to devices, implement operations, and report state through sysfs.

## Device files and major/minor numbers

Many devices are accessed through special files under `/dev`. Each has a major number identifying the driver class and a minor number identifying a particular device. When a program opens the file, the kernel dispatches to the driver registered for that major number, which then handles operations on the specific minor.

```bash
# Show device files with major and minor numbers
ls -l /dev/sda /dev/null /dev/tty 2>/dev/null

# Show character and block devices registered in the kernel
cat /proc/devices | head -n 25

# Show device nodes managed by udev
ls /dev/disk/by-id 2>/dev/null | head -n 10
```

The `ls -l` output shows major and minor numbers in the size column where a file size would normally be. `/proc/devices` lists registered major numbers for character and block devices. `/dev/disk/by-id` contains stable symbolic links created by the device manager. These are read-only observations; exact device names vary by machine.

## udev and device management

The modern Linux device manager is udev. When the kernel detects a new device, it sends an event through a netlink socket. udev receives the event, applies rules from `/etc/udev/rules.d/`, creates device nodes, sets permissions and ownership, and creates symbolic links. This is why a USB stick appears automatically with a consistent name under `/dev/disk/by-id`.

udev rules can also run commands, which makes them a place where configuration can be both useful and dangerous. A rule that runs a program with elevated privileges from a user-writable location is a security risk. Defenders review udev rules as part of host hardening.

## Firmware

Many devices require firmware, small programs supplied by the vendor and loaded into the device by the driver at runtime. On Linux, firmware files usually live under `/lib/firmware`. The kernel requests a named firmware file through a user-space helper. If the file is missing, the device may not work. This is why some distributions ship a separate firmware package and why a wireless card may fail in a minimal installation until it is installed.

Firmware runs on the device itself, outside the kernel's direct control, so it has its own security considerations. Signed firmware and secure device update mechanisms protect against malicious firmware, and firmware updates are part of a complete patching programme.

## Loading drivers

Drivers can be compiled into the kernel image or built as modules. A built-in driver is always available; a module is loaded when needed or on demand. The initial RAM filesystem described in [[Linux-Boot-Process]] contains the modules needed to access the root filesystem. After boot, `modprobe` can load additional drivers.

```bash
# Show storage and network drivers currently loaded
lsmod | grep -Ei ' SATA|nvme|e1000|iwlwifi|ath' | head -n 10

# Find the module for a PCI device
lspci -k 2>/dev/null | grep -A2 -i 'network' | head -n 15

# Check firmware directory for a specific device family
ls /lib/firmware 2>/dev/null | head -n 10
```

`lsmod` lists loaded modules, and the grep filters for common driver families. `lspci -k` reports the kernel driver in use for each device. Listing `/lib/firmware` shows available firmware files. These are read-only checks useful for troubleshooting a device that does not work.

## Security analysis

Drivers are one of the largest sources of kernel vulnerabilities. They parse complex data from hardware and sometimes from user space, handle direct memory access, and manage buffers whose bounds must be checked carefully. A bug in a driver can crash the kernel or allow an attacker to execute code with kernel privileges. Wireless drivers are particularly exposed because they process untrusted radio frames, and they have a long history of security fixes.

Defences include keeping the kernel and firmware updated, loading only modules that are needed, requiring module signatures, using kernel hardening options such as DMA remapping, and confining device access with permissions and mandatory access control. Device files must have correct permissions: a world-writable device node can let an unprivileged user send commands to hardware.

From an incident-response perspective, an unexpected loaded module or a new device node may indicate an attack. In an authorized lab, record `lsmod`, `lspci`, and the contents of `/dev` as a baseline, then compare after each exercise. Remediation for a malicious driver involves unloading it if possible, removing its files, and rebooting from a clean image if kernel integrity is doubtful.

## Advanced topics

The Device Tree describes hardware on embedded systems, particularly ARM, replacing much of the discovery that PCI provides. Device-tree blobs are passed to the kernel at boot and describe buses, interrupts, and addresses. Newer bus technologies such as PCIe and USB continue to evolve. Virtual functions and SR-IOV let a single physical device appear as many virtual devices to virtual machines. Userspace I/O frameworks move parts of driver logic into user space for performance, with careful isolation. Tracing driver behaviour with ftrace and perf helps diagnose latency and errors.

## Common misconceptions

A common misconception is that drivers are user-space programs; most run in kernel space, though some frameworks place parts in user space. Another is that a device file is a normal file containing data; it is an interface whose operations call driver code. A third is that firmware is part of the driver; it is separate code loaded onto the device. A fourth is that all drivers must be loaded manually; the kernel and udev load most automatically.

## Related notes

See [[Kernel-Modules]], [[Kernel-Architecture]], [[Linux-Kernel]], [[Kernel-Space-and-User-Space]], [[Linux-Boot-Process]], and [[System-Calls]].

## Driver binding and device identifiers

A driver declares which devices it supports through identifiers such as PCI vendor and device codes or USB identifiers. When the kernel discovers a device, it matches those identifiers against registered drivers and binds them. The result appears in sysfs as a symbolic link from the device to its driver. Reading that link tells you which code controls a piece of hardware, which is useful for troubleshooting and for understanding attack surface.

```bash
# Show PCI devices and the kernel driver bound to each
lspci -k 2>/dev/null | head -n 25

# Show USB device identifiers
lsusb 2>/dev/null | head -n 10

# Show the driver link for a network interface
readlink -f /sys/class/net/eth0/device/driver 2>/dev/null || true
```

`lspci -k` reports the kernel driver in use and modules loaded for each PCI device. The sysfs link confirms the binding. Interface names vary, so replace `eth0` with the name from `ip -brief address show`.

## Firmware loading and its security implications

Many devices need firmware loaded by the driver before they work. The kernel requests a named file from user space, which searches `/lib/firmware`. If the file is missing, the device may fail to initialise. Firmware runs on the device itself, outside the kernel's direct control, so a compromised firmware image can behave maliciously. Signed firmware and secure update mechanisms address this in hardened environments.

```bash
# Show firmware files present for common device families
ls /lib/firmware 2>/dev/null | head -n 15

# Show kernel messages about firmware loading failures
journalctl -k -b 2>/dev/null | grep -i 'firmware' | tail -n 10 || true
```

Missing firmware often appears as a warning in the kernel log. Listing the directory shows what is available. These are read-only checks.

## Device nodes and permissions

Device nodes under `/dev` are created by the device manager with specific owners, groups, and modes. A node that is world-writable can let an unprivileged user send commands to hardware, which can be dangerous for disk and input devices. Rules under `/etc/udev/rules.d` control these attributes, and understanding them is part of host hardening.

```bash
# Show device nodes with permissions for storage and input
ls -l /dev/sda /dev/null /dev/input 2>/dev/null | head -n 10

# Show udev rules that set permissions
grep -Rh 'MODE=\|GROUP=' /etc/udev/rules.d/ 2>/dev/null | head -n 10 || true
```

`ls -l` shows owner, group, and mode. `MODE=` and `GROUP=` in udev rules are the source of these settings. These checks are read-only.

## Virtual devices and containers

Not all devices correspond to physical hardware. Loopback devices, dummy network interfaces, and container virtual devices are created entirely in software. Containers expose a filtered view of `/dev`, so a container may see few or no host devices unless they are deliberately passed through. This is a major isolation boundary: granting a container access to a host device often grants significant power.

```bash
# Show loop and virtual network devices
ls /dev/loop* 2>/dev/null | head -n 10
ip -brief address show | grep -E 'lo|docker|veth|virbr' | head -n 10
```

The listing shows software devices. Understanding which devices a workload can see is essential when assessing container isolation.

## Security analysis continued

Drivers process untrusted input from hardware and sometimes from user space, which makes them a large source of kernel vulnerabilities. Wireless drivers are especially exposed because they parse radio frames from anyone nearby. Defences include prompt kernel and firmware patching, loading only needed modules, requiring signatures, restricting device node permissions, and using hardware isolation such as IOMMU where available.

Detection inventories loaded drivers, device nodes, and firmware files as a baseline, then compares after changes. An unexpected driver or a device node with altered permissions can indicate tampering. Remediation involves unloading the driver if possible, correcting permissions, and restoring from a verified image if kernel integrity is doubtful.

## Summary and study path

Device drivers translate generic kernel requests into device-specific operations and appear through `/dev` and `/sys`. They are bound by identifiers, may require firmware, and are a major kernel attack surface. Continue with [[Kernel-Modules]], [[Kernel-Architecture]], [[Kernel-Space-and-User-Space]], and [[System-Calls]].

## Character devices and ioctl

Character devices provide a stream of bytes or a control interface through device nodes. Terminals, serial ports, and pseudo-devices such as `/dev/null` and `/dev/zero` are character devices. Many drivers expose device-specific operations through the `ioctl` system call, number 16 on x86-64 and 29 on ARM64. An ioctl request has a command code and an argument whose meaning is defined by the driver. This flexibility is useful but creates an attack surface when a driver fails to validate the argument.

```bash
# Show character devices and their major numbers
cat /proc/devices | head -n 20

# Show common character device nodes
ls -l /dev/null /dev/zero /dev/random /dev/tty 2>/dev/null
```

`/proc/devices` lists registered major numbers for character and block devices. The device nodes show their major and minor numbers. Understanding this mapping explains how an operation on a node reaches a particular driver.

## Block devices and the I/O path

Block devices transfer fixed-size blocks and appear as files such as `/dev/sda` or `/dev/nvme0n1`. A read through the page cache may be satisfied without a device operation, while a miss builds a block request that passes through the I/O scheduler to the driver. The scheduler can merge and reorder requests to improve throughput, which is why the order of operations observed at the device may differ from the order requested by the filesystem.

```bash
# List block devices and their schedulers
lsblk 2>/dev/null | head -n 15
for dev in /sys/block/sd* /sys/block/nvme*; do
  [ -e "$dev/queue/scheduler" ] && printf '%s: ' "$dev" && cat "$dev/queue/scheduler"
done 2>/dev/null
```

`lsblk` shows the block device tree. Reading the scheduler files shows which scheduler is active and available. These are read-only checks useful for performance investigation.

## Driver development and testing in a lab

Writing a minimal module is a classic way to learn the driver model, but hardware drivers require care. Use a virtual device rather than real hardware, work in a disposable VM, and test thoroughly before loading anything that touches physical devices. A bug in kernel code crashes the whole system rather than a single program.

```bash
# Confirm the build environment for modules
uname -r
ls -d /lib/modules/$(uname -r)/build 2>/dev/null || echo 'kernel headers not installed'
command -v make gcc
```

A missing build directory means kernel headers are not installed. Installing them in a lab enables a first module exercise. Keep such experiments isolated and snapshot the VM.

## Summary continued

Drivers connect the kernel to hardware through device nodes, sysfs, and subsystem-specific operations. They are bound by identifiers, may need firmware, and parse untrusted input. Their privileged position makes them a major security concern. Continue with [[Kernel-Modules]], [[Kernel-Architecture]], [[Kernel-Space-and-User-Space]], and [[System-Calls]].

## References

- [Linux device model documentation](https://docs.kernel.org/driver-model/) — Linux kernel community, current. Accessed 2026-11-25.
- [Linux Device Drivers, 3rd edition](https://lwn.net/Kernel/LDD3/) — Jonathan Corbet, Alessandro Rubini, and Greg Kroah-Hartman, 2005. Accessed 2026-11-25.
- [udev(7) — Linux manual page](https://man7.org/linux/man-pages/man7/udev.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux firmware documentation](https://docs.kernel.org/driver-api/firmware/) — Linux kernel community, current. Accessed 2026-11-25.
- [lspci(8) — Linux manual page](https://man7.org/linux/man-pages/man8/lspci.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
