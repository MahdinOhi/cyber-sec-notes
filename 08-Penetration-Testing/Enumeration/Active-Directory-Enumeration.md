---
title: Active Directory Enumeration
aliases:
  - AD Enumeration
  - Directory Service Enumeration
tags:
  - penetration-testing
  - enumeration
  - active-directory
  - windows
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: advanced
---

# Active Directory Enumeration

> [!info]+ Key idea
>
> Active Directory enumeration reads directory objects to map users, groups, computers, trusts, and policy. It builds on LDAP and DNS data and stays within the identity boundary supplied by the engagement.

> [!warning]+ Authorized labs only
>
> Query only lab directories or environments with written permission. Do not modify objects. Do not extract credentials or personal data beyond the engagement's rules.

## 1. Fundamentals: What Active Directory Is

Active Directory, often shortened to AD, is Microsoft's directory service. It stores objects such as users, groups, computers, and group policy objects. It provides authentication and authorization for Windows domains. [[Windows-Domain-Enumeration]] covers the domain-level view; this note covers the directory objects.

AD organizes objects into a forest, domains, and organizational units. A forest is the top-level boundary. A domain is a partition with its own user database. Organizational units, often shortened to OUs, are containers used for administration. A global catalog holds a partial copy of every domain in the forest.

AD uses LDAP (Lightweight Directory Access Protocol) for queries. [[LDAP-Enumeration]] explains the protocol. AD also uses DNS for service location and Kerberos for authentication. A tester combines all three. Port 389 carries LDAP. Port 636 carries LDAPS. Port 3268 carries the global catalog.

Use cases include mapping privileged groups, finding service accounts, identifying computer roles, and reading trust relationships. Each is a configuration or identity fact. The tester does not treat an object listing as proof of access. [[Enumeration-Result-Analysis]] explains the judgment.

Terminology includes object, attribute, distinguished name, SID (security identifier), SPN (service principal name), and group policy object. A distinguished name gives the full path to an object. A SID is a unique identity value. An SPN maps a service to an account.

## 2. Core Theory: Objects and Discovery

An AD object has a class and attributes. A user object has attributes such as `sAMAccountName`, `displayName`, and `memberOf`. A group object has members. A computer object names a machine. A tester queries the directory with LDAP filters and selects only needed attributes.

Discovery starts with the root DSE. It reveals the naming contexts and the forest root. The tester then searches each naming context. A search filter such as `(objectClass=user)` selects user objects. A filter such as `(objectCategory=Group)` selects groups. Narrow filters reduce load and data exposure.

SPNs are important. A service account may have an SPN that identifies the service and host. The tester records SPNs as identity facts. Discussion of weak service credentials belongs to later analysis. The tester does not request service tickets during enumeration. [[Active-Directory-Privilege-Escalation-Concepts]] covers later implications.

Group policy objects are stored as directory objects. A tester reads their names and links. Policy content requires access to the SYSVOL share and a separate authorized review. The tester records names only.

Trust relationships are directory objects with a direction and type. A tester records them without crossing the trust. [[Windows-Domain-Enumeration]] covers trust discovery from the host side.

The following diagram shows AD enumeration.

```mermaid
flowchart TD
  A["LDAP root DSE read"] --> B["Discover naming contexts"]
  B --> C["Search users with narrow filter"]
  B --> D["Search groups with narrow filter"]
  B --> E["Search computers and SPNs"]
  C --> F["Record identity facts"]
  D --> F
  E --> F
  F --> G["Read trust and policy object names"]
  G --> H["Apply identity boundary and data rules"]
```

The final step is a reminder that directory data is sensitive. The tester applies the rules of engagement to every query.

## 3. Technical Internals: Filters and Attributes

LDAP filters use a prefix notation. `(objectClass=person)` matches people. `(&(objectClass=user)(servicePrincipalName=*))` matches users with an SPN. `(memberOf=CN=Domain Admins,...)` matches group members. A tester builds filters that return a small set.

AD has special attribute classes. `sAMAccountName` is the pre-Windows 2000 logon name. `userPrincipalName` is the modern logon form. `distinguishedName` is the full path. `objectSid` is the binary SID. `whenCreated` and `lastLogon` are timestamps. A tester records only attributes needed for the engagement.

The global catalog answers queries across the forest. It returns a limited attribute set. A tester uses it when the full directory is not reachable. The result is partial and must be labelled.

Result codes matter. A size limit means the search was truncated. An authentication error means the bind failed. The tester records codes and adjusts queries.

### Authentication Boundaries

Anonymous AD access is rare in modern deployments. A tester usually needs a domain account. The account's privileges determine visibility. The report states the account class used, such as low-privilege domain user. A privileged account should not be used for routine enumeration.

## 4. Practical Implementation: AD Enumeration in a Lab

The lab has a Windows Server domain controller at `192.168.56.20` for `lab.internal`. A low-privilege lab user is available. Written authorization is recorded.

```powershell
# List user accounts with a native command.
Get-ADUser -Filter * -Properties sAMAccountName,lastLogon | Select-Object -First 20 sAMAccountName,lastLogon

# List domain groups.
Get-ADGroup -Filter * | Select-Object Name

# List domain controllers from DNS and directory data.
Get-ADDomainController -Filter *
```

Purpose: the Active Directory module queries the directory with the current account. `-Filter` selects objects. `Select-Object` limits output. Full tool documentation belongs in `05-Linux-and-Ethical-Hacking-Tools/` for cross-platform tools.

Privileges: a domain user account is sufficient for basic reads. No administrative rights are used.

Expected output: user names and logon timestamps. Group names. Domain controller names. All output described here is illustrative. No live execution occurred.

