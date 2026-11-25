---
title: TPM Attestation
aliases:
  - Remote Attestation
tags:
  - operating-system-security
  - boot-security
  - tpm
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TPM Attestation

TPM attestation is the process of reporting a system's measured boot state to a verifier in a way that proves the report came from a genuine TPM and was not altered.

> [!info]+ Key idea
>
> A TPM signs a quote containing PCR values. A verifier checks the signature and compares the values with expected ones. The result is evidence about how a remote machine booted. It is evidence about the past, not a guarantee about current behavior.

## 1. Fundamentals: Proving boot state to another machine

Measured boot records what ran, but a remote verifier needs proof that the record is genuine. Attestation provides that proof. The TPM signs a report containing PCR values using a key whose public half is known to the verifier. An attacker who controls the operating system cannot forge the signature or change the values inside the TPM. They can control what the agent sends, but they cannot make the TPM sign a value it does not hold. See [[TPM-Measurements]] and [[TPM-Architecture]].

Attestation answers a different question from Secure Boot. Secure Boot asks whether this machine should run a component. Attestation asks whether a machine that already booted can be trusted for some purpose, such as accessing a network. The decision is made by a verifier, not by the machine itself. See [[Secure-Boot-Architecture]].

> [!note]+ Terminology
>
> A "quote" is a signed report of PCR values. An "attestation key" signs quotes. An "Endorsement Key" is the unique identity key fused into the TPM. A "verifier" checks the report. "Privacy CA" is an authority that certifies attestation keys without revealing device identity.

### 1.1 Parties in attestation

Three parties are involved. The attestor is the machine being checked. It runs an agent that requests quotes and sends them to the verifier. The verifier decides whether the state is acceptable. A certificate authority or privacy authority may certify that the attestation key belongs to a genuine TPM. Without such certification, a software program could claim to be a TPM. See [[TPM-2.0]].

### 1.2 Historical background

Attestation was part of the original Trusted Computing Group design. It supports scenarios where a machine's boot state affects access to resources. Windows device health attestation and enterprise zero-trust systems are modern examples. See [[Windows-Secure-Boot]].

## 2. Technical internals: The attestation flow

The flowchart below shows attestation with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Verifier sends a nonce"] --> B["Attestor requests a quote"]
    B --> C["TPM reads PCR values"]
    C --> D["TPM signs values with attestation key"]
    D --> E["Attestor sends quote and certificate"]
    E --> F["Verifier checks key certificate"]
    F --> G{"Certificate trusted"}
    G -->|No| H["Reject report"]
    G -->|Yes| I["Verifier compares PCR values"]
    I --> J{"Values match expected"}
    J -->|No| K["Device flagged"]
    J -->|Yes| L["Device trusted"]
