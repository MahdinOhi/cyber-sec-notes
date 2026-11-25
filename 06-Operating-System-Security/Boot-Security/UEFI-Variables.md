---
title: UEFI Variables
aliases:
  - EFI Variables
  - NVRAM Variables
tags:
  - operating-system-security
  - boot-security
  - firmware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# UEFI Variables

UEFI variables are named data items stored in non-volatile memory that firmware and the operating system use to control boot behavior. They hold boot entries, Secure Boot keys, and platform configuration.

> [!info]+ Key idea
>
> UEFI variables are persistent configuration that firmware trusts. Changing a boot variable can redirect startup, and changing a Secure Boot key variable can disable verification, so these variables are a security boundary.

## 1. Fundamentals: What UEFI variables are

Firmware needs to remember settings across power cycles: which operating system to boot, what keys to trust, and what hardware configuration to apply. UEFI stores these settings as variables in non-volatile random access memory (NVRAM). Each variable has a name and a globally unique identifier that prevents name collisions between vendors. A variable also has attributes that define when it can be accessed and how it must be authenticated.

Variables are accessed through UEFI runtime services, which remain available after the operating system starts. On Linux, efivarfs exposes them under `/sys/firmware/efi/efivars`. On Windows, the `Get-SecureBootUEFI` cmdlet reads Secure Boot variables. See [[UEFI]].

> [!note]+ Terminology
>
> "NVRAM" is memory that keeps data without power. "Authenticated variable" is a variable whose writes require a valid cryptographic signature. "Setup mode" is a state where Secure Boot keys can be enrolled freely. "User mode" is the normal state where keys are enforced.

### 1.1 Common variable groups

The table below lists important variable groups.

| Variable | Purpose |
|---|---|
| `Boot####` | A numbered boot entry with a device path |
| `BootOrder` | Ordered list of boot entries |
| `BootNext` | One-time boot selection |
| `BootCurrent` | Entry used for the current boot |
| `SecureBoot` | Whether Secure Boot is active |
| `PK`, `KEK`, `db`, `dbx` | Secure Boot key databases |
| `SetupMode` | Whether the system is in setup mode |

### 1.2 Variable attributes

Variables have attributes that control their behavior. A non-volatile variable persists across boots. A boot service variable is available only before `ExitBootServices`. A runtime variable remains accessible afterward. Authenticated variables require a signature for writes, and some require a time-based authorization. These attributes are the mechanism that prevents a privileged attacker from simply overwriting the Secure Boot keys. See [[UEFI-Secure-Boot-Keys]].

### 1.3 Historical background

Earlier firmware stored configuration in complementary metal oxide semiconductor (CMOS) memory with a small battery. Variables replaced this with a structured, standard interface. The UEFI specification defines the variable names and formats so operating systems can manage them portably. This standardisation helps security because tools can read and verify variables across vendors.

### 1.4 Variable names and GUIDs

A variable is identified by a human-readable name and a GUID. The GUID separates variables defined by the UEFI specification from vendor-specific ones. The standard Global Variable GUID is `8be4df61-93ca-11d2-aa0d-00e098032b8c`. This is why files in `/sys/firmware/efi/efivars` have names such as `Boot0001-8be4df61-93ca-11d2-aa0d-00e098032b8c`. A vendor can create a variable with the same readable name but a different GUID, and the two will not conflict. Understanding this format helps when reading raw variable files and when comparing values across systems.

### 1.5 Persistent versus transient configuration

Not all variables persist across boots. Some are boot-service-only and exist for the duration of one startup. Others are runtime variables that the operating system reads after startup. Security-relevant variables such as the key databases and boot order are non-volatile. This distinction matters during incident response: a transient variable that showed an attack may disappear after a reboot, while a persistent variable remains as evidence. Capture both during live response before powering down a machine.

## 2. Technical internals: Variable storage and access

The flowchart below shows how variables affect boot with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Firmware starts"] --> B["Read BootOrder and Boot entries"]
    B --> C["Select first valid boot entry"]
    C --> D["Read SecureBoot variable"]
    D --> E{"Secure Boot active"}
    E -->|Yes| F["Read db and dbx key databases"]
    E -->|No| G["Boot without verification"]
    F --> H["Verify selected EFI application"]
    H --> I{"Signature accepted"}
    I -->|Yes| J["Execute application"]
    I -->|No| K["Report boot failure"]
    G --> J
    J --> L["Operating system starts"]
    L --> M["OS reads runtime variables"]
