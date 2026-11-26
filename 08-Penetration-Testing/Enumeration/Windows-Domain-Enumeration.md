---
title: Windows Domain Enumeration
aliases:
  - Windows Domain Discovery
  - Domain Environment Enumeration
tags:
  - penetration-testing
  - enumeration
  - windows
  - active-directory
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: intermediate
---

# Windows Domain Enumeration

> [!info]+ Key idea
>
> Windows domain enumeration identifies the domain, its controllers, its trust relationships, and its policy settings from network and protocol evidence. It connects host-level findings to the identity structure of the environment.

> [!warning]+ Authorized labs only
>
> Query only lab domains or environments with written permission. Do not modify accounts or policies. Do not use discovered information for unauthorized access.

## 1. Fundamentals: Domain and Workgroup

A Windows domain is a group of computers that share a central directory and security policy. A domain controller, often shortened to DC, holds the directory and authenticates users. A workgroup is a smaller peer-to-peer arrangement with no central directory. Enumeration distinguishes the two.

Domains have two names. The DNS name is hierarchical, such as `lab.internal`. The NetBIOS name is a legacy flat name, such as `LABDOM`. [[DNS-Enumeration]] and [[NetBIOS-Enumeration]] provide both. A tester records both because different tools use different forms.

A trust is a relationship that allows users in one domain to access resources in another. Trusts may be one-way or two-way. They may be transitive or non-transitive. [[Active-Directory-Enumeration]] covers directory-level trust data. This note covers discovery.

Use cases include locating domain controllers, identifying the domain name, mapping trusts, and finding policy settings. A tester uses SMB, LDAP (Lightweight Directory Access Protocol), DNS, and NetBIOS data together. [[SMB-Enumeration]] and [[LDAP-Enumeration]] feed this note.

Terminology includes domain controller, domain SID (security identifier), trust, group policy, and forest. A SID is a unique identifier. Group policy is a set of configuration rules. A forest is one or more domains that share a schema.

## 2. Core Theory: Discovery Sources

Domain discovery uses several sources. DNS SRV records point to domain controllers. LDAP root DSE reveals the naming context. SMB session information reveals the domain name of a host. NetBIOS suffixes reveal a domain master browser. Each source is partial. The tester combines them.

SRV records for Active Directory use names such as `_ldap._tcp.lab.internal` and `_kerberos._tcp.lab.internal`. The targets are domain controllers. A tester who resolves these records has a DC list. [[LDAP-Enumeration]] explains how SRV records are queried.

LDAP binding to a domain controller reveals the root DSE. The naming contexts in that reply identify the domain and forest. An authenticated search can reveal sites and subnets. The tester records the bind type. [[Active-Directory-Enumeration]] goes deeper.

SMB provides the domain name of a host through session and share queries. A host joined to a domain reports that domain. NetBIOS name tables can reveal the legacy domain name. Agreement between sources produces a strong domain fact.

Trust enumeration reveals relationships. A tester reads trust objects through LDAP when authorized. Each trust has a direction and a type. Trust data supports later analysis of possible access paths. [[Active-Directory-Privilege-Escalation-Concepts]] covers privilege implications.

The following diagram shows domain discovery.

```mermaid
flowchart TD
  A["Lab host confirms domain membership"] --> B["Query DNS SRV records"]
  B --> C["Resolve domain controller addresses"]
  C --> D["Query LDAP root DSE"]
  D --> E["Read naming context and forest"]
  E --> F["Query SMB and NetBIOS domain names"]
  F --> G{"Sources agree"}
  G -->|Yes| H["Record confirmed domain facts"]
  G -->|No| I["Record conflict and investigate"]
```

The diagram includes a conflict branch. Conflicting names are common during migrations.

## 3. Technical Internals: SID, SRV, and Policy

A domain SID is a unique identifier for the domain. User and group SIDs begin with the domain SID. A tester who reads a SID can identify which domain issued an account. SIDs are strings such as `S-1-5-21-...`. The tester records them as identity evidence.

SRV records include priority and weight. A tester records the target host and port. Multiple records indicate multiple controllers. A domain with one controller is a simpler environment. The tester does not assume redundancy.

Group policy objects are stored in the directory and replicated by the file replication service. Enumeration can reveal policy names and links when authorized. The tester records names without downloading policy files. Policy content belongs to a separate authorized review.

Sites and subnets describe the network layout of a domain. A tester reads them from the directory when authorized. Site names can reveal physical locations. The tester applies data handling rules.

### Authentication Boundaries

Some domain data is visible anonymously. More is visible with a domain account. The tester records the boundary beside each fact. A low-privilege lab account is preferred. Credentials must be supplied under the rules of engagement. [[Enumeration-Result-Analysis]] explains evidence strength.

## 4. Practical Implementation: Domain Enumeration in a Lab

The lab has a Windows Server domain controller at `192.168.56.20` for the domain `lab.internal`. A low-privilege lab account is available. Written authorization is recorded.

```powershell
# Confirm domain membership from a lab host.
systeminfo | Select-String "Domain"

# Query domain controller information.
nltest /dclist:lab.internal

# Query domain trusts with native tooling.
netdom trust lab.internal /domain
```

Purpose: `systeminfo` reports domain membership. `nltest` lists domain controllers. `netdom` reads trust information. These are native Windows commands. Full tool documentation belongs in `05-Linux-and-Ethical-Hacking-Tools/` for cross-platform tools.

Privileges: no special privilege is needed for these queries. A domain account may be required for trust data.

Expected output: the domain name appears. The DC list names the lab controller. The trust query returns configured relationships. All output described here is illustrative. No live execution occurred.

