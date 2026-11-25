---
title: Linux Boot Process
aliases:
  - Linux Boot Sequence
tags:
  - operating-system-security
  - boot-security
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Boot Process

The Linux boot process is the sequence from firmware handoff to a login prompt. It includes the bootloader, kernel decompression and initialization, the initial RAM disk, mounting the root file system, and starting user space through systemd or another init system.

> [!info]+ Key idea
>
> Linux boot is a series of handoffs: firmware to bootloader, bootloader to kernel, kernel to initramfs, and initramfs to the real root file system. Each handoff is a security decision point.

## 1. Fundamentals: Stages of a Linux boot

A Linux boot begins when firmware or a boot manager starts a bootloader. On UEFI systems this is an EFI application in the EFI System Partition. The bootloader locates the kernel image and initial RAM disk, builds a command line, and jumps to the kernel. The kernel decompresses itself, initializes hardware using drivers from the initial RAM disk, mounts the real root file system, and starts the first process. That process, usually systemd, starts services and eventually presents a login prompt. See [[Bootloaders]], [[Kernel-Loading]], and [[Initramfs]].

The design separates early hardware setup from the final operating system. The initial RAM disk exists because the kernel may not have the drivers needed to read the root disk. It provides a small root file system in memory containing those drivers. Once the real root is mounted, the kernel switches to it and discards the initial RAM disk. See [[Initramfs]].

> [!note]+ Terminology
>
> "init" is the first user-space process, with process identifier 1. "systemd" is a common init system and service manager. "Pivot root" is the operation that switches from the initial RAM disk to the real root file system. "Runlevel" or "target" describes a system state such as multi-user or graphical.

### 1.1 BIOS and UEFI paths

On a legacy BIOS system, firmware reads the Master Boot Record and starts GRUB in stages. On a UEFI system, firmware reads a boot entry and starts GRUB or systemd-boot as an EFI application. The later stages are the same. The Linux kernel does not care which firmware started it; it receives a command line and a memory map from the bootloader in either case. See [[BIOS]] and [[UEFI]].

### 1.2 Distribution differences

Distributions differ in details. Some use GRUB, others use systemd-boot. Some store kernels in `/boot` as separate files, others use a unified kernel image. Some mount the EFI System Partition at `/boot/efi`, others at `/boot`. The init system is usually systemd but can be OpenRC or another alternative. Understanding these variations prevents incorrect assumptions during inspection.

### 1.3 A short history

Early Linux systems used LILO, which wrote a fixed map of kernel locations to the boot sector. GRUB replaced it with a file system aware loader that could read configuration at boot. GRUB 2 added modular design and UEFI support. systemd later unified service management and added the journal and the boot analysis tool. These changes made Linux boot more flexible and more observable. They also added layers that must be configured correctly for security.

### 1.4 Why the process identifier 1 matters

The first user-space process has process identifier 1 and is the ancestor of all other processes. It runs as root and has special responsibilities, such as reaping orphaned processes. On most distributions it is systemd. Because it starts all services, compromising it or its configuration gives control of the whole system. Boot security aims partly at ensuring that the process identifier 1 that starts is the expected one. See [[Kernel-Loading]].

## 2. Technical internals: The Linux boot flow

The flowchart below shows the Linux boot sequence with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Firmware starts bootloader"] --> B["Bootloader reads configuration"]
    B --> C["Bootloader loads kernel and initramfs"]
    C --> D["Build kernel command line"]
    D --> E["Kernel decompresses itself"]
    E --> F["Kernel initializes core subsystems"]
    F --> G["Kernel unpacks initramfs"]
    G --> H["Initramfs loads storage drivers"]
    H --> I["Kernel mounts real root file system"]
    I --> J["Kernel pivots to real root"]
    J --> K["Kernel starts init or systemd"]
    K --> L["Services start"]
    L --> M["Login prompt appears"]
