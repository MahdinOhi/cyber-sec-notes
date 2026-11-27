---
title: User and Group Lab
module: Identity and Access Management
category: Active Directory - Labs
difficulty: Beginner
tags:
  - active-directory
  - lab
  - users-groups
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft AD cmdlets
---

# User and Group Lab

> [!info]+ Key idea
>
> Create synthetic users and groups in an organizational unit, assign group-based permissions, and verify the effective result. This lab builds the identity inventory that later labs depend on.

## Lab Title

User and Group Lab: build a small OU structure with synthetic users, security groups, and nested membership, then verify effective access in an isolated domain.

## Objective

By the end of this lab you can create an organizational unit, create synthetic user accounts, create security and distribution groups, add users and groups as members, verify recursive membership, and explain why group-based access is easier to audit than direct user permissions.

## Difficulty

Beginner. You should have completed the isolated domain setup lab and be comfortable running PowerShell in the lab.

## Estimated Duration

Two to three hours.

## Prerequisites

- An isolated domain built as described in `Active-Directory/Labs/Isolated-Domain-Setup-Lab.md`.
- A synthetic account with rights to create users and groups in a test OU.
- The Active Directory PowerShell module available on a management machine in the lab.
- A written list of the synthetic identities you will create.

## Environment

Use a dedicated OU named `LAB People` so that every object you create is contained and easy to remove. Place a child OU named `LAB Groups` inside it. Do not create objects at the domain root during a learning exercise.

```mermaid
flowchart TD
    D["Lab domain root"] --> P["OU: LAB People"]
    P --> U["Synthetic user accounts"]
    P --> G["OU: LAB Groups"]
    G --> S["Security groups"]
    G --> N["Nested groups"]
    S --> R["Permissions on lab resources"]
```

The diagram shows the OU structure. Explain to a learner that OUs provide both organization and a scope for policy and delegation. Keep the structure shallow so it is easy to understand.

## Required Tools

- Windows PowerShell with the `ActiveDirectory` module.
- Active Directory Users and Computers for graphical verification.
- A lab file share or folder for testing group-based access.
- A text editor for recording the identity inventory.

## Setup Instructions

Confirm you are connected to the lab domain and not a production directory.

```powershell
Get-ADDomain | Select-Object DNSRoot, DistinguishedName
```

Purpose: confirm the target domain. Expected output: the lab domain name. If the name is not your lab suffix, stop immediately. This check is a safety boundary.

Create the OU structure.

```powershell
New-ADOrganizationalUnit -Name 'LAB People' -Path (Get-ADDomain).DistinguishedName
New-ADOrganizationalUnit -Name 'LAB Groups' -Path 'OU=LAB People,DC=lab,DC=local'
```

Purpose: create parent and child OUs in the lab. Prerequisites: rights to create organizational units. Expected output: no output on success. Error handling: an object already exists error means you have run this before; adapt names. Limitation: replace the distinguished name with the one from your lab.

## Test Identities

Create four synthetic users with obvious lab names and no connection to real people.

| Account | Purpose |
|---|---|
| `labuser1` | Member of the application group |
| `labuser2` | Member of the pilot group |
| `labmgr1` | Manager account for nested membership test |
| `labguest1` | No group membership, used as a negative control |

Create two security groups.

| Group | Purpose |
|---|---|
| `LAB App Users` | Grants read access to a lab folder |
| `LAB Pilots` | Nested inside the application group |

## Step-by-Step Procedure

1. Confirm the target domain with `Get-ADDomain`.
2. Create the OU structure.
3. Create the four synthetic users disabled by default, then enable only those you need.
4. Create the two security groups.
5. Add `labuser1` directly to `LAB App Users`.
6. Add `labuser2` to `LAB Pilots`, then add `LAB Pilots` to `LAB App Users`.
7. Verify recursive membership and confirm `labuser2` appears through nesting.
8. Create a lab folder and grant `LAB App Users` read access.
9. Log on as `labuser1` and `labuser2` and confirm access.
10. Log on as `labguest1` and confirm no access.
11. Record the inventory as a baseline for later labs.

## Commands and Code

Create users with a secure password prompt. Never hardcode a password in a script or note.

```powershell
$params = @{
  Name = 'labuser1'
  SamAccountName = 'labuser1'
  UserPrincipalName = 'labuser1@lab.local'
  Path = 'OU=LAB People,DC=lab,DC=local'
  AccountPassword = (Read-Host -AsSecureString 'Lab password')
  Enabled = $true
}
New-ADUser @params
```

Purpose: create one synthetic user in the lab OU. Prerequisites: rights to create users. The splatting variable collects parameters; `Read-Host -AsSecureString` avoids storing a plaintext password. Expected output: no output on success. Error handling: a password policy error means the chosen value does not meet lab policy; choose a synthetic value that does. Limitation: repeat for the other users with different names. Never reuse a real password.

Create the groups.

```powershell
New-ADGroup -Name 'LAB App Users' -GroupScope Global -GroupCategory Security `
  -Path 'OU=LAB People,DC=lab,DC=local'
