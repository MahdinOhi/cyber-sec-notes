---
title: GUID Partition Table
aliases:
  - GPT
tags:
  - operating-system-security
  - boot-security
  - storage
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# GUID Partition Table

The GUID Partition Table (GPT) is the modern disk partitioning scheme used by UEFI systems. It replaces the Master Boot Record scheme and removes its size and partition-count limits while adding redundancy and globally unique identifiers.

> [!info]+ Key idea
>
> GPT stores partition information in duplicated tables across the disk and assigns each partition a type GUID. UEFI reads GPT directly to find the EFI System Partition and start the boot chain.

## 1. Fundamentals: What GPT is

A partition table describes how a disk is divided into regions. GPT stores this information in a structured way. Each partition has a name, a type GUID (a 128-bit globally unique identifier), a unique partition GUID, and a starting and ending logical block address. A GUID is a number so large that collisions between partitions on different disks are effectively impossible. The type GUID states the role of the partition, such as an EFI System Partition or a Linux file system.

GPT was defined as part of the UEFI specification to overcome MBR limits. MBR uses 32-bit addresses and supports four primary partitions. GPT uses 64-bit addresses and supports up to 128 partitions by default in common implementations. It stores the table twice, once near the start of the disk and once at the end, with a checksum for each copy. If one copy is damaged, firmware can use the other. See [[MBR]] and [[UEFI]].

> [!note]+ Terminology
>
> A "logical block address" is the number of a sector counted from the start of the disk. A "checksum" is a short value computed from data to detect corruption. "Protective MBR" is a legacy-looking first sector on a GPT disk that prevents older tools from overwriting it.

### 1.1 GPT structure

The disk layout is ordered as follows.

- The protective MBR occupies logical block 0.
- The primary GPT header occupies logical block 1.
- The primary partition array follows, typically occupying the next 32 sectors.
- User partitions occupy the middle of the disk.
- The secondary partition array and secondary GPT header occupy the final sectors.

The header contains the disk GUID, the location of the partition array, the number of entries, and a checksum. Firmware reads the primary header first and falls back to the secondary if the checksum fails. This redundancy is a reliability feature, not a security feature; an attacker with write access can corrupt both copies.

### 1.2 Common partition type GUIDs

The table below lists representative type GUIDs. These values are defined in the UEFI specification.

| Partition role | Type GUID |
|---|---|
| EFI System Partition | `C12A7328-F81F-11D2-BA4B-00A0C93EC93B` |
| Microsoft reserved | `E3C9E316-0B5C-4DB8-817D-F92DF00215AE` |
| Microsoft basic data | `EBD0A0A2-B9E5-4433-87C0-68B6B72699C7` |
| Linux filesystem | `0FC63DAF-8483-4772-8E79-3D69D8477DE4` |
| Linux swap | `0657FD6D-A4AB-43C4-84E5-0933C84B4F4F` |
| Linux root on x86-64 | `4F68BCE3-E8CD-4DB1-96E7-FBCAF984B709` |

These identifiers let firmware and operating systems recognise a partition's role without relying on a small type byte. See [[EFI-System-Partition]].

### 1.3 Disk GUID and partition GUID

GPT stores two kinds of globally unique identifiers. The disk GUID identifies the whole disk and appears in the GPT header. Each partition entry has its own unique partition GUID. This allows software to refer to a specific partition reliably even if device names change. Linux exposes partitions by their GUID through `/dev/disk/by-partuuid/`, and the `/etc/fstab` file can use `PARTUUID` for stable mounting. Windows uses GUIDs in the boot configuration to locate boot partitions. Understanding these identifiers helps diagnose boot failures after disks are moved between machines.

### 1.4 Why GPT was designed this way

GPT was created as part of the UEFI effort to remove MBR limitations. Its designers added 64-bit addresses, many partition entries, redundant headers, and checksums. The redundancy addresses accidental damage, not malicious tampering. The checksums detect corruption, not forgery, because an attacker can recompute them. Recognising this distinction is important: GPT improves reliability but adds no authentication. Security comes from higher layers such as Secure Boot and measured boot. See [[Secure-Boot-Architecture]].

## 2. Technical internals: How UEFI uses GPT

The flowchart below shows GPT discovery during boot with node IDs and quoted labels.

```mermaid
flowchart TD
    A["UEFI firmware finishes hardware setup"] --> B["Read protective MBR at block 0"]
    B --> C["Read primary GPT header at block 1"]
    C --> D{"Header checksum valid"}
    D -->|No| E["Read secondary GPT header at end of disk"]
    D -->|Yes| F["Read partition array"]
    E --> F
    F --> G["Find partition with EFI System type GUID"]
    G --> H["Use file system protocol to read EFI applications"]
    H --> I["Select boot entry from NVRAM"]
    I --> J["Verify and execute EFI application"]
```