```

Firmware starts the bootloader. The bootloader loads the kernel and initial RAM disk, builds the command line, and jumps to the kernel. The kernel decompresses, initializes core subsystems, and unpacks the initial RAM disk. Drivers from the initial RAM disk let the kernel find the root disk. The kernel mounts the real root, pivots to it, and starts init. Init starts services and the login prompt appears.

### 2.1 Kernel decompression and early setup

Linux kernels are usually stored compressed. The first code to run decompresses the kernel into memory. The kernel then sets up page tables, initializes the scheduler, and parses the command line. It discovers CPUs and memory from information passed by firmware, often through ACPI (Advanced Configuration and Power Interface) tables. Early console output appears at this point. Messages such as "Linux version" mark the start of kernel initialization.

### 2.2 Initial RAM disk role

The initial RAM disk is a compressed archive containing a small root file system. It includes kernel modules for storage controllers and file systems, plus scripts that assemble RAID arrays or unlock encrypted volumes. A script named `init` inside the initial RAM disk runs early. On distributions with systemd, the initial RAM disk may contain a minimal systemd instance. After the real root is ready, the kernel pivots to it and runs the real init. See [[Initramfs]].

### 2.3 systemd startup

systemd is the default init system on most distributions. It reads unit files that describe services, mounts, and targets. It starts the default target, which usually leads to a display manager or a text login. systemd also handles logging through the journal. The early boot stages are visible with `systemd-analyze`, which reports how long firmware, kernel, and user space took. See [[Boot-Log-Analysis]].

### 2.4 Security enforcement points

Linux applies several security decisions during boot. The kernel can enable mandatory access control such as SELinux or AppArmor. It can drop privileges and apply seccomp filters to early processes. With Secure Boot, the bootloader and kernel signatures are verified. With measured boot, hashes are recorded in the TPM. Disk encryption keys can be unsealed only if the measured boot state matches policy. See [[Linux-Secure-Boot]] and [[TPM-Attestation]].

### 2.5 Boot messages and the console

The kernel prints messages through a early console mechanism before a full console driver is ready. These messages include the kernel version, command line, CPU and memory information, and driver initialization. They are stored in the kernel ring buffer and become visible through the journal once user space starts. The `dmesg` command reads the ring buffer directly. Reviewing the first lines of a boot tells you which kernel started, with which parameters, and whether drivers failed. This is the primary evidence for boot troubleshooting.

### 2.6 Service startup order

systemd starts services according to dependencies declared in unit files. Targets group units into states such as multi-user and graphical. A service with weak permissions or an unsafe unit file can run with elevated privileges during startup. Hardening unit files with restrictions such as `ProtectSystem` and `NoNewPrivileges` reduces this risk. This is part of boot security because these services start before a user logs in. See [[Boot-Hardening]].

## 3. Security analysis: Linux boot threats

The Linux boot chain faces several threats.

- Kernel parameter tampering. An attacker with menu access can add parameters that disable SELinux, start a single-user shell, or change the root device. See [[Bootloader-Tampering]].
- Kernel or initrd replacement. Modifying these files changes code that runs at the highest privilege. See [[Kernel-Loading]].
- Initramfs tampering. The initial RAM disk can contain scripts that capture encryption passphrases. See [[Initramfs]].
- Early user-space compromise. A malicious service started by systemd runs with the privileges assigned to it.
- Physical access attacks. An attacker can boot from external media or reach the boot menu. See [[Evil-Maid-Attack]].

> [!warning]+ Parameters are data, not signed code
>
> Secure Boot verifies code, not the kernel command line. A signed bootloader can pass arbitrary parameters to a signed kernel. Protect the boot menu with a password and restrict physical access.

Root cause: early code runs with full privileges and before access control is active. Detection includes hashing kernel and initrd files, reviewing boot entries and command lines, and monitoring journal logs for unusual early services. Mitigation includes Secure Boot, signed kernels, menu passwords, restricted write access to boot files, full disk encryption, and measured boot with TPM-backed keys. See [[Boot-Hardening]].

### 3.1 Attack prerequisites and impact

Changing boot files requires root or physical access. Editing menu parameters needs only physical access if the menu is unprotected. The impact is persistent privileged code execution. Because an attacker who controls the kernel can hide files, disable security modules, and capture credentials, recovery usually requires reinstalling from trusted media. Disk encryption limits data exposure but does not prevent code execution at the encryption prompt.

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Parameter tampering | Physical menu access | Security disabled or shell started | Menu password and encryption |
| Kernel replacement | Root or physical access | Persistent privileged code | Signed kernels and hashing |
| Initrd tampering | Write access to boot files | Passphrase capture | Signed images and TPM sealing |
| Malicious early service | Compromised unit file | Privileged code at startup | Unit hardening and auditing |

### 3.2 Real-world pattern

A typical finding is a kernel command line that contains an unexpected `init=` parameter pointing to a nonstandard binary. The system boots normally, but the first process is attacker code. Investigators find it by comparing `/proc/cmdline` with the baseline recorded at build time. Because the parameter is data, Secure Boot did not block it. The lesson is that boot configuration must be baselined and protected, not just code. See [[Bootloader-Tampering]].

## 4. Practical implementation: Inspecting a Linux boot

The commands below are read-only and illustrative.

### 4.1 Identify boot mode and entries

```bash
# Confirm UEFI mode
test -d /sys/firmware/efi && echo "UEFI" || echo "Legacy BIOS"

# List UEFI boot entries
efibootmgr -v

