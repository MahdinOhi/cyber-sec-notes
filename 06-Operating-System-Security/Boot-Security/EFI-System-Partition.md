---
title: EFI System Partition
aliases:
  - ESP
  - EFI Partition
tags:
  - operating-system-security
  - boot-security
  - storage
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# EFI System Partition

The EFI System Partition (ESP) is a small partition on a GPT disk that stores bootloaders, boot managers, and other files UEFI firmware needs before an operating system starts.

> [!info]+ Key idea
>
> UEFI firmware reads the ESP as a normal file system. This makes booting more flexible than MBR but also creates a writable target: anyone who can change files in the ESP can change what firmware loads.

## 1. Fundamentals: What the ESP is

UEFI firmware needs to load a file before any operating system file system driver is available. The specification solves this by defining a simple file system firmware must understand. The ESP is a partition formatted with that file system, normally FAT32 (File Allocation Table 32, a simple widely supported format). Firmware can read the partition and execute EFI application files stored in it.

The ESP has a fixed partition type GUID of `C12A7328-F81F-11D2-BA4B-00A0C93EC93B`. Firmware identifies the ESP by this GUID, not by its name or mount point. The conventional layout places EFI applications under an `EFI` directory with a subdirectory per vendor or operating system. For example, a Linux distribution may use `EFI/ubuntu/`, while Windows uses `EFI/Microsoft/Boot/`. See [[GPT]] and [[UEFI]].

> [!note]+ Terminology
>
> An "EFI application" is a program in the EFI executable format that firmware can run. A "boot entry" in NVRAM points to a path inside the ESP. "FAT32" is the file system the UEFI specification requires firmware to support for the ESP.

### 1.1 Why a separate partition

A separate partition is used because firmware cannot read the diverse file systems that operating systems use. FAT32 is simple enough to implement in firmware and well understood. Keeping boot files separate also isolates them from operating system changes. A bootloader update writes to the ESP rather than to raw disk sectors, which is easier to manage and less error-prone than the MBR approach.

### 1.2 Typical contents

A typical ESP contains the following items.

- EFI bootloader applications such as `grubx64.efi`, `bootx64.efi`, or `bootmgfw.efi`.
- A fallback or default application named `bootx64.efi` in the `EFI/Boot` directory, which firmware tries when no boot entry matches.
- Signed kernel images or kernel stubs on some Linux distributions.
- Boot manager applications such as `systemd-boot`.
- Certificate or key files used by bootloaders, including machine owner key material on some systems.
- Fonts, themes, and configuration files used by boot menus.

The presence of multiple vendors in one ESP is normal on dual-boot machines. It also means the ESP is shared trust space: a compromise of one operating system may affect another if it can write to the ESP.

### 1.3 FAT32 and firmware support

The UEFI specification requires firmware to support FAT32 for the ESP, which is why the partition uses that file system even on systems whose operating systems use ext4, XFS, or NTFS. FAT32 has no access control list and no journaling. It stores basic file attributes such as read-only and hidden, which firmware largely ignores. Because FAT32 lacks permissions, access control comes from the operating system mount options and from physical security. This is a key reason the ESP is considered a sensitive area despite being ordinary storage.

### 1.4 Size and layout considerations

An ESP that is too small prevents installation of multiple bootloaders or kernel images. Common guidance suggests at least 300 MB, and larger sizes are safer for dual-boot and for distributions that store signed kernels there. The directory layout is conventions rather than strict rules, except for the fallback path. Firmware does not require a particular vendor directory name; boot entries carry the exact path. Knowing this helps when diagnosing a boot failure after a bootloader update changes a file name.

## 2. Technical internals: How firmware uses the ESP

The flowchart below shows ESP discovery with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Firmware reads GPT partition array"] --> B["Identify partition with ESP type GUID"]
    B --> C["Mount FAT32 file system using UEFI simple file protocol"]
    C --> D["Read BootOrder and Boot entries from NVRAM"]
    D --> E["Resolve device path to a file in the ESP"]
    E --> F{"Secure Boot enabled"}
    F -->|Yes| G["Verify signature of EFI application"]
    F -->|No| H["Load application without verification"]
    G --> I{"Signature trusted"}
    I -->|No| J["Reject application and report failure"]
    I -->|Yes| K["Execute application"]
    H --> K
    K --> L["Application loads the operating system kernel"]
