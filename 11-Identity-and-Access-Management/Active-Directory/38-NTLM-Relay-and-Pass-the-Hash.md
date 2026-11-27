---
title: NTLM Relay and Pass-the-Hash
module: Identity and Access Management
category: Active Directory - NTLM and GPO
difficulty: Advanced
tags:
  - active-directory
  - authentication
  - ntlm
  - credential-access
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-NLMP
  - MITRE ATT&CK T1550.002
---

# NTLM Relay and Pass-the-Hash

> [!info]+ Key idea
>
> NTLM relay abuses the lack of server authentication by forwarding a victim's challenge-response to a second system, while Pass-the-Hash reuses a stolen NT hash directly as a credential. Both turn one captured secret into access on other systems.

## Introduction

This note covers two related credential attacks that exploit NTLM. NTLM relay and Pass-the-Hash are different mechanisms with different prerequisites, but both avoid needing the plaintext password. They are among the most common ways an attacker moves laterally in a Windows domain.

Understanding the distinction is important. In relay, the attacker does not possess the hash at all; they forward live messages between a victim and a target. In Pass-the-Hash, the attacker possesses the NT hash and uses it to authenticate directly. Relay needs the victim to authenticate while the attacker is in the middle. Pass-the-Hash needs a stolen hash and no ongoing victim session.

> [!warning]+ Authorized lab only
>
> Every technique described here must be practiced only in an isolated Windows domain that you own. Never relay or reuse credentials on systems without explicit written permission. Use synthetic identities only.

## Prerequisites

### For NTLM Relay

1. A position where the attacker can intercept or induce authentication. Common lab setups use name resolution manipulation such as LLMNR and NetBIOS-NS poisoning, or an application that can be forced to authenticate.
2. A victim account with rights on a target system.
3. A target that accepts NTLM and does not require protections such as SMB signing or Extended Protection for Authentication.
4. A tool that can receive the NTLM messages and forward them to the target.

### For Pass-the-Hash

1. The NT hash of an account. This may come from local credential storage, a captured authentication exchange that yields a usable hash, or a dumped directory database.
2. Network reachability to a target that accepts NTLM.
3. A tool that can construct NTLM authentication using the hash instead of a password.

In both cases the attacker benefits from weak separation between identity and machine. An account with administrative rights on many systems gives the attacker many targets.

## NTLM Relay Mechanism

### Protocol Behavior

NTLM has no mutual authentication by default. A client that sends a Type 3 response cannot verify that the server that receives it is the intended target. An attacker can place themselves between the two parties.

The flow is as follows.

1. The victim is induced to authenticate to the attacker's machine. This can happen through name resolution poisoning, a malicious link in an application that uses integrated authentication, or a notification that triggers authentication.
2. The victim sends a Type 1 Negotiate message to the attacker.
3. The attacker opens a connection to the real target and forwards the Type 1 message.
4. The target sends a Type 2 Challenge to the attacker.
5. The attacker forwards that challenge to the victim.
6. The victim computes a Type 3 response using its password-derived secret and the challenge, and sends it to the attacker.
7. The attacker forwards the Type 3 response to the target.
8. The target accepts the response and creates a session that the attacker can now use.

```mermaid
sequenceDiagram
    participant V as Victim client
    participant A as Attacker relay
    participant T as Target server
    V->>A: Type 1 Negotiate
    A->>T: Forward Type 1
    T->>A: Type 2 Challenge
    A->>V: Forward same challenge
    Note over V: Compute response with secret
    V->>A: Type 3 Authenticate
    A->>T: Forward Type 3
    Note over T: Accept session as victim
    T->>A: Authenticated session
```

The diagram shows why the attack works. The victim never authenticates directly to the target, yet the target sees a valid exchange from the victim's identity. The attacker does not need to know the password or the hash.

### Variants

Relay can target several protocols that carry NTLM.

- SMB relay: forward authentication to a file server and use the session to access shares or trigger remote operations.
- HTTP relay: forward to a web application that uses Windows integrated authentication.
- LDAP and LDAPS relay: forward to a domain controller and perform directory operations such as adding a user or changing group membership. This variant is especially dangerous because it can lead to domain compromise.
- Exchange or other application protocols: forward to services that accept NTLM.

