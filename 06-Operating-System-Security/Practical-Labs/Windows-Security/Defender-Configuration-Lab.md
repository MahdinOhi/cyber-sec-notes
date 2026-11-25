---
title: Defender Configuration Lab
aliases:
  - Microsoft Defender Configuration Lab
  - Defender Hardening Exercise
tags:
  - operating-system-security
  - windows-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Defender Configuration Lab

> [!info]+ Key idea
>
> Microsoft Defender Antivirus exposes its state and preferences through PowerShell. In this lab you read the health status, review real-time and cloud settings, add and remove a lab-only exclusion, enable one attack surface reduction rule, and run a scan, then restore every change.

## Title and Objective

This lab is titled "Inspecting and configuring Microsoft Defender Antivirus". Its objective is to make endpoint protection settings visible and reversible. You will use the Defender PowerShell module to gather evidence, make two controlled changes inside a VM, and verify that each change took effect.

By the end of this lab you will be able to:

1. Check Defender health and signature status with `Get-MpComputerStatus`.
2. Read protection preferences with `Get-MpPreference`.
3. Add and remove a path exclusion without weakening the host.
4. Enable one attack surface reduction rule and verify its state.
5. Explain the risks of exclusions and the meaning of tamper protection.

The theory behind this lab is in [[Windows-Defender-Architecture-OS]], [[Attack-Surface-Reduction]], and [[Exploit-Protection]].

## Difficulty

Intermediate. The cmdlets are simple, but settings have real effects, so verification and rollback matter.

## Learning Outcomes

After this lab you can produce a Defender configuration report, recognise an overbroad exclusion, explain what an attack surface reduction rule does, and restore a lab VM to its original protection state. You can also distinguish a detection engine from a preventive policy.

## Prerequisites

- A Windows 11 or Windows Server 2022 evaluation VM with snapshot support.
- Microsoft Defender Antivirus present and enabled.
- PowerShell running as Administrator inside the VM.
- Access to Microsoft documentation for the current ASR rule GUID list.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `Get-MpComputerStatus` | Show engine, signature, and real-time protection state | `Get-MpComputerStatus | Select-Object AMRunning, RealTimeProtectionEnabled` |
| `Get-MpPreference` | Show current preferences | `Get-MpPreference` |
| `Set-MpPreference` | Change a preference | `Get-Command Set-MpPreference` |
| `Add-MpPreference` | Add an exclusion or ASR rule | `Get-Command Add-MpPreference` |
| `Start-MpScan` | Start a scan on demand | `Get-Command Start-MpScan` |
| `Update-MpSignature` | Update signature definitions | `Get-Command Update-MpSignature` |

All cmdlets come from the Defender module built into Windows. No third-party software is required.

## Lab Environment

> [!warning+] Protection changes inside a disposable VM
>
> Take a snapshot named `defender-clean` before making any change. Never disable real-time protection or add exclusions on a host or production endpoint. Tamper protection may block some changes; if it does, record that and skip the change instead of fighting the policy. All output shown is illustrative and was not generated in the writing environment; status values and version numbers will differ.

Create `C:\Lab\Defender` for the exclusion target and the lab report.

## Initial Configuration

Create the directory and capture the baseline:

```powershell
# Purpose: prepare the lab directory and record initial Defender state.
New-Item -ItemType Directory -Force -Path C:\Lab\Defender\Test | Out-Null
Set-Location C:\Lab\Defender
Get-MpComputerStatus | Select-Object AMRunning, RealTimeProtectionEnabled, AntivirusSignatureVersion
Get-MpPreference | Select-Object DisableRealtimeMonitoring, ExclusionPath, AttackSurfaceReductionRules_Ids
```

Save this output as `defender-before.txt` with `Out-File defender-before.txt`.

## Safety Requirements

- Make changes only inside the VM and only after the snapshot.
- Keep real-time protection enabled except for the brief documented exercise, and restore it immediately.
- Use an exclusion path that exists only in the lab directory.
- Verify every change before and after with `Get-MpPreference`.
- Do not store real malware in the excluded folder; use a harmless text file.

## Step-by-Step Procedure

