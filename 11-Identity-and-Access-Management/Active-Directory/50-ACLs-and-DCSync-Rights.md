---
title: ACLs and DCSync Rights
module: Identity and Access Management
category: Active Directory - Security
difficulty: Advanced
tags:
  - active-directory
  - access-control
  - dcsync
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-ADTS
  - MS-DRSR
---

# ACLs and DCSync Rights

> [!info]+ Key idea
>
> Directory replication rights allow a principal to request secrets from a domain controller. When such a right is granted through an access control entry, the holder can perform a DCSync attack without ever logging on to a domain controller.

## Introduction

Active Directory authorization is driven by access control lists on directory objects. A carefully placed access control entry can grant a right as powerful as domain administrator membership. The clearest example is the set of rights that permit directory replication.

DCSync is an attack in which a principal impersonates a domain controller and asks another domain controller to replicate directory secrets. The attacker obtains password hashes for accounts, including the Kerberos ticket-granting account. The right to do this is controlled by ACEs on the domain root object.

This note explains the relevant ACL structure, the specific rights, how to audit them, and how to defend them. It builds on [[49-AdminSDHolder-and-Security-Descriptors]] and supports the attack note [[57-DCSync-and-DCShadow]].

> [!warning]+ Audit by effect
>
> Do not judge a delegated right by its friendly name. A group with replication rights on the domain root is effectively a domain controller identity. Evaluate every ACE by what it allows the holder to do.

## Directory ACL Fundamentals

An object in Active Directory has a security descriptor. Its discretionary access control list contains entries that grant or deny rights to trustees. Rights can be broad, such as `GenericAll`, or specific, such as `Reset Password` or `DS-Replication-Get-Changes`.

ACEs can be inherited from a parent object. An entry on the domain root can flow down to every object beneath it. This makes the root a powerful place to grant rights and a critical place to audit.

### Important Rights

- `GenericAll`: full control over the object.
- `WriteDacl`: the right to modify the object's DACL. This lets a holder grant themselves other rights.
- `WriteOwner`: the right to change the owner, who can often then change the DACL.
- `ResetPassword`: the right to change a user's password without knowing the old one.
- `DS-Replication-Get-Changes` and `DS-Replication-Get-Changes-All`: the rights that permit replication of directory data and secrets.
- `DS-Replication-Get-Changes-In-Filtered-Set`: a related right used in filtered replication scenarios.

The replication rights are the core of DCSync. An account with both `DS-Replication-Get-Changes` and `DS-Replication-Get-Changes-All` on the domain root can request secrets through the directory replication service remote protocol.

## How DCSync Works at a High Level

A domain controller replicates with other domain controllers using the Directory Replication Service protocol, abbreviated DRS. A replica request includes the directory naming context and the attributes desired. When a principal holds the replication rights, the KDC issues a service ticket for the directory replication service, and the principal can issue a request that returns secret attributes.

The attack does not require code execution on a domain controller. It requires the right and network access to the replication endpoint. This is why ACL review matters more than host hardening for this particular threat.

```mermaid
flowchart TD
    A["Principal granted replication ACE"] --> B["Request service ticket for DRS"]
    B --> C["Send replication request to DC"]
    C --> D["DC checks replication rights in ACL"]
    D -->|allowed| E["DC returns secret attributes"]
    E --> F["Attacker gets account hashes"]
    D -->|denied| G["Request fails"]
```

The diagram shows the AD attack path from an ACE to secret disclosure. Explain to a learner that the domain controller is behaving correctly; it is answering a legitimate replication request from a principal that the ACL says is allowed.

## Who Legitimately Has These Rights

Legitimate holders of replication rights are few.

- Domain Controllers group.
- Enterprise Domain Controllers group.
- Read-only domain controller groups in many configurations.
- The domain administrator in some default configurations.
- Specific service accounts in hybrid identity or directory synchronization scenarios.

Any other account with these rights deserves investigation. Hybrid identity products sometimes create accounts with replication-like rights; document them as approved exceptions.

## Auditing Replication Rights

### Listing Explicit ACEs on the Domain Root

```powershell
$dn = (Get-ADDomain).DistinguishedName
(Get-Acl "AD:$dn").Access |
  Where-Object { $_.ObjectType -match '1131f6aa|1131f6ad|1131f6ab' } |
  Select-Object IdentityReference, ActiveDirectoryRights, ObjectType, InheritanceType
```

Purpose: find replication-related GUIDs in the domain root ACL. Prerequisites: domain read rights and the Active Directory module. Expected output: a table of trustees and rights. The GUIDs shown are the known identifiers for the replication rights; verify the exact GUIDs for your rights in Microsoft documentation before relying on a filter. Common error: the ACL property names differ between PowerShell versions; inspect the full ACL if the filter returns nothing.

### Using BloodHound Community Edition

BloodHound Community Edition maps identity relationships and highlights principals with dangerous rights, including replication rights and paths to domain controller compromise. In an isolated lab, collect data with the official collector and ingest it into a locally installed BloodHound instance.

