---
title: Master Boot Record
aliases:
  - MBR
tags:
  - operating-system-security
  - boot-security
  - storage
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Master Boot Record

The Master Boot Record (MBR) is the first 512-byte sector of a disk partitioned with the legacy MBR scheme. On BIOS-based systems it holds the code that firmware executes to begin booting, together with the disk's partition table.

> [!info]+ Key idea
>
> The MBR is executed by BIOS without any signature check. That makes it both a critical boot structure and a classic target for bootkits, which replace its code to gain control before the operating system loads.

## 1. Fundamentals: What the MBR is

A disk is divided into fixed-size blocks called sectors, traditionally 512 bytes. The first sector of an MBR-partitioned disk is special. It contains three things: a small piece of boot code, a table describing up to four primary partitions, and a two-byte boot signature. When a BIOS computer boots from that disk, firmware loads this sector into memory and executes the code at its start. The MBR therefore occupies the first link in the legacy boot chain.

The MBR format was introduced with early personal computers. It uses 32-bit fields to record partition starting positions and sizes in sectors. With 512-byte sectors, 32 bits can address about 2 terabytes. The table holds only four entries, which is why extended partitions and logical drives were invented as a workaround. These limits motivated the GUID Partition Table. See [[GPT]] and [[BIOS]].

> [!note]+ Terminology
>
> A "sector" is the smallest addressable unit on a traditional disk. An "active partition" is one marked bootable in the MBR partition table. The "volume boot record" is the first sector of a partition and contains the next stage of boot code.

### 1.1 The 512-byte layout

The table below shows the structure of a standard MBR sector.

| Offset range | Size | Contents |
|---|---|---|
| 0 to 445 | 446 bytes | Bootstrap code area |
| 446 to 461 | 16 bytes | First partition entry |
| 462 to 477 | 16 bytes | Second partition entry |
| 478 to 493 | 16 bytes | Third partition entry |
| 494 to 509 | 16 bytes | Fourth partition entry |
| 510 to 511 | 2 bytes | Boot signature `0x55 0xAA` |

The boot code area is small because the partition table and signature consume 66 bytes. That is why the MBR code only finds the active partition and loads its volume boot record. The volume boot record then loads the full bootloader. Each stage is called a stage in the boot chain. See [[Bootloaders]].

### 1.2 Each partition entry

A 16-byte partition entry contains a status byte (whether the partition is active), a 3-byte starting address in cylinder-head-sector form, a 1-byte partition type code, a 3-byte ending address, a 4-byte starting logical block address, and a 4-byte count of sectors. The logical block address is the field modern boot code uses. The older cylinder-head-sector fields exist for compatibility. The type code tells the operating system what file system or role the partition has, such as a Windows NTFS partition or a Linux swap area.

### 1.5 Extended partitions explained

Because the MBR table holds only four entries, disk designers created the extended partition. An extended partition is a primary partition whose contents point to another partition table stored elsewhere on the disk. That secondary table, called the extended boot record, can point to a logical drive and to another extended boot record. In this way many logical drives can be created. The scheme is a workaround and is less robust than GPT: a damaged link in the chain can make several logical drives disappear. Understanding it matters for legacy systems and for data recovery. See [[GPT]].

### 1.6 Why the boot signature matters

The `0x55 0xAA` signature is the only validity check BIOS performs on a boot sector. It confirms that the sector looks like bootable code, not that the code is correct or trusted. A sector of random data could accidentally contain the signature, which is why tools check for a plausible partition table too. An attacker who writes a tiny malicious loader can satisfy the signature check easily. This is exactly why the signature is a bootability marker and not a security control.

## 2. Technical internals: How the MBR boots a system

The flowchart below shows the BIOS-to-MBR handoff with node IDs and quoted labels.

```mermaid
flowchart TD
    A["BIOS finishes POST"] --> B["BIOS reads device list from configuration"]
    B --> C["BIOS loads first sector of device"]
    C --> D{"Last two bytes are 55 AA"}
    D -->|No| E["Try next boot device"]
    E --> C
    D -->|Yes| F["BIOS jumps to MBR boot code"]
    F --> G["MBR code finds active partition"]
    G --> H["MBR loads volume boot record of active partition"]
    H --> I["Volume boot record loads full bootloader"]
    I --> J["Bootloader loads operating system kernel"]
```

BIOS tries each configured device. It reads the first sector and checks the signature bytes. If they are absent, the sector is not considered bootable and BIOS moves on. When the signature is present, BIOS transfers control to the code at offset zero. The MBR code scans the four partition entries for one marked active. It then loads the volume boot record of that partition and jumps to it. The volume boot record contains enough code to find and load the second-stage bootloader. See [[BIOS]] and [[Boot-Managers]].

### 2.1 The protective MBR on GPT disks

