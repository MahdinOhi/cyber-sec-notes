---
title: BitLocker Inspection Lab
aliases:
  - BitLocker Inspection Lab
  - BitLocker Status Lab
tags:
  - operating-system-security
  - boot-security
  - windows
  - encryption
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# BitLocker Inspection Lab

> [!info]+ Key idea
>
> BitLocker encrypts a Windows volume and can release its key only when the boot state is trusted. This lab runs in a disposable Windows virtual machine and shows how to read BitLocker status, identify protectors, and explain the link between encryption, Secure Boot, and the TPM.

## Title and Objective

This lab is called BitLocker Inspection Lab. The objective is to understand how to inspect BitLocker without weakening it. You will read the encryption status of the system drive, list the available key protectors, check the TPM and Secure Boot prerequisites, and review the recovery key handling policy. You will not turn BitLocker off, change protectors, or expose a recovery key outside the VM.

The theory behind this lab is in [[BitLocker-Integration]] and [[TPM-Attestation]]. See also [[TPM-Status-Lab]] and [[Secure-Boot-Verification-Lab]].

## Difficulty

Intermediate. Basic PowerShell and Windows storage concepts help.

## Learning Outcomes

After you finish this lab you can:

1. Explain how BitLocker protects data at rest and how it ties the key to boot state.
2. Read the encryption status of a volume with `Get-BitLockerVolume`.
3. List key protectors and explain the difference between a TPM protector and a numeric password protector.
4. Check whether the TPM and Secure Boot prerequisites are met.
5. Describe how recovery keys should be stored and audited.

## Prerequisites

- A Windows 11 or Server 2022 evaluation virtual machine named `bitlocker-vm` with a checkpoint named `bitlocker-clean`.
- A virtual TPM 2.0 and UEFI firmware with Secure Boot enabled in the hypervisor.
- PowerShell with administrative rights inside the VM.
- The concept notes [[BitLocker-Integration]] and [[TPM-2.0]].

## Required Tools

- One Windows 11 or Server 2022 evaluation virtual machine, `bitlocker-vm`.
- PowerShell cmdlets from the BitLocker module: `Get-BitLockerVolume`.
- The `manage-bde` command-line tool, included with Windows.
- The `Confirm-SecureBootUEFI` cmdlet.
- Hypervisor support for a virtual TPM and UEFI Secure Boot.

## Lab Environment

You work inside one Windows VM. The lab is read-only and inspects an already encrypted system volume. If BitLocker is not enabled, you may enable it in the VM only after taking the checkpoint, using device encryption where available. Take the `bitlocker-clean` checkpoint before any change.

The diagram shows how BitLocker releases the volume key during boot.

```mermaid
flowchart TD
    A["Firmware and bootloader measured into TPM"] --> B["TPR values compared to expected state"]
    B --> C["Measurements match"]
    B --> D["Measurements differ"]
    C --> E["TPM releases the volume key"]
    D --> F["Recovery key required"]
    E --> G["Volume unlocked"]
    F --> H["Volume locked until recovery"]
```

This explains why firmware updates can trigger recovery mode: the measurements change.

## Initial Configuration

Open PowerShell as Administrator and confirm the machine meets the prerequisites.

```powershell
# Purpose: confirm firmware, Secure Boot, and TPM availability.
Confirm-SecureBootUEFI
Get-TPM | Select-Object TpmPresent, TpmReady, TpmEnabled, ManufacturerId

# Purpose: list BitLocker status for all volumes.
Get-BitLockerVolume | Select-Object MountPoint, VolumeStatus, ProtectionStatus, EncryptionMethod
```

`Confirm-SecureBootUEFI` returns True when Secure Boot is active. `Get-TPM` reports whether a TPM is present and ready. `Get-BitLockerVolume` shows the encryption state of each mount point. These cmdlets need an elevated PowerShell session for full detail.

If `Confirm-SecureBootUEFI` returns False, enable Secure Boot in the VM firmware. If no TPM is present, add a virtual TPM and reboot. If BitLocker is not enabled, record that fact and inspect the available protectors on any encrypted data volume rather than enabling it on the host.

## Safety Requirements

> [!warning]+ Never weaken or expose encryption
>
> Do not run `Disable-BitLocker`, `manage-bde -off`, `Clear-BitLockerKeyProtector`, or any command that changes protectors. Do not print recovery keys to the screen, save them to files, or copy them out of the VM. Do not suspend BitLocker except where a documented lab step requires it, and never on the host. Work only in `bitlocker-vm`.

