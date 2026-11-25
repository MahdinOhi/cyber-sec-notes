---
title: BIOS UEFI Inspection Lab
aliases:
  - BIOS UEFI Inspection Lab
  - Firmware Interface Inspection Lab
tags:
  - operating-system-security
  - boot-security
  - firmware
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# BIOS UEFI Inspection Lab

> [!info]+ Key idea
>
> Firmware is the first code that runs when a computer starts. This lab shows how to tell whether a virtual machine uses legacy BIOS or UEFI, how to inspect the EFI System Partition, and how to read boot entries without changing the boot path.

## Title and Objective

This lab is called BIOS UEFI Inspection Lab. The objective is to understand the difference between legacy BIOS and UEFI firmware and to inspect the boot structures each leaves on disk. You will identify the firmware type from inside a Linux virtual machine, list the EFI System Partition and its boot entries with `efibootmgr`, and read firmware information from sysfs. All work is read-only and happens in a disposable VM.

The theory behind this lab is in [[BIOS]], [[UEFI]], [[EFI-System-Partition]], and [[Boot-Managers]].

## Difficulty

Beginner to intermediate. Basic Linux command-line skills are enough, and every field is explained.

## Learning Outcomes

After you finish this lab you can:

1. Explain how legacy BIOS and UEFI differ in how they start an operating system.
2. Determine the firmware type of a running Linux VM.
3. Describe the role of the EFI System Partition and locate it.
4. List UEFI boot entries with `efibootmgr` and explain the fields.
5. Explain why UEFI firmware configuration matters to boot security.

## Prerequisites

- A UEFI-capable virtual machine running Ubuntu 24.04, named `firmware-vm`, with a snapshot named `firmware-clean`.
- The `efibootmgr` package installed.
- Familiarity with disk partitions from the concept notes.
- The concept notes [[Computer-Startup-Process]] and [[UEFI]].

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `firmware-vm`, configured for UEFI firmware.
- The `efibootmgr` package: `sudo apt install efibootmgr`.
- Shell tools: `lsblk`, `findmnt`, `blkid`, `cat`, and `ls`.
- Hypervisor settings that expose UEFI firmware, such as the EFI toggle in VirtualBox.
- Snapshot support in the hypervisor.

## Lab Environment

You work inside a single Linux VM. The lab is read-only; you do not change boot entries or firmware settings. You create the `firmware-clean` snapshot first. The VM has a GPT-partitioned disk and an EFI System Partition because it boots in UEFI mode.

The diagram shows the first steps of the UEFI boot path.

```mermaid
flowchart TD
    A["Firmware power on"] --> B["UEFI initializes hardware"]
    B --> C["Firmware reads boot entries from NVRAM"]
    C --> D["EFI application loaded from the ESP"]
    D --> E["Bootloader loads the operating system kernel"]
```

Each step uses data stored either in firmware NVRAM or on the EFI System Partition. Understanding where the data lives helps you understand what an attacker would target.

## Initial Configuration

Install the tool and confirm the firmware interface.

```bash
# Purpose: install the UEFI boot manager tool.
sudo apt update
sudo apt install -y efibootmgr

# Purpose: detect whether the system booted in UEFI or legacy BIOS mode.
if [ -d /sys/firmware/efi ]; then
  echo "UEFI boot detected"
else
  echo "Legacy BIOS boot detected"
fi

# Purpose: show the disk layout and mount points.
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT
findmnt /boot/efi
```

The test for `/sys/firmware/efi` is the standard way to detect UEFI from userspace. The directory exists only when the kernel was booted through UEFI. `lsblk` shows block devices and the filesystem on each partition. `findmnt /boot/efi` shows whether the EFI System Partition is mounted there. These commands need no special privilege except for package installation.

If the directory is absent, change the VM firmware setting to UEFI in the hypervisor and reinstall the VM. If `findmnt` prints nothing, the ESP may be mounted elsewhere or not mounted; check with `lsblk` and `blkid`.

## Safety Requirements

> [!warning]+ Read-only firmware inspection
>
> This lab does not change firmware settings, boot order, or boot entries. Do not run `efibootmgr -b -B`, `-o`, or any option that deletes or reorders entries. Do not write to the EFI System Partition. Work only inside `firmware-vm`, never on the host. Take the `firmware-clean` snapshot before starting.

- Use only commands that list or print information.
- Do not modify files under `/boot/efi`.
- Do not change the VM firmware settings after the lab begins.
- If the VM fails to boot, restore the snapshot from the hypervisor console.

