---
title: Review Windows Defender Status
aliases:
  - Microsoft Defender Antivirus Review
  - Defender Health Check
  - Endpoint Protection Status Lab
tags:
  - system-security
  - windows-hardening
  - endpoint-security
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Review Windows Defender Status

> [!info]+ Key idea
>
> An antivirus product only protects you if it is enabled, up to date, and actually reporting detections. This lab teaches you to check Microsoft Defender Antivirus health and preferences with PowerShell, interpret the fields, and understand what the product does and does not do.

## Lab Title

Review Microsoft Defender Antivirus Status and Configuration on an Isolated Windows Virtual Machine.

## Objective

By the end of this lab you will be able to query Defender's health with `Get-MpComputerStatus`, interpret real-time protection and signature status, read configuration with `Get-MpPreference`, check for recorded threats, trigger a signature update, and explain the limitations of antivirus. You will not disable any protection; the lab is observational.

## Difficulty Level

Beginner. The commands are read-only apart from an optional signature update, which is safe on an isolated VM.

## Required Knowledge

Antivirus software detects malicious software using signatures (known patterns), heuristics (rules about suspicious behavior), and reputation or cloud signals. Microsoft Defender Antivirus is the built-in endpoint protection product on Windows 10 and 11. Real-time protection scans files as they are opened or executed. Tamper protection prevents unofficial changes to Defender settings. Signatures are the database of known threat indicators that must be kept current. Read [[Microsoft-Defender-Antivirus]], [[Signature-Based-Detection]], and [[Heuristic-Detection]] before this lab. The de-duplication rule here is important: this lab shows commands only, not the detection theory, which lives in Module 6.

## Required Tools

- VirtualBox or VMware Workstation Player.
- A Windows 11 23H2 VM on a host-only network, snapshot named `pre-defender-review`.
- An elevated PowerShell terminal with the `Defender` module (`Get-MpComputerStatus`, `Get-MpPreference`, `Get-MpThreat`, `Get-MpThreatDetection`, `Update-MpSignature`).
- The Windows Security app for a visual cross-check.
- Dummy account `labuser` with password `Lab-Only-Password-123`.

## Lab Environment

Use one isolated Windows 11 VM on `192.168.56.0/24`. Because the VM has no internet route, signature updates may not reach Microsoft; note this as a lab limitation rather than a product failure. Take the snapshot before starting. Do not download real malware or test samples; this lab only reads Defender's own state.

## Network and System Architecture

The diagram shows the flow of protection signals into Defender and the PowerShell commands used to inspect them.

```mermaid
flowchart TD
    ENGINE["Defender engine and signature database"]
    RT["Real-time protection"]
    CLOUD["Cloud-delivered protection"]
    TAMPER["Tamper protection"]
    THREATS["Threat and detection records"]
    PS["PowerShell Get-Mp* cmdlets"]
    UI["Windows Security app"]
    ENGINE --> RT
    ENGINE --> CLOUD
    ENGINE --> TAMPER
    ENGINE --> THREATS
    RT --> PS
    CLOUD --> PS
    TAMPER --> PS
    THREATS --> PS
    PS --> UI
```

The diagram separates protection components from the reporting commands. A healthy status output is reassuring only if the underlying engine and signatures are current.

## Safety Requirements

Work only inside the isolated VM. Do not disable real-time protection, tamper protection, or cloud protection, even temporarily, because that would require re-enabling and could leave the VM exposed. Do not introduce real malware or suspicious downloads to generate a detection. Because this VM may be reused, restore the snapshot when finished. Reading Defender state is safe and requires no special care beyond an elevated terminal for full output.

## Initial System State

Start from the snapshot-ready VM, sign in as administrator, and confirm the Defender module is available:

```powershell
Get-Command -Module Defender | Select-Object Name | Format-Table -AutoSize
```

`Get-Command -Module Defender` lists cmdlets in the Defender module. If nothing appears, the module may be absent on a Windows Server image, which is why this lab assumes Windows 11. Verification: you should see `Get-MpComputerStatus`, `Get-MpPreference`, and related cmdlets.

## Step-by-Step Procedure