- Use only read commands from the BitLocker module and `manage-bde -status`.
- Do not store recovery keys in the VM for this exercise.
- Keep the checkpoint available in case a firmware change triggers recovery mode.
- If the VM asks for a recovery key after a change, restore the checkpoint instead of entering a real key.

## Step-by-Step Procedure

1. Confirm Secure Boot and TPM readiness as shown above.
2. List all BitLocker volumes and record the protection status of the system drive.
3. Read the encryption method and note whether it is AES-XTS 128 or 256 bit.
4. List key protectors for the system volume and identify the TPM protector.
5. Use `manage-bde -status` to view detailed status from the command line.
6. Check whether a recovery key protector exists and where policy says it should be stored.
7. Inspect the Group Policy settings that control BitLocker, without changing them.
8. Explain what happens to encryption when firmware measurements change.
9. Confirm that no protector was added, removed, or changed.
10. Close PowerShell and restore the checkpoint.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `Get-BitLockerVolume` | List volumes and their encryption status | `-MountPoint` selects a volume | Administrator | Fields for MountPoint, VolumeStatus, and ProtectionStatus |
| `(Get-BitLockerVolume C:).KeyProtector` | Show key protectors of a volume | None | Administrator | protector types, IDs, and optional cryptographic details |
| `manage-bde -status C:` | Show detailed BitLocker status | `-status` prints status for a volume | Administrator | Encryption method, protection status, and key protector list |
| `Confirm-SecureBootUEFI` | Report Secure Boot state | None | Administrator | True or False |
| `Get-TPM` | Report TPM presence and readiness | None | Administrator | TpmPresent, TpmReady, TpmEnabled fields |
| `Get-BitLockerVolume C: | Select-Object EncryptionMethod` | Show the cipher and key size | `Select-Object` filters fields | Administrator | A value such as `AES_XTS_256` |
| `Get-BitLockerVolume C: | Select-Object AutoUnlockProtector` | Show automatic unlock configuration | `Select-Object` filters fields | Administrator | A list of protector identifiers |
| `gpresult /h C:\Lab\gpo.html` | Export applied Group Policy settings | `/h` writes an HTML report | Administrator | A file at the target path |

A short PowerShell script prints a read-only summary of the system volume. Save it as `bitlocker-summary.ps1` in your documents folder.

```powershell
# Purpose: print a read-only BitLocker and prerequisite summary.
# Authorized lab use only, inside bitlocker-vm.
$volume = Get-BitLockerVolume -MountPoint "C:"
Write-Output "Mount point:      $($volume.MountPoint)"
Write-Output "Protection:       $($volume.ProtectionStatus)"
Write-Output "Volume status:    $($volume.VolumeStatus)"
Write-Output "Encryption method: $($volume.EncryptionMethod)"
Write-Output "Secure Boot:      $(Confirm-SecureBootUEFI)"
Write-Output "TPM ready:        $((Get-TPM).TpmReady)"
Write-Output "Protector types:"
foreach ($protector in $volume.KeyProtector) {
    Write-Output "  $($protector.ProtectorType)"
}
```

Run it with `.\bitlocker-summary.ps1` from an elevated PowerShell. The script prints protector types only, never the key material.

## Expected Output

Illustrative `Get-BitLockerVolume` output:

```text
MountPoint VolumeStatus        ProtectionStatus EncryptionMethod
---------- ------------        ---------------- ----------------
C:         FullyEncrypted      On               AES_XTS_256
```

Illustrative key protector types:

```text
Protector types:
  Tpm
  RecoveryPassword
```

Illustrative `Get-TPM` excerpt:

```text
TpmPresent : True
TpmReady   : True
TpmEnabled : True
ManufacturerId : 1229346816
```

Illustrative `Confirm-SecureBootUEFI` output:

```text
True
```

Status values and protector types are illustrative. A VM without BitLocker enabled will show `Off` and a different volume status, which is a valid lab result to record.

## Technical Explanation

BitLocker encrypts an entire volume using AES in XTS mode, with 128-bit or 256-bit keys. The volume key never leaves the machine in plaintext during normal operation. It is wrapped by one or more key protectors. A protector can be a TPM, a numeric recovery password, a USB key, or a passphrase.

When BitLocker uses a TPM protector, the TPM seals the volume key to a set of platform configuration register values. During boot, firmware and the bootloader measure components into those registers. If the values match the sealed state, the TPM releases the key and the volume unlocks transparently. If the values differ, for example after a firmware update or bootloader change, BitLocker enters recovery mode and asks for the recovery password.

