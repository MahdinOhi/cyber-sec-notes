---
title: Firmware Updates
aliases:
  - Updating Device Firmware
  - UEFI Capsule Updates
  - fwupd and LVFS
tags:
  - system-security
  - patch-management
  - firmware
  - uefi
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Firmware Updates

> [!info]+ Key idea
>
> Firmware is the low-level software built into hardware. Updating it fixes serious flaws in the boot chain and device controllers, but a failed firmware update can brick a machine, so it needs power protection, vendor tools, and a recovery plan.

## What firmware is and why it matters

Firmware (sometimes called microcode or BIOS/UEFI) is software stored in non-volatile memory on a device. It runs before the operating system and controls the earliest stages of startup: initialising the processor, memory, and storage, and handing off to the bootloader. Devices such as network cards, storage controllers, and keyboards also contain firmware.

Firmware matters for security because it sits below the operating system. A flaw in firmware can undermine every security control above it. If the boot firmware is compromised, an attacker can persist across operating system reinstalls and bypass operating system protections. This is why Module 2 covers [[Secure-Boot-Fundamentals]] and [[BIOS-and-UEFI-Security]]; firmware updates are the maintenance counterpart of those controls.

Vendors release firmware updates for several reasons:

- Security fixes for vulnerabilities in the boot chain or management engine.
- Compatibility with new operating systems or hardware.
- Stability and performance improvements.
- Bug fixes for power management or device behaviour.

Unlike application patches, firmware updates are often infrequent, large, and risky. They may require a reboot, and some require the system to be plugged into reliable power.

> [!warning]+ A failed firmware update can render hardware unusable
>
> If power is lost or the process is interrupted, a device may be left with corrupted firmware, a condition often called bricking. Always use a stable power source, follow the vendor's instructions exactly, and never interrupt the process.

## Update mechanisms

There are three common ways to deliver firmware updates.

- Vendor tools: manufacturers provide utilities such as Dell Update, Lenovo Vantage, HP Support Assistant, or enterprise tools like Dell Command Update. These identify the model and apply approved firmware packages.
- UEFI capsule updates: the UEFI specification defines a mechanism where a firmware image (a capsule) is supplied to the firmware and applied during a reboot. Operating systems can pass capsules to the firmware through a standard interface.
- fwupd and LVFS: on Linux, the fwupd daemon works with the Linux Vendor Firmware Service, a repository where vendors publish firmware. This brings firmware updates into the same package-like workflow as software updates.

Microsoft also delivers some firmware updates through Windows Update, particularly for Surface devices and components that support the UEFI capsule mechanism.

```mermaid
flowchart TD
    A["Firmware advisory from vendor"] --> B{"Platform"}
    B -->|"Windows with vendor tool"| C["OEM update utility or Windows Update"]
    B -->|"Linux with LVFS device"| D["fwupd daemon and fwupdmgr"]
    B -->|"UEFI capsule-capable"| E["Capsule staged, applied during reboot"]
    C --> F["Reboot and verify firmware version"]
    D --> F
    E --> F
```

The diagram shows that the delivery tool varies by platform but the outcome is the same: a reboot and a verification of the new firmware version.

## UEFI capsule updates

UEFI (Unified Extensible Firmware Interface) is the modern replacement for the old BIOS. A capsule is a package of data passed from the operating system to the firmware. Firmware updates can be delivered this way, which lets an operating system update firmware through a standard mechanism instead of a vendor-specific tool.

The capsule is staged in memory or on disk and applied by the firmware during a reboot. The system may reboot more than once. Secure Boot (Module 2) matters here: a signed capsule helps ensure that the firmware being applied is genuine. Capsule updates require hardware and firmware that support the feature, which is common in newer systems but not universal.

## fwupd and LVFS in practice

`fwupd` is a daemon (a background service) that enumerates devices, checks for firmware updates, and applies them. `fwupdmgr` is its command-line client. LVFS is the service where vendors publish firmware; not every device is supported.