SMB signing blocks many SMB relay variants because the relayed session cannot produce valid signatures. LDAPS with channel binding blocks LDAP relay because the TLS channel is bound to the authentication. These are two of the most important defenses.

### Impact

Successful relay can give an attacker a authenticated session as the victim. Depending on the target, this may allow file access, remote code execution, directory modification, or privilege escalation. LDAP relay to a domain controller can be used to grant rights to an attacker-controlled account, which can escalate to full domain compromise.

## Pass-the-Hash Mechanism

### Protocol Behavior

Pass-the-Hash uses the NT hash directly. The attacker supplies the hash to a client tool that constructs the NTLM messages. Because NTLM verification only requires the hash, the tool can compute a valid response to the server challenge without knowing the plaintext password.

The flow is simpler than relay.

1. The attacker obtains the NT hash of an account.
2. The attacker connects to a target that accepts NTLM.
3. The target sends a challenge.
4. The attacker's tool computes the response from the stolen hash and the challenge.
5. The target accepts the response and grants a session to that account.

```mermaid
flowchart TD
    A["Attacker obtains NT hash"] --> B["Tool sends Type 1 Negotiate"]
    B --> C["Target sends Type 2 Challenge"]
    C --> D["Tool computes response from hash"]
    D --> E["Target accepts Type 3 Authenticate"]
    E --> F["Attacker gets session as victim"]
```

The diagram shows that possession of the hash is enough. There is no need for the victim to be online and no need for a plaintext password. This is why hash theft is such a high-value objective for attackers.

### Why It Works

Windows stores password-derived hashes for verification. In NTLM, the hash is not just a stored comparison value; it is the key used in the challenge-response computation. Anyone who holds the hash can perform the same computation as the legitimate user. This property is sometimes described as the hash being password-equivalent.

Protection mechanisms such as Credential Guard and LSA protection aim to make hash theft harder. They do not change the fact that a stolen hash can be reused.

## Indicators

### NTLM Relay Indicators

- A source host authenticating to an unexpected target in a short time window.
- NTLM logons where the client address does not match the expected workstation.
-LLMNR or NetBIOS-NS responses from an unexpected host on the local network.
- Domain controller events showing directory changes from a host that does not normally perform administration.
- A spike in NTLM authentication from a server or workstation that usually uses Kerberos.
- New accounts or group memberships created shortly after an NTLM event.

### Pass-the-Hash Indicators

- Logons where the authentication package is NTLM for an account that normally uses Kerberos.
- An account authenticating from a host it has never used before.
- A privileged account authenticating to a member server instead of through a management jump host.
- Event 4624 entries with unusual logon types and no corresponding interactive session.
- Sysmon process creation events for tools known to accept hash credentials.
- Multiple hosts showing the same account login within a short period.

> [!note]+ Correlation is essential
>
> No single event proves relay or Pass-the-Hash. Correlate identity, source host, process, target, and time. A privileged account on an unexpected workstation is a strong signal when combined with a process creation event for a credential tool.

## Detection Sources

1. Windows Security log: event 4624 for successful logon, 4625 for failure, and 4672 for special privileges assigned. Note the authentication package and logon type.
2. Domain controller Security log: event 4776 for credential validation and directory service change events for LDAP-based modification.
3. Microsoft-Windows-NTLM/Operational log: events 8001 through 8004 for NTLM traffic details.
4. Sysmon: event ID 1 for process creation, event ID 3 for network connection, and event ID 10 for process access to LSASS. Process access to `lsass.exe` is a strong indicator of credential dumping, which often precedes Pass-the-Hash.
5. Network sensors and Wireshark: detect LLMNR and NetBIOS-NS poisoning responses, unusual NTLMSSP flag patterns, and NTLM to multiple targets from one host.
6. Directory audit: changes to privileged groups, new accounts, and modifications to sensitive access control entries.
7. DNS and DHCP logs: identify a host answering name resolution requests it should not answer.

## Mitigations

### Against Relay

