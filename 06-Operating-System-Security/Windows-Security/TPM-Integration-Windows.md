---
title: TPM Integration on Windows
aliases:
  - Windows TPM 2.0
tags:
  - operating-system-security
  - windows-security
  - boot-security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TPM Integration on Windows

> [!info]+ Key idea
> The Trusted Platform Module is a dedicated hardware security chip that Windows uses for measured boot, key sealing, attestation and protection of authentication material.

## 1. Fundamentals

A Trusted Platform Module, shortened to TPM, is a separate security processor on the motherboard or implemented in firmware. It provides cryptographic functions and protected storage that the main processor cannot access directly.

Windows uses the TPM for several purposes. Measured boot stores hashes of boot components in Platform Configuration Registers. BitLocker seals volume keys to those measurements. Windows Hello uses the TPM to protect keys. Attestation produces signed evidence of platform state.

The current specification is TPM 2.0. It supports algorithms such as SHA-256, RSA and ECC, and it separates ownership from platform authority. Legacy TPM 1.2 hardware uses SHA-1 and is being retired. Verify current platform requirements from Microsoft documentation before planning deployment.

A TPM is not a general-purpose cryptographic accelerator. Its strength is isolation and protected key storage. A key generated inside the TPM can be created so that it never leaves in plaintext. Operations using the key happen inside the chip.

> [!note]+ TPM versus Secure Boot
> Secure Boot verifies signatures and blocks untrusted code. The TPM records measurements and protects keys. A system can use one without the other, but combining them gives stronger protection.

## 2. Technical Internals

Platform Configuration Registers, shortened to PCRs, are the TPM's measurement registers. A PCR is updated through an extend operation. The new value is the hash of the old value concatenated with the new measurement. Because extend is one-way and order-dependent, the final value represents the sequence of measurements.

Windows uses specific PCRs for boot components. PCR 0 covers firmware, PCR 1 covers platform configuration, PCR 2 covers option ROM code, PCR 4 covers the boot manager, PCR 5 covers partition data, and PCR 7 covers Secure Boot policy and keys. PCR 11 holds measurements made by the Windows loader for the kernel and boot drivers.

Sealing binds data to a set of PCR values. The TPM encrypts the data with a key that is released only when the current PCR values match. BitLocker uses this to release the volume master key. Any change in the measured boot path prevents release.

Attestation uses a quote. The TPM signs the current PCR values with an attestation key. A verifier checks the signature and compares the values with expected measurements. The verifier never needs physical access to the machine.

The TPM has a hierarchy of keys. The Storage Root Key protects other keys. Endorsement Keys are used for attestation and are unique to each TPM. Windows creates additional keys for specific features. Ownership and access are controlled by authorization values and policies.

Windows Hello for Business can create a key pair in the TPM. The private key never leaves the chip. Authentication uses a signature from that key, which resists phishing and replay because the key is bound to the device.

```mermaid
flowchart TD
    A["Boot component loaded"] --> B["Hash computed by firmware or loader"]
    B --> C["TPM PCR extended with hash"]
    C --> D["PCR values represent boot state"]
    D --> E{"BitLocker PCR profile matches"}
    E --> F["Volume key released"]
    E --> G["Recovery key requested"]
    D --> H["TPM quote signed"]
    H --> I["Remote verifier checks signature"]
    I --> J["Attestation decision"]
```

The diagram shows the two main consumers of PCR values: local key release and remote verification.

## 3. Security Analysis

The TPM protects secrets from software running on the main processor. Even kernel malware cannot read a key stored inside the TPM. This makes it valuable for disk encryption and authentication.

The main limitation is physical trust. An attacker with physical access and specialized equipment may attack the bus between the processor and TPM. Modern designs use encrypted buses and integrate the TPM more tightly. Physical security remains necessary.

A second limitation is measurement quality. A signed but vulnerable component can be measured and still allowed. PCR values record what ran, not whether it is safe. Revocation and policy are needed to act on the evidence.

