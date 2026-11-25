---
title: Unified Extensible Firmware Interface
aliases:
  - UEFI
  - EFI
tags:
  - operating-system-security
  - boot-security
  - firmware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Unified Extensible Firmware Interface

The Unified Extensible Firmware Interface (UEFI) is the modern firmware interface between a computer's hardware and its operating system. It replaced legacy BIOS and provides the foundation for Secure Boot, the GUID Partition Table, and UEFI boot variables.

> [!info]+ Key idea
>
> UEFI is a small pre-boot operating environment. It can verify signatures before running code, store boot entries in non-volatile memory, and hand control to an EFI application rather than a 512-byte boot sector.

## 1. Fundamentals: What UEFI is

UEFI defines a standard interface that firmware provides to bootloaders and operating systems. Unlike BIOS, which exposes simple 16-bit interrupt services, UEFI provides a richer set of interfaces called protocols and services. A protocol is a named collection of functions that a driver publishes, such as a simple file system protocol for reading files. Services are grouped into boot services, available before the operating system takes control, and runtime services, which remain available after startup.

UEFI stores boot configuration in non-volatile random access memory (NVRAM) as variables. A boot entry names a device and a path to an EFI application, a file with the `.efi` extension that firmware can execute. The most common EFI application is the operating system bootloader or the operating system loader itself. Firmware reads the boot order and starts the first valid entry. See [[EFI-System-Partition]] and [[UEFI-Variables]].

The design supports security. UEFI can check a digital signature on an EFI application before executing it. That is the basis of Secure Boot. It can also record measurements in a Trusted Platform Module for measured boot. See [[Secure-Boot-Architecture]] and [[Measured-Boot]].

> [!note]+ Terminology
>
> "EFI application" is a program in the EFI executable format. "Boot services" are firmware interfaces available only before the operating system calls `ExitBootServices`. "Runtime services" such as variable access remain after startup. "Compatibility Support Module" (CSM) is a UEFI feature that emulates legacy BIOS.

### 1.1 History of UEFI

UEFI began as the Extensible Firmware Interface (EFI) developed by Intel for Itanium systems in the 1990s. It was later adopted by the UEFI Forum, an industry group, and published as a open specification. Version 2 of the specification became widely used. UEFI 2.10 is a recent version as of 2026. Most computers sold since the mid-2010s ship with UEFI firmware, often configured to boot in UEFI mode with Secure Boot enabled. Windows 8 and later require UEFI for some features, and most Linux distributions support it fully.

### 1.2 UEFI compared with BIOS

The table below highlights the differences that matter for security.

| Feature | Legacy BIOS | UEFI |
|---|---|---|
| Boot code source | First 512-byte MBR sector | EFI application file in a file system |
| Partition table | MBR, limited to about 2 TB | GPT, supports very large disks |
| Architecture | 16-bit real mode services | 32-bit or 64-bit protocol interfaces |
| Configuration storage | CMOS memory | NVRAM variables |
| Signature verification | Not standard | Secure Boot supported |
| Boot menu | Device order only | Named boot entries with paths |
| Drivers | Option ROMs in real mode | UEFI drivers using protocols |

### 1.3 The EFI executable format

EFI applications use a format based on the Portable Executable (PE) format used by Windows. The specification defines a specific machine type and subsystem for EFI applications. Because of this, a tool built for Windows will not run as an EFI application, and vice versa. The format includes sections for code, data, and a checksum. Firmware validates parts of the structure before execution. Secure Boot adds a cryptographic signature stored in a table inside the file. Utilities such as `sbverify` can read that table and check the signature offline. See [[Signature-Verification]].

### 1.4 UEFI boot services and runtime services