1. Capture the baseline with `Get-MpComputerStatus` and `Get-MpPreference`.
2. Confirm signatures are present; update them in the VM if needed with `Update-MpSignature`.
3. Add the lab folder as an exclusion with `Add-MpPreference`.
4. Confirm the path appears in `ExclusionPath`.
5. Create a harmless text file in the excluded folder and run a quick scan.
6. Remove the exclusion with `Remove-MpPreference` and confirm it is gone.
7. Enable one documented ASR rule and confirm its identifier and action appear in preferences.
8. Explain what the rule blocks and why it may affect applications.
9. Restore the ASR rule to `Disabled` using the documented action value.
10. Run a final health check and confirm real-time protection is enabled.

## Commands and Scripts

Inspect and update:

```powershell
# Purpose: show the health and signature state of Defender.
Get-MpComputerStatus | Select-Object AMRunning, RealTimeProtectionEnabled, AntivirusSignatureVersion

# Purpose: refresh signatures inside the VM if they are outdated.
Update-MpSignature

# Purpose: show full preferences for review.
Get-MpPreference | Format-List
```

Add and remove a lab exclusion:

```powershell
# Purpose: add a lab-only path exclusion and verify it.
Add-MpPreference -ExclusionPath 'C:\Lab\Defender\Test'
(Get-MpPreference).ExclusionPath

# Purpose: create harmless test data and run a quick scan.
Set-Content -Path 'C:\Lab\Defender\Test\sample.txt' -Value 'harmless lab text'
Start-MpScan -ScanType QuickScan

# Purpose: remove the exclusion and verify removal.
Remove-MpPreference -ExclusionPath 'C:\Lab\Defender\Test'
(Get-MpPreference).ExclusionPath
```

Configure one attack surface reduction rule. The identifier below is the documented rule that blocks Office applications from creating child processes. Confirm the current identifier in Microsoft documentation before using it.

```powershell
# Purpose: enable one ASR rule in audit or block mode inside the lab.
$rule = 'd4f940ab-401b-4efc-aadc-ad5f3c50688a'
Add-MpPreference -AttackSurfaceReductionRules_Ids $rule -AttackSurfaceReductionRules_Actions Enabled
Get-MpPreference | Select-Object AttackSurfaceReductionRules_Ids, AttackSurfaceReductionRules_Actions

# Purpose: restore the rule to its disabled state.
Set-MpPreference -AttackSurfaceReductionRules_Ids $rule -AttackSurfaceReductionRules_Actions Disabled
Get-MpPreference | Select-Object AttackSurfaceReductionRules_Ids, AttackSurfaceReductionRules_Actions
```

## Expected Output

Illustrative health output:

```text
AMRunning                : True
RealTimeProtectionEnabled: True
AntivirusSignatureVersion: 1.423.712.0
```

Illustrative exclusion verification:

```text
C:\Lab\Defender\Test
```

Illustrative scan result check:

```text
$event = Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Windows Defender/Operational'; Id=1002} -MaxEvents 1
$event.Message
```

```text
Microsoft Defender Antivirus scan has been stopped. Scan Type: Quick Scan.
```

Scan event wording varies by Windows release. The key observation is that a scan event appears after `Start-MpScan`.

Illustrative ASR state:

```text
AttackSurfaceReductionRules_Ids      : {d4f940ab-401b-4efc-aadc-ad5f3c50688a}
AttackSurfaceReductionRules_Actions  : {1}
```

An action value of `1` means enabled in block mode; `0` means disabled and `2` means audit mode in the documented enumeration. Confirm the values against your Windows build before interpreting them.

## Technical Explanation

Microsoft Defender Antivirus combines signature-based detection, behavioural monitoring, and cloud-delivered protection. `Get-MpComputerStatus` reports the engine and signature state, while `Get-MpPreference` exposes configuration such as exclusions, scan options, and attack surface reduction rules. PowerShell cmdlets write the same settings that the Windows Security application exposes in its graphical interface.

An exclusion tells Defender to skip a path, extension, or process. Exclusions reduce scanning overhead but create blind spots. An attacker who can write to an excluded directory can place malicious files there without detection. For that reason exclusions should be narrow, documented, and reviewed regularly. The lab uses a dedicated folder that contains only a text file.