1. Query overall Defender health with `Get-MpComputerStatus`.
2. Identify the fields for real-time protection, signature version, and last scan times.
3. Read configuration preferences with `Get-MpPreference`.
4. Check for recorded threats and detections.
5. Open the Windows Security app and cross-check the visual status.
6. Attempt a signature update and observe the result given the isolated network.
7. Interpret whether the host is reasonably protected and list any gaps.
8. Write a short status report and verify its contents.

## Commands and Scripts

```powershell
# Purpose: query Defender health and protection state.
Get-MpComputerStatus | Select-Object `
  AMSEngineVersion, AntivirusEnabled, RealTimeProtectionEnabled, `
  AntispywareEnabled, IoavProtectionEnabled, NISEnabled, `
  OnAccessProtectionEnabled, TamperProtection, `
  AntivirusSignatureVersion, AntivirusSignatureLastUpdated |
  Format-List
```

`Get-MpComputerStatus` returns a detailed health object. `AntivirusEnabled` shows whether the product is on, `RealTimeProtectionEnabled` shows live scanning, `TamperProtection` shows protection of the settings themselves, and `AntivirusSignatureVersion` plus `AntivirusSignatureLastUpdated` show how current the database is. Elevated privileges give the most complete output. `# Example output on Windows 11 23H2 (illustrative): AntivirusEnabled True, RealTimeProtectionEnabled True, TamperProtection True, signature version a recent number.`

```powershell
# Purpose: read configuration preferences.
Get-MpPreference | Select-Object `
  DisableRealtimeMonitoring, DisableCloudProtection, `
  EnableControlledFolderAccess, EnableNetworkProtection, `
  ScanScheduleDay, SignatureUpdatesSchedule | Format-List
```

`Get-MpPreference` shows configured settings. A `DisableRealtimeMonitoring` value of `False` is good; `True` would mean real-time scanning is off. `EnableControlledFolderAccess` and `EnableNetworkProtection` are additional protections that may be off by default. The backtick character continues a long command across lines.

```powershell
# Purpose: check recorded threats and detections.
Get-MpThreat | Select-Object ThreatName, SeverityID, IsActive | Format-Table -AutoSize
Get-MpThreatDetection | Select-Object ThreatID, InitialDetectionTime, Resources | Format-Table -AutoSize
```

`Get-MpThreat` lists threats Defender has seen, and `Get-MpThreatDetection` lists detection events with timestamps. On a clean VM both are typically empty; that is expected and does not mean protection is broken. An elevated terminal is needed for full detail.

```powershell
# Purpose: open the Windows Security app for a visual cross-check.
start ms-settings:windowsdefender
```

This opens the Windows Security settings page. Compare the visual indicators for Virus and threat protection with the PowerShell output. If they disagree, the PowerShell view is usually more detailed, but investigate before trusting either. No special privilege is needed to open the app.

```powershell
# Purpose: attempt a signature update and re-check the version.
Update-MpSignature
Get-MpComputerStatus | Select-Object AntivirusSignatureVersion, AntivirusSignatureLastUpdated
```

`Update-MpSignature` asks Defender to fetch the latest signatures. On this isolated VM it may report that definitions are already current or fail because there is no internet route; either outcome is acceptable and should be recorded. The second command verifies whether anything changed. Elevated privileges are required.

```powershell
# Purpose: save a status report.
Get-MpComputerStatus | Select-Object AntivirusEnabled, RealTimeProtectionEnabled, TamperProtection, AntivirusSignatureVersion |
  Out-File "$env:USERPROFILE\Documents\defender-status.txt"
Get-Content "$env:USERPROFILE\Documents\defender-status.txt"
```

`Out-File` writes the selected fields to a report, and `Get-Content` displays it. Verification: the file should exist and contain the four fields. `# Example output on Windows 11 23H2 (illustrative).`

## Expected Output

On a default Windows 11 image, `AntivirusEnabled`, `RealTimeProtectionEnabled`, and `TamperProtection` are True, the AMS engine version and signature version are present, and the threat lists are empty. `DisableRealtimeMonitoring` is False. A signature update on the isolated network may not change anything. Treat these descriptions as expected behavior; the actual values from your VM are the evidence, and any line shown above is illustrative rather than captured.

## Technical Explanation

