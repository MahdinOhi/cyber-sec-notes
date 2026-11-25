---
title: Firmware Integrity Monitoring
aliases:
  - Firmware Monitoring
tags:
  - operating-system-security
  - boot-security
  - detection
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Firmware Integrity Monitoring

Firmware integrity monitoring is the practice of checking that firmware and boot components have not changed without authorisation. It applies to the layers that run before the operating system and are often overlooked by endpoint security tools. It combines baselines, version tracking, measurement comparison, and alerting. Each component depends on the ones before it. Without a baseline, comparison has no reference. Without comparison, alerting has no trigger.

> [!info]+ Key idea
>
> Monitoring turns boot state into a measurable, comparable value that can be tracked over time. A change is detected by comparing current state with a trusted baseline, not by inspecting a screen or trusting a running system. The baseline is the reference that gives the data meaning. Without it, a sequence of readings is just a history of numbers.

## 1. Fundamentals: What to monitor

Firmware and boot state include firmware version, firmware configuration, boot entries, Secure Boot keys, boot components, and TPM measurements. Any of these can change during an attack. Monitoring records expected values and compares them over time. A change in any one of them is a reason to ask what happened. Some changes are routine, but routine does not mean harmless. See [[Firmware-Security]] and [[Firmware-Persistence]].

Monitoring differs from a one-time check in both scope and purpose. A check gives a snapshot and answers a question once. It cannot show a trend across weeks. Monitoring records history and detects change. It also supports investigations by showing when a value first differed from the baseline. Historical data turns a current observation into a timeline that supports attribution. See [[Boot-Log-Analysis]].

> [!note]+ Terminology
>
> A "baseline" is a set of expected values. "Drift" means a difference from the baseline. "Telemetry" is data collected from a system for analysis. "Attestation" is a signed report of state. "Inventory" is a record of hardware and versions.

### 1.1 Data sources

Useful sources include firmware version from DMI, Secure Boot variables, boot entries, hashes of boot files, TPM PCR values, measurement logs, and system event logs. Not every platform exposes every source. Each source covers a different part of the boot chain. Together they provide a more complete picture than any single command. See [[UEFI-Variables]] and [[Platform-Configuration-Registers]].

### 1.2 Why monitoring is needed

Prevention controls such as Secure Boot block many changes before they can affect the boot chain. They do not detect abuse of signed vulnerable components, configuration changes, or firmware flaws that occur before verification. Monitoring covers these gaps by detecting differences. It is a detection layer, not a replacement for prevention. See [[Secure-Boot-Architecture]].

### 1.3 Historical background

Early firmware management relied on manual inventory recorded in spreadsheets. That approach was slow and easy to neglect. The growth of firmware attacks led to automated collection of firmware versions and measurements. Manual processes could not keep pace with large fleets. Modern endpoint and device management tools include firmware reporting. This makes monitoring part of ordinary operations rather than a special project. It also provides a consistent data format for comparison across many devices. See [[Boot-Hardening]].

## 2. Technical internals: A monitoring pipeline

The flowchart below shows a monitoring pipeline with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Collect state from device"] --> B["Firmware version and boot entries"]
    B --> C["Boot file hashes and Secure Boot state"]
    C --> D["TPM PCR values and measurement log"]
    D --> E["Send to central store"]
    E --> F["Compare with baseline"]
    F --> G{"Difference found"}
    G -->|No| H["Record as normal"]
    G -->|Yes| I["Raise alert for review"]
    I --> J["Investigate and approve or remediate"]
