---
title: Active Directory Privilege Escalation Concepts
aliases:
  - Active Directory Privilege Escalation Concepts
  - AD Privilege Boundary Analysis
tags:
  - penetration-testing
  - privilege-escalation
  - active-directory
type: concept
status: reviewed
category: Privilege Escalation Concepts
difficulty: advanced
created: 2026-11-26
updated: 2026-11-26
---

# Active Directory Privilege Escalation Concepts

> [!info]+ Key idea
>
> In Active Directory, privilege is expressed through group membership, delegated object rights, and authentication policy. Escalation analysis asks which identities hold rights broader than their role and how those rights connect.

> [!warning]+ Authorization boundary
>
> Use only an isolated lab domain built for this purpose. Do not enumerate a production directory, do not collect real credentials or tickets, and do not move to systems outside the written scope.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, names, and output shapes are illustrative and were not executed on a live host.

Active Directory (AD) is Microsoft's directory service. It stores identities, groups, computers, and policy in a hierarchical database. Access to objects is controlled by access control lists, and authority is often delegated to groups. A local privilege boundary on a domain-joined host can therefore connect to a much larger authority structure. This note explains the concepts behind AD privilege escalation in an authorized lab. It does not provide credential harvesting instructions or techniques for attacking real domains. [[Windows-Security-Token-Model]] explains how directory groups become token group identifiers. [[User-and-Group-Enumeration-PE]] covers local identity enumeration.

## 1. Fundamentals

### What Active Directory stores

AD stores objects such as users, groups, computers, organizational units, and group policy objects. Each object has attributes and a security descriptor. Organizational units form a tree. Policy objects link to parts of the tree and apply settings to users and computers. A tester works with a lab domain that contains fictional accounts and no real data.

### Authority in a domain

Authority comes from group membership and delegated rights. A user in a privileged group inherits the group's rights. A user may also be granted a right over a specific object, such as the ability to change another user's attributes. Delegation is useful for distributing administration, but it can be broader than intended. A tester maps these grants before claiming a path.

### Why local and domain privilege connect

A domain account logging on to a domain-joined host receives a token that includes domain group security identifiers. Those identifiers appear in the token and affect local access checks. If a domain group is a member of a local administrative group, its members hold elevated tokens on that host. Conversely, a local service running as a domain account may hold directory rights that matter beyond the host. [[Windows-Token-Privileges]] covers the token side.

### Common concept categories

- Excessive group membership. A user belongs to a group with broader rights than needed.
- Delegated object rights. A user can modify attributes or memberships of directory objects.
- Authentication delegation. A service is trusted to act on behalf of users.
- Certificate services policy. A certificate template permits enrollment by a broad group with powerful settings.
- Group policy. A user can modify a policy object that applies to privileged hosts.
- Trust relationships. Two domains or a domain and a resource trust each other.

Each category is a research topic. This note keeps the treatment conceptual and lab-scoped.

## 2. Core theory

### Security descriptors on directory objects

Directory objects have security descriptors with owners and access control lists. A right may apply to the object itself or to specific attributes. For example, a user might be allowed to change a particular attribute without having full control of the object. A tester reads effective rights in the lab and records which attributes matter. An access control entry granted to a broad group is more significant than one granted to a single user.

### Group nesting and token expansion

Groups can contain other groups. A user's token includes expanded group security identifiers at logon. A directory query may show nested membership that a token query does not. A tester records both. A group change may require a new logon before the token reflects it. This explains why a lab test may fail immediately after a membership change.

### Delegation concepts

Delegation allows a service to act as a user. Constrained delegation limits which services a token can be used with. Resource-based constrained delegation places the trust decision on the resource. These mechanisms are legitimate. A misconfiguration allows a service or account to act with rights beyond its role. A tester identifies the configured delegation in the lab and records the scope. No real ticket or credential is collected.

### Certificate services concepts

Active Directory Certificate Services issues certificates that authenticate identities. A certificate template defines who may enroll and what the certificate can do. If a template permits a broad group to enroll and includes settings that allow authentication, the effective authority is broader than intended. A tester reviews template permissions and settings in the lab with directory tools. The report describes the configuration and the group that can enroll. It does not include steps to request or use a real certificate against a production service.

### Group policy and control planes

A group policy object applies configuration to users and computers. A user who can modify a policy that applies to privileged hosts can influence those hosts. This is a directory control plane issue, like a writable service definition on a single host. A tester records the policy name, its links, and who can edit it. Detection watches for policy changes outside a change window.