1. Enable SMB signing on all servers and clients. Require it on domain controllers.
2. Enable LDAPS and Extended Protection for Authentication on domain controllers.
3. Disable LLMNR and NetBIOS name resolution where not needed, or restrict them in a lab first.
4. Enable NTLM auditing and restrict NTLM where possible.
5. Use firewall and segmentation rules to limit which hosts can reach sensitive services.
6. Remove local administrator rights from ordinary users so a relayed identity has limited impact.
7. Apply the principle of least privilege to service accounts and delegation rights.

### Against Pass-the-Hash

1. Use Credential Guard and LSA protection to protect hash storage.
2. Restrict local administrator membership and use a privileged access workstation pattern.
3. Implement tiered administration so domain admin credentials never touch ordinary workstations.
4. Add accounts to the Protected Users group where compatibility allows. See [[46-Protected-Users]].
5. Set long, unique passwords and rotate them after suspected exposure.
6. Use Windows Defender Remote Credential Guard for remote desktop sessions where appropriate.
7. Monitor for LSASS access and block known credential theft tools with application control.

> [!important]+ Signing and channel binding first
>
> If you can only deploy two controls, deploy SMB signing and LDAP channel binding with Extended Protection. They break the most damaging relay paths without depending on endpoint detection.

## Incident Response

1. Identify the source host and the account from logon events and NTLM audit events.
2. Determine which targets were accessed and what operations were performed.
3. Check for directory changes, new accounts, and group membership modifications.
4. Preserve Security logs, NTLM operational logs, Sysmon logs, and any network capture.
5. Isolate the involved hosts after preserving volatile data.
6. Rotate credentials for affected accounts, including the Kerberos ticket-granting account if directory compromise is suspected.
7. Hunt for additional hosts with the same indicators.
8. Remediate the root cause: signing, channel binding, name resolution hardening, and privileged access design.

For directory-level recovery, see [[57-DCSync-and-DCShadow]] and [[49-AdminSDHolder-and-Security-Descriptors]] for related persistence mechanisms.

## Safe Lab Exercise

Build an isolated Windows domain with a domain controller, one member server, one victim client, and one attacker machine. Use only synthetic accounts.

1. On the member server, leave SMB signing disabled at first. On the attacker machine, run a name resolution poisoning tool scoped to the lab network so the victim resolves the server name to the attacker.
2. Cause the victim to authenticate to the attacker by accessing a network path that uses the poisoned name.
3. Observe the relayed session on the member server and confirm the logon appears as the victim account. Review event 4624 on the server and NTLM audit events on the domain controller.
4. Enable SMB signing on the member server and repeat. Confirm the relay no longer produces a usable session.
5. Separately, demonstrate Pass-the-Hash by using a hash of a synthetic lab account from a captured lab authentication, authenticating to a lab host that accepts NTLM. Confirm the event 4624 entry shows NTLM and the synthetic account.
6. Build a syslog or Windows Event Forwarding view that collects event 4624, 4672, 4776, and Sysmon process creation into one place, then write a simple query that flags NTLM logons from unexpected source hosts.

Record only synthetic account names and event IDs. Do not copy hashes or raw responses into notes. Mark all command output as illustrative and `NOT_TESTED` unless you actually executed it in your lab.

## Summary

NTLM relay forwards live challenge-response messages to a second system because NTLM does not authenticate the server. Pass-the-Hash reuses a stolen NT hash directly as a credential. Both avoid the plaintext password and enable lateral movement. SMB signing and LDAP channel binding break the most damaging relay paths. Credential Guard, tiered administration, and Protected Users raise the cost of hash theft and reuse. Detect both through correlated logon, process, and network events.

## Threat Model and Trust Boundaries

Model the environment before evaluating the attacks. The assets are the NT hash, the challenge-response exchange, and the sessions that result. The trust boundaries are between the client, the application server, and the domain controller. NTLM does not strongly authenticate the server to the client, so the client-to-server boundary is weak.

Relay exploits that weak boundary. The attacker does not need the hash because they forward messages between a victim and a target. Pass-the-Hash exploits the fact that the hash is usable as a credential. The attacker needs the hash but not the victim's participation. These two requirements lead to different detections: relay is a live network event, while hash reuse may appear later.

