---
title: NTLM Relay
module: Identity and Access Management
category: Active Directory - Attacks
difficulty: Advanced
tags:
  - active-directory
  - ntlm
  - adversary-in-the-middle
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-NLMP
  - MITRE ATT&CK T1557
---

# NTLM Relay

> [!info]+ Key idea
>
> NTLM relay forwards a victim's challenge-response messages to a target server, so the attacker gains an authenticated session without knowing the password or hash. The attack succeeds because NTLM does not authenticate the server by default.

## Introduction

NTLM relay is an adversary-in-the-middle technique. The attacker induces a victim to authenticate to the attacker's machine, then forwards the messages to a real target such as a file server or a domain controller. The target accepts the exchange as if the victim had connected directly.

This attack is distinct from Pass-the-Hash. In relay, the attacker never obtains the hash. They only forward messages while the victim is connected. This makes relay effective even against strong passwords and even when credential storage is well protected.

This note covers prerequisites, mechanism, protocol behavior, impact, indicators, detection sources, mitigations, incident response, and a safe lab exercise. It builds on [[36-NTLM-Fundamentals]] and [[38-NTLM-Relay-and-Pass-the-Hash]].

> [!warning]+ Authorized lab only
>
> Practice only inside an isolated Windows domain that you own. Never poison name resolution or relay credentials on a production network.

## Prerequisites

1. A position to intercept or induce authentication. Lab examples include LLMNR and NetBIOS-NS poisoning, or an application that can be forced to use integrated authentication.
2. A victim account with rights on a target system.
3. A target that accepts NTLM and lacks protections such as SMB signing or Extended Protection for Authentication.
4. A tool that can receive and forward NTLM messages.

## Mechanism and Protocol Behavior

NTLM consists of Type 1 Negotiate, Type 2 Challenge, and Type 3 Authenticate. The attacker acts as a man in the middle and relays all three.

1. The victim is induced to authenticate to the attacker. Common triggers in a lab include accessing a file path with a name that resolves to the attacker machine.
2. The victim sends Type 1 to the attacker.
3. The attacker opens a connection to the target and forwards Type 1.
4. The target replies with Type 2, which contains a challenge.
5. The attacker forwards that exact challenge to the victim.
6. The victim computes the Type 3 response from its password-derived secret and the challenge, and sends it to the attacker.
7. The attacker forwards Type 3 to the target.
8. The target validates the response and creates a session for the victim account.

```mermaid
sequenceDiagram
    participant V as Victim
    participant A as Attacker
    participant T as Target
    V->>A: Type 1 Negotiate
    A->>T: Forward Type 1
    T->>A: Type 2 Challenge
    A->>V: Forward same challenge
    Note over V: Compute response using secret
    V->>A: Type 3 Authenticate
    A->>T: Forward Type 3
    Note over T: Session created as victim
```

The diagram shows the full relay chain. Explain to a learner that the victim never talks to the target directly, and the target cannot tell that a relay occurred.

### Why It Works

The core weakness is that the client does not authenticate the server. The Type 3 response proves knowledge of the password to whoever holds the matching challenge, but it does not prove that the responder is talking to the intended server. An attacker who can forward the challenge and the response completes the exchange.

## Target Protocols

Relay is not limited to file sharing. Any protocol that carries NTLM can be a target.

- SMB: relay to a file server to access shares, or to trigger administrative operations.
- HTTP: relay to web applications using Windows integrated authentication.
- LDAP and LDAPS: relay to a domain controller to perform directory operations such as creating a user or adding a group member. This is the most dangerous variant because it can lead to domain compromise.
- Other application protocols that carry NTLMSSP.

```mermaid
flowchart TD
    A["Captured NTLM exchange"] --> B["Relay to SMB file server"]
    A --> C["Relay to HTTP application"]
    A --> D["Relay to LDAP on DC"]
    D --> E["Create user or change group"]
    E --> F["Domain-wide compromise path"]
    B --> G["File and share access"]
    C --> H["Application session as victim"]
```

This AD attack path diagram shows why LDAP relay is prioritized. The same captured exchange can reach multiple targets, but the LDAP path can change directory state and lead to domain-wide compromise. Explain each branch in the text so a beginner follows the consequence.

## Impact

The impact depends on the target and the victim's rights.

- File and share access, including reading or writing sensitive data.
- Remote code execution through administrative SMB operations.
- Application access as the victim user.
- Directory modification through LDAP, which can create accounts, add privileged group members, or change access control entries.

LDAP relay is especially severe because the attacker can grant themselves rights that persist beyond the relayed session.

## Indicators

- LLMNR or NetBIOS-NS responses from a host that is not the legitimate name owner.
- A victim workstation authenticating to an unexpected host, visible in event 4624 on that host or in network logs.
- A source host authenticating to multiple targets in quick succession.
- NTLM logons on a server from a client address that does not match the expected user location.
- Domain controller events showing directory changes from a host that does not normally perform administration.
- New accounts or group memberships created shortly after an NTLM event.
- SMB session setup traffic with NTLM from an address that is not a known workstation.

