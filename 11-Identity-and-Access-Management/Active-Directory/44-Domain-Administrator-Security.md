---
title: Domain Administrator Security
module: Identity and Access Management
category: Active Directory - Security
difficulty: Intermediate
tags:
  - active-directory
  - privileged-access
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-ADTS
---

# Domain Administrator Security

> [!info]+ Key idea
>
> The Domain Administrators group holds the highest authority in a domain, so protecting it is a central security task. Reduce the number of members, keep those credentials off ordinary machines, and monitor every change to the group.

## Introduction

Domain Administrator is the most powerful account role in an Active Directory domain. Members can change directory objects, modify Group Policy, manage domain controllers, and effectively control every identity in the domain. An attacker who gains domain administrator rights has achieved domain compromise.

This note explains why the group is so powerful, how it is commonly exposed, and how to protect it. It builds the foundation for tiered administration in [[45-Tiered-Administration]] and relates to the Protected Users group in [[46-Protected-Users]].

> [!warning]+ High-value target
>
> Treat every domain administrator credential as a high-value target. Any workstation where such a credential is typed or cached becomes a target as well. Never use a domain administrator account for daily work.

## Why Domain Administrators Are Powerful

The Domain Administrators group is a protected group with broad rights. By default, its members can perform almost any administrative action in the domain. This includes the following.

- Create, modify, and delete user and computer objects.
- Change group memberships, including other privileged groups.
- Modify Group Policy Objects linked anywhere in the domain.
- Log on to domain controllers.
- Restore and change directory settings.
- Delegate rights to other accounts.

Because the group is so powerful, compromise of one member account is equivalent to compromise of the domain. This is why attackers prioritize finding and stealing domain administrator credentials.

## Protected Group Status

Domain Administrators is a protected group. Windows applies special protections to such groups. The most important mechanism is AdminSDHolder, described in [[49-AdminSDHolder-and-Security-Descriptors]]. AdminSDHolder is a template object whose access control list is periodically copied to protected groups and their members. This prevents delegated administrators from quietly changing permissions on privileged accounts.

A related process called SDProp enforces the template at intervals. In older domains the interval was one hour; newer domains support a shorter interval. The practical effect is that a permission change on a protected account may be reverted automatically.

## Common Exposure Paths

### Daily Use on Workstations

The most common mistake is using a domain administrator account for email, browsing, and document work. Those activities expose the credential to phishing, malicious documents, and browser-based attacks. Any malware running in that user context can access cached credentials or tokens.

### Cached Credentials and Tokens

When a user logs on interactively, credentials may be cached or a token may be created that can be reused. Tools that dump credentials from memory can recover hashes or tickets. On a machine where a domain administrator logged on, that theft yields domain-wide access.

### Membership Sprawl

Over time, more accounts get added to Domain Administrators for convenience. Each additional member is another target and another source of human error. A large membership makes it difficult to know who holds the authority.

### Nested Group Membership

Membership can be indirect. A user may be in a group that is nested inside another group that is a member of Domain Administrators. Reviews that only check direct members miss this. Use recursive membership queries in the lab.

```powershell
Get-ADGroupMember -Identity 'Domain Admins' -Recursive |
  Select-Object Name, SamAccountName, objectClass
```

Purpose: list all recursive members of the lab Domain Admins group. Prerequisites: the Active Directory module and rights to read the group. Expected output: a table of accounts and groups. If nested groups appear, expand them in the review. Use only your isolated lab domain.

### Delegation and Service Accounts

A service account with rights to modify privileged groups is effectively as powerful as a domain administrator. Review not only group membership but also who can add members to the group. See [[48-Delegation-Models]] and [[50-ACLs-and-DCSync-Rights]].

### Replication and Backup Rights

Accounts with directory replication rights can request all secrets from a domain controller through a DCSync attack. This is equivalent to domain administrator authority even without group membership. Auditing group membership alone will not find these accounts.

## Protective Controls

### 1. Reduce Membership

Keep the Domain Administrators group as small as possible. Aim for two accounts in an organization: one primary and one break-glass account held in escrow. Use separate accounts for separate administrators so actions are attributable.

### 2. Use Tiered Administration

Do not allow domain administrator credentials to log on to tier 2 or tier 1 assets. Restrict logon rights through Group Policy and authentication policies. See [[45-Tiered-Administration]].

### 3. Use Dedicated Administrative Accounts

Each administrator should have a separate account for high-privilege work, named clearly and not used for email or browsing. Prefer a privileged access workstation pattern where the administrative session is isolated.

### 4. Add Privileged Accounts to Protected Users

The Protected Users group applies stricter authentication behavior, including Kerberos with AES and restrictions on delegation and NTLM. Verify application compatibility first. See [[46-Protected-Users]].

### 5. Protect Credentials on Endpoints

Use Credential Guard, LSA protection, and local administrator restrictions. These raise the cost of credential theft from a compromised workstation.

### 6. Monitor Changes

Alert on any change to Domain Administrators membership, on logons by domain administrators to non-tier-0 machines, and on permission changes to domain administrator accounts.

## Detecting Membership Changes

