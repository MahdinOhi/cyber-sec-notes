---
title: Privileged Account Audit Lab
module: Identity and Access Management
category: Privileged Access Management
difficulty: advanced
tags:
  - privileged-access-management
  - lab
  - active-directory
  - audit
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn
  - MITRE ATT&CK
---

# Privileged Account Audit Lab

> [!info]+ Key idea
>
> This lab builds a privileged account inventory in an isolated Windows lab domain and identifies over-privileged service accounts. The exercise turns the governance ideas in [[27-Service-Account-Governance|Service Account Governance]] into repeatable audit queries.

> [!warning]+ Authorized practice only
>
> Use only the isolated lab domain you created for this course. Do not query or modify a production directory. All accounts and groups are synthetic, and no real credentials appear in this lab.

## Lab Title

Privileged Account Audit Lab: Inventory and Risk Review in an Isolated Domain

## Objective

By the end of this lab you will be able to:

1. Inventory members of privileged groups in a lab domain.
2. Find accounts with service principal names and identify those with static passwords.
3. Detect service accounts that are members of privileged groups.
4. Rank accounts by simple risk indicators.
5. Explain how the findings relate to Kerberoasting and credential theft.
6. Produce a short remediation plan from audit results.

## Difficulty

Advanced. You should understand Active Directory basics, group membership, and PowerShell. Review [[36-Windows-Privileged-Account-Management|Windows Privileged Account Management]] and [[42-Service-Account-Audit|Service Account Audit]] before starting.

## Estimated Duration

90 to 120 minutes, including domain setup, queries, analysis, and cleanup.

## Prerequisites

- An isolated Windows Server lab domain with at least one domain controller.
- A workstation or domain-joined host with RSAT installed.
- An account with rights to read directory attributes in the lab domain.
- Synthetic users and groups created in the lab.
- A local place to store CSV exports for analysis.

## Environment

Use a host-only or internal virtual network with no route to production. The lab domain uses a synthetic suffix such as `lab.local`.

| Item | Value |
|---|---|
| Domain | `lab.local` (synthetic) |
| Domain controller | `dc01.lab.local` |
| Workstation | `ws01.lab.local` |
| Synthetic users | `lab_admin`, `svc_backup`, `svc_report`, `bob` |
| Synthetic groups | `LAB_DomainAdmins`, `LAB_ServerOps` |
| Tools | RSAT ActiveDirectory module, PowerShell 5.1 or 7 |

> [!note+] Illustrative environment
>
> The names and addresses are examples. Substitute the values of your own isolated lab. Nothing in this lab contacts an external service.

## Required Tools

- Windows Server and Windows client virtual machines.
- Remote Server Administration Tools (RSAT) with the ActiveDirectory PowerShell module.
- PowerShell with permission to run local scripts.
- Optional: Python 3.11+ for CSV analysis.

Verify the module is available:

```powershell
Import-Module ActiveDirectory
Get-Command Get-ADUser | Select-Object Name, ModuleName
```

Explanation: the first command loads the module and the second confirms that `Get-ADUser` is available. Expected output is a row naming the module. Common errors include a missing RSAT installation. Code validation: `NOT_TESTED`.

## Setup Instructions

1. Create the synthetic users in the lab domain.

```powershell
Import-Module ActiveDirectory
$users = @("lab_admin", "svc_backup", "svc_report", "bob")
foreach ($user in $users) {
    New-ADUser -Name $user -SamAccountName $user `
        -AccountPassword (Read-Host -AsSecureString "Password for $user") `
        -Enabled $true -PasswordNeverExpires $true
}
```

Explanation: the loop creates four synthetic users with passwords entered interactively. `PasswordNeverExpires` is set only to simplify the lab. Expected output is no errors and four new users. Common errors include an existing name or insufficient rights. Code validation: `NOT_TESTED`.

2. Create synthetic groups and add members.

```powershell
New-ADGroup -Name "LAB_DomainAdmins" -GroupScope Global -GroupCategory Security
New-ADGroup -Name "LAB_ServerOps" -GroupScope Global -GroupCategory Security
Add-ADGroupMember -Identity "LAB_DomainAdmins" -Members "lab_admin", "svc_backup"
Add-ADGroupMember -Identity "LAB_ServerOps" -Members "svc_report"
```

