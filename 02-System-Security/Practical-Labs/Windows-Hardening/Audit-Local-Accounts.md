---
title: Audit Local Accounts
aliases:
  - Windows Local Account Audit
  - Administrator Account Review
  - Dormant Account Detection
tags:
  - system-security
  - windows-hardening
  - identity
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Audit Local Accounts

> [!info]+ Key idea
>
> Local accounts are a persistent way onto a Windows host, and forgotten or over-privileged accounts are common findings during an audit. This lab teaches you to inventory local users, identify administrators, find dormant and never-expiring accounts, and check the built-in accounts.

## Lab Title

Audit Local Accounts and Privileged Group Membership on an Isolated Windows Virtual Machine.

## Objective

By the end of this lab you will be able to list all local users and their state, identify members of the Administrators and Remote Desktop Users groups, find accounts whose passwords never expire or that have not logged in recently, check the status of the built-in Administrator and Guest accounts, and create and remove a dummy practice account safely.

## Difficulty Level

Intermediate. You will create a local account and read privileged group membership, so you must run an elevated terminal and follow the cleanup exactly.

## Required Knowledge

A local account is stored on the machine itself in the SAM database, as opposed to a domain account stored on a domain controller. Windows assigns each account a security identifier (SID), a unique number used internally. A group is a collection of accounts; membership in the Administrators group grants broad privileges, and membership in Remote Desktop Users allows interactive network logon. A dormant account is one that has not been used for a long time and may be forgotten. Read [[User-Account-Hardening]] and [[Principle-of-Least-Privilege]] before starting, and [[Authorization-Security]] for how group rights are applied.

## Required Tools

- VirtualBox or VMware Workstation Player.
- A Windows 11 23H2 or Windows Server 2022 evaluation VM on a host-only network, with a snapshot named `pre-account-audit`.
- An elevated PowerShell terminal.
- Cmdlets from the `Microsoft.PowerShell.LocalAccounts` module (`Get-LocalUser`, `New-LocalUser`, `Get-LocalGroupMember`) and `net user` as a cross-check.
- Dummy credentials: account `labuser`, password `Lab-Only-Password-123`.

## Lab Environment

Work on one isolated Windows VM on `192.168.56.0/24`. Use only dummy local accounts. Take the snapshot before creating any account. Do not query or modify accounts on a domain-joined production machine; this lab is strictly local and isolated.

## Network and System Architecture

The diagram shows where local account data lives and which commands read it. All evidence stays on the VM.

```mermaid
flowchart TD
    ADMIN["Elevated PowerShell session"]
    SAM["SAM database (local accounts)"]
    GROUPS["Local groups: Administrators, Remote Desktop Users"]
    EVENTS["Security log: logon events"]
    REPORT["Account inventory report"]
    SNAP["Snapshot: pre-account-audit"]
    ADMIN --> SAM
    ADMIN --> GROUPS
    ADMIN --> EVENTS
    SAM --> REPORT
    GROUPS --> REPORT
    EVENTS --> REPORT
    SAM --- SNAP
```

The snapshot link shows that account changes are reversible by restoring the VM, which is the final rollback step.

## Safety Requirements

Creating an account and adding it to a group changes the local security database. Run PowerShell as administrator, use the dummy account name and password only, and remove the practice account during cleanup. Never create a real-looking account or reuse a password from another context. Keep the snapshot so any mistake can be undone. Because group membership can grant powerful rights, double-check the group name before adding anyone.

## Initial System State

Start from the snapshot-ready VM and confirm you can read local accounts:

```powershell
Get-LocalUser | Select-Object Name, Enabled, LastLogon
net user
```

`Get-LocalUser` reads accounts from the local account database; `Select-Object` keeps the most useful columns. `net user` is the classic command-line equivalent. Both are read-only. Verification: you should see built-in accounts such as Administrator and Guest, plus any accounts created during VM setup. Note the list before you add anything.

## Step-by-Step Procedure

1. List all local users with their enabled state and last logon.
2. List members of the Administrators group and examine why each is a member.
3. List members of Remote Desktop Users to see who can log in over the network.
4. Find accounts with passwords set to never expire or with no recent logon.
5. Check the state of the built-in Administrator and Guest accounts.
6. Create a dummy practice account with a non-expiring password.
7. Run the discovery commands again and confirm the new account is detected as a finding.
8. Write an inventory report and verify it.
9. Remove the practice account and restore the snapshot.

