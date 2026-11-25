---
title: Platform Configuration Registers
aliases:
  - PCRs
tags:
  - operating-system-security
  - boot-security
  - tpm
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Platform Configuration Registers

Platform Configuration Registers (PCRs) are registers inside a TPM that store measurement values. They are updated by an extend operation and cannot be written directly, which makes them hardware-protected evidence of boot state.

> [!info]+ Key idea
>
> PCRs are not overwritten. A new measurement is combined with the old value to produce a new value. This makes the sequence of measurements part of the result and prevents software from forging the record. Even if an attacker knows the final value, they cannot compute a different sequence that produces the same value.

## 1. Fundamentals: What PCRs are

A PCR is a fixed-size register in the TPM. It holds a digest value representing a sequence of measurements. The TCG profile defines which measurements go into which PCR. Common assignments include PCR 0 for firmware, PCR 1 for firmware configuration, PCR 4 for the bootloader, and PCR 7 for Secure Boot policy. Exact assignments depend on the platform, so confirm them on your hardware. See [[TPM-Measurements]].

PCRs are volatile. They reset when the platform resets. This gives each boot a fresh set of values. Persistent keys in the TPM survive, but measurement state does not. This is why a new boot starts with fresh evidence rather than inheriting the previous boot's record. See [[TPM-Architecture]].

> [!note]+ Terminology
>
> "Extend" is the operation that combines a new digest with a register value. "Bank" is a set of PCRs using one hash algorithm. "Digest" is the output of a hash function. "Quote" is a signed report of PCR values.

### 1.1 Why PCRs cannot be forged

Software can read PCRs but cannot set them to arbitrary values. The only update mechanism is extend, which computes a hash of the old value and the new measurement. Reversing this to produce a desired value is not feasible. The order of measurements also matters because each extend depends on the previous value. Two systems can measure the same components in a different order and produce different final values. See [[Measured-Boot]].

### 1.2 Banks and algorithms

TPM 2.0 supports multiple hash algorithms. Each algorithm has its own set of PCRs, called a bank. A platform may extend both SHA-256 and SHA-384 banks. A baseline must record the algorithm because the same PCR number in different banks holds different values. A digest without its bank name is ambiguous. See [[TPM-2.0]].

## 2. Technical internals: The extend operation

The flowchart below shows how a measurement is extended with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Component measured"] --> B["Compute digest of component"]
    B --> C["Read current PCR value"]
    C --> D["Concatenate old value and digest"]
    D --> E["Hash the concatenation"]
    E --> F["Write result to PCR"]
    F --> G["PCR now represents all measurements"]
    G --> H["Verifier replays measurement log"]
