---
title: RPC Enumeration
aliases:
  - Remote Procedure Call Enumeration
  - ONC RPC Enumeration
tags:
  - penetration-testing
  - enumeration
  - rpc
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: intermediate
---

# RPC Enumeration

> [!info]+ Key idea
>
> RPC enumeration queries service registries to learn which programs are available and which ports they currently use. It is a discovery layer for services such as NFS and for Windows endpoint mapping.

> [!warning]+ Authorized labs only
>
> Query only lab servers or systems with written permission. Do not invoke procedures that change state.

## 1. Fundamentals: What RPC Is

RPC (Remote Procedure Call) is a mechanism that lets a program call a procedure on another host as if it were local. ONC RPC (Open Network Computing Remote Procedure Call) is the Unix-style implementation. Microsoft RPC is the Windows-style implementation. Both expose registries that a tester can query.

The ONC portmapper listens on TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) port 111. Services register with it when they start. A client asks the portmapper which port hosts a given program number and version. This dynamic mapping is the enumeration target. [[NFS-Enumeration]] depends on it.

Microsoft RPC uses an endpoint mapper on TCP port 135. It maps interface UUIDs (universally unique identifiers) to dynamic ports. Windows services such as SMB-related administration interfaces register there. [[SMB-Enumeration]] and [[Active-Directory-Enumeration]] connect to this world.

Terminology includes program number, version, procedure, endpoint, and UUID. A program number identifies a service family. A version distinguishes releases. A procedure is an operation. An endpoint is the port where a service listens.

Use cases include finding hidden services, mapping dynamic ports, and identifying Windows administration interfaces. A tester records the registered programs and endpoints. The tester does not call procedures that change state.

## 2. Core Theory: Registries and Dynamic Ports

A dynamic port is chosen at service start. Without a registry, a client would not know where to connect. The portmapper solves that problem. It holds a table of program numbers, versions, protocols, and ports. A query returns the current mapping.

ONC RPC program numbers are standardized. Program 100000 is the portmapper. Program 100003 is NFS. Program 100005 is MOUNT. A tester who knows these numbers can interpret a registry dump. Unknown numbers are recorded without interpretation.

The Windows endpoint mapper performs a similar role. It maps interface UUIDs to endpoints. A tester queries it to find services such as remote administration interfaces. The result is a list of UUIDs and ports. Interpretation requires a mapping table.

Dynamic ports complicate firewall policy. An administrator must allow the portmapper and a range of dynamic ports. A tester records which ports are registered. That fact helps explain scan results. [[Port-Enumeration]] covers port discovery.

The following diagram shows a portmapper query.

```mermaid
flowchart TD
  A["Port 111 reachable"] --> B["Query portmap program list"]
  B --> C["Read program numbers and versions"]
  C --> D["Match known program numbers"]
  D --> E["Find NFS and MOUNT entries"]
  E --> F["Query dynamic ports"]
  F --> G["Record services and endpoints"]
  G --> H["Do not invoke state-changing procedures"]
```

The diagram ends before procedure calls. That boundary keeps enumeration safe.

## 3. Technical Internals: Program Numbers and Matching

A portmapper reply contains entries with a program number, a version, a protocol, and a port. A tester records all four fields. The protocol matters because TCP and UDP registrations can differ. A service may register on both.

Program numbers are assigned by a registry. Common values are easy to read. NFS version 3 is program 100003 version 3. The MOUNT protocol is program 100005 version 1 or 3. A tester matches only the numbers it can verify. Guessing an unknown number is poor practice.

Windows endpoint mapping uses UUIDs instead of program numbers. Each RPC interface has a UUID and a version. A tester records the values and compares them with Microsoft documentation. Many interfaces are legitimate admin services. Presence is a configuration fact.

Record marking is part of RPC transport over TCP. Each record begins with a header that states whether it is the last fragment and how long it is. A tester rarely reads this directly. A protocol-aware tool handles it.

### Dynamic Port Ranges

Operating systems choose dynamic ports from a configured range. Linux commonly uses a range starting at 32768. Windows may use a range above 49152. The exact range is configuration. The tester records the observed ports and does not assume the default.

## 4. Practical Implementation: RPC Enumeration in a Lab

The lab has a Linux NFS server at `192.168.56.10` and a Windows VM at `192.168.56.20`. Written authorization is recorded.

```bash
# List ONC RPC programs on the Linux lab host.
rpcinfo -p 192.168.56.10

# Query NFS program information specifically.
rpcinfo -t 192.168.56.10 nfs 3

# Confirm the Windows endpoint mapper port.
nmap -sV -p 135 192.168.56.20
```

Purpose: `rpcinfo -p` dumps the portmapper table. `rpcinfo -t` tests a specific program over TCP. Nmap identifies the RPC endpoint mapper service. Full tool documentation is in `05-Linux-and-Ethical-Hacking-Tools/`.

Privileges: no special privilege is needed.

Expected output: the RPC dump lists programs with ports and protocols. The targeted query confirms NFS. The scan reports the endpoint mapper. All output described here is illustrative. No live execution occurred.