Purpose of BloodHound in this context: reveal indirect paths where a group a tester controls can reach a principal with replication rights. Prerequisites: an isolated lab domain, a domain user account for collection, and a locally installed BloodHound Community Edition. Expected output: a graph with marked high-value targets and relationships such as `GetChanges` and `GetChangesAll`. Error handling: if collection fails, check network connectivity to the domain controller and account rights. Security note: use only synthetic lab accounts and keep the collected data in the lab; BloodHound output reveals sensitive relationships.

> [!note]+ Tool licensing and safety
>
> BloodHound Community Edition is freely available for use under its license. Use the official distribution from the project. Keep all collected data inside the isolated lab and never point collectors at systems you do not own or have written permission to assess.

### Checking Group Membership Effectively

Because rights can be inherited or nested, check effective membership. Use recursive queries and review nested groups.

```powershell
Get-ADGroupMember -Identity 'Domain Controllers' -Recursive |
  Select-Object Name, objectClass
```

Purpose: list all recursive members of the Domain Controllers group in the lab. Prerequisites: domain read rights. Expected output: a table of computer and user accounts. Compare with the expected inventory of domain controllers. An unexpected user account here is a serious finding.

## Detection Sources

1. Directory service change events, especially event 5136, on the domain root object when an ACE is added.
2. Kerberos service ticket events 4769 for the directory replication service principal name from a non-domain-controller host.
3. Network connections to a domain controller on the replication endpoint from an unexpected source.
4. Sysmon network events on suspected hosts.
5. BloodHound or similar relationship analysis to find principals with replication rights.

Event 4769 is particularly useful. A service ticket request for the directory replication service from a workstation is suspicious because workstations do not replicate directory data.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4769} -MaxEvents 100 |
  Where-Object { $_.Message -match 'LDAP' } |
  Select-Object TimeCreated, Id, Message