Boot services are available only before the operating system calls `ExitBootServices`. They include memory allocation, protocol handling, and device access. Bootloaders use them to read files and display menus. Once the operating kernel calls `ExitBootServices`, these services disappear and the operating system owns all hardware. Runtime services remain available after startup. The most important runtime service for security is variable access, because it allows the operating system to read and modify boot configuration and Secure Boot keys. This is why protecting UEFI variables matters during normal operation, not only at boot. See [[UEFI-Variables]].

## 2. Technical internals: UEFI architecture and flow

The flowchart below shows the UEFI startup flow with node IDs and quoted labels.

```mermaid
flowchart TD
    A["UEFI firmware starts after reset"] --> B["Run POST and initialize hardware"]
    B --> C["Load UEFI drivers from firmware and devices"]
    C --> D["Read boot entries from NVRAM variables"]
    D --> E["Mount EFI System Partition"]
    E --> F{"Secure Boot enabled"}
    F -->|Yes| G["Verify signature of EFI application"]
    F -->|No| H["Load EFI application without verification"]
    G --> I{"Signature valid"}
    I -->|No| J["Boot failure and error"]
    I -->|Yes| K["Execute EFI application"]
    H --> K
    K --> L["EFI application loads operating system kernel"]
```

UEFI starts with hardware initialization and POST, similar to BIOS. It then loads UEFI drivers. These are modular pieces of firmware that follow the UEFI driver model and publish protocols. Firmware reads boot entries from NVRAM. Each entry identifies a device and a path to an EFI application. UEFI uses the file system protocol to read the file from the EFI System Partition.

If Secure Boot is enabled, UEFI checks the signature of the EFI application against keys stored in NVRAM. A valid signature allows execution. An invalid signature causes a boot failure and an error message. If Secure Boot is disabled, the application runs without verification. After the EFI application starts, it loads the operating system kernel and eventually calls `ExitBootServices`, which ends firmware control. See [[Signature-Verification]] and [[UEFI-Secure-Boot-Keys]].

### 2.1 UEFI variables

UEFI variables are named data items stored in NVRAM. Important variables include the following.

- `Boot####` entries define individual boot options, where `####` is a hexadecimal number.
- `BootOrder` defines the sequence in which entries are tried.
- `BootNext` selects a one-time boot entry for the next startup.
- `SecureBoot` indicates whether Secure Boot is active on this system.
- `PK`, `KEK`, `db`, and `dbx` hold Secure Boot keys and revocations.

Variables can be read and written through UEFI runtime services. On Linux, the kernel exposes them under `/sys/firmware/efi/efivars` when efivarfs is mounted. On Windows, PowerShell cmdlets such as `Get-SecureBootUEFI` read Secure Boot variables. See [[UEFI-Variables]] and [[PK-KEK-db-dbx]].

### 2.2 The EFI System Partition

The EFI System Partition (ESP) is a small FAT32 or FAT16 partition that holds EFI applications and related files. Firmware knows how to read this file system, so the bootloader can be stored as an ordinary file rather than raw sectors. On Linux the ESP is usually mounted at `/boot/efi`. On Windows it holds the Windows Boot Manager and supporting files. See [[EFI-System-Partition]].

### 2.3 GUID Partition Table

UEFI normally uses the GUID Partition Table (GPT), a modern partition scheme that stores partition entries in a table with redundancy and supports disks larger than 2 terabytes. Each partition has a globally unique identifier and a type code. The ESP has the type `C12A7328-F81F-11D2-BA4B-00A0C93EC93B`. GPT also includes a protective MBR for compatibility with tools that do not understand GPT. See [[GPT]].

### 2.4 The boot manager

Firmware acts as a boot manager. It presents a list of boot entries and selects one according to `BootOrder`. Each entry contains a device path that describes where the EFI application lives. A device path can include the disk, partition, and file name. This is more expressive than a BIOS device order because it points to a specific file. The `BootNext` variable overrides the order for a single boot, which operating systems use for updates and one-time selections. An attacker who can write `BootNext` can redirect the next boot. See [[Boot-Managers]].

### 2.5 Secure Boot variables in practice