Interpretation rules: record the account used. Note any result limits. Do not export all attributes. Compare names with [[Windows-Domain-Enumeration]] results.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| Using a privileged account | Unnecessary risk | Use a low-privilege lab user |
| Broad filters | Heavy directory load | Narrow the filter |
| Ignoring size limits | Partial inventory | Record the limit |
| Treating an SPN as a credential | Serious error | Record it as an identity fact |

Defensive relevance: AD logs directory queries. A defender can alert on broad searches. The tester records the artifacts for the blue team.

## 5. Advanced Practice: Identity Risk and Handoff

AD enumeration changes the risk picture. A list of privileged groups identifies high-value accounts. A list of computers identifies systems of interest. A trust list identifies paths between domains. The tester records these facts without testing access.

Misconfigurations include stale accounts, excessive group membership, weak SPN assignments, and permissive directory ACLs. Each is a configuration fact. Verification requires client context. [[Enumeration-Result-Analysis]] explains the judgment.

Enterprise AD enumeration is a planned activity. The tester works from an identity inventory. Unexpected objects are reported and escalated. Data handling rules limit what appears in the report. [[Cloud-Service-Enumeration]] covers hybrid identity where cloud and directory meet.

The handoff is direct. Identity facts inform vulnerability analysis and privilege analysis. [[Introduction-to-Vulnerability-Analysis]] explains verification. [[Active-Directory-Privilege-Escalation-Concepts]] covers later privilege work. [[CVSS-v4.0]] scores confirmed findings.

### Historical Perspective

Active Directory did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that directory readers were administrators and that all objects were equally sensitive. Later revisions added delegated administration, attribute-level permissions, and read-only domain controllers. The standards that define it today are MS-ADTS and RFC 4511. A tester who reads the history understands why directory visibility is a function of the account used for the bind. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with directory enumeration. The first is exporting every attribute of every user. The correction is to select only the attributes needed for the engagement. The second is treating a group name as proof of membership. The correction is to read the member attribute when authorized. The third is requesting service tickets during enumeration. The correction is to record SPNs as identity facts and stop. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from a directory query tool with a lab account is evidence with a source. The source is LDAP search results from an authorized bind. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A computer object that matches a DNS name and a live host confirms the machine identity When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. replication delay can hide recent changes in a multi-controller domain A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can delegate read permissions narrowly, monitor broad searches, and review stale objects A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Identity facts frame risk and guide later privileged analysis [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Further Historical Perspective

Directory object context did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that object names carried the full meaning of an identity. Later revisions added attributes such as SID, SPN, and group membership that give identity depth. The standards that define it today are MS-DTYP and MS-ADTS. A tester who reads the history understands why a SID is stable across renames while a name is not. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Further Common Mistakes and Corrections

Beginners make predictable errors with AD object review. The first is relying only on display names. The correction is to record stable identifiers where policy allows. The second is assuming every SPN is weak. The correction is to evaluate SPNs with the client's account policy. The third is reading group policy files. The correction is to record policy names and links only. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Further Evidence, Corroboration, and Limits

Output from a directory search client is evidence with a source. The source is LDAP replies from an authorized bind. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A SID that matches across two object searches confirms the same identity When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. deleted objects may remain in recycle bins outside normal searches A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Further Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can review SPN assignments and group membership regularly A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Further Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Stable identity facts support defensible analysis [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Advanced Historical Perspective

Directory evidence strength did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that directory data was a direct reflection of the current environment. Later revisions added replication awareness and authoritative source tracking. The standards that define it today are MS-ADTS and Microsoft replication documentation. A tester who reads the history understands why directory replies describe replicated state, not necessarily the newest change. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Advanced Common Mistakes and Corrections

Beginners make predictable errors with directory evidence. The first is querying one controller and calling the result complete. The correction is to record the controller used and the query time. The second is treating object counts as a security metric. The correction is to describe counts as inventory data only. The third is mixing anonymous and authenticated results. The correction is to label each result with its bind type. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Advanced Evidence, Corroboration, and Limits

Output from a directory query tool is evidence with a source. The source is LDAP replies from a specific controller. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. Two controllers returning the same object count supports a consistent directory view When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. a controller under replication load may return stale data A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Advanced Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can monitor replication health and review directory read permissions A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Advanced Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Labelled directory evidence supports defensible identity conclusions [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- Protocol foundation: [[LDAP-Enumeration]], [[DNS-Enumeration]], [[SMB-Enumeration]], [[RPC-Enumeration]]
- Domain context: [[Windows-Domain-Enumeration]], [[NetBIOS-Enumeration]]
- Identity: [[Linux-System-Enumeration]], [[Cloud-Service-Enumeration]]
- Quality: [[False-Positives-and-False-Negatives]], [[Enumeration-Result-Analysis]]
- Handoff: [[Introduction-to-Vulnerability-Analysis]]

## References

- [MS-ADTS: Active Directory Technical Specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-26.
- [RFC 4511: Lightweight Directory Access Protocol](https://www.rfc-editor.org/rfc/rfc4511) — IETF. 2006. Accessed 2026-11-26.
- [Microsoft: Active Directory Schema](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-the-active-directory-schema) — Microsoft. Accessed 2026-11-26.
- [MITRE ATT&CK T1087.002: Domain Account](https://attack.mitre.org/techniques/T1087/002/) — MITRE. Accessed 2026-11-26.
- [MITRE ATT&CK T1482: Domain Trust Discovery](https://attack.mitre.org/techniques/T1482/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [Microsoft PowerShell Active Directory Module Documentation](https://learn.microsoft.com/en-us/powershell/module/activedirectory/) — Microsoft. Accessed 2026-11-26.
