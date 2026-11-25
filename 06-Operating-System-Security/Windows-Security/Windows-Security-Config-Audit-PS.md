---
title: Windows Security Configuration Audit with PowerShell
aliases:
  - PowerShell Security Configuration Audit
tags:
  - operating-system-security
  - windows-security
  - scripting
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Security Configuration Audit with PowerShell

> [!info]+ Key idea
> A PowerShell configuration audit reads many security settings from one host and reports them as structured rows so that they can be compared with a baseline and tracked over time.

## 1. Fundamentals

A configuration audit collects the effective state of security settings. It differs from a vulnerability scan because it reads configuration rather than probing for known flaws. It differs from a permission audit because it covers policy, services and features.

PowerShell is well suited to this task. It reaches the registry, services, event policy, firewall, Defender, BitLocker and TPM through cmdlets and Windows Management Instrumentation. A script can collect all of these into one object and print a table.

The audit is read-only. It must not change settings. This makes it safe to run on production hosts and suitable for regular collection.

The report should include the computer name, the collection time and each setting with its value. Store reports centrally and compare them with a baseline. [[Security-Baselines-Windows]] explains where baselines come from.

> [!note]+ Collection is not analysis
> A script that gathers settings is only the first step. Someone must compare the values with policy and decide what to do about differences.

## 2. Technical Internals

The script uses several sources. Get-ComputerInfo and Get-CimInstance provide version and domain facts. Get-ItemProperty reads registry policy values. Get-Service reads service state. Get-NetFirewallProfile reads firewall profiles. Get-MpComputerStatus reads Defender health. Get-BitLockerVolume reads encryption status. Get-Tpm reads TPM state. auditpol reads audit policy.

Each source returns a different object shape. The script normalises them into custom objects with the same fields: Setting, Value and Expected. Expected values can be left empty for a discovery run and filled in from a baseline later.

Error handling matters. Some cmdlets require administrative privilege and others may be absent on older builds. Use ErrorAction with SilentlyContinue and write a clear marker when a value cannot be read. A missing value is not the same as a compliant value.

Version awareness matters too. A setting that exists in one build may not exist in another. Record the operating system build with every report so that comparisons are meaningful.

```mermaid
flowchart TD
    A["Start audit script"] --> B["Collect identity and version"]
    B --> C["Collect account and policy settings"]
    C --> D["Collect endpoint and boot settings"]
    D --> E["Normalise values into rows"]
    E --> F["Handle read failures explicitly"]
    F --> G["Output report"]
    G --> H["Compare with baseline"]
```

The diagram shows a linear collection pipeline. The important design rule is that every failure is reported rather than silently skipped.

## 3. Security Analysis

A configuration audit finds drift. A host that once matched the baseline may have changed because of a software install, a user action or an attack. Detecting the change early allows a quick correction.

The main risk is over-reliance on a single value. A setting may be correct in the registry but overridden by Group Policy at the next refresh. The audit reports current state, which is what matters at collection time.

A second risk is incomplete coverage. No small script can check every baseline item. Focus on high-value settings and expand deliberately. Document which items the script does not cover.

A third risk is that an attacker can change the script or its output. Store scripts in a protected location and sign them. Collect reports centrally.

> [!warning]+ Mark unreadable settings clearly
> A blank value may mean not configured, not readable, or not applicable. Distinguish these cases in the report or the results will be misleading.

## 4. Practical Implementation

The following script is read-only. It collects a small set of representative settings.

```powershell
$os = Get-CimInstance Win32_OperatingSystem
$report = [System.Collections.Generic.List[object]]::new()
```

Get-CimInstance reads operating system facts. The second line creates an empty generic list that will hold report rows. Nothing is changed.

```powershell
function Add-Finding {
    param([string]$Setting, $Value)
    $script:report.Add([pscustomobject]@{
        Computer = $env:COMPUTERNAME
        Setting  = $Setting
        Value    = if ($null -eq $Value) { 'NOT_READ' } else { [string]$Value }
    })
}
```

