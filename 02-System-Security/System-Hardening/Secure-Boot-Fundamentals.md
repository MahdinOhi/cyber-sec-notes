---
title: Secure Boot Fundamentals
aliases:
  - UEFI Secure Boot
  - Measured Boot and TPM
  - Boot Chain Integrity
tags:
  - system-security
  - hardening
  - boot
  - tpm
  - firmware
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Secure Boot Fundamentals

> [!info]+ Key idea
>
> Secure Boot uses cryptographic signatures to ensure that each early boot component is trusted before the next one runs, stopping unsigned bootloaders and kernel-level malware from loading. Measured Boot records hashes of those components in a TPM so a remote party can verify what started. Together they protect the foundation that every higher-level control depends on.

## Why the boot chain matters

Every security control discussed so far assumes the operating system can be trusted. But before the operating system starts, firmware and a bootloader run. If an attacker can replace the bootloader or inject a malicious driver, they can disable antivirus, harvest credentials, or modify the kernel before any defence loads. This class of threat is often called a bootkit (malware that infects the boot process).

The boot process is a chain of handoffs. Each stage loads the next. The security question at each handoff is simple: how does the current stage know the next one is legitimate? Historically the answer was "it does not"; anything on disk could be executed. Secure Boot and measured boot provide answers.

> [!warning]+ Boot changes can make a host unbootable
>
> Enabling Secure Boot, changing firmware settings, or clearing keys can prevent a machine from starting if its bootloader or drivers are not trusted. Before any boot change: back up data, record all firmware settings, keep BitLocker or LUKS recovery keys accessible on another device, and test on a lab VM first. Firmware mistakes often require physical access to fix.

## The boot chain

A typical UEFI boot chain on a modern PC looks like this:

```mermaid
flowchart TD
    A["Power on"] --> B["UEFI firmware: hardware init, reads boot entries"]
    B --> C{"Secure Boot check of bootloader"}
    C -->|Signature in db and not in dbx| D["Bootloader or shim loads"]
    C -->|Untrusted| X["Boot blocked"]
    D --> E["Bootloader verifies kernel signature"]
    E --> F["Linux kernel and initramfs / Windows kernel and drivers"]
    F --> G["Kernel verifies modules and drivers where supported"]
    G --> H["Userspace starts: services, login, security agents"]
    M["Each stage extends a hash into TPM PCRs"] -. measured boot .-> B
    M -.-> D
    M -.-> F
```

The solid path is the measured boot chain controlled by Secure Boot: each stage only transfers control if the next stage's signature is trusted. The dotted line represents measured boot, which runs alongside and records what actually loaded, whether or not Secure Boot is enforcing.

Stage responsibilities:

- UEFI firmware initialises hardware, reads boot entries from non-volatile memory, and checks the bootloader's signature against its key databases.
- The bootloader finds and loads the operating system kernel. On Linux this is often GRUB, frequently loaded through a small shim that can verify GRUB and kernels. On Windows the Windows Boot Manager loads the kernel.
- The kernel initialises the operating system, loads drivers and modules, and starts userspace.
- Userspace starts services and security tooling, which are the controls discussed in earlier notes.

## Secure Boot keys and how trust works

UEFI Secure Boot uses public-key cryptography. Firmware holds several key databases, defined in the UEFI specification:

- PK (Platform Key): the top-level key; there is one platform key, and it controls changes to the key exchange keys.
- KEK (Key Exchange Key): keys that can update the allowed and revoked signature databases.
- db (allowed signatures): the signatures or certificates of bootloaders and drivers that are permitted to run.
- dbx (revoked signatures): known-bad signatures that must be rejected even if they appear in `db`.

When firmware is in Setup Mode it has no PK and accepts new keys; in User Mode it enforces the keys. Manufacturers ship Windows-certificate keys in `db` by default, which is why Windows boots with Secure Boot enabled out of the box. Linux distributions typically use a shim signed by a Microsoft key, then add their own signing key to `db` through the shim's machine owner key (MOK) mechanism, or rely on a distribution key already present.

The verification flow at boot is:

1. Read the bootloader's signature.
2. Check whether it matches an entry in `db`.
3. Check whether it matches an entry in `dbx`; if so, reject it.
4. If trusted, hand off control; otherwise, block the boot.

> [!important]+ Secure Boot is integrity, not secrecy
>
> Secure Boot proves that a component is signed by a trusted key. It does not prove the component has no vulnerabilities, and it does not encrypt data. A signed but vulnerable bootloader is still a problem, which is why `dbx` revocations and patching matter. Disk encryption, covered in [[Disk-Encryption]], is a separate control.

## Measured boot and the TPM

Measured Boot does not block anything. Instead, each boot component is hashed and the hash is recorded in a TPM (Trusted Platform Module), a dedicated security chip that protects small amounts of data and provides cryptographic functions.

The records go into PCRs (Platform Configuration Registers). A PCR is extended rather than overwritten: the new value is a hash of the old value combined with the new measurement. This means the final PCR value summarises the entire sequence, and changing any component changes the result.

Uses of measurements:

- Attestation: a remote system can ask for a signed quote of the PCR values and compare them with known-good values, proving what booted.
- Sealing: encryption keys can be tied to specific PCR values, so data can only be decrypted when the expected boot state is present. BitLocker and LUKS can use this to bind keys to boot integrity.
- Detection: a change in PCR values after an update signals that the measured state changed and needs review.

The distinction is important: Secure Boot prevents untrusted code from running, while measured boot records what ran so it can be verified. They are complementary and often used together. TPM concepts are developed further in Module 6.

## Linux: verifying Secure Boot state

