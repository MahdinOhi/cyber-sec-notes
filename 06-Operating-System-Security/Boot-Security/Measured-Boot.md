---
title: Measured Boot
aliases:
  - Authenticated Boot
tags:
  - operating-system-security
  - boot-security
  - tpm
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Measured Boot

Measured boot is the process of recording cryptographic hashes of boot components into a Trusted Platform Module as the system starts. It records what ran without blocking it.

> [!info]+ Key idea
>
> Measured boot does not decide whether code is good. It records what ran in hardware-protected registers so a verifier can compare the record with expected values later. Secure Boot prevents; measured boot detects.

## 1. Fundamentals: Recording instead of blocking

Secure Boot blocks a component that fails a signature check. Measured boot takes a different approach. It hashes each boot component and stores the hash in a Platform Configuration Register in the TPM. The record cannot be changed by software after it is made. This property depends on the TPM, not on the operating system, so a compromised operating system cannot rewrite the boot evidence. A verifier can later read the values and decide whether the system is trustworthy. See [[Secure-Boot-Architecture]] and [[Platform-Configuration-Registers]].

The two models solve different problems. Secure Boot is prevention: it stops untrusted code. Measured boot is evidence: it tells you what happened. A system can use both. An organisation might allow a component to boot but deny it access to corporate resources if the measurement does not match. This is useful where availability matters more than strict prevention, because the device still starts but its access is limited. See [[TPM-Attestation]].

> [!note]+ Terminology
>
> A "measurement" is a hash recorded in a TPM register. A "measurement log" is a list of events with their hashes. "Extend" is the TPM operation that combines a new hash with an existing register value.

### 1.1 What is measured

Firmware measures itself, boot entries, option ROMs, the bootloader, the kernel, and configuration data. On Windows, Trusted Boot components are measured. On Linux, firmware, shim, and GRUB can measure components. The exact list depends on the platform and the specification profile. A component that is not measured creates a blind spot, so review the profile for your hardware. See [[TPM-Measurements]].

### 1.2 Historical background

Measured boot was defined by the Trusted Computing Group for PC clients. It was designed to give a verifier evidence about the boot state even when no prevention was possible. It underpins disk encryption key sealing and remote attestation. This design predates modern Secure Boot and remains relevant because it works even when verification is not desired. See [[TPM-2.0]].

## 2. Technical internals: The measurement flow

The flowchart below shows measured boot with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Firmware starts"] --> B["Measure firmware component"]
    B --> C["Extend hash into PCR"]
    C --> D["Measure bootloader"]
    D --> E["Extend bootloader hash into PCR"]
    E --> F["Measure kernel and configuration"]
    F --> G["Extend kernel hash into PCR"]
    G --> H["Operating system starts"]
    H --> I["Verifier reads PCR values and log"]
    I --> J{"Values match expected"}
    J -->|Yes| K["System considered trusted"]
    J -->|No| L["System flagged for investigation"]