New-ADGroup -Name 'LAB Pilots' -GroupScope Global -GroupCategory Security `
  -Path 'OU=LAB People,DC=lab,DC=local'
```

Purpose: create two security groups. Prerequisites: rights to create groups. Expected output: no output on success. Use `Global` scope for user membership in a single domain. Limitation: group scope design is a larger topic; keep it simple in the lab.

Add members and verify nesting.

```powershell
Add-ADGroupMember -Identity 'LAB App Users' -Members 'labuser1'
Add-ADGroupMember -Identity 'LAB Pilots' -Members 'labuser2'
Add-ADGroupMember -Identity 'LAB App Users' -Members 'LAB Pilots'
Get-ADGroupMember -Identity 'LAB App Users' -Recursive |
  Select-Object Name, objectClass
```

Purpose: build direct and nested membership, then list effective members. Expected output: `labuser1`, `LAB Pilots`, and `labuser2` in the recursive list. Error handling: an object not found error means a name is misspelled. Limitation: recursive queries show users through nested groups but may not show every transitive case across domains; keep the lab single-domain.

Grant folder access to the group.

```powershell
$folder = 'C:\LABShare'
New-Item -Path $folder -ItemType Directory -Force
$acl = Get-Acl $folder
$rule = New-Object System.Security.AccessControl.FileSystemAccessRule('LAB\LAB App Users','ReadAndExecute','ContainerInherit,ObjectInherit','None','Allow')
$acl.AddAccessRule($rule)
Set-Acl $folder $acl
```

Purpose: create a lab folder and grant read access to the security group. Prerequisites: local rights on the lab member server. Expected output: no output on success. Error handling: a principal error means the group name is wrong. Limitation: this grants access on one machine only; a production design would use a share and Group Policy.

## Expected Results

`labuser1` and `labuser2` can read the lab folder. `labguest1` cannot. Recursive membership shows that `labuser2` reaches `LAB App Users` through `LAB Pilots`. The inventory lists four users and two groups, all inside the lab OU.

Expected output format: a membership table and a folder access test result. If a negative control unexpectedly gains access, check for inherited permissions on the folder.

## Technical Explanation

Groups simplify administration. Instead of granting access to each user, you grant access to a group and then change membership when people join or leave. Security groups can grant permissions; distribution groups are for email and do not grant access. Nesting a group inside another group creates indirect membership. Recursive queries reveal that indirect membership, which is important because a user may have access without appearing as a direct member.

Organizational units help organize objects and provide a boundary for delegation and policy. Keeping lab objects in a dedicated OU makes cleanup safe.

### Extended Background on Directory Identities

An Active Directory user object is more than a name. It carries attributes that describe identity, authentication behavior, group membership, and lifecycle state. The SamAccountName is the older logon name. The UserPrincipalName is the modern logon name that resembles an email address. The SID is the immutable security identifier that the operating system uses for access checks. Renaming a user changes names but not the SID, which is why permissions survive a rename.

A group is also an object with a SID. Membership is stored on the group object, which means adding a user to a group changes the group rather than the user. This is why recursive membership queries start from the group and walk downward through nested groups. Understanding where membership is stored makes the query results predictable.

Group scope matters. A global group typically contains users from one domain and can be a member of other groups. A domain local group is used to grant permissions within one domain. A universal group can contain accounts from multiple domains. Keep the lab single-domain so these distinctions remain simple, then revisit them in a multi-domain lab later.

### Extended Verification Practice

Verify each identity from two angles. Use the directory module to confirm attributes and membership, then use an actual logon or resource access to confirm the effective result.

```powershell
Get-ADUser -Identity labuser1 -Properties MemberOf, LastLogonDate |
  Select-Object Name, SamAccountName, LastLogonDate
Get-ADGroupMember -Identity 'LAB App Users' -Recursive |
  Select-Object Name, objectClass
```

Purpose: confirm attributes and effective membership. Prerequisites: domain read rights. Expected output: a user record and a recursive member list containing the nested user. Error handling: if the nested member is absent, confirm both Add-ADGroupMember commands succeeded.

### Common Configuration Mistakes

Creating a distribution group when a security group was intended is common. Distribution groups cannot grant resource permissions. Granting permissions directly to a user instead of a group makes access reviews difficult. Placing objects at the domain root instead of an OU makes cleanup risky. Hardcoding a password in a script violates the rule against stored secrets. Each of these mistakes is easy to avoid with a checklist.

### Cleanup Safety

Deletion commands are the most dangerous part of this lab. Confirm the target domain immediately before running them. Remove groups before users if the groups contain those users, and remove OUs last. Verify the baseline inventory from the setup lab after cleanup to confirm only the original synthetic accounts remain.

### Extension Idea

Add a third group that nests inside the application group and contains one more synthetic user. Predict the recursive membership result before running the query. Then remove one membership and predict the change. This reinforces that membership is stored on groups and that nesting changes effective access without changing the user object.

### Attributes That Matter