### BloodHound-style analysis

Graph tools collect directory relationships and display paths between identities. A tester may use such a tool in an authorized lab to find short paths to privileged groups. The graph is a hypothesis generator, not proof. Every edge in a displayed path must be verified with directory data and, where permitted, a harmless lab action. [[Active-Directory-Privilege-Escalation-Concepts]] connects to [[WinPEAS-and-Seatbelt]] for host-side collection, but directory analysis requires directory-scoped authorization.

## 3. Technical internals

### Reading directory facts in a lab

```powershell
# Illustrative commands. NOT_TESTED on a live host.
Get-ADUser -Identity lab_user -Properties MemberOf
Get-ADGroupMember -Identity "Lab Privileged Group" -Recursive
Get-ADObject -Identity "OU=Lab,DC=lab,DC=local" -Properties * | Format-List
```

The first command reads a user's group membership. The second expands nested group membership. The third reads an organizational unit. Expected output is identity and group data. Interpretation asks which groups grant rights and which objects are delegated. Common errors include insufficient rights to read attributes and a domain name that differs from the lab. Limitations include cached membership and replication delay. Record both.

### Reading delegated rights

```powershell
# Illustrative commands. NOT_TESTED on a live host.
Get-Acl -Path "AD:\CN=lab_user,OU=Lab,DC=lab,DC=local" | Format-List Owner,Access
```

`Get-Acl` on an AD path returns the object's security descriptor. Expected output is access control entries. Interpretation asks which trustee can change which attributes. A right to change a group's member attribute is more significant than a right to read a description. A tester records the exact attribute. No change is made during enumeration.

### Reading local token groups on a domain host

```powershell
# Illustrative commands. NOT_TESTED on a live host.
whoami /groups
Get-LocalGroupMember -Group "Administrators"
```

The first command shows domain group security identifiers in the current token. The second shows local group membership. Interpretation connects a domain group to local administrative rights. A domain group that is a member of the local Administrators group gives its members elevated tokens on that host. This is a local-domain bridge and belongs in the finding.

### Safe lab validation

The lab domain contains fictional accounts. A user has a delegated right to change a lab group's member attribute. The tester records the descriptor and the group's current membership. With authorization, the tester adds a fictional lab account to the group, observes that a new logon produces a token with the group security identifier, and removes the change. No real account or ticket is used. The lab domain snapshot is restored.

## 4. Practical implementation

### Lab preparation

Build an isolated lab domain on a virtual network with no production connection. Create fictional users, groups, and an organizational unit. Snapshot the domain controller and member hosts. Record written authorization that names the lab domain. Define which directory changes are allowed.

### Step-by-step workflow

1. Record identity and domain with `whoami /all` and a domain query.
2. List group memberships including nested groups.
3. Read security descriptors on relevant objects.
4. Identify delegated rights and excessive membership.
5. Check local group membership on the domain-joined host.
6. Form a hypothesis connecting a right to a stronger identity.
7. Validate with a harmless lab change if permitted.
8. Record evidence without real credentials or tickets.
9. Restore the snapshot.

### Expected output and interpretation

Expected output is group lists and access control entries. A finding requires a right, a privileged target, and a demonstrated effect in the lab. A delegated right with no useful target is a configuration observation. A group membership that grants local administrative rights is a bridge finding. Interpretation must state both the directory object and the host effect.

### Common errors

- Enumerating a directory outside the authorized lab.
- Treating nested group output as complete without checking replication.
- Ignoring local group membership on the host.
- Using a real credential or ticket found during testing.
- Claiming a domain path from a graph edge without verification.

## 5. Advanced practice

### Extended theory: least privilege in a directory

Directory least privilege means users and services hold only the rights their role needs. In practice this is hard because groups accumulate membership over time. A lab exercise that reviews group membership and delegated rights teaches the value of periodic review. A tester recommends removing stale memberships and narrowing delegation. The recommendation must preserve administrative function. Test in the lab before recommending in production.

### Extended workshop: three lab cases

Case one: a lab user is a member of a group that is a member of the local Administrators group on a member host. The token shows the group security identifier. A new logon produces an elevated token. Root cause is excessive group nesting. Remediation reduces membership.

Case two: a lab user has a delegated right to change a group's member attribute. The tester adds a fictional account and observes the effect. Root cause is overly broad delegation. Remediation restricts the right to a dedicated administrative group.

