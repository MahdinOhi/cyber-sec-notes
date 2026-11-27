---
title: LDAP Enumeration
module: Identity and Access Management
category: Active Directory - Attacks
difficulty: Intermediate
tags:
  - active-directory
  - ldap
  - reconnaissance
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 4511
  - MS-ADTS
---

# LDAP Enumeration

> [!info]+ Key idea
>
> LDAP enumeration queries the directory to discover users, groups, computers, and relationships. In authorized assessment it maps attack paths; in intrusion it gives an attacker the information needed to choose targets.

## Introduction

Lightweight Directory Access Protocol, abbreviated LDAP, is the protocol used to read and modify directory information in Active Directory. An account with domain access can query the directory to learn about its structure. This is called enumeration.

Enumeration is not an exploit. It uses normal directory reads. The security concern is that a low-privilege account can often discover far more than a user needs, including privileged group membership, service principal names, and delegation settings. Attackers use this information to plan lateral movement and privilege escalation.

This note covers prerequisites, mechanism, protocol behavior, impact, indicators, detection sources, mitigations, incident response, and a safe lab exercise. It builds on [[17-LDAP-Fundamentals]], [[19-LDAP-Filters]], and [[20-LDAP-Search-Operations]].

> [!warning]+ Authorized lab only
>
> Enumerate only an isolated Windows domain you own or an environment where you have written permission. Do not run discovery queries against production directories.

## Prerequisites

1. A domain account, often a low-privilege synthetic user.
2. Network access to a domain controller LDAP port, typically 389 for LDAP or 636 for LDAPS.
3. A tool that can bind to the directory and issue search queries.

Most domain configurations allow authenticated users to read a wide range of attributes. That is why enumeration is accessible to a standard account.

## Mechanism and Protocol Behavior

LDAP is a client-server protocol. The client binds to the directory, optionally authenticating, then sends search requests. A search request contains a base distinguished name, a scope, a filter, and a list of requested attributes.

Active Directory maps naming contexts to directory partitions. A query against the domain root with subtree scope can return objects throughout the domain. The server applies access control to each attribute, so some sensitive attributes may be withheld, but many useful attributes are readable by all authenticated users.

```mermaid
sequenceDiagram
    participant C as Client
    participant D as Domain controller LDAP
    C->>D: Bind with domain credentials
    D->>C: Bind result
    C->>D: Search request with base scope filter attributes
    Note over D: Apply ACL and evaluate filter
    D->>C: Search results with requested attributes
```

The diagram shows the basic exchange. Explain to a learner that enumeration is just repeated search requests. The information gain comes from asking the right questions, not from exploiting a flaw.

### Useful Information

Enumeration commonly seeks the following.

- Users and their attributes, such as `memberOf`, `lastLogon`, and `userAccountControl`.
- Groups and recursive membership, especially privileged groups.
- Computers and their operating system attributes.
- Service principal names from the `servicePrincipalName` attribute.
- Delegation settings such as `msDS-AllowedToDelegateTo` and `userAccountControl` flags.
- Domain trusts and sites.
- Group Policy objects and their links.
- Access control entries on interesting objects.

### Tools

Common tools include PowerShell with the Active Directory module, `ldapsearch` from the OpenLDAP suite, AD Explorer from Microsoft Sysinternals, and BloodHound Community Edition for relationship mapping. Use the official distribution of each tool and keep data in the lab.

> [!note]+ Tool licensing and safety
>
> BloodHound Community Edition is available under its own license from the project. AD Explorer is a free Microsoft Sysinternals tool. Use them only with authorized data. Collected identity graphs are sensitive because they reveal attack paths.

## Impact

Enumeration itself does not grant access. Its impact is to accelerate an attack.

- It reveals which accounts are privileged and which hosts they log on to.
- It identifies service accounts with SPNs for Kerberoasting.
- It finds accounts with pre-authentication disabled for AS-REP roasting.
- It exposes delegation relationships for attack planning.
- It reveals group policy and trust structure for lateral movement.

Because enumeration is read-only, it is easy to overlook. Treat unusual query patterns as a precursor signal rather than a completed attack.

## Indicators

- A single host issuing many LDAP search requests in a short period.
- Searches for attributes such as `servicePrincipalName`, `memberOf`, `userAccountControl`, or `msDS-AllowedToDelegateTo` from an unusual account.
- Subtree searches from the domain root with broad filters.
- LDAP client process creation on a workstation that does not normally run directory tools.
- Network connections to domain controller LDAP ports from unexpected hosts.
- BloodHound-style collection activity, which generates many LDAP queries.
- Use of command-line directory modules in a PowerShell process with an unusual parent.

## Detection Sources

1. Domain controller Security log with directory service access auditing enabled. Event 4662 records an operation on a directory object and can show the properties accessed.
2. LDAP logging through the `Field Engineering` debug log on domain controllers where configured, which records filter and scope details.
3. Network sensors that parse LDAP search requests and record base, scope, filter, and attributes.
4. Sysmon event 1 for process creation and event 3 for network connections on workstations.
5. PowerShell script block logging and module logging for directory cmdlets.
6. Endpoint detection for known enumeration tooling.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4662} -MaxEvents 50 |
  Select-Object TimeCreated, Id, Message