```

Firmware reads the GUID Partition Table and identifies the ESP by its type GUID. It uses the UEFI simple file system protocol to read the FAT32 partition. It reads boot entries from NVRAM and resolves each device path to a file in the ESP. With Secure Boot enabled, the application's signature is checked against the signature database before execution. A rejected application causes a boot failure. After execution, the application loads the operating system kernel. See [[Boot-Managers]], [[Bootloaders]], and [[Signature-Verification]].

### 2.1 The fallback path

Most UEFI firmware tries a default path when no configured boot entry works. On x86-64 systems this is `EFI\Boot\bootx64.efi`. This path is important for removable media: a USB installer places its bootloader there so it boots on any UEFI machine. It also creates a risk, because an attacker who can write to that path on an internal disk can install a bootloader that firmware will try. Secure Boot blocks unsigned code at this point, which is why it matters for removable media as well as internal disks.

### 2.2 Mounting the ESP in Linux

Linux exposes the ESP as a mounted file system once the operating system starts. Common mount points are `/boot/efi` and `/boot`. The `findmnt` command shows the actual mount point. The `/etc/fstab` file controls mounting and typically uses the partition UUID. File permissions on the ESP matter for security: only privileged users should be able to write to it. Most distributions mount it with root-only write access.

### 2.3 Boot entry path resolution

A UEFI boot entry stores a device path that includes the disk, the partition, and the file. Firmware resolves this path when it starts. If the partition GUID changes, the path may no longer resolve, causing a boot failure. This can happen after restoring an image to a new disk. The `efibootmgr -v` command shows the full path so an administrator can see whether it points to the expected file. Rebuilding a boot entry with `efibootmgr -c` is a recovery step that must be done with care. See [[UEFI-Variables]].

### 2.4 The ESP on Windows

Windows creates an ESP during UEFI installation. It stores `EFI\Microsoft\Boot\bootmgfw.efi`, the Windows Boot Manager, along with the Boot Configuration Data file `\EFI\Microsoft\Boot\BCD`. The BCD describes Windows boot options. The `bcdedit` command edits this database. Windows also stores a copy of the boot manager at the fallback path. See [[Windows-Boot-Process]].

## 3. Security analysis: ESP threats

The ESP is writable storage that firmware trusts. The main threats are listed below.

- Bootloader replacement. An attacker with write access replaces a signed or unsigned EFI application with malicious code. With Secure Boot enabled, unsigned replacements are rejected, but signed vulnerable loaders remain a risk. See [[Bootloader-Tampering]].
- Fallback path abuse. Writing a malicious application to `EFI\Boot\bootx64.efi` creates a boot path that firmware may use when configured entries fail.
- Dual-boot cross infection. An attacker who compromises one operating system can write to the shared ESP and affect another.
- Firmware or driver storage. Some systems store firmware update capsules in the ESP. Tampering with these can interfere with updates.

> [!warning]+ Secure Boot changes the attack, not the target
>
> Secure Boot does not make the ESP unwritable. It makes unsigned code fail verification. An attacker with write access can still delete files, add unsigned files that fail to boot, or exploit a signed vulnerable bootloader. Protect write access as well as signatures.

Root cause: firmware must read boot files from a writable file system before operating system protections exist. Detection includes recording a baseline of ESP files and hashes, monitoring writes to the ESP, and verifying that boot entries point to expected files. Mitigation includes Secure Boot, root-only write permissions, physical security, revocation of vulnerable loaders through `dbx`, and encryption of the operating system volume so a replaced bootloader cannot read data without the key. See [[PK-KEK-db-dbx]] and [[BitLocker-Integration]].

### 3.1 Secure Boot and the ESP

Secure Boot verifies the signature of each EFI application stored in the ESP. Signatures are embedded in the PE file and checked against the `db` database. Revoked signatures in `dbx` are rejected. When a vulnerable bootloader is discovered, vendors issue a `dbx` update so firmware refuses to load it. This is why keeping revocation lists current is part of ESP security. See [[UEFI-Secure-Boot-Keys]].

### 3.2 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Bootloader replacement | Write access to ESP | Malicious code before OS | Secure Boot and permissions |
| Fallback path abuse | Write access to ESP | Attacker loader may run | Secure Boot and boot order lock |
| Cross-OS infection | Compromised dual-boot OS | Other OS boot affected | Separate disks and encryption |
| Key or certificate tampering | Write access plus privileges | Trust decisions changed | Authenticated UEFI variables |

### 3.3 Real-world pattern

A frequent incident involves a dual-boot machine where one operating system is compromised. The attacker writes a modified loader into the shared ESP. The other operating system still boots normally, but its files are exposed because the loader captured the encryption passphrase at the prompt. Investigators find an unexpected file with a recent timestamp in the ESP. The lesson is that a shared ESP creates shared fate: protecting one operating system is not enough when the boot partition is common. Separate physical disks or strict write control reduce this risk.

## 4. Practical implementation: Inspecting the ESP

The examples below are read-only and illustrative. Adjust paths to match the system.

### 4.1 Find and list the ESP

```bash
# Show the mount point of the EFI System Partition
findmnt /boot/efi

