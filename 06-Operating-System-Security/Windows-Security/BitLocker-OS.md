---
title: BitLocker
aliases:
  - Windows BitLocker Drive Encryption
tags:
  - operating-system-security
  - windows-security
  - boot-security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# BitLocker

> [!info]+ Key idea
> BitLocker encrypts whole volumes so that data at rest is unreadable without a key, and it can seal that key to TPM measurements so the disk unlocks only when the boot state is trusted.

## 1. Fundamentals

BitLocker is full-volume encryption built into Windows. It encrypts all data on a volume, including the operating system, page file and temporary files. This protects data when a disk is stolen or when an attacker has offline access to the drive.

The encryption uses a volume master key, shortened to VMK, which encrypts the full volume encryption key, shortened to FVEK. The FVEK encrypts sectors on the disk. The VMK is itself protected by one or more key protectors. A key protector is the method used to release the VMK.

Common protectors include a TPM, a TPM plus PIN, a password, a USB key and a recovery key. On modern systems with a TPM, the VMK is sealed to PCR values that represent the boot state. If the boot chain changes unexpectedly, the TPM refuses to release the key.

BitLocker can encrypt the operating system volume, fixed data volumes and removable drives. Different modes suit different scenarios. Operating system volumes usually use TPM-based protection. Removable drives usually use a password or smart card.

> [!note]+ Encryption versus access control
> File permissions control who can read a file on a running system. BitLocker protects the disk when the system is off or when an attacker bypasses the operating system. Both are needed.

## 2. Technical Internals

BitLocker operates below the file system. The encryption driver sits in the storage stack and encrypts or decrypts data as it passes to and from the disk. A boot-critical component in the Windows loader handles encryption for the operating system volume before the full system starts.

The key hierarchy has several levels. The FVEK encrypts sector data. The VMK encrypts the FVEK. Key protectors encrypt the VMK. This hierarchy allows a protector to be changed without re-encrypting the entire disk. Changing a PIN, for example, only re-encrypts the VMK.

When the TPM protector is used, the TPM seals the VMK to a set of PCR values. PCR 7 reflects Secure Boot policy and keys. PCR 11 reflects boot components measured by the Windows loader. If any of those differ from the sealed values, key release fails. The system then prompts for the 48-digit recovery key.

A TPM plus PIN protector adds user presence. The TPM releases the VMK only when both the PCR values match and the correct PIN is entered. This protects against an attacker who can boot a modified machine but cannot obtain the PIN.

BitLocker supports used-space-only encryption for new drives, which is faster because free space does not need to be encrypted. Full encryption is used for drives that already contain data. An protector for a data volume can be a password or an automatic unlock key stored on the operating system volume.

Active Directory and Entra ID can store recovery keys and TPM owner information. Central storage prevents data loss when a user forgets a PIN. It also creates a sensitive repository that must be protected.

```mermaid
flowchart TD
    A["System powers on"] --> B["Firmware and loader measure boot into PCRs"]
    B --> C{"PCR values match sealed state"}
    C --> D["TPM releases VMK"]
    C --> E["Recovery key requested"]
    D --> F{"PIN protector present"}
    F --> G["Correct PIN entered"]
    F --> E
    G --> H["VMK decrypts FVEK"]
    H --> I["Volume unlocked and Windows starts"]
    E --> J["Recovery key decrypts VMK"]
    J --> I
```

The diagram shows the decision points. A change in boot state or a missing PIN leads to recovery, which is a security feature and an operational concern.

## 3. Security Analysis

BitLocker strongly protects against offline disk access. A stolen laptop without the recovery key cannot be read. It also protects against bootkits when sealed to PCR values, because a modified boot path prevents key release.

The main risk is key management. A recovery key stored in an unprotected location defeats the purpose. A lost recovery key means permanent data loss. Organizations must define storage, access control and recovery procedures before deployment.

A second risk is cold boot and DMA attacks. A running machine holds the encryption key in memory. An attacker with physical access may attempt to capture it through a memory dump or a peripheral device. Modern defences include memory encryption, kernel DMA protection and locking the screen.