```

The verifier sends a nonce to prevent replay. The TPM reads PCR values and signs them with an attestation key. The verifier checks the key certificate and compares the values with expected ones. Both checks are required; a valid key alone says nothing about boot state. See [[Platform-Configuration-Registers]].

### 2.1 The role of the nonce

A nonce is a random value chosen by the verifier and included in the quote. It proves the quote was produced for this request. Without a nonce, an attacker could replay an old quote from a time when the machine was trusted. The nonce must be unpredictable and used only once. See [[Boot-Hardening]].

### 2.2 Attestation keys and privacy

Using the Endorsement Key directly for every quote would let a verifier track a device across sessions. Attestation protocols create a fresh key for each session or purpose and certify it against the Endorsement Key. A privacy authority can issue a certificate without revealing the device identity to every verifier. This is important when devices connect to multiple services that should not be able to correlate them. See [[TPM-2.0]].

### 2.3 Expected values

The verifier holds expected PCR values for each hardware model and software build. A match means the measured components are as expected. A policy can allow a set of values to support multiple approved builds. This is simpler than maintaining one baseline per build but reduces strictness. Expected values must be updated after approved changes. A change without review should be treated as a potential incident rather than a reason to accept new values. See [[TPM-Measurements]].

### 2.4 Quote contents

A quote contains PCR values and the nonce, signed by the attestation key. It does not contain the full measurement log. The log may be sent separately so a verifier can explain a difference. A quote that differs from the baseline cannot be diagnosed without the log. Replay of the log confirms it matches the quoted values. See [[Boot-Log-Analysis]].

### 2.5 Binding and attestation

Binding uses a key that only a specific TPM can use. Attestation proves the state of a specific TPM. Some systems combine both: a key is released only to the expected TPM and only when its state matches. Disk encryption uses similar ideas. See [[BitLocker-Integration]].

### 2.6 Windows device health attestation

Windows device health attestation reports Secure Boot and Trusted Boot state to a service. The service compares the report with policy. A device that fails can be denied access to corporate resources. This applies boot state to an access decision. The service reports which component differed so administrators can investigate. See [[Windows-Secure-Boot]].

## 3. Security analysis: Attestation threats

- Replay attack. An old quote is reused. A nonce prevents this.
- Fake TPM. An attacker presents a software implementation as a real TPM. A certificate from a trusted authority prevents this. The verifier must check the certificate chain before trusting any values in the quote.
- Stale expected values. An outdated baseline rejects legitimate machines or accepts changed ones.
- Missing log. A quote without a log identifies a difference but not its cause. Preserve the log before rebooting a machine under investigation.
- Privacy leakage. Repeated quotes can identify a device if keys are reused. See [[Boot-Hardening]].

> [!warning]+ Attestation reports state, not safety
>
> A machine can match expected measurements and still be compromised after boot. Attestation is one input to an access decision, not proof of overall security. A compromised but measured kernel would still produce matching values.

Root cause: trust in a report depends on keys, certificates, and expected values. Detection includes comparing reports and monitoring failures. Mitigation includes nonces, certified keys, current baselines, and policy enforcement. See [[Measured-Boot]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Replay | Captured old quote | False trust | Fresh nonce |
| Fake TPM | Software emulation | Forged evidence | Vendor certificate |
| Stale baseline | Change management | Wrong decision | Baseline updates |
| Missing log | Log not preserved | Slow diagnosis | Send and preserve log |

### 3.2 Real-world pattern

A common problem is a device that fails attestation after a firmware update because expected values were not updated. The device is healthy but denied access. The fix is to verify the update and then update the baseline. The team added a rule that baseline changes require an approved change record. See [[Secure-Boot-Troubleshooting]].

## 4. Practical implementation: Inspecting attestation readiness

### 4.1 Linux TPM readiness

```bash
# Confirm TPM device presence
ls /dev/tpm* 2>/dev/null

# Read PCR values
tpm2_pcrread

