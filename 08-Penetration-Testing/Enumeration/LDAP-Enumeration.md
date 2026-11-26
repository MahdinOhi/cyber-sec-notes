---
title: LDAP Enumeration
aliases:
  - Lightweight Directory Access Protocol Enumeration
  - Directory Enumeration
tags:
  - penetration-testing
  - enumeration
  - ldap
  - active-directory
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: intermediate
---

# LDAP Enumeration

> [!info]+ Key idea
>
> LDAP enumeration binds to a directory service and searches its entries to reveal users, groups, computers, and policy objects. Anonymous access reveals little; authenticated access reveals much, so the boundary must be recorded.

> [!warning]+ Authorized labs only
>
> Query only lab directories or directories covered by written permission. Do not modify entries. Do not export personal data beyond what the engagement allows.

## 1. Fundamentals: What LDAP Is

LDAP (Lightweight Directory Access Protocol) is a protocol for reading and maintaining distributed directory information. A directory is a database optimized for read-heavy lookups. It stores entries such as users, groups, computers, and policies. Active Directory (AD) is Microsoft's directory service. OpenLDAP and 389 Directory Server are common alternatives.

LDAP runs over TCP (Transmission Control Protocol) port 389 by default. LDAPS (LDAP over TLS) uses port 636. StartTLS can upgrade a plain connection to TLS (Transport Layer Security). [[Active-Directory-Enumeration]] covers AD-specific analysis; this note covers the protocol.

The directory is organized as a tree called the DIT (Directory Information Tree). Each entry has a DN (distinguished name) that gives its full path. The RDN (relative distinguished name) is the last component. Entries have attributes, and each attribute has one or more values. Object classes define which attributes an entry may hold.

A base DN is the starting point for a search. A common AD base DN is `DC=lab,DC=internal`. A tester discovers the base DN from the root DSE (Directory System Agent specific entry), which is available without authentication on many servers.

Use cases include mapping users and groups, finding computers, reading group policy names, and locating service accounts. A tester who finds a large directory has a rich source of leads. Each lead still requires verification. [[Windows-Domain-Enumeration]] continues the domain work.

### Directory Concepts for Beginners

A directory differs from a relational database. A relational database uses tables and joins. A directory uses a hierarchy and filters. A query names a starting point, a search scope, a filter, and a list of attributes to return. The response is a set of entries. The model is simple but the terminology is dense. A tester learns the vocabulary before interpreting output.

## 2. Core Theory: Bind and Search

An LDAP session begins with a bind. The bind establishes the identity used for the session. Several bind types exist. An anonymous bind uses no credentials. A simple bind uses a DN and password. A SASL (Simple Authentication and Security Layer) bind supports stronger mechanisms such as Kerberos. The bind result determines what the tester can see.

After binding, the tester sends a search request. The request contains the base DN, the scope, the filter, the attributes, and size and time limits. The scope may be base (only the entry), one (immediate children), or subtree (all descendants). The filter uses a prefix notation such as `(objectClass=person)`.

The root DSE is a special entry returned when the base DN is empty and the scope is base. It advertises naming contexts, supported features, and the server's directory type. This is the first enumeration step because it reveals the base DN without credentials.

Anonymous access varies. Some servers allow an anonymous bind but restrict searches. Others allow broad searches. Active Directory historically allowed anonymous reads in some configurations. A tester records exactly what was visible without credentials.

Authentication boundaries are critical. An unauthenticated search may reveal the root DSE and schema names. An authenticated search may reveal every user and group. The report must state which boundary produced each fact. Credentials must be supplied under the rules of engagement.

The following diagram shows the bind and search flow.

```mermaid
flowchart TD
  A["Port 389 open"] --> B["Query root DSE anonymously"]
  B --> C["Discover base DN and capabilities"]
  C --> D["Attempt bind"]
  D --> E{"Bind type"}
  E -->|Anonymous| F["Record anonymous visibility"]
  E -->|Authenticated| G["Record authenticated visibility"]
  F --> H["Search with filter and scope"]
  G --> H
  H --> I["Record entries and attributes"]
  I --> J["Correlate with SRV and SMB data"]
```

