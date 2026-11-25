---
title: TPM Architecture
aliases:
  - Trusted Platform Module Architecture
tags:
  - operating-system-security
  - boot-security
  - tpm
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TPM Architecture

TPM architecture is the internal structure of a Trusted Platform Module: its processor, memory, key hierarchies, Platform Configuration Registers, and command interface. Understanding it explains why the TPM can protect secrets and record boot state.

> [!info]+ Key idea
>
> The TPM is an isolated subsystem with its own processor, memory, and keys. It exposes commands but keeps private keys inside its boundary, so a compromised operating system cannot read them or forge measurements.

## 1. Fundamentals: The TPM as a subsystem

A TPM is a small processor with its own non-volatile memory, volatile memory, cryptographic engine, and random number generator. It connects to the main processor through a bus, but its internal operations are isolated. Software sends commands and receives results. Private keys never leave the chip in readable form. The host can ask the TPM to encrypt, decrypt, sign, or hash data, but it cannot ask the TPM to export a private key. See [[TPM-2.0]].

The isolation is the key architectural property. It is what allows a small chip to provide security functions on a machine whose operating system may be compromised. The TPM does not assume the host is trustworthy. An attacker who controls the operating system can ask the TPM to sign or unseal data, but cannot ask it to reveal a private key. Policy checks inside the TPM decide whether an operation is allowed. See [[BitLocker-Integration]] and [[TPM-Attestation]].

> [!note]+ Terminology
>
> "Non-volatile memory" keeps data without power. "Wrapping" means encrypting a key with a parent key so it can be stored outside the TPM. "PCR" means Platform Configuration Register. "Command interface" is the set of commands the TPM accepts.

### 1.1 Main components

The TPM contains the following components.

- A processor that executes TPM commands.
- Non-volatile memory for persistent keys and state.
- Volatile memory for transient objects and PCRs.
- A cryptographic engine for hashing, encryption, and signatures.
- A random number generator.
- An interface to the host, often the LPC or SPI bus.

### 1.2 Historical design goals

The TPM was designed to provide a hardware root of trust for measurement and storage. Its designers assumed the host could be compromised, so the TPM enforces its own rules. This is why it has a separate processor and memory rather than being a software library. A software library would run with the privileges of the compromised operating system and could be bypassed. See [[Root-of-Trust]].

## 2. Technical internals: Structure and operations

The flowchart below shows TPM architecture with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Host sends TPM command"] --> B["TPM interface receives command"]
    B --> C["Authorization check"]
    C --> D{"Authorized"}
    D -->|No| E["Command rejected"]
    D -->|Yes| F["Cryptographic engine processes command"]
    F --> G["Access PCRs or key hierarchy"]
    G --> H["Return result to host"]
    H --> I["Private keys remain inside TPM"]
