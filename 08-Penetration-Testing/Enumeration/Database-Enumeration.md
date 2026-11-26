---
title: Database Enumeration
aliases:
  - Database Service Enumeration
  - DBMS Enumeration
tags:
  - penetration-testing
  - enumeration
  - database
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: intermediate
---

# Database Enumeration

> [!info]+ Key idea
>
> Database enumeration identifies the database management system, its release, and its exposed configuration. Most detailed facts require authentication, so the tester records which boundary produced each observation.

> [!warning]+ Authorized labs only
>
> Query only lab databases or systems with written permission. Do not extract data. Do not test credentials during enumeration.

## 1. Fundamentals: What Databases Expose

A database management system, often shortened to DBMS, stores and serves structured data. Common examples include MySQL, PostgreSQL, Microsoft SQL Server, Oracle Database, Redis, and MongoDB. Each listens on a network port and speaks its own protocol. Database enumeration identifies which system is present and what it reveals before authentication.

Ports provide the first hint. MySQL commonly uses 3306. PostgreSQL uses 5432. Microsoft SQL Server uses 1433. Oracle Database uses 1521 for the listener. Redis uses 6379. MongoDB uses 27017. These are conventions. [[Service-Enumeration]] explains why a port number is a hypothesis rather than a fact.

Most database protocols send a handshake before authentication. MySQL sends a binary packet containing a version string. SQL Server returns a pre-login response with version information. Redis responds to an INFO command with configuration text. PostgreSQL may return version data in an error or a startup response. Each is a self-reported fact.

Authentication boundaries are central. An unauthenticated probe may reveal only a version. An authenticated session can reveal databases, tables, users, and permissions. Credentials must be supplied under the rules of engagement. The report must state which boundary produced each fact.

Use cases include building a data-store inventory, identifying outdated software, and finding exposed management interfaces. A tester does not read table contents during enumeration. [[Enumeration-Result-Analysis]] explains the judgment.

## 2. Core Theory: Handshakes and Boundaries

A database connection begins with a protocol handshake. The client announces capabilities. The server returns a greeting or a negotiation packet. The version string in that reply is the primary enumeration target. Some systems hide it. A tester marks it unknown rather than guessing.

After the handshake, authentication occurs. A successful login creates a session. The tester may then query system catalogs for database names and roles. This is deeper enumeration and requires explicit authorization. The tester uses a low-privilege lab account where possible.

Network exposure is a configuration question. A database that listens on all interfaces is reachable from any host that can route to it. A database bound to localhost is not remotely reachable. The tester records the observed reachability. [[Port-Enumeration]] explains how reachability is determined.

The following diagram shows the database enumeration path.

```mermaid
flowchart TD
  A["Database port open"] --> B["Send protocol handshake"]
  B --> C["Read version or greeting"]
  C --> D{"Credentials supplied"}
  D -->|No| E["Record unauthenticated version"]
  D -->|Yes| F["Record authenticated inventory"]
  E --> G["Corroborate with scan signature"]
  F --> G
  G --> H["Note data access boundary"]
```

The diagram ends at the boundary. Data extraction is a separate activity.

## 3. Technical Internals: Protocol Differences

MySQL sends a handshake packet on connection. The packet contains a protocol version, a server version string, a connection ID, and an authentication nonce. The version string is readable in a protocol-aware tool. A raw socket shows binary data.

SQL Server uses the TDS (Tabular Data Stream) protocol. The pre-login response carries version information and instance data. A named instance may require the SQL Browser service on UDP (User Datagram Protocol) port 1434 to discover its dynamic port.

Oracle uses a listener on port 1521. The listener accepts a connection request and may redirect the client to another port for the database instance. Version data may appear in listener responses. [[RPC-Enumeration]] explains similar dynamic port behavior in a different protocol family.

Redis uses a simple text protocol. The INFO command returns a block of key-value lines including the Redis version, operating system, and configuration values. An unauthenticated Redis instance exposes this to any client. The tester records the version without changing data.

PostgreSQL uses a startup message. An error response may reveal the version. The server may require SSL negotiation first. The tester records the behavior.

MongoDB speaks a binary protocol. An unauthenticated instance may answer a hello command with build information. The tester uses a protocol-aware client.

### Version Reliability

A version string is self-reported. A vendor may backport fixes without changing the number. A proxy may rewrite the greeting. The tester corroborates with a version-detection scan and the client inventory. [[Version-Detection]] explains the process.

## 4. Practical Implementation: Database Enumeration in a Lab

The lab has a MySQL server at `192.168.56.10` and a Redis server at `192.168.56.11`. Written authorization is recorded. A lab-only account exists for MySQL.

```bash
# Version detection on database ports.
nmap -sV -p 3306,5432,1433,6379 192.168.56.10

# Query Redis INFO in the lab.
redis-cli -h 192.168.56.11 INFO server

# Connect to MySQL with a lab account and read the version.
mysql -h 192.168.56.10 -u labuser -p -e "SELECT VERSION();"
```

Purpose: Nmap correlates protocol replies with signatures. redis-cli sends INFO. The MySQL client queries a version function. Full tool documentation is in `05-Linux-and-Ethical-Hacking-Tools/`.

Privileges: no special privilege is needed. The password is lab-only.

Expected output: Nmap reports service versions. Redis INFO returns text lines. MySQL returns a version string. All output described here is illustrative. No live execution occurred.