A third limitation is availability. Clearing the TPM or changing boot configuration breaks sealed keys. BitLocker then asks for recovery. Organizations must manage TPM ownership changes carefully.

> [!warning+] Clearing the TPM is destructive
> Clearing TPM ownership invalidates sealed keys. Ensure BitLocker recovery keys are available before any TPM maintenance.

## 4. Practical Implementation

These commands inspect TPM state. They are read-only.

```powershell
Get-Tpm | Select-Object TpmPresent, TpmReady, TpmEnabled, TpmActivated, TpmOwned, ManufacturerId
```

Get-Tpm reports TPM status. Select-Object prints presence, readiness, enabled, activated and ownership states plus manufacturer. Requires administrative privilege in some configurations. No state changes.

```powershell
Get-Tpm | Select-Object -ExpandProperty ManufacturerId
```

This prints the manufacturer identifier as a numeric value. It helps identify the TPM vendor. Read only.

```powershell
Get-CimInstance -ClassName Win32_TPM -Namespace root\CIMV2\Security\MicrosoftTpm |
    Select-Object ManufacturerName, ProtocolVersion, Version
```

Get-CimInstance queries the TPM class in a security namespace. The Namespace parameter selects the WMI path. Select-Object prints vendor name and specification versions. This is read-only.

```powershell
Get-BitLockerVolume -MountPoint 'C:' | Select-Object -ExpandProperty KeyProtector
```

Get-BitLockerVolume reads the system volume. Select-Object lists protectors. A TPM protector indicates that key release depends on PCR values. Requires administrative privilege.

```powershell
Get-Command Get-Tpm -Syntax
```

Get-Command prints syntax for Get-Tpm so you can confirm parameters before scripting.

```powershell
tpmtool getdeviceinformation
```

The tpmtool command queries TPM details. The getdeviceinformation parameter reports specification version and properties. It is read-only and available on supported builds.

> [!important]+ No TPM changes
> Do not run Clear-Tpm, Disable-Tpm or ownership commands in this exercise. They can render encrypted volumes unrecoverable.

## 5. Advanced Topics

TPM 2.0 supports multiple hierarchies and authorization policies. A policy can require a combination of conditions, such as a PCR value and a password, before a key is used. This supports sophisticated key management scenarios.

Direct Anonymous Attestation allows a TPM to prove membership in a group without revealing a unique identifier. It protects privacy in remote attestation. Windows uses related mechanisms for device health attestation.

Firmware TPM implementations run in a protected firmware environment rather than a discrete chip. They reduce cost but change the physical threat model. Verify the implementation type when assessing platform security.

Researchers examine TPM reset attacks. If PCR values can be reset without restarting the platform, a measured boot can be bypassed. Proper platform firmware design prevents this. Firmware updates are the mitigation.

For defenders, TPM health belongs in the baseline. [[Trusted-Boot-Windows]] explains how measurements interact with BitLocker, and [[Windows-Security-Config-Audit-PS]] collects the state across hosts.

## Summary

The TPM provides PCR measurements, key sealing, attestation and protected key storage. Windows uses it for BitLocker, Windows Hello and measured boot. PCR values represent the boot sequence, and sealing ties key release to those values. Physical access and measurement quality are the main limits.

## Cross-Links

- [[Trusted-Boot-Windows]] explains PCR chains.
- [[BitLocker-OS]] consumes sealed keys.
- [[Secure-Boot-Windows-OS]] affects PCR 7.
- Boot theory: `06-Operating-System-Security/Boot-Security/TPM-2.0.md`.

## References

- [TPM overview](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/trusted-platform-module) — Microsoft. 2026. Accessed 2026-11-25.
- [TPM 2.0 library specification](https://trustedcomputinggroup.org/resource/tpm-library-specification/) — Trusted Computing Group. 2021. Accessed 2026-11-25.
- [Get-Tpm cmdlet](https://learn.microsoft.com/en-us/powershell/module/trustedplatformmodule/get-tpm) — Microsoft. 2026. Accessed 2026-11-25.
- [Platform Configuration Registers](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/trusted-platform-module) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