## Commands and Scripts

```powershell
# Purpose: inventory local users with state and logon time.
Get-LocalUser | Select-Object Name, Enabled, LastLogon, PasswordNeverExpires | Format-Table -AutoSize
```

This shows each account, whether it is enabled, when it last logged on, and whether its password bypasses expiration policy. `PasswordNeverExpires` is a risk signal because it defeats rotation. `# Example output on Windows 11 23H2 (illustrative): Administrator True, Guest False, labuser True, last logon times vary.`

```powershell
# Purpose: list privileged group membership.
Get-LocalGroupMember -Group 'Administrators'
Get-LocalGroupMember -Group 'Remote Desktop Users'
```

`Get-LocalGroupMember` returns members of a named local group, including their principal source. Membership in Administrators grants extensive rights, and membership in Remote Desktop Users permits network logon; both should be short lists. An elevated terminal is recommended. If the group has no members, the command reports that instead of an error.

```powershell
# Purpose: find risky account configurations.
Get-LocalUser | Where-Object { $_.Enabled -and $_.PasswordNeverExpires } |
  Select-Object Name, LastLogon
```

`Where-Object` filters the user list to enabled accounts whose passwords never expire. This is a simple risk query you can extend with a last-logon cutoff. To find dormant accounts, compare `LastLogon` with a chosen date; note that `LastLogon` is not replicated between domain controllers, which matters only on domain-joined systems, not this local VM.

```powershell
# Purpose: check built-in accounts by well-known SID.
Get-LocalUser | Where-Object { $_.SID -like 'S-1-5-*-500' -or $_.SID -like 'S-1-5-*-501' } |
  Select-Object Name, SID, Enabled
```

The built-in Administrator account has a relative identifier ending in 500 and Guest ends in 501. Checking by SID is more reliable than checking by name, because these accounts can be renamed. Best practice is to disable Guest and to disable or tightly control the built-in Administrator. Reading SIDs requires no special privilege beyond local access.

```powershell
# Purpose: create a dummy practice account with a non-expiring password.
$pwd = ConvertTo-SecureString 'Lab-Only-Password-123' -AsPlainText -Force
New-LocalUser -Name 'auditdummy' -Password $pwd -PasswordNeverExpires -Description 'Lab practice account'
Add-LocalGroupMember -Group 'Users' -Member 'auditdummy'
```

`ConvertTo-SecureString` turns the dummy password into the secure type that `New-LocalUser` requires; `-AsPlainText -Force` is acceptable here only because the password is a known throwaway value. `New-LocalUser` creates the account, and `Add-LocalGroupMember` places it in the Users group. `sudo` does not exist on Windows; instead you need an elevated PowerShell session. Verification: `Get-LocalUser -Name auditdummy` should show it enabled with `PasswordNeverExpires` set.

```powershell
# Purpose: re-run discovery and save an inventory report.
Get-LocalUser | Where-Object { $_.Enabled -and $_.PasswordNeverExpires } |
  Select-Object Name, LastLogon | Out-File "$env:USERPROFILE\Documents\account-inventory.txt"
Get-LocalGroupMember -Group 'Administrators' |
  Out-File "$env:USERPROFILE\Documents\account-inventory.txt" -Append
Get-Content "$env:USERPROFILE\Documents\account-inventory.txt"
```

`Out-File` writes the risky-account list, and `-Append` adds the Administrators list to the same report. `Get-Content` displays it. Verification: `auditdummy` should appear in the first section because of `PasswordNeverExpires`, and the Administrators list should not contain it. `# Example output on Windows 11 23H2 (illustrative).`

## Expected Output

The initial inventory shows built-in accounts and any setup accounts. The Administrators group contains at least the account used to install the VM; Remote Desktop Users may be empty. After creating `auditdummy`, the risky-account query lists it because its password never expires, but the Administrators list does not change. The report file contains both sections. Exact account names and dates differ per image, so use your own VM output as evidence and treat quoted values as illustrative.

## Technical Explanation