Firmware reads the protective MBR first for compatibility, then the primary GPT header. It validates the checksum. If the header is damaged, it reads the copy at the end of the disk. It then reads the partition array and searches for the partition whose type GUID matches the EFI System Partition. Using UEFI's file system protocol, it reads files from that partition. Firmware combines this with the boot entries stored in NVRAM to locate the correct EFI application. If Secure Boot is enabled, the application's signature is verified before execution. See [[Signature-Verification]] and [[UEFI-Variables]].

### 2.1 Partition alignment

GPT partitions are usually aligned to 1 MiB boundaries. Alignment matters because storage devices read and write in larger internal units. Misaligned partitions cause extra read-modify-write operations and reduce performance. Alignment is a performance concern rather than a security one, but it is part of correct deployment. Installation tools handle alignment automatically.

### 2.2 Redundancy and recovery

The duplicated GPT tables allow recovery from a damaged primary header. A tool can rebuild the primary table from the secondary copy. This is a destructive operation if done incorrectly, so always back up the full disk before repair. In a lab, deliberately corrupting the primary header and restoring it is a useful exercise. On a host, never experiment with partition tables.

### 2.3 GPT and Secure Boot

GPT itself does not verify anything. It describes where partitions are. Secure Boot operates at a different layer by verifying EFI applications. However, GPT matters for security because it holds the EFI System Partition where the bootloader lives. If an attacker can modify files in that partition, they can replace the bootloader. Protecting the ESP through file permissions and restricting physical access is part of boot hardening. See [[Boot-Hardening]] and [[EFI-System-Partition]].

### 2.4 Verifying the secondary header

The secondary GPT header and partition array live at the end of the disk. Firmware uses them when the primary copy fails a checksum. Tools such as `gdisk` report whether both copies agree. A mismatch can indicate accidental corruption or deliberate tampering. In a lab, make a full disk image and then practice rebuilding the primary header from the secondary copy. On a host, never modify partition headers. Record the disk GUID and partition GUIDs as part of a baseline so changes can be detected later.

### 2.5 SMART and disk health

GPT sits on top of the physical disk, whose health affects boot reliability. Self-Monitoring Analysis and Reporting Technology (SMART) reports disk health indicators such as reallocated sectors. A failing disk can corrupt a GPT header and cause a boot failure that looks like tampering. Checking SMART data through `smartctl` or a vendor tool is part of distinguishing hardware failure from attack. This is a diagnostic step, not a security control, but it prevents misdiagnosis.

## 3. Security analysis: GPT threats

GPT is more robust than MBR, but it has security-relevant weaknesses.

- Table corruption. An attacker with raw disk access can corrupt both GPT copies and prevent boot. This is a denial of service rather than code execution.
- EFI System Partition tampering. The bootloader in the ESP can be replaced if the attacker has write access. Secure Boot blocks unsigned replacements, but a signed malicious loader or a platform with weak keys remains a risk.
- Boot entry manipulation. An attacker who can write UEFI variables can point a boot entry at a different EFI application. See [[UEFI-Variables]].
- Cross-disk GUID confusion. Cloning disks without changing GUIDs can create ambiguity in multi-disk systems. This is mostly a reliability and recovery issue.

> [!warning]+ Redundancy is not integrity
>
> Duplicated GPT tables survive accidental damage, not deliberate tampering. An attacker who can write to the disk can modify both copies. Integrity comes from Secure Boot and TPM measurement, not from GPT structure.

Detection includes checking partition tables against a recorded baseline, verifying that the ESP contains only expected files, and monitoring writes to raw disk devices. Mitigation includes UEFI Secure Boot, disk encryption, physical security, and restricting who can mount or write to the EFI System Partition. See [[Bootkits]] and [[Firmware-Persistence]].

### 3.1 Why GPT complicates bootkits

