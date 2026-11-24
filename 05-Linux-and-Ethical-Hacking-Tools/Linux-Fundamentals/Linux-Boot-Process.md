---
title: Linux Boot Process
aliases:
  - Linux boot sequence
  - how Linux boots
tags:
  - linux
  - boot
  - internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Boot Process

> [!info]+ Key idea
>
> Booting a Linux system is a chain of handoffs: firmware loads a bootloader, the bootloader loads the kernel and initial RAM filesystem, the kernel initialises hardware and mounts the root filesystem, and the first user-space process starts services.

## Why the boot sequence matters

Understanding boot explains where security controls apply and where evidence lives. Secure Boot validates firmware and bootloader signatures. Boot parameters control kernel behaviour. The initial RAM filesystem contains drivers and tools needed before the real root filesystem is available. The first user-space process decides which services run. Each step is a place where configuration can help or harm security, and each step leaves traces in logs.

This note gives the whole sequence. The bootloader is examined in [[GRUB]], the service manager in [[systemd]], and the broader topic of init systems in [[Init-Systems]].

## The sequence at a glance

```mermaid
flowchart TD
    A["Firmware BIOS or UEFI runs power on tests"]
    B["Firmware selects a boot device and loads the bootloader"]
    C["Bootloader presents a menu and reads kernel parameters"]
    D["Bootloader loads the kernel image and initramfs into memory"]
    E["Kernel decompresses itself and initialises core subsystems"]
    F["Kernel unpacks initramfs and loads needed drivers"]
    G["Kernel mounts the real root filesystem and switches to it"]
    H["Kernel starts process 1 the init system"]
    I["Init system mounts filesystems and starts services"]
    J["Login prompt or display manager appears"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
```

The diagram shows the handoffs. Each arrow transfers control to the next component. If any step fails, the system does not reach a usable state, so boot problems are diagnosed by finding the last successful step.

## Step 1: firmware

When power is applied, firmware runs first. Traditional BIOS performs power-on self tests and reads the first sector of a bootable disk, where a bootloader stage resides. Modern systems use Unified Extensible Firmware Interface, abbreviated UEFI, which stores boot entries in non-volatile variables and loads an EFI application from an EFI System Partition, usually a FAT-formatted directory mounted at `/boot/efi`.

UEFI supports Secure Boot, a feature that verifies signatures of boot components before running them. When enabled with trusted keys, Secure Boot prevents unsigned bootloaders or kernels from executing, which blocks a class of persistent malware. Managing keys and enrolling custom kernels requires care; this is why dual-boot systems sometimes disable it.

## Step 2: the bootloader

The bootloader's job is to locate a kernel, pass it parameters, and transfer control. GRUB (GRand Unified Bootloader) is the default on most Linux distributions. It can present a menu of kernels, support recovery modes, and chainload other operating systems. Its configuration lives under `/boot/grub` and `/etc/default/grub`, and changes require regenerating the main configuration file. See [[GRUB]].

Boot parameters are strings passed to the kernel, visible later in `/proc/cmdline`. They can select a root device, set the console, enable or disable features, and change security behaviour. Because they influence kernel configuration, protecting the bootloader menu with a password is a sensible hardening step on systems where physical access is a concern.

## Step 3: the kernel and initramfs

The bootloader loads a compressed kernel image and an initial RAM filesystem, abbreviated initramfs or initrd. The initramfs is a small archive containing kernel modules, firmware, and helper tools needed very early. It exists because the kernel may not have the driver required to read the real root filesystem; the initramfs supplies that driver first.

The kernel decompresses itself, sets up memory management and scheduling, initialises the console, and probes hardware. It then unpacks the initramfs, runs its startup script, loads the necessary modules, and finds the real root device. Once that device is available, the kernel performs a root switch, often called `pivot_root`, and continues from the real filesystem.

## Step 4: process 1 and services

The final kernel action in userspace startup is to execute an init program as process identifier 1. On most modern distributions this is systemd. Process 1 is special: it is the ancestor of all other user processes, it adopts orphaned children, and it must not exit, because that would panic the kernel.

The init system mounts filesystems listed in configuration, sets the hostname and locale, starts network services, and eventually starts a login prompt or display manager. See [[systemd]] and [[Init-Systems]].

## Observing boot on a live system

```bash
# Show the exact parameters passed to the kernel at boot
cat /proc/cmdline

# Show the running kernel release and version
uname -r
uname -v

# Show the last boot's messages from the kernel ring buffer
dmesg | head -n 25

# Show the most recent boot journal
journalctl -b -n 25 --no-pager

# List previous boots recorded in the journal
journalctl --list-boots | head -n 10

# Show the boot loader configuration directory
ls -l /boot 2>/dev/null | head -n 15
```

`cat /proc/cmdline` reveals the parameters that shaped the current boot. `dmesg` reads the kernel ring buffer, which contains hardware detection messages. `journalctl -b` shows messages from the current boot, and `--list-boots` lists earlier boots. Listing `/boot` shows kernel images and bootloader files. Some commands may require root privileges.

