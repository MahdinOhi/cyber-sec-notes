---
title: Security Baseline Lab
aliases:
  - Windows Security Baseline Lab
  - CIS Benchmark Audit Exercise
tags:
  - operating-system-security
  - windows-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Security Baseline Lab

> [!info]+ Key idea
>
> A security baseline is a documented minimum configuration that an organisation expects on every endpoint. In this lab you build a small PowerShell audit that checks account policy, firewall, Defender, UAC, remote access, and audit settings, then interpret the results as baseline evidence.

## Title and Objective

This lab is titled "Auditing a Windows host against a security baseline". Its objective is to turn a list of expectations into repeatable checks. You will write a script that collects evidence for common CIS-style controls, export the results, and explain how findings are classified and remediated.

By the end of this lab you will be able to:

1. Explain what a security baseline is and why versions matter.
2. Collect account, firewall, Defender, UAC, and audit settings with PowerShell.
3. Produce a structured report with pass, fail, and review findings.
4. Explain the difference between a baseline check and a full vulnerability scan.
5. Describe how configuration drift is detected over time.

The theory behind this lab is in [[Security-Baselines-Windows]], [[Group-Policy-Security]], and [[Windows-Hardening]].

## Difficulty

Intermediate. The script is simple, but interpreting each finding requires understanding the control.

## Learning Outcomes

After this lab you can write a baseline audit script, explain what each check proves and what it does not, classify findings honestly, and recommend remediation without making unverified claims. You can also describe the role of CIS Benchmarks and Microsoft guidance.

## Prerequisites

- A Windows 11 or Windows Server 2022 evaluation VM with snapshot support.
- PowerShell 7 or Windows PowerShell 5.1.
- Basic PowerShell familiarity; no prior baseline audit experience is assumed.
- Completion of [[Defender-Configuration-Lab]] and [[Windows-Firewall-Lab]] is helpful.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `Get-LocalUser` | List local accounts and disabled state | `Get-LocalUser` |
| `Get-LocalGroupMember` | List members of privileged groups | `Get-LocalGroupMember -Group Administrators` |
| `net accounts` | Show password and lockout policy | `net accounts` |
| `Get-NetFirewallProfile` | Show firewall profile state | `Get-NetFirewallProfile` |
| `Get-MpComputerStatus` | Show Defender health | `Get-MpComputerStatus` |
| `Get-ItemProperty` | Read registry policy values | `Get-ItemProperty` |
| `auditpol` | Read audit subcategory settings | `auditpol /get /category:*` |

All tools are built into Windows.

## Lab Environment

> [!warning+] Audit only, no automatic remediation
>
> Take a snapshot named `baseline-clean`. The script reads configuration and does not change it. Do not apply hardening changes from an Internet template without reviewing them against the VM's role. All output shown is illustrative and was not generated in the writing environment; values will differ by build and policy.

Create `C:\Lab\Baseline` for the script and report.

## Initial Configuration

Create the workspace and confirm read access:

```powershell
# Purpose: prepare the directory and confirm basic account queries work.
New-Item -ItemType Directory -Force -Path C:\Lab\Baseline | Out-Null
Set-Location C:\Lab\Baseline
Get-LocalUser | Select-Object -First 3 Name, Enabled, PasswordRequired
net accounts
```

## Safety Requirements

- Run the script only inside the VM.
- Do not enable or disable features automatically from the audit script.
- Do not record real credentials in the report.
- Mark any check you cannot verify as `Review` rather than `Pass`.
- Treat all sample findings and counts as illustrative.

## Step-by-Step Procedure

1. Create `Invoke-BaselineAudit.ps1` from the Commands and Scripts section.
2. Run it in the VM and export the results to CSV.
3. Review each row and classify it as pass, fail, or review.
4. Confirm which checks require elevation and note any gaps.
5. Compare the results with a published baseline such as a CIS Benchmark for Windows 11, noting that the lab script is a small subset.
6. Choose one failing check and describe a safe remediation without applying it.
7. Explain how the same script could be run weekly to detect drift.
8. Keep the report as evidence for the lab assessment.

## Commands and Scripts

Save this as `Invoke-BaselineAudit.ps1`:

```powershell
# Purpose: collect a small set of Windows baseline checks as objects.
$results = @()

function Add-Finding {
    param($Check, $Value, $Expectation, $Status)
    $script:results += [pscustomobject]@{
        Check       = $Check
        Value       = $Value
        Expectation = $Expectation
        Status      = $Status
    }
}

$admins = Get-LocalGroupMember -Group Administrators -ErrorAction SilentlyContinue
Add-Finding 'Privileged accounts' $admins.Count 'small reviewed list' 'Review'

$guest = Get-LocalUser -Name Guest -ErrorAction SilentlyContinue
Add-Finding 'Guest account disabled' $guest.Enabled 'False' $(if ($guest.Enabled -eq $false) { 'Pass' } else { 'Fail' })

$policy = net accounts | Out-String
Add-Finding 'Password policy' ($policy -split "`n" | Select-String 'Length|Age').Count 'policy present' 'Review'

$profiles = Get-NetFirewallProfile | Where-Object Enabled -eq $false
Add-Finding 'Firewall profiles enabled' $profiles.Count '0' $(if ($profiles.Count -eq 0) { 'Pass' } else { 'Fail' })

$defender = Get-MpComputerStatus -ErrorAction SilentlyContinue
Add-Finding 'Real time protection' $defender.RealTimeProtectionEnabled 'True' $(if ($defender.RealTimeProtectionEnabled) { 'Pass' } else { 'Fail' })

