---
title: BIOS Firmware
aliases:
  - Basic Input Output System
  - Legacy BIOS
tags:
  - operating-system-security
  - boot-security
  - firmware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# BIOS Firmware

The Basic Input Output System (BIOS) is the traditional firmware interface used by personal computers before UEFI became standard. It initializes hardware and starts the boot process by reading a small boot sector from a storage device.

> [!info]+ Key idea
>
> BIOS is old, simple, and lacks built-in signature verification. It boots code from the Master Boot Record with little checking, which is why modern systems replaced it with UEFI and Secure Boot.

## 1. Fundamentals: What BIOS is

BIOS is firmware stored in flash memory on the motherboard. The CPU executes it immediately after reset. BIOS has two roles. First, it performs hardware initialization and the Power On Self Test. Second, it provides a set of low-level services that software can call to interact with hardware, such as reading a disk sector or writing to the screen. These services are accessed through software interrupts, a mechanism where a program triggers a predefined handler in firmware.

The boot process in BIOS is simple. BIOS keeps an ordered list of boot devices in its configuration. It tries each device in turn. For a disk, it reads the first 512-byte sector, the Master Boot Record (MBR). If the sector ends with the signature bytes `0x55 0xAA`, BIOS considers it bootable and transfers control to the code at the start of the sector. That code is the first stage bootloader. It then loads a larger bootloader that loads the operating system kernel. See [[MBR]] and [[Bootloaders]].

> [!note]+ Terminology
>
> "Firmware" means software stored in hardware that is closely tied to a device. "Option ROM" is firmware stored on an expansion card, such as a network or storage controller, that BIOS can load during startup. "CMOS setup" refers to the configuration settings stored in non-volatile memory that BIOS reads at boot.

### 1.1 History and limitations

BIOS was introduced with the original IBM PC in 1981. Its design reflects the hardware of that era. It uses 16-bit real mode, addresses memory below 1 megabyte for many operations, and uses the Master Boot Record partition scheme with 32-bit fields. Those limits became serious as disks and memory grew. The MBR format cannot address disks larger than about 2 terabytes and supports only four primary partitions. BIOS disk services use cylinder-head-sector addressing, an older method that is slow and limited.

Because of these limits, the industry created UEFI. Most new systems use UEFI with a compatibility layer called the Compatibility Support Module (CSM) that emulates BIOS for legacy operating systems. Some people still call the firmware setup screen "BIOS" even on UEFI systems, which causes confusion. The correct term for modern firmware is UEFI. See [[UEFI]].

### 1.2 BIOS components

The table below lists the main BIOS components and their roles.

| Component | Role |
|---|---|
| Boot block | Small, often write-protected code that runs first and loads the rest |
| POST routine | Hardware checks described in [[POST]] |
| Interrupt services | Low-level routines for disk, keyboard, and video access |
| CMOS configuration | Boot order, date, time, and hardware settings |
| Option ROM loader | Loads firmware from expansion cards |
| Bootstrap loader | Reads the MBR and transfers control to it |

### 1.3 The Master Boot Record layout

The Master Boot Record is the structure BIOS loads. It occupies the first 512 bytes of a disk and has three parts. The bootstrap code area holds up to 446 bytes of executable code. The partition table holds four 16-byte entries describing primary partitions. The last two bytes are the boot signature `0x55 0xAA`. BIOS checks only the signature; it does not verify the code. The small code area is why the first stage loader is tiny and must chain to a second stage. An attacker who rewrites the bootstrap code gains control before the operating system. See [[MBR]].

### 1.4 The chain of boot stages

Legacy booting uses several stages because each stage can only be so large. BIOS loads the MBR code. That code finds an active partition and loads its volume boot record. The volume boot record loads a fuller bootloader such as GRUB or the Windows Boot Manager. The bootloader reads its configuration, presents a menu, and loads the kernel. Each stage trusts the previous one without verification. A compromise at any point propagates to every later stage. This is the problem that the chain of trust solves. See [[Chain-of-Trust]].

## 2. Technical internals: The BIOS boot path

The flowchart below shows the BIOS handoff with node IDs and quoted labels.

```mermaid
flowchart TD
    A["BIOS boot block runs"] --> B["POST checks hardware"]
    B --> C["Load configuration from CMOS"]
    C --> D["Scan boot device list"]
    D --> E{"Device has valid MBR signature"}
    E -->|No| F["Try next device in order"]
    F --> D
    E -->|Yes| G["Load MBR into memory"]
    G --> H["Execute first stage bootloader"]
    H --> I["Load second stage bootloader"]
    I --> J["Bootloader loads operating system kernel"]
```

