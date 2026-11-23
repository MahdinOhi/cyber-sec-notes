---
title: Microsoft Defender Antivirus
aliases:
  - Defender Antivirus Cmdlets
  - Microsoft Defender AV
tags:
  - system-security
  - endpoint-security
  - windows
  - defender
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Microsoft Defender Antivirus

> [!info]+ Key idea
>
> Microsoft Defender Antivirus is the built-in antivirus engine on modern Windows. You can inspect and configure it with the `Defender` PowerShell module: check health with `Get-MpComputerStatus`, read and change settings with `Get-MpPreference` and `Set-MpPreference`, start scans with `Start-MpScan`, and refresh signatures with `Update-MpSignature`. Every setting you weaken creates a measurable blind spot.

## Where this fits

The component's place in the wider Windows protection stack is described in [[Windows-Defender-Architecture]]. This note focuses on operating the antivirus engine itself. The detection mechanisms behind its verdicts are in [[Malware-Detection-Fundamentals]], [[Signature-Based-Detection]], [[Heuristic-Detection]], and [[Behavioral-Detection]].

Assumptions for all examples: Windows 11 23H2 or Windows Server 2022, PowerShell 5.1 or 7, and Microsoft Defender Antivirus registered as the primary antimalware product. Commands that change state require an elevated PowerShell session (Run as Administrator). Some fields differ between builds; verify with `Get-Command -Module Defender` and the official cmdlet pages.

> [!warning]+ Change control and safety
>
> Never disable real-time protection, tamper protection, or exclusions on a production host as an experiment. Use a lab VM, take a snapshot, record the original values, make the smallest change, verify it, and restore it afterwards. Broad exclusions are a common way attackers hide; treat any exclusion as a security-relevant exception with an owner and a review date.

## Core protections

### Real-time protection

Real-time protection scans files as they are opened, written, or executed, and applies behaviour monitoring to running processes. Related switches in `Set-MpPreference` include `-DisableRealtimeMonitoring`, `-DisableBehaviorMonitoring`, `-DisableScriptScanning`, and `-DisableIOAVProtection` (the last controls scanning of downloaded files and attachments). Setting a `Disable...` parameter to `$true` turns that protection off. The `Get-MpComputerStatus` fields `RealTimeProtectionEnabled`, `BehaviorMonitorEnabled`, and `IoavProtectionEnabled` tell you the effective state.

### Cloud-delivered protection

Cloud-delivered protection sends file metadata or samples to Microsoft's cloud service for a faster verdict, especially for new files that local signatures do not cover. It is closely related to "block at first seen." Relevant settings include `-MAPSReporting` (0 disables reporting, 1 basic, 2 advanced), `-DisableBlockAtFirstSeen`, and `-CloudBlockLevel` (how aggressive cloud blocking is). Network connectivity affects this layer; local protection continues when offline, but new-threat verdicts arrive more slowly.

### Tamper protection

Tamper protection blocks unauthorised changes to important security settings, including some changes attempted through PowerShell, registry edits, or Group Policy on older platforms. You cannot switch it off with `Set-MpPreference`; it is managed through the Windows Security app, Intune, or the Defender portal. This is intentional: an attacker with local administrator rights should not be able to silently disable the antivirus. When a setting "will not change" in your lab, tamper protection is a likely reason.

### Scanning options

| Scan type | What it covers | Use |
|---|---|---|
| Quick scan | Locations where malware commonly hides: startup folders, registry autostart locations, system directories | Frequent checks, after an alert |
| Full scan | All files and locations on the device, including archives if enabled | Scheduled maintenance, incident investigation |
| Custom scan | A path you specify with `-ScanPath` | Checking a downloaded file or a lab directory |
| Offline scan | Runs from a trusted environment before Windows fully loads | Suspected deep or persistent infection |

`Start-MpScan` supports `-ScanType QuickScan`, `FullScan`, or `CustomScan`, and `-ScanPath`. The offline scan is available through the Windows Security app rather than this cmdlet.

### Exclusions and their risk

