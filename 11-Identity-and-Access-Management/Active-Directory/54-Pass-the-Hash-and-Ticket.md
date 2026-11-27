---
title: Pass-the-Hash and Ticket
module: Identity and Access Management
category: Active Directory - Attacks
difficulty: Advanced
tags:
  - active-directory
  - credential-access
  - kerberos
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MITRE ATT&CK T1550
  - MS-NLMP
---

# Pass-the-Hash and Ticket

> [!info]+ Key idea
>
> Pass-the-Hash reuses a stolen NT hash to authenticate with NTLM, while Pass-the-Ticket reuses a stolen Kerberos ticket. Both bypass the password and let an attacker act as the victim account.

## Introduction

Credential reuse attacks avoid cracking passwords. Instead, they take a credential material directly from one system and use it on another. Pass-the-Hash uses an NT hash. Pass-the-Ticket uses a Kerberos ticket, most often a ticket-granting ticket or a service ticket.

These attacks are central to lateral movement. An attacker who compromises one workstation extracts credential material, then uses it to reach other systems where the account has rights. The process repeats until the attacker reaches a high-value target.

This note covers prerequisites, mechanism, protocol behavior, impact, indicators, detection sources, mitigations, incident response, and a safe lab exercise. It builds on [[38-NTLM-Relay-and-Pass-the-Hash]] and the Kerberos notes [[26-TGT-and-Service-Ticket]] and [[27-Ticket-Encryption-and-Session-Keys]].

> [!warning]+ Authorized lab only
>
> Use only an isolated Windows domain with synthetic accounts. Never reuse credential material on systems you do not own or have written permission to assess.

## Pass-the-Hash

### Prerequisites

1. An NT hash of an account. The hash may come from local credential storage, from a dumped directory database, or from a captured authentication exchange.
2. A target that accepts NTLM authentication.
3. A tool that can construct NTLM messages using the hash.

### Mechanism and Protocol Behavior

An NT hash is derived from the password and is used as the key in NTLM challenge-response. When a client authenticates with NTLM, it receives a server challenge and computes a response from the hash and the challenge. Possession of the hash is therefore enough to produce a valid response.

The attacker supplies the hash to a client tool. The tool performs the normal NTLM three-message exchange. The target sees a valid authentication from the victim account and cannot distinguish it from a legitimate logon.

```mermaid
sequenceDiagram
    participant A as Attacker with hash
    participant T as Target accepting NTLM
    A->>T: Type 1 Negotiate
    T->>A: Type 2 Challenge
    Note over A: Compute response from stolen hash
    A->>T: Type 3 Authenticate
    T->>A: Session as victim account
```

The diagram shows that the target participates in a normal protocol exchange. Nothing in NTLM tells the target that the response came from a stolen hash rather than the real user's machine.

### Impact

An attacker gains access as the account whose hash was stolen. If the account is a local administrator on many machines, the attacker can move across them. If the account is a domain administrator, the attacker gains domain-wide access. Even a low-privilege account can provide a foothold for further discovery.

### Indicators

- NTLM logons from an account that normally uses Kerberos.
- An account authenticating from a host it has never used before.
- Event 4624 with authentication package `NTLM` and a logon type that does not match the user's pattern.
- Sysmon process creation events for tools that accept hash credentials.
- Event ID 10 from Sysmon showing process access to `lsass.exe` shortly before the logon.
- Multiple hosts showing the same account login within a short period.

### Detection Sources

1. Windows Security log events 4624 and 4625. Review authentication package and logon type.
2. Microsoft-Windows-NTLM/Operational events on domain controllers.
3. Sysmon event 10 for LSASS access and event 1 for process creation.
4. Network sensors for NTLMSSP flows from unexpected hosts.
5. Endpoint detection for known credential theft tooling.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} |
  Where-Object { $_.Message -match 'NTLM' -and $_.Message -match 'SyntheticAdmin' } |
  Select-Object TimeCreated, Id, Message -First 20