BIOS begins with its boot block, a small piece of code stored at the reset vector. After POST, BIOS reads configuration from CMOS memory. It then walks its boot device list. For each device it reads the first sector and checks for the `0x55 0xAA` signature. If the signature is missing, it tries the next device. When it finds a valid MBR, it loads the sector into memory at a fixed address and jumps to the first instruction in it.

The MBR bootloader is tiny because a 512-byte sector leaves little room after the partition table and signature. It typically loads a second stage from a known disk location. The second stage has room for a file system driver and a menu. On Linux this is often GRUB. On Windows it is the Windows Boot Manager. The second stage loads the kernel. See [[MBR]], [[Boot-Managers]], and [[Bootloaders]].

### 2.1 Option ROM handling

During startup, BIOS scans expansion cards for option ROMs, small firmware images stored on the cards. It copies them into memory and executes their initialization code. A network card might provide a Preboot Execution Environment (PXE) ROM that supports network booting. A storage controller might provide a ROM with drivers. Option ROMs run with full privileges before the operating system. A malicious or vulnerable option ROM can compromise the boot. Secure Boot can be configured to verify option ROM signatures on some systems, but support varies. Physically removing unnecessary cards and keeping card firmware updated reduces this risk.

### 2.2 The BIOS Data Area

BIOS stores small values in a fixed region of low memory called the BIOS Data Area. It records information such as detected hardware, keyboard status, and disk parameters. Bootloaders and operating systems read these values during early startup. Because the area sits in ordinary memory with no protection, malicious early code can alter it. This is another reason the boot chain must be trusted from the start.

### 2.3 BIOS interrupts and services

BIOS exposes services through interrupts. An operating system or bootloader sets registers, triggers an interrupt, and receives results in registers. Common services include INT 13h for disk operations, INT 10h for video, and INT 16h for keyboard. These services run in 16-bit real mode. Once an operating system switches to protected or long mode, it cannot call BIOS services directly, so it uses its own drivers. This is why BIOS is only useful during early startup.

### 2.4 BIOS configuration and NVRAM

BIOS settings such as boot order and clock are stored in non-volatile memory. Historically this was CMOS memory powered by a small battery. Modern systems use flash or other non-volatile storage. An attacker with physical access can sometimes clear settings by removing the battery or using a jumper, which can disable passwords. Physical security is therefore a core BIOS defense. Firmware passwords and setup passwords provide limited protection but should not be relied on against a determined attacker with hardware access.

## 3. Security analysis: Weaknesses of BIOS

BIOS has no standard mechanism to verify the code it boots. It trusts the MBR signature as proof of bootability, not as proof of integrity. Any code in the MBR runs with full privileges. This enables several attacks.

- MBR overwrite. Malware writes its own code to the MBR. On the next boot, BIOS runs the malicious code before the operating system. This is a classic bootkit technique. See [[Bootkits]].
- Option ROM attack. Malicious firmware on an expansion card is loaded during startup and runs before the operating system.
- BIOS flashing. An attacker with sufficient privilege or physical access rewrites the BIOS chip with a malicious image. The infection survives disk replacement and operating system reinstallation. See [[Firmware-Persistence]].
- Cold boot and credential theft. Because BIOS starts before disk encryption prompts, a malicious BIOS can capture the passphrase when the user enters it. See [[Evil-Maid-Attack]].

> [!warning]+ Legacy BIOS is unsafe for new deployments
>
> New systems should use UEFI with Secure Boot enabled. Legacy BIOS and the Compatibility Support Module should be disabled unless a specific legacy operating system requires them. Every boot stage after BIOS runs without signature verification.

Root cause: BIOS was designed before security was a requirement. It assumes the machine owner and hardware are trustworthy. Detection relies on integrity monitoring of the MBR and firmware, plus behavior-based security tools that notice a bootloader change. Mitigation is to move to UEFI Secure Boot, keep firmware updated, enable firmware write protection, and use measured boot with a TPM. See [[Secure-Boot-Architecture]] and [[Measured-Boot]].

### 3.1 Attack prerequisites

Most BIOS attacks require either administrative privileges inside the operating system or physical access. Writing to the MBR from a running operating system needs raw disk access, which on Linux means root and on Windows means administrator. Flashing firmware usually needs a vendor utility and elevated privileges, though physical access with a programmer can bypass operating system controls. Understanding prerequisites helps defenders prioritise: physical security and limiting administrative rights remove many BIOS attack paths.

## 4. Practical implementation: Inspecting BIOS state

These read-only commands help determine whether a system is in legacy BIOS mode and show relevant disk structures. Output is illustrative and varies by machine.

### 4.1 Detect legacy boot mode on Linux

```bash
# Absence of this directory indicates legacy BIOS boot
if [ -d /sys/firmware/efi ]; then
  echo "UEFI firmware interface present"
else
  echo "Legacy BIOS firmware interface in use"
fi

# Show the partition table type of the boot disk
sudo fdisk -l /dev/sda | head -20
```

