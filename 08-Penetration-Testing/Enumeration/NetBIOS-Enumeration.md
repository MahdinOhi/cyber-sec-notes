---
title: NetBIOS Enumeration
aliases:
  - NetBIOS Over TCP/IP Enumeration
  - NBT Enumeration
tags:
  - penetration-testing
  - enumeration
  - netbios
  - windows
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: intermediate
---

# NetBIOS Enumeration

> [!info]+ Key idea
>
> NetBIOS enumeration queries the legacy name service and session service to learn computer names, domain names, and services advertised by older Windows and Samba hosts. It is a supplementary source that must be corroborated with SMB and DNS data.

> [!warning]+ Authorized labs only
>
> Query only lab hosts you own or systems covered by written permission. Broadcast name queries can be seen by every host on the lab segment.

## 1. Fundamentals: What NetBIOS Is

NetBIOS (Network Basic Input/Output System) is a legacy API and naming scheme for local networks. It was designed in the 1980s for small broadcast networks. NetBIOS over TCP/IP, often called NBT, allows NetBIOS names to work across IP (Internet Protocol) networks. The underlying services still matter in some environments because old systems and certain Windows features use them.

NetBIOS defines three services. The name service registers and resolves names. The datagram service sends connectionless messages. The session service provides reliable connections. Enumeration focuses on the name service and session service because they reveal names and the browser list.

Ports matter. UDP (User Datagram Protocol) port 137 carries the name service. UDP port 138 carries the datagram service. TCP (Transmission Control Protocol) port 139 carries the session service. Modern SMB uses TCP port 445 directly. [[SMB-Enumeration]] covers the modern path.

A NetBIOS name is 16 bytes long. The first 15 bytes hold the name. The last byte is a suffix that identifies the service type. A computer name ends with the suffix `00`. A domain name may end with `00` or `1D`. A file server service ends with `20`. The browser service uses `1D`. Reading these suffixes is a core skill.

Use cases include discovering legacy hosts, finding domain names, and identifying file servers. A lab that includes an old Windows VM or Samba server will expose NetBIOS names. A modern environment may not. The tester records absence as a result.

### Legacy Status and Relevance

NetBIOS is deprecated. Microsoft disabled NetBIOS name resolution by default in recent Windows versions. DNS has replaced it. A tester who finds active NetBIOS in a lab has found a legacy configuration. That is a useful observation. In a client environment, active NetBIOS suggests older systems or compatibility settings. The tester does not assume vulnerability. The tester records the fact.

## 2. Core Theory: Names, Nodes, and Browsing

NetBIOS name registration is simple. A host broadcasts a name registration request when it starts. If another host owns the name, a conflict occurs. The host may defend its name. A name release message is sent on shutdown. A tester can query the name table of a lab host and read the registered names.

Name resolution has several node types. A broadcast node uses broadcasts for resolution. A point-to-point node uses a name server such as WINS (Windows Internet Name Service). A mixed node tries point-to-point first, then broadcast. A hybrid node tries broadcast first, then point-to-point. The node type affects what the tester sees from a remote position.

The browser service maintains a list of hosts that advertise themselves as servers. A master browser collects announcements. A client can query the master browser for the server list. In a lab, this reveals computer names and roles. The browser list is a snapshot and may be stale.

WINS is a central name server for NetBIOS names. A WINS server answers name queries without broadcast. A tester with authorized access can query WINS records. In modern networks, WINS is rare. Its presence is a legacy indicator.

Authentication boundaries are limited here. NetBIOS name queries are unauthenticated by design. The information is available to any host that can send the query. That is why the protocol produces useful data. The tester still needs authorization.

The following diagram shows a name query flow.

```mermaid
flowchart TD
  A["Tester sends name query"] --> B{"Name server configured"}
  B -->|Yes| C["Query WINS directly"]
  B -->|No| D["Broadcast query on lab segment"]
  C --> E["Read name and suffix"]
  D --> E
  E --> F["Compare with DNS and SMB data"]
  F --> G["Record host and role"]
```

