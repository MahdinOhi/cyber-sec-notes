---
title: RBCD and ACL Abuse
module: Identity and Access Management
category: Active Directory - Attacks
difficulty: Advanced
tags:
  - active-directory
  - kerberos
  - access-control
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-ADTS
  - MITRE ATT&CK T1098
---

# RBCD and ACL Abuse

> [!info]+ Key idea
>
> Resource-based constrained delegation lets the target resource decide who may delegate to it. An attacker who can write the target's delegation attribute can impersonate a privileged user to that service.

## Introduction

Resource-based constrained delegation, abbreviated RBCD, is a Kerberos feature that moves delegation control to the resource being accessed. Instead of configuring the front-end service, the administrator configures the target computer account with the list of principals allowed to delegate to it.

This flexibility is useful in cross-domain and service scenarios. It is also dangerous. An attacker who can write the `msDS-AllowedToActOnBehalfOfOtherIdentity` attribute on a target computer can add a principal they control, then obtain a service ticket that impersonates a privileged user to that computer.

This note covers prerequisites, mechanism, protocol behavior, impact, indicators, detection sources, mitigations, incident response, and a safe lab exercise. It builds on [[48-Delegation-Models]] and [[50-ACLs-and-DCSync-Rights]].

> [!warning]+ Authorized lab only
>
> Practice only in an isolated Windows domain with synthetic accounts. Never modify delegation attributes on systems you do not own.

## Prerequisites

1. A principal with write access to the target computer object's `msDS-AllowedToActOnBehalfOfOtherIdentity` attribute, or rights such as `GenericAll` or `WriteDacl` on that object.
2. A service principal name on a principal the attacker controls, often achieved by creating a computer object in the lab.
3. A target service that accepts Kerberos authentication.
4. A user whose identity the attacker wants to impersonate, typically one that can authenticate to the target.

## Mechanism and Protocol Behavior

In RBCD, the target computer's attribute lists principals allowed to act on behalf of other identities. When a front-end service requests a service ticket for the target on behalf of a user, the KDC checks this attribute. If the calling principal is listed, the KDC issues a ticket whose client is the user.

An attacker who can write this attribute adds a principal they control. They then use that principal to request a service ticket for the target as a privileged user. The resulting ticket can be used to access the target service.

```mermaid
sequenceDiagram
    participant A as Attacker-controlled principal
    participant K as KDC
    participant T as Target service
    Note over A: Write RBCD attribute on target
    A->>K: S4U request for target as privileged user
    Note over K: Check RBCD list on target
    K->>A: Service ticket as privileged user
    A->>T: Present ticket
    Note over T: Accept attacker as privileged user
```

The diagram shows the protocol flow. Explain to a learner that the KDC is enforcing the delegation rule stored on the target. If that rule was written by an attacker, the KDC grants the attacker's request.

### ACL Prerequisites

Writing the delegation attribute requires a right on the target computer object. Common paths include the following.

- The attacker owns the target computer object.
- The attacker has `GenericAll` or `WriteDacl` on the target computer object.
- The attacker belongs to a group with these rights through delegation.
- The attacker can create computer objects, which grants control over objects they create.

See [[50-ACLs-and-DCSync-Rights]] for ACL structure and [[48-Delegation-Models]] for the legitimate delegation model.

```mermaid
flowchart TD
    A["Write right on target computer"] --> B["Set RBCD attribute to attacker principal"]
    B --> C["Request service ticket as privileged user"]
    C --> D["Access target service as that user"]
    D --> E["Potential domain compromise if target is DC"]
```

This AD attack path diagram shows why RBCD abuse is high impact when the target is a domain controller. Explain each step in the surrounding text.

## Impact

The attacker gains access to the target service as an impersonated user. If the target is a file server, the attacker accesses files as that user. If the target is a domain controller, the attacker may perform directory operations with domain-wide authority. RBCD abuse can lead to full domain compromise when combined with the right to modify a domain controller's delegation attribute.

## Indicators

- Changes to `msDS-AllowedToActOnBehalfOfOtherIdentity` on computer objects.
- New computer objects created by an unusual account.
- Event 5136 for modifications to computer object attributes.
- Service ticket requests with protocol transition for accounts that do not normally use it.
- Event 4769 entries showing a service ticket for a target where the client name differs from the expected front-end service.
- Logons on the target as a privileged user from an unexpected host.
- A newly created computer object with a service principal name that appears in delegation requests.

### Detection Sources

1. Directory service change events, especially event 5136, on computer objects.
2. Event 4769 for service tickets and event 4768 for the ticket-granting tickets used in the request.
3. Event 4624 on the target service showing impersonated logons.
4. Directory monitoring for new computer objects, event 4741.
5. BloodHound Community Edition in the lab to reveal write rights on computer objects.
6. Sysmon process creation for tools that manipulate delegation attributes.