Explanation: the commands create two groups and add lab members. The deliberate mistake is adding `svc_backup`, a service account, to a domain-admin-like group. This is what the audit should find. Expected output is no errors. Code validation: `NOT_TESTED`.

3. Register a service principal name on two service accounts.

```powershell
setspn -S MSSQLSvc/ws01.lab.local:1433 svc_backup
setspn -S HTTP/ws01.lab.local svc_report
```

Explanation: `setspn -S` registers a service principal name and checks for duplicates. Expected output confirms the SPN was added. Common errors include a duplicate SPN or insufficient rights. Code validation: `NOT_TESTED`.

## Test Identities

| Account | Type | Deliberate condition |
|---|---|---|
| `lab_admin` | Human admin | Member of `LAB_DomainAdmins`, expected |
| `svc_backup` | Service | Has SPN and is in `LAB_DomainAdmins`, high risk |
| `svc_report` | Service | Has SPN and is in `LAB_ServerOps`, medium risk |
| `bob` | Standard user | No SPN, no privilege, baseline |

All identities are synthetic. Do not reuse these names for real accounts.

## Step-by-Step Procedure

1. Inventory privileged group membership.

```powershell
Import-Module ActiveDirectory
Get-ADGroupMember -Identity "LAB_DomainAdmins" |
    Select-Object Name, SamAccountName, ObjectClass |
    Format-Table -AutoSize
```

2. List all accounts with SPNs.

```powershell
Get-ADUser -Filter {servicePrincipalName -like "*"} `
    -Properties servicePrincipalName, MemberOf, PasswordLastSet, LastLogonDate |
    Select-Object SamAccountName, PasswordLastSet, LastLogonDate,
        @{Name = "SPNs"; Expression = { $_.servicePrincipalName -join ", " }} |
    Format-Table -AutoSize
```

3. Find SPN-bearing accounts in privileged groups.

```powershell
$privileged = "LAB_DomainAdmins", "LAB_ServerOps"
Get-ADUser -Filter {servicePrincipalName -like "*"} -Properties MemberOf |
    ForEach-Object {
        $user = $_
        foreach ($group in $privileged) {
            if ($user.MemberOf -match [regex]::Escape($group)) {
                [pscustomobject]@{
                    User = $user.SamAccountName
                    Group = $group
                }
            }
        }
    } | Format-Table -AutoSize
```

4. Export a CSV for analysis.

```powershell
Get-ADUser -Filter {servicePrincipalName -like "*"} `
    -Properties servicePrincipalName, MemberOf, PasswordLastSet, LastLogonDate |
    ForEach-Object {
        [pscustomobject]@{
            name              = $_.SamAccountName
            privileged        = ($_.MemberOf -match "LAB_DomainAdmins|LAB_ServerOps").Count -gt 0
            interactive_logon = $false
            managed           = $false
            last_logon_days   = 120
        }
    } | Export-Csv -Path "C:\LabExports\lab_service_accounts.csv" -NoTypeInformation
```

Explanation of step 4: the command writes a synthetic analysis file. The values for interactive logon, managed status, and logon age are illustrative placeholders in this lab; in a real audit they come from directory and log data. Expected output is a CSV file. Code validation: `NOT_TESTED`.

5. Run the Python analysis from [[42-Service-Account-Audit|Service Account Audit]] against the CSV and record the scores.

6. Write a short remediation plan for `svc_backup`: convert to gMSA or place its secret in a vault, remove it from the privileged group, and rotate its password.

## Commands and Code

The audit relies on three PowerShell patterns: enumerate group members, filter accounts with SPNs, and correlate the two. The Python scoring model adds points for privilege, interactive logon, static passwords, and staleness. The model is a teaching aid, not a production risk engine.