The diagram separates the two boundaries. A reviewer can see which results required credentials.

## 3. Technical Internals: Messages and Filters

LDAP messages are encoded with BER (Basic Encoding Rules). A message contains an integer ID, a protocol operation, and the operation's parameters. A tester rarely reads the raw encoding. A client tool presents the decoded result. Understanding the structure helps when a tool fails or returns an unusual error.

Search filters use a compact grammar. `(objectClass=user)` matches user entries. `(cn=*lab*)` matches names containing lab. `(&(objectClass=user)(memberOf=...))` combines conditions. `(!(objectClass=computer))` excludes computers. A tester builds filters that return a small, relevant set instead of the whole directory.

Result codes appear in responses. Success is zero. `invalidCredentials` is 49. `sizeLimitExceeded` is 4. `noSuchObject` is 32. The tester records these codes because they explain why a query returned nothing. A size limit means the search succeeded but was truncated. It is not an empty directory.

### SRV Records and Service Location

Active Directory publishes LDAP servers through DNS SRV records. A record such as `_ldap._tcp.lab.internal` points to a host and port. [[DNS-Enumeration]] explains how to find it. The tester uses SRV data to locate a directory server before binding. That is more reliable than guessing an address.

LDAPS and StartTLS affect the wire. With LDAPS, the whole session is encrypted from the start. With StartTLS, the tester binds first and then upgrades. A tester records which transport was used. An unencrypted bind sends credentials in cleartext, so the tester uses only lab credentials on a plain connection.

### Schema and Classes

The schema defines object classes and attributes. A tester can read the schema if policy allows. Schema entries reveal the directory's extensions. Custom attributes may reveal the organization's applications. The tester records schema observations without exporting large volumes of data.

## 4. Practical Implementation: LDAP Enumeration in a Lab

The lab has a Windows Server VM acting as a domain controller at `192.168.56.20`. A test user account and password are provided for the lab. Written authorization is recorded. A snapshot exists.

```bash
# Read the root DSE without credentials.
ldapsearch -x -H ldap://192.168.56.20 -b "" -s base "(objectClass=*)"

# Bind with lab credentials and list users.
ldapsearch -x -H ldap://192.168.56.20 -D "CN=labuser,OU=Users,DC=lab,DC=internal" -w LABONLY -b "DC=lab,DC=internal" "(objectClass=user)" cn sAMAccountName

# Query an SRV record for the lab domain.
dig @192.168.56.20 _ldap._tcp.lab.internal SRV
```

Purpose: `ldapsearch -x` uses a simple bind. `-H` gives the server URL. `-b` gives the base DN. `-s base` limits scope. `-D` and `-w` supply credentials. The filter and attribute list select the data. Full tool documentation is in `05-Linux-and-Ethical-Hacking-Tools/`.

Privileges: no special privilege is needed. The password shown is a lab-only value. No real credential appears in this note.

Expected output: the root DSE returns naming contexts. The authenticated search returns user entries with common names and account names. The SRV query returns a server name and port. All output described here is illustrative. No live execution occurred.

Interpretation rules: record the bind type used for each query. Record the base DN and filter. Note any size limit. Compare the SRV target with the server address.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| Wrong base DN | No results | Read root DSE first |
| Bind with wrong DN | Invalid credentials | Check the lab account format |
| Filter too broad | Huge output | Narrow the filter |
| Plain bind on a real network | Credential exposure | Use StartTLS or LDAPS |

Defensive relevance: directory servers log binds and searches. A defender can alert on anonymous root DSE queries and broad searches. The tester records the artifacts so a blue team can validate detection.

## 5. Advanced Practice: Boundaries and Scale

