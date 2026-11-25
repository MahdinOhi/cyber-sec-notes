---
title: Boot Log Analysis
aliases:
  - Boot Log Investigation
tags:
  - operating-system-security
  - boot-security
  - forensics
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Boot Log Analysis

Boot log analysis is the examination of records produced during and after startup. It is a practical skill used by administrators and incident responders. It combines operating system commands with an understanding of the boot sequence, so an analyst can interpret each message correctly. It helps diagnose failures, detect tampering, and understand what happened before the operating system was fully running.

> [!info]+ Key idea
>
> Boot evidence comes from several places: the systemd journal, kernel ring buffer, Windows event logs, firmware event logs, and TPM measurement logs. The right source depends on when the failure happened. An early failure leaves different evidence from a late one, and some failures leave no operating system log at all. Each covers a different part of startup and is created by a different component.

## 1. Fundamentals: Sources of boot evidence

A modern system records startup in multiple places. Linux provides the systemd journal and the kernel ring buffer. Windows provides the System event log and boot diagnostics. Firmware may keep a separate event log that is accessible only through vendor tools or a management controller. The TPM holds measurement values, and firmware writes a measurement log to memory. These records are generated outside the operating system and are harder for an attacker to alter. See [[Linux-Boot-Process]] and [[Windows-Boot-Process]].

No single source is complete, because each is created at a different stage of startup by a different component. Firmware messages may not reach the operating system journal. Kernel messages before the journal starts may be lost. A compromised system may alter local logs. Analysts compare sources to build a reliable picture. Agreement between sources increases confidence; disagreement points to a gap in collection or to tampering. Both deserve investigation. See [[Firmware-Integrity-Monitoring]].

> [!note]+ Terminology
>
> The "journal" is systemd's structured log. The "kernel ring buffer" is a circular buffer of kernel messages. "Event log" is Windows' structured record of system events. "Event ID" identifies the type of event. "Measurement log" records TPM measurement events.

### 1.1 What boot logs can answer

Boot logs help answer which kernel started, what parameters were used, which drivers loaded, whether verification failed, when the last successful boot occurred, and whether unexpected components appeared. These answers support both troubleshooting and security investigation. The same evidence can explain a failed update or reveal an attack. The difference lies in how the evidence is interpreted. See [[Secure-Boot-Troubleshooting]].

### 1.2 Historical background

Early systems printed boot messages to the console with no persistent record. Systemd introduced the journal with boot identifiers, which made it possible to separate one startup from the next. Administrators can now examine a failed boot after a successful reboot. Windows event logging provided structured events with identifiable providers and IDs. TPM measurement logs added hardware-generated evidence that software cannot forge. See [[Measured-Boot]].

## 2. Technical internals: Log sources and flows

The flowchart below shows boot evidence sources with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Firmware starts"] --> B["Firmware event log"]
    A --> C["TPM measurement log and PCRs"]
    D["Kernel starts"] --> E["Kernel ring buffer"]
    E --> F["systemd journal on Linux"]
    G["Windows boot"] --> H["System event log"]
    B --> I["Analyst collects evidence"]
    C --> I
    F --> I
    H --> I
    I --> J["Compare sources and build timeline"]
```

Firmware writes event and measurement logs. The kernel writes to a ring buffer that the journal captures on Linux. Windows writes to the System event log. An analyst collects all sources and compares them. See [[TPM-Measurements]].

### 2.1 Linux journal

`journalctl` reads the systemd journal. `-b` limits output to one boot. `-k` shows kernel messages. `-b -1` shows the previous boot. `--no-pager` prints directly. The journal stores boot identifiers so each boot can be examined separately. This is essential after a machine has rebooted following a failure, because the failed boot is no longer the current one. See [[Linux-Boot-Process]].

### 2.2 Kernel ring buffer

`dmesg` reads the kernel ring buffer. It contains messages from the earliest kernel phase. The buffer is circular, so older messages may be overwritten on a long-running system. Copy it to a file when a boot issue is suspected. Collect it early during an investigation. See [[Kernel-Loading]].

### 2.3 Windows event logs

Windows records boot-related events in the System log. Providers such as `Microsoft-Windows-Kernel-Boot` and BitLocker sources produce relevant events. `Get-WinEvent` filters by log, provider, level, and time. Event IDs identify specific conditions and should be checked against Microsoft documentation. See [[Windows-Boot-Process]].

### 2.4 Firmware and measurement logs

Firmware event logs are vendor-specific and may require vendor tools or a management controller interface. Their contents vary widely. TPM measurement logs are exposed through the kernel on Linux or platform APIs on Windows. They record each measured component with a digest and description. Replay confirms consistency with PCR values. A log that fails replay should not be trusted as evidence for that boot. See [[Platform-Configuration-Registers]].

### 2.5 Volatility of evidence

Some evidence is volatile. The kernel ring buffer and TPM measurement log may be lost on reboot. Journal persistence depends on configuration. Collect volatile evidence before rebooting a suspect machine. A reboot is easy to do and permanently destroys some evidence, so make collection the first step. See [[Bootkits]].

## 3. Security analysis: Analysis method

A structured method works best.

1. Record the current boot identifier and uptime before collecting anything.
2. Collect current and previous boot logs.
3. Collect kernel messages and Windows boot events.
4. Collect TPM values and measurement logs where available.
5. Compare with a known-good baseline.
6. Build a timeline of the earliest events, where the root cause usually appears.
7. Investigate differences and record what was found. See [[Firmware-Integrity-Monitoring]].

> [!warning]+ Logs from a compromised system may be unreliable
>
> A boot rootkit can alter messages or block logging because it runs before the logging system starts. Corroborate with hardware-based evidence such as TPM measurements.

### 3.1 Threat summary

| Weakness | Effect | Mitigation |
|---|---|---|
| Volatile logs | Evidence lost on reboot | Collect early |
| Local log alteration | Misleading evidence | Central log forwarding |
| Missing firmware logs | Early events unseen | TPM measurements |
| Misread event IDs | Wrong conclusion | Verify with documentation |

### 3.2 Real-world pattern

A machine fails to boot after an update. The previous boot's journal shows a signature rejection for a boot component. The event identifies the exact file and the failure reason. Recovery media restores the signed version and the machine boots normally. See [[Secure-Boot-Troubleshooting]].

## 4. Practical implementation: Commands

### 4.1 Linux journal

```bash
# Show kernel messages from the current boot
journalctl -b -k --no-pager