> [!warning]+ Illustrative output
>
> Boot parameters, kernel versions, and messages are machine specific. Record real output from your lab and do not fabricate it in a report.

## Boot failures and recovery

Boot problems are diagnosed by identifying the last successful stage. If firmware does not find a device, check cabling or the UEFI boot entry. If the bootloader does not appear, the EFI file or bootloader installation may be damaged. If the kernel starts but cannot mount the root filesystem, the initramfs may lack a driver or the root parameter may be wrong. If services fail, the init system's journal shows which unit failed.

A common recovery method is to choose an older kernel from the bootloader menu or boot a recovery entry that drops to a root shell. From there, configuration can be edited, filesystems checked, and packages reinstalled. This is why keeping a known-good kernel available is wise.

## Security analysis

Boot is a high-value target because code running early can control everything after it. Threats include malicious bootloaders, tampered kernel images, and modified initramfs contents. Defences include Secure Boot, a password-protected bootloader menu, verified package files under `/boot`, restricted permissions on boot configuration, and measured boot that records component hashes for later attestation.

Kernel parameters can weaken security if changed, for example by disabling mandatory access control or enabling single-user mode. Protect bootloader configuration from unauthorised modification and monitor it for changes. In an authorized lab, record checksums of files in `/boot` and the contents of `/proc/cmdline` as a baseline, then verify them after each exercise.

## Advanced topics

UEFI Secure Boot uses a chain of keys including the platform key, key exchange key, signature database, and forbidden signature database. Custom kernels require signing or enrolment. The initramfs can be rebuilt with `dracut` or `update-initramfs` after adding drivers. Boot loaders can load a compact kernel and an initial filesystem over the network for diskless systems. Measured boot stores hashes in a Trusted Platform Module so a remote party can verify system integrity. Container and cloud images often skip firmware and bootloader stages because a hypervisor loads the kernel directly.

## Common misconceptions

A common misconception is that the bootloader loads the whole operating system; it only loads the kernel and initramfs. Another is that `/boot` contains the entire kernel's runtime files; it contains images and bootloader data, while the kernel runs from memory. A third is that initramfs is a partition; it is an archive loaded into memory. A fourth is that process 1 is always systemd; other init systems exist.

## Related notes

See [[GRUB]], [[systemd]], [[Init-Systems]], [[Kernel-Modules]], [[Linux-Kernel]], and [[Linux-Architecture]].

## UEFI boot in more detail

On a UEFI system, firmware does not execute code from the first sector of a disk in the way BIOS did. Instead it maintains a list of boot entries stored in non-volatile variables, each pointing to an EFI application usually located in the EFI System Partition. That partition is FAT-formatted and mounted at `/boot/efi` on a running Linux system. When the firmware selects an entry, it loads the EFI application, which may be the GRUB EFI binary or the kernel directly with a bundled command line.

The boot entry can be inspected with `efibootmgr`, which lists identifiers, descriptions, and paths. Changing entries requires care, because a mistake can leave the machine unable to start. In a lab, record the current entries before experimenting.

```bash
# Show UEFI boot entries if the system uses UEFI
sudo efibootmgr -v 2>/dev/null | head -n 20 || echo 'not a UEFI system or tool unavailable'

# Show the EFI System Partition and its contents
findmnt /boot/efi 2>/dev/null || true
ls -R /boot/efi/EFI 2>/dev/null | head -n 25
```

`efibootmgr -v` prints boot order and entry details. Listing `/boot/efi/EFI` shows the installed loaders. These are read-only checks suitable for a lab baseline.

## Secure Boot and measured boot

Secure Boot verifies signatures of boot components before executing them, creating a chain of trust from firmware to bootloader to kernel. When the kernel is booted under Secure Boot with lockdown enabled, unsigned kernel modules are rejected and certain privileged interfaces are restricted. This blocks a class of persistent attacks but requires a workflow for signing custom kernels and modules.

Measured boot is different: it records hashes of boot components in a Trusted Platform Module so that a remote party can later verify what ran. It does not prevent boot, but it provides evidence. Both features appear in hardened environments and in labs studying boot security.

```bash
# Show whether the running kernel reports Secure Boot state
test -d /sys/firmware/efi && echo 'UEFI firmware' || echo 'BIOS or non-EFI'
cat /sys/kernel/security/securelevel 2>/dev/null || true

# Show kernel lockdown state where exposed
cat /sys/kernel/security/lockdown 2>/dev/null || true
```

The paths are informational and may be absent depending on configuration. Their absence is not an error; it means the interface is not exposed.

## The initramfs in practice

The initial RAM filesystem is a compressed archive loaded into memory by the bootloader. It contains a small init script, kernel modules for storage and filesystem access, firmware files, and helper tools. Its purpose is to bridge the gap between a generic kernel and the specific hardware and root filesystem of the machine. Once the root device is available, the initramfs script mounts it and switches to it, after which the real init system takes over.

