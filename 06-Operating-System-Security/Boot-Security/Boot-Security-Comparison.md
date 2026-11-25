---
title: Boot Security Comparison
aliases:
  - Boot Security Models Compared
tags:
  - operating-system-security
  - boot-security
  - comparison
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Boot Security Comparison

This note compares the main boot security models and mechanisms described throughout this chapter. It is a synthesis note for readers who want to see how the pieces fit. It does not repeat the full detail of each mechanism; each linked note provides that depth for readers who need to implement or verify a specific control. It explains what each one provides, what it does not provide, and where it fits in a layered defence. The goal is a practical map rather than a replacement for the detailed notes.

> [!info]+ Key idea
>
> Secure Boot prevents unsigned code, measured boot records what ran, and hardware roots of trust verify the first code. These models solve different problems and work best together.

## 1. Fundamentals: Why comparison matters

Boot security uses several mechanisms that are often confused. Secure Boot, Trusted Boot, measured boot, verified boot, hardware roots of trust, and disk encryption all appear in documentation, often under overlapping names. Each acts at a different layer and answers a different question about trust. Understanding the differences prevents false confidence and helps design layered defences that cover the whole chain. A control that is strong in one dimension may be absent in another. The table and discussion below make those differences explicit so a reader can map controls to needs. See [[Secure-Boot-Architecture]] and [[Measured-Boot]].

A useful way to compare is by asking a small set of concrete questions about each control. Does the mechanism block code? Does it record what ran? Does it protect data? Does it verify the first instructions? Does it support remote verification? Does it help after an incident? No single mechanism answers all of these, which is why layered designs are standard. Asking the questions explicitly prevents gaps. A control that scores well on all questions would be unusual and deserves scrutiny. See [[Chain-of-Trust]].

> [!note]+ Terminology
>
> "Prevention" means stopping an action. "Detection" means recording evidence of an action. "Attestation" means reporting evidence to a verifier. "Sealing" means protecting a key until conditions match.

### 1.2 The models at a glance

The table below summarises the main models. It is a starting point, not a complete description of each implementation. Vendors differ in how they implement each model, so verify behavior on your hardware.

| Model | Acts before code runs | Records evidence | Protects data | Typical use |
|---|---|---|---|---|
| Secure Boot | Yes, blocks unsigned code | No | No | UEFI platforms |
| Trusted Boot | Yes, verifies components | No | No | Windows |
| Measured Boot | No | Yes, in TPM | Indirectly | Attestation and sealing |
| Verified boot with fallback | Yes, restores known-good | Sometimes | No | Mobile and embedded |
| Hardware root of trust | Yes, verifies first code | Sometimes | No | Modern PCs |
| Disk encryption | No | No | Yes | Data at rest |

### 1.3 Historical background

Early boot chains had no verification. Secure Boot added signature checks at firmware, which moved security below the operating system. Measured boot added recording that survives operating system compromise and can be reported. Hardware roots of trust addressed the gap before firmware runs, where no software control can reach. Each generation addressed a weakness of the previous one without removing the need for earlier controls. See [[Firmware-Security]].

## 2. Technical internals: Comparing mechanisms

The flowchart below shows how models overlap with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Hardware root verifies firmware"] --> B["Secure Boot verifies bootloader"]
    B --> C["Bootloader verifies kernel"]
    C --> D["Measured boot records components"]
    D --> E["TPM seals keys to measurements"]
    E --> F["Attestation reports state"]
    F --> G["Verifier decides access by policy"]
    A --> H["Encryption protects data"]
    E --> H