Interpretation rules: record program, version, protocol, and port. Do not interpret unknown programs. Do not call procedures.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| Scanning dynamic ports without the registry | Missed services | Query the portmapper first |
| Calling a state-changing procedure | Scope breach | Limit work to registry queries |
| Ignoring UDP registrations | Incomplete map | Check both protocols |
| Guessing program numbers | Wrong labels | Use a documented mapping |

Defensive relevance: RPC registries can be restricted by policy. A defender can alert on portmap dumps. The tester records the artifacts.

## 5. Advanced Practice: Hidden Services and Handoff

RPC enumeration often reveals services that a port scan missed because they run on dynamic ports. A tester uses that information to update the service inventory. [[Enumeration-Result-Analysis]] explains the correlation.

Misconfigurations include exposing the portmapper to untrusted networks and registering services with broad access lists. Each is a configuration fact. Verification is required. [[Introduction-to-Vulnerability-Analysis]] explains the handoff.

Windows RPC endpoints support many administration functions. A tester records the UUIDs without invoking them. Further use belongs to a separate authorized phase. [[Active-Directory-Enumeration]] covers domain-level analysis.

The link to vulnerability analysis is indirect. RPC data identifies software and exposure. [[False-Positives-and-False-Negatives]] explains why a registered program is not a finding by itself.

### Historical Perspective

RPC services did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that clients could discover service ports by convention. Later revisions added a central registry of program numbers and dynamic endpoints. The standards that define it today are RFC 1831, RFC 5531, and the Microsoft RPC open specifications. A tester who reads the history understands why a registry entry is a current mapping that can change when a service restarts. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with RPC enumeration. The first is calling procedures that change state. The correction is to limit work to registry queries. The second is guessing unknown program numbers. The correction is to record unknown values without interpretation. The third is scanning only fixed ports. The correction is to query the registry to find dynamic ports. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from an RPC information tool is evidence with a source. The source is the portmapper or endpoint mapper reply. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A registered NFS program that matches an open dynamic port confirms the service location When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. a firewall may block the registry while allowing the service directly A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can restrict registry access and alert on repeated program list queries A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Registry data identifies software that may need advisory checks [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Further Historical Perspective

Windows endpoint mapping did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that each service used a fixed well-known port. Later revisions added a dynamic endpoint mapper keyed by interface identifier. The standards that define it today are MS-RPCE and MS-RPC. A tester who reads the history understands why an interface UUID identifies a service contract rather than a particular product name. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Further Common Mistakes and Corrections

Beginners make predictable errors with endpoint enumeration. The first is treating every registered interface as vulnerable. The correction is to record interfaces as configuration facts. The second is ignoring protocol differences. The correction is to record TCP and UDP entries separately. The third is assuming registry output is stable. The correction is to note that a service restart can change dynamic ports. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Further Evidence, Corroboration, and Limits

Output from an endpoint information tool is evidence with a source. The source is the endpoint mapper reply. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A registered interface that matches a documented Windows service confirms the role When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. some services register only when a client first requests them A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Further Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can restrict endpoint mapper access and alert on bulk interface queries A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Further Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Interface data supports software identification and advisory checks [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Advanced Historical Perspective

RPC service lifecycle did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that a registered endpoint stayed available for the whole engagement. Later revisions added restart-aware registration and stable interface identifiers. The standards that define it today are RFC 5531 and MS-RPCE. A tester who reads the history understands why an endpoint is a current binding, not a permanent property of the host. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Advanced Common Mistakes and Corrections

Beginners make predictable errors with dynamic endpoint analysis. The first is recording a port without a timestamp. The correction is to write the query time beside every endpoint. The second is assuming a missing interface means no service. The correction is to note that services may register on demand. The third is interpreting every UUID from memory. The correction is to verify UUIDs against Microsoft documentation. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Advanced Evidence, Corroboration, and Limits

Output from a portmapper or endpoint mapper query is evidence with a source. The source is the registry reply at a specific time. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A dynamic port that agrees with a scan result confirms the registration When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. registrations can change after a service restart A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Advanced Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can monitor registry changes and restrict mapper access A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Advanced Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Endpoint data supports software identification and configuration review [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- Consumers: [[NFS-Enumeration]], [[SMB-Enumeration]], [[Active-Directory-Enumeration]]
- Related: [[Port-Enumeration]], [[Service-Enumeration]], [[Windows-Domain-Enumeration]]
- Quality: [[False-Positives-and-False-Negatives]], [[Enumeration-Result-Analysis]]
- Handoff: [[Introduction-to-Vulnerability-Analysis]]

## References

- [RFC 1831: RPC Protocol Version 2](https://www.rfc-editor.org/rfc/rfc1831) — IETF. 1995. Accessed 2026-11-26.
- [RFC 5531: RPC Protocol Version 2](https://www.rfc-editor.org/rfc/rfc5531) — IETF. 2009. Accessed 2026-11-26.
- [RFC 1832: XDR External Data Representation Standard](https://www.rfc-editor.org/rfc/rfc1832) — IETF. 1995. Accessed 2026-11-26.
- [MS-RPCE: Remote Procedure Call Protocol Extensions](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rpce/) — Microsoft. Accessed 2026-11-26.
- [MS-RPC: Remote Procedure Call Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rpc/) — Microsoft. Accessed 2026-11-26.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
