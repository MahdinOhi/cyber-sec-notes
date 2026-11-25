---
title: Root of Trust
aliases:
  - Hardware Root of Trust
  - RoT
tags:
  - operating-system-security
  - boot-security
  - hardware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Root of Trust

A root of trust is a component that is trusted without further verification because its integrity is established by hardware. It is the starting point from which all other trust is derived.

> [!info]+ Key idea
>
> Every chain of trust needs a starting point that cannot be verified by something earlier. A root of trust provides that point using hardware that is immutable or verified by a separate mechanism.

## 1. Fundamentals: Why a starting point is needed

Verification has a logical limit. To verify component A you need something that is already trusted to do the verification. That verifier must itself be trusted, and so on. The chain cannot be infinite. It must start with something assumed trustworthy. That starting point is the root of trust. In a computer, it is usually a small piece of code and keys stored in hardware that cannot be changed by ordinary software. See [[Chain-of-Trust]].

The root of trust performs a narrow job. It verifies the next component, usually firmware or a boot block, and then lets that component continue the chain. Because the root is small, it is easier to reason about and harder to compromise. Its correctness is often established by hardware design or manufacturing rather than by software checks.

> [!note]+ Terminology
>
> "Immutable" means it cannot be changed. "Fused" means a value is burned into hardware during manufacturing. "Verifier" is the component that performs a check. "Attestation" is a signed statement about the state of a system.

### 1.1 Types of roots of trust

Three types are commonly discussed. A root of trust for verification checks signatures before code runs. A root of trust for measurement records hashes without blocking execution. A root of trust for storage protects secrets such as keys. The Trusted Platform Module provides storage and measurement roots, while Boot Guard and similar technologies provide verification roots. See [[TPM-2.0]].

### 1.2 Historical background

Early personal computers had no hardware root of trust. Firmware was trusted simply because it was in flash. Attackers learned to reflash it, which broke the assumption. Vendors responded by adding small immutable boot blocks and then dedicated verification engines. Intel Boot Guard, AMD Platform Secure Processor, and ARM TrustZone are results of this evolution. See [[Firmware-Security]].

### 1.3 Why hardware matters

Software alone cannot establish a root of trust. Any software can be modified by a privileged attacker. Hardware provides properties software cannot: code stored in read-only memory, keys fused into a chip, and isolation between processors. These properties make the root resistant to the attacker it is meant to stop.

### 1.4 The TCG model

The Trusted Computing Group defines a model with three roots of trust. A root of trust for measurement records values, a root of trust for storage protects data such as keys, and a root of trust for reporting signs attestation data. The TPM implements these roles. A hardware verification engine adds a fourth practical role in modern PCs. Knowing this model helps map a platform's capabilities to the security properties it provides. See [[TPM-Architecture]].

### 1.5 Trust boundaries

A root of trust defines a boundary. Everything inside it is trusted without proof; everything outside must be verified. The boundary should be as small as possible. A large root contains more code and more potential bugs. Hardware roots are small for this reason. When reviewing a platform, identify exactly what lies inside the boundary and what is verified by it. See [[Chain-of-Trust]].

## 2. Technical internals: How a hardware root works

The flowchart below shows a hardware root of trust with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Hardware verification engine runs first"] --> B["Read fused public key"]
    B --> C["Read first firmware block"]
    C --> D["Compute hash and verify signature"]
    D --> E{"Signature trusted"}
    E -->|No| F["Block boot and report failure"]
    E -->|Yes| G["Release main CPU from reset"]
    G --> H["Firmware continues verification chain"]
    H --> I["Measure components into TPM"]
    I --> J["Operating system starts"]
