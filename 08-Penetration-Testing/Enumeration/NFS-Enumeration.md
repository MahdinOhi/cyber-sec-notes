---
title: NFS Enumeration
aliases:
  - Network File System Enumeration
  - NFS Export Enumeration
tags:
  - penetration-testing
  - enumeration
  - nfs
  - linux
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: intermediate
---

# NFS Enumeration

> [!info]+ Key idea
>
> NFS enumeration reads the export list from a file server and records which client addresses may mount each path. Export visibility is a configuration fact; actual file access depends on mount permissions and identity mapping.

> [!warning]+ Authorized labs only
>
> Query only lab NFS servers or systems with written permission. Do not mount or read exports unless the engagement explicitly allows it.

## 1. Fundamentals: What NFS Is

NFS (Network File System) is a protocol for sharing directories over a network. It is common in Unix and Linux environments. Modern NFS uses TCP (Transmission Control Protocol) port 2049. Older versions also used UDP (User Datagram Protocol). NFS has a long history and several versions, including NFSv3 and NFSv4.

NFS relies on ONC RPC (Open Network Computing Remote Procedure Call) for its operations. [[RPC-Enumeration]] explains the underlying mechanism. A related protocol called MOUNT handles the initial export lookup. A tester may need both to understand a server.

An export is a directory that the server makes available to clients. Each export has an access list that names the clients allowed to mount it. The export list is the primary enumeration target. A server that exports a directory to any host is exposing configuration information. Whether files can be read depends on further checks.

Terminology includes export, mount, file handle, root squash, and identity mapping. A file handle is an opaque token that identifies a file or directory. Root squash maps the client's root user to an unprivileged account. Identity mapping aligns user and group IDs between hosts.

Use cases include finding file shares, checking access lists, and mapping Unix file services. A tester records the export list and the client addresses. [[Linux-System-Enumeration]] covers local analysis.

## 2. Core Theory: Exports and Access Control

The export list is maintained by the server. It names each exported path and the clients permitted to mount it. A client entry may be a single address, a subnet, a hostname, or a wildcard. A wildcard means any client. That is a configuration concern when the export holds sensitive data.

NFS access control has two layers. The export list controls which clients may mount. File system permissions control what the mounted user may read or write. A tester who confuses the two will overclaim. An export visible to any host does not mean the files are readable by any user.

Root squash is a defense. Without it, a client with root privileges could act as root on the server. With it, the client root is mapped to a low-privilege account. The tester records the setting if the server exposes it. Verifying it requires a mount and is a separate authorized activity.

NFSv4 changed the model. It uses a single port and integrates mount operations into the protocol. It also uses a pseudo-file system for the export tree. A tester records the version because it affects which tools and ports apply.

The following diagram shows the NFS enumeration path.

```mermaid
flowchart TD
  A["RPC portmapper reachable"] --> B["Find NFS and MOUNT programs"]
  B --> C["Query export list"]
  C --> D["Record paths and client access lists"]
  D --> E{"Wildcard client present"}
  E -->|Yes| F["Record broad exposure"]
  E -->|No| G["Record restricted exposure"]
  F --> H["Corroborate with file permission context"]
  G --> H
  H --> I["Do not mount without explicit authorization"]
```

The final step is a boundary. Enumeration stops before mounting.

## 3. Technical Internals: RPC Programs and File Handles

ONC RPC assigns program numbers to services. NFS is program 100003. The MOUNT protocol is program 100005. The portmapper is program 100000. A client asks the portmapper which port hosts a given program and version. [[RPC-Enumeration]] explains the process.

The MOUNT protocol returns a file handle for an export. A file handle is an opaque byte string. The client uses it in NFS operations. A tester who sees a file handle has not read any file. The handle is an identifier.

The export list contains a path and a list of allowed clients. Some servers return options such as `rw`, `ro`, `root_squash`, and `sync`. `rw` means read and write. `ro` means read only. These options are configuration facts. The tester records them exactly.

NFSv4 uses a different approach. It has a single service on port 2049 and a compound operation structure. The export tree appears as a pseudo-file system. The tester records version support from the RPC probe.

### Identity Mapping

Unix and Linux systems identify users by numeric IDs. NFS passes these IDs across the network. If two hosts assign different users the same ID, access can be confusing. This is why identity mapping matters. A tester records the observed mapping only when authorized to inspect it.

## 4. Practical Implementation: NFS Enumeration in a Lab

The lab has an NFS server at `192.168.56.10`. Written authorization is recorded. The lab network is isolated.

```bash
# Query the export list from the lab server.
showmount -e 192.168.56.10

# List RPC programs on the lab server.
rpcinfo -p 192.168.56.10

# Confirm the NFS service version with a scan.
nmap -sV -p 111,2049 192.168.56.10
```

Purpose: `showmount -e` requests the export list. `rpcinfo -p` lists registered RPC programs. Nmap correlates replies with signatures. Full tool documentation is in `05-Linux-and-Ethical-Hacking-Tools/`.

Privileges: no special privilege is needed for these queries.

Expected output: the export list shows paths and allowed clients. The RPC list shows NFS and MOUNT programs with ports. The scan reports service versions. All output described here is illustrative. No live execution occurred.