Secure Boot uses four key variables. `PK` is the Platform Key that establishes ownership. `KEK` holds Key Exchange Keys that can update the signature databases. `db` holds allowed signatures or certificates. `dbx` holds revoked signatures. Firmware checks a boot application's signature against `db` and refuses it if the signature appears in `dbx`. The variables are authenticated, meaning writes require a valid signature with the appropriate key. This prevents an ordinary privileged attacker from disabling Secure Boot by editing variables. See [[PK-KEK-db-dbx]].

## 3. Security analysis: UEFI threats and defenses

UEFI improves security but is not immune to attacks. The main threats are listed below.

- Firmware vulnerability. UEFI implementations are complex software and contain bugs. A flaw in a UEFI driver can be exploited before the operating system loads.
- Weak Secure Boot configuration. If Secure Boot keys are missing, set to setup mode, or if the firmware allows unsigned applications, the verification is ineffective.
- Boot variable tampering. An attacker with sufficient privilege can change `BootOrder` or `BootNext` to start attacker-controlled code. On Linux, root can write efivars; on Windows, administrator rights are required.
- Firmware infection. Malicious code written to firmware flash runs before Secure Boot policy is loaded. See [[Firmware-Persistence]].
- Runtime variable attacks. Because some variables remain accessible after startup, a privileged attacker may modify Secure Boot configuration without rebooting. See [[Firmware-Security]].

> [!warning]+ Secure Boot depends on correct key configuration
>
> Enabling Secure Boot is not enough. The platform must be in user mode with valid keys, the setup password should protect changes, and revocation lists must be current. A platform in setup mode accepts any key and provides no protection.

Root causes include the large trusted code base in firmware, the persistence of NVRAM variables, and the fact that firmware runs before operating system defenses. Mitigation includes applying firmware updates, enabling Secure Boot with strong keys, protecting firmware setup with a password, using measured boot with a TPM, and monitoring boot variables for changes. See [[Boot-Hardening]] and [[Firmware-Integrity-Monitoring]].

### 3.1 UEFI and operating system loaders

Linux distributions sign their bootloaders and kernels with keys enrolled in the `db` variable, or they use a shim (a small signed bootloader) that then trust a machine owner key (MOK). Microsoft signs the Windows Boot Manager and kernel. These arrangements let Secure Boot coexist with multiple operating systems. See [[Linux-Secure-Boot]] and [[Windows-Secure-Boot]].

## 4. Practical implementation: Inspecting UEFI

The commands below are read-only. Output is illustrative and varies by firmware and distribution.

### 4.1 Confirm UEFI mode and boot entries

```bash
# Confirm UEFI firmware interface
test -d /sys/firmware/efi && echo "UEFI mode" || echo "Legacy mode"

# List UEFI boot entries and show full paths
efibootmgr -v
```

Purpose and options. The directory test is the standard detection method. `efibootmgr` lists and manages boot entries. `-v` prints full device paths and GUIDs. Listing needs no privilege; modifying entries needs root. Expected output includes `BootCurrent`, `BootOrder`, and `Boot####` lines with paths such as `HD(1,GPT,...)/File(\EFI\...\grubx64.efi)`. A common error is an empty list on systems where efivars are not available. See [[Bootloaders]].

### 4.2 Check Secure Boot state

```bash
# Report Secure Boot status through the kernel interface
mokutil --sb-state
```

Purpose and options. `mokutil` manages machine owner keys, but `--sb-state` simply reports whether Secure Boot is enabled. It reads the `SecureBoot` UEFI variable and needs no root. Expected output is `SecureBoot enabled` or `SecureBoot disabled`. This command works on Linux distributions that include `mokutil`, mainly those using shim. On systems without it, read `/sys/firmware/efi/efivars/SecureBoot-8be4df61-93ca-11d2-aa0d-00e098032b8c`. See [[Linux-Secure-Boot]].

