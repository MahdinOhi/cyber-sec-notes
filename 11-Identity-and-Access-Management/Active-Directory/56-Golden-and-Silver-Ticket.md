---
title: Golden and Silver Ticket
module: Identity and Access Management
category: Active Directory - Attacks
difficulty: Advanced
tags:
  - active-directory
  - kerberos
  - credential-access
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 4120
  - MITRE ATT&CK T1558.001
---

# Golden and Silver Ticket

> [!info]+ Key idea
>
> A golden ticket is a forged ticket-granting ticket signed with the `krbtgt` account key. A silver ticket is a forged service ticket signed with a service account key. Both grant access without contacting the Key Distribution Center for the forged ticket.

## Introduction

Kerberos tickets are signed or encrypted with keys derived from account passwords. An attacker who obtains the right key can create a ticket that the receiving service will accept as genuine. This is the basis of golden and silver ticket attacks.

A golden ticket uses the key of the `krbtgt` account, which every domain controller shares. Because the Key Distribution Center trusts tickets signed with that key, a golden ticket grants broad access and can be used to request service tickets.

A silver ticket uses the key of a service account. It grants access only to that service but avoids the KDC entirely, which makes it quieter.

This note covers prerequisites, mechanism, protocol behavior, impact, indicators, detection sources, mitigations, incident response, and a safe lab exercise. It builds on [[30-PAC]], [[27-Ticket-Encryption-and-Session-Keys]], and [[57-DCSync-and-DCShadow]].

> [!warning]+ Authorized lab only
>
> Practice only in an isolated Windows domain with synthetic accounts. Forging tickets in a production domain would be unauthorized access.

## Golden Ticket

### Prerequisites

1. The NT hash or AES key of the `krbtgt` account. This typically comes from a domain controller compromise or a DCSync attack.
2. The domain SID and account information needed to construct the ticket.
3. A tool that can forge a Kerberos ticket with the appropriate PAC.
4. Network access to services in the domain.

### Mechanism and Protocol Behavior

The `krbtgt` account is a special domain account whose password is managed by Windows. Its key is used by all domain controllers to encrypt and sign ticket-granting tickets. If an attacker obtains that key, they can create a ticket-granting ticket that any domain controller will accept.

The forged ticket includes a Privilege Attribute Certificate, abbreviated PAC, that lists the account and its group memberships. Because the attacker controls the PAC, they can insert privileged group memberships. The receiving service trusts the PAC because it is signed with a key it trusts.

```mermaid
flowchart TD
    A["Attacker has krbtgt key"] --> B["Forge TGT with chosen PAC"]
    B --> C["Present TGT to KDC for service tickets"]
    C --> D["KDC accepts TGT as genuine"]
    D --> E["Issue service tickets for any service"]
    E --> F["Attacker accesses domain services"]
```

The diagram shows the attack path. Explain to a learner that the attacker does not break the cryptography; they use the correct key. The KDC behaves normally because the ticket validates.

### Impact

A golden ticket provides broad, persistent access. The attacker can become a domain administrator in the forged PAC without being a member of the group in the directory. Because the ticket can be created with a long lifetime, access can persist. The attack survives password changes for ordinary accounts because the `krbtgt` key is unchanged.

### Indicators

- Event 4768 ticket-granting ticket requests without a corresponding user logon.
- Event 4769 service ticket requests where the ticket-granting ticket was not issued in the normal way.
- Kerberos tickets with unusual or very long lifetimes.
- A PAC containing privileged group SIDs for an account that is not a member of those groups in the directory.
- Logons from a host where the account has no interactive session.
- Encryption types inconsistent with the account's configuration.
- Events with account names that do not match the ticket's client information.

### Detection Sources

1. Domain controller event 4768 for ticket-granting tickets and event 4769 for service tickets, correlated by account and source.
2. Member server event 4624 to see where the ticket was used.
3. Microsoft Defender for Identity or equivalent sensors that detect forged PAC anomalies.
4. Directory group membership compared with PAC contents where the platform allows inspection.
5. Network sensors for Kerberos traffic from hosts that do not normally request tickets.

> [!note]+ Correlation is the key
>
> A golden ticket looks like a valid ticket. Detection focuses on inconsistency: a ticket exists without a normal logon, a lifetime is unusual, or PAC group membership differs from the directory.

### Mitigations

1. Protect the `krbtgt` account key using domain controller hardening and DCSync rights control. See [[51-Domain-Controller-Security]] and [[50-ACLs-and-DCSync-Rights]].
2. Rotate the `krbtgt` password twice after confirmed domain compromise, separated by more than the maximum ticket lifetime. This invalidates existing golden tickets.
3. Enable PAC signature validation where supported.
4. Monitor ticket lifetimes and group membership anomalies.
5. Use Protected Users and authentication policies to restrict privileged ticket use. See [[46-Protected-Users]] and [[47-Authentication-Policies-and-Silos]].
6. Keep domain controllers patched and restrict logon rights.
7. Maintain tiered administration so the `krbtgt` key is never exposed on lower-tier hosts.