```

A separate verification engine runs before the main CPU. It reads a fused public key and the first firmware block, computes a hash, and verifies the signature. On success it releases the CPU. On failure it blocks the boot. Firmware then continues the chain and records measurements.

### 2.1 Intel Boot Guard

Intel Boot Guard uses a verification engine inside the chipset. Fused keys verify the initial boot block before the main CPU executes it. Two modes exist. In verified boot mode, a failure prevents the platform from starting. In measured boot mode, a failure is recorded in the TPM and startup continues. The owner chooses the mode during manufacturing. See [[Firmware-Security]].

### 2.2 AMD Platform Secure Processor

AMD systems use a dedicated secure processor that verifies firmware before the main CPU starts. It stores keys in a protected region. The processor is isolated from the main CPU, so compromise of the main firmware does not directly compromise the verifier. This provides the same role as Boot Guard on Intel platforms.

### 2.3 ARM TrustZone

ARM TrustZone splits the processor into a secure world and a normal world. Secure-world code runs at a higher privilege and can protect secrets from normal-world software. Trusted Firmware for ARM runs in the secure world and verifies the normal-world bootloader before starting it. This creates a root of trust for verification and storage on ARM devices. See [[CPU-Reset-State]].

### 2.4 Trusted Platform Module as a root

The TPM provides roots of trust for measurement and storage. It records hashes in Platform Configuration Registers and can seal keys so they are released only when measurements match policy. The TPM does not decide whether code is good; it records what ran and protects secrets based on that record. See [[TPM-Architecture]] and [[Platform-Configuration-Registers]].

### 2.5 Root versus chain

The root is the first link; the chain is everything after it. It is useful to think of the root as the reason the chain can be trusted at all, because it is the only component accepted without a prior check. A strong root with a weak chain still fails because later components are unverified. A strong chain with no root is circular because nothing anchors it. Both are required. See [[Chain-of-Trust]].

### 2.6 Attestation identity

A root of trust often holds an identity key used to sign measurement reports. This key is unique to the device and protected by hardware. A verifier uses the corresponding public key to confirm that a report came from the expected device. Without this identity, an attacker could forge a measurement report. The Endorsement Key in a TPM serves this purpose. See [[TPM-Attestation]].

### 2.7 Failure reporting

How a root reports failure matters. A verified boot root blocks startup and may display a message. A measured root records the failure in the TPM. Some systems provide both a visual indication and a log entry. Capture this information during an incident because it explains why a device refused to boot. Some firmware writes a specific error code or shows a recovery screen when verification fails, and those details identify which link was rejected. Record them before any reboot, since the next boot may overwrite the evidence. See [[Secure-Boot-Troubleshooting]].

## 3. Security analysis: Root of trust threats

Even a hardware root has limits.

- Fused key exposure. If a vendor's signing key leaks, an attacker can sign malicious firmware. Revocation and key rotation are difficult after manufacturing.
- Implementation bugs. The verification engine is software and may contain vulnerabilities.
- Misconfiguration. A platform in measured mode records failures but does not block them.
- Supply chain compromise. A device manufactured with attacker-controlled keys defeats the root.
- Physical attacks. Hardware attacks may extract keys or bypass verification on some devices. These attacks usually require specialised equipment and physical access, so they are relevant to high-value targets rather than ordinary users. A root of trust should be selected based on the threat model: a lost laptop needs different protection from a server holding regulated data.

> [!warning]+ A root of trust is not absolute
>
> It shifts trust to hardware and the vendor. Evaluate who controls the keys, how updates work, and what happens on failure. A root that only measures does not prevent untrusted code from running.

Root cause: all verification must start somewhere. Detection includes verifying that hardware roots are enabled and that failure modes are configured correctly. Mitigation includes choosing verified boot mode where possible, applying firmware updates, and using TPM attestation to report the platform state. See [[Firmware-Integrity-Monitoring]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Key exposure | Vendor key compromise | Malicious signed firmware | Key rotation and revocation |
| Verification bug | Flaw in root code | Verification bypass | Vendor updates |
| Measured mode only | Configuration choice | Attack recorded but allowed | Verified boot mode |
| Supply chain attack | Manufacturing access | Pre-installed trust | Vendor assurance and inspection |

### 3.2 Real-world pattern

A typical discovery is a device whose firmware measurements changed after a firmware update. The root of trust recorded the change correctly, but the organisation had no baseline to compare against. The change turned out to be a legitimate vendor update that added a component. The incident showed that measurement without a reference baseline produces data but no decision. Collect baseline measurements for each hardware model and compare after updates. See [[TPM-Measurements]].

### 3.3 Trust in the vendor

A hardware root ultimately trusts the vendor that fused the keys and wrote the verification code. An organisation should evaluate the vendor's key management, update process, and vulnerability response. A device with a strong root but poor vendor practices is not necessarily safer than one with a weaker but well-managed design. This is a procurement and assurance question, not only a technical one. See [[Firmware-Security]].

## 4. Practical implementation: Checking root of trust state

### 4.1 Linux indicators

```bash
# Check whether the kernel sees a TPM
ls /dev/tpm* 2>/dev/null