Directory changes are recorded in the Security log when directory service auditing is enabled. Event ID 5136 records a directory object modification. For group membership changes, event ID 4756 records a member added to a security-enabled global group, and 4732 records a member added to a local group.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4756} -MaxEvents 20 |
  Select-Object TimeCreated, Id, Message
```

Purpose: list recent additions to global security groups on a lab domain controller. Prerequisites: audit policy enabled and local rights. Expected output: event records with member and group names. Expected format: messages containing `Member Added` and a subject account. Error handling: if no events appear, enable `Audit Directory Service Changes` in the lab. Limitation: events show the account that made the change, not whether it was authorized.

State the goal of the detection: a domain administrator membership change that was not part of an approved request. Correlate the event with the change ticket and the source workstation.

## Detecting Risky Logons

A domain administrator logging on to an ordinary workstation is a strong signal. Configure a security setting that denies logon through Group Policy, and also create a detection for successful logons that bypass the control.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} |
  Where-Object { $_.Message -match 'Domain Admin account name here' } |
  Select-Object TimeCreated, Id, Message -First 20
```

Purpose: find logons by a named privileged account in the lab. Prerequisites: a synthetic privileged account and Security log access. Expected output: logon events for that account. Review the source network address and logon type. A logon type 10 indicates remote interactive, such as Remote Desktop. A logon type 3 indicates network access. Replace the placeholder text with your synthetic account name. Never search for real user names in a production log without authorization.

## Incident Response

If a domain administrator account is suspected compromised, act quickly and in order.

1. Determine which host the credential was exposed on and isolate it after preserving volatile data.
2. Disable the affected account if a replacement is available, or reset its password using a secure workstation.
3. Review domain controller logs for directory changes made by the account.
4. Check for new accounts, group membership changes, GPO changes, and replication rights assigned.
5. Look for DCSync indicators as described in [[57-DCSync-and-DCShadow]].
6. Rotate the Kerberos ticket-granting account password twice if domain-wide compromise is confirmed, following a documented procedure.
7. Rebuild compromised hosts from trusted media.

> [!important]+ Plan the two-password reset carefully
>
> Changing the `krbtgt` password twice invalidates all existing tickets. The two changes must be separated by more than the maximum ticket lifetime. This is a domain-wide operation and must be planned in advance, never improvised during an incident.

## Safe Lab Exercise

Use an isolated Windows domain with synthetic accounts. Create a dedicated synthetic domain administrator account and a separate daily-use account. Enable directory service auditing. Add the privileged account to a synthetic administrative group and record event 4756. Attempt to log on to a tier 2 workstation with the privileged account after configuring a deny logon policy, and confirm the denial. Then allow the logon and confirm the detection query finds event 4624 with the privileged account. Review recursive membership with `Get-ADGroupMember`. Verify that AdminSDHolder restores any permission change made to the privileged account after the SDProp interval. Record only synthetic account names and event IDs.

## Summary

Domain Administrators holds near-total authority in a domain. Protect it by reducing membership, using separate administrative accounts, keeping credentials off ordinary machines, applying tiered administration, and monitoring both membership and logon events. Remember that replication rights and delegated permissions can be as powerful as group membership. Prepare an incident response plan that includes careful handling of the `krbtgt` account.

## Privilege Review in Practice

Protecting the highest privilege in the domain requires looking beyond group membership. This section adds the review workflow that turns the principles into repeatable practice.

### Step-by-Step Detail

1. List direct and recursive members of Domain Administrators and other protected groups.

2. Identify accounts with adminCount set, remembering that the marker can be stale.

3. Review who can modify group membership, not only who is a member.

4. Review delegated rights and replication rights that are equivalent to membership.

5. Confirm that privileged accounts are not used for daily work and cannot log on to lower-tier machines.


### Practical Exercises in the Lab

#### Exercise 1

Create a nested group inside Domain Administrators in the lab and confirm that a direct member list misses the nested user while a recursive list finds them.

#### Exercise 2

Configure a deny logon right for the privileged group on a workstation OU and confirm a privileged account cannot log on.

#### Exercise 3

Generate a membership change and find the corresponding event 4756 on the domain controller. Correlate the subject account with the source workstation.

### Common Mistakes and Misconceptions

- Reviewing only direct group members. Nested membership and ACL rights are equally important.

- Assuming adminCount proves current protection. It is a historical marker.

- Allowing a privileged account to read email or browse the web. This exposes it to phishing and document-based attacks.

- Forgetting service accounts that hold replication rights. They are effectively domain controllers.

- Treating the built-in Administrator as a normal account. It deserves the strictest controls.


### Case Study with Synthetic Accounts

A synthetic administrator uses a privileged account for both directory work and email. A crafted document compromises the workstation and the attacker obtains the account hash. The incident review shows a logon from an unexpected workstation and directory changes minutes later. Remediation separates daily and administrative identities, restricts logon rights, and adds the account to Protected Users after compatibility testing.

### Large-Scale and Advanced Considerations

