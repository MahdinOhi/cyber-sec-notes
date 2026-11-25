---
title: BitLocker Lab
aliases:
  - BitLocker Configuration Lab
  - Volume Encryption Exercise
tags:
  - operating-system-security
  - windows-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# BitLocker Lab

> [!info]+ Key idea
>
> BitLocker encrypts a volume so that data remains unreadable if the disk is removed. In this lab you enable BitLocker on a disposable data volume inside a VM, inspect protector state with PowerShell and `manage-bde`, record the recovery password safely, and decrypt the volume during cleanup.

## Title and Objective

This lab is titled "Enabling and inspecting BitLocker on a data volume". Its objective is to show the relationship between the encrypted volume, its key protectors, and the recovery material. You will use a password protector rather than depending on a physical TPM, inspect the volume state, and explain how TPM plus Secure Boot changes the protection model.

By the end of this lab you will be able to:

1. Explain what BitLocker protects and what it does not protect.
2. Create a data volume and enable BitLocker with a password protector in a VM.
3. Read volume status and key protector details with `Get-BitLockerVolume` and `manage-bde`.
4. Describe the role of a recovery password and why it must be stored safely.
5. Explain TPM, Secure Boot, and measured boot in the BitLocker chain.

The theory behind this lab is in [[BitLocker-OS]], [[TPM-Integration-Windows]], [[Secure-Boot-Windows-OS]], and [[Measured-Boot]].

## Difficulty

Advanced. Encryption changes carry a real risk of data loss, so the lab uses a disposable VM with generated test data only.

## Learning Outcomes

After this lab you can enable and decrypt a BitLocker data volume, interpret protector state, explain the difference between a TPM protector and a password protector, and list the operational safeguards needed before enabling encryption on a real device.

## Prerequisites

- A Windows 11 or Windows Server 2022 evaluation VM with snapshot support.
- A second virtual disk attached as `D:` containing only generated test data.
- PowerShell running as Administrator inside the VM.
- Written approval from the lab owner that the VM is disposable.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `Get-BitLockerVolume` | Show encryption status and protectors | `Get-Command Get-BitLockerVolume` |
| `Enable-BitLocker` | Turn on encryption for a volume | `Get-Help Enable-BitLocker` |
| `Disable-BitLocker` | Decrypt a volume | `Get-Help Disable-BitLocker` |
| `manage-bde` | Command-line BitLocker management | `manage-bde -status` |
| `Backup-BitLockerKeyProtector` | Back up a protector to Active Directory where available | `Get-Help Backup-BitLockerKeyProtector` |

All tools are built into supported Windows editions. Home editions may not include BitLocker.

## Lab Environment

> [!warning+] Irreversible if recovery material is lost
>
> Take a snapshot named `bitlocker-clean` before starting and store a copy of the recovery password outside the encrypted volume, for example in your lab report. Never enable BitLocker on the host or on a volume that contains data you cannot lose. Use only generated test files in the VM. All output shown is illustrative and was not generated in the writing environment; identifiers and recovery passwords are examples only.

Attach a new virtual disk to the VM, initialise it as `D:`, and create a test file before beginning.

## Initial Configuration

Prepare the data volume and confirm the baseline:

```powershell
# Purpose: confirm the data volume exists and record its initial state.
Get-Volume | Select-Object DriveLetter, FileSystemLabel, DriveType, SizeRemaining
Get-BitLockerVolume -MountPoint 'D:' |
    Select-Object MountPoint, ProtectionStatus, EncryptionPercentage, KeyProtector
Set-Content -Path 'D:\LabTest\sample.txt' -Value 'generated lab data only'
```

Create `D:\LabTest` first if it does not exist. The initial `ProtectionStatus` should be `Off`.

## Safety Requirements

- Use a disposable VM with a snapshot taken before encryption.
- Store the recovery password in your report, not on the encrypted volume.
- Do not enable BitLocker on the operating system volume in this lab.
- Do not use a real organisation password as the protector.
- Confirm decryption status during cleanup before deleting the snapshot.