A recovery password protector is essential for recovery but sensitive. Anyone with the recovery password can unlock the volume, so policy should store it in a protected location such as Active Directory, Microsoft Entra ID, or a managed password vault. Printing it to a screen or saving it in a text file undermines the protection.

Secure Boot complements BitLocker by verifying that the bootloader is trusted before it runs. Without Secure Boot, a malicious bootloader could capture the volume key when the TPM releases it. This is why BitLocker deployment guidance requires UEFI Secure Boot and a measured boot path.

## Security Analysis

BitLocker protects data at rest. A stolen laptop or a decommissioned drive is unreadable without the key. This is a strong control against physical theft, provided the key protectors and recovery material are managed well.

The main operational risk is recovery mode. Too many changes to firmware or boot configuration cause repeated recovery prompts, which push users to disable encryption or write down recovery keys insecurely. A good deployment tests firmware updates and suspends BitLocker for planned changes. In a lab, restoring a checkpoint is safer than entering a real recovery key.

Auditing looks for volumes with ProtectionStatus Off, missing TPM protectors, or recovery keys stored in unsafe locations. Group Policy should require encryption, define recovery key storage, and control the allowed encryption method. A volume that is encrypted but not protected is a finding because the key is not sealed.

Detection uses the BitLocker operational event log, which records unlocking, locking, and recovery events. A sudden recovery event may indicate boot tampering. Mitigation is to keep firmware current, maintain Secure Boot, and review recovery key access. A limitation is that BitLocker does not protect data while the system is running and the volume is unlocked, so access control and endpoint detection remain necessary.

## Verification

- `Get-BitLockerVolume C:` reports ProtectionStatus On on the system volume in a correctly configured VM.
- `Confirm-SecureBootUEFI` returns True and `Get-TPM` reports TpmReady True.
- `Get-BitLockerVolume` lists a TPM protector and a recovery password protector.
- `manage-bde -status C:` agrees with the PowerShell output.
- The summary script prints protector types only and no key material.
- The first and last status readings are identical, proving no protector changed.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Get-BitLockerVolume` reports Off | BitLocker is not enabled in the VM | Record the result and inspect a different encrypted volume, or enable BitLocker only in the VM |
| TPM is not ready | Virtual TPM missing or not initialised | Add a vTPM in the hypervisor and reboot |
| Secure Boot check returns False | Firmware setting is off | Enable Secure Boot in the VM settings |
| VM asks for a recovery key after a change | Boot measurements changed | Restore the `bitlocker-clean` checkpoint rather than entering a real key |
| Protector list shows only a password | TPM protector not added | Note the finding; do not add a protector during this read-only lab |
| Access denied on the cmdlets | PowerShell is not elevated | Start PowerShell with Run as Administrator |

## Cleanup

1. Delete the summary script with `Remove-Item bitlocker-summary.ps1`.
2. Delete any exported policy report with `Remove-Item C:\Lab\gpo.html` if you created one.
3. Confirm with `Get-BitLockerVolume` that protection status and protectors are unchanged.
4. Close PowerShell and shut down `bitlocker-vm`.
5. Restore the `bitlocker-clean` checkpoint if the environment will be reused.

## Review Questions

1. What is a key protector and how does a TPM protector work?
2. Why do firmware changes sometimes trigger BitLocker recovery mode?
3. Why must recovery keys be stored in a protected location?
4. How does Secure Boot support BitLocker security?
5. What data does BitLocker not protect while the system is running?

## References

- [BitLocker overview — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-overview), current. Accessed 2026-11-25.
- [BitLocker key protectors — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-key-protectors), current. Accessed 2026-11-25.
- [Get-BitLockerVolume — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/bitlocker/get-bitlockervolume), current. Accessed 2026-11-25.
- [manage-bde status — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde-status), current. Accessed 2026-11-25.
- [BitLocker and TPM — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/information-protection/tpm/tpm-and-bitlocker), current. Accessed 2026-11-25.
- [TPM 2.0 Library Specification — Trusted Computing Group](https://trustedcomputinggroup.org/resource/tpm-library-specification/), version 2.0. Accessed 2026-11-25.
- [NIST SP 800-111, Guide to Storage Encryption Technologies — NIST](https://doi.org/10.6028/NIST.SP.800-111), 2007. Accessed 2026-11-25.
