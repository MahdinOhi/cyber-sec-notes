---
title: Windows Security Audit Lab
aliases:
  - Windows Host Audit Lab
  - PowerShell Security Audit Exercise
tags:
  - operating-system-security
  - security-auditing
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Security Audit Lab

> [!info]+ Key idea
>
> A Windows security audit collects account, policy, endpoint-protection, and logging evidence in one pass. In this lab you write a PowerShell script that gathers those settings from a VM and produce a classified report with pass, fail, and review findings.

## Title and Objective

This lab is titled "Auditing a Windows host with PowerShell". Its objective is to create a repeatable audit that covers the controls introduced in earlier Windows labs. You will collect local account data, password policy, firewall and Defender state, UAC settings, remote access, and audit policy, then explain each finding.

By the end of this lab you will be able to:

1. List the main evidence sources for a Windows security audit.
2. Write a PowerShell script that emits structured findings.
3. Interpret account and policy results without overstating them.
4. Compare results with a published baseline such as CIS or Microsoft guidance.
5. Describe how repeat audits reveal drift.

The theory behind this lab is in [[Windows-Security-Auditing]], [[Windows-Security-Config-Audit-PS]], and [[Security-Baselines-Windows]].

## Difficulty

Intermediate. The script uses common cmdlets and one registry path per control.

## Learning Outcomes

After this lab you can produce a Windows audit report, explain which checks are reliable and which need context, identify gaps such as a disabled audit subcategory, and recommend remediation through change control.

## Prerequisites

- A Windows 11 or Windows Server 2022 evaluation VM with snapshot support.
- PowerShell running as Administrator inside the VM.
- Completion of [[Security-Baseline-Lab]] is helpful but not required.
- Basic familiarity with `Get-*` cmdlets.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `Get-LocalUser` | List accounts and state | `Get-LocalUser` |
| `Get-LocalGroupMember` | List privileged group members | `Get-LocalGroupMember -Group Administrators` |
| `net accounts` | Read password and lockout policy | `net accounts` |
| `Get-NetFirewallProfile` | Read firewall state | `Get-NetFirewallProfile` |
| `Get-MpComputerStatus` | Read Defender health | `Get-MpComputerStatus` |
| `auditpol` | Read audit subcategories | `auditpol /get /category:*` |
| `Get-ItemProperty` | Read registry policy values | `Get-ItemProperty` |

All tools are built into Windows.

## Lab Environment

> [!warning+] Audit only, inside the VM
>
> Take a snapshot named `winaudit-clean`. The script performs read-only collection and does not remediate. Do not publish the report outside the lab because it contains account names and configuration details. All output shown is illustrative and was not generated in the writing environment; values will differ by build.

Create `C:\Lab\WindowsAudit` for the script and report.

## Initial Configuration

Prepare the workspace and confirm evidence sources:

```powershell
# Purpose: create the directory and verify basic collection works.
New-Item -ItemType Directory -Force -Path C:\Lab\WindowsAudit | Out-Null
Set-Location C:\Lab\WindowsAudit
Get-LocalUser | Select-Object -First 3 Name, Enabled
net accounts
```

## Safety Requirements

- Run the script only inside the VM.
- Do not change settings from the audit script.
- Mark findings that depend on organisational policy as review.
- Do not include real passwords or secrets in the report.
- Treat all sample findings as illustrative.

## Step-by-Step Procedure

1. Create `Invoke-WindowsAudit.ps1` from the Commands and Scripts section.
2. Run it in an elevated PowerShell session and export the report.
3. Review each finding and classify it.
4. Confirm that the script does not change any setting by comparing with the snapshot baseline.
5. Identify at least one finding that needs human judgement and explain why.
6. Compare the report with the CIS Windows benchmark structure and note coverage gaps.
7. Describe safe remediation for one failing control.
8. Explain how to schedule repeat audits and store reports for drift analysis.

## Commands and Scripts

Save this as `Invoke-WindowsAudit.ps1`:

```powershell
# Purpose: read-only Windows security audit for an isolated lab VM.
$findings = @()

function Add-Finding {
    param($Check, $Value, $Expectation, $Status)
    $script:findings += [pscustomobject]@{
        Check       = $Check
        Value       = $Value
        Expectation = $Expectation
        Status      = $Status
    }
}

$admins = Get-LocalGroupMember -Group Administrators -ErrorAction SilentlyContinue
Add-Finding 'Administrators group' $admins.Count 'approved list' 'Review'

$guest = Get-LocalUser -Name Guest -ErrorAction SilentlyContinue
Add-Finding 'Guest disabled' $guest.Enabled 'False' $(if ($guest.Enabled -eq $false) { 'Pass' } else { 'Fail' })

$disabled = (Get-LocalUser | Where-Object Enabled -eq $false).Count
Add-Finding 'Disabled accounts' $disabled 'review list' 'Review'

$policy = net accounts | Out-String
$lockout = ($policy -split "`n" | Select-String 'Lockout threshold').ToString().Trim()
Add-Finding 'Lockout threshold' $lockout 'organisation value' 'Review'

$profiles = Get-NetFirewallProfile | Where-Object Enabled -eq $false
Add-Finding 'Firewall profiles enabled' $profiles.Count '0' $(if ($profiles.Count -eq 0) { 'Pass' } else { 'Fail' })

$defender = Get-MpComputerStatus -ErrorAction SilentlyContinue
Add-Finding 'Real time protection' $defender.RealTimeProtectionEnabled 'True' $(if ($defender.RealTimeProtectionEnabled) { 'Pass' } else { 'Fail' })