## Step-by-Step Procedure

1. Confirm `D:` is a data volume with generated test data.
2. Record the initial `ProtectionStatus` and encryption percentage.
3. Create a secure string password for the protector inside the VM.
4. Enable BitLocker on `D:` with the password protector.
5. Poll `Get-BitLockerVolume` until encryption reaches one hundred percent. If the VM supports BitLocker hardware acceleration, encryption may be nearly instant.
6. Record the key protector identifier and type.
7. Read the recovery password with `manage-bde -protectors -get D:` and store it in the lab report.
8. Confirm the volume is accessible while unlocked and explain what happens after a restart.
9. Lock the volume with `manage-bde -lock D: -ForceDismount` and confirm access fails until unlocked.
10. Unlock with the recovery password, then decrypt during cleanup.

## Commands and Scripts

Enable encryption and inspect state:

```powershell
# Purpose: create a lab-only password protector and enable BitLocker on D:.
$labPassword = Read-Host -AsSecureString 'Enter lab protector password'
Enable-BitLocker -MountPoint 'D:' -PasswordProtector -Password $labPassword

# Purpose: wait for encryption to finish and show progress.
Get-BitLockerVolume -MountPoint 'D:' |
    Select-Object MountPoint, ProtectionStatus, EncryptionPercentage, KeyProtector

# Purpose: list protectors and the recovery password in the VM.
manage-bde -protectors -get D:
manage-bde -status D:
```

Lock and unlock the volume:

```powershell
# Purpose: lock the volume and confirm the data is unavailable.
manage-bde -lock D: -ForceDismount
Get-Volume -DriveLetter D -ErrorAction SilentlyContinue

# Purpose: unlock with the recorded recovery password.
$recovery = Read-Host -AsSecureString 'Enter recovery password'
Unlock-BitLocker -MountPoint 'D:' -RecoveryPassword $recovery
Get-Content -Path 'D:\LabTest\sample.txt'
```

## Expected Output

Illustrative protected volume status:

```text
MountPoint ProtectionStatus EncryptionPercentage KeyProtector
---------- ---------------- -------------------- ------------
D:         On               100                  {Password, RecoveryPassword}
```

Illustrative `manage-bde -protectors -get D:` output:

```text
BitLocker Drive Encryption: Configuration Tool
Volume D: [Label]

Password:
  ID: {5A9F2C10-7B3D-4E11-9A22-1C8D7E6F0B44}
  Password: Lab protector configured

Recovery Password:
  ID: {8C1D4E77-2A60-4B93-8F15-6D0E2C9A7B31}
  Key: 123456-789012-345678-901234-567890-123456-789012
```

The recovery key shown above is a fictional example. Real recovery passwords are sensitive and must be protected.

Illustrative locked state:

```text
Get-Volume : Cannot find drive with drive letter D
```

The drive disappears from the file system view while locked, which demonstrates that the data is not readable without a protector.

Illustrative unlock result:

```text
generated lab data only
```

## Technical Explanation

BitLocker encrypts an entire volume with a volume master key, which in turn protects the full volume encryption key. Key protectors unlock the volume master key. A protector can be a TPM, a password, a recovery password, a smart card, or a combination. The lab uses a password protector so it works in a VM without a virtual TPM.

A TPM protector stores the key in hardware and releases it only when platform measurements match expected values. Those measurements include firmware, Secure Boot policy, the bootloader, and boot configuration. Secure Boot verifies signatures before components run, and measured boot records hashes in platform configuration registers. Together they make it hard for bootkit malware to obtain the key.

A recovery password is a fallback that decrypts the volume master key without the TPM. It must be stored away from the encrypted device, for example in Active Directory, Azure AD, or a secure offline record. Losing both the normal protector and the recovery password means permanent data loss.