Interpretation rules: record the command and the output. Note whether credentials were used. Compare with DNS SRV data.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| Confusing DNS and NetBIOS names | Wrong domain label | Record both forms |
| Using an administrative account | Unnecessary exposure | Use a low-privilege lab account |
| Assuming no trusts means no relationships | Overclaim | State that none were observed |
| Ignoring conflicting names | Wrong conclusion | Investigate migration or aliases |

Defensive relevance: domain queries appear in security logs. A defender can alert on repeated directory discovery commands. The tester records the artifacts.

## 5. Advanced Practice: Forests, Trusts, and Handoff

A forest may contain several domains. Enumeration identifies the forest root and the child domains. Trusts connect them. A tester records the structure without attempting to cross a trust. Crossing a trust is an access activity with separate authorization.

Misconfigurations include legacy NetBIOS names, overly broad trust relationships, and domain data visible to unauthenticated clients. Each is a configuration fact. Verification is required. [[Enumeration-Result-Analysis]] explains the judgment.

Enterprise domain enumeration is usually part of an internal assessment. The tester works from a client-provided topology. Discovered domains are compared with that topology. Unexpected domains are reported and escalated. [[Active-Directory-Enumeration]] continues the analysis.

The handoff to vulnerability analysis is direct. Domain configuration changes the risk of identity attacks. [[Introduction-to-Vulnerability-Analysis]] explains verification. [[False-Positives-and-False-Negatives]] explains unsupported claims.

### Historical Perspective

Windows domains did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that a workgroup arrangement was sufficient for small networks. Later revisions added central authentication, directory replication, and trust relationships. The standards that define it today are the Microsoft open specifications MS-ADTS and MS-DRSR. A tester who reads the history understands why a domain name appears in several protocols, and agreement between them builds confidence. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with domain enumeration. The first is confusing the DNS and NetBIOS domain names. The correction is to record both names separately. The second is assuming a single SRV record means a single controller. The correction is to record all records returned. The third is using privileged credentials for routine discovery. The correction is to use a low-privilege lab account. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from a native Windows domain query command is evidence with a source. The source is DNS, LDAP, SMB, and NetBIOS replies. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. An SRV target that resolves to a host reporting the same domain through SMB confirms the controller When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. a migration can leave legacy names that still resolve A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can restrict directory queries, monitor domain discovery commands, and review trust relationships A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Domain structure informs identity risk and later directory analysis [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Further Historical Perspective

Domain policy discovery did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that domain policy was applied uniformly to every host. Later revisions added organizational units, sites, and filtered group policy. The standards that define it today are MS-ADTS and Microsoft group policy documentation. A tester who reads the history understands why policy names reveal administrative intent without revealing every setting. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Further Common Mistakes and Corrections

Beginners make predictable errors with policy enumeration. The first is downloading policy files during enumeration. The correction is to record policy names and links only. The second is assuming one site covers the whole environment. The correction is to record all sites and subnets observed. The third is treating a trust as usable access. The correction is to record the trust and leave access testing to a separate phase. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Further Evidence, Corroboration, and Limits

Output from a directory query tool with a lab account is evidence with a source. The source is directory entries and native domain commands. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A site name that matches a lab subnet confirms the network layout When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. replication delay can make directory data temporarily inconsistent A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Further Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can limit directory read permissions and monitor discovery commands A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Further Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Policy structure informs risk assessment and later analysis [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Advanced Historical Perspective

Domain evidence quality did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that a single protocol provided the authoritative domain name. Later revisions added cross-protocol correlation and replication awareness. The standards that define it today are MS-ADTS and RFC 2782. A tester who reads the history understands why domain facts are replicated, so timing and source matter. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Advanced Common Mistakes and Corrections

Beginners make predictable errors with domain identity claims. The first is reporting a DC list from one SRV query as complete. The correction is to record the query time and all returned targets. The second is ignoring replication state. The correction is to note that directory data may be temporarily inconsistent. The third is treating a legacy NetBIOS name as current. The correction is to compare with DNS and SMB names. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Advanced Evidence, Corroboration, and Limits

Output from native Windows commands and DNS queries is evidence with a source. The source is directory, DNS, and host protocol replies. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A domain SID that matches across two hosts confirms a shared domain When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. a partial replication can hide recently created objects A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Advanced Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can monitor directory discovery and maintain accurate topology records A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Advanced Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Domain facts frame the identity risk discussed in vulnerability analysis [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- Sources: [[DNS-Enumeration]], [[NetBIOS-Enumeration]], [[LDAP-Enumeration]], [[SMB-Enumeration]]
- Directory: [[Active-Directory-Enumeration]], [[RPC-Enumeration]]
- Quality: [[False-Positives-and-False-Negatives]], [[Enumeration-Result-Analysis]]
- Handoff: [[Introduction-to-Vulnerability-Analysis]]

## References

- [MS-ADTS: Active Directory Technical Specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-26.
- [MS-DRSR: Directory Replication Service Remote Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-drsr/) — Microsoft. Accessed 2026-11-26.
- [RFC 2782: A DNS RR for specifying the location of services](https://www.rfc-editor.org/rfc/rfc2782) — IETF. 2000. Accessed 2026-11-26.
- [Microsoft: Active Directory Domains and Trusts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-domains-and-trusts) — Microsoft. Accessed 2026-11-26.
- [MITRE ATT&CK T1482: Domain Trust Discovery](https://attack.mitre.org/techniques/T1482/) — MITRE. Accessed 2026-11-26.
- [MITRE ATT&CK T1018: Remote System Discovery](https://attack.mitre.org/techniques/T1018/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