The final comparison protects against stale data. A NetBIOS name without a matching DNS record or open port may be old.

## 3. Technical Internals: Name Encoding and Packets

NetBIOS names are encoded for transmission. Each character is padded to 16 bytes with spaces. Each byte is then split into two nibbles and encoded as two letters. The encoded name appears in packets as a long string. A tester rarely decodes this by hand. A tool displays the readable name and suffix.

A name query packet contains a transaction ID, flags, a question count, and the encoded name. The response contains answers with name, type, class, TTL, and address fields. The structure resembles DNS, which is why the protocols are often compared.

The session service uses TCP port 139. A client establishes a NetBIOS session after resolving the server name. SMB then runs over that session. The session setup includes a call name and a session number. Modern SMB on port 445 skips this layer.

The name table from a host lists every registered name and suffix. Reading it reveals the host name, domain or workgroup, file server service, and messenger service. Each entry is a small fact. The combination identifies the host's role.

### Node Types and Broadcast Behavior

A broadcast query reaches every host on the local segment. In a lab, this is safe. On a client network, it may be noisy and may cross segments through helpers. The tester confirms that broadcasts are allowed by the rules of engagement before using them. A directed query to a single lab host is quieter.

Broadcast responses can come from multiple hosts. A tester records the source address of each response. A host that answers for a name it does not own may be acting as a proxy or may be misconfigured. That is a useful observation.

### Comparing NetBIOS and DNS

NetBIOS and DNS both map names to addresses. DNS is hierarchical and scalable. NetBIOS is flat and broadcast-oriented. DNS names are case-insensitive but structured. NetBIOS names are 15 characters plus a suffix. A tester compares the two. Agreement raises confidence. Conflict suggests stale records or a legacy host.

## 4. Practical Implementation: NetBIOS Enumeration in a Lab

The lab has a Windows Server VM at `192.168.56.20` and a Samba VM at `192.168.56.10`. Both are on a host-only network. Written authorization is recorded.

```bash
# Query the NetBIOS name table of a lab host.
nbtstat -A 192.168.56.20

# Query names with a dedicated tool.
nbtscan 192.168.56.0/24

# List shares through the legacy session service.
smbclient -L \\\\192.168.56.10 -N
```

Purpose: `nbtstat -A` reads the remote name table. `nbtscan` queries multiple addresses. `smbclient` lists shares through SMB, which may use port 445 or 139 depending on configuration. Full tool documentation is in `05-Linux-and-Ethical-Hacking-Tools/`.

Privileges: no special privilege is needed. Broadcast queries may require the tool to bind to a local port.

Expected output: the name table lists a computer name, a workgroup or domain, and service suffixes. The scan lists names for both lab hosts. The share list shows SMB shares. All output described here is illustrative. No live execution occurred.

Interpretation rules: record the suffix beside each name. Compare with DNS names. Note stale entries. Treat the browser list as a snapshot.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| Querying outside the lab segment | Scope breach | Use the lab range only |
| Misreading suffixes | Wrong role assigned | Check a suffix table |
| Trusting a stale browser list | Wrong host inventory | Confirm with DNS and ports |
| Using broadcast on a client network | Noise and scope risk | Ask for permission first |

Defensive relevance: name queries appear in firewall logs and host logs. A defender can alert on repeated name table requests. The tester records the artifacts for the blue team.

## 5. Advanced Practice: Modern Context and Correlation

NetBIOS enumeration is now a supplementary technique. Most environments rely on DNS. A tester uses NetBIOS only when legacy hosts are in scope or when a lab deliberately includes them. The result is corroborated with [[SMB-Enumeration]], [[DNS-Enumeration]], and [[Active-Directory-Enumeration]].

LLMNR (Link-Local Multicast Name Resolution) and mDNS (multicast DNS) replaced some NetBIOS functions. They are separate protocols with separate security issues. The tester does not conflate them. A lab can include all three to compare behavior.

Cloud environments rarely expose NetBIOS. Security groups block the ports. The tester records absence. [[Cloud-Service-Enumeration]] covers cloud-specific checks.