```

The models form a chain rather than competing alternatives. Each covers a layer the previous one cannot see. Verification and measurement are therefore usually deployed together. The diagram also shows how encryption depends on measurement for automatic unlock. Verification blocks code, measurement records it, and attestation reports it. Sealing links boot state to data protection, which is why boot integrity affects whether a disk unlocks automatically. See [[BitLocker-Integration]]. See [[TPM-Attestation]].

### 2.1 Secure Boot versus measured boot

Secure Boot blocks a component that fails signature verification. Measured boot allows the component to run and records a hash. Secure Boot is prevention; measured boot is evidence. A system can use both, and many enterprises deploy both together. Prevention reduces the number of incidents; evidence explains the ones that still occur. Both are needed for a complete program. See [[UEFI-Secure-Boot-Keys]].

### 2.2 Trusted Boot versus Secure Boot

Secure Boot is a UEFI firmware feature that verifies the first boot component. Trusted Boot is the Windows verification of kernel and boot drivers after firmware hands off. Trusted Boot extends verification further into the chain so a verified bootloader cannot load an unverified kernel. See [[Trusted-Boot]].

### 2.3 Verified boot with fallback

Some systems restore a known-good image when verification fails, giving a path back to a trusted state. This is common on mobile and embedded devices. It trades storage space and update complexity for recovery ability. Desktop UEFI rarely provides this. See [[Boot-Hardening]].

### 2.4 Hardware root of trust

A hardware root verifies the first firmware code before the main CPU runs it, using a separate verification engine. It addresses the gap that Secure Boot cannot cover. Secure Boot depends on firmware being trustworthy; a root of trust establishes that. Without it, malware in firmware can disable verification before Secure Boot runs. See [[Root-of-Trust]].

### 2.5 Disk encryption

Encryption protects data at rest but does not verify boot code or prevent code execution. A modified bootloader can capture the passphrase. Combining encryption with Secure Boot and TPM sealing addresses both data and code integrity. The three controls cover different stages of the same attack path, so removing one reopens part of it. See [[BitLocker-Integration]].

## 3. Security analysis: Strengths and limits

No model is complete.

- Secure Boot depends on key management. A broad key or setup mode weakens it. It also does not verify configuration data.
- Measured boot depends on a verifier acting on results. Without one, differences are only recorded.
- Trusted Boot does not cover configuration data or user-space applications.
- Verified boot with fallback needs protected storage for the known-good image.
- Hardware roots depend on vendor key practices and correct failure-mode configuration.
- Encryption depends on passphrase and recovery key management. A leaked recovery key defeats it. See [[Boot-Hardening]].

> [!warning]+ Do not treat one control as complete
>
> A machine can pass Secure Boot and still boot a signed vulnerable component. It can have encrypted data and still leak the passphrase through a modified boot path. It can record measurements that nobody reviews.

### 3.1 Threat summary

| Threat | Best control | Supporting control |
|---|---|---|
| Unsigned bootloader | Secure Boot | Hardware root |
| Signed vulnerable loader | Revocation | Measured boot |
| Firmware implant | Hardware root | Firmware monitoring |
| Data theft from stolen device | Disk encryption | TPM sealing |
| Passphrase capture | Secure Boot and sealing | Physical security |

### 3.2 Real-world pattern

A device has Secure Boot enabled and full disk encryption. It is stolen. The attacker cannot read the disk, but the device boots to a passphrase prompt. Without a PIN or sealing tied to measurements, the attacker can attempt capture. The lesson is that controls cover different paths. A PIN or sealed key would have addressed the remaining gap, and physical inspection would have addressed the keylogger. See [[Evil-Maid-Attack]].

## 4. Practical implementation: Comparing on a system

### 4.1 Linux checks

```bash
# Secure Boot state
mokutil --sb-state

# Firmware mode
test -d /sys/firmware/efi && echo "UEFI" || echo "Legacy"

# TPM measurements
tpm2_pcrread

