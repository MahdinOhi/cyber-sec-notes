---
title: TPM 2.0
aliases:
  - Trusted Platform Module 2.0
tags:
  - operating-system-security
  - boot-security
  - tpm
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TPM 2.0

Trusted Platform Module 2.0 is a hardware security chip that provides cryptographic storage, measurement, and attestation services. It is a standard defined by the Trusted Computing Group.

> [!info]+ Key idea
>
> A TPM is a small, isolated computer that protects keys and records boot measurements. Software cannot read protected keys or forge measurement records, which makes it a hardware root of trust for storage and measurement.

## 1. Fundamentals: What a TPM is

A TPM is a dedicated chip on the motherboard or a firmware-based implementation that provides security functions. It generates and stores cryptographic keys, performs hashing and encryption, and records measurements in Platform Configuration Registers. Its isolation means that a compromised operating system cannot directly read its secrets or change its records. The operating system can send commands, but the TPM enforces its own rules about what those commands may do. This is why it is described as a root of trust rather than just a secure storage device. See [[TPM-Architecture]].

TPM 2.0 is the current major version. It replaced TPM 1.2 with a more flexible design, including multiple hash algorithms and more key types. Most modern systems ship with TPM 2.0, either as a discrete chip or integrated into the chipset. Some firmware implements the TPM in an isolated processor environment rather than a separate chip. These forms expose the same interfaces to software. See [[Platform-Configuration-Registers]].

> [!note]+ Terminology
>
> "PCR" means Platform Configuration Register. "Endorsement Key" is a unique identity key fused into the TPM. "Sealing" means protecting a key so it is released only under specified conditions. "Attestation" means signing a report of the TPM's state.

### 1.1 What the TPM does

The TPM provides three main services. It records measurements through PCR extend operations. It protects keys by generating them inside the chip and never exposing private material. It can sign attestation reports using a unique identity key. It also provides random number generation. Together these functions support measured boot, disk encryption, and remote attestation without exposing secrets to the operating system. See [[TPM-Measurements]] and [[TPM-Attestation]].

### 1.2 What the TPM does not do

The TPM does not verify signatures on boot components. That is the job of firmware and bootloaders. Confusing the two roles leads to incorrect expectations about what a TPM provides. It does not block malware. It does not encrypt disks by itself. It provides primitives that other software uses. The security of a system depends on how those primitives are combined. A well-configured TPM with a weak policy provides little protection. Confusing the TPM with a complete security solution leads to incorrect conclusions. See [[Secure-Boot-Architecture]].

### 1.3 Historical background

TPM 1.2 was standardised in the 2000s and used SHA-1. TPM 2.0 was published later and supports SHA-256 and other algorithms, with a more flexible command structure. Windows 11 requires TPM 2.0, which drove widespread adoption. See [[BitLocker-Integration]].

## 2. Technical internals: TPM functions

The flowchart below shows TPM services with node IDs and quoted labels.

```mermaid
flowchart TD
    A["TPM hardware starts"] --> B["Generate keys internally"]
    B --> C["Store keys in protected NVRAM"]
    C --> D["Receive measurement values"]
    D --> E["Extend values into PCRs"]
    E --> F["Seal keys to PCR policy"]
    F --> G["Release key only when policy matches"]
    G --> H["Sign attestation report with identity key"]
    H --> I["Verifier checks report"]
```

The TPM generates and stores keys, extends measurements into PCRs, seals keys to policies, releases keys when conditions match, and signs attestation reports. A verifier checks the report. See [[TPM-Attestation]].

### 2.1 Endorsement Key

The Endorsement Key is a unique key created or fused during manufacturing. It identifies the TPM without revealing the device user. Attestation protocols avoid using the Endorsement Key directly for every report, so repeated reports cannot be linked to one device by an observer. A certificate from the manufacturer can attest that a key belongs to a genuine TPM. The Endorsement Key is used indirectly to protect other keys. See [[TPM-Attestation]].

### 2.2 Key hierarchy

TPM 2.0 has a hierarchy of keys. The Storage Root Key protects other keys. Keys can be primary or derived. Attestation keys are created for specific reports. This structure limits exposure because private keys remain inside the TPM. Keys can be wrapped by a parent key and stored outside the chip in encrypted form. Only the TPM can unwrap them. See [[TPM-Architecture]].

### 2.3 Platform Configuration Registers

PCRs hold measurement values. They cannot be written directly; they are extended. A reset clears them to a defined value. Their contents are part of the evidence used for sealing and attestation. A reset clears them to a defined value, which is why the TPM must reset before a new boot measurement sequence begins. See [[Platform-Configuration-Registers]].

### 2.4 Sealing and unsealing