# Show the kernel command line used this boot
cat /proc/cmdline
```

Purpose and options. The directory test detects UEFI. `efibootmgr -v` lists boot entries. `/proc/cmdline` shows parameters. No root is needed. Expected output is a mode, a boot entry list, and a single command line. Review the command line for unexpected parameters such as `init=`, `rd.break`, or `selinux=0`. See [[Secure-Boot-Troubleshooting]].

### 4.2 Check Secure Boot state

```bash
# Report Secure Boot state
mokutil --sb-state
```

Purpose and options. `mokutil` reports Secure Boot state when the system uses shim. `--sb-state` needs no root. Expected output is `SecureBoot enabled` or `SecureBoot disabled`. A common error is a missing command on distributions without shim; read the `SecureBoot` UEFI variable instead. See [[Linux-Secure-Boot]].

### 4.3 Review boot timing and logs

```bash
# Show how long each boot phase took
systemd-analyze

# Show kernel messages from the current boot
journalctl -b -k --no-pager

# Show messages from the previous boot
journalctl -b -1 --no-pager
```

Purpose and options. `systemd-analyze` reports firmware, kernel, and user-space time. `journalctl -b -k` shows kernel messages. `-b -1` shows the previous boot, useful after a crash. No root is needed for public messages. Expected output includes a timing summary and timestamped kernel lines. Empty output means systemd is not in use or the journal is not persisted. See [[Boot-Log-Analysis]].

### 4.4 Inspect boot files

```bash
# List kernels, initrd images, and the bootloader configuration
ls -l /boot/vmlinuz-* /boot/initrd.img-*
sudo grep -n "menuentry\|linux\|initrd" /boot/grub/grub.cfg | head -40
```

Purpose and options. `ls -l` shows files and dates. `grep` shows GRUB entries. Root may be needed to read `grub.cfg`. Expected output lists kernel and initrd files and menu entries. Compare against a baseline to detect changes.

> [!note]+ Safety
>
> Do not edit boot files or kernel parameters on a host. Use a virtual machine with a snapshot for experiments.

## 5. Advanced topics: Enterprise Linux boot

Enterprises standardise Linux boot configuration. They enable Secure Boot with distribution keys, enroll machine owner keys where needed, and verify that kernels are signed. They use TPM-backed encryption so disks unlock only when measurements match policy. Boot entries and kernel command lines are recorded as part of a build baseline. Journal logs are forwarded to a central system for analysis. See [[TPM-Attestation]] and [[BitLocker-Integration]] for the Windows equivalent concepts.

Updates require care. A kernel update writes new files to `/boot` and updates the bootloader configuration. If Secure Boot is enabled, the new kernel must be signed by a trusted key. A failed update can leave a system booting an old kernel, so administrators verify the active kernel with `uname -r` after reboot. Third-party kernel modules often require signing or enrolling a machine owner key, which weakens the chain if done carelessly.

Research topics include unified kernel images, measured boot of the entire Linux boot chain, and remote attestation of Linux systems. Each aims to make the sequence verifiable rather than merely functional.

### 5.1 Typical failure points

Common failures include a full `/boot` partition that prevents kernel installation, a missing initrd for a new kernel, a broken GRUB configuration after an update, and a device path in a UEFI boot entry that no longer resolves. Each has characteristic messages in the journal or at the console. A methodical check of boot mode, boot entry, boot files, and command line resolves most cases. See [[Secure-Boot-Troubleshooting]].

### 5.2 Recording a boot baseline

A useful exercise in a lab is to record a baseline of the boot state. Capture the boot mode, the output of `efibootmgr -v`, the contents of `/proc/cmdline`, hashes of kernel and initrd files, and the Secure Boot state. Store these outside the machine. After an update or a suspected incident, repeat the capture and compare. Differences are not always malicious, since legitimate updates change files, but they focus the investigation. This practice turns a vague suspicion into a concrete question about what changed. Include the kernel version reported by `uname -r` after reboot, because a system can boot an older kernel if a new one failed. Compare the active kernel with the newest installed kernel as an additional check. Record the journal from both the current and previous boot so evidence of a failed startup is preserved. These steps make the baseline useful during real incidents.

## Related notes

- [[Bootloaders]] — the program that starts Linux.
- [[Kernel-Loading]] and [[Initramfs]] — kernel startup details.
- [[Linux-Secure-Boot]] — signature verification on Linux.
- [[Boot-Log-Analysis]] — reading journal evidence.
- [[Windows-Boot-Process]] — the Windows comparison.
- [[Boot-Hardening]] — defensive configuration.

## References

- [Linux kernel documentation: boot parameters](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [GNU GRUB manual](https://www.gnu.org/software/grub/manual/grub/) — Free Software Foundation. Accessed 2026-11-25.
- [systemd-analyze documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html) — freedesktop.org. Accessed 2026-11-25.
- [journalctl manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — freedesktop.org. Accessed 2026-11-25.
- [mokutil manual](https://www.man7.org/linux/man-pages/man1/mokutil.1.html) — man7.org. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