```

The pipeline collects multiple state sources, sends them to a central store, and compares them with a baseline. The diagram shows that collection alone is not enough; comparison and response are part of the process. A difference raises an alert and starts a review process. Without the review, the alert has no effect. See [[TPM-Attestation]].

### 2.1 Baseline creation

Create the baseline from a trusted device with an approved image. Record firmware version, boot entries, key variables, boot file hashes, and PCR values. Include the hardware model and software build so comparisons are meaningful. Two different models will not have identical PCR values, even with the same operating system. Store the baseline outside the device and protect it with access control. A baseline stored on the monitored machine is not trustworthy. See [[Bootkits]].

### 2.2 Collection methods

On Linux, commands such as `dmidecode`, `efibootmgr`, `mokutil`, `tpm2_pcrread`, and `sha256sum` collect state. On Windows, `Get-ComputerInfo`, `bcdedit`, `Get-SecureBootUEFI`, `Get-TPM`, and `manage-bde` provide similar data. Automate collection with a script and send results centrally. Manual collection is useful for spot checks but does not scale. It also produces inconsistent data that is difficult to compare. Use a fixed output format for automation. See [[Boot-Log-Analysis]].

### 2.3 Comparison logic

Comparison should distinguish expected changes from suspicious ones. Firmware updates and kernel updates legitimately change values. A change with an approved change record can update the baseline. A change without one triggers investigation. This simple rule keeps monitoring useful. See [[Boot-Hardening]].

### 2.4 Alerting

Alerts should be specific. A report that says "firmware changed" without identifying the version or component is hard to act on. Include the old and new values, the device, the time, and the source that reported the change. Prioritise differences that affect boot code or keys, since those can change what runs before defenses. See [[Boot-Log-Analysis]].

### 2.5 Measurement comparison

TPM PCR values are strong evidence because software cannot forge them. Compare them with per-model baselines. Include the hash algorithm and PCR assignments. A digest without its bank name is ambiguous. A difference may require the measurement log to explain. See [[TPM-Measurements]].

## 3. Security analysis: Monitoring threats

- Stale baseline. A baseline not updated after approved changes creates noise.
- Baseline poisoning. An attacker who changes the baseline hides their change.
- Partial collection. Missing a data source leaves a blind spot.
- Alert fatigue. Too many alerts cause operators to ignore them. See [[Boot-Hardening]].

> [!warning]+ Protect the baseline store
>
> An attacker who can edit the baseline can make any change appear normal. Treat the baseline store as a security control with access control and audit.

### 3.1 Threat summary

| Weakness | Effect | Mitigation |
|---|---|---|
| Stale baseline | False positives | Change-controlled updates |
| Baseline poisoning | Undetected change | Access control and audit |
| Partial collection | Blind spots | Complete data source list |
| Alert fatigue | Ignored alerts | Prioritisation and tuning |

### 3.2 Real-world pattern

A device reports a firmware version different from the baseline. Investigation shows it was a legitimate vendor update applied without a change record. The fix was not technical but procedural: link updates to change records. See [[Firmware-Security]].

## 4. Practical implementation: Manual checks

### 4.1 Linux state collection

```bash
# Firmware version
sudo dmidecode -t 0

# Boot entries
efibootmgr -v

# Secure Boot state
mokutil --sb-state

# Boot file hashes
sha256sum /boot/vmlinuz-* /boot/initrd.img-*