```

The digest of a component is combined with the current PCR value and hashed. The result replaces the register value. A verifier replays the measurement log to check that the final value matches. See [[TPM-Measurements]].

### 2.1 The extend formula

The operation can be written as PCR_new = Hash(PCR_old || measurement_digest), where `||` means concatenation. This one-way operation means an attacker who knows the current value cannot compute an earlier value. It also means the order of events is encoded in the final value. See [[TPM-Architecture]].

### 2.2 Reset values

Each PCR has a defined initial value for each algorithm. For SHA-256, many PCRs start as 64 zero bytes. The exact reset value is specified by the TCG. A verifier replays a measurement log starting from this value. A log that starts from any other value is inconsistent with a fresh boot. A mismatch indicates either a different initial state or a modified log. See [[Boot-Log-Analysis]].

### 2.3 Typical assignments

The following assignments are common in PC client platforms.

- PCR 0: core firmware and boot block.
- PCR 1: platform configuration.
- PCR 2: option ROMs.
- PCR 3: option ROM configuration.
- PCR 4: bootloader.
- PCR 5: bootloader configuration.
- PCR 7: Secure Boot policy and keys.

A verifier must confirm assignments for the specific platform rather than relying on memory. The firmware documentation and the measurement log are the best sources for this mapping. See [[Firmware-Security]].

### 2.4 PCRs in sealing

A sealed key carries a policy that references PCR values. The TPM releases the key only when current values match. Disk encryption uses this to unlock only when the boot chain is unchanged. A policy can reference several PCRs so multiple parts of the chain must be correct. See [[BitLocker-Integration]].

### 2.5 PCRs in attestation

An attestation quote contains PCR values signed by an attestation key. A verifier compares the values with expected ones. This gives evidence about the boot state of a remote machine. The verifier must also trust that the measurements were made correctly by the platform. See [[TPM-Attestation]].

## 3. Security analysis: PCR threats

- Wrong PCR referenced. A sealing policy that references an unchanged PCR provides no protection.
- Stale baseline. Expected values that are not updated after legitimate changes cause false alarms. Too many false alarms lead operators to ignore real differences, so baselines must be maintained.
- Algorithm confusion. Comparing a SHA-256 baseline with a SHA-384 value always fails.
- Reset misuse. An attacker who can reset the platform at a chosen moment may influence the measurement sequence. Physical controls reduce this risk.
- Summary values. A PCR value alone does not identify which component changed. The log is needed. Collect the log before rebooting a suspect machine, since some firmware logs are held only in memory. See [[TPM-Measurements]].

> [!warning]+ PCRs record, they do not judge
>
> A PCR value can reflect a malicious component and still be a correct measurement. The value describes what happened, not whether it was acceptable. That judgement belongs to the verifier. A verifier must decide what values are acceptable.

Root cause: PCRs provide evidence, not decisions. Detection includes comparing values and replaying logs. Mitigation includes correct policies, current baselines, and logging of algorithm and PCR assignments. See [[Boot-Hardening]].

### 3.1 Threat summary

| Threat | Prerequisite | Impact | Primary defense |
|---|---|---|---|
| Wrong PCR in policy | Configuration error | Sealing ineffective | Per-model PCR map |
| Stale baseline | Change management | False alarms | Baseline updates |
| Algorithm confusion | Missing metadata | False mismatch | Record bank with value |
| Reset misuse | Platform access | Measurement confusion | Physical controls |

### 3.2 Real-world pattern

A common issue is a machine that requests a BitLocker recovery key after a BIOS update. The firmware measurement in PCR 0 changed, so the sealed key did not release. The machine is working as designed. The change in firmware changed the measurement, so the key was correctly withheld. The fix is to use the recovery key and update the baseline after verifying the change. Never update a baseline without confirming that the change came from an approved update. See [[Secure-Boot-Troubleshooting]].

## 4. Practical implementation: Reading PCRs

### 4.1 Linux PCR values

```bash
# Read all PCR banks and values
tpm2_pcrread

# Read a single bank and register
tpm2_pcrread sha256:0
```

Purpose and options. `tpm2_pcrread` reads registers. With no argument it prints all banks. `sha256:0` selects the SHA-256 bank and PCR 0. Root or `tss` group membership may be needed. Expected output is a list of PCR indices and hexadecimal digests. A common error is a device-not-found message when the TPM is disabled. See [[TPM-2.0]].

### 4.2 Save a baseline

```bash
# Save PCR values to a baseline file
tpm2_pcrread > ./pcr-baseline.txt