$sysPath = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System'
$uac = Get-ItemProperty -Path $sysPath -ErrorAction SilentlyContinue
Add-Finding 'UAC enabled' $uac.EnableLUA '1' $(if ($uac.EnableLUA -eq 1) { 'Pass' } else { 'Fail' })
Add-Finding 'Secure desktop prompt' $uac.PromptOnSecureDesktop '1' $(if ($uac.PromptOnSecureDesktop -eq 1) { 'Pass' } else { 'Review' })

$rdp = Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' -ErrorAction SilentlyContinue
Add-Finding 'RDP disabled' $rdp.fDenyTSConnections '1' $(if ($rdp.fDenyTSConnections -eq 1) { 'Pass' } else { 'Review' })

$logPath = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging'
$log = Get-ItemProperty -Path $logPath -ErrorAction SilentlyContinue
Add-Finding 'Script block logging' $log.EnableScriptBlockLogging '1' $(if ($log.EnableScriptBlockLogging -eq 1) { 'Pass' } else { 'Review' })

$findings | Format-Table -AutoSize
$findings | Export-Csv -Path .\windows-audit.csv -NoTypeInformation
```

Run it:

```powershell
# Purpose: execute the audit and display the CSV results.
Set-Location C:\Lab\WindowsAudit
powershell.exe -ExecutionPolicy Bypass -File .\Invoke-WindowsAudit.ps1
Import-Csv .\windows-audit.csv | Format-Table -AutoSize
```

## Expected Output

Illustrative audit table:

```text
Check                    Value Expectation    Status
-----                    ----- -----------    ------
Administrators group     2     approved list  Review
Guest disabled           False False          Pass
Disabled accounts        3     review list    Review
Lockout threshold        0     organisation   Review
Firewall profiles enabled 0    0               Pass
Real time protection     True  True           Pass
UAC enabled              1     1               Pass
Secure desktop prompt    1     1               Pass
RDP disabled             0     1               Review
Script block logging           1               Review
```

An empty value for script block logging means the policy key was not present. The script records this as review rather than guessing.

## Technical Explanation

The Windows audit follows the same loop as the Linux version but reads different sources. Local account data comes from the LocalAccounts module. Password and lockout policy comes from `net accounts`. Firewall and Defender state come from their own modules. Registry paths under `HKLM` hold UAC, remote desktop, and PowerShell logging policy. `auditpol` can be added for audit subcategory coverage.

Each source has a scope. `Get-LocalUser` reports accounts on the local machine, not domain accounts. `net accounts` reports local policy, which can be overridden by domain policy. Registry values under policy keys may be absent because no policy was set, not because a feature is disabled. A careful audit records the source and the meaning of an empty value.

Findings are evidence, not conclusions. A guest account that is disabled is a pass. An RDP value that suggests remote desktop is enabled is a review item because the organisation may require it. Script block logging that is not configured is a review item because the correct setting depends on policy.

```mermaid
flowchart TD
    A["Local accounts module"] --> D["Findings object"]
    B["Policy and registry values"] --> D
    C["Security product modules"] --> D
    D --> E["Classify pass fail review"]
    E --> F["CSV report"]
    F --> G["Remediation with change control"]
```

## Security Analysis

Windows audits are valuable because many security settings live in different places. A host can have a strong firewall but weak logging, or good UAC but an enabled guest account. Collecting all controls in one pass makes gaps visible. The script also provides a baseline for comparison after changes.

The main limitation is context. Domain-joined systems inherit policy that the local view may not show completely. Some settings are managed by mobile device management or security baselines. A service may require RDP or a specific account. An auditor must confirm the system role before recommending changes.

Report sensitivity is a real concern. Account names, group membership, and configuration details help an attacker plan. Store reports with restricted access and delete them after the lab. In an organisation, reports are usually sent to a secured compliance store and tracked over time.

## Verification

- The script runs without syntax errors in an elevated session.
- A CSV report is produced with four columns.
- Every finding has a status of pass, fail, or review.
- Missing registry values are marked review rather than pass.
- Firewall and Defender results agree with earlier lab observations.
- No setting changed as a result of running the script.
- The report contains no credentials.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Local account cmdlets not found | Running PowerShell Core without the module path | Use Windows PowerShell 5.1 inside the VM |
| `Get-MpComputerStatus` returns nothing | Defender not present in the edition | Mark the check as review and note the edition |
| Registry values are empty | Policy keys never created | Treat as review and confirm with `Get-ItemProperty` |
| `net accounts` output differs by language | Localised field names | Match on numeric values or adjust the search string |
| CSV contains only headers | Scope error inside the function | Confirm `$script:findings` is used |
| Script blocked by execution policy | Local script policy | Use `-ExecutionPolicy Bypass` inside the VM |

## Cleanup

1. Remove the script and reports: `Remove-Item -Recurse -Force C:\Lab\WindowsAudit`.
2. Confirm no setting was changed by comparing with the `winaudit-clean` snapshot.
3. Shut down the VM and restore the snapshot.
4. Keep only your written classification table.

## Review Questions

1. Which sources provide local account evidence on Windows?
2. Why can a local audit miss domain policy?
3. Why is an absent registry policy value marked review?
4. Name one control where the correct value depends on system role.
5. How do repeat audits support drift detection?
6. Why are audit reports sensitive?

## References

- [Windows security auditing — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/security-auditing) — Microsoft, current. Accessed 2026-11-25.
- [Get-LocalUser — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localuser) — Microsoft, current. Accessed 2026-11-25.
- [net accounts — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/net-accounts) — Microsoft, current. Accessed 2026-11-25.
- [CIS Benchmarks — Center for Internet Security](https://www.cisecurity.org/cis-benchmarks) — CIS, current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, CA-7 Continuous Monitoring](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-25.
- [Windows hardening guidance — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/operating-system-security/) — Microsoft, current. Accessed 2026-11-25.