Misconfigurations include exposed file server suffixes, stale browser entries, and WINS servers reachable from untrusted networks. Each is a configuration fact. Verification is required before a finding. [[Enumeration-Result-Analysis]] explains the judgment.

The link to vulnerability analysis is indirect. NetBIOS names help identify hosts and roles. [[Windows-Domain-Enumeration]] uses those names. [[Introduction-to-Vulnerability-Analysis]] explains the final handoff.

### Worked Lab Interpretation

An illustrative name table contains five entries. The first is `LABSRV00`, the computer name. The second is `LABDOM1D`, indicating a domain master browser. The third is `LABSRV20`, the file server service. The fourth is `WORKGROUP00`, a workgroup name. The fifth is `LABSRV03`, a messenger service. The tester records each entry and maps suffixes to roles.

The tester then queries DNS for `labsrv.lab.internal` and finds a matching address. The port scan shows port 445 open. Three independent sources agree. The tester records the host as confirmed. That is stronger than relying on the name table alone.

### Deprecation and Reporting

A report should state that NetBIOS was tested and whether it was available. If the protocol was absent, the tester writes that explicitly. A silent protocol is not the same as an untested one. The statement prevents a reader from assuming a gap in coverage.

### Historical Context and Modern Replacement

NetBIOS was created for small broadcast networks where every host could hear every other host. Name registration was a broadcast announcement. Name resolution was a broadcast question. There was no hierarchy and no central authority. NetBIOS over TCP/IP extended this model to routed networks by adding a name service and a session service. WINS later provided a central name server so that broadcasts could be reduced.

DNS replaced NetBIOS because it scales. DNS uses a hierarchy, caching, and authoritative servers. Microsoft began reducing NetBIOS dependence in modern Windows versions. Current releases disable NetBIOS name resolution by default on many configurations. A tester who finds active NetBIOS has found a legacy setting. That observation helps the client understand which systems still depend on old behavior. It does not automatically indicate a vulnerability.

The browser service is another legacy feature. It elected a master browser that kept a list of servers. Clients queried that list to find file and print services. Modern networks use DNS and directory services instead. A browser list in a lab is a useful teaching example. On a client network it may be stale and misleading.

### Evidence Quality and Corroboration

A NetBIOS name table is a snapshot. Entries can persist after a host changes address or role. A tester corroborates every name with two other sources. DNS resolution confirms whether the name is current. A port scan confirms whether the host is alive. SMB negotiation confirms whether a file service exists. Agreement across the three sources produces a strong host record.

Suffixes require careful reading. The same base name with different suffixes represents different services. A tester records the suffix beside every name. A host with a file server suffix and an open port 445 is a confirmed file server. A host with only a workstation suffix and no open ports is a name record. The two are different facts.

Broadcast responses can come from multiple hosts. The tester records the source address of each reply. A host that answers for a name it does not own may be a WINS proxy or may be misconfigured. That is an observation worth reporting. The tester does not act on it beyond the authorized scope.

### Defensive Perspective

A defender can reduce NetBIOS exposure by disabling NetBIOS over TCP/IP where it is not needed. Restricting UDP ports 137 and 138 and TCP port 139 at the perimeter prevents remote queries. Removing WINS reduces central exposure. These controls also remove legacy attack paths.

Detection is possible but often weak. Broadcast name queries are normal on legacy networks. A defender may alert on remote name table requests from a single address. The tester supplies the query list so the blue team can find matching logs. In a lab, the exercise demonstrates how much noise legacy protocols create.

### Reporting and Handoff

The report states whether NetBIOS was available and what it revealed. If the protocol was absent, the tester writes that explicitly. Silence from a tested protocol is a result. A gap in testing is not. This clarity prevents a reader from assuming incomplete coverage.

The handoff is indirect. NetBIOS names help identify hosts and roles for [[Windows-Domain-Enumeration]] and [[Active-Directory-Enumeration]]. [[Introduction-to-Vulnerability-Analysis]] explains the final step. [[False-Positives-and-False-Negatives]] explains why a stale browser entry must not become a finding.