Case three: a certificate template in the lab allows a broad group to enroll with a setting that permits authentication. The tester records template permissions and the group. The finding describes the configuration. No real certificate is requested from a production service.

### Extended workshop: practice questions

1. Explain why domain groups matter in a local token.
2. Describe the difference between direct and nested group membership.
3. Explain why a delegated attribute right can be powerful.
4. State the authorization needed before directory enumeration.
5. Explain why a graph edge is a hypothesis, not proof.
6. List the evidence needed for a directory privilege finding.

### Extended workshop: reporting checklist

Include the lab domain name, the identities and groups, the object paths, the security descriptor entries, the local group bridge, the harmless validation result, and the restoration confirmation. State that no real credential, ticket, or certificate was used. State that the lab was isolated. Separate directory findings from host findings even when they form a chain.

## Extended study guide

### Glossary of directory terms

A directory is a hierarchical store of objects. An object is a named entity such as a user, group, or computer. An attribute is a named property of an object. An organizational unit is a container that groups objects. A security descriptor holds owner and access control lists for an object. Delegation is the grant of administrative rights over part of the directory. A group SID is the identifier of a group in a token. Nested membership occurs when a group contains another group. A certificate template defines enrollment rules and certificate capabilities. Group policy is a mechanism for applying configuration to users and computers. A trust relationship allows authentication across domains. A graph tool displays relationships between identities. A lab domain is an isolated directory built for testing. A marker is a harmless change used to prove effect.

### Questions and answers

1. Why is a directory finding different from a local host finding? The authority lives in a shared store, so the effect can apply to many hosts.

2. Why do domain group identifiers matter in a token? Local access checks use them just like local group identifiers.

3. What is nested membership? A group can be a member of another group, and token expansion includes both at logon.

4. Why can an attribute right be powerful? Changing a group's member attribute changes who holds that group's authority.

5. What authorization is needed before directory enumeration? Written scope that names the lab or production domain and the allowed activities.

6. Why is a graph edge a hypothesis? It shows a relationship but not whether the relationship is usable or in scope.

7. Why does replication matter? A change may not appear in every query immediately, so a token may be stale.

8. Why avoid real credentials and tickets? Using them would expand access beyond the authorized lab and could affect real accounts.

9. What should be restored after a lab change? Group memberships, attributes, templates, and snapshots of all involved machines.

10. How should directory and host findings be reported? As separate findings with a chain statement that connects them.

### Troubleshooting matrix

| Symptom | Likely cause | Safe response |
|---|---|---|
| Group query incomplete | Nested membership or replication | Check recursive membership and delay |
| Token missing a group | Stale logon | Create a new lab session if permitted |
| Access denied on descriptor | Insufficient directory rights | Record limitation |
| Certificate template unclear | Version-specific settings | Record uncertainty |
| Graph path not reproducible | Relationship not usable | Verify with directory data |

### Cross-reference map

Token group identifiers are covered in [[Windows-Security-Token-Model]]. Privilege state is covered in [[Windows-Token-Privileges]]. Local group membership is covered in [[User-and-Group-Enumeration-PE]]. Registry policy is covered in [[Windows-Registry-Permissions]]. Host-side collection tools are covered in [[WinPEAS-and-Seatbelt]]. Detection of directory changes is covered in [[Privilege-Escalation-Detection]]. Use the object distinguished name and group name as common identifiers.

### Reporting checklist

Include the lab domain name, the object paths, the identities and groups, the descriptor entries, the local group bridge, the harmless validation, and the restoration confirmation. State that no real credential, ticket, or certificate was used. State that the domain was isolated. Separate the directory finding from any host finding and describe the chain in one paragraph.

## Detection

Detection focuses on directory changes that alter authority. Signals include changes to privileged group membership, new delegated rights on sensitive objects, certificate template changes, and group policy modifications outside a change window. Domain controller logs and directory change auditing provide these signals. Central collection prevents local tampering. Baseline routine administrative changes before writing alerts. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Review group membership and remove stale accounts. Narrow delegated rights to dedicated groups. Restrict certificate template enrollment and review template settings. Protect group policy objects. Review trust relationships and constrained delegation settings. Use privileged access workstations for administrative tasks. Monitor directory changes. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Remove all lab changes including group membership and attribute edits. Restore the domain controller and member hosts from snapshots. Confirm that no fictional accounts remain in privileged groups. Keep only approved evidence. Report any unreverted change immediately.