```

Each component is hashed and the hash is extended into a PCR. The operating system later provides the values and the log to a verifier. A match supports trust. A mismatch triggers investigation. The verifier must have a trusted copy of the expected values; storing them on the device under test would defeat the comparison. See [[TPM-Measurements]].

### 2.1 The extend operation

A TPM register is not overwritten. It is extended: the new value is a hash of the old register value combined with the new measurement. This makes the order of measurements part of the result. Two systems that load the same components in a different order will have different register values, even though the individual hashes are the same. A different sequence produces a different final value. An attacker cannot make a register show an earlier value because computing backwards through a hash is not feasible. See [[Platform-Configuration-Registers]].

### 2.2 The measurement log

Alongside the registers, firmware writes a log of events to memory. Each log entry records the component, the hash, and the PCR index. The log explains how the register values were produced. A verifier replays the log to confirm the final values. This replay detects a log that has been edited, because the recomputed value would no longer match the register. Without the log, a mismatch cannot be diagnosed. See [[Boot-Log-Analysis]].

### 2.3 Sealing keys to measurements

A TPM can seal a key so it is released only when PCR values match a policy. Disk encryption systems use this to unlock automatically only when the boot chain is unchanged. If an attacker modifies a boot component, the value differs and the key is not released. See [[BitLocker-Integration]].

### 2.4 Attestation

A verifier can request a signed report of PCR values. The TPM signs the report with a key that is unique to the device. The verifier checks the signature and compares the values with expected ones. This is remote attestation. See [[TPM-Attestation]].

### 2.5 Trusted boot versus measured boot

Trusted Boot is a Windows term for signature verification of boot components. It is a verified boot mechanism. Measured boot is recording. Windows uses both. Confusing them leads to incorrect conclusions about what a system does. See [[Trusted-Boot]].

## 3. Security analysis: Measured boot threats

- Missing measurements. A component that is not measured creates a gap.
- Unsafe verifier. A verifier that ignores mismatches provides no benefit.
- Stale baseline. Expected values that are not updated after legitimate changes cause false alarms.
- Physical attacks. An attacker with physical access may attempt to bypass the TPM or capture keys.
- Log manipulation. The log is stored in memory and can be altered by a compromised operating system, but the PCR values cannot. See [[Boot-Log-Analysis]].

> [!warning]+ Measurement is not prevention
>
> A malicious component can boot on a measured system. The security benefit arrives only when a verifier acts on the difference.

Root cause: measurement produces evidence that must be consumed. Detection includes reviewing attestation results and comparing PCR values. Mitigation includes combining measurement with Secure Boot, protecting keys by sealing, and enforcing policy on attestation results. See [[Boot-Hardening]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Unmeasured component | Design gap | Attack invisible to verifier | Complete measurement profile |
| Ignored mismatch | Policy failure | Detection without response | Enforced attestation |
| Stale baseline | Change management | False alarms | Baseline updates |
| Log tampering | OS compromise | Misleading evidence | Compare log with PCR values |

### 3.2 Real-world pattern

A common failure is collecting measurements but never comparing them. The organisation believes it has boot integrity because data is recorded. During an incident, the data exists but no baseline identifies the change. Measurement without verification is logging, not detection. See [[TPM-Measurements]].

## 4. Practical implementation: Reading measurements

### 4.1 Linux PCR values

```bash
# Read all Platform Configuration Registers
tpm2_pcrread

# Read a specific register used for boot measurements
tpm2_pcrread sha256:0
```

Purpose and options. `tpm2_pcrread` reads TPM registers. With no argument it prints all banks and registers. `sha256:0` selects the SHA-256 bank and PCR 0, commonly used for firmware measurements. No root is needed if the TPM device is accessible; some systems require membership in the `tss` group. Expected output is a list of registers with hexadecimal values. A common error is "device not found" when no TPM is present or the kernel driver is not loaded. See [[Platform-Configuration-Registers]].

### 4.2 Windows PCR values

```powershell
# Show TPM status
Get-TPM

