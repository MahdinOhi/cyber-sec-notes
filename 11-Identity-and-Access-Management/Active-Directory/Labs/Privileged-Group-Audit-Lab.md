---
title: Privileged Group Audit Lab
module: Identity and Access Management
category: Active Directory - Labs
difficulty: Advanced
tags:
  - active-directory
  - audit
  - privileged-access
  - lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft AD cmdlets
  - BloodHound CE
---

# Privileged Group Audit Lab

> [!info]+ Key idea
>
> Inventory direct and nested membership of privileged groups, find hidden paths through ACLs and delegation, and review protected accounts in an isolated domain.

## Lab Title

Privileged Group Audit Lab: enumerate privileged group membership, inspect nested groups and ACLs, use BloodHound Community Edition in the lab, and produce an audit report of synthetic privileged identities.

## Objective

By the end of this lab you can list direct and recursive members of privileged groups, identify nested group membership, find accounts marked with `adminCount`, inspect delegated rights on an OU, use BloodHound Community Edition to reveal attack paths, and write an audit report that distinguishes legitimate membership from hidden privilege.

## Difficulty

Advanced. You should understand `Active-Directory/44-Domain-Administrator-Security.md`, `Active-Directory/49-AdminSDHolder-and-Security-Descriptors.md`, and `Active-Directory/50-ACLs-and-DCSync-Rights.md`.

## Estimated Duration

Four hours.

## Prerequisites

- An isolated Windows domain with synthetic privileged accounts and groups.
- A management machine with the Active Directory PowerShell module.
- BloodHound Community Edition installed locally, obtained from the official project, with its license understood.
- Permission to collect directory data in the lab only.
- A text editor for the audit report.

## Environment

All accounts are synthetic. The lab includes a dedicated Domain Administrators membership of two synthetic accounts, a nested group inside a privileged group, and a delegated help desk group on a lab OU.

```mermaid
flowchart TD
    A["Synthetic admin account"] --> B["Domain Administrators"]
    C["Nested group"] --> B
    D["Synthetic user"] --> C
    E["Help desk group"] --> F["Delegated rights on lab OU"]
    F --> G["Hidden path to privilege"]
```

The diagram shows two kinds of privilege: direct or nested group membership, and delegated rights. Explain to a learner that an ACL-based right can be as powerful as membership even when the account does not appear in the group.

## Required Tools

- PowerShell with `ActiveDirectory` and `GroupPolicy` modules.
- BloodHound Community Edition and its official collector.
- `dsacls` or PowerShell ACL commands.
- Event Viewer for directory change events.
- A spreadsheet or text editor for the audit report.

## Setup Instructions

Create a synthetic nested group and add it to a privileged group in the lab. Use only synthetic identities.

```powershell
New-ADGroup -Name 'LAB Nested Admins' -GroupScope Global -GroupCategory Security `
  -Path 'OU=LAB People,DC=lab,DC=local'
Add-ADGroupMember -Identity 'LAB Nested Admins' -Members 'labuser2'
Add-ADGroupMember -Identity 'Domain Admins' -Members 'LAB Nested Admins'
```

Purpose: create a nested membership path in the lab. Prerequisites: rights to modify Domain Administrators. Expected output: no output on success. Error handling: an access denied error means insufficient rights. Limitation: this deliberately creates a lab-only finding; remove it during cleanup. Never modify a production privileged group.

Confirm the target domain before modifying groups.

```powershell
Get-ADDomain | Select-Object DNSRoot
```

Expected output: the lab suffix. Stop if a different domain appears.

## Test Identities

| Identity | Role |
|---|---|
| `LAB\labadmin` | Direct synthetic member of Domain Administrators |
| `LAB\labuser2` | Indirect member through `LAB Nested Admins` |
| `LAB\labhelpdesk` | Delegated password reset group on a lab OU |
| `LAB\labsvc1` | Synthetic service account for ACL review |

## Step-by-Step Procedure

1. Confirm the lab domain.
2. List direct members of Domain Administrators and other privileged groups.
3. List recursive members and identify accounts reached through nesting.
4. Find accounts with `adminCount` set to 1 and compare with current membership.
5. Inspect the ACL of the lab OU and identify delegated rights.
6. Inspect the ACL of the domain root for replication rights.
7. Run the BloodHound collector against the lab domain and ingest the data into a local BloodHound instance.
8. Review attack paths that reach Domain Administrators or domain controllers.
9. Write an audit report with findings, evidence, and recommended actions.

## Commands and Code

### Direct and Recursive Membership

```powershell
Get-ADGroupMember -Identity 'Domain Admins' |
  Select-Object Name, objectClass
Get-ADGroupMember -Identity 'Domain Admins' -Recursive |
  Select-Object Name, objectClass
```

Purpose: compare direct and effective membership. Expected output: the recursive list includes `labuser2` through nesting while the direct list does not. Error handling: a referral error means a group is from another domain; keep the lab single domain. Limitation: recursive queries may not expand every cross-domain case.

### AdminCount Accounts

```powershell
Get-ADUser -Filter {adminCount -eq 1} -Properties adminCount, MemberOf |
  Select-Object Name, SamAccountName, adminCount