# TPM PCR values
tpm2_pcrread
```

Purpose and options. Each command collects one part of boot state. Root is needed for DMI and raw files. Expected output includes version details, boot paths, a state, hashes, and PCR values. Save results centrally with the device identity and collection time. See [[TPM-2.0]].

### 4.2 Windows state collection

```powershell
Get-ComputerInfo -Property BiosVersion, BiosManufacturer, BiosReleaseDate
Confirm-SecureBootUEFI
Get-SecureBootUEFI -Name db | Format-List
bcdedit /enum all
Get-TPM
manage-bde -status
```

Purpose and options. These commands collect firmware, boot, and encryption state. Reading needs no elevation. Expected output includes tables and byte arrays. Compare with recorded baselines for the same hardware model. See [[Windows-Secure-Boot]].

> [!note]+ Safety
>
> These commands are read-only. Do not modify firmware or boot configuration during inspection.

## 5. Advanced topics: Enterprise monitoring

Fleet monitoring centralises boot state from many devices. Device management tools collect firmware inventory, Secure Boot state, and attestation results. Analytics compare devices of the same model to find outliers. A machine whose firmware differs from its peers is a candidate for investigation. Grouping by model avoids false outliers. See [[TPM-Attestation]].

Automation should record the collection method and tool version. A tool update can change output format and create false differences. A change in tool behaviour can look like a change in device state. Preserve raw output alongside parsed values. See [[Boot-Log-Analysis]].

Research topics include automated firmware image comparison, attestation of boot configuration, and detection of firmware anomalies through hardware telemetry. Each reduces the time between a change and its discovery. See [[Root-of-Trust]] for the hardware basis of trusted evidence.

### 5.1 Monitoring checklist

Define the state sources for each platform type. A Linux server and a Windows laptop will not expose identical data. Build baselines from trusted builds. Protect the baseline store. Automate collection. Compare with change records. Prioritise alerts. Preserve raw data. See [[Boot-Hardening]].

## More depth: Building a practical program

### 5.2 Define scope before collecting

A monitoring program should start with a list of what matters. For most systems this includes firmware version, firmware configuration, boot entries, Secure Boot state, key variables, boot file hashes, and PCR values. Key variables deserve attention because they control which code firmware trusts. Adding more sources increases coverage but also complexity. Begin with the sources that detect the most common changes, then expand based on incident experience. A program that collects too much without analysis provides no benefit. Collection must be matched to response capability. See [[Boot-Hardening]].

### 5.3 Secure collection

Collection tools run on the device being monitored. If the device is compromised, the tools may report false values. This is a fundamental limitation of any host-based monitoring. Use signed tools and protect the collection path. Verify the tool before trusting its output. Where possible, corroborate with evidence the attacker cannot change, such as TPM measurements. Compare multiple sources before concluding. A single source can be wrong or manipulated. See [[Root-of-Trust]].

### 5.4 Store design

The central store should keep raw data and parsed summaries. Raw output is valuable when a parser is later found to be wrong. It also supports retrospective analysis after a new attack technique is discovered. Raw data supports later analysis with updated parsers. Records should include device identity, hardware model, firmware version, collection time, and tool version. Without the model, comparisons across devices are unreliable. These fields make later investigation possible. Access to the store should be controlled and audited. An attacker who can edit stored baselines can hide a change. Back up the store separately. See [[Boot-Log-Analysis]].

### 5.5 Change correlation

A difference is only meaningful when compared with a change record. Link firmware updates, bootloader changes, and key enrollment to approved tickets. When a change appears without a ticket, treat it as suspicious. When a ticket exists, verify that the observed values match the expected result. See [[Bootloader-Tampering]].

### 5.6 Baseline governance

Assign ownership of baselines to a named team or role. Shared ownership usually means nobody maintains them. A baseline should be updated only through an approved process. Record who approved the change and why. This creates accountability and supports later review. Review baselines periodically to ensure they still reflect the approved build. Compare them with golden images used for provisioning. A golden image provides a known-good reference for every setting. A baseline with no owner drifts and becomes useless. Review ownership when staff roles change. See [[Firmware-Security]].

### 5.7 Alert prioritisation

Not all differences are equal. A change to Secure Boot keys or a boot entry deserves more urgent review than a firmware version change after a published update. Define priority levels and response times. A high-priority difference should reach an analyst quickly, even outside business hours. Reduce noise by correlating with known updates. An alert with no supporting change record is more important than one that matches a scheduled update. See [[Boot-Security-Comparison]].

### 5.8 Common misconceptions

A common misconception is that monitoring prevents attacks. It detects them; prevention comes from Secure Boot and hardware roots. Another is that a single data source is enough. Each source has blind spots. Firmware version does not reveal code changes, and boot entries do not reveal file modification. A third is that monitoring works without baselines. Data without expected values cannot support a decision. Collection without comparison is logging, not monitoring. See [[Measured-Boot]].

### 5.9 Review checklist

Define data sources. Build trusted baselines.  Automate collection. Correlate changes with change records. Prioritise alerts. Preserve raw data. Review the program after incidents and adjust the sources and priorities based on what was learned. A post-incident review often reveals a data source that was missing. See [[Boot-Hardening]].

## Case study: Version drift found across a fleet

### Background

An organisation collected firmware versions from its fleet. Most devices reported one version, but a small group reported an older version with a known vulnerability.

### What happened

Investigators found that those devices had been out of service during the last update cycle and were never patched. They were not maliciously modified, but they were exposed to a known attack path. The gap went unnoticed because monitoring reported versions without comparing them. The older firmware had a vulnerability that could allow boot chain compromise. The organisation had treated patching as optional for offline devices, which left a gap in the boot chain.

### Response and lesson

The team updated the devices and added a report that lists firmware versions by model and highlights devices below the approved minimum. They linked update deployment to monitoring so gaps appear quickly. An update that does not change the expected version now raises an alert. Each update record now names the expected firmware version and the approved change ticket. The incident shows that monitoring detects both attacks and management failures. A difference does not always mean malice, but it always means investigation. Dismissing differences without evidence is how attacks stay hidden. The cost of a false alarm is small compared with a missed boot compromise. See [[Firmware-Security]].

A monitoring program is only as useful as the response it triggers, so every alert should have a documented owner and action.

Comparing devices of the same hardware model is more reliable than applying one global baseline to every machine.

Correlating a firmware change with an approved update prevents most false alarms.

Keeping raw values alongside parsed results supports later analysis.

## Related notes

- [[Firmware-Security]] — protecting firmware.
- [[Firmware-Persistence]] — the threat.
- [[Bootkits]] — boot chain malware.
- [[TPM-Attestation]] — signed state reports.
- [[Boot-Log-Analysis]] — log evidence.
- [[Boot-Hardening]] — defenses.

## References

- [NIST SP 800-147B: BIOS Protection Guidelines for Servers](https://doi.org/10.6028/NIST.SP.800-147B) — NIST. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
- [Microsoft Learn: Get-SecureBootUEFI](https://learn.microsoft.com/en-us/powershell/module/security/support/get-securebootuefi) — Microsoft. Accessed 2026-11-25.
- [tpm2-tools documentation](https://tpm2-tools.readthedocs.io/) — tpm2-tools Project. Accessed 2026-11-25.
- [MITRE ATT&CK: Firmware Persistence](https://attack.mitre.org/techniques/T1542/002/) — MITRE. Accessed 2026-11-25.