```

Purpose: find NTLM logons by a synthetic privileged account in the lab. Prerequisites: Security log access and a synthetic account. Expected output: logon events with NTLM package. Error handling: if no events appear, generate a lab logon first. Limitation: message text varies by version; adjust the pattern as needed. Use this as a starting point for a correlation rule, not a complete detection.

### Mitigations

1. Disable NTLM where possible and prefer Kerberos. See [[37-NTLMv1-and-NTLMv2]].
2. Enable Credential Guard and LSA protection to protect hash storage.
3. Restrict local administrator membership across workstations and servers.
4. Use tiered administration so privileged hashes never land on lower-tier machines. See [[45-Tiered-Administration]].
5. Add privileged accounts to Protected Users. See [[46-Protected-Users]].
6. Enable SMB signing and Extended Protection to reduce relay paths.
7. Rotate credentials after suspected theft and investigate the source host.

## Pass-the-Ticket

### Prerequisites

1. A Kerberos ticket, usually a ticket-granting ticket or a service ticket.
2. The corresponding session key in some cases, depending on the tool and ticket type.
3. A target service that accepts Kerberos authentication.
4. Network reachability to the domain controller or service.

### Mechanism and Protocol Behavior

Kerberos tickets are bearer credentials. A valid ticket presented to a service is accepted without the service contacting the user again. If an attacker obtains a ticket and injects it into a logon session, the attacker can present it and be treated as the ticket's owner.

A ticket-granting ticket is more powerful because it can be used to request service tickets for many services. A service ticket is more limited but still grants access to one service as the victim.

```mermaid
flowchart TD
    A["Attacker obtains ticket"] --> B["Inject ticket into logon session"]
    B --> C["Request service ticket or access service"]
    C --> D["Service accepts ticket as victim"]
    D --> E["Attacker accesses resources"]
