---
title: AdminSDHolder and Security Descriptors
module: Identity and Access Management
category: Active Directory - Security
difficulty: Advanced
tags:
  - active-directory
  - access-control
  - privileged-access
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-ADTS
  - Microsoft AdminSDHolder
---

# AdminSDHolder and Security Descriptors

> [!info]+ Key idea
>
> AdminSDHolder is a template object whose access control list is copied onto protected accounts and groups by a background process. This restores a secure ACL after delegated changes, which protects privileged objects but can also revert legitimate administrative edits.

## Introduction

Active Directory objects carry security descriptors that decide who can read and modify them. Privileged accounts and groups need especially strong protection. Windows provides that protection through a mechanism named AdminSDHolder and a process called security descriptor propagator, abbreviated SDProp.

This note explains the structure of a security descriptor, how AdminSDHolder works, which objects are protected, and what happens when the protection interacts with delegation or an attack. It builds on [[50-ACLs-and-DCSync-Rights]] and relates to [[44-Domain-Administrator-Security]].

> [!important]+ Protection is automatic
>
> An administrator who changes the ACL of a protected account may find the change reverted at the next SDProp cycle. This is expected behavior, not a replication error.

## Security Descriptors

Every directory object has a `nTSecurityDescriptor` attribute containing a security descriptor. A security descriptor has several parts.

- Owner: the account that owns the object. The owner can often change the ACL even without explicit rights.
- Primary group: a group used mainly for POSIX compatibility.
- Discretionary access control list, abbreviated DACL: the list of access control entries that grant or deny rights.
- System access control list, abbreviated SACL: the list of entries that define auditing for the object.

An access control entry, abbreviated ACE, contains a trustee such as a user or group, an access mask that describes the rights, and flags that control inheritance.

Security descriptors matter because they are the actual authorization mechanism. Group membership is only one input. An account with a powerful ACE can act without being a member of a privileged group.

## Protected Groups and Accounts

AdminSDHolder protects a defined set of built-in groups and their members. The exact list has changed over Windows versions, so verify it in your lab. Common examples include the following.

- Administrators
- Domain Administrators
- Enterprise Administrators
- Schema Administrators
- Domain Controllers group
- Read-Only Domain Controllers group
- Account Operators
- Server Operators
- Print Operators
- Backup Operators
- Cert Publishers
- Replicator

Accounts that are direct members of these groups become protected. In some configurations, accounts in nested groups are also covered. The protection applies to the user object, which is why a delegated administrator may be unable to modify a privileged user's ACL.

> [!note]+ Verify the list in your domain
>
> The set of protected principals differs between forest functional levels and service pack levels. Do not rely on a memorized list for an audit. Inspect the AdminSDHolder ACL and test with synthetic accounts in the lab.

## How SDProp Works

SDProp runs on the domain controller that holds the Primary Domain Controller emulator flexible single master operations role, abbreviated PDCe FSMO. At a scheduled interval, it reads the ACL of the AdminSDHolder object and applies it to protected accounts and groups.

The interval was one hour in older domains. Newer domains support a shorter interval through a registry setting. A related behavior called AdminCount marks protected accounts with the `adminCount` attribute set to 1.

```mermaid
flowchart TD
    A["AdminSDHolder object in System container"] --> B["SDProp reads its ACL"]
    B --> C["Find protected accounts and groups"]
    C --> D["Copy AdminSDHolder ACL to each object"]
    D --> E["Delegated changes are overwritten"]
    E --> F["adminCount set to 1"]
```

The diagram shows the flow. The template lives in the `System` container of the domain. SDProp copies its ACL to every protected object. Explain to a learner that this is why a change to a protected account's ACL appears to disappear.

## AdminCount

When an account becomes protected, the `adminCount` attribute is set to 1. This is a marker, not the protection itself. It is useful for auditing because it identifies accounts that have been protected at some point.

```powershell
Get-ADUser -Filter {adminCount -eq 1} -Properties adminCount, MemberOf |
  Select-Object Name, SamAccountName, adminCount
```