```mermaid
flowchart TD
    A["Full volume encryption key"] --> B["Encrypts data on volume"]
    C["Volume master key"] --> A
    D["TPM protector"] --> C
    E["Password protector"] --> C
    F["Recovery password"] --> C
    G["Secure Boot and PCR measurements"] --> D
```

## Security Analysis

BitLocker protects data at rest. It is valuable when a laptop is lost or a drive is removed, because the disk contains only ciphertext. It does not protect data while the system is running and the volume is unlocked. A malicious program with access to the running session can read files normally. It also does not protect against a compromised user account or weak sign-in credentials.

The TPM plus Secure Boot model adds boot integrity. If an attacker replaces the bootloader to capture the key, measurements change and the TPM refuses to release it. A password-only protector does not provide that guarantee, which is why production deployments prefer TPM with a PIN where the hardware supports it.

Operational risks are significant. Losing recovery material means unrecoverable data. Encryption during a live system change can take time and should be scheduled. Recovery passwords must not be stored on the same volume. Key protectors should be backed up to a managed location and audited. These considerations are why the lab uses a disposable volume.

## Verification

- Initial `ProtectionStatus` is `Off` and the generated test file is readable.
- After enabling, `ProtectionStatus` is `On` and encryption reaches one hundred percent.
- `manage-bde -protectors -get` lists a password and a recovery password protector.
- The recovery password is recorded in the lab report and not on `D:`.
- Locking the volume removes access to `D:`.
- Unlocking with the recovery password restores access to the test file.
- Decryption completes during cleanup and `ProtectionStatus` returns to `Off`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Enable-BitLocker` reports an unsupported edition | Windows Home or a server edition without BitLocker | Use a supported evaluation VM |
| Command asks for a TPM | `-TpmProtector` was used without a TPM | Use `-PasswordProtector` as shown |
| Encryption percentage stays low | Background encryption is still running | Wait and poll `Get-BitLockerVolume`; avoid rebooting mid-encryption |
| Lock command fails with a sharing violation | Files on `D:` are open | Close applications and retry with `-ForceDismount` |
| Unlock rejects the recovery password | Incorrect key or wrong volume | Copy the key exactly from the protector list and confirm the mount point |
| Data unreadable after cleanup | Protector material lost before decryption | Restore the `bitlocker-clean` snapshot |

## Cleanup

1. Confirm the recovery password is available in your report before decrypting.
2. Disable BitLocker on the data volume: `Disable-BitLocker -MountPoint 'D:'`.
3. Poll `Get-BitLockerVolume -MountPoint 'D:'` until `ProtectionStatus` is `Off` and encryption is zero percent.
4. Remove the test file and shut down the VM.
5. Restore the `bitlocker-clean` snapshot.

## Review Questions

1. What does BitLocker protect and what does it not protect?
2. What is the difference between a TPM protector and a password protector?
3. How do Secure Boot and PCR measurements support BitLocker?
4. Why must a recovery password be stored away from the encrypted volume?
5. What happens to data when both protector and recovery password are lost?
6. Why is a running unlocked volume still exposed to malicious software?

## References

- [BitLocker Overview — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/) — Microsoft, current. Accessed 2026-11-25.
- [Enable-BitLocker — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/bitlocker/enable-bitlocker) — Microsoft, current. Accessed 2026-11-25.
- [Get-BitLockerVolume — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/bitlocker/get-bitlockervolume) — Microsoft, current. Accessed 2026-11-25.
- [manage-bde — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde) — Microsoft, current. Accessed 2026-11-25.
- [TPM 2.0 specification — TCG](https://trustedcomputinggroup.org/resource/trusted-platform-module-2-0-library-specification/) — Trusted Computing Group, current. Accessed 2026-11-25.
- [Secure Boot — UEFI Forum](https://uefi.org/specs-and-errata) — UEFI Forum, current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, SC-28 Protection of Data at Rest](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-25.
