---
title: TPM Measurements
aliases:
  - TPM Measurement Process
tags:
  - operating-system-security
  - boot-security
  - tpm
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TPM Measurements

TPM measurements are the hashes of boot components recorded in Platform Configuration Registers during startup. They form the evidence used for measured boot, key sealing, and attestation.

> [!info]+ Key idea
>
> Each boot component is hashed and the hash is extended into a PCR before the component runs. The resulting values describe exactly what booted, and software cannot forge them.

## 1. Fundamentals: What is measured

During measured boot, firmware and boot software hash each component before loading it. The hash is a fixed-length fingerprint of the component's bytes. It is extended into a PCR. The process continues through the boot chain. Each extend depends on the previous value, so the final result is sensitive to order. The final PCR values represent the sequence of components that ran. They do not represent components that were skipped, which is why measurement coverage must be reviewed. See [[Measured-Boot]] and [[Platform-Configuration-Registers]].

Measurement differs from verification. Verification blocks a component that fails a check. Measurement allows the component to run and records it. A verifier decides later whether the record is acceptable. The decision may be automatic, as with an attestation service, or manual during an investigation. This makes measurement useful where blocking a component would harm availability. See [[Signature-Verification]].

> [!note]+ Terminology
>
> A "measurement event" is one component hashed and recorded. A "measurement log" is the ordered list of events. "Replay" means recomputing PCR values from the log. "PCR index" identifies which register received a measurement.

### 1.1 What is typically measured

Firmware measures its own code, boot entries, and option ROMs. The bootloader measures the kernel and initial RAM file system where supported. Windows measures its boot components as part of Trusted Boot. Linux measures through shim and GRUB when configured. See [[Windows-Boot-Process]] and [[Linux-Boot-Process]].

### 1.2 Why measurement matters

Measurement gives evidence that survives compromise of the operating system. A malicious operating system can change files but cannot rewrite a PCR. This makes measurement valuable during incident response because the evidence is held outside the compromised system. It answers what booted even when the operating system's own records have been altered. It also supports key sealing, which protects data when the boot state changes. See [[BitLocker-Integration]].

### 1.3 Historical background

The Trusted Computing Group defined measured boot for PC clients. The goal was to let a verifier learn the boot state even when prevention was not possible. This design underpins attestation and disk encryption key protection. It remains relevant where an organisation does not want to block any boot component. See [[TPM-2.0]].

## 2. Technical internals: The measurement process

The flowchart below shows measurement and logging with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Component about to run"] --> B["Compute hash of component"]
    B --> C["Extend hash into assigned PCR"]
    C --> D["Write event to measurement log"]
    D --> E["Component executes"]
    E --> F["Next component measured"]
    F --> G["Final PCR values stored"]
    G --> H["Verifier replays log"]
    H --> I{"Replay matches PCRs"}
    I -->|Yes| J["Log is consistent"]
    I -->|No| K["Log or PCRs altered"]