```bash
# Identify the initramfs image used by the running kernel
ls -l /boot/initrd.img-$(uname -r) 2>/dev/null || ls -l /boot/initramfs-$(uname -r).img 2>/dev/null || true

# Show its type and size
file /boot/initrd.img-$(uname -r) 2>/dev/null || true

# Show any configuration that controls its contents
ls /etc/initramfs-tools 2>/dev/null | head -n 10 || ls /etc/dracut.conf.d 2>/dev/null | head -n 10 || true
```

Debian family systems commonly use `initramfs-tools`, while Fedora family systems use `dracut`. Rebuilding the initramfs after adding a driver is a common repair step. Take a snapshot first, because a broken initramfs prevents boot.

## Boot troubleshooting guide

Diagnosis follows the chain. If firmware does not see a device, check physical connections and boot order. If the bootloader menu does not appear, the EFI entry or bootloader files may be damaged. If the kernel starts but stops with a message about mounting the root filesystem, check the root parameter and the initramfs drivers. If services fail after the kernel is up, use the journal to identify the unit.

```bash
# Collect boot diagnostics in one pass
cat /proc/cmdline
journalctl -b -p warning --no-pager 2>/dev/null | head -n 25
dmesg -T 2>/dev/null | tail -n 25
systemctl --failed 2>/dev/null | head -n 15
```

`journalctl -b -p warning` filters to warnings and errors from the current boot. `dmesg -T` shows kernel messages with human-readable timestamps where permitted. `systemctl --failed` lists units that did not start. Together they locate the failing stage.

## Security analysis continued

Boot security is foundational because code running early controls everything after it. Threats include a tampered bootloader, a modified kernel image, a malicious initramfs, and kernel parameters that disable protections. Defences include Secure Boot, signatures on boot components, restricted permissions on `/boot`, bootloader password protection, measured boot with attestation, and full-disk encryption to protect data if the machine is stolen.

In an authorized lab, record checksums of files in `/boot` and the contents of `/proc/cmdline` as a baseline, then compare after any change. This simple integrity check detects many boot tampering attempts.

## Summary and study path

Boot is a chain of handoffs from firmware through bootloader, kernel, initramfs, and process 1. Each step is a place where configuration shapes security and where evidence can be collected. Continue with [[GRUB]], [[systemd]], [[Init-Systems]], and [[Kernel-Modules]].

## Initramfs construction and repair

An initramfs is built by a tool that collects drivers, firmware, and helper scripts based on the current hardware. On Debian family systems, `update-initramfs` uses configuration under `/etc/initramfs-tools`; on Fedora family systems, `dracut` reads files under `/etc/dracut.conf.d`. Rebuilding after adding a storage driver is a standard repair when the kernel cannot find the root filesystem.

```bash
# Rebuild the initramfs for the running kernel in a lab, if the tool exists
sudo update-initramfs -u -k $(uname -r) 2>/dev/null || sudo dracut -f 2>/dev/null || echo 'no initramfs tool available'

# Confirm the image timestamp changed
ls -l /boot/initrd.img-$(uname -r) 2>/dev/null || true
```

This changes boot files, so use it only in a disposable lab VM with a snapshot. A mistake here can prevent boot.

## Boot parameters that affect security

Several kernel parameters change the security posture. `quiet` hides messages, `init=` selects the first process, and `single` or a rescue target reaches a minimal environment. Parameters can enable or disable features such as mandatory access control and control the behaviour of mitigations. Because they are set by the bootloader and visible in `/proc/cmdline`, protecting bootloader configuration is part of protecting these choices.

```bash
cat /proc/cmdline
sudo grep -R 'GRUB_CMDLINE_LINUX' /etc/default/grub 2>/dev/null
```

Comparing the two shows which parameters came from configuration. Any unexpected parameter deserves investigation.

## Summary continued

The boot chain from firmware to process 1 is where trust begins and where configuration shapes security. Each stage produces evidence in `/proc`, the kernel ring buffer, and the journal. Continue with [[GRUB]], [[systemd]], [[Init-Systems]], and [[Kernel-Modules]].

## References

- [Linux Boot Process documentation](https://docs.kernel.org/admin-guide/bootconfig.html) — Linux kernel community, current. Accessed 2026-11-25.
- [GRUB manual](https://www.gnu.org/software/grub/manual/grub/) — GNU Project, current. Accessed 2026-11-25.
- [systemd documentation and bootup(7)](https://www.freedesktop.org/software/systemd/man/latest/bootup.html) — systemd project, current. Accessed 2026-11-25.
- [Kernel parameters documentation](https://docs.kernel.org/admin-guide/kernel-parameters.html) — Linux kernel community, current. Accessed 2026-11-25.
- [dmesg(1) — Linux manual page](https://man7.org/linux/man-pages/man1/dmesg.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [journalctl(1) documentation](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — systemd project, current. Accessed 2026-11-25.