Secure Boot raises the cost of a GPT-based bootkit. An attacker cannot simply replace the bootloader with unsigned code because firmware rejects it. This pushes attackers toward other targets: vulnerable signed loaders, firmware, or runtime components. The shift is a security improvement because it moves attacks from an unauthenticated area to areas with verification and monitoring. See [[Bootloader-Tampering]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| GPT table corruption | Raw disk write | Denial of service | Offline backup and disk health checks |
| ESP file replacement | Write access to ESP | Malicious bootloader | Secure Boot and permissions |
| Boot entry redirection | UEFI variable write | Wrong application boots | Authenticated variables |
| Disk GUID confusion | Disk cloning | Ambiguous boot targets | Regenerate GUIDs after cloning |

### 3.2 Real-world pattern

A typical failure after disk cloning is a machine that boots the wrong operating system or fails with a missing boot device. The cause is often duplicate disk or partition GUIDs that make firmware and the operating system ambiguous about which partition to use. The fix is to regenerate the duplicate identifiers and update boot entries. This illustrates that GPT identifiers, while not a security mechanism, matter for correct and predictable boot behavior, which is a prerequisite for security.

## 4. Practical implementation: Inspecting GPT

The commands below are read-only and illustrative. Verify device names with `lsblk` before use.

### 4.1 Show partition table details

```bash
# Confirm device names
lsblk

# Print GPT table for a disk using fdisk
sudo fdisk -l /dev/sda

# Print detailed GUID information with gdisk if installed
sudo gdisk -l /dev/sda
```

Purpose and options. `fdisk -l` shows a human-readable table including the GPT label. `gdisk -l` prints partition GUIDs and type codes, which fdisk does not show in full. Root is needed for raw reads. Expected output includes a disk identifier, sector size, a list of partitions with start and end sectors, and type names. A common error is "Permission denied" without root or using an NVMe device name incorrectly.

### 4.2 Locate the EFI System Partition

```bash
# Show mounted EFI System Partition and its UUID
findmnt /boot/efi

# List EFI applications present in the partition
sudo find /boot/efi/EFI -maxdepth 2 -type f -name "*.efi"
```

Purpose and options. `findmnt /boot/efi` reports the mount point and file system type. `find` lists EFI application files. Root is used because ESP files may not be readable by ordinary users. Expected output is a FAT32 mount and a list such as ` EFI/ubuntu/grubx64.efi` or `EFI/Microsoft/Boot/bootmgfw.efi`. An empty result means the ESP is not mounted or uses a different path. See [[EFI-System-Partition]].

### 4.3 Windows GPT view

```powershell
# Show disk and partition style
Get-Disk | Select-Object Number, PartitionStyle | Format-Table -AutoSize

# List GPT partitions with their types
Get-Partition | Select-Object DiskNumber, PartitionNumber, Type, Size |
    Format-Table -AutoSize
```

Purpose and options. `Get-Disk` reports MBR or GPT. `Get-Partition` lists partitions and their types. Reading needs no elevation for basic queries. Expected output is a table of partitions. These commands confirm whether the boot disk uses GPT and show the EFI partition.

> [!note]+ Safety
>
> Never create, delete, or resize partitions on a host. Use a virtual machine with a snapshot for any experiment that changes a partition table.

## 5. Advanced topics: GPT beyond the basic disk

GPT is used on large enterprise disks and on disks with advanced formats such as 4 KiB native sectors. The specification defines a protective MBR so that tools unaware of GPT do not destroy data. Some systems use a hybrid MBR that exposes both GPT and MBR entries so a machine can dual boot legacy and UEFI operating systems. Hybrid MBR is fragile and discouraged because the two tables can disagree.

In virtualized environments, GPT is the default for UEFI guests. A hypervisor presents a virtual disk whose GPT the guest manages. Snapshots make partition experiments safe. Cloud images commonly use GPT with an EFI System Partition, which allows Secure Boot in the guest.

Research topics include automatic GPT integrity checking, secure boot entry management, and recovery of GPT from backup headers. These efforts treat the partition table as part of the boot trust surface rather than mere storage metadata.

### 5.1 Deployment guidance

New installations should use GPT and UEFI together. Disable the Compatibility Support Module unless a legacy operating system is required. Verify that the EFI System Partition has enough free space, commonly around 300 MB or more, for multiple bootloaders. Keep the ESP on the same physical disk as the operating system to avoid boot failures if a disk is removed. Record the expected partition GUIDs and the list of EFI applications as part of a build baseline. These steps reduce both failure and tampering risk. See [[Boot-Hardening]].

### 5.2 Troubleshooting GPT issues

When a GPT disk fails to boot, check the firmware mode first. A BIOS-mode firmware cannot boot a GPT disk in the normal way, so a machine set to legacy mode will not find the operating system. Next check that the ESP type GUID is present and that the partition has not been accidentally formatted with another file system. Inspect both GPT copies with `gdisk` and confirm they agree. Verify that the boot entry in NVRAM points to a file that exists in the ESP. If Secure Boot is enabled, confirm the EFI application is signed by a trusted key. Record each finding before changing anything. Work from a recovery environment or a lab image, never by experimenting on a production disk.

## Related notes

- [[MBR]] — the legacy scheme GPT replaces.
- [[UEFI]] — the firmware that reads GPT.
- [[EFI-System-Partition]] — the partition GPT marks for boot.
- [[UEFI-Variables]] — boot entries that reference GPT partitions.
- [[Bootkits]] — threats to boot structures.
- [[Boot-Hardening]] — defensive configuration.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [GPT fdisk documentation](https://www.rodsbooks.com/gdisk/) — Roderick W. Smith. Accessed 2026-11-25.
- [util-linux fdisk manual](https://www.man7.org/linux/man-pages/man8/fdisk.8.html) — man7.org. Accessed 2026-11-25.
- [Linux kernel documentation: EFI boot](https://www.kernel.org/doc/html/latest/admin-guide/efi.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Get-Partition](https://learn.microsoft.com/en-us/powershell/module/storage/get-partition) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Disk management overview](https://learn.microsoft.com/en-us/windows-server/storage/disk-management/overview-of-disk-management) — Microsoft. Accessed 2026-11-25.