Installation on Ubuntu:

```bash
# Ubuntu 24.04 LTS (illustrative)
sudo apt install fwupd
sudo systemctl enable --now fwupd
```

`fwupd` is often installed by default on desktop Ubuntu. `systemctl enable --now` starts the daemon and enables it at boot. Privileges: installation and update commands require root.

List devices and their firmware versions:

```bash
# Illustrative output
fwupdmgr get-devices
# Example Laptop
# │
# ├─System Firmware:
# │ │   Device ID: a1b2...
# │ │   Current version: 1.14.0
# │ │   Vendor: Example Vendor
```

Refresh metadata and check for updates:

```bash
# Illustrative
sudo fwupdmgr refresh --force
# Updating lvfs...
# Downloading new version... done

fwupdmgr get-updates
# Devices with no available firmware updates:
#   Example SSD
# Devices with a available firmware update:
#   System Firmware
#     Version: 1.16.0
```

Apply updates:

```bash
# Illustrative
sudo fwupdmgr update
# Uploading 1.16.0...
# Update has been successfully applied but requires a reboot
```

Purpose and flags:

- `get-devices` lists devices and current firmware versions. No root needed.
- `refresh --force` forcibly refreshes LVFS metadata; `--force` bypasses the cache timestamp.
- `get-updates` shows available updates.
- `update` applies updates; root is required, and a reboot is usually needed.

Common errors:

- `no devices with available updates` may mean the device is not supported by LVFS or metadata is stale.
- `failed to call GetDevices: The name org.freedesktop.fwupd was not provided` means the daemon is not running; start it with `systemctl`.
- Permission errors mean the command needs `sudo`.

Security implications: firmware updates from LVFS are signed, and fwupd verifies metadata and firmware signatures. This protects against a malicious firmware image. Do not disable signature verification or add untrusted repositories.

Verification: after the reboot, run `fwupdmgr get-devices` again and confirm the new version. Some devices require the update to be confirmed in the firmware interface, and fwupd may report that an update needs activation.

## Vendor tools on Windows

On Windows, the approach depends on the manufacturer.

Enterprise-oriented tools such as Dell Command Update or Lenovo System Update allow administrators to select and deploy firmware packages, sometimes with command-line switches for silent installation. Consumer tools such as HP Support Assistant do the same for individual users.

Windows Update can also deliver firmware for devices that participate in the Windows Update firmware programme. Check the vendor's documentation for the supported path for a given model.

When using a vendor tool:

- Download it only from the manufacturer's official site.
- Confirm the exact model and current firmware version before applying anything.
- Read the release notes for known issues.
- Ensure stable power, especially on laptops.
- Plan for one or more reboots.
- Record the before and after versions.

## Risks and recovery

Firmware updates are among the riskiest maintenance tasks because failure can affect hardware rather than just software.

| Risk | Mitigation |
|---|---|
| Power loss during update | Use AC power or a UPS; never update on battery alone |
| Interrupted reboot | Do not power off; allow the process to finish |
| Wrong firmware for the model | Verify model and version from a trusted source |
| Dual-boot incompatibility | Check vendor notes; some systems need a specific boot mode |
| BitLocker recovery prompt | Suspend BitLocker before a firmware update where advised, and store the recovery key safely |
| Failed update / brick | Use the vendor's recovery mechanism, such as a recovery BIOS or a motherboard reflash |

On Windows, BitLocker (Module 2) can require a recovery key after a firmware change because the measured boot state changes. Suspending BitLocker before the update, with authorisation and a recorded key, avoids an unexpected lockout. This is a good example of an update that requires coordination with other security controls.

> [!warning]+ Suspending BitLocker temporarily reduces protection
>
> Suspend it only for the duration of the update, with a documented reason and a stored recovery key, and re-enable and verify it immediately afterwards. See Module 2's disk encryption material and Module 6's endpoint disk encryption note for the control itself.

## Verification and inventory