> [!important]+ krbtgt rotation is disruptive
>
> The double reset invalidates all existing tickets across the domain. Plan it carefully, separate the two changes by more than the maximum ticket lifetime, and coordinate with service owners. This is a recovery action, not routine maintenance.

### Incident Response

If a golden ticket is suspected, preserve domain controller logs and determine the source of the `krbtgt` key. Identify the forged ticket's lifetime and PAC contents. Purge tickets from affected hosts. Rotate `krbtgt` using the documented double-reset procedure. Review directory changes and DCSync indicators. Rebuild compromised domain controllers from trusted media.

## Silver Ticket

### Prerequisites

1. The NT hash or AES key of a service account. This may come from Kerberoasting, credential dumping on the server, or a directory compromise.
2. The service principal name and realm information.
3. A tool that can forge a service ticket with a PAC.
4. Network access to the target service.

### Mechanism and Protocol Behavior

A silver ticket is a forged service ticket. Unlike a golden ticket, it does not involve the KDC at all. The attacker constructs a ticket encrypted with the service account key and presents it directly to the service. The service decrypts the ticket and accepts the identity in the PAC.

```mermaid
sequenceDiagram
    participant A as Attacker
    participant S as Target service
    A->>S: AP-REQ with forged service ticket
    Note over S: Decrypt with service account key
    Note over S: Accept PAC identity as genuine
    S->>A: Authenticated service session
```

The diagram shows that the KDC is absent from the exchange. Explain to a learner that this makes silver tickets quieter: there is no 4768 or 4769 event for the forged ticket at the KDC. Detection must happen at the service.

### Impact

The attacker gains access to one service as an arbitrary identity. If the service runs on a high-value server, this can lead to remote code execution or data access. The forged PAC can grant administrator rights on the target system.

### Indicators

- Event 4624 on the target server showing a logon with no corresponding ticket request at the domain controller.
- A logon where the account name does not match normal usage on that server.
- Service access from a host that does not normally connect.
- PAC contents that grant privileges inconsistent with directory membership.
- Unusual encryption type for the service ticket.

### Detection Sources

1. Security log on the target server, event 4624 with Kerberos package and source address.
2. Domain controller events 4768 and 4769 to confirm the absence of a matching ticket request.
3. Service-specific logs on the target application.
4. Sysmon process creation on the source host.
5. Correlation between ticket use at the service and ticket issuance at the KDC.

### Mitigations

1. Use Group Managed Service Accounts with strong rotating passwords.
2. Require AES encryption for service tickets to raise the cost of key recovery.
3. Enable PAC signature validation where supported.
4. Restrict local administrator rights on servers.
5. Monitor service logons and correlate with KDC ticket events.
6. Rotate service account credentials after suspected compromise.
7. Keep service accounts in the correct tier. See [[45-Tiered-Administration]].

### Incident Response

Identify the target service and the source host from service logon events. Check whether a matching ticket request exists at the KDC; its absence supports silver ticket use. Determine the service account whose key was compromised and rotate it. Check the target server for further malicious activity. Preserve service and domain controller logs before rotating credentials.

## Comparison

| Property | Golden ticket | Silver ticket |
|---|---|---|
| Key used | `krbtgt` key | Service account key |
| Ticket type | Ticket-granting ticket | Service ticket |
| KDC involvement | Presented to KDC | None |
| Scope | Domain-wide | Single service |
| Detectability | Visible at KDC | Harder to see |
| Recovery | `krbtgt` double reset | Rotate service account |

## Safe Lab Exercise

Use an isolated domain with synthetic accounts and a lab service account. For the golden ticket scenario, first demonstrate a DCSync-style recovery of the `krbtgt` key in the lab, then forge a ticket-granting ticket with a synthetic administrator identity and use it to request a service ticket. Review events 4768 and 4769 and note the inconsistency between the forged ticket and any user logon. For the silver ticket scenario, recover a synthetic service account key, forge a service ticket, and present it directly to a lab service. Confirm that no 4769 event appears for the forged ticket at the KDC but that a 4624 event appears on the service. Rotate the service account and confirm the forged ticket stops working. Record only synthetic values and observed event IDs.

## Summary

Golden and silver tickets are forged Kerberos credentials. Golden tickets use the `krbtgt` key and grant domain-wide access through the KDC. Silver tickets use a service account key and bypass the KDC entirely. Both rely on valid cryptography with a stolen key, so detection depends on anomalies in ticket lifetimes, PAC contents, and correlation between service logons and KDC ticket requests. Protect keys, rotate them after compromise, and monitor for inconsistencies.

## Advanced Operational Detail

Forged tickets are valid cryptography with a stolen key. That is why signature validation alone does not solve the problem. Detection has to look for inconsistency: ticket lifetimes, PAC contents, ticket use without a corresponding issuance, and a host presenting a ticket that does not match its normal identity.