Purpose and options. The directory test checks for the kernel's UEFI interface. `fdisk -l` lists partition tables. `/dev/sda` is a representative first disk; on NVMe systems the device is `/dev/nvme0n1`. `head -20` limits output. Root is needed for `fdisk` raw device access. A "DOS" label means an MBR partition table; "GPT" means GUID Partition Table. Expected output includes a disk size, label type, and a partition list. A common error is "Permission denied" without root. See [[GPT]].

### 4.2 Check the MBR for anomalies

```bash
# Back up and inspect the first 512 bytes of the boot disk
sudo dd if=/dev/sda of=./mbr-backup.bin bs=512 count=1
sudo xxd -l 512 ./mbr-backup.bin | tail -5
```

Purpose and options. `dd` copies raw bytes. `if` is input file, `of` is output file, `bs=512` sets block size, and `count=1` reads one block. `xxd` displays bytes in hexadecimal; `-l 512` limits to the sector. The last lines should show `55 aa` as the final two bytes. This is a read-only inspection; writing to the disk would be destructive and must not be done on a host. Store the backup in a safe location. A common error is using the wrong device name, which can read the wrong disk. Verify with `lsblk` first. See [[Bootkits]] for defensive detection.

### 4.3 Windows boot mode and disk layout

```powershell
# Report firmware mode
$env:firmware_type

# Show disk partition style
Get-Disk | Select-Object Number, FriendlyName, PartitionStyle |
    Format-Table -AutoSize
```

Purpose and options. `$env:firmware_type` reports `UEFI` or `Legacy`. `Get-Disk` lists physical disks and the `PartitionStyle` column reports `MBR` or `GPT`. Reading needs no elevation for basic queries. Expected output is a small table. These values confirm the boot path and partition scheme.

> [!note]+ Safe scope
>
> These commands only read disk structures. Never write to the MBR or firmware of a host. Use a disposable virtual machine for any experiment that changes boot structures.

## 5. Advanced topics: BIOS in modern contexts

Legacy BIOS remains relevant in three cases. Older operating systems that predate UEFI support require it. Some embedded systems use simplified BIOS-like firmware. Virtual machines can emulate BIOS for compatibility with old guests. In all other cases UEFI is preferred.

The Compatibility Support Module creates risk. It allows a UEFI system to boot legacy MBR-based operating systems, but it also reintroduces the unauthenticated boot path. Disabling CSM is a standard hardening step. Secure Boot and CSM are mutually exclusive in most implementations.

BIOS firmware updates fix vulnerabilities but must be signed and verified. Many vendors now sign firmware updates and verify them before flashing. Some systems also support firmware write protection through hardware jumpers or UEFI variables. See [[Firmware-Security]].

Research topics include BIOS firmware fuzzing, measurement of BIOS configuration into the TPM, and protection of option ROMs through Secure Boot. Each addresses the core weakness: BIOS executes code without verifying it.

### 5.1 Migration to UEFI

Migrating a legacy BIOS installation to UEFI requires care. The disk must use GUID Partition Table rather than MBR, and a new EFI System Partition must be created. The bootloader must be reinstalled in EFI form. Most distributions provide a documented conversion process. Verification after migration includes checking that `/sys/firmware/efi` exists, that `efibootmgr` shows a valid entry, and that Secure Boot can be enabled. A failed conversion can leave a machine unbootable, so take a backup and use a recovery medium. Perform the work in a lab or with a tested rollback plan.

### 5.2 Why legacy persists

Legacy BIOS persists because of old hardware, old operating systems, and habits. Some industrial systems run operating systems that never supported UEFI. Some administrators distrust UEFI after early implementation problems. Both reasons have weakened as UEFI matured. The security argument now favours UEFI strongly, because signature verification and measured boot are standard there. Keeping a legacy path enabled solely for convenience creates an avoidable boot chain with no verification.

## Related notes

- [[Computer-Startup-Process]] — the full boot sequence.
- [[UEFI]] — the modern replacement.
- [[MBR]] — the boot sector BIOS loads.
- [[POST]] — the first BIOS task.
- [[Bootkits]] and [[Firmware-Persistence]] — BIOS threats.
- [[Secure-Boot-Architecture]] — the verification model BIOS lacks.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [Linux kernel documentation: EFI boot](https://www.kernel.org/doc/html/latest/admin-guide/efi.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [util-linux fdisk manual](https://www.man7.org/linux/man-pages/man8/fdisk.8.html) — man7.org. Accessed 2026-11-25.
- [Microsoft Learn: BIOS and UEFI overview](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/uefi) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Get-Disk](https://learn.microsoft.com/en-us/powershell/module/storage/get-disk) — Microsoft. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