A GUID Partition Table disk also has a first sector that looks like an MBR. This is the protective MBR. It contains a single partition entry of type `0xEE` that spans the whole disk and the same `0x55 0xAA` signature. Its purpose is to stop older tools from mistaking the GPT disk for unpartitioned space and overwriting it. On a UEFI system booting in native mode, firmware ignores the protective MBR and reads the GPT directly. A BIOS system cannot boot from a GPT disk unless a compatibility mechanism is present. See [[GPT]].

### 2.2 MBR code in practice

Real MBR boot code varies by installer. Windows writes code that locates the active partition and loads the Windows Boot Manager. Linux bootloaders such as GRUB can install their own first-stage code in the MBR. A generic MBR may simply print an error if no active partition is found. Because the code is position-specific and written in machine language, it is usually generated by installation tools rather than hand written.

### 2.3 Disk signatures and disk identifiers

The MBR may contain a disk signature at offsets 440 to 443. The Windows Boot Configuration Data uses this signature to identify which disk holds the boot partition. If the signature changes, Windows may fail to boot with a status such as `0xc000000e`. This is a common result of cloning a disk without updating identifiers. Understanding the signature helps diagnose boot failures during migration or recovery.

### 2.4 Boot code disassembly

Because MBR code is only 446 bytes, it is feasible to inspect it manually. Tools such as `objdump` can disassemble the bytes in 16-bit mode. A typical generic MBR loads the active partition's volume boot record at a fixed memory address and jumps to it. Recognising this pattern helps distinguish legitimate boot code from suspicious code. An attacker's loader often contains unusual instructions such as direct disk reads that hide a second stage. Disassembly requires care: interpreting machine code incorrectly can lead to false conclusions.

### 2.5 MBR on removable media

Removable USB drives used with legacy BIOS also carry an MBR. This is how a bootable USB installer works on a BIOS machine. The same mechanism lets an attacker create a malicious bootable USB. On a UEFI system in native mode, the USB instead relies on an EFI application in an ESP. Firmware can be set to boot only from internal storage, which reduces this risk. Where remote users need to boot from USB, physical controls and Secure Boot are important. See [[UEFI]] and [[Evil-Maid-Attack]].

## 3. Security analysis: MBR as an attack target

The MBR runs before any operating system defense. BIOS performs no signature verification, so any code in the boot sector executes with full privileges. This enables the following threats.

- MBR bootkit. Malware overwrites the bootstrap code. On the next boot it runs before the kernel, installs hooks, and hides files or processes. See [[Bootkits]].
- MBR ransomware. Some families overwrite the MBR and demand payment to restore it. The partition table may also be damaged, making recovery harder.
- Disk signature manipulation. Changing the disk signature can prevent boot or redirect a boot entry.
- Malicious active partition. An attacker can mark a different partition active so that attacker code loads instead of the real operating system.

> [!warning]+ Write access is the prerequisite
>
> Changing the MBR requires raw write access to the disk. On Linux this generally means root. On Windows it means administrator privileges or a bootable external environment. Limiting administrative rights and protecting physical access remove most of these attack paths.

Root cause: the MBR design predates security requirements and treats the boot signature as proof of bootability, not integrity. Detection includes comparing the boot code against a known-good backup, checking the active partition flag, and watching for raw disk writes from unexpected processes. Security tools that monitor master boot record writes can alert on tampering. Mitigation includes moving to UEFI with Secure Boot, keeping backups of the MBR, and using full disk encryption so a tampered bootloader cannot read protected data without the key. See [[BitLocker-Integration]] and [[Boot-Hardening]].

### 3.1 Detection with hashes

A practical detection method stores a cryptographic hash of the first 512 bytes and compares it after each update or suspected incident. If the code changes unexpectedly, investigate. This is a crude but useful check because legitimate MBR code changes rarely. It does not detect an attacker who restores the original code after compromising the system, so it should be combined with other signals. See [[Firmware-Integrity-Monitoring]].

### 3.2 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Bootkit in boot code | Raw disk write | Persistent pre-OS execution | Secure Boot and encryption |
| Ransomware overwrite | Raw disk write | Denial of service | Offline backup and encryption |
| Active flag change | Raw disk write | Wrong partition boots | Boot entry monitoring |
| Malicious USB boot | Physical access | Attacker code runs first | Boot order lock and physical security |

### 3.3 Real-world pattern

A common incident pattern begins with administrative malware that writes to the MBR. The machine appears to boot normally, but the attacker's code loads a modified kernel component that hides files and captures credentials. The user notices only slow performance or unexplained network traffic. Investigators find the anomaly by comparing the MBR to a known-good image from the same operating system version and by examining raw disk writes in telemetry. The lesson is that boot tampering is stealthy by design, so defenders need baselines rather than intuition.

## 4. Practical implementation: Inspecting the MBR safely

The commands below read disk structures. They are illustrative and must not be run with write options on a host. Replace `/dev/sda` with the correct device verified by `lsblk`.