LDAP enumeration is powerful because directories hold identity data. That power creates responsibility. A tester limits searches to attributes needed for the engagement. Exporting every attribute of every user is rarely justified. The report describes patterns, not personal data.

Group membership is a common focus. A tester reads group entries to understand privileged roles. In AD, groups such as Domain Admins and Enterprise Admins matter. The tester records group names and member counts. [[Active-Directory-Privilege-Escalation-Concepts]] covers later analysis.

Kerberos binding is the strongest option in a domain environment. SASL GSSAPI binds use the tester's ticket rather than a password. That avoids exposing a password on the wire. The tester uses it when the lab supports it and the rules of engagement allow it.

Misconfigurations include anonymous reads, weak service accounts exposed through attributes, and overly broad search permissions. Each is a configuration fact. Verification is required before reporting. [[Enumeration-Result-Analysis]] explains the judgment.

The link to vulnerability analysis is direct. Directory exposure changes the risk of further attacks. [[Introduction-to-Vulnerability-Analysis]] explains the handoff. [[False-Positives-and-False-Negatives]] explains why a single LDAP result is not a finding.

### Enterprise Scale

A large directory may hold hundreds of thousands of entries. A tester uses narrow filters and paged results. Size limits and time limits protect the server. The tester records the limits encountered. A search that hits a size limit is not a complete inventory. The report states that limitation.

### Modern Defenses

Modern AD deployments restrict anonymous access by default. LDAPS is common. Logging of directory queries is standard. The tester adapts by using client-provided accounts and by working in a lab. Where a control blocks a query, the tester records it as evidence of the control.

### Historical Context and Directory Evolution

LDAP grew out of earlier directory access protocols. It was designed to be lightweight compared with its predecessors. The model borrowed from the X.500 directory concept but used a simpler protocol over TCP/IP. Active Directory adopted LDAP as its primary access protocol. OpenLDAP and other implementations followed the same standards. That shared standard is why the same client tool can query different directory products.

The directory model shaped enumeration. A relational database user expects tables. A directory user expects a tree of entries with distinguished names. Searches use a base, a scope, and a filter. The result is a set of entries with attributes. A tester who understands the model builds narrow queries. A tester who does not may request the whole directory and overwhelm the service.

Security evolved with the model. Early deployments allowed broad anonymous reads. Modern deployments restrict anonymous access by default. Simple binds send passwords in cleartext unless TLS is used. SASL binds and Kerberos avoid that exposure. A tester records the bind method because it affects both evidence strength and credential safety.

### Evidence Quality and Corroboration

Directory results are sensitive to identity. An anonymous bind may expose only the root DSE. An authenticated bind may expose the entire user population. The evidence table must record the bind type and the account. A reviewer who ignores this field may misjudge exposure.

Corroboration comes from several sources. DNS SRV records identify LDAP servers. SMB and NetBIOS identify the domain. Kerberos configuration identifies the realm. When these sources agree, the directory location is strong. Attribute values also need corroboration. A user's common name is a directory claim. A login test would be a separate authorized activity.

Size limits affect completeness. A search that stops at a limit is a partial result. The tester records the limit and the number of entries returned. The report states that the inventory may be incomplete. A partial result is honest. A silent truncation is a defect.

### Defensive Perspective

A defender restricts anonymous binds, enforces LDAPS or StartTLS, and limits which accounts can read sensitive attributes. Query logging is standard in modern directory services. A tester can provide the exact filters used so the blue team can build alerts. Repeated broad searches from one source are a useful detection signal.

Authentication policy is the main control. Kerberos binding avoids password exposure. Privileged accounts should not be used for routine enumeration. The tester uses a low-privilege lab account for most queries. That practice mirrors real defensive guidance and limits the impact of a mistake.

### Reporting and Handoff

A directory report describes structure and exposure, not personal data. The finding names the base DN, the bind type, and the attribute classes that were visible. It explains the business impact of identity exposure. It does not list every user. The client already owns that data and does not need it repeated.