Firmware versions should be part of the asset inventory, because an advisory about a firmware flaw must be matched to a version.

```bash
# Linux: firmware version via fwupd
fwupdmgr get-devices | grep -A3 "System Firmware"
# System Firmware
#   Current version: 1.16.0
```

```powershell
# Windows: BIOS/firmware information via CIM (illustrative)
Get-CimInstance Win32_BIOS |
    Select-Object Manufacturer, SMBIOSBIOSVersion, ReleaseDate
# Manufacturer   SMBIOSBIOSVersion  ReleaseDate
# ------------   -----------------  -----------
# Example Vendor 1.16.0             11/20/2026 0:00:00
```

`Get-CimInstance Win32_BIOS` reports the BIOS version and release date from the system management data. `fwupdmgr get-devices` is the Linux equivalent for supported hardware.

## Firmware in the asset inventory

Firmware versions should be recorded alongside operating system versions, because a firmware advisory must be matched to a specific device and build. A fictional inventory extract illustrates the fields that matter:

| Hostname (fictional) | Device | Firmware type | Current version | Target version | Tool | Recovery method |
|---|---|---|---|---|---|---|
| laptop-sec-01 | Example Laptop | System firmware | 1.14.0 | 1.16.0 | fwupdmgr | Vendor recovery image |
| web-prod-01 | Example Server | System firmware | 2.05 | 2.07 | Dell Command Update | iDRAC recovery |
| switch-lab-01 | Example Switch | Network device | 3.1.2 | 3.2.0 | Vendor web console | Console cable restore |
| db-prod-01 | Example Server | Storage controller | 7.1 | 7.3 | Vendor tool | Spare controller |

The recovery-method column is easy to overlook but essential: before updating, the administrator must know what to do if the device fails to come back. For network devices, a console cable is often required because the management interface will be unavailable during recovery.

## Coordinating with BitLocker and Secure Boot

Firmware changes interact with platform security controls in two ways. BitLocker (Module 2) seals its keys to measured boot values, and a firmware update changes those measurements. On many systems this triggers a recovery key prompt on the next boot. Suspend BitLocker before the update, store the recovery key in a secure location, and re-enable it afterwards. Verify with:

```powershell
# Illustrative: check BitLocker protection status
Manage-BDE -Status C: | Select-String "Protection Status"
# Protection Status:    Protection On
```

`Manage-BDE` is the built-in BitLocker command-line tool. The output should return to `Protection On` after the update and reboot.

Secure Boot (Module 2) also matters: keep it enabled during a firmware update, and ensure the firmware image is signed. Disabling Secure Boot to work around an update problem removes a protection that defends against bootkits, which are exactly the threat that firmware security is meant to address.

## Summary

Firmware updates fix flaws below the operating system but carry a higher risk of permanent failure than software patches. They are delivered through vendor tools, UEFI capsules, Windows Update, or on Linux through fwupd and LVFS. The `fwupdmgr` commands `get-devices`, `refresh`, `get-updates`, and `update` provide a package-like workflow for supported hardware. Stable power, model verification, BitLocker coordination, and a recovery plan are essential, and verification with `fwupdmgr` or `Get-CimInstance Win32_BIOS` confirms the new version.

## References

- [fwupd: the firmware update daemon](https://fwupd.org/) — fwupd project, current. Accessed 2026-11-23.
- [LVFS: Linux Vendor Firmware Service](https://fwupd.org/lvfs/) — LVFS project, current. Accessed 2026-11-23.
- [UEFI Specification](https://uefi.org/specifications) — UEFI Forum, current. Accessed 2026-11-23.
- [Microsoft Learn: How Windows Update works](https://learn.microsoft.com/en-us/windows/deployment/update/how-windows-update-works) — Microsoft, current. Accessed 2026-11-23.
- [NIST SP 800-147B: BIOS Protection Guidelines for Servers](https://doi.org/10.6028/NIST.SP.800-147B) — National Institute of Standards and Technology, August 2014. Accessed 2026-11-23.