Sealing binds a secret to a PCR policy. The TPM releases the secret only when current PCR values match. Disk encryption uses this to unlock automatically on a trusted boot. A changed boot chain prevents release. This is the property that makes automatic disk unlock safe: the key is available only when the machine booted as expected. See [[BitLocker-Integration]].

### 2.5 Attestation

The TPM can sign a quote containing PCR values. A verifier checks the signature with a public key and compares the values to expected ones. The signature proves which TPM produced the report, and the values describe the boot state. Both parts are needed. This provides evidence about the boot state. See [[TPM-Attestation]].

## 3. Security analysis: TPM threats

- Physical attacks. An attacker with the chip in hand may attempt to extract keys or tamper with the bus.
- Firmware bugs. A flaw in TPM firmware can undermine isolation.
- Weak policies. A sealing policy that does not cover the right PCRs provides little protection.
- Misuse of ownership. An attacker with physical access may clear the TPM and take ownership.
- Deprecated algorithms. A TPM configured only for SHA-1 provides weaker evidence. See [[Boot-Hardening]].

> [!warning]+ Clearing the TPM destroys keys
>
> Clearing a TPM can make encrypted data unrecoverable. Treat it as a destructive operation and use recovery keys and lab machines.

Root cause: TPM security depends on hardware isolation and correct policy. Detection includes checking TPM state and attestation results. Mitigation includes firmware updates, strong PCR policies, physical security, and use of current algorithms. See [[Firmware-Security]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Key extraction | Physical hardware attack | Protected keys exposed | Hardware design and tamper resistance |
| Firmware flaw | Vulnerable TPM firmware | Isolation bypass | Firmware updates |
| Weak PCR policy | Configuration error | Sealing ineffective | Review policy coverage |
| TPM clear | Physical access | Data unrecoverable | Recovery keys and physical security |

### 3.2 Real-world pattern

A common issue is a machine that requests a BitLocker recovery key after a firmware update. The update changed a measured component, so the sealing policy no longer matched. The device is secure but inconvenient. Users should be told that a recovery prompt can follow a firmware update so they do not treat it as a compromise by default. Understanding the relationship between measurements and keys prevents unnecessary reimaging. See [[Secure-Boot-Troubleshooting]].

## 4. Practical implementation: Inspecting a TPM

### 4.1 Linux TPM tools

```bash
# Show TPM device nodes
ls /dev/tpm* 2>/dev/null

# Read PCR values
tpm2_pcrread

# Show TPM capability information
tpm2_getcap properties-fixed
```

Purpose and options. `ls` checks for device nodes. `tpm2_pcrread` reads registers. `tpm2_getcap` reports capabilities. Some commands need root or membership in the `tss` group. Expected output includes device files, register values, and properties such as manufacturer and firmware version. A common error is "device not found" when the TPM is disabled in firmware. See [[Platform-Configuration-Registers]].

### 4.2 Windows TPM status

```powershell
# Report TPM status
Get-TPM

# Report TPM-related security settings
Get-ComputerInfo -Property TpmVersion, TpmManufacturer
```

Purpose and options. `Get-TPM` reports presence, version, and readiness. `Get-ComputerInfo` adds version details. Reading needs no elevation. Expected output includes TPM version such as 2.0 and status fields. See [[BitLocker-Integration]].

> [!note]+ Safety
>
> Do not clear or take ownership of a TPM on a host. These operations destroy keys. Use a lab machine.

## 5. Advanced topics: TPM in modern systems

TPM functionality can be discrete, integrated into the chipset, or implemented in firmware. Firmware TPM implementations run in an isolated processor and provide similar interfaces. Virtual machines can have a virtual TPM provided by the hypervisor. Each form has different trust properties; a discrete chip is typically stronger than a firmware implementation.

TPM 2.0 supports multiple hash algorithms at once. A system may extend SHA-256 and SHA-384 PCRs separately. Verifiers must know which algorithm they are reading. A baseline that records only the digest value, without the algorithm, is ambiguous. Always record the bank name with the value. This flexibility is useful but adds complexity to attestation. See [[Platform-Configuration-Registers]].

Research topics include TPM attestation privacy, post-quantum keys, and hardware-backed sealing for cloud workloads. See [[TPM-Attestation]].

### 5.1 Deployment checklist

Confirm a TPM is present and enabled. Confirm TPM 2.0 where policy requires it. Update TPM firmware. Define PCR policies for key sealing. Record expected PCR values. Test recovery when policy does not match. See [[Boot-Hardening]].

## More depth: TPM capabilities in detail

### 5.2 The TPM command interface

Software talks to the TPM through a defined command interface. Commands create keys, extend PCRs, seal and unseal data, and generate quotes. The TPM does not decide policy; it executes commands and enforces rules such as "this key can only be used when PCR 7 matches". The operating system or an application builds the policy. This separation is why a TPM is flexible but also why configuration errors matter. See [[TPM-Architecture]].

### 5.3 Hierarchies and ownership

TPM 2.0 defines several hierarchies. The platform hierarchy is intended for platform firmware. The owner hierarchy is for the operating system and user. The endorsement hierarchy relates to attestation keys. Each hierarchy has its own seed and authorization. An administrator who clears one hierarchy does not necessarily clear the others. Understanding this prevents mistakes during troubleshooting. Confirm which hierarchy a tool operates on before running it. See [[TPM-Attestation]].

### 5.4 Non-volatile memory

The TPM has a small amount of non-volatile memory for storing keys and data. This space is limited, much like UEFI variable storage. Filling it can prevent key creation or update operations. Applications should plan their storage use rather than assuming the space is unlimited. Applications should not treat TPM storage as general purpose. Disk encryption stores only a small wrapped key there. See [[BitLocker-Integration]].

### 5.5 Random number generation

The TPM contains a random number generator used to create keys and nonces. A hardware source can provide entropy that software alone may not have. Operating systems can mix TPM entropy into their own random pool. This function supports key generation inside the chip. See [[TPM-Architecture]].

### 5.6 Discrete, integrated, and virtual TPMs

A discrete TPM is a separate chip with its own hardware boundary. An integrated TPM is part of the chipset and shares some hardware but runs isolated firmware. A firmware TPM runs in a protected execution environment on the main processor. Its isolation depends on the processor's security features rather than a separate chip. A virtual TPM is provided by a hypervisor to a guest. Each has different trust assumptions. A virtual TPM protects a guest from other guests but not from the hypervisor. The host operator controls the hypervisor and therefore the virtual TPM's records. This affects how much trust to place in guest attestation. See [[Root-of-Trust]].

### 5.7 Algorithms and banks

TPM 2.0 supports multiple hash algorithms. Each algorithm has its own set of PCRs, called a bank. A platform may extend both SHA-256 and SHA-384 banks. Reading the wrong bank produces values that do not match a verifier's expectation. Record the algorithm alongside PCR values in any baseline. See [[Platform-Configuration-Registers]].

### 5.8 Common misconceptions

A common misconception is that the TPM encrypts the hard drive. It does not; it protects the key used by encryption software. Another is that a TPM prevents all boot attacks. It records boot state, but a verifier must act on that record. A third is that a TPM can be cleared without consequence. Clearing destroys keys that may protect data. See [[Measured-Boot]].

### 5.9 Review checklist

Confirm TPM presence and version. Confirm it is enabled in firmware. Record firmware version and manufacturer. Identify which hash banks are active. Define PCR policies for sealed keys. Store recovery keys outside the device and verify they work before an incident. A recovery key that cannot be retrieved is not a recovery plan. Test recovery in a lab. Review attestation results. See [[Boot-Hardening]].

## Case study: TPM clear that destroyed access

### Background

An administrator troubleshooting a boot problem found advice online to clear the TPM. The machine used BitLocker with a TPM protector, and the recovery key was not stored in the organisation's key vault.

### What happened

Clearing the TPM removed the keys used to unlock the volume. On reboot, BitLocker asked for a recovery key that nobody could find. The data on the device was effectively lost. The machine had to be reimaged and the data restored from backup. The recovery key existed in an old email but nobody knew where to look, which cost several hours during the incident.

### Response and lesson

The organisation required recovery keys to be escrowed and tested before any TPM operation. It also added the TPM state to its asset records so administrators could see which devices used TPM-backed protection. It added a rule that TPM clear is a destructive change requiring approval. It trained administrators that clearing the TPM is not a routine troubleshooting step. The incident shows that TPM operations are security-sensitive and must be treated with the same care as disk operations. See [[BitLocker-Integration]].

Organisations should confirm that the TPM is enabled in firmware before relying on it for encryption or attestation.

Modern operating systems rely on TPM 2.0 for a growing set of boot and encryption features.

A device with no TPM cannot use hardware-backed sealing, so administrators should confirm presence before deploying dependent controls.

## Related notes

- [[TPM-Architecture]] — internal design.
- [[Platform-Configuration-Registers]] — measurement storage.
- [[TPM-Measurements]] — how measurements are made.
- [[TPM-Attestation]] — reporting state.
- [[BitLocker-Integration]] — key protection.
- [[Measured-Boot]] — the boot process.

## References

- [TPM 2.0 Library Specification](https://trustedcomputinggroup.org/resource/tpm-library-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [TCG PC Client Platform TPM Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-tpm-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [tpm2-tools documentation](https://tpm2-tools.readthedocs.io/) — tpm2-tools Project. Accessed 2026-11-25.
- [Microsoft Learn: TPM](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/trusted-platform-module-overview) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Get-TPM](https://learn.microsoft.com/en-us/powershell/module/trustedplatformmodule/get-tpm) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: TPM](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) — Linux Kernel Organization. Accessed 2026-11-25.