# Kernel command line
cat /proc/cmdline
```

Purpose and options. These commands report verification state, firmware mode, measurement evidence, and configuration data. No root is needed for most checks. Expected output includes a state, a mode, digests, and parameters. Together they show which models are active on that system. See [[Linux-Secure-Boot]].

### 4.2 Windows checks

```powershell
Confirm-SecureBootUEFI
Get-SecureBootUEFI -Name SetupMode
Get-TPM
manage-bde -status
bcdedit /enum all
```

Purpose and options. These commands report Secure Boot state, setup mode, TPM status, encryption status, and boot configuration. Reading needs no elevation. Expected output includes Boolean values, tables, and boot entries. Together they show the combined posture of a Windows system. See [[Windows-Secure-Boot]].

> [!note]+ Safety
>
> These commands are read-only. Do not change boot configuration during inspection.

## 5. Advanced topics: Choosing a model

Organisations choose based on threat model and operational cost. Strict prevention blocks more but can break legitimate custom code. Measurement with attestation allows flexibility but requires a verifier. Disk encryption with a PIN protects against physical theft but complicates unattended restart. Most deployments combine several models because each covers a different threat. The right combination depends on data sensitivity, regulatory requirements, and operational constraints. See [[Boot-Hardening]].

Performance differences are small. Signature verification and hashing take milliseconds on modern hardware. The larger cost is management: keys, baselines, attestation services, and recovery procedures. These require staff time and clear ownership. A control nobody maintains will drift out of compliance. See [[Boot-Security-Comparison]].

Research topics include unified kernel images, hardware attestation of firmware, and runtime integrity monitoring. Each extends boot trust into later stages. See [[TPM-Attestation]].

### 5.1 Review checklist

Identify which models are active on each platform type. Identify which gaps remain and whether they are acceptable. Record state from both Linux and Windows commands where relevant, and compare it with the documented baseline. Combine prevention, detection, and data protection. See [[Boot-Hardening]].

## More depth: Choosing and layering controls

### 5.2 Prevention, detection, and response

Boot controls fall into three functional groups. Prevention stops untrusted code. Detection records evidence of change. Response restores a trusted state after a failure or an attack. A complete program needs all three, because an incident can defeat one layer while the others still provide value. Secure Boot is prevention. Measured boot and monitoring are detection. Rebuilding boot components from trusted media is response. Firmware reflash is also response when persistence is below the operating system. A program with only prevention cannot explain an incident; a program with only detection cannot stop one. A program with only response is always recovering. See [[Boot-Hardening]].

### 5.3 Threat model fit

Different environments need different balances. A laptop that travels faces physical theft and brief access, so encryption with a PIN and Secure Boot matter most. The cost of a PIN is an extra step at every boot, which affects unattended restart. A server in a controlled datacentre faces remote administrative compromise, so signed boot components and measurement matter more than a PIN. A virtual machine faces a different trust boundary because the host controls virtual firmware. A virtual TPM protects a guest from other guests but not from the host operator. Choose controls based on the environment rather than copying a checklist from a different context. See [[Evil-Maid-Attack]].

### 5.4 Key management burden

Secure Boot and hardware roots are only as strong as their keys. Strict key control gives tighter policy but more work. Using vendor keys reduces work but trusts a broad set of components, including some that may not be approved. Machine owner keys add flexibility but expand trust, so each one should be justified. Document every key, its owner, and the reason it is trusted. See [[UEFI-Secure-Boot-Keys]].

### 5.5 Attestation value

Measured boot produces data held in hardware. Attestation turns that data into a decision. Without a verifier that compares values and acts on differences, measurement is just logging. An organisation should define what a mismatch means before collecting measurements, including who investigates and what action follows. See [[TPM-Attestation]].

### 5.6 Configuration coverage

Most controls verify code but not configuration. Kernel command lines, boot entries, and firmware settings can change behaviour without changing code. Unified kernel images and measured configuration close part of this gap by covering parameters with the signed payload. Where they are not available, baseline configuration separately and review it after every change. See [[Bootloader-Tampering]].

### 5.7 Common misconceptions

A common misconception is that Secure Boot and measured boot are alternatives. They are complementary. Another is that disk encryption protects data while the machine is running. It does not; encryption protects data at rest, while the running system must enforce its own access controls. A third is that a hardware root of trust removes the need for firmware updates, when firmware bugs still matter after verification. It does not; firmware bugs still matter and must be patched. See [[Firmware-Security]].

### 5.8 Review checklist

List active boot controls for each platform. Identify gaps in prevention, detection, and response. Confirm keys are managed. Confirm attestation results are consumed. Confirm configuration is baselined. Combine controls to cover the threat model and document why each was chosen and who owns it. See [[Boot-Hardening]].

## Case study: Three controls, one gap

### Background

An organisation enabled Secure Boot, full disk encryption, and TPM measurements. They believed boot security was complete because their dashboard reported all three as active.

### What happened

An assessment found that attestation results were collected but never compared with a baseline, so no alert had ever been raised. The team had assumed collection was the same as monitoring. Secure Boot was enabled but the platform was in setup mode after a firmware update, so no enforcement occurred. The dashboard had only checked the enabled flag. Encryption used TPM-only, so a thief who stole the powered-off laptop could power it on and reach the login screen. They could then attach a keylogger to capture credentials later.

### Response and lesson

The team enrolled keys, returned devices to user mode, enabled TPM plus PIN where risk warranted, and built an attestation baseline. They also assigned an owner to review differences each day. The incident shows that controls must be configured and consumed, not merely enabled. The organisation had reported all three as active in its compliance dashboard, which checked only that features were switched on. See [[Secure-Boot-Troubleshooting]].

## Related notes

- [[Secure-Boot-Architecture]] — prevention model.
- [[Measured-Boot]] — evidence model.
- [[Root-of-Trust]] — hardware verification.
- [[Trusted-Boot]] — Windows verification.
- [[BitLocker-Integration]] — data protection.
- [[Boot-Hardening]] — applying the controls.

## References

- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [Microsoft Learn: Secure Boot](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. Accessed 2026-11-25.
- [Linux kernel documentation: EFI boot](https://www.kernel.org/doc/html/latest/admin-guide/efi.html) — Linux Kernel Organization. Accessed 2026-11-25.