# Check for Intel Boot Guard opt-out or failure indications in kernel messages
journalctl -b -k --no-pager | grep -i "boot guard\|tpm\|secure boot" | head -30

# Confirm Secure Boot state
mokutil --sb-state
```

Purpose and options. `ls` checks for TPM device nodes. The journal search finds platform messages. `mokutil` reports Secure Boot. No root is needed for most checks. Expected output includes device nodes and any firmware messages. An empty result means the hardware does not expose these indicators to Linux. See [[TPM-2.0]].

### 4.2 Windows indicators

```powershell
# Report TPM status
Get-TPM

# Report Secure Boot state
Confirm-SecureBootUEFI
```

Purpose and options. `Get-TPM` reports whether a TPM is present and ready. `Confirm-SecureBootUEFI` reports Secure Boot. Reading needs no elevation. Expected output includes TPM version and status. These values show whether the platform has the hardware needed for a measured root of trust.

> [!note]+ Hardware-specific
>
> Root of trust configuration is often visible only through vendor tools or firmware setup, not through a general operating system command. Record what the vendor provides for your hardware. Do not assume all platforms expose the same indicators.

## 5. Advanced topics: Roots of trust beyond boot

Roots of trust also support runtime services. A TPM can seal secrets to a measured boot state and release them only to trusted code. Attestation services use root-provided measurements to decide whether a device is healthy. Confidential computing extends the idea by protecting workloads from the host using hardware isolation. See [[TPM-Attestation]].

Key provisioning is the process of installing owner keys into the root. Large organisations may replace vendor keys with their own to control what boots. This must be done with recovery planning because an error can make devices unbootable. Hardware vendors provide provisioning tools for this purpose.

Research topics include formal verification of root code, hardware attestation of firmware, and post-quantum key schemes for roots of trust. Each addresses the long-term strength of the anchor.

### 5.1 Deployment guidance

When selecting hardware, confirm that a verified root of trust is available and enabled. Confirm that the failure mode blocks boot rather than only measuring. Confirm that firmware updates are signed and that revocation works. Record the platform's root configuration as part of the build baseline. Test recovery procedures on a pilot device. Document the root type and failure mode for each hardware model in the asset inventory, since this determines whether a boot failure is a security event or a hardware fault. See [[Boot-Hardening]].

## Case study: A platform that measured but did not block

### Background

An organisation deployed laptops with a hardware root of trust configured in measured mode. The devices reported TPM measurements to a central service, but the service only warned and did not enforce. The team believed the root prevented untrusted firmware from running.

### What happened

An attacker modified a boot component. The hardware root detected the mismatch and recorded it in the TPM, but because the platform was in measured mode, the boot continued. The warning was missed among many other alerts. The attacker gained code execution before the operating system.

### Response and lesson

The team reconfigured devices to verified boot mode for firmware where the platform allowed it, and they made attestation failures block access to corporate resources. They reduced alert noise by prioritising boot measurement mismatches. The incident shows that a root of trust only delivers its benefit when its failure mode matches the organisation's policy. Measurement without enforcement is detection, not prevention. They also documented the root configuration for each hardware model so future deployments would not repeat the mistake. The lesson was added to their procurement checklist: a hardware feature only helps when the organisation configures and enforces its failure mode correctly. See [[Trusted-Boot]] and [[TPM-Attestation]].

A root of trust that is configured to record failures without blocking them provides evidence but not prevention.

Hardware roots and firmware verification work together to anchor the chain before any operating code runs.

The failure mode of a root should be chosen deliberately, since measured mode reports a problem while verified mode prevents it.

Documenting the root type and failure mode for each hardware model helps during incident review.

## Related notes

- [[Chain-of-Trust]] — the sequence anchored by the root.
- [[Firmware-Security]] — protecting the code the root verifies.
- [[Secure-Boot-Architecture]] — verification after the root.
- [[TPM-2.0]] — hardware measurement and storage.
- [[TPM-Attestation]] — reporting root state.
- [[Measured-Boot]] — the recording model.

## References

- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [Intel Boot Guard documentation](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-boot-guard.html) — Intel. Accessed 2026-11-25.
- [AMD Platform Secure Processor documentation](https://www.amd.com/en/support/tech-docs) — AMD. Accessed 2026-11-25.
- [Trusted Firmware for ARM](https://trustedfirmware-a.readthedocs.io/) — ARM and contributors. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [Microsoft Learn: Secure Boot](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
