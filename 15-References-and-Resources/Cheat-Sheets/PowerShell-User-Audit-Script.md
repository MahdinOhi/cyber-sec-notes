---
title: PowerShell User Audit Script Guide
module: References and Resources
category: Cheat Sheets
resource_type: script
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - powershell
  - windows
  - audit
  - script
url: https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/
related_modules:
  - 15-References-and-Resources/Documentation
  - 06-Operating-System-Security/Windows-Security
  - 11-Identity-and-Access-Management/Active-Directory
---

# PowerShell User Audit Script Guide

> [!info]+ Key idea
>
> This guide builds a read-only PowerShell script that lists local Windows accounts, checks which accounts belong to the Administrators group, and writes a CSV report with no passwords.

> [!warning]+ Validation status
>
> Code in this guide is NOT_TESTED. It was not executed in this environment. All user names are synthetic. Run the script only on a Windows lab machine you own or administer.

---

## Purpose

A local account audit answers simple questions. Which accounts exist locally? Which are enabled? Which are members of the Administrators group? When did they last log on? Are passwords required or set to expire?

The script exports those facts to CSV. It is useful for a baseline snapshot in a lab and for noticing unexpected accounts after an exercise.

This is a local audit. It does not query domain controllers or cloud identity providers. Domain-wide auditing belongs in `11-Identity-and-Access-Management/Active-Directory/`. Windows security concepts belong in `06-Operating-System-Security/Windows-Security/`.

---

## Script Workflow

```mermaid
flowchart TD
  A["Check local accounts module"] --> B["Read all local users"]
  B --> C["Read administrator group members"]
  C --> D["Build one row per user"]
  D --> E["Export CSV without secrets"]
```

The diagram shows the two reads that feed the report. Group membership is joined to each user by name. No password material enters the output.

---

## Prerequisites

- Windows 10, Windows 11, or Windows Server lab machine.
- Windows PowerShell 5.1 or PowerShell 7. The `Microsoft.PowerShell.LocalAccounts` module is available in Windows PowerShell 5.1.
- A standard user account where possible. Some fields need elevation.
- A writable output directory.
- Synthetic local accounts created in the lab, such as `lab-user` and `lab-admin`.

The official module documentation notes that the module is not available in 32-bit PowerShell on a 64-bit system. Use a 64-bit session.

---

## Dependencies and Installation

No external package is required. The `Microsoft.PowerShell.LocalAccounts` module ships with supported Windows versions. The script imports `Get-LocalUser`, `Get-LocalGroup`, and `Get-LocalGroupMember`.

Save the code as `lab_user_audit.ps1` in a lab directory.

```powershell
New-Item -ItemType Directory -Path 'C:\Lab\Audit' -Force
notepad 'C:\Lab\Audit\lab_user_audit.ps1'
```

To run local scripts, your execution policy may need adjustment. Change policy only for the current process, and only in the lab.

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Do not set a machine-wide policy for this exercise.

---

## Complete Code

```powershell
<#
.SYNOPSIS
Read-only audit of local Windows accounts in an authorized lab.
#>
[CmdletBinding()]
param(
    [string]$Output = 'C:\Lab\Audit\local-users.csv',
    [string]$AdminGroup = 'Administrators'
)

$ErrorActionPreference = 'Stop'

if (-not (Get-Module -ListAvailable -Name 'Microsoft.PowerShell.LocalAccounts')) {
    Write-Error 'Microsoft.PowerShell.LocalAccounts module is not available.'
    return 2
}
Import-Module 'Microsoft.PowerShell.LocalAccounts'

try {
    $allUsers = Get-LocalUser
    $admins = @(Get-LocalGroupMember -Group $AdminGroup -ErrorAction SilentlyContinue |
                Select-Object -ExpandProperty Name)
} catch {
    Write-Error "Could not read local accounts: $($_.Exception.Message)"
    return 2
}

$rows = foreach ($user in $allUsers) {
    $groupText = if ($admins -contains $user.Name) { 'yes' } else { 'no' }
    [pscustomobject]@{
        Name                  = $user.Name
        Enabled               = $user.Enabled
        LastLogon             = $user.LastLogon
        PasswordRequired      = $user.PasswordRequired
        PasswordExpires       = $user.PasswordExpires
        UserMayChangePassword = $user.UserMayChangePassword
        AccountExpires        = $user.AccountExpires
        InAdminGroup          = $groupText
    }
}

try {
    $rows | Export-Csv -Path $Output -NoTypeInformation -Encoding UTF8
} catch {
    Write-Error "Could not write output: $($_.Exception.Message)"
    return 2
}

Write-Output "users=$($rows.Count) output=$Output"
```

