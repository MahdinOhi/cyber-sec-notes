---
title: BIOS and UEFI Security
aliases:
  - Firmware Security
  - UEFI vs Legacy Boot
  - Firmware Passwords and Updates
tags:
  - system-security
  - hardening
  - firmware
  - boot
  - physical-security
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# BIOS and UEFI Security

> [!info]+ Key idea
>
> Firmware is the first software to run on a machine and the layer on which every other control depends. Securing it means using UEFI rather than legacy BIOS where possible, setting firmware passwords, controlling boot order, keeping firmware updated, and understanding that anyone with physical access can often bypass operating-system controls.

## What firmware does and why it is a security layer

Firmware is software stored in non-volatile memory on the motherboard. Its job is to initialise hardware and hand control to an operating system bootloader. The traditional interface is called BIOS (Basic Input/Output System); its modern replacement is UEFI (Unified Extensible Firmware Interface).

Firmware matters for security because it runs before the operating system, has full hardware access, and controls settings that the operating system depends on:

- Which device is used to boot.
- Whether Secure Boot is enabled.
- Whether virtualisation extensions and other processor features are available.
- Whether remote management features are active.
- Whether changes to firmware settings require a password.

If an attacker controls firmware, they can boot from their own device, disable Secure Boot, or load software that the operating system never sees. That makes firmware the foundation of [[Defense-in-Depth]]; a weakness here undermines the controls in [[Secure-Boot-Fundamentals]] and everything above it.

> [!warning]+ Firmware changes can be hard to undo
>
> A forgotten firmware password or a bad firmware update can render a machine unusable, sometimes requiring a manufacturer service procedure. Record every original setting, store passwords in a controlled password manager, keep the machine on reliable power, and test on a lab system before changing a production machine.

## UEFI versus legacy BIOS

| Aspect | Legacy BIOS | UEFI |
|---|---|---|
| Boot method | Executes code from the boot sector of a disk | Loads EFI applications from a FAT partition |
| Partition table | Traditionally MBR, with limits on disk size and partitions | GPT, supporting large disks and many partitions |
| Secure Boot | Not supported | Supported |
| Interface | Text-based setup, limited device support | Richer setup, mouse and network features possible |
| Extensibility | Minimal | Can load drivers and applications before the OS |

The security conclusion is straightforward: use UEFI mode with Secure Boot on supported hardware. Legacy boot should be disabled where possible, because it bypasses Secure Boot and often relies on an unprotected boot sector. Windows 11 requires UEFI and Secure Boot capability for this reason.

Check the boot mode:

```bash
# Linux: presence of /sys/firmware/efi indicates a UEFI boot.
test -d /sys/firmware/efi && echo 'UEFI boot' || echo 'Legacy BIOS boot'

# Show firmware-related information:
sudo dmidecode -t bios
```

```powershell
# Windows: use the firmware type reported by PowerShell.
Get-ComputerInfo | Select-Object BiosFirmwareType, BiosName, BiosVersion
# Example output (illustrative): Uefi
```

Possible errors: `dmidecode: command not found` means install the `dmidecode` package; on some systems firmware tables are restricted and require root. Verification: Secure Boot state from [[Secure-Boot-Fundamentals]] should be available in UEFI mode.

## Firmware passwords

Most firmware setups support at least two kinds of password:

- A setup or administrator password protects changes to firmware settings.
- A boot or user password is required to boot the machine at all, or to access certain boot options.

The setup password is the more useful control in most organisations, because it prevents an attacker with brief physical access from disabling Secure Boot, changing boot order, or turning off virtualisation. A boot password adds friction and can become an operational problem if unattended machines need to restart.

Rules for firmware passwords:

- Use a unique password per machine or per hardware group, stored in a controlled password manager.
- Record the recovery procedure, including any manufacturer reset jumper.
- Do not reuse the operating-system administrator password.
- Understand that many implementations can be reset by removing the CMOS battery or using a jumper, so this is a delay and deterrence control, not an absolute barrier.
- On laptops, a firmware password may prevent legitimate reuse when the machine is reassigned; have a documented release process.

There is no standard command-line tool to set firmware passwords across all vendors. Some enterprise tools and management interfaces, such as vendor-specific WMI or UEFI interfaces, support it, but the usual method is the firmware setup screen accessed during boot or a vendor management utility.

## Boot order and device control

Boot order decides which device the firmware tries first. A machine that boots from USB before its internal disk can be started from an attacker-prepared device, bypassing the operating system entirely. Hardening steps include:

- Set the internal disk containing the trusted bootloader as the first boot device.
- Disable booting from removable media where the role does not require it.
- Where removable boot is needed, protect firmware settings with a password and rely on Secure Boot to reject unsigned bootloaders.
- Consider a network boot path only on managed networks, because PXE boot can be abused if the network is untrusted.

Verify boot order in firmware setup, and confirm that Secure Boot remains enabled after any firmware update, because updates can reset settings.

## Firmware updates

Firmware contains software and can have vulnerabilities. A vulnerable firmware component may allow an attacker with local or administrative access to execute code below the operating system, a target of modern attacks.

Update procedure:

1. Identify the exact model and current firmware version using `dmidecode` or `Get-ComputerInfo`.
2. Read the vendor's release notes to understand what the update fixes.
3. Use the vendor's official update tool or a trusted enterprise update mechanism, such as Windows Update for Business where supported, or Linux Vendor Firmware Service (`fwupd`) for distributions that integrate it.
4. Ensure stable power; a interrupted firmware update can brick a machine.
5. Record the old and new versions and verify after reboot.