# Read PCR values using a TPM tool if available
Get-TPM | Format-List
```

Purpose and options. `Get-TPM` reports TPM presence and readiness. Reading PCR values on Windows normally requires a dedicated tool or the Windows API rather than a simple cmdlet. Expected output includes TPM version, manufacturer, and status. See [[TPM-2.0]].

### 4.3 Review the boot log

```bash
# Show kernel messages mentioning the TPM or measurements
journalctl -b -k --no-pager | grep -i "tpm\|pcr" | head -30
```

Purpose and options. `journalctl` shows kernel messages. `grep` filters for TPM terms. Expected output includes TPM driver initialization lines. The full measurement log is usually exposed as a firmware table rather than in the journal. See [[Boot-Log-Analysis]].

> [!note]+ Safety
>
> Do not clear or reset TPM registers on a host. Resetting the TPM can break disk encryption and make data unrecoverable. Use a lab machine.

## 5. Advanced topics: Measured boot at scale

Enterprises use attestation services to check measurements across fleets. A device reports its PCR values and log. The service compares them with expected values for that hardware model and software build. A mismatch can quarantine the device. This turns boot state into an access control input. See [[TPM-Attestation]].

Key sealing uses measurements to protect data. The key is released only when PCR values match. This protects against offline attacks and boot chain tampering. Recovery keys are needed when legitimate changes alter measurements. Managing recovery is an operational cost. Organisations must store recovery keys securely and test the recovery process before they rely on sealing. See [[BitLocker-Integration]].

Research topics include measured boot for virtual machines, attestation of configuration data, and privacy-preserving attestation. Each addresses the practical limits of recording boot state.

### 5.1 Design checklist

Confirm a TPM is present and enabled. Confirm firmware measures boot components. Record expected PCR values per hardware model. Preserve the measurement log. Decide what action follows a mismatch. Test a deliberate boot change in a lab and observe the result. See [[Boot-Hardening]].

## More depth: Building a measured boot system

### 5.2 The measured boot lifecycle

A measured boot system has four phases. First, firmware and boot software measure components into PCRs. Second, the operating system reads the values and the measurement log. Third, a verifier compares them with expected values. Fourth, an action follows: allow access, deny access, request a recovery key, or raise an alert. A system that implements only the first two phases is collecting data, not enforcing policy. The last phase is often forgotten in deployments. See [[TPM-Attestation]].

### 5.3 PCR allocation

The TCG profile defines which PCRs are used for which components. Typical assignments include PCR 0 for firmware, PCR 1 for firmware configuration, PCR 2 for option ROMs, PCR 4 for the bootloader, and PCR 7 for Secure Boot policy. Exact assignments depend on the platform. A verifier must know the mapping to interpret values. Reading all registers without a mapping produces numbers without meaning. See [[Platform-Configuration-Registers]].

### 5.4 The role of the measurement log

PCR values are aggregated, so a mismatch does not say which component changed. The measurement log preserves that detail. Each entry names a component and its hash. A verifier replays the log by extending hashes in order and checks that the result matches the PCR. If they match, the log is consistent with the register. If a component changed, the log entry identifies it. Preserve the log during incident response because it is more diagnostic than the register alone. See [[Boot-Log-Analysis]].

### 5.5 Trusted Boot as a Windows component

Windows Trusted Boot verifies the kernel and boot drivers with signatures. It also measures boot components into the TPM. The two mechanisms are separate but complementary. Verification prevents known bad components from loading. Measurement produces a record for attestation and key sealing. A Windows device can use both without configuration conflict. See [[Trusted-Boot]].

### 5.6 Linux measured boot

On Linux, firmware measures the bootloader. Shim and GRUB can measure the kernel, initial RAM file system, and command line into additional PCRs. A unified kernel image simplifies this because one file covers several components. Systemd provides tools to inspect measurements and bind encryption keys to them. Support varies by distribution, so verify what your system actually measures. See [[Linux-Secure-Boot]].

### 5.7 Sealing and unsealing

Sealing stores a secret with a policy that specifies expected PCR values. The TPM releases the secret only when current values match. An encryption system can use this to unlock automatically on a trusted boot. A change to the boot chain prevents release and falls back to a recovery key. This turns a measurement difference into a concrete protection rather than a log entry. See [[BitLocker-Integration]].

### 5.8 Limitations

Measured boot relies on a verifier acting on results. It does not stop a malicious component from running. It cannot detect a compromise that happens after boot. It also depends on the correctness of firmware that performs the measurements. A compromised firmware could measure falsely, which is why hardware roots of trust matter. See [[Root-of-Trust]].

### 5.9 Operational checklist

Confirm a TPM is present. Confirm measured boot is enabled in firmware. Record expected PCR values per hardware model and build. Preserve measurement logs. Define an action for mismatches. Test a boot change in a lab. Update baselines after approved changes. Review mismatches during incident response. See [[Boot-Hardening]].

## Case study: Measurements collected but never checked

### Background

An organisation enabled measured boot on its fleet and collected TPM values in a central log. The security team believed this provided boot integrity monitoring.

### What happened

During an incident, investigators wanted to know whether a compromised machine had booted modified components. The TPM values were available, but no expected values had been recorded and no alerting rule existed. The team could see that values had changed over time but could not tell which changes were legitimate updates and which were attacks. The data was useless for a decision.

### Response and lesson

The organisation built a baseline for each hardware model and software build. It added a comparison step that flags differences and requires review. It also preserved the measurement log alongside the values so a difference could be explained. They required an approved change record before a baseline was updated, which prevented anyone from hiding an incident by simply accepting new values. The incident showed that evidence only helps when someone defines what is expected and what to do when it differs. See [[TPM-Attestation]] and [[TPM-Measurements]].

A measured system that never compares values with a trusted baseline provides logs but no detection, which is a common gap in real deployments.

Combining verification at boot with measurement afterwards gives both prevention and evidence.

## Related notes

- [[Secure-Boot-Architecture]] — the prevention model.
- [[TPM-2.0]] — the hardware that stores measurements.
- [[Platform-Configuration-Registers]] — where values are stored.
- [[TPM-Measurements]] — how measurement works.
- [[TPM-Attestation]] — reporting values to a verifier.
- [[BitLocker-Integration]] — sealing keys to measurements.

## References

- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [TPM 2.0 Library Specification](https://trustedcomputinggroup.org/resource/tpm-library-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [tpm2-tools documentation](https://tpm2-tools.readthedocs.io/) — tpm2-tools Project. Accessed 2026-11-25.
- [Linux kernel documentation: TPM](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Secure Boot](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