## Step-by-Step Procedure

1. Install `efibootmgr` and detect the firmware type as shown above.
2. Read firmware vendor and version information from sysfs.
3. Locate the EFI System Partition with `lsblk` and confirm its filesystem type.
4. Inspect the mount point and list the files under `/boot/efi`.
5. List the UEFI boot entries with `efibootmgr` and record each field.
6. Use `blkid` to show the partition label and UUID.
7. Read the boot entries again with verbose options and compare with the file listing.
8. Explain how a change to an NVRAM entry or the ESP could redirect the boot path.
9. Confirm you changed nothing by comparing the first and last `efibootmgr` output.
10. Power off the VM and restore the snapshot.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `efibootmgr` | List UEFI boot entries | `-v` verbose, `-o` shows boot order | root to read all entries reliably | `BootCurrent`, `BootOrder`, and `Boot####` lines |
| `ls /sys/firmware/efi` | List EFI information exposed by the kernel | None | User | Files and directories such as `vars`, `systab`, `fw_platform_size` |
| `cat /sys/firmware/efi/fw_platform_size` | Show firmware word size | None | User | `64` for 64-bit UEFI |
| `dmidecode -t 0` | Show BIOS information from SMBIOS | `-t 0` selects the BIOS table | root | Vendor, version, and release date |
| `lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT` | Show partitions and filesystems | `-o` selects columns | User | A table including a vfat partition |
| `blkid` | Show filesystem labels and UUIDs | None | root for full detail | Lines with `LABEL`, `TYPE`, and `UUID` |
| `findmnt /boot/efi` | Show the ESP mount | None | User | The source device, filesystem, and options |
| `ls -R /boot/efi` | List files on the ESP | `-R` recurses | root | Directories such as `EFI/ubuntu` and files such as `shimx64.efi` |

A short script collects a read-only firmware report. Save it as `~/firmware-report.sh`.

```bash
#!/bin/bash
# Purpose: print a read-only summary of firmware and boot entries.
# Authorized lab use only, inside firmware-vm.
set -euo pipefail
if [ -d /sys/firmware/efi ]; then
  echo "Firmware interface: UEFI"
  echo "Firmware word size: $(cat /sys/firmware/efi/fw_platform_size)"
else
  echo "Firmware interface: Legacy BIOS"
fi
echo "EFI boot entries:"
sudo efibootmgr
echo "EFI System Partition mount:"
findmnt /boot/efi 2>/dev/null || echo "not mounted at /boot/efi"
```

Run it with `bash ~/firmware-report.sh`. It prints a baseline you can compare after the lab to prove nothing changed.

## Expected Output

Illustrative `efibootmgr` output:

```text
BootCurrent: 0001
Timeout: 2 seconds
BootOrder: 0001,0000
Boot0000  UiApp        Fv(...)....
Boot0001* Ubuntu       HD(1,GPT,...)/File(\EFI\ubuntu\shimx64.efi)
```

`BootCurrent` is the entry used for this boot. `BootOrder` lists the order the firmware tries. An asterisk after the number marks an active entry. Illustrative `/sys/firmware/efi/fw_platform_size`:

```text
64
```

Illustrative `lsblk` excerpt:

```text
NAME   SIZE FSTYPE MOUNTPOINT
sda     20G
sda1   512M vfat   /boot/efi
sda2    19G ext4   /
```

Illustrative `ls -R /boot/efi` excerpt:

```text
/boot/efi/EFI
/boot/efi/EFI/ubuntu
/boot/efi/EFI/ubuntu/shimx64.efi
/boot/efi/EFI/ubuntu/grubx64.efi
```

The `shimx64.efi` file is a signed first-stage loader used on Secure Boot systems. All identifiers and paths are illustrative; your VM will show its own values.

## Technical Explanation

Legacy BIOS firmware runs a small bootstrap routine that reads the first sector of the boot disk, called the Master Boot Record, and transfers control to it. The MBR holds a small bootloader and a partition table with limited capacity. BIOS has little awareness of the operating system and performs few checks on what it loads.

UEFI is a modern firmware interface. Instead of executing code from a fixed disk sector, it reads boot entries stored in non-volatile RAM. Each entry points to an EFI application on the EFI System Partition, a small FAT-formatted partition identified by a specific GUID. UEFI can also verify the signature of the application before running it, which is the basis of Secure Boot.