A useful STRIDE pass looks like this. Spoofing is enabled by the lack of server authentication in relay. Tampering is limited because the exchange is forwarded, but an attacker can change negotiation flags. Information disclosure occurs when a hash is dumped for Pass-the-Hash. Repudiation is a concern because the logon appears to come from the victim. Denial of service is possible if a poisoned name resolution service disrupts connectivity. Elevation of privilege follows when the relayed or reused identity has administrative rights.

## Detailed Relay Variants

### SMB Relay

SMB carries NTLM inside session setup. A relayed SMB session can access file shares and, in some configurations, trigger remote administrative operations. Signing is the decisive control. When both sides require SMB signing, the attacker cannot produce valid signatures for the session after authentication, so the relay fails.

### HTTP Relay

Many web applications use Windows integrated authentication, which may negotiate NTLM. An attacker can relay to such an application and gain a session as the victim. Extended Protection for Authentication binds the authentication to the TLS channel, which prevents a relay from reusing the exchange on a different channel.

### LDAP Relay

LDAP relay to a domain controller is the most damaging variant. The attacker can use the relayed identity to perform directory operations, such as creating an account or adding a member to a privileged group. LDAPS with channel binding blocks this path because the authentication is bound to the TLS connection. This is why channel binding is a priority control on domain controllers.

> [!important]+ Prioritize by consequence
>
> If you can deploy only two changes, enable SMB signing and LDAP channel binding. They break the highest-impact relay paths without depending on endpoint detection.

## Detailed Pass-the-Hash Paths

Hash theft usually precedes Pass-the-Hash. Common sources in a lab include credential material stored in memory on a compromised host and directory database copies. Defensive work therefore targets both theft and reuse. Credential Guard and LSA protection raise the cost of theft. Tiering and Protected Users reduce the value of a stolen hash.

A hash captured from a local administrator account is often reusable across many workstations because organizations deploy the same local administrator password. This is why unique local administrator passwords, managed by a privileged access solution, are valuable. Remove shared local administrator credentials and the value of one stolen hash drops sharply.

## Building a Lab Detection Pipeline

Create a small collection pipeline in the isolated domain.

1. Forward Security events 4624, 4625, and 4672 from the member server and domain controller.
2. Forward the Microsoft-Windows-NTLM/Operational log from the domain controller.
3. Forward Sysmon process creation and process access events from clients.
4. Add DNS and DHCP logs to identify hosts answering name resolution requests they do not own.
5. Write a correlation query that joins an NTLM logon on a server with the NTLM audit event on the domain controller and the process creation event on the client.

The goal is to answer three questions. Who authenticated? From where? Which process caused it? A single event cannot answer all three, but the joined record can.

```powershell
$events = Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 100
$events | Where-Object { $_.Message -match 'NTLM' } |
  Select-Object TimeCreated, Id, Message -First 10
```

Purpose: retrieve NTLM logons from a lab host. Prerequisites: Security log access. Expected output: event records. Error handling: run elevated if access is denied. Limitation: message parsing is version dependent; validate the pattern in your lab.

## Incident Scenario

A synthetic victim browses to a poisoned name on the lab network. The attacker relays the NTLM exchange to a member server that has SMB signing disabled. The server records a logon for the victim from the attacker address. Days later, an administrator notices a new local administrator on that server. Investigation finds that the relayed session was used to modify the local group.

The response collects NTLM audit events, Security log events on the server, and network logs showing the poisoned name resolution. Remediation enables SMB signing, removes the unauthorized group member, and rotates the victim password. A separate Pass-the-Hash scenario begins with Sysmon event 10 showing LSASS access, followed by an NTLM logon from a different host. Both scenarios teach the same lesson: correlate identity, host, process, and time.

## Common Mistakes and Misconceptions

- Relay requires the victim's hash. It does not. The attacker forwards live messages.
- Pass-the-Hash requires the plaintext password. It does not. The NT hash is enough.
- Strong passwords stop both attacks. They reduce Pass-the-Hash risk if the hash is hard to obtain, but they do not stop relay because the attacker never guesses.
- NTLMv2 stops relay. It does not by itself. Signing and channel binding are required.
- These attacks only affect old systems. Any system that accepts NTLM without protections is exposed.