Interpretation rules: record the version source. Note whether authentication was required. Do not read table data. Note any error codes.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| Using a raw socket on a binary protocol | Garbage output | Use a protocol-aware client |
| Querying without authorization | Policy breach | Use lab credentials only |
| Trusting a version alone | False finding | Corroborate and verify advisory |
| Ignoring named instances | Missed service | Check the browser service where relevant |

Defensive relevance: database servers log connection attempts and errors. A defender can alert on repeated unauthenticated probes. The tester records the artifacts.

## 5. Advanced Practice: Exposure and Handoff

Exposed databases are common in misconfigured labs. A tester records the listening interface, the authentication requirement, and the version. Each is a configuration fact. A finding requires verification and business context. [[Enumeration-Result-Analysis]] explains the judgment.

Enterprise database inventories are usually maintained by the client. The tester compares scan results with the inventory. An unlisted database is an inventory discrepancy. The tester records it and asks before probing further.

Cloud managed databases expose endpoints rather than hosts. TLS is often required. [[Cloud-Service-Enumeration]] covers that path. The tester records the endpoint and the provider.

The handoff to vulnerability analysis is direct. A verified version narrows the advisory set. [[Introduction-to-Vulnerability-Analysis]] explains verification. [[False-Positives-and-False-Negatives]] explains why a version alone is not a finding.

### Historical Perspective

Database services did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that a database was reachable only from hosts that needed it. Later revisions added authentication, transport encryption, and host-based access lists. The standards that define it today are the vendor protocol specifications for MySQL, PostgreSQL, TDS, and Redis. A tester who reads the history understands why a handshake packet reveals configuration before any query is run. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with database enumeration. The first is reading table contents during enumeration. The correction is to stop at version and configuration metadata. The second is assuming a port number proves the product. The correction is to confirm with a protocol handshake. The third is testing default credentials. The correction is to leave credential testing to a separate authorized activity. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from a protocol-aware database client is evidence with a source. The source is the server handshake and version response. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A version string that agrees with a scan signature and a lab inventory entry is a strong fact When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. a proxy may terminate the protocol and present its own version A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can bind databases to trusted interfaces, require authentication and TLS, and log failed connection attempts A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. A verified database release supports targeted advisory checks [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Further Historical Perspective

Database deployment models did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that a database server was a single process on a single fixed port. Later revisions added named instances, listeners, and managed endpoints. The standards that define it today are vendor documentation for SQL Server, Oracle, and PostgreSQL. A tester who reads the history understands why a listener may redirect a client to a different port than the one initially probed. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Further Common Mistakes and Corrections

Beginners make predictable errors with database exposure review. The first is probing only the default port. The correction is to check for a discovery service where the product uses one. The second is assuming managed services expose the same metadata as self-hosted ones. The correction is to record the provider and the observed endpoint. The third is copying configuration values into the report. The correction is to record only the facts needed to explain exposure. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Further Evidence, Corroboration, and Limits

Output from a protocol-aware client and a scan is evidence with a source. The source is the handshake and the discovery service reply. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A listener redirect that matches a documented instance name confirms the deployment model When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. managed services may hide the underlying engine version A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Further Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can restrict endpoints, require TLS, and monitor connection attempts to database ports A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Further Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Deployment context decides how a version fact should be interpreted [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Advanced Historical Perspective

Database version verification did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that a version string always matched the installed code. Later revisions added vendor patch tracking and authenticated build checks. The standards that define it today are vendor security bulletins and NIST SP 800-115. A tester who reads the history understands why a backported fix can leave an old version string with current code. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Advanced Common Mistakes and Corrections

Beginners make predictable errors with database version claims. The first is reporting a CVE from a greeting alone. The correction is to check the vendor advisory and the patch state. The second is ignoring the distribution packaging string. The correction is to record the full version text. The third is assuming an unknown version means a safe system. The correction is to state the gap and ask the client for configuration data. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Advanced Evidence, Corroboration, and Limits

Output from a protocol-aware version query is evidence with a source. The source is the server handshake and an authenticated build query. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A version string that matches the client patch record confirms the deployed release When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. managed services may not expose the underlying build number A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Advanced Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can maintain patch records and correlate them with observed service versions A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Advanced Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Verified version data is the foundation of a defensible advisory check [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- Related: [[Service-Enumeration]], [[Version-Detection]], [[Banner-Grabbing]], [[TCP-Enumeration]]
- Contrast: [[NFS-Enumeration]], [[RPC-Enumeration]]
- Quality: [[False-Positives-and-False-Negatives]], [[Enumeration-Result-Analysis]]
- Handoff: [[Introduction-to-Vulnerability-Analysis]]

## References

- [MySQL Protocol Documentation](https://dev.mysql.com/doc/dev/mysql-server/latest/PAGE_PROTOCOL.html) — Oracle. Accessed 2026-11-26.
- [PostgreSQL Protocol Documentation](https://www.postgresql.org/docs/current/protocol.html) — PostgreSQL Global Development Group. Accessed 2026-11-26.
- [Microsoft SQL Server TDS Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-tds/) — Microsoft. Accessed 2026-11-26.
- [Redis Protocol Specification](https://redis.io/docs/latest/develop/reference/protocol-spec/) — Redis. Accessed 2026-11-26.
- [Oracle Database Net Services Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/) — Oracle. Accessed 2026-11-26.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