```

The host sends a command. The TPM checks authorization before processing it. The cryptographic engine operates on PCRs or keys. The result goes back to the host, while private keys stay inside. This is the essential reason the TPM can protect secrets from a compromised host. See [[TPM-2.0]].

### 2.1 Key hierarchies

TPM 2.0 defines platform, owner, endorsement, and null hierarchies. Each has a seed from which primary keys are derived. Primary keys can act as parents for other keys. A child key can be wrapped and stored outside the TPM, then loaded when needed. The wrapped form is encrypted so it is useless without the parent key inside the TPM. This gives effectively unlimited keys while only a few seeds remain inside. See [[TPM-2.0]].

### 2.2 Platform Configuration Registers

PCRs are volatile registers that hold measurement values. They are extended, not written. On each boot they reset to a defined value. This combination gives each boot a fresh set of measurements that cannot be replayed from a previous boot. Their contents are used in sealing policies and attestation quotes. Because they are volatile, they represent the state of one boot rather than a permanent record. The TCG profile defines which PCR holds which measurements. See [[Platform-Configuration-Registers]].

### 2.3 Sealing policy

A sealed object carries a policy that specifies conditions for use. The policy can reference PCR values, authorisation, or other conditions. Multiple conditions can be combined so a key requires both a trusted boot state and explicit authorisation. The TPM checks the policy when the object is used. Disk encryption can seal a key to the boot measurements so it is released only on a trusted boot. The policy is evaluated by the TPM, not by the operating system requesting the key. See [[BitLocker-Integration]].

### 2.4 Attestation keys

An attestation key signs a quote containing PCR values. The key is created inside the TPM and certified against the Endorsement Key. This lets a verifier confirm the report came from a genuine TPM without learning its private key. A verifier can check that the quote came from a genuine TPM and compare the values with expectations. See [[TPM-Attestation]].

### 2.5 Command interface

The interface is a defined set of commands with parameters and responses. It is standardised so tools from different vendors can talk to any TPM 2.0 device. Software uses a stack to send commands through the operating system driver. A user-space tool such as `tpm2_pcrread` builds the command and displays the result. The kernel driver passes commands between the tool and the TPM. A failure in any of these layers prevents access to TPM functions. See [[TPM-Measurements]].

### 2.6 Power and reset behavior

PCRs reset when the platform resets. Persistent keys survive power loss. This distinction matters: measurement state is per boot, while keys are long-lived. A system that resumes from hibernate may preserve PCR values, which affects key release. Some systems re-measure on resume, while others rely on the saved state. Check your platform's behaviour before relying on sealing across resume. See [[Measured-Boot]].

## 3. Security analysis: Architectural threats

- Physical attacks. An attacker with the chip in hand may probe its bus or attempt fault injection.
- Firmware attacks. A flaw in TPM firmware can break isolation. Firmware updates for TPMs exist for this reason and should be applied through the vendor's signed process.
- Authorization abuse. A weak policy can allow an attacker to use keys without proper conditions.
- Bus sniffing. If secrets crossed the bus in the clear, a hardware probe could capture them. TPM design avoids this by keeping keys inside. Only encrypted or public data crosses the bus.
- Reset misuse. An attacker who can reset the TPM at the wrong time may alter measurement state.

> [!warning]+ The TPM enforces policy, not intent
>
> A correctly implemented TPM will follow any valid policy it is given. A weak or mistaken policy is not corrected by the hardware.

Root cause: security depends on isolation and policy. Detection includes TPM firmware updates and attestation review. Mitigation includes hardware protection, current firmware, and carefully designed policies. See [[Boot-Hardening]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Physical probing | Hardware access and equipment | Key exposure | Tamper-resistant design |
| Firmware flaw | Vulnerable TPM firmware | Isolation bypass | Vendor updates |
| Weak policy | Configuration error | Key misuse | Policy review |
| Reset misuse | Hardware or firmware access | Measurement confusion | Platform design |

### 3.2 Real-world pattern

A common problem is a sealed key whose policy references the wrong PCR. The key releases unexpectedly because the measurement the administrator thought was covered is not. Reviewing the policy and comparing with the measurement log fixes this. The team also added a test that deliberately changes a boot component and confirms that the key no longer releases. See [[Platform-Configuration-Registers]].

## 4. Practical implementation: Inspecting TPM architecture

### 4.1 Linux capability inspection

```bash
# Show fixed TPM properties
tpm2_getcap properties-fixed