# Display the saved baseline
cat ./pcr-baseline.txt
```

Purpose and options. The redirection stores output. Keep the baseline outside the machine being measured. A baseline stored on the same machine could be altered by an attacker. Compare after updates with `diff`. Record the hardware model and firmware version alongside the values. See [[Firmware-Integrity-Monitoring]].

### 4.3 Windows inspection

```powershell
# Confirm TPM readiness before reading measurements
Get-TPM
```

Purpose and options. `Get-TPM` reports TPM status. Reading PCR values on Windows normally needs a dedicated tool or the platform API. Expected output includes version and readiness. See [[Windows-Boot-Process]].

> [!note]+ Safety
>
> Do not reset the TPM or clear PCRs on a host. Resetting breaks sealed keys and can make data unrecoverable.

## 5. Advanced topics: PCRs and policy

PCR values can be combined in complex policies. A policy may require several PCRs to match, or may allow a set of acceptable values. This supports scenarios such as accepting multiple approved bootloaders. The TPM evaluates the policy at use time. See [[TPM-Attestation]].

PCR 7 often holds Secure Boot policy measurements, including keys. A change to keys or a move to setup mode changes PCR 7. Disk encryption policies that include PCR 7 will then refuse to release keys. This is a deliberate link between boot trust configuration and data access. This ties disk access to Secure Boot configuration. See [[UEFI-Variables]].

Research topics include PCR allocation for virtual machines, privacy-preserving attestation, and measurement of runtime state. See [[TPM-Measurements]].

### 5.1 Review checklist

Record all PCR banks and values per hardware model. Record the PCR assignment map. Confirm sealing policies reference the correct PCRs. Confirm baselines are updated after approved changes. Test a deliberate change in a lab. See [[Boot-Hardening]].

## More depth: Working with PCR values

### 5.2 Reading values on Linux

The `tpm2_pcrread` tool prints each PCR in each enabled bank. The output shows a bank name such as `sha256` followed by numbered registers and hexadecimal digests. A tool that reads only one bank can miss relevant values. A baseline built from one bank cannot be compared with values from another. Always capture all banks during an assessment. The TPM device must be accessible; on many systems this requires membership in the `tss` group or root. A device-not-found error usually means the TPM is disabled in firmware. See [[TPM-2.0]].

### 5.3 Replaying a measurement log

A measurement log lists events in order. Each event has a PCR index, a digest, and a description. A verifier starts with the PCR reset value and extends each digest in sequence. If the final value matches the register, the log is consistent. This replay detects an edited log, because changing an entry changes the computed result. It also confirms the log came from the same boot as the register value. It also identifies which component caused a difference. See [[Boot-Log-Analysis]].

### 5.4 PCRs and Secure Boot

PCR 7 commonly records Secure Boot state and key measurements. Enabling or disabling Secure Boot changes this register. Enrolling a machine owner key also changes it. Removing a key changes it as well. Disk encryption policies that include PCR 7 therefore respond to trust configuration changes. This is why a Secure Boot change can trigger a recovery key prompt. See [[UEFI-Variables]].

### 5.5 PCRs and option ROMs

PCR 2 and PCR 3 record option ROM code and configuration. An expansion card with firmware can change these values. Adding or removing a card may therefore trigger a measurement difference that looks like tampering. Firmware that supports measured boot will record the ROM before executing it. A change to a card or its firmware is therefore visible. This is one reason hardware inventory matters for attestation baselines. See [[BIOS]].

### 5.6 PCR allocation differences

The TCG profile gives guidance, but platform vendors may extend additional values or use different assignments. A verifier must use the map for the actual hardware. Two machines of different models can have different PCR contents even with the same operating system. Baselines should be per hardware model, not global. A baseline built from one model and applied to another creates meaningless alerts. See [[Firmware-Security]].

### 5.7 Summary values and diagnosis

A PCR value is an aggregate. It cannot tell you which component changed. The measurement log is required for diagnosis. During incident response, collect both. If the log is missing, a mismatch can still be detected but not explained. The register proves that something changed but not what. This is why some systems persist the log to disk after boot. See [[TPM-Measurements]].

### 5.8 Common misconceptions

A common misconception is that PCRs can be set directly by an administrator. They cannot; only extend is allowed. Another is that all PCRs change at every boot. Only measured components cause extends, so an unchanged component leaves its value stable across boots on the same platform. A third is that a matching PCR value proves the system is safe. It proves the measured components match a baseline, which is a narrower claim. See [[Measured-Boot]].

### 5.9 Review checklist

Record all bank names and values. Record the PCR assignment map for each platform. Preserve the measurement log. Include firmware and kernel versions in the baseline. Update the baseline only after an approved change. Test a deliberate change in a lab and confirm the expected PCR changes. This confirms that the policy covers what you believe it covers. See [[Boot-Hardening]].

## Case study: Comparing the wrong PCR bank

### Background

An administrator recorded PCR values from a Linux system and compared them after a firmware update. The values appeared completely different, and the administrator suspected an attack.

### What happened

Investigation showed that the first capture came from the SHA-256 bank and the second from the SHA-384 bank. Both were valid, but they were different sets of registers. The machine had not changed. The administrator had omitted the algorithm name from the baseline.

### Response and lesson

The team rewrote the baseline format to include the bank name with each value. They added the firmware version and kernel version. The new baseline format also recorded the hash algorithm and the full measurement log path. They also recorded the measurement log so any real change could be attributed to a component. The incident shows that metadata matters as much as the digest. They made the baseline format mandatory for all future measurements and added it to their runbook. See [[TPM-Measurements]].

Recording the bank name with each value prevents a false mismatch when a platform extends more than one hash algorithm.

A baseline that records only digest values, without context, is difficult to use during an investigation.

## Related notes

- [[TPM-2.0]] — TPM version and banks.
- [[TPM-Architecture]] — internal structure.
- [[TPM-Measurements]] — how values are produced.
- [[Measured-Boot]] — the boot process.
- [[TPM-Attestation]] — signed reports.
- [[BitLocker-Integration]] — sealed keys.

## References

- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [TPM 2.0 Library Specification](https://trustedcomputinggroup.org/resource/tpm-library-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [tpm2-tools documentation](https://tpm2-tools.readthedocs.io/) — tpm2-tools Project. Accessed 2026-11-25.
- [Linux kernel documentation: TPM](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: TPM overview](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/trusted-platform-module-overview) — Microsoft. Accessed 2026-11-25.
- [Measured Boot documentation](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/secure-the-windows-10-boot-process) — Microsoft. Accessed 2026-11-25.