Exclusions tell Defender to skip files, paths, extensions, or processes. They exist for real reasons: a database file that is locked constantly, a build tool that generates thousands of short-lived files, or a vendor application that breaks when scanned. But an excluded path is a place where malware can live unexamined. If a user-writable directory is excluded, an attacker can drop and run a payload there with no file-scanning coverage.

Types, set through `Set-MpPreference` or the additive `Add-MpPreference` cmdlet:

- `-ExclusionPath` — folders or files.
- `-ExclusionExtension` — file extensions, for example a database's own suffix.
- `-ExclusionProcess` — files opened by a specified process.
- `-ExclusionIpAddress` — IP addresses excluded from scanning.

Risk rules: prefer a specific file over a folder, a specific folder over a drive root, and never exclude a user profile or a temporary directory. Document each exclusion's business reason, owner, and expiry. Review the list quarterly and after any incident. Verify it with `(Get-MpPreference).ExclusionPath` and similar fields.

## The Defender PowerShell module

| Cmdlet | Purpose | Typical privilege |
|---|---|---|
| `Get-MpComputerStatus` | Engine, signature, and protection state | Read: standard user; full detail: elevated |
| `Get-MpPreference` | Current configuration values | Standard user |
| `Set-MpPreference` | Change configuration values | Administrator |
| `Add-MpPreference` / `Remove-MpPreference` | Add or remove exclusion entries | Administrator |
| `Start-MpScan` | Start a scan | Administrator for full/custom scans |
| `Update-MpSignature` | Update definition files | Administrator |
| `Get-MpThreat` / `Get-MpThreatDetection` / `Remove-MpThreat` | Review and remediate detected threats | Administrator |

### Inspect protection status

```powershell
# Requires: PowerShell; elevated for full detail
# Purpose: confirm the antivirus engine and signatures are healthy
Get-MpComputerStatus |
  Select-Object AMServiceEnabled, AntivirusEnabled,
                RealTimeProtectionEnabled, BehaviorMonitorEnabled,
                IoavProtectionEnabled, OnAccessProtectionEnabled,
                AntivirusSignatureVersion, AntivirusSignatureAge,
                QuickScanAge, FullScanAge |
  Format-List
```