Windows local accounts are stored in the SAM database, with each account identified by a security identifier rather than just a name. This is why checking the built-in accounts by SID suffix (500 for Administrator, 501 for Guest) is more robust than name matching: renaming an account does not change its SID. Group membership then layered on top determines what an account can do. The Administrators group is the local equivalent of root, so every member is effectively a local administrator, and Remote Desktop Users controls who can start a graphical network session.

A practical audit looks for exceptions to policy rather than reading every field. Dormant accounts are risky because nobody notices their compromise; a password that never expires is risky because a stolen password keeps working indefinitely; a disabled account is lower risk but should still be documented. The `LastLogon` property is useful but has a limitation: on domain-joined machines it is not replicated, so a domain controller may show an old value. On this isolated local VM that limitation does not apply.

Creating a practice account demonstrates how findings arise from ordinary configuration choices. The account is harmless in the lab, but the same properties on a real host would be a legitimate audit finding. The proper response to such findings is documented in [[User-Account-Hardening]] and [[Privilege-Reduction]]: disable or remove unnecessary accounts, restrict group membership, and enforce expiration. This lab supplies the detection step that precedes those fixes, supporting [[Accountability]] and [[Authorization-Security]].

## Verification Procedure

Confirm the final inventory and that the practice account is correctly classified:

```powershell
Get-LocalUser -Name 'auditdummy' | Select-Object Name, Enabled, PasswordNeverExpires
Test-Path "$env:USERPROFILE\Documents\account-inventory.txt"
Get-Content "$env:USERPROFILE\Documents\account-inventory.txt" | Select-String 'auditdummy'
```

The practice account should be enabled with `PasswordNeverExpires` true, the report file should exist, and its content should include `auditdummy` in the risky-account section. Also confirm the account is not in Administrators with `Get-LocalGroupMember -Group 'Administrators' | Select-Object Name`. If any check fails, repeat the relevant command before cleanup.

## Common Errors

- Running `New-LocalUser` in a non-elevated session, which fails with an access-denied error.
- Forgetting `-AsPlainText -Force`, so `ConvertTo-SecureString` interactive prompt behavior differs.
- Assuming Guest is always disabled; verify its state rather than assuming.
- Reading `LastLogon` on a domain machine and treating an old value as proof of dormancy.

## Troubleshooting

If `Get-LocalUser` is unavailable, use `net user` and `net localgroup Administrators` as alternatives. If account creation reports that the name already exists, remove it with `Remove-LocalUser -Name auditdummy` and retry, or restore the snapshot. If the report file is empty, check the path and rerun with an elevated session. If you accidentally added the practice account to a privileged group, remove it with `Remove-LocalGroupMember -Group '<group>' -Member 'auditdummy'` immediately.

## Security Observations

Account audits regularly uncover dormant administrative accounts, generic shared accounts, and service accounts used interactively, all of which weaken accountability because actions cannot be tied to a single person. The most valuable output is a short list of exceptions with an owner for each, not a raw dump of every account. Remember that SID 500 is a well-known target for attackers because renaming the Administrator account does not change its identifier; disabling it and using a separate named administrator is a common recommendation. These findings feed into [[Password-Policies]] and [[Account-Lockout-Policies]] at the policy level and [[Configuration-Drift]] monitoring over time.

## Cleanup Procedure

Remove the practice account and all generated files, then restore the snapshot:

```powershell
Remove-LocalUser -Name 'auditdummy'
Get-LocalUser -Name 'auditdummy' -ErrorAction SilentlyContinue
Remove-Item "$env:USERPROFILE\Documents\account-inventory.txt" -ErrorAction SilentlyContinue
```

The second command is a verification check: it should return nothing, confirming the account is gone. Then shut down the VM and restore the `pre-account-audit` snapshot to remove any residual state. Do not leave a dummy account with a known password in the VM, even on an isolated network.

## Questions

1. Why is checking the built-in accounts by SID more reliable than checking by name?
2. What does `PasswordNeverExpires` imply about credential risk?
3. Why is membership in Remote Desktop Users significant?
4. What is a limitation of `LastLogon` on domain-joined systems?
5. Describe the proper response to an unexplained dormant administrative account.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [Microsoft Learn: Get-LocalUser](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localuser) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: Local Accounts](https://learn.microsoft.com/en-us/windows/security/identity-access-control/local-accounts) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: net user](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/net-user) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: Well-known security identifiers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers) — Microsoft. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