---

## Code Explanation

`[CmdletBinding()]` enables common parameters such as `-Verbose`. The `param` block defines two options with default values. `-Output` names the report file. `-AdminGroup` names the group to check. The default uses the English group name. On a non-English Windows build, change this value to the localized name.

`$ErrorActionPreference = 'Stop'` converts non-terminating errors into terminating errors. That makes the `try` blocks behave predictably.

`Get-Module -ListAvailable` checks for the module before import. The script stops with a clear error if it is missing. This is better than a confusing command-not-found message.

`Get-LocalUser` returns local account objects. Properties used here are documented in the Microsoft Learn module reference. `Get-LocalGroupMember` returns members of a group. `Select-Object -ExpandProperty Name` turns those objects into a simple list of names.

`ErrorAction SilentlyContinue` on the group query allows the audit to continue if the group is unavailable. The script still reports all account data. The `try` and `catch` around the main queries handle access errors.

The `foreach` block builds one custom object per user. The `InAdminGroup` field becomes `yes` or `no`. Using strings instead of booleans keeps the CSV readable in a spreadsheet.

`Export-Csv -NoTypeInformation` omits the PowerShell type header. `-Encoding UTF8` preserves non-ASCII user names. The final line reports the number of users and the output path.

No password, hash, or token is written to the report. That is a deliberate design choice.

---

## Execution

Open PowerShell in a lab Windows machine and run the script.

```powershell
cd 'C:\Lab\Audit'
.\lab_user_audit.ps1
```

To use a different group name and output path, supply both parameters.

```powershell
.\lab_user_audit.ps1 -AdminGroup 'Administradores' -Output 'C:\Lab\Audit\audit-02.csv'
```

View the report with a separate command.

```powershell
Import-Csv 'C:\Lab\Audit\local-users.csv' | Format-Table -AutoSize
```

Keep each run in a separate file. Comparing two snapshots is the main use of this script.

---

## Output Format

The console prints one line.

```text
users=4 output=C:\Lab\Audit\local-users.csv
```

The CSV has this shape.

```csv
Name,Enabled,LastLogon,PasswordRequired,PasswordExpires,UserMayChangePassword,AccountExpires,InAdminGroup
lab-user,True,11/1/2026 9:14:07 AM,True,True,True,,no
lab-admin,True,11/1/2026 9:10:02 AM,True,True,True,,yes
```

These rows are illustrative synthetic lab data. Empty `AccountExpires` means the account does not expire. Date formatting follows the Windows locale, so record the locale with the report.

---

## Error Handling

The script handles three error classes. A missing module stops the run with a clear message. A failed account query stops the run and prints the exception text. A failed write stops the run with the output path in the message.

Common failures are listed below.

| Failure | Cause | Response |
|---|---|---|
| Module not available | 32-bit PowerShell or unsupported edition | Use 64-bit Windows PowerShell 5.1 |
| Access denied on group query | Insufficient privilege | Run from an elevated lab session if policy allows |
| Script will not run | Execution policy blocks local scripts | Use the process-scoped policy shown above |
| Empty report | No local users visible | Check the account database and permissions |
| Wrong group name | Localized Windows build | Supply the correct `-AdminGroup` value |

Do not weaken execution policy permanently. A process-scoped change disappears when the window closes.

---

## Security Considerations

- This script is read-only. It never changes an account or group.
- The report lists user names and logon times. Treat it as sensitive internal data.
- Do not include password hashes or plaintext passwords. The script does not request them.
- Run on a lab machine first. A domain-joined host may have many local accounts with operational significance.
- Elevated sessions increase risk. Use standard rights unless a specific field requires more.
- An unexpected admin account is a lead, not proof of compromise. Investigate before acting.
- Store reports securely and delete them when the lab exercise ends.

---

## API Limits

The script calls local Windows cmdlets. It makes no network request and uses no external API. There is no key and no rate limit.

`Get-LocalGroupMember` can be slow on a host with a large account database. Run the audit on a schedule you control rather than in a tight loop. If you later extend the script to query a directory service, read that provider's limits and load credentials from a secure store or environment variable.