### 4.1 Identify the partition table type

```bash
# List block devices and confirm disk names
lsblk

# Show partition table type for the first disk
sudo fdisk -l /dev/sda | head -20
```

Purpose and options. `lsblk` lists block devices and mount points, which prevents choosing the wrong disk. `fdisk -l` prints the partition table. A label of `DOS` means MBR; `GPT` means GUID Partition Table. Root is needed for raw device reads. Expected output includes disk size, label, and partition entries. A common error is `Permission denied` without root, or using a partition name such as `/dev/sda1` instead of the disk `/dev/sda`.

### 4.2 Back up and hash the MBR

```bash
# Read the first 512 bytes into a local file
sudo dd if=/dev/sda of=./mbr-backup.bin bs=512 count=1 status=none

# Compute a hash for later comparison
sha256sum ./mbr-backup.bin

# Show the final bytes to confirm the boot signature
xxd -s 510 -l 2 ./mbr-backup.bin
```

Purpose and options. `dd` performs a raw copy. `if` is the input, `of` the output, `bs=512` the block size, `count=1` one block, and `status=none` suppresses progress output. `sha256sum` produces a fingerprint. `xxd -s 510 -l 2` shows two bytes starting at offset 510, which should be `55 aa`. No write occurs, so the operation is safe. Store the backup and hash offline. A common error is reading the wrong device, which produces a useless baseline. See [[Boot-Log-Analysis]] for integrating findings into a review.

### 4.3 Windows partition style

```powershell
# Confirm whether the boot disk uses MBR
Get-Disk | Select-Object Number, PartitionStyle, Size |
    Format-Table -AutoSize

# Show boot-related BCD entries
bcdedit /enum all
```

Purpose and options. `Get-Disk` reports `PartitionStyle` as MBR or GPT. `bcdedit /enum all` lists Boot Configuration Data entries. Reading needs no elevation; editing needs an elevated prompt. Expected output includes a table of disks and a set of BCD sections. A common error is an empty BCD listing on non-Windows systems.

> [!note]+ Safety boundary
>
> Restoring an MBR from a backup is a recovery action that can make a machine unbootable if the backup is from another disk. Perform such work only in an authorised recovery or lab environment, and keep a verified image of the disk first.

## 5. Advanced topics: MBR in modern systems

MBR persists for compatibility. UEFI systems with the Compatibility Support Module use MBR disks for legacy operating systems. Removable media often still use MBR for maximum compatibility. Disk cloning tools understand MBR well. However, new installations should use GPT because it removes the size and partition-count limits and supports UEFI Secure Boot.

In virtualization, virtual disks can use MBR or GPT. A virtual machine with legacy BIOS firmware boots from an MBR disk, which makes it a safe place to study MBR behavior. Snapshots make it easy to revert changes. This is the recommended environment for any hands-on boot experiment.

Research topics include detection of MBR tampering through firmware measurement, automatic repair of boot sectors from signed templates, and analysis of bootkit persistence techniques. These efforts focus on the same weakness: code that runs before verification. See [[Firmware-Persistence]] and [[Measured-Boot]].

### 5.1 Limitations of MBR security

The MBR has no built-in security features. It cannot verify the code it loads, it cannot store keys, and its partition table has no redundancy. A single corrupted sector can prevent boot. Its small size prevents adding security logic. All protection must come from outside: firmware Secure Boot, TPM measurement, disk encryption, and operating system monitoring. Recognising these limits prevents overestimating what a legacy boot chain can provide.

### 5.2 Troubleshooting boot failures

When a machine with an MBR disk fails to boot, work in a safe order. Confirm that the firmware boot order points to the intended disk. Check the active flag on the expected partition. Verify the boot signature with a read-only copy of the sector. Compare the MBR code with a known-good copy from the same installer. If the disk signature changed, check the Windows boot configuration for a matching entry. Use a recovery environment to rebuild the boot code rather than restoring an arbitrary backup. Keep a verified disk image before any repair. All of this belongs in an authorised recovery or lab setting.

## Related notes

- [[BIOS]] — the firmware that reads the MBR.
- [[GPT]] — the modern replacement.
- [[Bootloaders]] — the stages the MBR starts.
- [[Bootkits]] — malware that targets the MBR.
- [[BIOS]] and [[UEFI]] — the two firmware paths.
- [[Boot-Hardening]] — defensive configuration.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [util-linux fdisk manual](https://www.man7.org/linux/man-pages/man8/fdisk.8.html) — man7.org. Accessed 2026-11-25.
- [coreutils dd manual](https://www.man7.org/linux/man-pages/man1/dd.1.html) — man7.org. Accessed 2026-11-25.
- [Microsoft Learn: bcdedit](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bcdedit) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: MBR and GPT disks](https://learn.microsoft.com/en-us/windows-server/storage/disk-management/overview-of-disk-management) — Microsoft. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