Purpose: list synthetic accounts marked with `adminCount` in the lab. Prerequisites: domain read rights. Expected output: a table of accounts. Common finding: an account that was once privileged but is no longer a member of a protected group still has `adminCount` set to 1. The marker is not automatically cleared. Limitation: `adminCount` is not authoritative for current protection; check group membership as well.

## Why the Design Exists

Without SDProp, a delegated administrator could grant themselves rights over a domain administrator account. For example, they could add themselves to the ACL with `Reset Password` or `GenericAll`. SDProp periodically resets the ACL to a known secure template, closing that path.

This design reflects a threat model where administrative delegation is common and mistakes or malicious changes must be corrected automatically. It is a defense-in-depth control rather than a primary access control.

## Security Implications

### The Positive Effect

SDProp prevents slow privilege escalation through ACL changes. It also pushes a consistent security configuration to all protected objects. Auditors can compare protected object ACLs against the template.

### The Negative Effect

Legitimate changes can be lost. If an administrator adds a help desk group to a protected account's ACL to allow password resets, SDProp removes it. This leads to confusion and sometimes to workarounds that weaken security.

### The Attack Angle

An attacker with rights to modify the AdminSDHolder ACL can change the template. Because SDProp copies that template to all protected objects, the attacker gains a persistent path to control privileged accounts. This is a significant persistence technique.

If an attacker adds a group to AdminSDHolder with `GenericAll` or `ResetPassword`, the right is propagated to every protected account. Even if the attacker's direct group membership is removed, the ACL-based access survives.

> [!warning]+ Protect AdminSDHolder itself
>
> Treat changes to the AdminSDHolder ACL as a critical security event. Monitor event 5136 on the `CN=AdminSDHolder,CN=System` object and investigate any modification immediately.

## Practical Lab Commands

### Viewing the AdminSDHolder ACL

```powershell
(Get-Acl 'AD:CN=AdminSDHolder,CN=System,DC=lab,DC=local').Access |
  Select-Object IdentityReference, ActiveDirectoryRights, InheritanceType
```

Purpose: display entries in the AdminSDHolder ACL in the lab. Prerequisites: domain read rights and the Active Directory module. Expected output: a table of trustees and rights. Look for entries that grant broad rights to unexpected groups. Common error: an incorrect distinguished name. Limitation: this shows the current ACL; compare it with a known baseline from the lab build.

### Checking a Protected Object's ACL

```powershell
(Get-Acl 'AD:CN=Tier0Admin01,OU=Admins,DC=lab,DC=local').Access |
  Select-Object IdentityReference, ActiveDirectoryRights
```

Purpose: compare a synthetic protected account's ACL with the template. Prerequisites: read rights. Expected output: a table of entries. After SDProp runs, the entries should match the template plus any object-specific differences that SDProp preserves. Use this to demonstrate propagation in the lab.

### Observing SDProp Timing

There is no simple supported cmdlet to force SDProp. In a lab, wait for the interval or use documented administrative procedures appropriate to your lab version. Record the time before and after an ACL change and note when the change is reverted. Do not experiment with registry changes that shorten the interval in a production domain.

## Detection Sources

1. Directory service change events, especially event 5136, on the AdminSDHolder object.
2. Changes to the `adminCount` attribute on accounts.
3. Unexpected ACEs on protected accounts that do not match the template.
4. Group membership changes in groups that have rights on AdminSDHolder.
5. Logon or password reset events for privileged accounts that follow an ACL change.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=5136} -MaxEvents 50 |
  Where-Object { $_.Message -match 'AdminSDHolder' } |
  Select-Object TimeCreated, Id, Message