### Detection Engineering Notes

Build detection around observable facts rather than assumptions. The following sources are useful in the isolated lab. For each one, collect a baseline first, then generate the lab activity and confirm the expected record appears. Record the exact event text you observe, because field names differ between Windows versions.

1. Review event 4768 for ticket-granting tickets without a corresponding user logon. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

2. Review event 4769 for service tickets requested from unusual client addresses. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

3. Compare PAC group membership with directory membership where the platform allows inspection. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

4. Alert on tickets with unusually long lifetimes. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

5. Use a licensed identity detection product in production where available; in the lab, rely on event correlation. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.


### Incident Response Playbook

Use this playbook only in the lab. A real incident follows an approved organizational procedure with legal and communications involvement.

1. Preserve domain controller logs and determine the source of the key. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

2. Identify the forged ticket's lifetime and PAC contents. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

3. Purge tickets from affected hosts. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

4. Determine which services were accessed with the forged ticket. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

5. Rotate the affected account or service account key. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

6. Plan a krbtgt double reset if domain-wide compromise is confirmed. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.


### Common Mistakes and Misconceptions

- Assuming a forged ticket is invalid cryptography.

- Treating golden and silver tickets as the same attack.

- Forgetting that silver tickets bypass the KDC and leave no 4769 event there.

- Rotating krbtgt once and expecting existing tickets to be invalidated.

- Ignoring service account key protection because service accounts seem low value.

- Deploying the double reset without service owner coordination.


### Additional Lab Exercises

#### Exercise 1

Forge a lab golden ticket after recovering the krbtgt key in the lab and review the resulting event inconsistency. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 2

Forge a silver ticket and confirm that no matching 4769 event appears at the KDC. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 3

Rotate a synthetic service account key and confirm a previously forged silver ticket stops working. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.


### Closing Perspective

The technique described in this note is one step in a chain. An attacker needs discovery, access, and a path to the target. Removing any one step breaks the chain. Defensive work is therefore layered: reduce what a low-privilege account can learn, protect credentials on endpoints, restrict where privileged identities can be used, and monitor for the anomalies that remain. Practice the entire chain in the lab so that the defensive controls are understood in context rather than as isolated settings.

## Consolidating Ticket Forgery

To finish this topic, consolidate what has been covered into a reusable mental model for golden and silver tickets. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. A golden ticket is a forged ticket-granting ticket signed with the krbtgt key.

2. A silver ticket is a forged service ticket signed with a service account key.

3. Both use valid cryptography with a stolen key.

4. Golden tickets are presented to the KDC; silver tickets bypass it.

5. Detection relies on inconsistency in lifetimes, PAC contents, and ticket use.

6. Recovery differs: krbtgt double reset versus service account rotation.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Review event 4768 for tickets without matching user logons.

2. Review event 4769 for unusual client addresses and service names.

3. Compare PAC group membership with directory membership where possible.

4. Alert on unusually long ticket lifetimes.

5. Check service accounts for strong rotating passwords.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Preserve domain controller and service logs.

2. Determine which key was compromised and which services were accessed.

3. Purge tickets from affected hosts.

4. Rotate the affected key and plan a krbtgt double reset if needed.

5. Rebuild compromised hosts from trusted media.


### The Transferable Lesson

Forged tickets demonstrate that valid cryptography is not the same as trustworthy identity. When the signing key is stolen, the system accepts a false identity as genuine. Defenses focus on protecting keys, limiting ticket lifetime, and finding inconsistencies between ticket contents and directory reality.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Golden Ticket

Setup. The krbtgt key is obtained in the lab. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Forge a ticket-granting ticket with a privileged PAC and request a service ticket. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The KDC accepts the forged ticket because the key is valid. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Silver Ticket

Setup. A service account key is obtained. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Forge a service ticket and present it directly to the service. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. No KDC event records the forged ticket, which makes service-side detection essential. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Key Rotation

Setup. The service account key is rotated. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Present the old forged ticket and confirm it fails. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Rotating the key invalidates tickets signed with it. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: PAC Comparison

Setup. A forged ticket contains privileged group SIDs. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Compare PAC contents with directory membership where the platform allows. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The inconsistency is the detection signal. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for ticket forgery, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## References

- [RFC 4120: The Kerberos Network Authentication Service](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.
- [MITRE ATT&CK: Golden Ticket T1558.001](https://attack.mitre.org/techniques/T1558/001/) — MITRE. Accessed 2026-11-27.
- [MITRE ATT&CK: Silver Ticket T1558.002](https://attack.mitre.org/techniques/T1558/002/) — MITRE. Accessed 2026-11-27.
- [Microsoft: krbtgt account](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/krbtgt-account-password-reset-scripts) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Kerberos authentication events](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-kerberos-authentication-service) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Group Managed Service Accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts-overview) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