```

Each component is hashed, extended into a PCR, and recorded in the log before it executes. A verifier replays the log and compares the result with the PCRs. A match shows consistency. See [[Platform-Configuration-Registers]].

### 2.1 The measurement log

The log records each event with the PCR index, the digest, and a description. Firmware writes it to memory during boot. The TPM itself does not store the log, which is a frequent source of confusion. The operating system can read it after startup. Linux exposes it through the kernel under securityfs. Windows provides it through the platform API. Some systems persist the log to disk for later analysis. Without persistence, the log is lost when the machine powers off. See [[Boot-Log-Analysis]]. See [[Boot-Log-Analysis]].

### 2.2 Replay and verification

Replay starts from the PCR reset value and extends each log digest in order. The computed final value must equal the register. A mismatch means the log was changed or came from a different boot. Either way it should not be trusted as evidence for the current system. Replay also identifies which event caused a difference from a baseline. See [[TPM-Attestation]].

### 2.3 Which values are compared

A verifier compares PCR digests with expected values. Expected values may be exact digests or policies that allow several values. Exact values are strict but need updating after every change. That strictness is valuable during investigations because any difference is significant. Policies are flexible but harder to reason about. A mistake in a policy can accept a value that should have been rejected. Most deployments use exact values per hardware model and software build. See [[Boot-Hardening]].

### 2.4 Linux measurement tools

Linux exposes measurements through securityfs and tools such as `tpm2_pcrread`. A tool can read PCR values and, where available, the event log. Systemd provides functionality to bind encryption keys to measurements. Support varies by distribution. See [[Linux-Secure-Boot]].

### 2.5 Windows measurement tools

Windows records boot measurements and can report them through device health attestation. `Get-TPM` shows TPM status. Reading the full log needs a platform API or a dedicated tool. BitLocker uses measurements for key release. See [[Windows-Secure-Boot]].

### 2.6 Measurement gaps

A component that is not measured creates a blind spot. Gaps can occur when a bootloader does not support measurement or when a platform does not measure configuration data. Review the measurement log to see what was actually measured rather than assuming coverage. A gap cannot be closed by a verifier that only compares the values that exist. See [[Chain-of-Trust]].

## 3. Security analysis: Measurement threats

- Missing measurements. An attacker changes a component that was not measured.
- Edited log. A compromised operating system can alter the in-memory log, but replay detects this.
- Stale expectations. Baselines that are not updated cause false alarms.
- Summary confusion. A PCR value does not identify the changed component. See [[Platform-Configuration-Registers]].

> [!warning]+ Measurement alone does not stop an attack
>
> A malicious component can boot and be measured. Security depends on a verifier acting on the difference. See [[Measured-Boot]].

Root cause: measurement produces evidence, not prevention. Detection includes comparing values and replaying logs. Mitigation includes complete measurement coverage, protected baselines, and enforced policy. See [[Boot-Hardening]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Unmeasured component | Design gap | Change invisible | Review measurement log |
| Edited log | OS compromise | Misleading evidence | Replay against PCRs |
| Stale baseline | Change management | False alarms | Baseline updates |
| Summary confusion | Missing log | Slow diagnosis | Preserve log |

### 3.2 Real-world pattern

A common investigation question is whether a machine booted a modified kernel. The answer comes from comparing PCR values with a known-good baseline and replaying the log to identify the event. Without a baseline, the values are just numbers. A baseline must be built from a trusted build of the same hardware model and software version. See [[TPM-Attestation]].

## 4. Practical implementation: Reading measurements

### 4.1 Linux PCR values and log

```bash
# Read PCR values
tpm2_pcrread

# List the measurement log exposed by the kernel
ls /sys/kernel/security/tpm0/ 2>/dev/null