On Linux, `fwupdmgr` is the client for the Linux Vendor Firmware Service:

```bash
# Purpose: query and apply firmware updates where the device is supported.
# Privileges: root or sudo for updates; reading may work as a user.
fwupdmgr get-devices
fwupdmgr get-updates
fwupdmgr update
```

Possible errors: "No updates available" may mean the device is not supported by LVFS rather than that it is current; some vendors require their own tools. Verification: re-run `fwupdmgr get-devices` or `dmidecode -t bios` after the reboot. Firmware update mechanics are expanded in Module 4's [[Firmware-Updates]].

On Windows, firmware updates typically arrive through Windows Update or vendor utilities; see [[Windows-Update]].

## The physical access threat

Operating-system controls assume the machine's hardware is physically controlled by the organisation. An attacker with physical access can often:

- Boot from external media, unless boot order and Secure Boot prevent it.
- Read or modify the disk by removing it, unless it is encrypted; see [[Disk-Encryption]].
- Reset firmware passwords on many models.
- Use hardware debug interfaces or cold-boot style attacks in some scenarios.
- Install malicious hardware such as a keylogger.

This is why physical security controls, discussed in Module 1 under administrative, technical, and physical controls, matter. Firmware passwords and Secure Boot raise the cost of an attack; disk encryption protects data at rest; tamper-evident seals and locked racks address access. None of them makes an unattended machine safe on its own.

## Security analysis and baseline checks

A firmware baseline typically includes:

- UEFI mode enabled, legacy boot disabled.
- Secure Boot enabled.
- Setup password set and stored securely.
- Boot order restricted to the trusted internal disk.
- Firmware version at or above an approved minimum.
- Remote management features configured intentionally rather than left at defaults.

Evidence can be collected with the commands above and recorded in the validation report described in [[Security-Baseline-Validation]]. Changes follow the workflow in [[Hardening-Methodology]] with physical access available.

Common mistakes include assuming hardware ships with secure defaults, leaving legacy compatibility support modules (CSM) enabled, forgetting that a firmware update may reset Secure Boot settings, and treating a firmware password as sufficient protection for data on an unencrypted disk.

## Advanced considerations

Enterprise fleets can use vendor management interfaces to read and set firmware settings remotely, and can measure firmware integrity through TPM measurements as described in [[Secure-Boot-Fundamentals]] and NIST SP 800-155. Some server platforms support signed firmware updates and rolling update procedures. High-assurance environments verify hashes of firmware images before applying them and keep an offline copy of known-good firmware.

## Remote management and other firmware features

Server and workstation firmware often includes out-of-band management features, such as Intel Active Management Technology, Dell iDRAC, HP iLO, or similar interfaces. These provide remote console, power control, and virtual media even when the operating system is down, which is valuable for administration. They are also a security concern because they run independently of the operating system, have their own credentials and network stack, and are reachable on a separate management network.

A firmware baseline should address them explicitly:

- Change default credentials immediately; factory defaults for management interfaces are publicly documented.
- Place management interfaces on a dedicated, restricted network rather than on the production LAN.
- Update management-controller firmware alongside system firmware.
- Disable the feature entirely on hosts that do not need it, if the platform allows it.
- Include management-controller logs in the logging programme described in [[Logging-and-Auditing]].

Other firmware settings worth reviewing include virtualisation extensions, which may be required by endpoint security features but should not be enabled without purpose; wake-on-LAN, which allows a machine to be powered on remotely; and USB or Thunderbolt device control, which interacts with the physical threat described above. Each setting is a baseline decision with a rationale, not a default to accept blindly.

## Firmware configuration checklist

A practical checklist for a lab or production host:

1. Confirm UEFI mode and disable legacy compatibility support where possible.
2. Confirm Secure Boot is enabled and note the verification command from [[Secure-Boot-Fundamentals]].
3. Set a setup password and record it in an approved password manager.
4. Set boot order so the trusted internal disk is first.
5. Disable unused boot devices, including network boot where it is not managed.
6. Review remote-management settings and credentials.
7. Update firmware to the approved minimum version using official sources.
8. Record all values with dates and the hostname in the baseline evidence.

Steps 2 and 3 are the most likely to affect other controls, so recheck them after any firmware update.

## Summary

Firmware is the security foundation. Prefer UEFI over legacy BIOS, enable Secure Boot, set and record firmware passwords, control boot order, keep firmware updated through official channels, and treat physical access as a real threat. Verify settings with `dmidecode` or `Get-ComputerInfo` and record them in the baseline. Always have physical access and recovery information before changing firmware settings.

## References

- [NIST SP 800-147: BIOS Protection Guidelines](https://doi.org/10.6028/NIST.SP.800-147) — NIST, 2011. Accessed 2026-11-23.
- [NIST SP 800-147B: BIOS Protection Guidelines for Servers](https://doi.org/10.6028/NIST.SP.800-147B) — NIST, 2014. Accessed 2026-11-23.
- [NIST SP 800-155: BIOS Integrity Measurement Guidelines](https://doi.org/10.6028/NIST.SP.800-155) — NIST, 2011. Accessed 2026-11-23.
- [UEFI Specification, Version 2.10](https://uefi.org/specs/UEFI/2.10/) — UEFI Forum, 2022. Accessed 2026-11-23.
- [Linux Vendor Firmware Service documentation](https://fwupd.org/documentation) — fwupd project, current. Accessed 2026-11-23.
- [Windows Secure Boot overview](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-secure-boot) — Microsoft Learn, current. Accessed 2026-11-23.