# Show the previous boot
journalctl -b -1 --no-pager

# Show boot identifiers
journalctl --list-boots
```

Purpose and options. `journalctl -b -k` shows kernel messages. `-b -1` shows the previous boot. `--list-boots` lists boot identifiers with times. No root is needed for public entries. Expected output includes timestamped messages with host names and service names. An empty result means the journal is not persisted or systemd is not in use. See [[Boot-Log-Analysis]].

### 4.2 Kernel ring buffer and TPM

```bash
# Read the kernel ring buffer
dmesg | head -40

# Read TPM PCR values
tpm2_pcrread
```

Purpose and options. `dmesg` reads kernel messages. `tpm2_pcrread` reads registers. Root or `tss` membership may be needed. Expected output includes early kernel lines and digests. A common error is a permission message from `dmesg` on hardened systems; use `journalctl -k` instead, which reads the same buffer. See [[Platform-Configuration-Registers]].

### 4.3 Windows events

```powershell
# List recent boot events
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-Kernel-Boot'} -MaxEvents 20 |
    Format-Table TimeCreated, Id, Message -AutoSize

# List BitLocker events broadly
Get-WinEvent -FilterHashtable @{LogName='System'; Level=1,2,3} -MaxEvents 50 |
    Where-Object { $_.Message -match 'BitLocker' } |
    Format-Table TimeCreated, ProviderName, Id -AutoSize
