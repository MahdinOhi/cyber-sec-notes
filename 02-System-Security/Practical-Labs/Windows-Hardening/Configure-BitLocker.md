---
title: Configure BitLocker
aliases:
  - BitLocker Data Drive Lab
  - BitLocker Recovery Key Lab
  - Windows Drive Encryption Lab
tags:
  - system-security
  - windows-hardening
  - encryption
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Configure BitLocker

> [!info]+ Key idea
>
> BitLocker encrypts a Windows volume so its data is unreadable if the disk is stolen, but losing the recovery key means losing the data permanently. This lab encrypts a practice data volume, stores a dummy recovery password safely, verifies protection, and removes it cleanly.

## Lab Title

Configure BitLocker on a Practice Data Volume in an Isolated Windows Virtual Machine.

## Objective

By the end of this lab you will be able to explain what BitLocker protects and what it does not, confirm that the Windows edition supports BitLocker, attach and prepare a practice data volume, enable BitLocker with a password and a recovery-password protector, back up the recovery password to a lab-only file, verify the protection state, and decrypt and remove the volume safely.

## Difficulty Level

Advanced. Encryption changes the structure of a volume and can cause permanent data loss if recovery material is mishandled, so you must follow the safety steps exactly.

## Required Knowledge

Disk encryption converts data into unreadable form using a key, so that someone with physical access to the disk cannot read it without authentication. BitLocker is Microsoft's full-volume encryption feature. A protector is the mechanism that unlocks the volume, such as a password, a TPM (Trusted Platform Module, a hardware chip that stores keys), or a recovery password. A recovery password is a long numeric key used when normal unlock fails. This lab encrypts a data volume only; the operating-system volume, TPM requirements, key escrow, and enterprise recovery are covered in [[Endpoint-Disk-Encryption]], while the underlying encryption concepts are in [[Disk-Encryption]]. Read both first, and also [[Backup-Security]] for why recovery material must be stored carefully.

## Required Tools

- VirtualBox or VMware Workstation Player with the ability to attach a small virtual disk (for example 5 GB) to the VM.
- A Windows 11 Pro, Enterprise, or Education evaluation VM on a host-only network. BitLocker is not available on Windows 11 Home, so confirm the edition before starting.
- A snapshot named `pre-bitlocker` taken before attaching or encrypting any disk.
- An elevated PowerShell terminal with `Get-BitLockerVolume`, `Enable-BitLocker`, `Add-BitLockerKeyProtector`, `Backup-BitLockerKeyProtector`, and `Disable-BitLocker`.
- Dummy password: `Lab-Only-Password-123`.

## Lab Environment

Use one isolated Windows VM on `192.168.56.0/24`. Attach a new, empty virtual disk to serve as the data volume so the operating system is never at risk. All passwords and recovery files are dummy and stay inside the lab. Take the snapshot before attaching the disk. Because encryption can make data unrecoverable, never point these commands at a volume that contains real files.

## Network and System Architecture

The diagram shows the data volume, its protectors, and where the recovery password is stored. The operating-system volume is deliberately outside the scope of this lab.

```mermaid
flowchart TD
    OS["C: operating system volume (not encrypted here)"]
    DATA["D: practice data volume"]
    PASS["Password protector (dummy)"]
    REC["Recovery password protector"]
    BACKUP["Encrypted backup file in lab folder"]
    SNAP["Snapshot: pre-bitlocker"]
    DATA --- PASS
    DATA --- REC
    REC --> BACKUP
    OS --- SNAP
```

The recovery-password path in the diagram is the most important part: without that file or the password, the encrypted volume cannot be unlocked.

## Safety Requirements

> [!warning]+ Recovery key warning
>
> If you lose both the password and the recovery password, the data on the volume is permanently unreadable. Store the recovery password in a lab-only file before you begin testing, and never use a real volume or real data. This lab encrypts an empty practice disk, so the risk is limited, but the habit matters.

Do not encrypt the operating-system volume in this lab; that may require TPM or a startup PIN and can lock you out of the VM. Work only on the isolated VM. Confirm the target drive letter twice before enabling encryption. The snapshot is the rollback path, but note that decrypting is also required to return the disk to a usable state.

## Initial System State