`mokutil` is the tool used with the shim to manage machine owner keys and query Secure Boot state.

```bash
# Purpose: report whether UEFI Secure Boot is currently enforced.
# Syntax: mokutil --sb-state
# Privileges: none for the state query; root for key management operations.
mokutil --sb-state

# Example output (illustrative):
# SecureBoot enabled

# List keys enrolled in the machine owner key database:
sudo mokutil --list-enrolled

# Check which kernel modules are signed (example):
sudo /usr/src/linux-headers-$(uname -r)/scripts/sign-file --help >/dev/null 2>&1
```

Possible errors: `mokutil: command not found` means install the `mokutil` package; on BIOS or legacy systems the command may report that Secure Boot is not available. `SecureBoot disabled` means the firmware is not enforcing signature checks, which may be intentional in a lab but is a baseline gap on a production host. Verification: also check firmware setup and, on systems that expose it, `/sys/firmware/efi/efivars/SecureBoot-*` or `bootctl status` on systemd-boot systems.

> [!warning+] Enrolling a MOK is a two-step process
>
> `mokutil --import` schedules a key for enrollment; it is not active until the machine reboots and the user completes the MOK Management screen, which requires the one-time password chosen at import time. Do not reboot a remote machine in the middle of this process without console access.

## Windows: verifying Secure Boot state

`Confirm-SecureBootUEFI` is a PowerShell cmdlet that returns whether Secure Boot is enabled, provided the system booted in UEFI mode.

```powershell
# Purpose: confirm Secure Boot state on a Windows host.
# Syntax: Confirm-SecureBootUEFI
# Privileges: administrator is typically required.
Confirm-SecureBootUEFI
# Example output (illustrative): True
```

Possible errors: "Cmdlet not supported on this platform" means the machine booted in legacy BIOS mode or is not a UEFI-capable system; a `False` result means Secure Boot is disabled. Verification: check firmware setup, and confirm the boot mode with `powershell $env:firmware_type` from a command prompt or `Get-ComputerInfo | Select-Object BiosFirmwareType` in PowerShell, where `Uefi` is expected.

Windows also provides `Get-SecureBootPolicy` for details and does not allow direct editing of `db` and `dbx` from PowerShell; those are firmware or vendor-console operations. Secure Boot is a prerequisite for several Windows security features, including Credential Guard and BitLocker's Secure Boot dependency on some configurations; see [[Disk-Encryption]] and Module 6.

## Threats, limitations, and trade-offs

Threats addressed:

- A bootkit that replaces the bootloader is blocked because its signature is not trusted.
- An unsigned kernel driver is rejected where driver signing is enforced.
- Tampering with early boot components is detected through changed measurements.

Limitations:

- Secure Boot does not protect against a flaw in a signed component, which is why revocation and patching are needed.
- It does not encrypt the disk or protect data if the machine is stolen; that is the role of [[Disk-Encryption]].
- It depends on firmware being correctly configured and protected by a firmware password; see [[BIOS-and-UEFI-Security]].
- Dual-boot configurations and third-party drivers can complicate key management, and a bad key change can make the system unbootable.

Trade-offs: the main cost is operational. Organisations that build custom kernels, use out-of-tree drivers, or run unusual bootloaders must manage signing keys and enrollment. The security gain is strong protection of the deepest layer of the system.

## Verification checklist for a baseline

1. Confirm the boot mode is UEFI, not legacy.
2. Confirm Secure Boot is enabled with `mokutil --sb-state` or `Confirm-SecureBootUEFI`.
3. Confirm that revocation lists are current where the platform allows checking.
4. Confirm that disk encryption keys are backed up before any boot change.
5. Record the results as evidence in the baseline validation report; see [[Security-Baseline-Validation]].
6. Monitor for changes to Secure Boot state, since malware or a misconfiguration can disable it.

## Common mistakes

- Assuming Secure Boot is enabled because the hardware supports it.
- Testing Secure Boot changes remotely without console access.
- Confusing Secure Boot with measured boot or with disk encryption.
- Forgetting that a kernel module must be signed separately, so a custom module fails to load.
- Ignoring `dbx` revocations after a bootloader vulnerability.
- Disabling Secure Boot to install an unsigned driver and never re-enabling it.

## Summary

Secure Boot builds a chain of trust from firmware through the bootloader to the kernel using signature checks against UEFI key databases, while measured boot records each component in TPM PCRs for attestation and key sealing. Verify state with `mokutil --sb-state` on Linux and `Confirm-SecureBootUEFI` on Windows. Treat boot settings as high-risk changes with backups, recovery keys, and physical access available.

## References

- [UEFI Specification, Version 2.10](https://uefi.org/specs/UEFI/2.10/) — UEFI Forum, 2022. Accessed 2026-11-23.
- [Windows Secure Boot overview](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-secure-boot) — Microsoft Learn, current. Accessed 2026-11-23.
- [Confirm-SecureBootUEFI (Microsoft.PowerShell.Security)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/confirm-securebootuefi) — Microsoft Learn, current. Accessed 2026-11-23.
- [mokutil manual page](https://manpages.ubuntu.com/manpages/noble/man1/mokutil.1.html) — Ubuntu manpages / canonical shim project, current. Accessed 2026-11-23.
- [NIST SP 800-155: BIOS Integrity Measurement Guidelines](https://doi.org/10.6028/NIST.SP.800-155) — NIST, 2011. Accessed 2026-11-23.
- [TPM 2.0 Library Specification](https://trustedcomputinggroup.org/resource/tpm-library-specification/) — Trusted Computing Group, current. Accessed 2026-11-23.
