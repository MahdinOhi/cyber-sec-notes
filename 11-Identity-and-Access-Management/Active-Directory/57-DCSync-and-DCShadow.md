---
title: DCSync and DCShadow
module: Identity and Access Management
category: Active Directory - Attacks
difficulty: Advanced
tags:
  - active-directory
  - replication
  - credential-access
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-DRSR
  - MITRE ATT&CK T1003.006
---

# DCSync and DCShadow

> [!info]+ Key idea
>
> DCSync requests directory secrets by impersonating a replication partner, while DCShadow registers a rogue domain controller to push malicious changes into the directory. One reads secrets; the other writes changes.

## Introduction

Domain controllers replicate with each other using the Directory Replication Service remote protocol, abbreviated DRS. Two attacks abuse this trust relationship. DCSync asks a domain controller to replicate secrets to an attacker-controlled principal. DCShadow registers a fake domain controller so that an attacker can push changes into the directory as a legitimate replication partner.

Both attacks require high privileges, but they can be reached through delegated rights or compromised accounts. Both are powerful and stealthy because the domain controller sees a replication operation, which is normal behavior between domain controllers.

This note covers prerequisites, mechanism, protocol behavior, impact, indicators, detection sources, mitigations, incident response, and a safe lab exercise. It builds on [[50-ACLs-and-DCSync-Rights]], [[51-Domain-Controller-Security]], and [[13-Replication]].

> [!warning]+ Authorized lab only
>
> Practice only in an isolated Windows domain with synthetic accounts. Never attempt replication attacks against a production forest.

## DCSync

### Prerequisites

1. A principal with the replication rights `DS-Replication-Get-Changes` and `DS-Replication-Get-Changes-All` on the domain root, or membership in a group that has them. Legitimate holders include domain controllers.
2. Network access to a domain controller replication endpoint.
3. A tool that can speak the DRS protocol and request secrets.
4. A source host from which the request appears to come.

### Mechanism and Protocol Behavior

A domain controller answers replication requests from other domain controllers. It checks the caller's rights in the directory ACL. If the caller holds the replication rights, the domain controller returns the requested attributes, including password hashes for accounts in the naming context.

The attacker does not need to log on to the domain controller. They send a replication request that looks like a normal domain controller request. The domain controller validates the rights and returns the data.

```mermaid
sequenceDiagram
    participant A as Attacker host
    participant D as Domain controller
    A->>D: DRS replication request for naming context
    Note over D: Check replication rights in ACL
    D->>A: Replicated data including secrets
    Note over A: Extract account hashes offline
```

The diagram shows the protocol behavior. Explain to a learner that the domain controller is not malfunctioning; it is answering a legitimate replication request from a principal the ACL allows.

### Impact

DCSync can expose secrets for every account in the domain, including the `krbtgt` account. With those secrets, an attacker can forge golden tickets, perform Pass-the-Hash, or authenticate as any account. This is effectively domain compromise.

### Indicators

- A service ticket request for the directory replication service from a host that is not a domain controller.
- Network connections to a domain controller replication port from a workstation or unexpected server.
- Event 4769 for replication-related service names from unusual client addresses.
- Replication events from source hosts not in the domain controller list.
- Unexpected accounts with replication rights in the domain root ACL.
- Directory change event 5136 when a replication ACE is added.

### Detection Sources

1. Domain controller Security log event 4769 for replication service tickets, with client address.
2. Directory replication events and logs on domain controllers.
3. Network monitoring of replication endpoints, comparing source addresses with the known domain controller inventory.
4. ACL review of the domain root using PowerShell or BloodHound Community Edition in the lab.
5. Sysmon event 3 on the suspected source host for connections to domain controller ports.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4769} -MaxEvents 200 |
  Where-Object { $_.Message -match 'LDAP' } |
  Select-Object TimeCreated, Id, Message
```

Purpose: list service ticket events mentioning LDAP on a lab domain controller. Prerequisites: audit logon events enabled. Expected output: event records with service names and client addresses. Compare addresses against the known domain controller list. Limitation: the event may not identify replication directly; correlate with network data. Establish a baseline first.

### Mitigations

1. Audit the domain root ACL and remove unexpected replication rights. See [[50-ACLs-and-DCSync-Rights]].
2. Restrict network access to replication endpoints to known domain controllers.
3. Protect privileged groups with AdminSDHolder controls. See [[49-AdminSDHolder-and-Security-Descriptors]].
4. Use tiered administration so replication-capable identities exist only at tier 0.
5. Monitor replication service ticket requests and network flows.
6. Keep domain controllers patched and restrict logon rights.
7. Rotate `krbtgt` with the documented double reset if domain compromise is confirmed.

### Incident Response

1. Preserve domain controller logs and network connection records.
2. Identify the principal and source host from replication service ticket events.
3. Remove any malicious replication ACE from the domain root.
4. Check AdminSDHolder and other protected objects for persistence.
5. Determine which account secrets were exposed; assume all domain secrets may be exposed.
6. Rotate exposed credentials, including a planned `krbtgt` double reset.
7. Rebuild the source host and investigate how the principal gained replication rights.

## DCShadow

### Prerequisites

1. Administrative rights in the domain, typically domain administrator or equivalent.
2. A host that can register as a domain controller through directory changes.
3. A tool that can host the replication endpoints and push changes.
4. Network reachability to other domain controllers for replication.

### Mechanism and Protocol Behavior

DCShadow registers a computer object as a domain controller by modifying its account attributes and the domain controller list. It then advertises itself as a replication partner. Other domain controllers accept replication from it because it appears to be a legitimate domain controller.

The attacker uses this position to push changes into the directory. Changes can include modifying account attributes, adding group members, or altering access control entries. Because the changes arrive through replication, they appear to come from a domain controller rather than from the account that made them.

```mermaid
flowchart TD
    A["Attacker with admin rights"] --> B["Register rogue DC in directory"]
    B --> C["Advertise replication endpoints"]
    C --> D["Push crafted directory changes"]
    D --> E["Other DCs accept changes as replication"]
    E --> F["Malicious state spreads in directory"]