The function defines a reusable way to add a row. The param block declares two parameters. The script scope prefix ensures the function writes to the report list. The value is converted to a string, and a null value becomes the explicit text NOT_READ so that it is not confused with a compliant setting.

```powershell
Add-Finding -Setting 'OSBuild' -Value $os.BuildNumber
Add-Finding -Setting 'Domain' -Value ((Get-CimInstance Win32_ComputerSystem).Domain)
Add-Finding -Setting 'UACEnabled' -Value (Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name EnableLUA).EnableLUA
```

These three calls add version, domain and UAC settings. Each cmdlet reads state. The parentheses pass the resulting value to the function. No writes occur.

```powershell
Add-Finding -Setting 'LSAProtection' -Value (Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name RunAsPPL -ErrorAction SilentlyContinue).RunAsPPL
Add-Finding -Setting 'CredentialGuard' -Value (Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name LsaCfgFlags -ErrorAction SilentlyContinue).LsaCfgFlags
```

These read LSA protection and Credential Guard configuration. ErrorAction prevents a missing value from stopping the script. The function records NOT_READ when the value is absent.

```powershell
Add-Finding -Setting 'SecureBoot' -Value (try { Confirm-SecureBootUEFI } catch { 'NOT_APPLICABLE' })
Add-Finding -Setting 'FirewallDomain' -Value (Get-NetFirewallProfile -Name Domain).Enabled
Add-Finding -Setting 'DefenderRealtime' -Value (Get-MpComputerStatus).RealTimeProtectionEnabled
```

These read Secure Boot, firewall and Defender settings. The try and catch block records NOT_APPLICABLE when Secure Boot cmdlets fail on legacy firmware. Read only.

```powershell
$report | Format-Table -AutoSize
```

Format-Table prints the collected rows with adjusted column widths. This is the final report. To keep evidence, pipe to Export-Csv with a protected path in a lab. Do not overwrite existing files.

```powershell
Get-Command Get-ItemProperty -Syntax
```

Get-Command prints syntax for Get-ItemProperty so you can confirm the Name parameter before extending the script.

> [!important]+ Safe collection
> The script never calls Set-ItemProperty, Set-Service or any other write cmdlet. Run it in a lab first. Administrative privilege may be needed for some values.

## 5. Advanced Topics

Compare the report with a baseline by joining on the Setting field and flagging differences. A small reference object can hold expected values. Keep the comparison logic separate from collection so that a mistake in one does not affect the other.

Scale comes from running the script through a management platform. Group Policy scheduled tasks or endpoint management tools can execute it on many hosts and collect the output. [[Group-Policy-Security]] explains deployment.

Some settings require richer checks. Effective firewall exposure depends on individual rules, not just profile state. BitLocker protection depends on key protectors, not just protection status. Extend the script carefully and document each check.

Researchers study configuration drift as a leading indicator of compromise. An attacker who disables logging or adds an exclusion changes configuration before acting. Monitoring these settings can provide early warning.

## Summary

A configuration audit collects settings from registry, services, firewall, Defender and boot components into normalised rows. It is read-only and supports baseline comparison. Distinguish unreadable values from compliant ones, and keep collection separate from analysis.

## Cross-Links

- [[Security-Baselines-Windows]] provides expected values.
- [[Group-Policy-Security]] deploys settings.
- [[Windows-Hardening]] explains the controls.
- [[Windows-Security-Monitoring]] shows how results feed continuous review.

## References

- [Get-ItemProperty](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-itemproperty) — Microsoft. 2026. Accessed 2026-11-25.
- [Get-NetFirewallProfile](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallprofile) — Microsoft. 2026. Accessed 2026-11-25.
- [Get-MpComputerStatus](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus) — Microsoft. 2026. Accessed 2026-11-25.
- [Security Compliance Toolkit](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-compliance-toolkit) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