Confirm the edition and that BitLocker cmdlets are present:

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, OsBuildNumber
Get-Command -Module BitLocker | Select-Object Name | Format-Table -AutoSize
Get-BitLockerVolume | Select-Object MountPoint, ProtectionStatus
```

`Get-ComputerInfo` shows the edition; BitLocker requires Pro, Enterprise, or Education. `Get-Command -Module BitLocker` lists available cmdlets. `Get-BitLockerVolume` shows current volumes and their protection state, which should be off. Verification: you must see BitLocker cmdlets before continuing.

## Step-by-Step Procedure

1. Attach a small empty virtual disk to the VM in the hypervisor and start the VM.
2. Initialise the disk, create a simple volume, and assign it the letter D:.
3. Create a lab-only folder and prepare a recovery-password file path.
4. Enable BitLocker on D: with a password protector.
5. Add a recovery-password protector and back it up to a file in the lab folder.
6. Confirm the recovery file exists and record its ID, without sharing it outside the lab.
7. Check the protection state and encryption progress with `Get-BitLockerVolume`.
8. Lock and unlock the volume using the password to prove the protector works.
9. Decrypt the volume, remove it, and restore the snapshot.

## Commands and Scripts

```powershell
# Purpose: initialise the new disk and create a simple volume on D:.
Get-Disk | Where-Object { $_.PartitionStyle -eq 'RAW' } |
  Initialize-Disk -PartitionStyle GPT -PassThru |
  New-Partition -AssignDriveLetter -UseMaximumSize |
  Format-Volume -FileSystem NTFS -Confirm:$false
```

This pipeline finds an uninitialised disk, initialises it with GPT, creates a partition, and formats it as NTFS. Each cmdlet requires elevated privileges. Warning: confirm only the new empty disk matches the RAW filter; if an existing disk appears, stop and check in the hypervisor before continuing. Verification: `Get-Volume` should show a new drive, likely D:.

```powershell
# Purpose: prepare a lab-only folder for the recovery password.
New-Item -ItemType Directory -Path 'C:\LabRecovery' -Force
```

`New-Item` creates a directory; `-Force` avoids an error if it already exists. This folder holds only dummy recovery material. Use a different path if D: is not the data volume on your VM.

```powershell
# Purpose: enable BitLocker with a password protector on the data volume.
$pwd = ConvertTo-SecureString 'Lab-Only-Password-123' -AsPlainText -Force
Enable-BitLocker -MountPoint 'D:' -PasswordProtector -Password $pwd -EncryptionMethod XtsAes256 -UsedSpaceOnly
```

`Enable-BitLocker` starts encryption. `-MountPoint` selects the volume, `-PasswordProtector` selects password unlocking, `-Password` supplies the dummy password, `-EncryptionMethod XtsAes256` chooses a strong AES mode, and `-UsedSpaceOnly` speeds up the lab by encrypting only used space. Elevated privileges are required. `# Example output on Windows 11 23H2 (illustrative): a volume object with ProtectionStatus Off until encryption completes.` Warning: verify the drive letter before running.

```powershell
# Purpose: add a recovery-password protector and back it up.
$protector = Add-BitLockerKeyProtector -MountPoint 'D:' -RecoveryPasswordProtector
Backup-BitLockerKeyProtector -MountPoint 'D:' -KeyProtectorId $protector.KeyProtectorId `
  -RecoveryPasswordPath 'C:\LabRecovery\D-recovery.txt'
Get-Content 'C:\LabRecovery\D-recovery.txt'
```

`Add-BitLockerKeyProtector -RecoveryPasswordProtector` generates a numeric recovery password, and `Backup-BitLockerKeyProtector` writes it to a file. `Get-Content` displays it so you can confirm it was created. Treat the displayed value as sensitive even though it is lab-only; do not paste it into notes shared outside the lab. Verification: the file must exist and contain a recovery entry before you continue.

```powershell
# Purpose: verify protection state and encryption progress.
Get-BitLockerVolume -MountPoint 'D:' |
  Select-Object MountPoint, ProtectionStatus, EncryptionPercentage, KeyProtector
manage-bde -status D:
```

`Get-BitLockerVolume` reports whether protection is on and how far encryption has progressed. `manage-bde -status` is the classic command-line cross-check. ProtectionStatus should become `On` once encryption finishes. `# Example output on Windows 11 23H2 (illustrative): ProtectionStatus On, EncryptionPercentage 100.`

```powershell
# Purpose: prove the protector works by locking and unlocking the volume.
Lock-BitLocker -MountPoint 'D:' -ForceDismount
Unlock-BitLocker -MountPoint 'D:' -PasswordProtector -Password $pwd
Get-BitLockerVolume -MountPoint 'D:' | Select-Object MountPoint, ProtectionStatus, LockStatus
```

`Lock-BitLocker` removes the encryption key from memory so the volume is inaccessible; `-ForceDismount` closes open handles, so save any work first. `Unlock-BitLocker` restores access with the password protector. The final check should show the volume locked out or unlocked appropriately and protection on. Warning: do not lock the operating-system volume.

## Expected Output

BitLocker cmdlets are present on Pro or Enterprise editions. The new volume appears as D:, `Enable-BitLocker` begins encryption, and a recovery-password file is created under `C:\LabRecovery`. After encryption completes, `ProtectionStatus` reports On and `EncryptionPercentage` reaches 100. Locking makes the volume unavailable and unlocking with the dummy password restores it. Because encryption speed and output format vary by VM, use your own `Get-BitLockerVolume` output as evidence; quoted values are illustrative.

## Technical Explanation

