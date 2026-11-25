---
title: Trusted Boot on Windows
aliases:
  - Windows Trusted Boot
  - Windows Measured Boot
tags:
  - operating-system-security
  - windows-security
  - boot-security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Trusted Boot on Windows

> [!info]+ Key idea
> Trusted Boot combines signature verification during startup with TPM measurements of boot components, so Windows can both block untrusted code and produce evidence of exactly what loaded.

## 1. Fundamentals

Trusted Boot is the combination of Secure Boot and measured boot. Secure Boot prevents unsigned or revoked components from loading. Measured Boot records cryptographic hashes of boot components into the Trusted Platform Module, shortened to TPM.

A measurement is a hash of a component such as firmware, the boot manager or a driver. Measurements are stored in Platform Configuration Registers, shortened to PCRs, inside the TPM. A PCR cannot be set to an arbitrary value. It is extended by hashing the old value together with the new measurement. This creates a chain where the final value reflects the entire sequence.

The recorded values can be used for two purposes. BitLocker can seal the disk encryption key so it is released only when PCR values match a trusted state. A remote verifier can compare a signed quote of the PCR values with expected values to decide whether a machine is healthy. This second process is called attestation.

Trusted Boot does not stop all malware. It produces evidence and enforces key release conditions. A boot component that is legitimately signed but vulnerable can be measured and recorded without being blocked. Its hash will appear in the PCR values.

> [!note]+ Extend is not overwrite
> A PCR is updated by hashing the existing value with the new measurement. The order of measurements matters. Changing one early measurement changes every later PCR value.

## 2. Technical Internals

The boot chain begins in firmware. Each component that runs before the operating system is measured into PCRs. UEFI firmware measures its modules and boot variables. The Windows Boot Manager measures the loader. The loader measures the kernel, boot drivers and early configuration.

Common PCR usage includes PCR 0 for firmware, PCR 1 for platform configuration, PCR 2 for option ROM code, PCR 4 for the boot manager, PCR 5 for partition tables and PCR 7 for Secure Boot policy and keys. PCR 11 is used by BitLocker and Windows for boot integrity measurements including the kernel and drivers.

BitLocker uses these registers for key protection. The volume master key is encrypted with a key that is sealed to a set of PCR values. If the boot state changes, such as when a bootkit replaces the loader, the TPM refuses to release the key and the machine asks for a recovery key.

Windows maintains a boot log that records measurements and driver loads. Analysts can inspect it with the Windows Event Viewer or with system information tools. It helps explain why a machine requested BitLocker recovery.

Secure Boot and measured boot are independent but complementary. Secure Boot can be disabled while measurement still occurs, and measurement occurs even when Secure Boot is enabled. BitLocker can combine both by sealing to PCR 7, which reflects Secure Boot state.

```mermaid
flowchart TD
    A["Firmware measures itself into PCR 0"] --> B["Boot Manager measured into PCR 4"]
    B --> C["Secure Boot policy measured into PCR 7"]
    C --> D["Kernel and drivers measured into PCR 11"]
    D --> E["PCR values represent boot state"]
    E --> F{"BitLocker seal matches"}
    F --> G["Volume master key released"]
    F --> H["Recovery key required"]
    E --> I["TPM quote sent to verifier"]
    I --> J["Attestation decision"]
```

The diagram shows two consumers of the same measurements. Local key release protects data at rest. Remote attestation supports conditional access policies.

## 3. Security Analysis

Trusted Boot addresses threats that persistence malware uses. A bootkit that modifies the boot path changes measurements and prevents key release. A malicious driver loaded early changes PCR 11. Evidence of the change survives even if the malware later removes itself.

The main limitation is that measurement is not prevention. A signed but malicious or vulnerable component can be measured and allowed. Revocation through dbx is needed to block it. See [[Secure-Boot-Windows-OS]].

A second limitation is fragility. Hardware changes, firmware updates and boot configuration changes alter PCR values. BitLocker then asks for a recovery key. Organizations must plan recovery key access and manage PCR profiles. Suspend BitLocker before planned firmware changes.