---

## Limitations

The script covers local accounts only. It does not report domain users, Microsoft accounts, group membership beyond one group, or privileged groups other than the one named in `-AdminGroup`.

Some properties can be empty. `LastLogon` can be blank for an account that has never logged on. An empty value does not mean the account is unused in every context.

The `InAdminGroup` comparison uses the account name. On systems where group members are reported in domain-qualified form, a direct name match can miss an entry. Review the raw `Get-LocalGroupMember` output when the result looks surprising.

The script does not check password strength, lockout policy, or stale accounts. Those require additional cmdlets and policy data.

---

## Testing Method

Validation is NOT_TESTED in this environment. To test the script in your lab, follow these steps.

First, check syntax without running the commands.

```powershell
$null = [System.Management.Automation.Language.Parser]::ParseFile(
    'C:\Lab\Audit\lab_user_audit.ps1', [ref]$null, [ref]$errors)
$errors
```

The `$errors` variable must be empty.

Second, confirm the module is present.

```powershell
Get-Module -ListAvailable -Name 'Microsoft.PowerShell.LocalAccounts'
```

Third, create two synthetic local users in the lab if needed, then run the script and confirm that both appear in the CSV.

Fourth, compare one row with a direct cmdlet call.

```powershell
Get-LocalUser -Name 'lab-user' | Select-Object Name, Enabled
```

Fifth, verify that the report contains no password field by searching the CSV header.

```powershell
Select-String -Path 'C:\Lab\Audit\local-users.csv' -Pattern 'password' -SimpleMatch
```

The only expected matches are `PasswordRequired` and `PasswordExpires`, which are flags rather than secrets. Record the Windows build, PowerShell version, and date in your lab notes.

---

## Interpretation Guide

A CSV row is a starting point, not a verdict. Read the fields together.

An account that is enabled, has no password required, and belongs to the Administrators group deserves review. Each fact has a mundane explanation in some labs. A service account may intentionally have no password. The point is to verify the explanation rather than assume it.

A blank `LastLogon` can mean the account never logged on, or that the value was not available to the cmdlet. Check the account directly before reporting it as unused. An old logon date is also weak evidence. An account can be used through a mechanism that does not update that field.

`PasswordExpires` and `UserMayChangePassword` describe policy flags, not password quality. A strong password with no expiry can be acceptable. A weak password with expiry every 30 days can still be unacceptable. The script cannot judge either.

Comparison between two snapshots is where the tool is most useful. A new local admin account that was not present in the baseline is a clear change. Record the exact time of both snapshots and note any lab exercise that explains the change. If nobody can explain it, escalate through your lab procedure.

The group comparison uses names. If the domain-qualified form appears in group membership, the script can report `no` even though the account is a member. Check the raw group output when a result contradicts what you see in the graphical tool.

Always keep the report inside the lab. Account names and logon times help an attacker build a target list.

---

## Common Questions

Does this audit cover domain accounts? No. It reads only the local account database. Domain identity data requires directory cmdlets and appropriate permissions.

Why not report password hashes? Hashes are not needed for this baseline, and handling them adds risk. If an investigation requires them, collect them under a separate authorized procedure.

Can a lab user hide from `Get-LocalUser`? A compromised system can lie about anything. In a normal lab, the cmdlet reflects the local database. For incident work, use trusted tooling and corroborate with other sources.

---

## Related Notes

- [[PowerShell-Cheat-Sheet]] for cmdlet syntax reference.
- [[Bash-System-Inventory-Script]] for the Linux account inventory equivalent.
- [[Active-Directory-Cheat-Sheet]] for domain-level identity work.
- Path text: `06-Operating-System-Security/Windows-Security/`, `11-Identity-and-Access-Management/Active-Directory/`.

---

## References

- Microsoft.PowerShell.LocalAccounts Module, official Microsoft Learn reference. https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/ — Accessed 2026-11-27.
- Get-LocalUser cmdlet reference. https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localuser — status REVIEW_REQUIRED, not fetched during this pass.
- Get-LocalGroupMember cmdlet reference. https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localgroupmember — status REVIEW_REQUIRED, not fetched during this pass.
- About Execution Policies, Microsoft Learn. https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies — status REVIEW_REQUIRED, not fetched during this pass.