```

Purpose: find accounts marked as protected. Expected output: a table of synthetic accounts. Limitation: the marker is not cleared automatically, so an account may be marked even after removal from a protected group. Verify current membership as well.

### OU Delegation Review

```powershell
$dn = 'OU=LAB People,DC=lab,DC=local'
(Get-Acl "AD:$dn").Access |
  Where-Object { $_.IdentityReference -like 'LAB*' } |
  Select-Object IdentityReference, ActiveDirectoryRights, InheritanceType
```

Purpose: list delegated rights on the lab OU. Expected output: a table of trustees and rights. Look for `GenericAll`, `WriteDacl`, or `ResetPassword`. Limitation: inherited rights from parent containers also apply; check the parent.

### Domain Root Replication Rights

```powershell
$root = (Get-ADDomain).DistinguishedName
(Get-Acl "AD:$root").Access |
  Where-Object { $_.ObjectType -match '1131f6aa|1131f6ad' } |
  Select-Object IdentityReference, ActiveDirectoryRights
```

Purpose: look for replication-related rights on the domain root. Expected output: legitimate domain controller groups and any unexpected principal. Confirm the exact GUID values in Microsoft documentation for your version before treating a result as replication rights.

### BloodHound Collection

Use the official BloodHound Community Edition collector from your local installation. Run it with a synthetic domain user account and point it only at the lab domain controller.

```text
bloodhound-ce-collector -d lab.local -u labuser1 -p <lab-password> -dc lab-dc01.lab.local
```

Purpose: collect lab directory relationships for graph analysis. Prerequisites: BloodHound Community Edition installed locally and a synthetic account. Replace the placeholder with a lab-only password entered at runtime, never stored in a note. Expected output: compressed collection files. Error handling: a name resolution error means the lab domain controller is not reachable. Security note: keep collection files in the lab; they reveal attack paths and account names. Do not run the collector against any environment you do not own.

## Expected Results

The audit report lists two synthetic direct administrators, one account reached through nesting, and any accounts marked with `adminCount`. It records the delegated rights on the lab OU and confirms that replication rights on the domain root are limited to expected principals. BloodHound shows the nested path to privileged groups. Each finding includes evidence such as a command output summary or an event ID.

Expected output format: a findings table with columns for finding, evidence, risk, and recommendation. Use synthetic names only.

## Technical Explanation

Group membership is only one source of privilege. Nested groups create indirect membership that a direct member list misses. Access control entries can grant powerful rights without group membership. Protected groups receive special ACL treatment through AdminSDHolder, and the `adminCount` marker helps locate accounts that were once protected. BloodHound maps these relationships as a graph, which makes unexpected paths visible. An audit must consider all three sources: membership, nesting, and ACLs.

### Extended Background on Effective Privilege

Effective privilege is the set of actions an account can actually perform after all memberships, nesting, and access control entries are considered. It can be larger than the set of actions suggested by group membership. A user who can write the member attribute of a privileged group can add themselves to that group, so the effective privilege includes the group's power.

Nested membership is the second source of hidden privilege. A user may be several levels below a privileged group in the membership tree. Recursive queries reveal the path. A direct member list is therefore only a starting point for an audit.

Protected accounts receive an ACL template through AdminSDHolder. The adminCount marker helps locate accounts that have been protected, but it can be stale. Always verify current group membership before treating the marker as evidence of present protection.

### Extended Audit Practice

Expand the audit to four passes and record each finding with evidence. Pass one covers group membership including nesting. Pass two covers delegated rights on OUs. Pass three covers Kerberos delegation attributes. Pass four covers replication rights on the domain root.

```powershell
Get-ADGroupMember -Identity 'Domain Admins' -Recursive | Select-Object Name
Get-ADUser -Filter {adminCount -eq 1} | Select-Object Name
Get-ADComputer -Filter {msDS-AllowedToActOnBehalfOfOtherIdentity -ne $null} | Select-Object Name
```

Purpose: gather three different classes of privilege evidence. Prerequisites: domain read rights. Expected output: a recursive member list, a marker list, and a delegation list. Error handling: if the last query returns nothing, that is a valid baseline result, not a failure.

### Interpreting Relationship Maps

A relationship map shows paths, not just objects. When reviewing one in the lab, ask what rights the path depends on and who can modify them. A path that depends on a single write right is easier to break than one based on group membership spread across domains. Record the break point for each path you find.

### Common Audit Mistakes

Reviewing only direct membership is the most common mistake. Ignoring ACLs misses capability-based privilege. Treating adminCount as authoritative produces stale findings. Running collection tools outside the authorized lab is a safety violation. Forgetting to remove a deliberately created nested membership leaves the lab dirty for the next exercise.

### Cleanup and Reporting

Remove the nested group and membership you created. Compare the privileged group membership with the baseline from the setup lab. Delete BloodHound collection files and the local database after recording the findings. The final report should contain only synthetic names and observed evidence.

### Extension Idea

Add a second nested group and predict the recursive membership result before querying. Then remove the outer membership and predict the new result. This builds confidence in interpreting indirect privilege.

### Three Sources of Privilege

Privilege comes from direct group membership, nested group membership, and access control entries. A complete audit checks all three. A user who is not listed as a direct member of Domain Administrators may still reach it through a nested group. A user who is not a member at all may hold a right to change the group's membership. Both cases are invisible to a simple member list.

### Mapping Capability

For each access control entry you find, translate it into an action. A right to write the member attribute of a privileged group is equivalent to joining that group. A right to write the delegation attribute on a computer object can become impersonation. A right to replicate the directory can expose all secrets. Capability thinking turns a long ACL list into a short list of meaningful risks.

### The Role of the Marker

The adminCount attribute is set when an account becomes protected. It is useful for locating candidates but is not cleared automatically. An account removed from a privileged group may still carry the marker. Use it to focus an audit, then verify current membership before reporting a finding.

### Interpreting Graph Output

A relationship map shows paths between objects. Ask two questions of each path. What permission makes the path possible? Who can change that permission? The first tells you the current risk; the second tells you where to place a control. In the lab, write down the break point for each path you discover.

###保密 and Handling

Keep all collection files in the lab. Even synthetic identity graphs reveal structure, and the habit of careful handling transfers directly to authorized real assessments. Use only the official collector from the project and understand its license. Remove the deliberately created nested membership during cleanup so the lab returns to its baseline.

## Verification

Verify the nested finding with a second method.

```powershell
Get-ADGroup -Identity 'LAB Nested Admins' -Properties MemberOf |
  Select-Object -ExpandProperty MemberOf