## Advanced Consideration: Hybrid Environments

Hybrid identity introduces service accounts that synchronize directory data. Some of these accounts hold broad rights. If one is captured for Pass-the-Hash, the impact can extend into cloud resources. Treat hybrid synchronization accounts as tier 0, protect their credentials, and exclude them from interactive use. Include them in the detection pipeline described above.

## Summary of Key Takeaways

Relay forwards live NTLM messages and needs no hash. Pass-the-Hash reuses a stolen NT hash and needs no victim session. Both enable lateral movement. Signing and channel binding break relay; Credential Guard, tiering, and Protected Users raise the cost of hash theft and reuse. Build detection by correlating logon, NTLM audit, Sysmon, and network sources.

## The Role of Time in Detection

Time is the thread that joins the evidence. Relay is a live event: the victim authenticates, the attacker forwards, and the target creates a session within seconds. Pass-the-Hash may happen later, after the hash was stolen. A detection that looks only at the target logon will miss the earlier theft. A detection that looks only at process access on the client will miss the later reuse.

Build a timeline for each incident. Place credential theft indicators first, such as Sysmon event 10 for process access to LSASS. Place network authentication events next. Place directory or file access last. If the gap between theft and reuse is days, the attacker likely stored the hash. If the events are seconds apart, relay is more likely. This reasoning turns raw events into a narrative.

## Detailed Protocol Differences

The relay attack depends on the challenge being forwarded unchanged. If the attacker modified the challenge, the victim's response would not validate at the target. The attacker therefore must maintain two connections and copy the challenge exactly. This is a constraint that can be observed in network data: the challenge value in the attacker-to-victim leg matches the challenge in the attacker-to-target leg.

Pass-the-Hash has no such two-leg structure. The attacker's tool generates the response directly from the stored hash. There is no victim connection. The only network traffic is between the attacker and the target. Detecting this requires context about where the account normally authenticates.

## Defender Workflow in a Lab

1. Establish a baseline of which accounts log on from which hosts and with which authentication package.
2. Generate a relay scenario in the lab with signing disabled.
3. Review NTLM audit events on the domain controller and event 4624 on the target.
4. Identify the attacker address as a source that is not the expected victim host.
5. Enable signing and confirm the same scenario no longer produces a session.
6. Generate a Pass-the-Hash scenario and identify Sysmon event 10 on the source host before the logon.
7. Write a query that joins process access to LSASS with a subsequent NTLM logon from the same host within fifteen minutes.

The last query is a teaching example. Test it against the baseline first so you know it produces no false positives in the lab.

## Advanced Consideration: Detection Engineering

Write detections as hypotheses. For relay, the hypothesis is that an account authenticating to a target from a source host other than the expected workstation is suspicious. For Pass-the-Hash, the hypothesis is that a credential access event followed by a network logon from the same host is suspicious. Each hypothesis needs a data source, a query, a baseline test, a positive test, and a documented false-positive handling procedure.

Measure detection quality with two numbers. Precision is the fraction of alerts that are true positives. Recall is the fraction of true positives that produce an alert. A rule that alerts on every NTLM logon has perfect recall and poor precision. A rule that alerts on one exact host has good precision and poor recall. Tune toward a balance that analysts can handle.

## References

- [MS-NLMP: NT LAN Manager (NTLM) Authentication Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-nlmp/) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Pass-the-Hash T1550.002](https://attack.mitre.org/techniques/T1550/002/) — MITRE. Accessed 2026-11-27.
- [MITRE ATT&CK: Adversary-in-the-Middle T1557](https://attack.mitre.org/techniques/T1557/) — MITRE. Accessed 2026-11-27.
- [Microsoft: SMB signing](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Extended Protection for Authentication](https://learn.microsoft.com/en-us/windows-server/security/windows-authentication/extended-protection-for-authentication-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/credential-guard) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
- [Wireshark: NTLMSSP](https://www.wireshark.org/docs/dfref/n/ntlmssp.html) — Wireshark. Accessed 2026-11-27.