A third risk is the evil maid scenario. An attacker with repeated physical access can modify hardware or firmware and capture a PIN. TPM plus PIN and Secure Boot reduce but do not eliminate this class of attack.

A fourth risk is operational disruption. Firmware updates, BIOS changes and hardware replacement alter PCR values and trigger recovery. Suspend BitLocker before planned maintenance and resume it afterwards.

> [!warning+] Recovery keys are privileged secrets
> Anyone with a recovery key can read the disk. Store keys in a protected directory service and audit access. Do not place them in unprotected documents or shared drives.

## 4. Practical Implementation

These commands inspect BitLocker. They are read-only.

```powershell
Get-BitLockerVolume | Select-Object MountPoint, VolumeType, ProtectionStatus, EncryptionMethod
```

Get-BitLockerVolume lists BitLocker volumes. Select-Object prints mount point, type, protection status and encryption method. Requires administrative privilege. No state changes.

```powershell
Get-BitLockerVolume -MountPoint 'C:' | Select-Object -ExpandProperty KeyProtector
```

Get-BitLockerVolume selects the system volume. Select-Object with ExpandProperty lists key protectors with their types and identifiers. This shows whether TPM, PIN or password protection is in use. Read only.

```powershell
manage-bde -status
```

The manage-bde command manages BitLocker. The status parameter displays encryption status for all volumes. Output includes protection status and key protector details. This command is read-only.

```powershell
Get-Tpm | Select-Object TpmPresent, TpmReady, TpmEnabled
```

Get-Tpm reports TPM state. Select-Object prints presence, readiness and enabled status. BitLocker TPM protection requires these to be healthy. Read only.

```powershell
Confirm-SecureBootUEFI
```

This reports Secure Boot state. Secure Boot affects PCR 7 and therefore BitLocker key release. No parameters are required.

```powershell
Get-Command Suspend-BitLocker -Syntax
```

Get-Command prints syntax for Suspend-BitLocker. Learn its parameters for planned maintenance. Do not suspend protection during this exercise.

> [!important]+ No suspension or key changes
> Do not suspend BitLocker, add protectors or print recovery keys in a production exercise. Practise in a disposable virtual machine with a saved recovery key.

## 5. Advanced Topics

BitLocker Network Unlock allows machines on a trusted network to unlock automatically at boot using a certificate and a network service. It reduces the need for PIN entry on servers while maintaining protection off the network.

Hardware-based encryption can offload AES operations to the storage device or processor. This improves performance and is enabled by default on compatible hardware. The security value depends on correct implementation of the encryption engine.

Researchers study TPM sniffing and cold boot attacks. A bus analyzer can capture TPM communications if the bus is exposed. Modern systems use encrypted buses and firmware protections. Physical security remains essential for high-value laptops.

BitLocker interacts with virtualization-based security measured boot. PCR values may include measurements from Secure Launch. Changing VBS settings can therefore trigger recovery. Coordinate boot security changes with BitLocker suspension.

For auditors, BitLocker status belongs in the baseline. [[Windows-Security-Config-Audit-PS]] collects protection status across hosts. A volume that is not protected should be flagged for data-at-rest risk.

## Summary

BitLocker encrypts whole volumes and releases keys through protectors such as TPM, PIN or recovery key. Sealing to PCR values ties key release to boot integrity. Key management and planned maintenance are the main operational challenges.

## Cross-Links

- [[Trusted-Boot-Windows]] explains PCR measurements.
- [[Secure-Boot-Windows-OS]] affects PCR 7.
- [[TPM-Integration-Windows]] covers TPM operations.
- Boot lab: `06-Operating-System-Security/Practical-Labs/Boot-Security/BitLocker-Inspection-Lab.md`.

## References

- [BitLocker overview](https://learn.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-overview) — Microsoft. 2026. Accessed 2026-11-25.
- [BitLocker countermeasures](https://learn.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-countermeasures) — Microsoft. 2026. Accessed 2026-11-25.
- [Get-BitLockerVolume](https://learn.microsoft.com/en-us/powershell/module/bitlocker/get-bitlockervolume) — Microsoft. 2026. Accessed 2026-11-25.
- [TPM and BitLocker](https://learn.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-drive-encryption) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