### Historical Perspective

NetBIOS did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that a small broadcast domain was an acceptable security boundary. Later revisions added NetBIOS over TCP/IP, a name service, and a central WINS server. The standards that define it today are RFC 1001 and RFC 1002 together with the Microsoft specifications MS-NBT and MS-NBNS. A tester who reads the history understands why a NetBIOS suffix describes a service role that may no longer be active. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with NetBIOS enumeration. The first is trusting a browser list without checking the host. The correction is to confirm every name with DNS resolution and a port scan. The second is ignoring the suffix byte. The correction is to record the full name and the decoded suffix beside every entry. The third is sending broadcasts on a network that was not approved. The correction is to use directed queries to lab hosts and confirm that broadcasts are in scope. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from a NetBIOS name query tool is evidence with a source. The source is an unauthenticated reply from a legacy name service. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A name table that matches a DNS record and a live SMB port confirms the host role When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. stale name registrations and cached browser entries can survive long after a host changes address A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can disable NetBIOS over TCP/IP, block UDP 137 and 138 and TCP 139 at the perimeter, and alert on repeated name table requests from one address A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. NetBIOS names identify hosts and roles that feed domain enumeration and directory analysis [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Historical Perspective

NetBIOS did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that a small broadcast domain was an acceptable security boundary. Later revisions added NetBIOS over TCP/IP, a name service, and a central WINS server. The standards that define it today are RFC 1001 and RFC 1002 together with the Microsoft specifications MS-NBT and MS-NBNS. A tester who reads the history understands why a NetBIOS suffix describes a service role that may no longer be active. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with NetBIOS enumeration. The first is trusting a browser list without checking the host. The correction is to confirm every name with DNS resolution and a port scan. The second is ignoring the suffix byte. The correction is to record the full name and the decoded suffix beside every entry. The third is sending broadcasts on a network that was not approved. The correction is to use directed queries to lab hosts and confirm that broadcasts are in scope. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from a NetBIOS name query tool is evidence with a source. The source is an unauthenticated reply from a legacy name service. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A name table that matches a DNS record and a live SMB port confirms the host role When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. stale name registrations and cached browser entries can survive long after a host changes address A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can disable NetBIOS over TCP/IP, block UDP 137 and 138 and TCP 139 at the perimeter, and alert on repeated name table requests from one address A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. NetBIOS names identify hosts and roles that feed domain enumeration and directory analysis [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- Related: [[SMB-Enumeration]], [[DNS-Enumeration]], [[RPC-Enumeration]]
- Domain: [[Windows-Domain-Enumeration]], [[Active-Directory-Enumeration]]
- Quality: [[False-Positives-and-False-Negatives]], [[Enumeration-Result-Analysis]]
- Handoff: [[Introduction-to-Vulnerability-Analysis]]

## References

- [RFC 1001: Protocol Standard for a NetBIOS Service on a TCP/UDP Transport](https://www.rfc-editor.org/rfc/rfc1001) — IETF. 1987. Accessed 2026-11-26.
- [RFC 1002: Protocol Standard for a NetBIOS Service on a TCP/UDP Transport, Detailed Specifications](https://www.rfc-editor.org/rfc/rfc1002) — IETF. 1987. Accessed 2026-11-26.
- [MS-NBT: NetBIOS over TCP/IP Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-nbt/) — Microsoft. Accessed 2026-11-26.
- [MS-NBNS: NetBIOS Name Service Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-nbns/) — Microsoft. Accessed 2026-11-26.
- [MITRE ATT&CK T1018: Remote System Discovery](https://attack.mitre.org/techniques/T1018/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [Microsoft: NetBIOS over TCP/IP deprecated](https://learn.microsoft.com/en-us/windows-server/networking/technologies/netbios/) — Microsoft. Accessed 2026-11-26.
- [Samba Documentation](https://www.samba.org/samba/docs/) — Samba Team. Accessed 2026-11-26.