A user object carries many attributes, and a few are especially relevant to security. The objectSID is the immutable identifier used in access tokens. The SamAccountName is the legacy logon name. The UserPrincipalName is the modern logon name. The memberOf attribute lists groups, but it is a computed view of membership stored on the group objects. The userAccountControl attribute is a bit field that controls state such as enabled, disabled, and pre-authentication settings.

The lastLogon attribute is not replicated in the same way as lastLogonTimestamp. A value from one domain controller may not reflect a logon processed by another. In a single domain controller lab this distinction is invisible, but it matters in production. Record the concept now so it does not surprise you later.

### Group Scope and Nesting

Global groups typically hold users from one domain and can be members of other groups. Domain local groups grant permissions inside one domain. Universal groups can contain accounts from multiple domains. Keeping the lab single domain removes cross-domain complexity, so use global security groups for membership and focus on the nesting behavior.

Nesting is powerful because it changes effective membership without editing the user. An administrator adds one group to another and every member of the inner group gains the outer group's rights. This is useful for role design and dangerous for audits. Recursive queries exist to reveal the resulting tree. Always use them when reviewing privilege.

### Why the Negative Control Matters

A negative control is an account intended to have no access. In this lab labguest1 should not be able to read the protected folder. If the negative control succeeds, the test is invalid because something else is granting access, such as an inherited permission or a broad default group. Including a negative control turns a simple check into a real experiment.

### Planning for Cleanup

Every object created in this lab is synthetic and must be removed at the end. Group-based permission grants created on the file system must be removed too. Keeping a list of everything created makes cleanup safe. Confirm the target domain immediately before any delete command, because a wrong directory would delete real identities.

## Verification

Confirm access with a controlled test on the lab member server.

```powershell
Get-Acl 'C:\LABShare' | Select-Object -ExpandProperty Access |
  Select-Object IdentityReference, FileSystemRights, AccessControlType
```

Expected output: an entry for `LAB\LAB App Users` with `ReadAndExecute`. Confirm no entry grants access to `labguest1` directly.

Confirm the group scope and category.

```powershell
Get-ADGroup -Identity 'LAB Pilots' | Select-Object Name, GroupScope, GroupCategory
```

Expected output: `Global` and `Security`. If `Distribution` appears, the group cannot grant resource access.

## Troubleshooting

- `New-ADUser` fails with a password policy error: choose a longer synthetic value that meets the lab policy.
- A user cannot access the folder: confirm group membership with `Get-ADGroupMember -Recursive` and confirm the user logged on after membership changed.
- The negative control has access: check inherited permissions on the parent folder.
- A group appears as Distribution: recreate it with `GroupCategory Security`.
- A distinguished name is rejected: copy it from `Get-ADOrganizationalUnit` output instead of typing it.

## Security Considerations

Use synthetic identities only. Do not grant these accounts access to anything outside the lab. Do not copy real user lists into the lab. Treat the identity inventory as sensitive because it reveals group relationships, even though the accounts are synthetic. Never hardcode passwords in scripts; always prompt or use a secure lab secret store. Verify you are targeting the lab domain before every batch command.

## Cleanup

Remove the groups, then the users, then the OUs. Remove the lab folder and its permissions.

```powershell
Remove-ADGroup -Identity 'LAB App Users' -Confirm:$false
Remove-ADGroup -Identity 'LAB Pilots' -Confirm:$false
Remove-ADGroupMember -Identity 'Domain Users' -Members 'labuser1' -ErrorAction SilentlyContinue
Remove-ADUser -Identity 'labuser1' -Confirm:$false
```

Purpose: remove lab groups and one user. Prerequisites: rights to delete objects. Expected output: no output on success. Limitation: repeat for all synthetic users. Confirm you are in the lab domain before running delete commands. This is the most dangerous part of the lab; a wrong domain would delete real identities.

## Review Questions

1. Why grant permissions to a group instead of a user?
2. What is the difference between a security group and a distribution group?
3. What does `Get-ADGroupMember -Recursive` reveal that a direct membership query does not?
4. Why do you verify the target domain before batch commands?
5. Why should passwords never be hardcoded in a lab script?

## References

- [Microsoft: New-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-aduser) — Microsoft. Accessed 2026-11-27.
- [Microsoft: New-ADGroup](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adgroup) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Add-ADGroupMember](https://learn.microsoft.com/en-us/powershell/module/activedirectory/add-adgroupmember) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Active Directory group scopes](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-group-scopes) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Get-Acl](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.

### Review Questions Deepened

When reviewing the identity inventory, ask not only which accounts exist but why each exists. A synthetic service account should have a documented purpose and an owner. A group with broad membership should have a clear scope. An account that is disabled but still present should be removed or retained for a defined retention period. These questions turn a technical inventory into governance evidence.

Consider what happens when a person leaves. In a lab, remove the synthetic user from groups first, disable the account, and then delete it after a defined interval. This mirrors the joiner mover leaver pattern used in real identity management. Practising the order in a lab makes the production process familiar.

Finally, compare the identity inventory with the baseline from the setup lab. Any difference should be explained by a deliberate change recorded in the lab journal. An unexplained object is a finding, even in a synthetic environment, because it indicates a step that was not controlled.