```

The diagram shows the write path. Explain to a learner that DCSync reads secrets through replication, while DCShadow writes changes through replication. Both abuse the trust placed in domain controllers.

### Impact

DCShadow can modify directory state while making the change appear to originate from replication. This can hide the true source of a change and complicate forensics. Attackers use it for persistence, such as adding accounts or modifying group memberships, and for altering attributes that support further attacks.

### Indicators

- A new domain controller computer object created without an approved change.
- Changes to the `userAccountControl` flags or `serverReferenceBL` attributes of a computer object to mark it as a domain controller.
- Replication events involving a source not in the approved domain controller inventory.
- New or unusual service principal names on a computer object.
- Directory changes attributed to a domain controller that does not match the actual administrative action.
- Network replication traffic from a host that is not a known domain controller.

### Detection Sources

1. Directory service change events 5136 for computer object attributes and domain controller list changes.
2. Event 4741 for computer account creation.
3. Replication metadata and logs showing unexpected source servers.
4. Network monitoring of replication endpoints.
5. Inventory comparison between the Domain Controllers group and the approved domain controller list.

```powershell
Get-ADGroupMember -Identity 'Domain Controllers' -Recursive |
  Select-Object Name, DNSHostName
```

Purpose: list the lab domain controller group members. Prerequisites: domain read rights. Expected output: a table of computer accounts. Compare with the approved inventory. Any unexpected computer object is a potential DCShadow artifact. Limitation: a compromised legitimate domain controller will not appear as unexpected; correlate with replication logs.

### Mitigations

1. Monitor creation of computer objects and changes to domain controller attributes.
2. Alert on new domain controllers and require an approval process.
3. Restrict administrative rights that permit registering a domain controller. See [[44-Domain-Administrator-Security]].
4. Use tiered administration and Protected Users for privileged accounts.
5. Monitor replication endpoints and compare sources with the approved inventory.
6. Review privileged group membership and directory change events centrally.

### Incident Response

1. Identify the rogue computer object and the account that created or modified it.
2. Determine which changes were pushed through replication.
3. Remove the rogue domain controller registration and any accounts or permissions it created.
4. Replicate the cleanup to all domain controllers and verify consistency.
5. Investigate the source host and the account used.
6. Rotate credentials for any account modified through the rogue replication.

## Comparison

| Property | DCSync | DCShadow |
|---|---|---|
| Direction | Read secrets | Write directory changes |
| Requires | Replication rights | Administrative rights |
| Domain controller role | Legitimate DC answers attacker | Rogue DC pushes to legitimate DCs |
| Main signal | Replication ticket from odd host | Unexpected domain controller object |

## Safe Lab Exercise

Use an isolated domain with synthetic accounts. For DCSync, grant a synthetic user replication rights on the domain root, request secrets from a lab workstation using an appropriate tool, and review event 4769 on the domain controller. Remove the rights and confirm the request fails. For DCShadow, use an appropriately privileged synthetic account in the lab to register a rogue domain controller computer object and push a harmless attribute change, then review events 4741 and 5136 and replication metadata. Remove the rogue object and confirm the attribute change is reverted or cleaned up. Use only synthetic identities and keep all outputs inside the lab.

## Summary

DCSync reads directory secrets by abusing replication rights; DCShadow writes directory changes by registering as a rogue domain controller. Both exploit the trust between domain controllers. DCSync is detected through replication service tickets from unexpected hosts and ACL review. DCShadow is detected through unexpected domain controller objects and directory change events. Restrict replication rights, monitor replication traffic, and protect privileged accounts.

## Advanced Operational Detail

These two attacks sit at opposite ends of replication. One reads secrets; the other writes changes. Both depend on the trust that domain controllers extend to replication partners. Defensive work focuses on the ACLs that grant replication rights and on the inventory of hosts allowed to act as domain controllers.

### Detection Engineering Notes

Build detection around observable facts rather than assumptions. The following sources are useful in the isolated lab. For each one, collect a baseline first, then generate the lab activity and confirm the expected record appears. Record the exact event text you observe, because field names differ between Windows versions.

1. Review event 4769 for replication service tickets from hosts that are not domain controllers. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

2. Monitor event 5136 for changes to computer objects and the domain controller list. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

3. Collect network flows to domain controller replication endpoints. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

4. Review the domain root ACL for unexpected replication rights. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

5. Compare the Domain Controllers group with the approved inventory. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.


### Incident Response Playbook

Use this playbook only in the lab. A real incident follows an approved organizational procedure with legal and communications involvement.

1. Preserve domain controller logs and network connection records. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

2. Identify the principal and source host from replication service tickets. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

3. Remove malicious replication rights and rogue domain controller registrations. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

4. Determine what directory changes were pushed through rogue replication. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

5. Assume broad secret exposure for DCSync and rotate accordingly. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

6. Rebuild the source host and investigate how the rights were obtained. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.


### Common Mistakes and Misconceptions

- Treating replication traffic as always legitimate because it comes from a domain controller.

- Auditing only group membership and missing replication ACEs.

- Cleaning individual accounts before removing a malicious replication right.

- Ignoring unexpected computer objects because they look like servers.

- Forgetting that DCShadow changes appear to originate from replication.

- Running relationship-mapping collectors outside the lab.


### Additional Lab Exercises

#### Exercise 1

Grant replication rights to a synthetic user, request secrets, and review event 4769 on the lab domain controller. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 2

Register a rogue domain controller in the lab and observe directory change events for the computer object. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 3

Remove the rogue registration and the replication right, then confirm both attacks fail. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.


### Closing Perspective

The technique described in this note is one step in a chain. An attacker needs discovery, access, and a path to the target. Removing any one step breaks the chain. Defensive work is therefore layered: reduce what a low-privilege account can learn, protect credentials on endpoints, restrict where privileged identities can be used, and monitor for the anomalies that remain. Practice the entire chain in the lab so that the defensive controls are understood in context rather than as isolated settings.

## Consolidating Replication Abuse

To finish this topic, consolidate what has been covered into a reusable mental model for DCSync and DCShadow. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. DCSync reads secrets by abusing replication rights on the domain root.

2. DCShadow writes directory changes by registering a rogue domain controller.

3. Both exploit the trust between domain controllers.

4. Legitimate replication rights should be few and inventoried.

5. Unexpected computer objects are a key DCShadow indicator.

6. Cleanup order matters: remove rights and rogue registrations before rotating secrets.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Review event 4769 for replication tickets from non-domain-controller hosts.

2. Monitor event 5136 for computer object attribute changes.

3. Compare the Domain Controllers group with the approved inventory.

4. Collect network flows to replication endpoints.

5. Review relationship maps for principals with replication rights.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Preserve logs and identify the principal and source host.

2. Remove malicious replication rights and rogue domain controller registrations.

3. Determine what changes were pushed through rogue replication.

4. Assume broad secret exposure for DCSync and rotate credentials.

5. Rebuild the source host and investigate the root cause.


### The Transferable Lesson

Replication is a privileged channel by design. Attacks against it do not break the protocol; they abuse the authorization that makes replication possible. Audit the authorization, inventory the participants, and monitor the channel.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Read Path

Setup. A synthetic user has replication rights on the domain root. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Request secrets from a lab workstation and review event 4769. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The domain controller answers a legitimate-looking replication request. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Remove the Right

Setup. The replication ACE is removed. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Repeat the request and confirm denial. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Authorization, not host hardening, is the decisive control. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Write Path

Setup. A rogue domain controller is registered in the lab. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Push a harmless directory change and review events 4741 and 5136. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The change appears to originate from replication. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Inventory Check

Setup. The Domain Controllers group is compared with the approved list. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Identify the rogue computer object and remove it, then verify replication state. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Inventory comparison is a simple and effective detection. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for replication abuse, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## Final Consolidation

Replication is a privileged channel by design. DCSync abuses the read side to obtain secrets; DCShadow abuses the write side to push malicious changes. Neither attack breaks the protocol. They use the authorization that legitimate domain controllers rely on.

Defensive work therefore focuses on authorization and inventory. Keep the set of principals with replication rights small and reviewed. Keep the set of hosts allowed to act as domain controllers equally small. Monitor changes to both sets with directory events and network telemetry.

When an incident occurs, remove the malicious right or rogue registration before rotating secrets. Cleaning credentials first leaves the attacker able to replicate the new values. Preserve logs, identify the source host, and rebuild it from trusted media.

## References

- [MS-DRSR: Directory Replication Service Remote Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-drsr/) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: DCSync T1003.006](https://attack.mitre.org/techniques/T1003/006/) — MITRE. Accessed 2026-11-27.
- [MITRE ATT&CK: DCShadow T1098.005](https://attack.mitre.org/techniques/T1098/005/) — MITRE. Accessed 2026-11-27.
- [Microsoft: Audit Directory Service Changes](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-directory-service-changes) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Active Directory Replication](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/replication/active-directory-replication-and-topology) — Microsoft. Accessed 2026-11-27.
- [BloodHound Community Edition](https://bloodhound.specterops.io/) — SpecterOps. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