# Show boot-related kernel messages
journalctl -b -k --no-pager | grep -i "tpm\|ima" | head -30
```

Purpose and options. `tpm2_pcrread` reads registers. The `ls` checks for the binary measurement log. The journal search finds TPM and integrity messages. Root may be needed for securityfs. Expected output includes PCR values, a binary log file, and kernel messages. A common error is a missing path when the kernel was built without the feature. See [[Platform-Configuration-Registers]].

### 4.2 Windows TPM status

```powershell
# Confirm TPM is ready
Get-TPM
```

Purpose and options. `Get-TPM` reports TPM presence and readiness. Reading needs no elevation. Expected output includes version and status. Reading the full log requires platform APIs or vendor tools. See [[TPM-2.0]].

> [!note]+ Safety
>
> Do not reset the TPM on a host. Clearing measurement state breaks sealed keys. Use a lab machine.

## 5. Advanced topics: Measurement coverage

A complete measurement chain starts with firmware and ends with the kernel. Each layer must extend the chain. Firmware measures the bootloader. The bootloader measures the kernel and initial RAM file system. Some systems measure configuration data as well. Review the log to confirm coverage. See [[Chain-of-Trust]].

Unified kernel images simplify measurement. One file contains the kernel, initial RAM file system, and command line, so one measurement covers all three. Closing the configuration gap is a major benefit. See [[Initramfs]].

Research topics include measured boot for virtual machines, measurement of runtime state, and privacy-preserving attestation. Each extends the idea of durable boot evidence beyond a single physical machine. See [[TPM-Attestation]].

### 5.1 Review checklist

Read PCR values and record bank names. Preserve the measurement log. Replay the log to confirm consistency. Compare with a per-model baseline. Identify gaps in measurement coverage. Update baselines only after approved changes. See [[Boot-Hardening]].

## More depth: Measurement in practice

### 5.2 What firmware measures first

Firmware measures its own code before handing control to the bootloader. It may also measure boot entries, platform configuration, and option ROMs. The exact list depends on the firmware and the TCG profile. The first measurement is often called the root of trust for measurement because everything after it depends on it. If firmware measures falsely, later records are unreliable. Hardware roots of trust address this by verifying the first firmware code before it runs. This is why measurement and verification are usually deployed together. See [[Root-of-Trust]].

### 5.3 The bootloader's responsibility

Firmware measures the bootloader but not necessarily the kernel. The bootloader must continue the chain by measuring the kernel and initial RAM file system. Windows does this through Trusted Boot. Linux does it through shim and GRUB when configured. A bootloader that does not measure what it loads creates a gap that attestation cannot see. Review the log to confirm that each expected component appears. The absence of an event is as important as the presence of an unexpected one. See [[Bootloaders]].

### 5.4 Configuration as evidence

Configuration data such as the kernel command line is often not measured. An attacker who changes a parameter can alter security behaviour without changing the kernel image. Unified kernel images solve this by bundling the command line with the kernel so one measurement covers it. Where that is not possible, record the command line separately and compare it as configuration data. Review the baseline after any change to kernel parameters. See [[Linux-Boot-Process]].

### 5.5 Event log formats

The TCG defines a binary log format. Each entry contains a PCR index, a digest, and event data. A parser converts this into readable entries. The event data often includes the file path or a description. Different firmware may use different description strings, so a baseline should be built from the same platform type. Comparing logs across hardware models produces false differences. See [[Boot-Log-Analysis]].

### 5.6 Replay tools

A replay tool reads the log, starts from the defined PCR reset value, and extends each digest. It prints the computed values for comparison with the TPM. Replay confirms that the log and registers correspond to the same boot. It should be the first step before treating any log as evidence. It is an important step before trusting the log as evidence. A log that fails replay should be treated as unreliable. See [[Platform-Configuration-Registers]].

### 5.7 Sealing based on measurements

A sealed key uses a policy that references PCR values. When the operating system asks the TPM to unseal the key, the TPM checks the current values. A match releases the key. A difference leaves the key sealed and the machine asks for recovery. This turns a measurement change into a concrete protection rather than a silent event. This is how disk encryption can unlock automatically on a trusted boot. See [[BitLocker-Integration]].

### 5.8 Common misconceptions

A common misconception is that measurements are written to disk by the TPM. The TPM holds the PCR values; the log is written to memory by firmware. Persistence of the log is the operating system's job. Another misconception is that a measurement can be removed. Extend is one-way, so past events remain part of the value until the platform resets. A new boot starts a fresh sequence. A third is that measurements prove safety. They prove only that components match what was measured. See [[Measured-Boot]].

### 5.9 Review checklist

Read all PCR banks. Preserve the binary log. Replay the log and compare with register values. Compare with a baseline built for the same hardware model. Identify unmeasured components in the chain. Confirm that sealing policies reference the correct values. Update baselines after approved changes only. See [[Boot-Hardening]].

## Case study: Identifying a changed bootloader from a log

### Background

An organisation was asked whether a laptop had booted a modified bootloader during a suspected incident. The machine had been running for several days.

### What happened

Investigators read the PCR values and the measurement log. They replayed the log and confirmed it matched the registers. They compared the bootloader event with a known-good baseline for that model and found a different digest. The log entry named the exact file that had been measured, which pointed investigators to the modified component in the EFI System Partition.

### Response and lesson

The team rebuilt the machine from trusted media and preserved both the log and the register values as evidence. They also wrote a short procedure for collecting these values so future investigations would not depend on individual expertise. They noted that the log identified the component because it was preserved; without it they would have known only that something changed. They also compared the log with the known-good baseline for that model, which confirmed the digest difference was not a hardware change. They added log preservation to their incident response procedure. See [[Boot-Log-Analysis]].

Recording what ran is useful only when a verifier compares the record with an expected value.

Preserving the measurement log allows an analyst to identify which component changed after a mismatch is found.

A value that differs from the baseline is a prompt to investigate, not automatic proof of an attack.

## Related notes

- [[TPM-2.0]] — TPM version and functions.
- [[TPM-Architecture]] — internal structure.
- [[Platform-Configuration-Registers]] — measurement storage.
- [[Measured-Boot]] — the boot process.
- [[TPM-Attestation]] — reporting values.
- [[Boot-Log-Analysis]] — log analysis.

## References

- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [TPM 2.0 Library Specification](https://trustedcomputinggroup.org/resource/tpm-library-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [tpm2-tools documentation](https://tpm2-tools.readthedocs.io/) — tpm2-tools Project. Accessed 2026-11-25.
- [Linux kernel documentation: securityfs](https://www.kernel.org/doc/html/latest/security/index.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: TPM overview](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/trusted-platform-module-overview) — Microsoft. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