# List EFI applications with sizes and timestamps
sudo find /boot/efi/EFI -type f -name "*.efi" -printf "%p %s %TY-%Tm-%Td\n"
```

Purpose and options. `findmnt` reports the mount. `find` with `-name "*.efi"` selects EFI applications, and `-printf` prints path, size, and modification date. Root is used because ESP files may be restricted. Expected output is a mount line and a list such as `/boot/efi/EFI/ubuntu/grubx64.efi 1234560 2026-10-12`. Unexpected files or recent timestamps warrant investigation. A common error is a wrong mount point; use `findmnt -t vfat` to locate it.

### 4.2 Baseline the ESP with hashes

```bash
# Create a baseline list of EFI files and their hashes
sudo find /boot/efi/EFI -type f -name "*.efi" -exec sha256sum {} \; > ./esp-baseline.txt

# Display the saved baseline
cat ./esp-baseline.txt
```

Purpose and options. `find` locates files and `-exec sha256sum {} \;` computes a hash for each. The output is redirected to a baseline file. Compare later baselines with `diff`. This detects file changes but not a compromised signing key. Store the baseline offline. A common error is including non-EFI files, which changes the comparison set. See [[Firmware-Integrity-Monitoring]].

### 4.3 Windows ESP inspection

```powershell
# List EFI applications in the Windows ESP
Get-ChildItem -Path 'S:\EFI' -Recurse -Filter *.efi |
    Select-Object FullName, Length, LastWriteTime |
    Format-Table -AutoSize
```

Purpose and options. `Get-ChildItem` lists files recursively. `-Filter *.efi` limits to EFI applications. The drive letter of the ESP varies; identify it with `Get-Partition` and `Get-Volume` first. Reading normally needs no elevation. Expected output is a table of EFI files with sizes and dates. An unexpected file or timestamp is a review trigger. See [[Boot-Log-Analysis]].

> [!note]+ Safety
>
> Do not delete or replace ESP files on a host. A broken ESP can prevent the machine from booting. Use a virtual machine with a snapshot for hands-on work.

## 5. Advanced topics: ESP in enterprise and virtualization

Enterprises manage the ESP as part of standard builds. They record expected files, restrict write access, and monitor for changes. Some deployments put boot files on a separate encrypted volume with a small unencrypted stub, but UEFI normally requires a FAT ESP, so the bootloader itself remains visible. The security reliance is on signature verification rather than secrecy.

In virtual machines, the ESP is a file inside a virtual disk. A guest sees a normal ESP and can use Secure Boot if the hypervisor supports it. Some hypervisors store Secure Boot variables and keys in their own configuration. This makes snapshots of the virtual disk useful for testing boot changes safely.

Research topics include measured boot of ESP contents, remote verification of bootloader hashes, and automatic restoration of ESP files from signed packages. Each treats the ESP as part of the measured boot chain. See [[Measured-Boot]] and [[TPM-Measurements]].

### 5.1 Common misconceptions

A common misconception is that the ESP must be hidden or encrypted. It does not; firmware needs to read it in the clear before encryption keys are available. Another misconception is that Secure Boot prevents all ESP tampering. It prevents execution of unsigned code, not file modification. A third is that the ESP is the same as `/boot` on Linux. On some distributions they are the same partition; on others `/boot` is a separate ext4 partition and the ESP is only `/boot/efi`. Always confirm with `findmnt` before making assumptions.

### 5.2 Troubleshooting ESP problems

When boot fails after a bootloader update, inspect the ESP first. Confirm the expected EFI application exists at the path in the boot entry. Check that the partition still has the ESP type GUID and is mounted. Verify that the file is signed if Secure Boot is enabled, using a verification tool on a trusted system. Check free space, because a full ESP can prevent updates. Review recent timestamps for unexpected changes. Reinstall the bootloader from a recovery environment if files are missing. Never restore ESP files from an unverified source, because that can reintroduce a vulnerable loader. Record the original file list and hashes before making changes, then compare afterwards. In a virtual machine, take a snapshot first so every experiment can be reversed. This disciplined approach separates a real tampering incident from a failed update, which is the most common cause of ESP problems.

## Related notes

- [[GPT]] — the partition scheme that defines the ESP.
- [[UEFI]] — the firmware that reads it.
- [[Bootloaders]] and [[Boot-Managers]] — applications stored in the ESP.
- [[UEFI-Variables]] — boot entries that reference ESP files.
- [[UEFI-Secure-Boot-Keys]] — keys that verify ESP applications.
- [[Bootloader-Tampering]] — a threat to the ESP.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [Linux kernel documentation: EFI boot stub](https://www.kernel.org/doc/html/latest/admin-guide/efi-stub.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [systemd-boot documentation](https://www.freedesktop.org/software/systemd/man/latest/bootctl.html) — freedesktop.org. Accessed 2026-11-25.
- [findmnt manual](https://www.man7.org/linux/man-pages/man8/findmnt.8.html) — man7.org. Accessed 2026-11-25.
- [Microsoft Learn: bcdedit](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/bcdedit) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: UEFI and Secure Boot](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