Keep the privileged group small and attributable. Use break-glass accounts stored under escrow with a documented use procedure. Review membership and delegated rights quarterly. Monitor logon events for privileged accounts on lower-tier assets. Prepare a krbtgt double-reset procedure in advance and rehearse it in the lab, because it is not a change to improvise during an incident.

### Key Takeaways

Domain administrator security is a program: small membership, separate accounts, restricted logon, Protected Users, and monitoring. Review rights by effect, not name. Prepare the krbtgt recovery process before it is needed.

## Worked Example: Privileged Account Review

Perform a full review of the synthetic privileged accounts in the lab. List direct members of Domain Administrators, then recursive members. Record accounts with adminCount set to one and check whether each is still a member of a protected group. Review who can add members to the group by inspecting the group ACL. Check for service accounts with replication rights on the domain root. Confirm that each privileged account has a separate daily-use account and that logon restrictions prevent higher-tier use on lower-tier machines.

Create a table with columns for account, source of privilege, last logon, allowed logon targets, and exception expiry. Any row without a clear owner or reason is a finding. Review nested groups carefully because a user can appear privileged without being a direct member. Use the recursive membership query as the primary tool.

Now generate a membership change in the lab and find the corresponding directory event. Identify the subject that made the change and the source workstation. Build a detection that flags any change to Domain Administrators that is not preceded by an approved ticket in your notes. This is a teaching example; a production detection would query a change management system.

## Detailed Control Checklist

Apply the following controls in the lab and verify each one. Reduce membership to the minimum set of synthetic accounts. Create a break-glass account held separately. Restrict interactive logon on domain controllers. Deny network logon from lower-tier assets. Add accounts to Protected Users after compatibility testing. Enable Credential Guard on administrative workstations. Enable directory service change auditing and forward events to a protected collector. Confirm each control with a command or event rather than assuming it took effect.

Prepare the krbtgt recovery procedure in advance. Document the two resets, the required separation greater than the maximum ticket lifetime, and the coordination with service owners. Rehearse the procedure in the lab so the steps are familiar before a real incident. Never perform it in production without formal approval.

## Incident Case: Credential Exposure on a Workstation

A synthetic domain administrator logs on to a help desk workstation to troubleshoot a printer. Malware on that workstation captures the account hash. The attacker uses it to access a domain controller and create a synthetic account in a privileged group. Detection finds a logon by the privileged account from a tier 2 host and a subsequent group membership change from an unexpected source. Response isolates the workstation, removes the account, rotates credentials, and reviews directory changes. The root cause was a tier violation, not a failure of the password.

## Consolidating Privileged Protection

To finish this topic, consolidate what has been covered into a reusable mental model for domain administrator security. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. Domain Administrators holds broad authority, so one compromised member is a domain-wide incident.

2. Nested group membership and delegated rights can grant the same effective power as membership.

3. Protected objects receive an ACL template through AdminSDHolder and SDProp.

4. Privileged accounts should never be used for email, browsing, or ordinary workstation tasks.

5. Replication rights on the domain root are equivalent to domain controller authority.

6. A krbtgt double reset is a planned recovery action, not routine maintenance.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. List recursive members of Domain Administrators and compare with the approved list.

2. Find accounts with adminCount set and verify current protected group membership.

3. Review the domain root ACL for replication rights held by unexpected principals.

4. Build a query for logons by privileged accounts from lower-tier hosts.

5. Generate a membership change and locate the corresponding directory event.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Determine how the credential was exposed and isolate that host after preserving evidence.

2. Disable or reset the affected privileged account from a secure workstation.

3. Review directory changes, GPO changes, new accounts, and ACL changes made by the account.

4. Check for replication indicators and other persistence mechanisms.

5. Rotate credentials and rebuild the compromised host from trusted media.


### The Transferable Lesson

Protecting high privilege is a program of small membership, separate identities, restricted logon, protected objects, and monitoring. No single control is sufficient. The tiered administration model introduced next provides the structure that makes these controls consistent.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Nested Membership Found

Setup. A synthetic user appears not to be a domain administrator. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Compare direct and recursive membership queries and identify the nested group. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Recursive review reveals privilege that a direct list hides. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Denied Logon

Setup. A privileged account is used on a workstation with a deny logon policy. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Attempt the logon and review event 4625 on the workstation. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The policy prevents the tier violation and records the attempt. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Replication Right Discovered

Setup. A service account holds a replication right on the domain root. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Review the domain root ACL and classify the right as approved or suspicious. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Capability-based privilege requires review alongside group membership. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Prepared Recovery

Setup. A suspected domain compromise requires a krbtgt reset. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Write the two-step procedure with the required separation and service owner coordination. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Planning before an incident prevents improvised and damaging recovery. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for domain administrator security, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## References

- [MS-ADTS: Active Directory Technical Specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Securing Active Directory Administrative Groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/active-directory-administrative-groups) — Microsoft. Accessed 2026-11-27.
- [Microsoft: AdminSDHolder](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Protected Users Security Group](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/protected-users-security-group) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Audit Directory Service Changes](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-directory-service-changes) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/credential-guard) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Domain Administrator Account](https://attack.mitre.org/tactics/TA0004/) — MITRE. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