```

Purpose and options. `Get-WinEvent` filters the System log. The hash table selects providers or levels. `Where-Object` narrows by message text. Reading may need Event Log Readers membership. Expected output is a table with creation time, event ID, and message. An empty result means no matching events were recorded. See [[BitLocker-Integration]].

> [!note]+ Safety
>
> Inspect systems you own or are authorised to analyse. Preserve evidence before changing boot configuration.

## 5. Advanced topics: Correlation and timeline

Timeline analysis places events in order across sources. It turns isolated messages into a sequence that can be compared with expected boot behaviour. A firmware measurement, a kernel message, and a Windows event with matching timestamps tell a coherent story. Differences in timestamps can result from clock changes, so record time sources before drawing conclusions. See [[Firmware-Integrity-Monitoring]].

Central log forwarding protects evidence from local tampering because the log leaves the machine shortly after it is written. A log shipped to a server before compromise remains trustworthy. Configure forwarding for security-relevant events and verify that forwarded logs arrive. See [[Boot-Hardening]].

Research topics include automated boot anomaly detection, correlation of TPM logs with endpoint telemetry, and forensic analysis of firmware event logs. Each tries to reduce the time from a boot change to a documented alert. See [[TPM-Attestation]].

### 5.1 Analysis checklist

Record boot identifiers.  Collect kernel messages. Collect Windows events. Collect TPM values and logs. Compare with baselines. Build a timeline. Preserve raw output. See [[Boot-Hardening]].

## More depth: Practical analysis workflow

### 5.2 Preserve evidence first

Before analysing or changing anything, preserve the current state. Save the journal for the current and previous boots, the kernel ring buffer, relevant Windows event logs, firmware logs where available, and TPM values including the hash bank used. Record the collection time, the tool version, and the machine's current boot identifier. If a reboot is planned, collect volatile data first. A reboot may clear the ring buffer and measurement log, so collect them while the machine is still running. See [[Bootkits]].

### 5.3 Identify boot boundaries

A system may have rebooted many times. The journal records boot identifiers with timestamps. Use `journalctl --list-boots` to find the relevant boot and its start and end times. The previous boot is often the one that failed. Windows event logs use timestamps instead. Correlate with user reports of when the problem occurred. A power loss during an update is a common cause of a failed boot and should be checked first. See [[Linux-Boot-Process]].

### 5.4 Interpret kernel messages

The first kernel messages identify the kernel version and command line. Later messages show hardware initialization and driver loading. A failure before any kernel message suggests a firmware or bootloader problem, because the kernel never reached the point of printing output. A message naming a signature failure suggests a verification issue rather than a hardware fault. A driver error after the console appears suggests a hardware or driver problem rather than a boot chain compromise. See [[Kernel-Loading]].

### 5.5 Interpret Windows events

Windows boot events use provider names and event IDs. Kernel boot events cover startup and shutdown. BitLocker events cover key release and recovery. A failure in Trusted Boot typically produces a recovery screen before the event is logged, so the screen is important evidence for diagnosis. Record it before rebooting, because a recovery screen may not appear again. See [[Windows-Secure-Boot]].

### 5.6 Correlate with measurement evidence

TPM PCR values and the measurement log provide hardware-based evidence. Replay the log to confirm it matches the registers. Compare with a baseline for the same hardware model. A difference identifies a changed boot component even when local logs were altered. The measurement log can name the component that changed. See [[TPM-Measurements]].

### 5.7 When logs disagree

Logs may disagree because of clock changes, missing persistence, or tampering. Treat the disagreement as a finding rather than choosing one source. Record the discrepancy as evidence and look for a source that cannot be altered by the operating system. TPM measurements are often the most reliable because they are held in hardware. See [[Firmware-Integrity-Monitoring]].

### 5.8 Common misconceptions

A common misconception is that no log means no failure. Many boot failures occur before logging starts and leave only a firmware message or recovery screen. Another is that the current boot's journal contains the whole story when the failure happened in an earlier boot. The previous boot may hold the failure, because the machine often reboots into a working configuration. A third is that logs are always trustworthy and complete. A compromised system may alter them, which is why hardware-based evidence from the TPM is valuable during an investigation. See [[Boot-Security-Comparison]].

### 5.10 Detailed analysis checklist

Preserve evidence. Identify boot boundaries. Read kernel messages from the current boot. Review Windows events from the relevant time window. Collect TPM values.  Build a timeline across all sources with timestamps aligned. Document discrepancies. Preserve raw output alongside any summary. See [[Boot-Hardening]].

## Case study: Diagnosis from the previous boot's journal

### Background

A workstation failed to start after a kernel update. The user rebooted into an older kernel and the machine worked. The support team wanted to know why the new kernel failed.

### What happened

The team used `journalctl -b -1` to examine the failed boot. The journal showed a verification error for the new kernel image. The file hash did not match the expected signature. The cause was an interrupted update that left a partial file.

### Response and lesson

The team reinstalled the kernel package from trusted media and verified the signature before rebooting. They kept a copy of the failed journal entry as evidence before it was rotated out of the journal. They added a post-update verification step to their patch process that checks file signatures after installation and before reboot. The incident shows that the previous boot's journal is often the best evidence after a failure. The team added a step to collect it before any reboot during support calls, plus a check that compares boot file hashes with the build baseline. See [[Secure-Boot-Troubleshooting]].

Keeping copies of boot logs from several consecutive boots makes it possible to see when an unexpected behaviour first appeared.

Collecting logs from a second independent source prevents a single altered log from shaping the conclusion.

A timeline that combines boot logs, event records, and measurements is stronger than any one source alone.

Examining two boots in sequence often reveals when a change first appeared.

## Related notes

- [[Linux-Boot-Process]] — journal evidence on Linux.
- [[Windows-Boot-Process]] — event log evidence on Windows.
- [[TPM-Measurements]] — measurement logs.
- [[Firmware-Integrity-Monitoring]] — baselines for comparison.
- [[Secure-Boot-Troubleshooting]] — using logs to resolve failures.
- [[Bootkits]] — threats that alter logs.

## References

- [journalctl documentation](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — freedesktop.org. Accessed 2026-11-25.
- [dmesg manual](https://www.man7.org/linux/man-pages/man1/dmesg.1.html) — man7.org. Accessed 2026-11-25.
- [Microsoft Learn: Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Windows event logs](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logs) — Microsoft. Accessed 2026-11-25.
- [tpm2-tools documentation](https://tpm2-tools.readthedocs.io/) — tpm2-tools Project. Accessed 2026-11-25.
- [TCG PC Client Platform Firmware Profile Specification](https://trustedcomputinggroup.org/resource/pc-client-platform-firmware-profile-specification/) — Trusted Computing Group. Accessed 2026-11-25.