## Summary

AD privilege is expressed through groups, delegated rights, and authentication policy. Analyze an isolated lab domain only. Map membership, read descriptors, connect directory rights to local tokens, and validate with harmless lab changes. Never collect real credentials or tickets, and restore the lab afterward.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for Active Directory privilege concepts. The routine works on Windows and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are delegation, nested membership, and whoami /groups. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- delegation: the starting fact that gives the rest of the analysis context.
- nested membership: the condition that makes a configuration meaningful rather than merely unusual.
- local bridge: the property that decides whether a control still applies after a change.
- Baseline: the expected state of a host before any test action.
- Consumer: the privileged process that reads or executes an object.
- Trust chain: the sequence of inputs a privileged process consumes.
- Hypothesis: one sentence joining an identity, a writable input, and a consumer.
- Marker: a harmless file or value used to prove an effect.
- Snapshot: the restorable state of the lab machine.
- Evidence: the verified output that supports a conclusion.

### Questions and answers

1. What should be recorded before any other command? The identity and the environment. Use Get-ADUser and note the exact output.
2. Why is a baseline useful? It separates normal configuration from a deviation that matters.
3. How do you identify the privileged consumer? Read process and configuration listings with Get-ADGroupMember and follow the path they name.
4. What does whoami /groups add to the analysis? It shows metadata that a single listing cannot provide, such as structure or permissions.
5. When is a configuration interesting? When a less privileged identity can influence it and a privileged process consumes it.
6. Why write a hypothesis before testing? It forces the reason for the test to be explicit and prevents aimless action.
7. Why use a marker instead of a real payload? A marker proves the effect without exposing data or changing systems outside the lab.
8. What is a rejected candidate? An item that was considered and ruled out with a recorded reason.
9. Why restore the snapshot? It returns the lab to its known state and prevents later tests from inheriting earlier changes.
10. What belongs in evidence? The exact commands, the relevant output lines, timestamps, and the interpretation.

### Worked observation

In the lab, A lab user inherited a domain group that was a member of the local Administrators group, and a new logon produced an elevated token. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

### Troubleshooting matrix

| Observation | Likely explanation | Safe response |
|---|---|---|
| Command returns nothing | Configuration absent on this build | Record the exact command and the empty result |
| Access denied | Restricted object or missing right | Record as a limitation, do not bypass |
| Result differs from expectation | Stale state or wrong context | Check identity and re-read the source |
| Marker not created | Consumer did not run | Check the trigger and the input path |
| Effect appears without a test | Another process created the artifact | Re-run with timestamps and stop if unclear |

### Cross-references

The practical hub is [[Linux-Privilege-Escalation]] for Linux work and [[Windows-Privilege-Escalation]] for Windows work. Identity background is in [[User-and-Group-Enumeration-PE]]. Defense is in [[Mitigation-and-Hardening-PE]] and detection in [[Privilege-Escalation-Detection]]. Follow the specific mechanism in the related note rather than repeating its explanation here.

### Reporting checklist

Include the exact commands, the output lines that matter, the identity before and after, the configuration that named the consumer, the permission evidence, the marker result, and the restoration confirmation. State the platform and version. Record rejected candidates with reasons. Do not present a tool highlight as evidence. State that the lab was authorized and disposable.

### Self-check exercise

Repeat the observation once without the workbook, then compare the result with the sequence above. Note any step you skipped and what consequence it had. If the conclusion changed after a step was added, the skipped step was important. Keep this comparison in the study notes, not in the engagement report. The goal is a habit that produces reproducible findings under time pressure.

## References

- [Active Directory Domain Services overview — Microsoft](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-26.
- [Active Directory security — Microsoft](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/security/securing-active-directory) — Microsoft. Accessed 2026-11-26.
- [Get-ADUser — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-aduser) — Microsoft. Accessed 2026-11-26.
- [Get-ADGroupMember — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adgroupmember) — Microsoft. Accessed 2026-11-26.
- [Security identifiers — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-identifiers) — Microsoft. Accessed 2026-11-26.
- [BloodHound documentation](https://bloodhound.readthedocs.io/) — BloodHound contributors. Accessed 2026-11-26.
- [MITRE ATT&CK, Privilege Escalation Tactic TA0004](https://attack.mitre.org/tactics/TA0004/) — MITRE. Updated 2026. Accessed 2026-11-26.