$uac = Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -ErrorAction SilentlyContinue
Add-Finding 'UAC enabled' $uac.EnableLUA '1' $(if ($uac.EnableLUA -eq 1) { 'Pass' } else { 'Fail' })

$rdp = Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' -ErrorAction SilentlyContinue
Add-Finding 'RDP disabled' $rdp.fDenyTSConnections '1' $(if ($rdp.fDenyTSConnections -eq 1) { 'Pass' } else { 'Review' })

$results | Format-Table -AutoSize
$results | Export-Csv -Path .\baseline-results.csv -NoTypeInformation
```

Run and inspect:

```powershell
# Purpose: execute the audit and show the report.
Set-Location C:\Lab\Baseline
powershell.exe -ExecutionPolicy Bypass -File .\Invoke-BaselineAudit.ps1
Import-Csv .\baseline-results.csv | Format-Table -AutoSize
```

## Expected Output

Illustrative audit table:

```text
Check                    Value Expectation        Status
-----                    ----- -----------        ------
Privileged accounts      2     small reviewed list Review
Guest account disabled   False False              Pass
Password policy          5     policy present     Review
Firewall profiles enabled 0    0                   Pass
Real time protection     True  True               Pass
UAC enabled              1     1                   Pass
RDP disabled             0     1                   Review
```

Illustrative `net accounts` excerpt:

```text
Minimum password length: 8
Maximum password age (days): 42
Account lockout threshold: 0
```

The lockout threshold of zero means no lockout, which would be a finding in many baselines. The lab marks it as review because the correct value depends on the organisation's policy.

## Technical Explanation

A baseline translates policy into checkable settings. Published baselines such as CIS Benchmarks and Microsoft security compliance guidance group settings into areas like account policy, access control, auditing, and service configuration. Each setting has a recommended value and a rationale. Organisations adopt a baseline, tailor it to the system role, and then measure compliance.

The lab script follows a simple pattern: collect a value, compare it with an expectation, and record a status. The `Review` status is important. A check that needs human judgement should not be marked as pass just because a value was found. For example, the number of privileged accounts is not wrong by itself; it must be compared with an approved list.

Configuration drift is the difference between the recorded baseline and the current state. Regular audits detect drift. In an organisation, results feed a dashboard, exceptions are documented, and changes go through review. Scripts like this one are a starting point, not a replacement for a full compliance tool such as Microsoft Policy Analyzer or LGPO.

```mermaid
flowchart TD
    A["Published baseline"] --> B["Tailored local policy"]
    B --> C["Audit script collects values"]
    C --> D["Compare with expectations"]
    D --> E["Pass, fail, or review"]
    E --> F["Remediate with change control"]
    F --> B
    C --> G["Store report for trend analysis"]
```

## Security Analysis

Baselines reduce risk by removing common weak settings. Disabling unused accounts, enabling the firewall, keeping real-time protection on, and enabling UAC are all inexpensive controls with broad value. A baseline also creates an audit trail that shows what was expected at a point in time.

The limits are real. A checkbox does not prove the control is effective. A firewall profile can be enabled with rules that allow too much traffic. A password policy can look correct while accounts use weak passwords. A baseline also lags behind new threats, so it must be versioned and reviewed. The correct mindset is that a baseline is a floor, not a guarantee.

Remediation must be controlled. Applying a large hardening template to a production server can break applications. Each deviation should be assessed for business impact, tested in a lab, and documented if an exception is approved. The lab deliberately stops at reporting and safe recommendations.

## Verification

- The script runs without syntax errors.
- A CSV report is produced with four columns.
- Every check has a status of pass, fail, or review.
- Checks that need human judgement are marked review.
- Firewall profiles and real-time protection results match the settings seen in earlier labs.
- No configuration was changed by the audit script.
- The report contains no credentials or sensitive data.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Script blocked by execution policy | Default policy prevents local scripts | Use `powershell.exe -ExecutionPolicy Bypass -File` inside the VM |
| Defender status is blank | Defender cmdlets unavailable in the edition | Mark the check as review and note the edition |
| Registry value does not exist | Policy never configured | Treat the missing value as review, not pass |
| `Get-LocalGroupMember` returns nothing | Session lacks privilege or group name differs | Run elevated and confirm the group name in your language build |
| CSV has only headers | Script function scope error | Confirm `$script:results` is used inside the function |
| Findings look too positive | Checks marked pass without a real comparison | Review the expectations and mark uncertain checks as review |

## Cleanup

1. Remove the report and script: `Remove-Item -Recurse -Force C:\Lab\Baseline`.
2. Confirm no configuration was changed by comparing with `baseline-clean`.
3. Shut down the VM and restore the `baseline-clean` snapshot.
4. Keep only your written interpretation of the findings.

## Review Questions

1. What is a security baseline and why should it be versioned?
2. Why is `Review` a useful status in an audit report?
3. Name one check that proves a setting and one that only suggests a risk.
4. What is configuration drift and how is it detected?
5. Why should hardening changes be tested before production deployment?
6. Name one limitation of a small PowerShell baseline script compared with a compliance tool.

## References

- [CIS Benchmarks — Center for Internet Security](https://www.cisecurity.org/cis-benchmarks) — CIS, current. Accessed 2026-11-25.
- [Security compliance toolkit and baselines — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-compliance-toolkit-10) — Microsoft, current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-25.
- [Get-LocalUser — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localuser) — Microsoft, current. Accessed 2026-11-25.
- [Get-NetFirewallProfile — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallprofile) — Microsoft, current. Accessed 2026-11-25.
- [Windows hardening guidance — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/operating-system-security/) — Microsoft, current. Accessed 2026-11-25.