### 4.3 Windows Secure Boot variables

```powershell
# Read the SecureBoot variable from UEFI
Get-SecureBootUEFI -Name SecureBoot

# List installed Secure Boot keys from the db variable
Get-SecureBootUEFI -Name db | Format-List
```

Purpose and options. `Get-SecureBootUEFI` reads UEFI variables through Windows. `-Name` selects the variable. Valid names include `SecureBoot`, `PK`, `KEK`, `db`, and `dbx`. The cmdlet requires UEFI firmware and Windows 8 or later. Reading usually needs no elevation, though some systems restrict variable access. Expected output for `SecureBoot` includes a name, a GUID, and a byte array whose first byte is 1 when enabled. A common error is an "object not found" message when the variable does not exist or the system is in legacy mode. See [[Windows-Secure-Boot]].

## 5. Advanced topics: UEFI internals and enterprise use

UEFI runs in processor modes that support large memory addressing. It sets up page tables and can enable features such as the Trusted Platform Module interface. Firmware can call into runtime services after the operating system starts, which is why variable security matters throughout the system lifetime.

In the enterprise, UEFI is managed through configuration policies. Administrators deploy Secure Boot keys, enable firmware passwords, disable CSM, and configure measured boot with a TPM. They monitor boot entries and variables for changes. Windows uses Group Policy and Mobile Device Management settings to enforce these configurations. Linux distributions provide tools such as `systemd-boot` and `bootctl` for managing entries.

Limitations include variation between vendors. The UEFI specification defines interfaces, but implementations differ in update quality, variable protections, and setup options. Security software must account for this variation. Research topics include firmware fuzzing, formal verification of UEFI drivers, and hardware-rooted verification of firmware before UEFI starts. See [[Root-of-Trust]] and [[Firmware-Security]].

### 5.1 Security testing checklist

A practical UEFI security review checks the following items in order. Confirm the firmware is in user mode, not setup mode, with valid keys. Confirm Secure Boot is enabled and the `SecureBoot` variable is 1. Confirm the boot order contains only expected entries. Confirm the boot path points to a trusted EFI application in the EFI System Partition. Confirm firmware is at a current version from the vendor. Confirm a firmware setup password is set where available. Confirm measured boot and disk encryption are configured where policy requires them. Each check maps to a command shown earlier or to a firmware setup screen. Record findings with the commands used and the observed values.

### 5.2 Performance and usability trade-offs

Signature verification adds a small cost at boot, usually milliseconds per application. Reading boot entries from NVRAM and mounting the EFI System Partition add little. The larger trade-off is usability: enabling Secure Boot can prevent unsigned kernels, older drivers, or custom bootloaders from starting. Organisations must plan key enrollment and testing before enforcement. In dual-boot systems, each operating system's loader must be signed by a key the firmware trusts. These operational costs explain why some systems ship with Secure Boot disabled, despite the security benefit.

## Related notes

- [[BIOS]] — the predecessor.
- [[EFI-System-Partition]] and [[GPT]] — storage structures UEFI uses.
- [[UEFI-Variables]] — boot configuration storage.
- [[Secure-Boot-Architecture]] — signature verification built on UEFI.
- [[Linux-Secure-Boot]] and [[Windows-Secure-Boot]] — OS-specific use.
- [[Measured-Boot]] — recording UEFI state in the TPM.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [Linux kernel documentation: EFI boot](https://www.kernel.org/doc/html/latest/admin-guide/efi.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [efibootmgr manual](https://www.man7.org/linux/man-pages/man8/efibootmgr.8.html) — man7.org. Accessed 2026-11-25.
- [mokutil manual](https://www.man7.org/linux/man-pages/man1/mokutil.1.html) — man7.org. Accessed 2026-11-25.
- [Microsoft Learn: Get-SecureBootUEFI](https://learn.microsoft.com/en-us/powershell/module/security/support/get-securebootuefi) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Secure Boot](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