```powershell
Get-ADComputer -Filter {msDS-AllowedToActOnBehalfOfOtherIdentity -ne $null} `
  -Properties msDS-AllowedToActOnBehalfOfOtherIdentity |
  Select-Object Name, msDS-AllowedToActOnBehalfOfOtherIdentity
```

Purpose: list lab computers with RBCD configured. Prerequisites: domain read rights. Expected output: a table of computer names and binary security descriptor values. Each result should have a documented business reason. Investigate unexpected values and compare them with the approved delegation inventory. Limitation: the attribute contains a binary security descriptor; use appropriate tooling to decode it.

## Mitigations

1. Restrict who can create computer objects in the domain. This removes a common starting point.
2. Review write rights on computer objects, especially `GenericAll` and `WriteDacl`.
3. Monitor changes to `msDS-AllowedToActOnBehalfOfOtherIdentity`.
4. Keep domain controller computer objects under strict tier 0 protection.
5. Use Protected Users for privileged accounts because membership blocks delegation of their credentials. See [[46-Protected-Users]].
6. Use authentication policies and silos to restrict where privileged tickets can be used. See [[47-Authentication-Policies-and-Silos]].
7. Remove unnecessary delegation configurations and prefer constrained delegation where RBCD is not required.
8. Audit privileged group membership and delegated rights regularly.

> [!important]+ Protect computer object ACLs
>
> Computer objects are often overlooked in delegation reviews. A write right on a single domain controller computer object can become a domain-wide compromise path through RBCD.

## Incident Response

1. Identify the target computer and the principal added to the RBCD attribute.
2. Preserve directory change logs and the current attribute value.
3. Determine which user identities were impersonated and which services were accessed.
4. Remove the attacker principal from the delegation attribute and restore the approved value.
5. Disable or delete the attacker-controlled computer object used as the delegating principal.
6. Rotate credentials for impersonated privileged accounts.
7. Investigate how the attacker gained write access to the target object.
8. Check other computer objects for similar changes.

## Safe Lab Exercise

Use an isolated domain with synthetic accounts. Create a synthetic computer object with a service principal name to act as the attacker-controlled principal. Grant a synthetic user `GenericWrite` on a target lab computer object. Set the `msDS-AllowedToActOnBehalfOfOtherIdentity` attribute on the target to allow the synthetic computer. Request a service ticket for the target as a synthetic privileged user using an appropriate lab tool. Confirm a logon event on the target shows the impersonated identity. Review event 5136 for the attribute change and event 4769 for the service ticket. Remove the attribute and confirm the request is denied. Use only synthetic identities and keep all data inside the lab.

## Summary

RBCD lets a target computer specify which principals may delegate to it. An attacker with write access to a computer object can add a controlled principal and impersonate privileged users to that service. The impact is severe when the target is a domain controller. Defenses include restricting computer object creation, reviewing ACLs, monitoring delegation attribute changes, using Protected Users, and applying authentication silos.

## Advanced Operational Detail

Delegation attributes on computer objects are powerful because the KDC trusts them. An audit that checks only group membership will miss a write right that permits changing those attributes. Review computer object ACLs with the same care given to privileged groups.

### Detection Engineering Notes

Build detection around observable facts rather than assumptions. The following sources are useful in the isolated lab. For each one, collect a baseline first, then generate the lab activity and confirm the expected record appears. Record the exact event text you observe, because field names differ between Windows versions.

1. Monitor event 5136 for changes to msDS-AllowedToActOnBehalfOfOtherIdentity. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

2. Review event 4769 for service tickets with protocol transition from unusual hosts. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

3. Review event 4741 for new computer accounts created by unexpected principals. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

4. Collect logon events on the target service for impersonated identities. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

5. Use relationship mapping in the lab to reveal write rights on computer objects. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.


### Incident Response Playbook

Use this playbook only in the lab. A real incident follows an approved organizational procedure with legal and communications involvement.

1. Identify the target computer and the principal added to the delegation attribute. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

2. Preserve directory change logs and the current attribute value. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

3. Determine which identities were impersonated and which services were accessed. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

4. Restore the approved delegation value. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

5. Disable or delete the attacker-controlled principal. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

6. Rotate credentials for impersonated privileged accounts. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.


### Common Mistakes and Misconceptions

- Ignoring computer object ACLs in privilege reviews.

- Assuming only domain controllers matter for RBCD.

- Leaving computer object creation open to a broad group.

- Treating delegation attributes as low-impact configuration.

- Testing only the legitimate delegation path.

- Forgetting Protected Users blocks delegation of its members.


### Additional Lab Exercises

#### Exercise 1

Grant a synthetic user write access to a lab computer object and set the RBCD attribute to a controlled principal. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 2

Request a service ticket as a synthetic privileged user and observe the impersonated logon on the target. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 3

Remove the attribute and confirm the request is denied. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.


### Closing Perspective

The technique described in this note is one step in a chain. An attacker needs discovery, access, and a path to the target. Removing any one step breaks the chain. Defensive work is therefore layered: reduce what a low-privilege account can learn, protect credentials on endpoints, restrict where privileged identities can be used, and monitor for the anomalies that remain. Practice the entire chain in the lab so that the defensive controls are understood in context rather than as isolated settings.

## Consolidating Delegation Attribute Abuse

To finish this topic, consolidate what has been covered into a reusable mental model for RBCD and ACL abuse. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. Resource-based constrained delegation is configured on the target computer object.

2. A principal with write access to that object can add a controlled delegating principal.

3. The KDC then issues a service ticket that impersonates a privileged user to the target.

4. Computer object ACLs are therefore a privilege surface.

5. Protecting privileged accounts from delegation blocks part of the path.

6. Monitoring attribute changes is the primary detection.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Monitor event 5136 for changes to the resource-based delegation attribute.

2. Review event 4769 for protocol transition tickets from unusual hosts.

3. Review event 4741 for new computer accounts created by unexpected principals.

4. Collect logon events on target services for impersonated identities.

5. Use relationship mapping in the lab to find write rights on computer objects.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Identify the target computer and the principal added to the attribute.

2. Preserve directory change logs and the current attribute value.

3. Determine which identities were impersonated and which services were accessed.

4. Restore the approved value and disable the attacker-controlled principal.

5. Rotate credentials for impersonated privileged accounts.


### The Transferable Lesson

Delegation attributes turn an ACL write into authentication as another user. Audits that focus only on group membership will miss the path. Include computer object ACLs, delegation attributes, and Protected Users membership in the same review.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Write Right

Setup. A synthetic user has write access to a lab computer object. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Set the resource-based delegation attribute to a controlled principal. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The KDC will now trust that principal for delegation to the target. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Impersonation

Setup. A service ticket is requested as a synthetic privileged user. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Present it to the target service and review the logon event. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The target accepts the impersonated identity as genuine. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Attribute Monitoring

Setup. Directory auditing is enabled on computer objects. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Find event 5136 for the delegation attribute change. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The change is detectable before impersonation occurs. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Protected Account

Setup. The privileged user is added to Protected Users. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Repeat the impersonation attempt in the lab. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Delegation of the protected credential is blocked. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for delegation attribute abuse, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## Study Questions with Guidance

Question one asks why a write right on a computer object can become domain-wide compromise. The answer is that the resource can be a domain controller, and delegation to it can carry a privileged identity. Question two asks why direct group membership review misses this. The answer is that the capability lives in an attribute on the computer object, not in the user's group list. Question three asks how Protected Users helps. The answer is that it blocks delegation of the protected account's credential, breaking the impersonation step.

For each question, cite the lab evidence. Show the attribute change event, the service ticket request for the target, and the impersonated logon on the service. Then identify the control that breaks the path at each step.

## Reference Checklist

Keep the following artifacts as study evidence. The ACL review showing write access on the computer object. The event 5136 record for the delegation attribute change. The service ticket event for the target. The denial result after removing the attribute. These artifacts describe the full chain from configuration weakness to observed access. Store only synthetic data.

## Final Consolidation

Resource-based constrained delegation turns a write right on a computer object into an authentication path. The KDC trusts the delegation attribute because the resource owner is supposed to control it. An attacker with that write control becomes the resource owner from the KDC's perspective.

Audits must include computer objects. Check who can write the delegation attribute, review all configured values, and monitor changes with directory events. Remove unnecessary write rights and restrict who can create computer objects, because creation grants control over the objects created.

Protected Users blocks delegation of its members, breaking one step of the path. Authentication silos restrict where privileged tickets can be used, breaking another. Combine these with monitoring so the design does not depend on one control.

## Closing Note

RBCD abuse turns a delegation attribute into an impersonation path. Include computer objects in every privilege review, restrict who can create them, and monitor attribute changes. In the lab, the exercise is complete only when the path is demonstrated and then broken by removing the attribute or applying Protected Users.

## References

- [MS-ADTS: Active Directory Technical Specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Resource-Based Constrained Delegation](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/resource-based-constrained-delegation) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Kerberos Constrained Delegation](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/kerberos-constrained-delegation) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Account Manipulation T1098](https://attack.mitre.org/techniques/T1098/) — MITRE. Accessed 2026-11-27.
- [Microsoft: Audit Directory Service Changes](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-directory-service-changes) — Microsoft. Accessed 2026-11-27.
- [BloodHound Community Edition](https://bloodhound.specterops.io/) — SpecterOps. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