```python
# Purpose: rank synthetic lab service accounts from a CSV export.
# Prerequisites: Python 3.11+; the CSV created in step 4.
# Dependencies: standard library only.
# Security: reads metadata only; no credentials.
import csv
from pathlib import Path

report = Path("C:/LabExports/lab_service_accounts.csv")
with report.open(newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

for row in rows:
    score = 0
    reasons = []
    if row.get("privileged", "").lower() == "true":
        score += 3
        reasons.append("privileged")
    if row.get("interactive_logon", "").lower() == "true":
        score += 2
        reasons.append("interactive logon")
    if row.get("managed", "").lower() != "true":
        score += 1
        reasons.append("static password")
    if int(row.get("last_logon_days", "0")) > 90:
        score += 2
        reasons.append("stale")
    print(f"{row.get('name')}: score={score} reasons={','.join(reasons)}")
```

Explanation: the script reads each row, adds points for each risk indicator, and prints a ranked summary. Expected output is one line per account with a score and reasons. Common errors include a missing CSV or wrong column names. Limitations: the values in the CSV are synthetic placeholders for this lab. Code validation: `NOT_TESTED`.

## Expected Results

- Step 1 lists `lab_admin` and `svc_backup` in `LAB_DomainAdmins`.
- Step 2 lists `svc_backup` and `svc_report` with their SPNs.
- Step 3 flags `svc_backup` as a service account in a privileged group.
- Step 4 produces a CSV with four rows.
- Step 5 produces scores where `svc_backup` ranks highest because it is privileged, static, and stale in the synthetic data.
- The remediation plan names a concrete action for the highest-risk account.

> [!note+] Illustrative findings
>
> These results describe the intended lab state. Your output may differ if your setup changes. Record the actual output you observe and label it as your own observation.

## Technical Explanation

Service accounts with service principal names are targets for Kerberoasting, described in [[30-Kerberoasting|Kerberoasting]]. An attacker with any authenticated domain account can request a service ticket for those SPNs, take the encrypted portion offline, and guess the password. If the service account is also a domain administrator, a successful guess yields domain-wide access. This is why the combination of an SPN, a static password, and privileged membership is so dangerous.

The audit queries work because Active Directory stores SPNs in the `servicePrincipalName` attribute and group membership in the `MemberOf` attribute. The PowerShell filter expression selects accounts with any SPN. Correlating that set with privileged groups finds the highest-risk accounts quickly.

The `LastLogonDate` attribute is useful but imperfect. It is not replicated to every domain controller, so an accurate check queries the domain controller holding the PDC emulator role. The lab uses a fixed placeholder value to keep the exercise simple.

Remediation follows the principle of least privilege. Convert the service account to a group managed service account where supported, remove it from the privileged group, and rotate its password. See [[36-Windows-Privileged-Account-Management|Windows Privileged Account Management]] and [[38-Secret-Rotation|Secret Rotation]].

The deliberately misconfigured service account is the heart of this exercise. `svc_backup` has three properties that combine into a serious risk. It has a service principal name, so any authenticated domain user can request a service ticket for it. It has a static password, so that ticket can be guessed offline. It is a member of a domain-administrator-like group, so a successful guess yields directory-wide rights. Remove any one of those properties and the attack chain becomes much harder.

This combination is not hypothetical. It appears when an operator needs a service to work quickly, adds the account to a powerful group, and never removes the membership. Over time the exception becomes invisible. An audit that looks only at people misses it completely. That is why you inventoried non-human identities separately in step 2.

The correlation in step 3 works because Active Directory exposes both group membership and SPNs as attributes. A query can join them without special tools. The same query helps an attacker and a defender, which is a recurring theme in privileged access management. The difference is that the defender runs it regularly and acts on the results.

Your CSV in step 4 uses placeholder values for interactive logon, managed status, and logon age. In a real audit those values come from directory attributes and event logs. Interactive logon comes from logon type 2 events. Managed status comes from the managed service account attribute. Logon age comes from the last logon attribute, with the caveat that it is not replicated to every domain controller. Replacing placeholders with real data turns the teaching model into a usable triage tool.

The remediation plan is the most important deliverable. A finding without an action is just a list. For `svc_backup`, the plan should name the owner, the action, and the sequence. Convert to gMSA if the application supports it. If it does not, move the password into a vault and set a rotation schedule. Remove the privileged group membership after confirming that the service still works. Rotate the password because the old value may have been exposed through the lab exercise. Record a target date and verify closure at the next review.