```

Firmware reads boot entries and the boot order, selects an entry, and checks the Secure Boot state. When active, it reads the key databases and verifies the application. After startup, the operating system can still read runtime variables, which is why variable protection remains important.

### 2.1 Reading variables on Linux

Linux exposes variables as files when efivarfs is mounted at `/sys/firmware/efi/efivars`. Each file name combines the variable name and its GUID. The file content begins with four bytes of attributes followed by the value. The `efibootmgr` tool presents boot entries in readable form. Reading files needs no special privilege; writing requires root and depends on the variable's attributes. Expected output of `efibootmgr -v` includes boot numbers, names, and device paths.

### 2.2 Reading variables on Windows

Windows provides `Get-SecureBootUEFI` for Secure Boot variables. It returns a object with a name, a GUID, and a byte array value. `Confirm-SecureBootUEFI` returns a simple Boolean result. Reading normally needs no elevation. A common error is an object-not-found message on legacy BIOS systems or when the variable is absent. See [[Windows-Secure-Boot]].

### 2.3 Authenticated writes

An authenticated variable can only be written with a valid signature using the correct key. For the `db` database, the required key is a Key Exchange Key. For the Platform Key, the Platform Key itself is required. This prevents an attacker with operating system privileges from adding their own key without the private key. Some systems also require a physical presence assertion for key changes. Setup mode relaxes these rules so an administrator can enroll initial keys. Leaving a system in setup mode is a serious misconfiguration.

### 2.4 Variables as persistent state

Because variables persist, they survive operating system reinstallation and disk replacement. This makes them valuable evidence during an investigation. Boot entries can show that an attacker added a persistent option. Key variables can show that trust was changed. Record them as part of a system baseline and compare during reviews. See [[Firmware-Integrity-Monitoring]].

### 2.5 BootNext and one-time selections

The `BootNext` variable lets an operating system request a different boot entry for one startup. Firmware reads it, boots the selected entry, and then clears it. Operating systems use this for updates and for entering recovery environments. It is also a potential attack path: an attacker with write access can redirect the next boot without changing the permanent boot order. Because it clears after use, the evidence disappears quickly. Investigators should capture it during live response rather than after a reboot.

### 2.6 Variable size and storage limits

Firmware NVRAM has limited capacity. Key databases and boot entries consume this space. Filling the storage can cause boot entry updates to fail, which is a common issue on systems with many boot entries or large signature databases. Firmware may silently drop writes. Verifying the result after a write is important. This is a reliability concern with security implications: an attacker who fills NVRAM could prevent security updates to the revocation list. See [[PK-KEK-db-dbx]].

## 3. Security analysis: Variable threats

- Boot entry redirection. An attacker who can write a boot entry makes firmware start attacker code.
- Secure Boot disablement. An attacker who can clear or modify keys removes verification. Authenticated variables make this hard without the private key.
- Setup mode abuse. A system left in setup mode accepts any keys, so an attacker can enroll their own.
- Variable deletion. Deleting the Platform Key can put the system into setup mode on some firmware.
- Runtime modification. Because some variables are accessible after startup, a privileged attacker may change boot configuration without a reboot.

> [!warning]+ Boot variables survive reinstallation
>
> Reinstalling the operating system does not reset UEFI variables. Investigate and repair boot entries and keys explicitly when rebuilding a compromised machine.

Root cause: variables are writable configuration trusted by firmware. Detection includes baselining boot entries and key variables, checking `SetupMode`, and monitoring variable writes. Mitigation includes authenticated variables, a firmware setup password, physical security, and measured boot. See [[Boot-Hardening]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Boot entry redirection | Variable write access | Attacker code boots | Authenticated variables and baseline |
| Key replacement | Private key or setup mode | Verification disabled | User mode and key protection |
| Setup mode left open | Configuration error | Any key accepted | Enforce user mode |
| Runtime variable change | Administrative privileges | Persistent boot change | Access control and monitoring |

### 3.2 Real-world pattern

A recurring incident pattern starts with an attacker who gains administrative access and modifies a boot entry to point to a malicious loader. The entry is added at the end of the boot order so the system appears unchanged. The attacker reboots once, the malicious loader runs, and the entry remains for persistence. Defenders find it only by comparing boot variables against a build baseline. Because variables survive disk replacement, the change persists through a reinstall. The lesson is that boot variables belong in the same inventory as installed software. See [[Boot-Managers]].

### 3.3 Interaction with Secure Boot

Secure Boot relies on variables for both its state and its keys. An attacker who can place the system in setup mode can enroll their own Platform Key and then add their own signing certificate. This defeats verification while leaving the `SecureBoot` variable set to enabled. Checking only the enabled state is therefore insufficient. A complete check includes `SetupMode`, the Platform Key, and the signature databases. See [[Secure-Boot-Architecture]].

## 4. Practical implementation: Inspecting UEFI variables

The commands below are read-only and illustrative.

### 4.1 List boot entries

```bash
# Show boot entries with full device paths
efibootmgr -v
```

Purpose and options. `efibootmgr` reads boot variables. `-v` shows full device paths. Listing needs no privilege. Expected output includes `BootCurrent`, `BootOrder`, and numbered entries. Review for unexpected entries. A common error is an empty list when efivars are unavailable.

### 4.2 Read raw variables

```bash
# List variable files
ls /sys/firmware/efi/efivars | head -30