```

Expected output: the distinguished name of Domain Administrators among the groups. If it is absent, the nested path is not present.

Verify that no unexpected account holds replication rights by comparing with the baseline inventory from the setup lab. Any new principal should correspond to an approved lab change.

## Troubleshooting

- Recursive membership returns nothing: confirm the nested group exists and that the user is a member.
- ACL query returns no LAB entries: check the distinguished name and whether rights are inherited from a parent.
- BloodHound collection fails: verify the collector version matches your BloodHound instance and the lab domain controller is reachable.
- Too many `adminCount` accounts: compare with current group membership, because the marker can be stale.
- An unexpected replication ACE appears: treat it as a finding and check event 5136 for who added it.

## Security Considerations

Use only synthetic identities and keep all findings inside the lab. BloodHound data is sensitive even when accounts are synthetic because it reveals structure. Check the BloodHound Community Edition license before use and obtain the collector only from the official project. Do not modify real privileged groups. When you deliberately create a nested privileged membership, document it as a lab artifact and remove it during cleanup. Directory change auditing helps prove what you changed.

## Cleanup

Remove the nested group membership and the lab group.

```powershell
Remove-ADGroupMember -Identity 'Domain Admins' -Members 'LAB Nested Admins' -Confirm:$false
Remove-ADGroup -Identity 'LAB Nested Admins' -Confirm:$false
```

Purpose: restore the lab privileged group to its baseline. Prerequisites: rights to modify Domain Administrators. Expected output: no output on success. Limitation: confirm you are in the lab domain first. Delete BloodHound collection files and the local database after recording the report.

## Review Questions

1. Why does a direct member list miss nested membership?
2. How can an ACL grant privilege without group membership?
3. What does `adminCount` indicate and what does it not prove?
4. Why is BloodHound output sensitive even in a lab?
5. What evidence would you include for a nested membership finding?

### Final Baseline

Save a final privileged-group baseline after cleanup and compare it with the one from the setup lab. The two should match. Any difference means a lab artifact was left behind and must be removed before the environment is reused.

## References

- [Microsoft: Get-ADGroupMember](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adgroupmember) — Microsoft. Accessed 2026-11-27.
- [Microsoft: AdminSDHolder](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Audit Directory Service Changes](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-directory-service-changes) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Active Directory group scopes](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-group-scopes) — Microsoft. Accessed 2026-11-27.
- [BloodHound Community Edition](https://bloodhound.specterops.io/) — SpecterOps. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.

### Building the Habit of Review

A good privileged access review is repeatable. Run the same queries in the same order every time and store the output as a dated baseline. Compare successive baselines to find changes rather than rereading the entire directory each time. In the lab, take two baselines separated by a deliberate change and confirm the comparison highlights exactly that change.

Include service accounts and computer objects in the review, not only people. A service account with replication rights or a computer object with delegation rights is as powerful as a privileged user. Record the owner of each such object and the reason it holds the right.

Close each review with an action list. Every finding should have an owner, a decision, and a due date. Even in a synthetic lab, writing actions builds the habit that makes real reviews effective. Remove the deliberately created nested membership before the final baseline so the lab is clean for the next exercise.