Think about detection as well. Notifications should fire when a service account signs in interactively, when a new SPN appears on a privileged account, or when ticket requests for a service account spike. These are the patterns described in [[30-Kerberoasting|Kerberoasting]]. The audit is a point-in-time control; monitoring is the continuous control. You need both.

Finally, note the ownership question. An account with no owner will not be reviewed. Assign ownership as part of the audit, not as a separate project. An owner is a person or team responsible for justifying the account's existence and rights at every review.


Before you verify, consider how this audit would change if the directory were larger. A single PowerShell query is fine for a lab; a real environment needs scheduled exports, a historical record so you can see trends, and a comparison with previous periods. Store the results in a controlled location because the inventory itself is sensitive: it tells an attacker which accounts are valuable. Give each finding an owner and a target date, and revisit open items at the next review. An audit that produces a list but no assigned actions has little effect. The reference notes in [[27-Service-Account-Governance|Service Account Governance]] describe the broader process. Also note that a gMSA is not automatically safe: it still needs rights scoped to its task. The audit finds candidates for conversion; it does not replace judgement about what the account should be allowed to do.


## Verification

Confirm success by checking:

1. The group inventory includes both expected members.
2. The SPN query returns exactly the two service accounts.
3. The correlation flags `svc_backup`.
4. The CSV file exists and has a header row.
5. The Python script prints a score for each row.
6. Your remediation plan names a specific action for `svc_backup`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Import-Module ActiveDirectory` fails | RSAT not installed | Install RSAT on the lab workstation |
| `setspn` reports duplicate SPN | SPN already registered in lab | Use a different synthetic SPN |
| Empty SPN query | SPNs not registered | Re-run the setup commands |
| Python cannot find CSV | Wrong path | Check the export path and update the script |
| Correlation returns nothing | Group names differ | Match the group names used in setup |

## Security Considerations

- Keep all activity inside the isolated lab domain.
- Never enter a real password into the setup commands.
- Do not save passwords in scripts. `Read-Host -AsSecureString` collects them interactively.
- Treat audit output as sensitive because it maps privileges.
- Delete the CSV export at cleanup so synthetic data does not linger.
- Do not apply the deliberate misconfiguration to a production domain.

## Cleanup

1. Remove the synthetic group memberships.

```powershell
Remove-ADGroupMember -Identity "LAB_DomainAdmins" -Members "lab_admin", "svc_backup" -Confirm:$false
Remove-ADGroupMember -Identity "LAB_ServerOps" -Members "svc_report" -Confirm:$false
```

2. Remove the synthetic groups and users.

```powershell
Remove-ADGroup -Identity "LAB_DomainAdmins" -Confirm:$false
Remove-ADGroup -Identity "LAB_ServerOps" -Confirm:$false
Remove-ADUser -Identity "lab_admin" -Confirm:$false
Remove-ADUser -Identity "svc_backup" -Confirm:$false
Remove-ADUser -Identity "svc_report" -Confirm:$false
Remove-ADUser -Identity "bob" -Confirm:$false
```

3. Remove the export file.

```powershell
Remove-Item -Path "C:\LabExports\lab_service_accounts.csv" -Force
```

4. If the lab domain is disposable, delete the virtual machines. This is the preferred cleanup.

Explanation: these commands restore the lab domain to its prior state. Deleting the VMs is stronger and removes all synthetic artifacts. Code validation: `NOT_TESTED`.

## Review Questions

1. Why are service accounts with SPNs attractive targets?
2. What is the risk of a service account in a domain administrator group?
3. Why is `LastLogonDate` not always accurate?
4. What does a high score in the Python model indicate?
5. Why should a service account be converted to gMSA where possible?
6. How does this lab support the principle of least privilege?
7. Which finding would you remediate first, and why?

## References

- [Microsoft: Group Managed Service Accounts overview](https://learn.microsoft.com/en-us/windows-server/security/group-managed-service-accounts/group-managed-service-accounts-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft: ActiveDirectory PowerShell module](https://learn.microsoft.com/en-us/powershell/module/activedirectory/) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Service Principal Names](https://learn.microsoft.com/en-us/windows/win32/ad/service-principal-names) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Kerberoasting (T1558.003)](https://attack.mitre.org/techniques/T1558/003/) — The MITRE Corporation. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: AC-6 Least Privilege](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