# Read the Secure Boot variable value
sudo xxd /sys/firmware/efi/efivars/SecureBoot-8be4df61-93ca-11d2-aa0d-00e098032b8c
```

Purpose and options. `ls` lists variable files. `xxd` displays bytes. Root may be needed for some files. Expected output is a list of names and a byte dump whose fifth byte is 1 when Secure Boot is enabled. The GUID in the file name is the standard global variable GUID. See [[Linux-Secure-Boot]].

### 4.3 Windows key variables

```powershell
# Read Secure Boot state and setup mode
Get-SecureBootUEFI -Name SecureBoot
Get-SecureBootUEFI -Name SetupMode

# Read the signature database
Get-SecureBootUEFI -Name db | Format-List
```

Purpose and options. `Get-SecureBootUEFI` reads variables by name. Reading needs no elevation. Expected output includes byte arrays. A `SetupMode` value of 1 means the system is in setup mode, which is a misconfiguration for a production system. See [[PK-KEK-db-dbx]].

> [!note]+ Safety
>
> Do not modify or delete UEFI variables on a host. Corrupting key variables can make the system unbootable. Use a virtual machine with a snapshot.

## 5. Advanced topics: Variable management at scale

Enterprises manage variables through device management frameworks. Windows uses Group Policy and Mobile Device Management to enforce Secure Boot state and report it through attestation. Linux administrators use configuration management to verify boot entries and key state. Recording variables during build and comparing them later makes tampering visible.

Key rotation requires careful handling. Changing the Platform Key or Key Exchange Keys must be done in a controlled process with the private keys available and recovery media prepared. An error can lock the machine into a state where no bootloader is accepted. Firmware implementations differ in how they handle variable writes, so test on a representative device first. See [[UEFI-Secure-Boot-Keys]].

Research topics include hardware-protected variable storage, secure key enrollment protocols, and detection of runtime variable tampering. Each aims to make persistent boot configuration resistant to privileged attackers.

### 5.1 Common misconceptions

A common misconception is that UEFI variables are stored on the operating system disk. They are stored in firmware NVRAM, so they survive disk replacement. Another is that root can change any variable. Authenticated variables reject unsigned writes. A third is that Secure Boot state cannot change without a reboot. Some firmware allows runtime changes, which is why monitoring matters after startup.

### 5.2 Troubleshooting variable problems

When boot behavior changes unexpectedly, inspect variables early. Confirm `BootOrder` and `BootCurrent` match the expected entry. Check `BootNext`, because it may redirect a single boot. Verify `SetupMode` is 0 and `SecureBoot` is 1 on a production system. Compare the `db` and `dbx` databases against a known-good baseline. If a key variable is missing or invalid, restore it from the platform vendor's tools rather than creating one. Work in a recovery environment or a lab, and record the original values before making changes.

## Case study: An unexpected boot entry after a support visit

### Background

A laptop returned from a third-party repair session began starting a diagnostic utility before Windows. The user noticed an unfamiliar menu that appeared briefly. The operating system itself seemed normal.

### What happened

A technician had added a boot entry for a utility during the repair and failed to remove it. A review with `efibootmgr -v` showed an extra entry pointing to a file in the EFI System Partition. Secure Boot was still enabled and the utility was signed, so no verification error appeared. The entry was harmless but demonstrated that a boot variable could be changed without the user's knowledge.

### Response and lesson

The team removed the entry, verified the boot order, and added the variable baseline to their build records. They required support vendors to document any boot configuration changes. The incident showed that an unexpected boot entry is a legitimate security signal even when the cause is benign. Early detection prevents a similar change from being malicious. The team also recorded the boot order and key variables at the start of every support engagement, so any later change could be attributed to a specific party. This practice turned a vague suspicion into a documented comparison. See [[Boot-Managers]] and [[Boot-Hardening]].

## Related notes

- [[UEFI]] — the firmware that defines variables.
- [[Boot-Managers]] — boot entries in use.
- [[Secure-Boot-Architecture]] — verification using key variables.
- [[PK-KEK-db-dbx]] — key databases.
- [[Firmware-Integrity-Monitoring]] — baselining variables.
- [[Linux-Secure-Boot]] and [[Windows-Secure-Boot]] — OS use.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [Linux kernel documentation: efivarfs](https://www.kernel.org/doc/html/latest/filesystems/efivarfs.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [efibootmgr manual](https://www.man7.org/linux/man-pages/man8/efibootmgr.8.html) — man7.org. Accessed 2026-11-25.
- [Microsoft Learn: Get-SecureBootUEFI](https://learn.microsoft.com/en-us/powershell/module/security/support/get-securebootuefi) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Secure Boot key management](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