Defender's health is not a single value. The product can be installed and enabled yet still be ineffective if real-time protection is off, signatures are stale, or tamper protection is disabled. `Get-MpComputerStatus` is designed to answer these questions in one call, which is why it is the first command to run during a review. The AMS (Antimalware Scan Interface) engine version matters because engine updates improve detection independently of signatures.

Signatures are known patterns of malicious files or behavior. They are fast and precise for threats that have been seen before but cannot detect a brand-new attack, which is the classic limitation of signature-based detection. Heuristics and behavioral or cloud signals help close that gap, but no antivirus is complete. This is why endpoint strategy includes additional controls such as firewalling, application control, and EDR, discussed in [[Endpoint-Protection-Architecture]] and [[Anti-Malware]].

Tamper protection is important because malware often tries to disable security software as a first step. If an attacker can turn off real-time scanning, subsequent payloads go unchecked. Monitoring Defender state is therefore also a detection activity: a sudden change in these values is a strong indicator of compromise. In an enterprise, health and detections are forwarded to a central console for correlation, a topic in [[Endpoint-Telemetry]] and [[Endpoint-Monitoring]]. This lab deliberately avoids repeating the detection-mechanism theory, which belongs in Module 6 notes such as [[Behavioral-Detection]].

## Verification Procedure

Confirm the report and re-check the most important fields after all steps:

```powershell
Test-Path "$env:USERPROFILE\Documents\defender-status.txt"
Get-Content "$env:USERPROFILE\Documents\defender-status.txt"
Get-MpComputerStatus | Select-Object RealTimeProtectionEnabled, TamperProtection, AntivirusEnabled
```

The file must exist and show the four fields. The live re-check must still show protection enabled. If any protection value is False, investigate why before concluding the host is protected; do not simply accept the report file, which is only a snapshot in time.

## Common Errors

- Assuming an empty threat list means the VM is clean; it may simply mean nothing was scanned or detected yet.
- Reading `DisableRealtimeMonitoring=True` as protection enabled; the name is inverted.
- Expecting a signature update to succeed on an isolated network with no internet route.
- Running Defender cmdlets on Windows Server, where some features or cmdlets may be unavailable.

## Troubleshooting

If Defender cmdlets are missing, confirm you are on Windows 11 rather than Server, or import the module explicitly. If `Get-MpThreat` returns an error about access, use an elevated terminal. If the signature update fails, record it as an environment limitation and check whether a local definition source exists; do not attempt to bypass network isolation. If Windows Security shows a different status from PowerShell, capture both and investigate policy settings that may override the local view.

## Security Observations

Antivirus is a necessary but insufficient layer. It works best against known, witnessed threats and is weaker against novel or fileless attacks, which is why behavioural detection and EDR exist. A review like this one should be repeated because protection can change: an update, a policy, or malware can turn a setting off. The key signals are enabled state, real-time scanning, tamper protection, and signature freshness. Any degradation deserves investigation. These checks support [[Anti-Malware]] and [[Endpoint-Monitoring]], and feed into the broader detection strategy in [[Malware-Detection-Fundamentals]].

## Cleanup Procedure

No protection settings were changed, so remove the report and restore the snapshot:

```powershell
Remove-Item "$env:USERPROFILE\Documents\defender-status.txt" -ErrorAction SilentlyContinue
Test-Path "$env:USERPROFILE\Documents\defender-status.txt"
```

`Test-Path` should return `False`. Then shut down the VM and restore the `pre-defender-review` snapshot so the next lab begins from a clean state. If you attempted a signature update that partially succeeded, the snapshot also removes that change. Do not leave status reports containing host details in the VM.

## Questions

1. Why is checking four separate Defender fields more useful than checking whether the product is installed?
2. What is the limitation of signature-based detection?
3. Why is tamper protection security-relevant?
4. How should you interpret an empty threat list on a clean VM?
5. Why might a signature update fail in this lab, and what does that indicate?

## References

- [Microsoft Learn: Microsoft Defender Antivirus overview](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/microsoft-defender-antivirus-overview) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: Get-MpComputerStatus](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: Get-MpPreference](https://learn.microsoft.com/en-us/powershell/module/defender/get-mppreference) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: Windows Security app](https://learn.microsoft.com/en-us/windows/security/) — Microsoft. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