```

The diagram highlights the bearer nature of tickets. Explain to a learner that the service validates the ticket's cryptography and validity, not the identity of the person presenting it.

### Impact

An attacker gains access as the victim for the lifetime of the ticket. A stolen ticket-granting ticket can produce many service tickets. Because tickets are already encrypted by the KDC, the attacker does not need the password or hash. This makes detection harder than for NTLM reuse.

### Indicators

- Use of a ticket from a source host that does not match the account's normal machine.
- Event 4769 service ticket requests with client addresses that do not match the ticket's original host.
- Event 4624 logons with Kerberos authentication package from unexpected addresses.
- A ticket presented with unusual encryption types or an unusual client name.
- Tools that manipulate tickets, visible through process creation events.
- Discrepancy between the account's logon session and the ticket's client address.

### Detection Sources

1. Domain controller events 4768 and 4769 for ticket requests, including client address.
2. Member server event 4624 with Kerberos package and source address.
3. Sysmon process creation and command line for ticket manipulation tools.
4. Endpoint telemetry for LSASS access or logon session modification.
5. Network sensors for Kerberos traffic from unexpected hosts.

> [!note]+ Tickets are harder to detect than hashes
>
> A Pass-the-Ticket logon looks like a normal Kerberos logon. Focus on context: source host, time, and the account's typical behavior. Correlation is essential.

### Mitigations

1. Protect credentials on endpoints with Credential Guard and LSA protection.
2. Use Protected Users to enforce AES and limit ticket lifetime. See [[46-Protected-Users]].
3. Implement tiered administration to keep high-value tickets off lower-tier hosts.
4. Monitor for LSASS access and ticket manipulation tooling.
5. Purge tickets on suspected hosts and rotate the affected account password.
6. Use authentication policies and silos to restrict where privileged tickets can be used. See [[47-Authentication-Policies-and-Silos]].

### Incident Response

1. Identify the account and the source host from ticket request events.
2. Determine which tickets were issued and which services were accessed.
3. Purge tickets from affected hosts using `klist purge` in the lab.
4. Rotate the affected account password, which invalidates existing tickets after replication.
5. Investigate the source host for credential theft tooling and LSASS access.
6. Review directory changes made with the account.
7. If a privileged ticket-granting ticket was stolen, consider a planned `krbtgt` double reset with domain-wide impact.

## Comparison

| Property | Pass-the-Hash | Pass-the-Ticket |
|---|---|---|
| Credential material | NT hash | Kerberos ticket |
| Protocol | NTLM | Kerberos |
| Needs password | No | No |
| Detection difficulty | Moderate | Higher |
| Main protection | Disable NTLM, Credential Guard | Tiering, Protected Users, short lifetimes |

## Safe Lab Exercise

Use an isolated domain with synthetic accounts. Create a synthetic account with administrative rights on a lab member server. Demonstrate Pass-the-Hash by using a hash obtained from that account in the lab, authenticating to the member server with an appropriate tool, and confirming event 4624 shows NTLM. Next, demonstrate Pass-the-Ticket by exporting a ticket-granting ticket from a lab session and injecting it into another lab session, then accessing a service and reviewing events 4768 and 4769. Purge tickets with `klist purge` and confirm access stops. Rotate the synthetic account password and confirm both attacks fail. Record only synthetic names and event IDs; never export real hashes or tickets.

## Summary

Pass-the-Hash reuses an NT hash in the NTLM exchange. Pass-the-Ticket reuses a Kerberos ticket as a bearer credential. Both avoid the password and enable lateral movement. Pass-the-Hash is easier to detect because NTLM use stands out; Pass-the-Ticket blends into normal Kerberos traffic. Defenses include disabling NTLM, Credential Guard, tiered administration, Protected Users, and context-based detection of logon and ticket events.

## Advanced Operational Detail

Credential reuse attacks sit between theft and access. The hash or ticket was obtained somewhere else, and the reuse event is the observable step. Defenders who look only at the theft may miss the reuse; defenders who look only at the logon may miss the source. Join the two with time and host context.

### Detection Engineering Notes

Build detection around observable facts rather than assumptions. The following sources are useful in the isolated lab. For each one, collect a baseline first, then generate the lab activity and confirm the expected record appears. Record the exact event text you observe, because field names differ between Windows versions.

1. Review event 4624 for NTLM logons by accounts that normally use Kerberos. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

2. Review event 4769 for ticket requests whose client address does not match the account's usual host. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

3. Collect Sysmon event 10 for process access to LSASS on endpoints. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

4. Collect Sysmon event 1 for command lines that reference credential tooling. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

5. Monitor NTLM operational logs on domain controllers for anomalous sources. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.


### Incident Response Playbook

Use this playbook only in the lab. A real incident follows an approved organizational procedure with legal and communications involvement.

1. Identify the account and the source host from logon and ticket events. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

2. Determine which credential material was stolen and where it came from. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

3. Purge tickets from affected lab hosts and rotate the account password. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

4. Review directory changes made with the compromised account. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

5. Investigate the source host for credential theft tooling. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

6. Consider a planned krbtgt reset if a ticket-granting ticket was stolen in a domain-wide compromise. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.


### Common Mistakes and Misconceptions

- Treating a hash as less sensitive than a password.

- Assuming a stolen ticket stops working when the user changes their password immediately in every case.

- Looking only at domain controller logs for Pass-the-Hash evidence.

- Ignoring service accounts as sources of reusable tickets.

- Deploying Credential Guard without testing application compatibility.

- Using a detection that flags all Kerberos logons and overwhelms analysts.


### Additional Lab Exercises

#### Exercise 1

Demonstrate Pass-the-Hash against a lab member server and confirm the event 4624 authentication package. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 2

Export and inject a ticket in the lab, access a service, and review 4768 and 4769 for context. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 3

Write a query that joins LSASS access with a subsequent network logon from the same host within fifteen minutes. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.


### Closing Perspective

The technique described in this note is one step in a chain. An attacker needs discovery, access, and a path to the target. Removing any one step breaks the chain. Defensive work is therefore layered: reduce what a low-privilege account can learn, protect credentials on endpoints, restrict where privileged identities can be used, and monitor for the anomalies that remain. Practice the entire chain in the lab so that the defensive controls are understood in context rather than as isolated settings.

## Consolidating Credential Reuse

To finish this topic, consolidate what has been covered into a reusable mental model for Pass-the-Hash and Pass-the-Ticket. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. An NT hash is usable as a credential for NTLM without the plaintext password.

2. A Kerberos ticket is a bearer credential accepted by the service without re-authenticating the user.

3. Pass-the-Hash evidence is NTLM logons from unexpected hosts, often after LSASS access.

4. Pass-the-Ticket evidence is ticket use whose context does not match the account's normal host.

5. Credential Guard and LSA protection raise the cost of obtaining the material.

6. Tiering reduces the value of material obtained on a lower-trust host.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Review event 4624 for NTLM use by accounts that normally use Kerberos.

2. Collect Sysmon event 10 for LSASS access on endpoints.

3. Review ticket client addresses in events 4768 and 4769.

4. Compare logon source addresses with the account baseline.

5. Purge tickets in the lab and confirm access stops.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Identify the account, source host, and credential material involved.

2. Purge tickets from affected hosts and rotate the account password.

3. Review directory changes made with the compromised identity.

4. Investigate the source host for credential theft tooling.

5. Consider domain-wide ticket invalidation if a ticket-granting ticket was stolen.


### The Transferable Lesson

Reuse attacks show why credential theft and credential use must be detected together. The theft event alone may not be recognized, and the use event looks normal in isolation. Correlation across endpoint, domain controller, and network sources is what turns noisy events into a clear finding.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Hash Reuse

Setup. A synthetic account hash is obtained in the lab. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Use it to authenticate to a member server and review event 4624. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The NTLM logon shows reuse without the plaintext password. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Ticket Reuse

Setup. A ticket-granting ticket is exported and injected in the lab. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Access a service and review events 4768 and 4769 for context. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The ticket works as a bearer credential even though the user did not authenticate from that host. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Purge and Rotate

Setup. A suspected reuse incident is declared in the lab. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Purge tickets, rotate the password, and confirm both attacks fail. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Recovery requires both invalidating tickets and changing the underlying secret. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Correlation

Setup. Sysmon event 10 and a later NTLM logon are collected. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Join them by host and time and test the query against a clean baseline. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Credential theft and reuse become a single narrative. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for credential reuse, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## Final Consolidation

Credential reuse is a two-stage problem. The material is stolen in one place and used in another. Detecting only the theft or only the use leaves a gap. The strongest investigations join endpoint evidence, such as LSASS access, with domain controller evidence, such as an unexpected NTLM logon or a ticket presented from a different host.

The controls also work in two stages. Credential Guard and LSA protection make theft harder. Tiered administration, Protected Users, and authentication silos make stolen material less useful. Removing NTLM where possible eliminates one reuse path entirely. No single control is sufficient because a determined attacker will look for the weakest link.

Recovery requires both invalidating the material and fixing the exposure. Purge tickets, rotate passwords, investigate the source host, and rebuild it from trusted media. When a ticket-granting ticket may have been stolen, plan the krbtgt double reset carefully with service owners rather than improvising it.

## References

- [MS-NLMP: NT LAN Manager (NTLM) Authentication Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-nlmp/) — Microsoft. Accessed 2026-11-27.
- [RFC 4120: The Kerberos Network Authentication Service](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.
- [MITRE ATT&CK: Pass-the-Hash T1550.002](https://attack.mitre.org/techniques/T1550/002/) — MITRE. Accessed 2026-11-27.
- [MITRE ATT&CK: Pass-the-Ticket T1550.003](https://attack.mitre.org/techniques/T1550/003/) — MITRE. Accessed 2026-11-27.
- [Microsoft: Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/credential-guard) — Microsoft. Accessed 2026-11-27.
- [Microsoft: klist](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/klist) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