```

Purpose: list service ticket requests that mention LDAP in the lab. Prerequisites: audit logon events enabled on the domain controller. Expected output: event records with service names and client addresses. Compare client addresses against the known domain controller list. Limitation: the service name in the event may not identify replication directly; correlate with network data and the ACL review. Establish a baseline before treating an event as suspicious.

## Mitigations

1. Review the domain root ACL regularly and remove unexpected replication rights.
2. Protect the groups that hold replication rights with AdminSDHolder controls. See [[49-AdminSDHolder-and-Security-Descriptors]].
3. Monitor changes to ACEs on the domain root and the `AdminSDHolder` object.
4. Restrict network access to domain controller replication endpoints to known domain controllers.
5. Remove unnecessary domain controller computer accounts and stale trust relationships.
6. Use tiered administration so that accounts with replication rights exist only at tier 0. See [[45-Tiered-Administration]].
7. Include replication rights in privileged access reviews alongside group membership.

> [!important]+ Cleanup order matters
>
> If an attacker added a replication ACE, remove the ACE first, then rotate credentials for accounts that may have been exposed. Cleaning credentials first leaves the attacker able to replicate the new hashes.

## Incident Response

1. Preserve domain controller Security logs, directory change events, and network connection records.
2. Identify the principal with the replication right and the host that used it.
3. Remove the malicious ACE from the domain root and any inherited locations.
4. Check for persistence in AdminSDHolder and other protected objects.
5. Determine which accounts were exposed; a DCSync request can return all secrets in the naming context.
6. Rotate exposed credentials, including `krbtgt` with a carefully planned double reset if domain-wide compromise is confirmed.
7. Rebuild the host that originated the request.

See [[57-DCSync-and-DCShadow]] for the offensive technique and [[56-Golden-and-Silver-Ticket]] for ticket abuse that follows secret disclosure.

## Safe Lab Exercise

Use an isolated domain with synthetic accounts. Record the baseline ACL of the domain root and identify legitimate replication ACEs. Create a synthetic user and grant it `DS-Replication-Get-Changes` and `DS-Replication-Get-Changes-All` on the domain root using `dsacls` or the Active Directory module. Observe the new event 5136. From a lab workstation, demonstrate a replication request using an appropriate lab tool and confirm that secrets can be requested. Review event 4769 on the domain controller for the replication service ticket. Remove the ACE and confirm the request is denied. Use only synthetic accounts and keep all outputs inside the lab. Mark any captured command output as illustrative and `NOT_TESTED` unless you executed it.

## Summary

Directory ACLs decide who can perform sensitive operations, including replication. The rights `DS-Replication-Get-Changes` and `DS-Replication-Get-Changes-All` on the domain root allow a principal to request secrets through DCSync. Legitimate holders are few, so unexpected ACEs are high-value findings. Audit the domain root ACL, monitor event 5136 and replication service ticket requests, and use tools such as BloodHound Community Edition in an isolated lab to reveal dangerous paths. Remove a malicious ACE before rotating exposed credentials.

## Advanced Operational Detail

Directory ACLs are easy to underestimate because they are invisible in ordinary administration views. An access control entry is a grant of capability, not a description of a job. When auditing, translate each entry into the action it permits. A right to write a property on the domain root can be equivalent to holding a privileged group membership. This translation is the core skill for this topic.

### Detection Engineering Notes

Build detection around observable facts rather than assumptions. The following sources are useful in the isolated lab. For each one, collect a baseline first, then generate the lab activity and confirm the expected record appears. Record the exact event text you observe, because field names differ between Windows versions.

1. Review the domain root ACL and record every principal with replication-related GUIDs. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

2. Monitor event 5136 for changes to the domain root and compare each change with an approved record. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

3. Review event 4769 for service ticket requests for directory replication from hosts that are not domain controllers. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

4. Use BloodHound Community Edition in the lab to reveal principals with dangerous rights and the paths that reach them. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

5. Collect network flows to domain controller replication endpoints and compare sources with the known domain controller inventory. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.


### Incident Response Playbook

Use this playbook only in the lab. A real incident follows an approved organizational procedure with legal and communications involvement.

1. Preserve directory change logs and a copy of the current domain root ACL. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

2. Identify the principal and the source host that exercised the replication right. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

3. Remove the malicious access control entry from the domain root and from any inherited location. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

4. Check AdminSDHolder and other protected objects for related persistence. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

5. Assume that all secrets in the naming context may have been exposed. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

6. Rotate exposed credentials and plan a krbtgt double reset if domain-wide compromise is confirmed. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.


### Common Mistakes and Misconceptions

- Judging a right by its task name instead of by the operation it permits.

- Auditing group membership and ignoring access control entries entirely.

- Assuming inherited entries are harmless because they were applied for convenience.

- Cleaning exposed credentials before removing the replication right.

- Running relationship-mapping tools outside an authorized lab.

- Forgetting that hybrid identity service accounts may legitimately hold broad rights.


### Additional Lab Exercises

#### Exercise 1

Grant a replication right to a synthetic user in the lab, observe the directory change event, and then remove the right and confirm the request is denied. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 2

Build a table of every principal with a right on the domain root and classify each as approved or suspicious. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 3

Compare a direct ACL review with the BloodHound view and explain any path that one reveals and the other does not. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.


### Closing Perspective

The technique described in this note is one step in a chain. An attacker needs discovery, access, and a path to the target. Removing any one step breaks the chain. Defensive work is therefore layered: reduce what a low-privilege account can learn, protect credentials on endpoints, restrict where privileged identities can be used, and monitor for the anomalies that remain. Practice the entire chain in the lab so that the defensive controls are understood in context rather than as isolated settings.

## Consolidating Replication Rights

To finish this topic, consolidate what has been covered into a reusable mental model for ACLs and DCSync rights. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. Replication rights on the domain root allow a principal to request directory secrets.

2. The legitimate holders are few and should match a written inventory.

3. An attacker with these rights performs DCSync without logging on to a domain controller.

4. Replication service ticket requests from a workstation are a strong signal.

5. Relationship mapping reveals indirect paths to principals with these rights.

6. Removing the right must precede credential rotation.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Record the domain root ACL and identify replication-related GUIDs with trusted documentation.

2. Review event 5136 for changes to that ACL.

3. Review event 4769 for replication service tickets and compare client addresses with the domain controller inventory.

4. Use BloodHound Community Edition in the lab to find paths to replication rights.

5. Confirm rights are not inherited unexpectedly from a parent container.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Preserve domain controller logs and the current ACL.

2. Identify the principal that exercised the right and the source host.

3. Remove the access control entry and check for template-based persistence.

4. Assume broad secret exposure and rotate credentials accordingly.

5. Rebuild the source host and investigate how the right was obtained.


### The Transferable Lesson

Capability-based privilege is easy to miss in a membership-only audit. The right to replicate is the clearest example: it is a single entry with domain-wide consequence. Audit by effect and keep the inventory of privileged capability current.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Unexpected ACE

Setup. A synthetic user is granted replication rights on the domain root. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Observe the directory change event and review the domain root ACL. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. A single entry grants capability equivalent to a domain controller identity. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Replication Ticket

Setup. A replication request is made from a lab workstation. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Review event 4769 and compare the client address with the domain controller inventory. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The source address is the strongest single signal. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Relationship Map

Setup. BloodHound Community Edition is run against the lab domain. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Find a path from a controlled group to a principal with replication rights. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Indirect paths appear that a direct ACL view did not reveal. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Cleanup Order

Setup. A malicious replication ACE and exposed credentials both exist. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Remove the ACE first, then rotate credentials and confirm the request fails. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Rotating first would let the attacker replicate the new secrets. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for replication rights, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## References

- [MS-ADTS: Active Directory Technical Specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [MS-DRSR: Directory Replication Service Remote Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-drsr/) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Replicating Directory Changes right](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Audit Directory Service Changes](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-directory-service-changes) — Microsoft. Accessed 2026-11-27.
- [BloodHound Community Edition](https://bloodhound.specterops.io/) — SpecterOps. Accessed 2026-11-27.
- [MITRE ATT&CK: DCSync T1003.006](https://attack.mitre.org/techniques/T1003/006/) — MITRE. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