The handoff is direct. Identity data changes the risk of later attacks. [[Active-Directory-Enumeration]] continues the analysis. [[Introduction-to-Vulnerability-Analysis]] verifies findings. [[False-Positives-and-False-Negatives]] explains why a single search result is not a finding. [[CVSS-v4.0]] scores verified issues.

### Historical Perspective

LDAP did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that directory reads were harmless and that most clients were inside a trusted network. Later revisions added simple authentication, TLS protection, SASL mechanisms, and Kerberos binding. The standards that define it today are RFC 4510, RFC 4511, RFC 4512, and RFC 4513. A tester who reads the history understands why the visibility of a directory entry depends on the identity that performed the bind. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with LDAP enumeration. The first is using the whole directory as a search base without a filter. The correction is to discover the base DN from the root DSE and use a narrow filter. The second is forgetting to record the bind type. The correction is to write the bind method and account beside every search result. The third is sending a simple bind password over an unprotected connection. The correction is to use StartTLS, LDAPS, or a Kerberos bind in the lab. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from an LDAP search client is evidence with a source. The source is the directory's response to a bind and a filtered search. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. An SRV record that points to a server which answers an authenticated search confirms the directory location When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. size limits and time limits can truncate a search without producing an error A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can restrict anonymous binds, require TLS, limit sensitive attributes, and alert on broad repeated searches from a single source A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Directory exposure changes the risk of identity-based attacks and guides domain analysis [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Historical Perspective

LDAP did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that directory reads were harmless and that most clients were inside a trusted network. Later revisions added simple authentication, TLS protection, SASL mechanisms, and Kerberos binding. The standards that define it today are RFC 4510, RFC 4511, RFC 4512, and RFC 4513. A tester who reads the history understands why the visibility of a directory entry depends on the identity that performed the bind. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with LDAP enumeration. The first is using the whole directory as a search base without a filter. The correction is to discover the base DN from the root DSE and use a narrow filter. The second is forgetting to record the bind type. The correction is to write the bind method and account beside every search result. The third is sending a simple bind password over an unprotected connection. The correction is to use StartTLS, LDAPS, or a Kerberos bind in the lab. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from an LDAP search client is evidence with a source. The source is the directory's response to a bind and a filtered search. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. An SRV record that points to a server which answers an authenticated search confirms the directory location When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. size limits and time limits can truncate a search without producing an error A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can restrict anonymous binds, require TLS, limit sensitive attributes, and alert on broad repeated searches from a single source A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Directory exposure changes the risk of identity-based attacks and guides domain analysis [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- Related: [[DNS-Enumeration]], [[SMB-Enumeration]], [[NetBIOS-Enumeration]]
- Domain: [[Windows-Domain-Enumeration]], [[Active-Directory-Enumeration]], [[RPC-Enumeration]]
- Quality: [[False-Positives-and-False-Negatives]], [[Enumeration-Result-Analysis]]
- Handoff: [[Introduction-to-Vulnerability-Analysis]]

## References

- [RFC 4511: Lightweight Directory Access Protocol](https://www.rfc-editor.org/rfc/rfc4511) — IETF. 2006. Accessed 2026-11-26.
- [RFC 4512: Directory Information Models](https://www.rfc-editor.org/rfc/rfc4512) — IETF. 2006. Accessed 2026-11-26.
- [RFC 4510: Lightweight Directory Access Protocol Technical Specification](https://www.rfc-editor.org/rfc/rfc4510) — IETF. 2006. Accessed 2026-11-26.
- [RFC 4513: LDAP Authentication Methods](https://www.rfc-editor.org/rfc/rfc4513) — IETF. 2006. Accessed 2026-11-26.
- [MS-ADTS: Active Directory Technical Specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-26.
- [MITRE ATT&CK T1087.002: Domain Account](https://attack.mitre.org/techniques/T1087/002/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [OpenLDAP Software Documentation](https://www.openldap.org/doc/) — OpenLDAP Project. Accessed 2026-11-26.