`Get-MpComputerStatus` returns a single object. `Select-Object` keeps the meaningful fields: the service and engine flags, real-time and behaviour protection, downloaded-file scanning, on-access protection, signature version and age in days, and how long since the last quick and full scans. `AntivirusSignatureAge` of 0 or 1 is healthy; a large value means updates have stalled. A `FullScanAge` of `4294967295` (as in Microsoft's own example output) means no full scan has ever run.

Illustrative output:

```text
AMServiceEnabled           : True
AntivirusEnabled           : True
RealTimeProtectionEnabled  : True
BehaviorMonitorEnabled     : True
IoavProtectionEnabled      : True
OnAccessProtectionEnabled  : True
AntivirusSignatureVersion  : 1.427.123.0
AntivirusSignatureAge      : 0
QuickScanAge               : 1
FullScanAge                : 12
```

Errors: "The term 'Get-MpComputerStatus' is not recognised" means the Defender module is unavailable, which happens when a third-party antivirus replaced Defender. Verify with `Get-Module -ListAvailable Defender`. Access denied usually means you need elevation.

### Read and change preferences

```powershell
# Requires: elevated PowerShell for Set-MpPreference
# Purpose: view key settings, then safely change and verify one of them
Get-MpPreference |
  Select-Object DisableRealtimeMonitoring, DisableBehaviorMonitoring,
                MAPSReporting, DisableBlockAtFirstSeen,
                ExclusionPath, ExclusionExtension, EnableControlledFolderAccess |
  Format-List

# Enable Controlled Folder Access in a lab, then verify
Set-MpPreference -EnableControlledFolderAccess Enabled
(Get-MpPreference).EnableControlledFolderAccess
```

`Get-MpPreference` shows the configuration; the selected fields cover real-time and behaviour protection, cloud reporting, block-at-first-seen, exclusions, and controlled folder access. `Set-MpPreference -EnableControlledFolderAccess Enabled` turns on the ransomware folder protection (valid values are `Disabled`, `Enabled`, and `Audit Mode`); `Audit Mode` observes without blocking and is the safest first step in a lab. The final line verifies the change.

Reversible change example with recording of the original value:

```powershell
$before = (Get-MpPreference).EnableControlledFolderAccess
"Original value: $before"
Set-MpPreference -EnableControlledFolderAccess AuditMode
"Now: $((Get-MpPreference).EnableControlledFolderAccess)"
# Restore afterwards:
Set-MpPreference -EnableControlledFolderAccess $before
```

### Start scans and update signatures

```powershell
# Requires: elevated PowerShell
# Purpose: update signatures, then run a quick scan and check the result
Update-MpSignature -UpdateSource MicrosoftUpdateServer
Start-MpScan -ScanType QuickScan
Get-MpComputerStatus | Select-Object AntivirusSignatureVersion, QuickScanAge, QuickScanEndTime
```

`Update-MpSignature` accepts `-UpdateSource` values `InternalDefinitionUpdateServer`, `MicrosoftUpdateServer`, `MMPC`, and `FileShares`. With no parameter it uses the configured fallback order. `Start-MpScan -ScanType QuickScan` starts a quick scan; `-ScanType FullScan` scans everything, and `-ScanPath 'C:\Lab\Downloads' -ScanType CustomScan` scans one location. The final line verifies that the signature version advanced and the scan timestamp changed.

A full scan can take a long time and consume CPU; run it during a maintenance window. If `Update-MpSignature` fails, check connectivity, proxy settings (`-ProxyServer`), and whether policy pins the update source to an internal server. Verify with `Get-MpComputerStatus` rather than assuming success from a silent command.

### Review detections

```powershell
# Requires: elevated PowerShell
Get-MpThreatDetection |
  Select-Object InitialDetectionTime, ThreatID, Resources, ActionSuccess |
  Sort-Object InitialDetectionTime -Descending |
  Format-Table -Wrap -AutoSize
```

`Get-MpThreatDetection` lists historical detections; `Get-MpThreat` lists current threats on the device. `Resources` shows what was affected and `ActionSuccess` whether remediation worked. An empty result is normal on a clean lab. Use the harmless EICAR test file in [[Malware-Detection-Fundamentals]] to verify the pipeline end to end.

### Add and remove an exclusion safely

```powershell
# Requires: elevated PowerShell; lab only
Add-MpPreference -ExclusionPath 'C:\Lab\ExcludedDemo'
(Get-MpPreference).ExclusionPath        # verify it appears
Remove-MpPreference -ExclusionPath 'C:\Lab\ExcludedDemo'
(Get-MpPreference).ExclusionPath        # verify it is gone
```

`Add-MpPreference` appends to the exclusion list without overwriting existing entries; `Set-MpPreference -ExclusionPath` replaces the whole list, which can accidentally remove legitimate exclusions. Always verify before and after. If tamper protection or management policy controls exclusions, the change will not persist — check the management console.

## A small health-check script

This script performs read-only checks and prints a verdict. It uses only dummy paths and invents no output.

```powershell
# Requires: Defender module present; run elevated for full detail
# Purpose: read-only Defender health check with a clear pass/fail summary
$status = Get-MpComputerStatus
$prefs  = Get-MpPreference
$checks = [ordered]@{
  'Antivirus engine enabled'  = $status.AntivirusEnabled -eq $true
  'Real-time protection on'   = $status.RealTimeProtectionEnabled -eq $true
  'Behaviour monitoring on'   = $status.BehaviorMonitorEnabled -eq $true
  'Downloaded files scanned'  = $status.IoavProtectionEnabled -eq $true
  'Signatures recent (<=2d)'  = ($status.AntivirusSignatureAge -le 2)
  'Cloud reporting enabled'   = ($prefs.MAPSReporting -ne 0)
  'No path exclusions'        = (@($prefs.ExclusionPath).Count -eq 0)
}
$checks.GetEnumerator() | ForEach-Object {
  '{0,-30} {1}' -f $_.Key, $(if ($_.Value) { 'OK' } else { 'REVIEW' })
}
"Overall: $(if ($checks.Values -contains $false) { 'REVIEW REQUIRED' } else { 'ALL CHECKS OK' })"
```

The two objects hold status and preferences. `$checks` is an ordered map of human-readable names to Boolean expressions. The loop prints each check with `OK` or `REVIEW`; the final line flags any failure. The last check is deliberately strict: any path exclusion is worth reviewing, not necessarily removing. Illustrative output:

```text
Antivirus engine enabled       OK
Real-time protection on        OK
Behaviour monitoring on        OK
Downloaded files scanned       OK
Signatures recent (<=2d)       OK
Cloud reporting enabled        OK
No path exclusions             REVIEW
Overall: REVIEW REQUIRED
```

If a field is null because your Windows build does not expose it, the comparison returns false and the script prints `REVIEW` — inspect the raw object with `Get-MpComputerStatus | Format-List *` before concluding a control is broken.

## Advanced considerations

- Policy precedence: Group Policy or Intune can override local changes. If a `Set-MpPreference` change reverts, check the management plane rather than repeating the command.
- Third-party antivirus: Defender may run passively. `Get-MpComputerStatus` fields such as `AMRunningMode` help confirm which product is primary.
- Performance tuning: `-ScanAvgCPULoadFactor` and `-ScanScheduleDay` control scan impact; aggressive tuning that scans only when idle can delay detection on a busy host.
- False positives: use `Get-MpThreatDetection` evidence and the file's reputation before removing a legitimate file from quarantine.
- Automation: the cmdlets work with `-CimSession` for remote devices, but use proper authentication and least privilege; a script that disables protection across an estate is a high-impact change.
- Testing: verify detection with the EICAR string (see [[Malware-Detection-Fundamentals]]) and verify exclusions by observing that a test file in the excluded path is not scanned.

## Summary

Defender Antivirus exposes its engine through a small, consistent PowerShell module. `Get-MpComputerStatus` and `Get-MpPreference` tell you what is enabled; `Set-MpPreference`, `Add-MpPreference`, and `Remove-MpPreference` change settings; `Start-MpScan` and `Update-MpSignature` run scans and refresh definitions; `Get-MpThreatDetection` shows results. Real-time, cloud, behaviour, and tamper protections each cover a different layer. Exclusions are the most dangerous setting because they create deliberate blind spots. Verify every change, prefer reversible values such as Audit Mode, and never weaken protection without a documented reason.

## References

- [Get-MpComputerStatus (Defender)](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus) — Microsoft Learn, updated 2025-05-14. Accessed 2026-11-23.
- [Get-MpPreference (Defender)](https://learn.microsoft.com/en-us/powershell/module/defender/get-mppreference) — Microsoft Learn, current. Accessed 2026-11-23.
- [Set-MpPreference (Defender)](https://learn.microsoft.com/en-us/powershell/module/defender/set-mppreference) — Microsoft Learn, updated 2026-05-07. Accessed 2026-11-23.
- [Start-MpScan (Defender)](https://learn.microsoft.com/en-us/powershell/module/defender/start-mpscan) — Microsoft Learn, updated 2025-05-14. Accessed 2026-11-23.
- [Update-MpSignature (Defender)](https://learn.microsoft.com/en-us/powershell/module/defender/update-mpsignature) — Microsoft Learn, updated 2025-05-14. Accessed 2026-11-23.
- [Prevent changes to security settings with tamper protection](https://learn.microsoft.com/en-us/defender-endpoint/prevent-changes-to-security-settings-with-tamper-protection) — Microsoft Learn, current. Accessed 2026-11-23.
- [Configure Microsoft Defender Antivirus exclusions](https://learn.microsoft.com/en-us/defender-endpoint/configure-process-opened-file-exclusions-microsoft-defender-antivirus) — Microsoft Learn, current. Accessed 2026-11-23.