Interpretation rules: record paths and client lists exactly. Note read-only versus read-write options. Do not mount the export during enumeration.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| Mounting during enumeration | Scope breach | Stop at the export list |
| Ignoring RPC ports | Missed dynamic ports | Query the portmapper first |
| Assuming wildcard means readable | Overclaim | Treat visibility and access separately |
| Confusing NFS versions | Wrong tool choice | Record version support |

Defensive relevance: NFS servers log mount requests. A defender can restrict exports to known clients and alert on export list queries. The tester records the artifacts.

## 5. Advanced Practice: Misconfiguration and Handoff

A broad export list is a common configuration finding. A tester records the path and the client list. The finding explains what is exposed and to whom. It does not claim file access without a separate authorized test. [[Enumeration-Result-Analysis]] explains the judgment.

NFSv4 simplifies firewall rules because it uses one port. Older versions need several dynamic ports coordinated through the portmapper. A tester records which model is in use. That information helps the client understand firewall policy.

Enterprise NFS enumeration uses inventories to identify file servers. The tester compares export lists with the documented data locations. An undocumented export is a discrepancy. [[Linux-System-Enumeration]] continues local analysis when authorized.

The handoff is direct. An export policy and a version support configuration support targeted review. [[Introduction-to-Vulnerability-Analysis]] explains verification. [[False-Positives-and-False-Negatives]] explains why an export list alone is not a finding.

### Historical Perspective

Network File System did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that file sharing was limited to trusted Unix hosts on a local segment. Later revisions added export access lists, root squash, and version 4 identity handling. The standards that define it today are RFC 1813 and RFC 8889. A tester who reads the history understands why an export list describes policy, not the content or accessibility of files. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with NFS enumeration. The first is mounting an export during enumeration. The correction is to record the export list without mounting. The second is treating a wildcard client as proof of read access. The correction is to separate export visibility from file permissions. The third is ignoring the RPC layer. The correction is to query the portmapper to find dynamic ports. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from an export-list query tool is evidence with a source. The source is the MOUNT protocol reply from the file server. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. An export path that matches a documented data location confirms the file service role When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. file permissions cannot be inferred from the export list alone A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can restrict exports to known clients, enable root squash, and log mount requests A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Export policy and version support support configuration review [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Further Historical Perspective

NFS version differences did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that file handles and user IDs were sufficient to control access. Later revisions added version 4 compound operations and stronger identity handling. The standards that define it today are RFC 3530 and RFC 8889. A tester who reads the history understands why version changes alter which ports and operations are needed for discovery. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Further Common Mistakes and Corrections

Beginners make predictable errors with Unix file service enumeration. The first is using a version 3 tool against a version 4 server. The correction is to identify the version before choosing the tool. The second is ignoring read-only and read-write flags. The correction is to record the export options exactly. The third is assuming the export list is complete. The correction is to note that only the server's current policy was observed. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Further Evidence, Corroboration, and Limits

Output from an export-list query tool is evidence with a source. The source is MOUNT or NFS protocol replies. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. An export option that matches the client's documented access policy confirms intended behavior When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. NFSv4 pseudo-root paths differ from version 3 export paths A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Further Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can standardize on version 4, restrict exports, and log mount activity A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Further Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Version and policy facts support configuration review [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Advanced Historical Perspective

NFS export interpretation did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that an export path was the only location exposed to a client. Later revisions added pseudo-root trees and explicit access options. The standards that define it today are RFC 1813 and RFC 8889. A tester who reads the history understands why the path shown in an export list is a server view, not a client mount path. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Advanced Common Mistakes and Corrections

Beginners make predictable errors with export list analysis. The first is assuming every export is writable. The correction is to record the read-only and read-write flags. The second is ignoring the identity mapping model. The correction is to note the observed mapping when authorized to inspect it. The third is treating an export as data exposure. The correction is to describe configuration until file access is verified. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Advanced Evidence, Corroboration, and Limits

Output from an export query tool is evidence with a source. The source is the MOUNT protocol reply. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. An export path that matches a documented share confirms the intended service When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. client-side mount options can change what is visible after connection A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Advanced Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can keep export lists minimal and review access options regularly A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Advanced Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Export configuration supports a targeted review of file service exposure [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- Related: [[RPC-Enumeration]], [[Service-Enumeration]], [[Version-Detection]], [[Port-Enumeration]]
- Platform: [[Linux-System-Enumeration]], [[Database-Enumeration]]
- Quality: [[False-Positives-and-False-Negatives]], [[Enumeration-Result-Analysis]]
- Handoff: [[Introduction-to-Vulnerability-Analysis]]

## References

- [RFC 1813: NFS Version 3 Protocol Specification](https://www.rfc-editor.org/rfc/rfc1813) — IETF. 1995. Accessed 2026-11-26.
- [RFC 8889: Network File System Version 4.2 Protocol](https://www.rfc-editor.org/rfc/rfc8889) — IETF. 2020. Accessed 2026-11-26.
- [RFC 1831: RPC Protocol Version 2](https://www.rfc-editor.org/rfc/rfc1831) — IETF. 1995. Accessed 2026-11-26.
- [RFC 1832: XDR External Data Representation Standard](https://www.rfc-editor.org/rfc/rfc1832) — IETF. 1995. Accessed 2026-11-26.
- [Linux NFS Documentation](https://www.kernel.org/doc/Documentation/filesystems/nfs/) — Linux Kernel Project. Accessed 2026-11-26.
- [MITRE ATT&CK T1135: Network Share Discovery](https://attack.mitre.org/techniques/T1135/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