# List available capabilities
tpm2_getcap properties-fixed
```

Purpose and options. `ls` checks device nodes. `tpm2_pcrread` shows values. `tpm2_getcap` shows properties. Root or `tss` membership may be needed. Expected output includes device files, digests, and properties. A common error is a device-not-found message when the TPM is disabled. See [[TPM-2.0]].

### 4.2 Windows readiness

```powershell
# Report TPM status for attestation readiness
Get-TPM
```

Purpose and options. `Get-TPM` reports presence, version, and readiness. Reading needs no elevation. Expected output includes a TPM version and status. An attestation client also needs network access and enrollment with a verifier. Without enrollment, the verifier has no key to check the quote against. See [[Windows-Secure-Boot]].

> [!note]+ Safety
>
> Do not clear or reset the TPM on a host. Attestation keys and sealed keys would be lost. Use a lab machine.

## 5. Advanced topics: Attestation at scale

Fleet attestation collects quotes from many devices and compares them with baselines. A device that fails is quarantined or given limited access. The quarantine should come with a clear remediation path so users are not left without a way to resolve the issue. This turns boot state into an access control input. The verifier must be protected because it holds the trust decisions. It should run on a separate, well-managed system. An attacker who changes the baseline can make any device appear trusted. Store the baseline separately from the devices being measured. Back it up with the same care as signing keys. See [[Boot-Hardening]].

Privacy is a design concern. Repeated quotes can link a device across services. Protocols use fresh attestation keys and privacy authorities to reduce linkage. Organisations should decide how much identity disclosure is acceptable. A use case that only needs a yes or no answer about boot health does not need full device identity. See [[TPM-2.0]].

Research topics include attestation of virtual machines, runtime attestation, and post-quantum attestation keys. Each explores how the idea of proving state extends beyond a single boot. See [[Measured-Boot]].

### 5.1 Review checklist

Confirm a TPM is present. Record expected PCR values per hardware model. Ensure quotes include a fresh nonce. A nonce that repeats is not fresh. Preserve measurement logs. Define an action for a failed comparison. Update baselines only after approved changes. Protect the verifier. See [[Boot-Hardening]].

## More depth: Attestation design and operation

### 5.2 The trust chain in attestation

Attestation has its own trust chain. A certificate authority certifies that an Endorsement Key belongs to a genuine TPM. That key certifies an attestation key. The attestation key signs the quote. The verifier trusts the authority, then the key, then the quote. If any link is missing, the report cannot be trusted. Organisations should test the failure path by presenting a quote with an invalid certificate and confirming it is rejected. Organisations using attestation must maintain this chain and verify certificates correctly. See [[TPM-Architecture]].

### 5.3 Quote versus full report

A quote is small and contains only PCR values and the nonce. A full attestation report may also include the event log, certificates, and platform information. A verifier usually requests both. The quote proves the values are genuine. The log explains them. Sending just one of the two leaves the verifier with either unauthenticated detail or unexplained values. Sending only the quote leaves the verifier unable to diagnose a mismatch. See [[TPM-Measurements]].

### 5.4 Expected value management

Expected values must be maintained for each hardware model and software build. A change to firmware, bootloader, or kernel changes measurements. The organisation must decide whether the change is approved before updating the baseline. Updating a baseline without review defeats attestation because an attacker's change would simply be accepted. Baseline updates must follow a documented approval step. This process is the main operational cost. See [[Boot-Hardening]].

### 5.5 Decisions based on attestation

A verifier can allow, deny, or quarantine a device. It can also grant limited access while remediation occurs. The decision should be explicit and documented. A verifier that reports results but never acts on them provides only logging. A system that collects attestation results but never acts on them provides no security benefit. This is the same lesson as measured boot without a verifier. See [[Measured-Boot]].

### 5.6 Privacy considerations

Attestation can reveal which device is connecting. Repeated use of one attestation key makes devices traceable. Protocols address this by creating fresh keys and using privacy authorities. An organisation should decide whether device identity is required for its use case. Where it is not, privacy-preserving protocols are preferable. See [[TPM-2.0]].

### 5.7 Limitations

Attestation reports state at boot. It does not prove that the system is free of malware that arrived later. It also depends on the correctness of the platform that made the measurements. A compromised firmware can measure falsely. Hardware roots of trust and runtime security tools cover these gaps. See [[Root-of-Trust]].

### 5.8 Common misconceptions

A common misconception is that attestation encrypts communication. It does not; it produces a signed report. Another is that a matching quote proves a machine is safe. It proves the measured components matched a baseline. A third is that the TPM sends the report by itself. An agent on the machine requests the quote and sends it, so the agent can be compromised. The verifier must rely on the signature and freshness check, not on the agent's claims. This is why a nonce is essential. See [[TPM-Measurements]].

### 5.9 Review checklist

Confirm TPM presence and certificates. Confirm the verifier uses a fresh nonce. Confirm expected values are maintained per hardware model. Confirm logs are collected with quotes. Define and test the action on a failed comparison. Protect the verifier and its baseline store. See [[Boot-Hardening]].

## Case study: Replayed quote accepted as proof

### Background

A service accepted a TPM quote as evidence that a device was healthy. It did not include a nonce in the request.

### What happened

An attacker captured a valid quote from a healthy device. Later, from a compromised device, the attacker sent the captured quote. The service accepted it because the signature and values were valid. It did not notice that the report was old.

### Response and lesson

The team added a random nonce to every request and required the quote to contain it. They also checked the timestamp recorded by the verifier and added an expiry to accepted quotes. They reviewed prior connections to see how long the replayed quote had been accepted. The incident shows that a cryptographically valid report can still be stale. Freshness is a separate requirement from authenticity. They added the same check to other services that consumed TPM reports. See [[Boot-Hardening]].

Freshness and key identity are separate requirements from the measurement values themselves.

A verifier must be protected, since a changed baseline would make every report appear acceptable.

Devices that fail attestation should have a documented remediation path so users are not left without access.

## Related notes

- [[TPM-2.0]] — TPM features.
- [[TPM-Architecture]] — attestation keys.
- [[TPM-Measurements]] — values being reported.
- [[Measured-Boot]] — the source of measurements.
- [[Windows-Secure-Boot]] — device health attestation.
- [[BitLocker-Integration]] — bound keys.

## References

- [TCG Attestation Protocol Specification](https://trustedcomputinggroup.org/resource/attestation/) — Trusted Computing Group. Accessed 2026-11-25.
- [TPM 2.0 Library Specification](https://trustedcomputinggroup.org/resource/tpm-library-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [tpm2-tools documentation](https://tpm2-tools.readthedocs.io/) — tpm2-tools Project. Accessed 2026-11-25.
- [Microsoft Learn: Device health attestation](https://learn.microsoft.com/en-us/windows/client-management/device-health-attestation/device-health-attestation) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: TPM overview](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/trusted-platform-module-overview) — Microsoft. Accessed 2026-11-25.