```

Purpose: find changes to the AdminSDHolder object in the lab Security log. Prerequisites: directory service auditing enabled. Expected output: event records with the object DN and changed attributes. If no events appear, enable `Audit Directory Service Changes`. Establish a baseline first so authorized changes are recognized.

## Incident Response

If AdminSDHolder tampering is suspected, take these steps.

1. Preserve directory change logs and a copy of the current AdminSDHolder ACL.
2. Compare the ACL with a trusted baseline.
3. Identify the account that made the change from event 5136.
4. Determine which protected objects received the malicious ACE during SDProp cycles.
5. Remove the malicious ACE from the template and from affected objects.
6. Rotate credentials for privileged accounts that may have been reset or accessed.
7. Investigate how the modifying account gained the right to change the template.

Because propagation repeats, cleanup must start with the template. Cleaning only the individual accounts will be undone.

## Relationship to Other Notes

ACL structure and DCSync rights are covered in [[50-ACLs-and-DCSync-Rights]]. Group membership protection is in [[44-Domain-Administrator-Security]]. Delegated rights that interact with protected objects are in [[48-Delegation-Models]]. Attack abuse of ACLs appears in [[61-RBCD-and-ACL-Abuse]].

## Safe Lab Exercise

Use an isolated domain with synthetic accounts. Create a synthetic privileged account and add it to a protected group. Confirm `adminCount` becomes 1 and compare its ACL with the AdminSDHolder ACL. Add a synthetic group with a harmless right to the protected account's ACL and observe that SDProp removes the change after the interval. Next, add the same group to the AdminSDHolder ACL and observe that the right is propagated to protected objects. This is a powerful demonstration, so perform it only in the lab and restore the template from a saved baseline afterward. Review event 5136 for each change. Record only synthetic names and observed behavior.

## Summary

Security descriptors control access to directory objects. AdminSDHolder is a template ACL in the `System` container, and SDProp copies it to protected groups and their members at a scheduled interval. The `adminCount` attribute marks accounts that have been protected. The design blocks slow ACL-based privilege escalation, but it also reverts legitimate edits and becomes dangerous if an attacker modifies the template. Protect and monitor AdminSDHolder as a tier 0 asset.

## Working with Protected Object ACLs

AdminSDHolder is best understood through an experiment. Change something on a protected account, wait for the propagation cycle, and observe the change disappear. Then change the template and observe propagation to every protected object.

### Step-by-Step Detail

1. Identify protected accounts by group membership and by the adminCount marker.

2. Read the ACL of AdminSDHolder in the System container and record the baseline.

3. Compare the ACL of a synthetic protected account with the template.

4. Make a harmless ACL change on the protected account and observe it reverted after propagation.

5. Change the template in the lab and observe the new entry propagated to protected objects.


### Practical Exercises in the Lab

#### Exercise 1

List lab accounts with adminCount set to one and verify which are still members of protected groups.

#### Exercise 2

Compare an AdminSDHolder ACL with a protected account ACL and explain any differences that propagation does not overwrite.

#### Exercise 3

Review event 5136 after a template change and identify the account that made the change.

### Common Mistakes and Misconceptions

- Treating adminCount as proof of current protection. It can be stale.

- Expecting a delegated ACL change on a protected account to persist. SDProp reverts it.

- Cleaning only protected accounts after template tampering. The template must be fixed first.

- Assuming the propagation interval is the same in every domain.

- Forgetting that a modified template is a domain-wide persistence technique.


### Case Study with Synthetic Accounts

An attacker with sufficient rights adds a synthetic group to the AdminSDHolder ACL. After the next propagation cycle, that group can reset passwords on every protected account. The defender notices repeated ACL changes that revert within an hour. Investigation points to the template. Cleanup restores the template from a baseline and then cleans the protected accounts. Order matters.

### Large-Scale and Advanced Considerations

Baseline the AdminSDHolder ACL and monitor it as a tier 0 object. Alert on event 5136 for changes to CN=AdminSDHolder,CN=System. Include protected group membership in access reviews. When delegating rights over privileged accounts, remember that SDProp will likely remove them; design around the mechanism instead of fighting it.

### Key Takeaways

AdminSDHolder is a template ACL copied to protected objects by SDProp. adminCount marks accounts that were protected. Template tampering is domain-wide persistence. Monitor the template, baseline it, and clean the template before the accounts.

## Worked Example: Observing Propagation

Record the baseline ACL of AdminSDHolder in the lab. Create a synthetic privileged account by adding a user to a protected group. Confirm the adminCount marker appears and compare the account ACL with the template. Add a harmless right to the protected account and wait for the propagation cycle. Confirm the right disappears. This shows that the template wins over direct edits.

Now add the same right to the AdminSDHolder template and observe that it propagates to protected objects. Restore the template from the saved baseline immediately afterward. This exercise demonstrates both the protective and dangerous sides of the mechanism. Perform it only in the isolated lab.

Review event 5136 for each change and identify the subject that made it. Build a detection that alerts on any change to CN=AdminSDHolder,CN=System. Test it by generating a lab change and confirming the alert. Test the negative case by making an unrelated directory change and confirming no alert.

## Detailed Understanding of Security Descriptors

A security descriptor contains an owner, a primary group, a discretionary access control list, and a system access control list. The DACL decides who can perform operations. The SACL decides what is audited. Access control entries can be inherited from parent objects, which is why a change on a parent can affect many children. AdminSDHolder works by replacing the DACL of protected objects with a copy of its own.

The owner is significant. An owner often has the implicit right to modify the DACL even without an explicit entry. An attacker who can change ownership can then grant themselves rights. AdminSDHolder reduces this risk for protected objects by enforcing a known ACL, but it does not protect against an attacker who can modify the template itself.

Propagation runs on the domain controller holding the PDC emulator role. The interval varies by domain version and configuration. After a template change, allow time for propagation before drawing conclusions. In a lab, record timestamps so the effect can be measured rather than assumed.

## Incident Case: Persistent Template Tampering

An attacker with administrative rights adds a group to AdminSDHolder with a broad right. After propagation, the group can reset passwords on every protected account. An administrator removes the group from a few accounts, but the right returns within the hour. The correct response is to restore the template first, then clean the protected accounts. Investigators identify the change from event 5136 and trace it to a compromised administrative account. The case shows why cleanup order matters and why the template is a tier 0 object.

## Consolidating Protected Object ACLs

To finish this topic, consolidate what has been covered into a reusable mental model for AdminSDHolder and security descriptors. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. A security descriptor contains an owner, a primary group, a DACL, and a SACL.

2. The DACL decides allowed operations; the SACL decides what is audited.

3. AdminSDHolder is a template whose DACL is copied to protected objects by SDProp.

4. The adminCount attribute marks accounts that have been protected but can be stale.

5. Changing the template changes the ACL of every protected object.

6. Cleanup after tampering must start with the template.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Read and baseline the AdminSDHolder ACL in the lab.

2. Confirm a protected account ACL matches the template after propagation.

3. Make a harmless ACL change and observe it reverted after the cycle.

4. Find event 5136 records for template changes and identify the subject.

5. Verify adminCount against current protected group membership.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Preserve the template and the directory change logs.

2. Compare the current template with the saved baseline and identify added entries.

3. Restore the template first and allow propagation.

4. Then clean the protected accounts and verify the entries are removed.

5. Rotate credentials for any account whose password may have been reset.


### The Transferable Lesson

Automatic correction is a double-edged control. It restores a secure state after delegated tampering, but it also propagates a malicious template to every protected object. Treat the template as a tier 0 asset and monitor it as carefully as the accounts it protects.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Baseline the Template

Setup. The AdminSDHolder ACL is recorded in the lab. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Add a protected account and compare its ACL with the template after propagation. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The copy operation becomes visible rather than assumed. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Reverted Change

Setup. A harmless ACL entry is added to a protected account. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Wait for propagation and confirm the entry is removed. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. SDProp enforces the template over direct edits. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Propagated Entry

Setup. A harmless entry is added to the template. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Observe it appear on protected objects, then restore the baseline immediately. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Template tampering is domain-wide, which is why it is a high-value attack. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Stale Marker

Setup. An account has adminCount set but is no longer privileged. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Compare the marker with current group membership and document the discrepancy. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The marker is historical evidence, not proof of current protection. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for protected object ACLs, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## References

- [MS-ADTS: Active Directory Technical Specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Microsoft: AdminSDHolder](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups) — Microsoft. Accessed 2026-11-27.
- [Microsoft: How SDProp works](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/adminSDHolder) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Security Descriptors](https://learn.microsoft.com/en-us/windows/win32/secauthn/security-descriptors) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Audit Directory Service Changes](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-directory-service-changes) — Microsoft. Accessed 2026-11-27.
- [Microsoft: dsacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dsacls) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Account Manipulation](https://attack.mitre.org/techniques/T1098/) — MITRE. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