## Detection Sources

1. Domain controller Security log: events 4624, 4625, 4776, and directory change events such as 5136, 4720, and 4732.
2. Microsoft-Windows-NTLM/Operational events 8001 through 8004.
3. Windows Security log on member servers for NTLM logons from unexpected source addresses.
4. Network monitoring for LLMNR and NetBIOS-NS responses, NTLMSSP flags, and relay tools.
5. Sysmon event 3 for network connections from unexpected processes.
6. DNS and DHCP logs to identify a host answering name resolution requests it should not answer.

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-NTLM/Operational' -MaxEvents 50 |
  Where-Object { $_.Message -match 'SyntheticVictim' } |
  Select-Object TimeCreated, Id, Message
```

Purpose: find NTLM audit events for a synthetic victim in the lab. Prerequisites: NTLM audit policy enabled on a lab domain controller. Expected output: event records with source workstation and account. Error handling: if the log is empty, enable NTLM auditing. Limitation: the operational log shows inbound authentications on the domain controller, not every member server relay; collect from multiple hosts.

## Mitigations

1. Enable SMB signing on all servers and require it on domain controllers. This breaks most SMB relay paths.
2. Enable LDAPS and Extended Protection for Authentication with channel binding on domain controllers. This breaks LDAP relay.
3. Disable LLMNR and NetBIOS name resolution where not required, or restrict them after an inventory.
4. Enable NTLM auditing and then restrict NTLM using policy, starting in audit mode.
5. Apply the `Network security: LAN Manager authentication level` setting to require NTLMv2 and refuse LM and NTLM. See [[37-NTLMv1-and-NTLMv2]].
6. Remove local administrator rights from ordinary users.
7. Use tiered administration so a relayed identity has limited reach. See [[45-Tiered-Administration]].
8. Segment networks so workstations cannot reach sensitive management interfaces directly.

> [!important]+ Signing first
>
> If you can deploy one control, deploy SMB signing. It is broadly supported and breaks the most common relay path. Pair it with LDAP channel binding for domain controller protection.

## Incident Response

1. Identify the victim account, the attacker host, and the target from NTLM audit events and logon events.
2. Determine which protocol was relayed and what actions were performed.
3. Check for directory changes if LDAP relay is suspected.
4. Preserve NTLM operational logs, Security logs, and network captures.
5. Isolate the attacker host after preserving volatile data.
6. Rotate the victim account password because the exchange may have been captured for later use.
7. Remove any accounts or permissions created through LDAP relay.
8. Investigate how the attacker gained the man-in-the-middle position, often name resolution poisoning.

## Safe Lab Exercise

Use an isolated domain with a synthetic victim, a lab member server, and an attacker machine.

1. Leave SMB signing disabled on the member server. On the attacker machine, use a name resolution poisoning tool scoped to the lab network so the victim resolves a server name to the attacker.
2. Cause the victim to access a path using the poisoned name.
3. Observe the relayed session on the member server and confirm event 4624 shows the synthetic victim account from the attacker address.
4. Enable SMB signing on the member server, repeat, and confirm the relay no longer yields a usable session.
5. In a separate scenario, relay to LDAP on the lab domain controller before and after enabling LDAPS with channel binding, and compare results.
6. Write a detection query that correlates NTLM audit source addresses with known workstation names.

Record only synthetic names and event IDs. Mark command output as illustrative and `NOT_TESTED` unless you executed it. Never capture production traffic.

## Summary

NTLM relay forwards the three NTLM messages between a victim and a target. It works because NTLM does not authenticate the server. Targets include SMB, HTTP, and LDAP, with LDAP relay presenting the greatest risk of domain compromise. Detection relies on NTLM audit events, logon events from unexpected sources, and network monitoring for name resolution poisoning. SMB signing and LDAP channel binding are the strongest mitigations.

## Advanced Operational Detail

Relay is a live attack. The attacker must keep both connections open and forward the challenge unchanged. That constraint creates detectable structure: one victim host authenticates, and a different host appears at the target. Name resolution poisoning often precedes the authentication, which gives a second detection opportunity.

### Detection Engineering Notes

Build detection around observable facts rather than assumptions. The following sources are useful in the isolated lab. For each one, collect a baseline first, then generate the lab activity and confirm the expected record appears. Record the exact event text you observe, because field names differ between Windows versions.

1. Monitor LLMNR and NetBIOS-NS responses from hosts that do not own the name. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

2. Review NTLM operational events on domain controllers for unusual source workstations. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

3. Review event 4624 on member servers for NTLM logons from unexpected addresses. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

4. Collect DNS and DHCP logs to identify a host answering name resolution requests. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

5. Collect network captures in the lab to verify that the challenge is forwarded unchanged. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.


### Incident Response Playbook

Use this playbook only in the lab. A real incident follows an approved organizational procedure with legal and communications involvement.

1. Identify the victim account, attacker host, and target from NTLM audit events. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

2. Determine which protocol was relayed and what actions were performed. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

3. Check for directory changes if LDAP relay is suspected. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

4. Preserve NTLM logs, Security logs, and network captures. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

5. Isolate the attacker host after preserving volatile data. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

6. Rotate the victim password and remove any accounts created through LDAP relay. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.


### Common Mistakes and Misconceptions

- Believing NTLMv2 alone stops relay.

- Assuming the victim must have a weak password.

- Ignoring LDAP relay because file sharing is the more familiar target.

- Enabling signing only on domain controllers and leaving member servers exposed.

- Treating name resolution poisoning as a nuisance rather than an attack precursor.

- Capturing production traffic to demonstrate the technique.


### Additional Lab Exercises

#### Exercise 1

Relay to a lab member server with signing disabled, then enable signing and confirm the session fails. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 2

Relay to LDAP on a lab domain controller before and after channel binding configuration, and compare results. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 3

Write a query that correlates new group membership with preceding NTLM events from an unexpected source. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.


### Closing Perspective

The technique described in this note is one step in a chain. An attacker needs discovery, access, and a path to the target. Removing any one step breaks the chain. Defensive work is therefore layered: reduce what a low-privilege account can learn, protect credentials on endpoints, restrict where privileged identities can be used, and monitor for the anomalies that remain. Practice the entire chain in the lab so that the defensive controls are understood in context rather than as isolated settings.

## Consolidating Relay Defense

To finish this topic, consolidate what has been covered into a reusable mental model for NTLM relay. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. Relay works because NTLM does not authenticate the server by default.

2. The attacker forwards the challenge unchanged so the victim's response validates at the target.

3. Targets include SMB, HTTP, LDAP, and other NTLM-carrying protocols.

4. SMB signing breaks most SMB relay paths.

5. LDAP channel binding and Extended Protection break LDAP relay.

6. Name resolution poisoning is a common precursor and a detection opportunity.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Monitor LLMNR and NetBIOS-NS responses from unexpected hosts.

2. Review NTLM operational events for unusual source workstations.

3. Review event 4624 on servers for NTLM from unexpected addresses.

4. Collect DNS and DHCP logs to identify rogue responders.

5. Verify in Wireshark that the relayed challenge matches both legs.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Identify the victim, attacker host, and target from NTLM and logon events.

2. Check for directory changes if LDAP relay was used.

3. Preserve captures and logs before isolating the attacker host.

4. Rotate the victim account password and remove created accounts or permissions.

5. Enable signing and channel binding to prevent recurrence.


### The Transferable Lesson

Relay is a live attack that turns a protocol weakness into an authenticated session. The defender's strongest controls are protocol-level: signing and channel binding. Detection adds context by watching the name resolution and authentication pattern that precedes the session.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: SMB Relay Success

Setup. A member server has SMB signing disabled. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Relay a synthetic victim authentication and confirm a session appears as the victim. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The target cannot distinguish the relayed session from a direct connection. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Signing Stops It

Setup. SMB signing is enabled on that server. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Repeat the relay and confirm no usable session is created. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Signing breaks the attack at the protocol level. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: LDAP Relay Path

Setup. A lab domain controller accepts LDAP without channel binding. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Relay to LDAP and observe a directory change, then enable channel binding and repeat. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The most damaging relay path is stopped by channel binding. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Poisoning Indicator

Setup. Name resolution poisoning is performed in the lab. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Collect DNS logs and NTLM events and identify the rogue responder. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The precursor is detectable before the relay completes. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for NTLM relay, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## Final Consolidation

Relay attacks exploit a missing property rather than a bug. NTLM does not prove to the client that the server is the intended one. Everything else follows from that gap. An attacker who can influence authentication can forward it to a target of their choosing.

Defense therefore has a clear priority order. Signing and channel binding close the protocol gap directly. Name resolution hygiene reduces the opportunities to become the middle party. Auditing and correlation reveal the attempts that still occur. Removing NTLM where possible eliminates the attack surface entirely.

When reviewing an incident, reconstruct both legs of the exchange. The victim leg shows an authentication to an unexpected name. The target leg shows a logon from an unexpected source. Joining those two records with time is what turns suspicious events into a confirmed relay path.

## References

- [MS-NLMP: NT LAN Manager (NTLM) Authentication Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-nlmp/) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Adversary-in-the-Middle T1557](https://attack.mitre.org/techniques/T1557/) — MITRE. Accessed 2026-11-27.
- [Microsoft: SMB signing](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Extended Protection for Authentication](https://learn.microsoft.com/en-us/windows-server/security/windows-authentication/extended-protection-for-authentication-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Auditing NTLM Authentication](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-ntlm-authentication) — Microsoft. Accessed 2026-11-27.
- [Microsoft: LDAP channel binding](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/ldap-channel-binding) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