# Show PCR values with algorithm names
tpm2_pcrread
```

Purpose and options. `tpm2_getcap` reports manufacturer, firmware version, and capabilities. `tpm2_pcrread` shows registers. Root or `tss` group membership may be needed. Expected output includes properties and PCR banks. A common error is a device-not-found message when the TPM is disabled. See [[TPM-2.0]].

### 4.2 Windows TPM inspection

```powershell
# Report TPM version and manufacturer
Get-TPM | Format-List
```

Purpose and options. `Get-TPM` reports version, manufacturer, and status. Reading needs no elevation. Expected output includes a version string and status flags. An empty result means no TPM is present or enabled. See [[TPM-2.0]].

> [!note]+ Safety
>
> Do not clear or change ownership of a TPM on a host. These operations destroy keys. Use a lab machine for experiments.

## 5. Advanced topics: TPM implementations

Discrete TPMs are separate chips with dedicated hardware. Integrated TPMs share the chipset but run isolated code. Firmware TPMs execute in a protected environment on the main CPU. Virtual TPMs are provided by hypervisors. Each implementation offers different levels of isolation and different performance. Select the implementation based on the threat model, not only on availability. Discrete TPMs are generally strongest against physical attacks, while firmware TPMs are cheapest to deploy.

TPM commands can be extended by vendors, but the core command set is standard. This allows tools to work across vendors. Differences appear in firmware update mechanisms and supported algorithms. See [[TPM-2.0]].

Research topics include formal verification of TPM firmware, side-channel resistance, and hardware attestation using TPM identities. Each tries to strengthen the isolation assumptions that the architecture depends on. See [[TPM-Attestation]].

### 5.1 Review checklist

Record TPM manufacturer, version, and firmware version. Confirm which hash banks are active. Review sealing policies. Confirm keys are backed up or recoverable. A key that cannot be recovered when policy changes will cause a support incident rather than a security win. Update TPM firmware when the vendor provides fixes. See [[Boot-Hardening]].

## More depth: TPM internals and trust properties

### 5.2 The root of trust for storage

A TPM provides a root of trust for storage. This means keys can be generated inside the TPM and protected from disclosure. The private portion never appears on the bus in readable form. When an application needs to use a key, it sends data to the TPM and the TPM performs the operation. This model is called non-migratable key storage. It is the reason disk encryption keys can be protected from software attacks. See [[BitLocker-Integration]].

### 5.3 The root of trust for measurement

A TPM provides a root of trust for measurement. The extend operation records values in a way that software cannot forge. A compromised operating system can read the PCRs but cannot set them to arbitrary values. It also cannot reorder past measurements. This gives a verifier confidence that the recorded sequence reflects what actually ran, provided the platform performing the measurements is trusted. See [[TPM-Measurements]].

### 5.4 The root of trust for reporting

A TPM provides a root of trust for reporting through attestation keys. A key created inside the TPM signs reports about PCR values. A verifier with the public key can confirm the report came from that TPM. Privacy protocols avoid linking each report to a permanent identity by using fresh keys certified by the manufacturer. See [[TPM-Attestation]].

### 5.5 Authorisation and policy

The TPM does not trust the caller. Each protected object has authorisation data or a policy. Commands that use the object must satisfy that authorisation. A policy can require PCR values, a physical presence assertion, or another condition. This is how a TPM enforces rules without trusting the operating system that sends commands. A poorly designed policy defeats the purpose. See [[Boot-Hardening]].

### 5.6 Bound and sealed objects

Two related concepts are worth distinguishing. A bound object requires a specific TPM to be present because its key is wrapped by that TPM's parent. A sealed object additionally requires PCR values to match. Binding provides hardware association; sealing provides state association. Disk encryption uses both properties together. See [[BitLocker-Integration]].

### 5.7 Transient and persistent objects

Keys can be transient, loaded into volatile memory for a session, or persistent, stored in non-volatile memory across boots. Persistent storage is limited. Applications usually keep only a small set of primary keys persistent and load derived keys as needed. Filling persistent storage can prevent new keys from being created. See [[TPM-2.0]].

### 5.8 Interaction with platform reset

PCRs reset when the platform resets. This ensures a new boot starts from a known state. Persistent keys survive because they are stored in non-volatile memory. Resume from hibernate may preserve PCR values, which is why resume is a separate trust decision. An attacker who can force a reset at the right moment may change the measurement sequence. See [[Measured-Boot]].

### 5.9 Common misconceptions

A common misconception is that the TPM stores encryption keys in plain form that software can read. It does not; keys are either inside the chip or wrapped. Another is that the TPM performs signature verification on boot files. It does not. A third is that all TPMs provide the same level of physical protection. Discrete, integrated, and firmware TPMs differ. See [[TPM-2.0]].

## Case study: A sealed key released too early

### Background

An organisation sealed a disk key to PCR values expecting it to cover the bootloader. They assumed PCR 4 held the bootloader measurement on their hardware.

### What happened

The key released on a machine whose bootloader had been modified. Investigation showed that the platform recorded the bootloader in a different PCR, so the policy referenced an unchanged register. The attacker had changed the bootloader while leaving that PCR untouched.

### Response and lesson

The team rebuilt the machine, reviewed the measurement log, and corrected the policy to cover the correct PCR. They produced a per-model PCR map so future policies would be accurate. The incident shows that a sealing policy is only as good as the administrator's understanding of the measurement architecture. They published the PCR map and a template policy so future deployments would not repeat the error. See [[Platform-Configuration-Registers]] and [[TPM-Measurements]].

The TPM enforces its own policy, so a compromised operating system cannot simply ask it to reveal a protected key.

The isolation between the TPM and the host is what makes hardware-backed key protection possible.

## Related notes

- [[TPM-2.0]] — version and features.
- [[Platform-Configuration-Registers]] — measurement storage.
- [[TPM-Measurements]] — how values are recorded.
- [[TPM-Attestation]] — signed reports.
- [[BitLocker-Integration]] — sealed keys.
- [[Measured-Boot]] — the boot process.

## References

- [TPM 2.0 Library Specification](https://trustedcomputinggroup.org/resource/tpm-library-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [TCG PC Client Platform TPM Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-tpm-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [tpm2-tools documentation](https://tpm2-tools.readthedocs.io/) — tpm2-tools Project. Accessed 2026-11-25.
- [Microsoft Learn: TPM overview](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/trusted-platform-module-overview) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: TPM](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [TCG Attestation Protocol Specification](https://trustedcomputinggroup.org/resource/attestation/) — Trusted Computing Group. Accessed 2026-11-25.