From Linux, `/sys/firmware/efi` exists only when the kernel was started through UEFI. The `efibootmgr` tool reads the boot entries from EFI variables exposed through that directory. The `BootOrder` variable tells the firmware which entries to try first. The presence of a FAT partition mounted at `/boot/efi` and files ending in `.efi` confirms the UEFI layout.

The boot path is a chain of trust. Firmware loads an EFI application, which loads a bootloader, which loads the kernel, which starts user space. Each stage trusts the previous one. If an attacker can change an NVRAM entry or replace a file on the ESP, they can insert their own code at the start of this chain. This is why boot security begins with firmware configuration.

## Security Analysis

Firmware is a high-value target because it runs before the operating system and its controls. An attacker with physical access can change firmware settings, and malware with administrative rights can sometimes modify EFI variables or files on the ESP. A bootkit that operates at this layer can survive a reinstall of the operating system because it lives outside the OS partitions.

This lab deliberately does not change boot entries. The defensive lesson is that the boot configuration is sensitive state. Record it with `efibootmgr` as part of a baseline and compare it during incident response. Unexpected entries, a changed boot order, or new files on the ESP are strong indicators of tampering. File integrity monitoring should include `/boot/efi`.

Prevention uses firmware passwords, Secure Boot, and physical access control. Secure Boot verifies signatures and is covered in [[Secure-Boot-Verification-Lab]]. Maintaining a known-good copy of the ESP helps recovery.

Limitations matter. Reading EFI variables from userspace requires privileges and correct kernel support. Some virtual machines emulate firmware incompletely, so behavior can differ from physical hardware. Always validate findings against the actual platform before drawing conclusions.

## Verification

- The firmware detection command reports UEFI because the VM was configured for UEFI.
- `/sys/firmware/efi/fw_platform_size` returns `64`.
- `lsblk` shows a small vfat partition mounted at `/boot/efi`.
- `efibootmgr` lists at least one `Boot####` entry pointing to an `.efi` file.
- The `efibootmgr` output is identical before and after the inspection steps.
- No files under `/boot/efi` were modified, confirmed by recording timestamps with `ls -l` at the start and end.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `/sys/firmware/efi` does not exist | The VM booted in legacy BIOS mode | Change the VM firmware setting to UEFI and reinstall |
| `efibootmgr` reports no entries | The kernel lacks EFI variable support or the VM emulates it partially | Check kernel configuration and try a different hypervisor firmware setting |
| `findmnt /boot/efi` prints nothing | ESP is not mounted | Mount the vfat partition read-only for inspection inside the VM |
| `dmidecode` shows permission errors | Command run as a normal user | Run it with `sudo` inside the VM |
| `ls -R /boot/efi` shows no `.efi` files | The ESP is empty or the wrong partition is mounted | Use `blkid` to find the partition labelled or typed as EFI |

## Cleanup

1. Confirm with `efibootmgr` that boot entries are unchanged from the baseline.
2. Delete the report script with `rm ~/firmware-report.sh`.
3. Power off `firmware-vm` from the guest or hypervisor.
4. Restore the `firmware-clean` snapshot if the environment will be reused.

## Review Questions

1. How does UEFI find the operating system to boot without reading the MBR?
2. Why does `/sys/firmware/efi` exist only in a UEFI boot?
3. What information does the `BootOrder` variable provide?
4. Why is a change to a file on the EFI System Partition a boot security concern?
5. Name two defensive controls that protect the early boot path.

## References

- [UEFI Specifications — UEFI Forum](https://uefi.org/specifications), current. Accessed 2026-11-25.
- [UEFI Forum: About UEFI — UEFI Forum](https://uefi.org/about), current. Accessed 2026-11-25.
- [efibootmgr(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/efibootmgr.8.html), current. Accessed 2026-11-25.
- [BIOS and Kernel Development guide — OSDev Wiki](https://wiki.osdev.org/BIOS), current. Accessed 2026-11-25.
- [EFI System Partition — Linux Kernel Organization](https://www.kernel.org/doc/html/latest/), current. Accessed 2026-11-25.
- [NIST SP 800-147 Rev. B, BIOS Protection Guidelines — NIST](https://doi.org/10.6028/NIST.SP.800-147B), 2018. Accessed 2026-11-25.
- [Ubuntu Server Documentation: UEFI — Canonical](https://documentation.ubuntu.com/server/), current. Accessed 2026-11-25.