Full-volume encryption protects data at rest, meaning when the disk is not running or the volume is locked. BitLocker uses AES (Advanced Encryption Standard) in XTS mode, which is designed for disk sectors. The encryption key is itself protected by one or more protectors. A password protector requires the user to supply a secret, while a TPM protector releases the key only when the boot environment looks trustworthy. This lab uses a password protector on a data drive to stay independent of TPM availability in the VM.

A recovery password is a separate, long key that unlocks the volume if the normal protector is unavailable, for example after a hardware change or forgotten password. Backing it up is part of the security design, not an afterthought: a recovery key that exists only on the encrypted volume is useless. In an organisation, these keys are stored in Active Directory, Microsoft Entra ID, or a dedicated key-management system with strict access control, which is the enterprise deployment topic in [[Endpoint-Disk-Encryption]]. The underlying cryptography and threat model are in [[Disk-Encryption]]; this lab deliberately does not repeat them.

Encryption protects against disk theft and offline access but not against an attacker who runs code while the volume is unlocked, nor against ransomware operating with the user's privileges. That limitation is important: encryption complements, rather than replaces, access control, patching, and endpoint detection. It also introduces operational risk, since losing keys causes data loss, which is why [[Backup-Security]] and tested recovery procedures matter.

## Verification Procedure

Confirm protection and that recovery material was actually stored:

```powershell
Get-BitLockerVolume -MountPoint 'D:' |
  Select-Object MountPoint, ProtectionStatus, EncryptionPercentage, LockStatus
Test-Path 'C:\LabRecovery\D-recovery.txt'
manage-bde -protectors -get D:
```

`ProtectionStatus` must be On once encryption finishes, `EncryptionPercentage` should reach 100, and the recovery file must exist. `manage-bde -protectors -get` lists the protectors on the volume so you can confirm both the password and recovery-password entries are present. If any check fails, correct it before cleanup; otherwise you would decrypt a volume whose recovery process was never validated.

## Common Errors

- Attempting BitLocker on Windows 11 Home, where the feature is unavailable.
- Encrypting the operating-system volume and then lacking TPM or a startup PIN, causing a boot problem.
- Forgetting to back up the recovery password before testing lock and unlock.
- Confusing drive letters and encrypting a volume with real data.
- Assuming encryption is complete immediately; `EncryptionPercentage` may take time to reach 100.

## Troubleshooting

If `Enable-BitLocker` reports that a compatible protector is required, check the edition and use `-PasswordProtector` on a data volume as shown. If the recovery backup fails, verify that the destination folder exists and that the path is writable. If the volume will not unlock, use the backed-up recovery password with `Unlock-BitLocker -MountPoint 'D:' -RecoveryPassword` and the numeric value from your lab file. If encryption appears stuck, check `manage-bde -status` and allow more time. If anything cannot be resolved, restore the snapshot, which returns the VM to its pre-disk state.

## Security Observations

Encryption is a strong control against physical theft and offline attacks but does not protect a running, unlocked system. Its effectiveness depends entirely on key management: a strong password, a securely stored recovery key, and a tested recovery process. The main trade-off is operational complexity. Lost keys mean lost data, and recovery procedures that are never tested tend to fail when needed. This is why enterprise guidance pairs encryption with policy, escrow, and audits, as described in [[Endpoint-Disk-Encryption]] and [[Security-Policies-and-Procedures]]. Record in your notes what the lab proved and what it did not: it showed a data volume can be encrypted and unlocked, not that an enterprise key-recovery workflow works.

## Cleanup Procedure

Decrypt the volume, remove the virtual disk, and restore the snapshot:

```powershell
Disable-BitLocker -MountPoint 'D:'
Get-BitLockerVolume -MountPoint 'D:' | Select-Object MountPoint, ProtectionStatus, EncryptionPercentage
Remove-Item 'C:\LabRecovery\D-recovery.txt' -ErrorAction SilentlyContinue
```

`Disable-BitLocker` begins decryption; wait until `EncryptionPercentage` reaches 0 and `ProtectionStatus` reports Off before removing the disk. Do not skip this, because removing an encrypted virtual disk with unbacked recovery material is a data-loss exercise. In the hypervisor, detach and delete the practice virtual disk. Then shut down the VM and restore the `pre-bitlocker` snapshot, which removes the disk configuration, the lab folder, and any BitLocker metadata. Do not leave encrypted volumes or recovery files behind.

## Questions

1. What does full-volume encryption protect against, and what does it not protect against?
2. Why is a recovery-password backup essential?
3. What is the difference between a password protector and a TPM protector?
4. Why does this lab use a data volume rather than the operating-system volume?
5. What is the main operational risk introduced by encryption?

## References

- [Microsoft Learn: BitLocker overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: Enable-BitLocker](https://learn.microsoft.com/en-us/powershell/module/bitlocker/enable-bitlocker) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: BitLocker recovery keys](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/bitlocker-recovery-guide-plan) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: manage-bde](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde) — Microsoft. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