A third limitation is attestation complexity. A verifier needs a trusted reference value for each hardware and firmware configuration. Managing those values at scale is difficult. Windows uses specific PCRs and signed quotes to reduce the problem.

> [!warning+] Recovery planning
> A machine that seals its key to boot measurements will request a recovery key after certain hardware changes. Store recovery keys in a location that is available to authorized users but not to attackers.

## 4. Practical Implementation

These commands inspect boot and TPM state. They are read-only.

```powershell
Get-Tpm | Select-Object TpmPresent, TpmReady, TpmEnabled, TpmActivated, ManufacturerId
```

Get-Tpm reports TPM status. Select-Object prints presence, readiness, enabled and activated states and manufacturer. This is the first check for measured boot capability. Requires administrative privilege in some configurations.

```powershell
Confirm-SecureBootUEFI
```

Confirm-SecureBootUEFI reports whether Secure Boot is active. Trusted Boot combines this state with TPM measurements. No parameters are used.

```powershell
Get-BitLockerVolume -MountPoint 'C:' | Select-Object MountPoint, ProtectionStatus, KeyProtector
```

Get-BitLockerVolume reads BitLocker state. MountPoint selects the system volume. Select-Object prints protection status and key protectors. A TPM protector indicates that boot measurements are part of key release. Requires administrative privilege.

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-Kernel-Boot/Operational' -MaxEvents 10 |
    Select-Object TimeCreated, Id, Message
```

Get-WinEvent reads the kernel boot operational log. MaxEvents limits output. This is a read-only view of boot-related events.

```powershell
Get-Command Get-Tpm -Syntax
```

Get-Command prints syntax for Get-Tpm so you can confirm parameters before scripting.

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Manufacturer, Model
```

Get-CimInstance reads hardware facts. Select-Object prints manufacturer and model. These influence which PCR profile and firmware behaviour to expect.

> [!important]+ No TPM changes
> Do not clear, disable or change TPM ownership in this exercise. Doing so can make BitLocker volumes unrecoverable. Use a disposable lab machine with a saved recovery key.

## 5. Advanced Topics

Remote attestation lets a service verify the boot state before granting access. Windows supports health attestation through services that evaluate a signed TPM quote. Conditional access policies can require a compliant boot state. This connects device health to identity decisions.

System Guard Secure Launch uses the processor and TPM to establish a measured environment before the operating system kernel starts. It is designed to protect against firmware-level attacks. It requires compatible hardware and is a specialized feature beyond basic Secure Boot.

Researchers study PCR prediction. If an attacker can predict the expected PCR values, they might obtain keys without a genuine trusted boot. TPM design and secure boot policy make this difficult, but implementation flaws have been demonstrated in specific devices. Firmware updates are the main mitigation.

For defenders, boot state belongs in the baseline and in monitoring. A host that changes Secure Boot state or TPM readiness should be investigated. [[Windows-Security-Config-Audit-PS]] collects these values at scale.

## Summary

Trusted Boot combines Secure Boot prevention with TPM measurement. PCRs record the boot chain and can seal BitLocker keys or support remote attestation. Measurement is evidence, not prevention, and hardware changes can trigger recovery. Recovery planning is essential.

## Cross-Links

- [[Secure-Boot-Windows-OS]] provides signature verification.
- [[BitLocker-OS]] consumes PCR values for key release.
- [[TPM-Integration-Windows]] explains TPM operations.
- Boot theory: `06-Operating-System-Security/Boot-Security/Measured-Boot.md`.

## References

- [Trusted Boot](https://learn.microsoft.com/en-us/windows/security/hardware-security/boot/trusted-boot) — Microsoft. 2026. Accessed 2026-11-25.
- [Measured Boot](https://learn.microsoft.com/en-us/windows/security/hardware-security/boot/measured-boot) — Microsoft. 2026. Accessed 2026-11-25.
- [TPM 2.0 specification](https://trustedcomputinggroup.org/resource/tpm-library-specification/) — Trusted Computing Group. 2021. Accessed 2026-11-25.
- [Get-Tpm cmdlet](https://learn.microsoft.com/en-us/powershell/module/trustedplatformmodule/get-tpm) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