```

Purpose: list directory service access events on a lab domain controller. Prerequisites: `Audit Directory Service Access` enabled with appropriate SACLs. Expected output: event records with object names and property lists. Error handling: if no events appear, auditing is not enabled. Limitation: enabling auditing for all objects generates large volumes; scope it to sensitive objects in a lab first. Establish a baseline of normal query volume.

### Wireshark Observation

Capture LDAP traffic in the lab and inspect the search requests.

```text
ldap && ip.addr == <lab-domain-controller-ip>
```

The filter shows LDAP packets to the lab domain controller. Expand the search request to see the base object, scope, filter, and requested attributes. Replace the placeholder with your lab domain controller address. Expected output: bind request, bind response, search request, and search result entries. Error handling: if traffic is encrypted with LDAPS, Wireshark cannot read the application data without keys. Do not capture production credentials.

## Mitigations

1. Reduce unnecessary readable attributes where the platform permits, although Active Directory default permissions are broad by design.
2. Monitor LDAP query volume and unusual attribute requests from endpoints.
3. Restrict network access to domain controller LDAP ports from hosts that need directory access.
4. Use Protected Users and tiering to limit what a compromised account can reach. See [[45-Tiered-Administration]].
5. Enable directory service auditing on high-value objects.
6. Deploy application control to limit unauthorized directory tools on workstations.
7. Use LDAPS and LDAP signing to protect confidentiality and integrity; this does not stop authorized enumeration but protects the channel. See [[22-LDAPS-StartTLS]] and [[23-LDAP-Signing-and-Channel-Binding]].

> [!note]+ Enumeration is hard to eliminate
>
> Directory reads are normal. The practical goal is detection of anomalous patterns and reduction of what a low-privilege account can learn, not complete prevention.

## Incident Response

If suspicious enumeration is observed, identify the account and source host, collect the LDAP query details from network or directory logs, and determine what information was returned. Check whether the account was subsequently used for attacks such as Kerberoasting, AS-REP roasting, or lateral movement. Preserve directory and network logs. Investigate the host for the enumeration tool and disable the account if compromise is confirmed.

## Safe Lab Exercise

Use an isolated domain with synthetic accounts. From a synthetic low-privilege user, run a basic LDAP query with PowerShell to list users and their `servicePrincipalName` attributes. Capture the traffic in Wireshark and identify the bind and search request fields. Use BloodHound Community Edition with the official collector to ingest lab data and review the resulting attack path view. Enable directory service auditing on a sensitive object and observe event 4662 when that object is read. Create a simple detection that flags a host issuing more than an expected number of search requests in a short window. Use only synthetic identities and keep all collected data in the lab.

## Summary

LDAP enumeration uses normal directory searches to discover users, groups, computers, and relationships. It is not an exploit but a reconnaissance step that enables more damaging attacks. Detection relies on directory access auditing, LDAP query logging, network monitoring, and endpoint telemetry. Mitigations focus on reducing exposed information, restricting network access, and spotting anomalous query patterns. Keep all practice inside an isolated lab domain.

## Advanced Operational Detail

Enumeration is read-only and normal. Detection therefore depends on patterns rather than on individual events. A host that queries many objects, asks for sensitive attributes, or searches from the domain root deserves attention. Baseline normal behavior first, because a directory is designed to be read.

### Detection Engineering Notes

Build detection around observable facts rather than assumptions. The following sources are useful in the isolated lab. For each one, collect a baseline first, then generate the lab activity and confirm the expected record appears. Record the exact event text you observe, because field names differ between Windows versions.

1. Enable directory service access auditing on sensitive lab objects and review event 4662. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

2. Collect network telemetry that records LDAP search base, scope, filter, and attributes. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

3. Collect Sysmon process creation for directory tooling on workstations. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

4. Enable PowerShell script block logging for directory cmdlets. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

5. Baseline normal LDAP query volume per host before writing alerts. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.


### Incident Response Playbook

Use this playbook only in the lab. A real incident follows an approved organizational procedure with legal and communications involvement.

1. Identify the account and source host from LDAP telemetry. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

2. Collect the filters and attributes used in the queries. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

3. Determine what information was returned. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

4. Check whether the account was used for follow-on attacks. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

5. Preserve directory and network logs. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

6. Disable the account if compromise is confirmed and investigate the host. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.


### Common Mistakes and Misconceptions

- Treating any LDAP read as malicious.

- Assuming enumeration requires elevated rights.

- Ignoring LDAPS because Wireshark cannot read it without keys.

- Writing alerts without a baseline of normal query volume.

- Storing collected directory data outside the lab.

- Forgetting that relationship-mapping tools generate many queries by design.


### Additional Lab Exercises

#### Exercise 1

Run a set of LDAP queries with a synthetic account and capture the bind and search requests in Wireshark. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 2

Enable auditing on a lab OU and confirm event 4662 for a read operation. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 3

Write a query that flags a host issuing more than an expected number of search requests and test it against the baseline. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.


### Closing Perspective

The technique described in this note is one step in a chain. An attacker needs discovery, access, and a path to the target. Removing any one step breaks the chain. Defensive work is therefore layered: reduce what a low-privilege account can learn, protect credentials on endpoints, restrict where privileged identities can be used, and monitor for the anomalies that remain. Practice the entire chain in the lab so that the defensive controls are understood in context rather than as isolated settings.

## Consolidating Directory Reconnaissance

To finish this topic, consolidate what has been covered into a reusable mental model for LDAP enumeration. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. LDAP searches reveal users, groups, computers, and relationships to any account with read access.

2. A search request contains a base, scope, filter, and attributes.

3. The server applies access control to attributes before returning values.

4. Enumeration is not an exploit but a precursor to targeted attacks.

5. Detection depends on volume, breadth, and sensitive attribute patterns.

6. LDAPS protects the channel but does not prevent authorized reads.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Enable directory service access auditing on sensitive lab objects.

2. Collect network telemetry with search base, scope, filter, and attributes.

3. Collect Sysmon process creation for directory tooling on workstations.

4. Enable PowerShell script block logging for directory cmdlets.

5. Baseline normal query volume per host before alerting.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Identify the account and source host from LDAP telemetry.

2. Collect the filters and attributes used in the queries.

3. Determine what information was returned and what follow-on attacks it enabled.

4. Preserve directory and network logs.

5. Disable the account if compromise is confirmed and investigate the host.


### The Transferable Lesson

Reconnaissance is hard to block because directory reads are normal. The practical defense is to limit what can be learned, protect the attributes that matter, and detect the patterns that distinguish an intruder from an administrator doing routine work.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Basic Query

Setup. A synthetic low-privilege user runs a broad user query. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Capture the bind and search request in Wireshark and read the filter fields. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Enumeration is ordinary protocol behavior, which is why detection is pattern-based. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Sensitive Attributes

Setup. A query requests service principal names and delegation attributes. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Enable auditing on the lab OU and find event 4662. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Directory access auditing reveals which properties were read. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Search Scope

Setup. A subtree search from the domain root is run. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Compare event volume with a narrow OU search from the same account. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Breadth is a useful signal when combined with a baseline. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Tool Data

Setup. A relationship-mapping tool is run against the lab domain. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Store the output locally and document why it must remain in the lab. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Collected identity data is sensitive even when accounts are synthetic. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for directory reconnaissance, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## Study Questions with Guidance

Question one asks why enumeration is not itself an exploit. The answer is that it uses authorized read operations; the harm comes from what the attacker learns. Question two asks why a low-privilege account can discover so much. The answer is that directory read permissions are broad by design so that applications and users can locate resources. Question three asks why LDAPS changes the detection approach. The answer is that encryption hides application content from network sensors, so defenders rely on directory auditing and endpoint telemetry.

For each question, identify the lab evidence that supports the answer. Compare a bind result, a search request, an audit event, and a capture. The habit of tying a claim to evidence is the core of security analysis.

## Reference Checklist

Keep the following artifacts as study evidence. The filter list with predicted and observed result counts. The Wireshark field notes for bind and search requests. The event 4662 record for the lab OU. The baseline of normal query volume. These artifacts describe both the attacker view and the defender view of the same activity. Store only synthetic data and delete captures during cleanup.

## Final Consolidation

Directory reconnaissance is normal behavior, so detection cannot rely on a single event. Establish a baseline of which hosts query the directory, which attributes they request, and how broad their searches are. Anomaly detection works only when normal is understood.

The most useful signals are contextual. A host searching from the domain root for service principal names, delegation attributes, and group membership is behaving differently from a help desk tool reading one user object. Combine that with process creation and network source data to identify the account and the host.

Protect what enumeration seeks. Reduce unnecessary readable attributes where the platform permits, protect privileged accounts with tiering, and keep relationship data out of reach of low-privilege accounts. Complete prevention is unrealistic because directories are designed to be read.

## References

- [RFC 4511: LDAP Protocol](https://www.rfc-editor.org/rfc/rfc4511) — IETF. Accessed 2026-11-27.
- [MS-ADTS: Active Directory Technical Specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Microsoft: LDAP search](https://learn.microsoft.com/en-us/windows/win32/ad/ldap-search) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Audit Directory Service Access](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-directory-service-access) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Sysinternals AD Explorer](https://learn.microsoft.com/en-us/sysinternals/downloads/adexplorer) — Microsoft. Accessed 2026-11-27.
- [BloodHound Community Edition](https://bloodhound.specterops.io/) — SpecterOps. Accessed 2026-11-27.
- [MITRE ATT&CK: Account Discovery T1087.002](https://attack.mitre.org/techniques/T1087/002/) — MITRE. Accessed 2026-11-27.
- [Wireshark: LDAP](https://www.wireshark.org/docs/dfref/l/ldap.html) — Wireshark. Accessed 2026-11-27.