Attack surface reduction rules block behaviours commonly used by malware, such as an Office application starting a child process or a script executing a downloaded payload. Rules can run in block mode or audit mode. Audit mode records what would have been blocked without stopping the action, which is how administrators tune rules before enforcement.

```mermaid
flowchart TD
    A["Defender engine"] --> B["Signature detection"]
    A --> C["Behavioural monitoring"]
    A --> D["Cloud protection"]
    E["Exclusions"] --> F["Skip selected paths"]
    G["ASR rules"] --> H["Block or audit specific behaviours"]
    F --> A
    H --> A
    A --> I["Events in Defender operational log"]
```

## Security Analysis

Defender is one layer of endpoint defence. Signature detection is effective against known threats but weak against novel ones. Behavioural monitoring and ASR rules address techniques rather than specific files, which improves coverage against new malware. Cloud protection adds reputation data but requires connectivity and raises privacy considerations that organisations must document.

The main risk introduced in this lab is misconfiguration. A broad exclusion such as `C:\` or a whole user profile effectively disables protection for that area. Disabling real-time monitoring for convenience leaves the endpoint exposed until it is restored. Tamper protection exists to prevent malware from making exactly these changes, so a policy that blocks your lab command is a good sign rather than a failure.

Detection and verification depend on logs. Defender writes scan and threat events to the `Microsoft-Windows-Windows Defender/Operational` channel. An analyst should confirm that events are being produced and forwarded, and that exclusions are visible in a central configuration report. Theory on endpoint deployment is in `02-System-Security/` path text for endpoint security notes.

## Verification

- `Get-MpComputerStatus` shows `AMRunning` as true and real-time protection enabled.
- `Get-MpPreference` lists the lab exclusion immediately after `Add-MpPreference`.
- A quick scan produces an event in the Defender operational log.
- `Remove-MpPreference` leaves no lab path in `ExclusionPath`.
- The ASR identifier appears in preferences after it is enabled.
- The ASR action returns to the disabled value after restoration.
- The final health check matches the baseline.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Defender cmdlets not found | Running in a non-Windows shell or a stripped edition | Use PowerShell inside the Windows lab VM |
| `Access denied` on a preference change | Session is not elevated | Open PowerShell as Administrator inside the VM |
| Change blocked by tamper protection | Policy is working as designed | Record the block and skip that change in the lab |
| Exclusion does not appear | Path string differs from the added value | Copy the exact path and recheck with `Get-MpPreference` |
| No scan event found | Wrong channel or event identifier | List channels with `Get-WinEvent -ListLog '*Defender*'` |
| ASR action value unexpected | Action enumeration differs by Windows build | Confirm values in Microsoft documentation and record the build |

## Cleanup

1. Remove any remaining exclusion with `Remove-MpPreference` and confirm the list is empty of lab paths.
2. Confirm the ASR rule is disabled and remove it with `Remove-MpPreference -AttackSurfaceReductionRules_Ids $rule` if desired.
3. Delete the lab directory: `Remove-Item -Recurse -Force C:\Lab\Defender`.
4. Shut down the VM and restore the `defender-clean` snapshot.

## Review Questions

1. Which cmdlet reports engine and signature health?
2. Why is a broad exclusion dangerous?
3. What is the difference between block mode and audit mode for an ASR rule?
4. What does tamper protection prevent?
5. Why should configuration be verified after a change?
6. Name one limitation of signature-based detection.

## References

- [Microsoft Defender Antivirus cmdlets in PowerShell — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/defender/) — Microsoft, current. Accessed 2026-11-25.
- [Get-MpComputerStatus — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus) — Microsoft, current. Accessed 2026-11-25.
- [Attack surface reduction rules — Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/attack-surface-reduction-rules-reference) — Microsoft, current. Accessed 2026-11-25.
- [Configure exclusions — Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/configure-exclusions-microsoft-defender-antivirus) — Microsoft, current. Accessed 2026-11-25.
- [Tamper protection — Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/prevent-changes-to-security-settings-with-tamper-protection) — Microsoft, current. Accessed 2026-11-25.
- [NIST SP 800-83 Rev. 1: Guide to Malware Incident Prevention and Handling](https://doi.org/10.6028/NIST.SP.800-83r1) — NIST, 2013. Accessed 2026-11-25.
