---
title: SMB Enumeration
aliases:
  - Server Message Block Enumeration
  - SMB Service Enumeration
tags:
  - penetration-testing
  - enumeration
  - smb
  - windows
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: intermediate
---

# SMB Enumeration

> [!info]+ Key idea
>
> SMB enumeration negotiates a dialect with a file-sharing service and reads shares, sessions, and configuration. The results reveal file exposure and domain context, but share visibility does not prove file access.

> [!warning]+ Authorized labs only
>
> Query only lab file servers or systems with written permission. Do not open, copy, or modify files. Reading share metadata is enumeration; reading file contents is a separate authorized activity.

## 1. Fundamentals: What SMB Is

SMB (Server Message Block) is a protocol for sharing files, printers, and named pipes over a network. It is the main file-sharing protocol in Windows environments. Samba implements it on Linux. SMB runs over TCP (Transmission Control Protocol) port 445 in modern versions. Older versions used NetBIOS over TCP/IP on port 139. [[NetBIOS-Enumeration]] covers that older layer.

SMB has evolved through several dialects. SMB1 is the original design. It is deprecated because of security weaknesses. SMB2 was introduced with Windows Vista and Server 2008. SMB3 added features such as encryption and improved authentication. A tester enumerates the dialect because it affects both security and the information available.

SMB enumeration answers several questions. Which dialect does the server support? Which shares exist? Are administrative shares present? Is guest or null access allowed? Is signing required? What server and domain names are advertised? Each answer adds to the picture of a Windows or mixed network.

Terminology includes share, session, dialect, named pipe, and UNC (Universal Naming Convention) path. A share is a published folder. A session is an authenticated connection. A dialect is a version of the protocol. A named pipe is an interprocess communication channel. A UNC path uses the form `\\server\share`.

Use cases include mapping file exposure, finding domain controllers, identifying administrative shares, and supporting later domain enumeration. A tester who finds a readable share records that fact. The tester does not automatically read its files. [[Windows-Domain-Enumeration]] and [[Active-Directory-Enumeration]] continue the domain work.

### Historical Versions and Security

SMB1 dates to the 1980s. It is verbose and has weak integrity protection. Microsoft has deprecated it, and most current guidance says to disable it. SMB2 reduced complexity and improved performance. SMB3 added authenticated encryption and better resilience. A server that still negotiates SMB1 is a configuration concern. The tester records the dialect list as evidence.

The history matters because many legacy systems still require SMB1. A lab may deliberately run an old Samba build to demonstrate the difference. The tester identifies the dialect from the negotiate response. That is a protocol fact derived from the server's own reply.

## 2. Core Theory: Sessions, Shares, and Boundaries

An SMB connection begins with a negotiate request. The client lists the dialects it supports. The server chooses one and replies with a dialect value and capabilities. That reply is the first enumeration fact. It names the protocol version without any login.

The client then sets up a session. SMB uses authentication mechanisms such as NTLM (NT LAN Manager) or Kerberos. A null session is a session with no credentials. Older configurations allowed null sessions to enumerate shares and users. Modern systems usually block them. A tester who finds an allowed null session records it as a configuration fact.

After the session, the client can issue a tree connect to a share. A successful tree connect means the account can reach that share. It does not guarantee read access to files. Share permissions and file system permissions are separate layers. Both must allow access for a file to be read. A tester who confuses the two will overclaim.

Shares come in several types. Disk shares expose folders. IPC$ is a special share used for named pipes. Printer shares expose printers. Administrative shares such as C$ and ADMIN$ are created by default on Windows. Their presence is normal. Their accessibility depends on privileges.

Authentication boundaries are central. Unauthenticated SMB may reveal a server name and dialect. A null session may reveal a share list. Authenticated access reveals more. The report must state which boundary produced each fact. Credentials used in a test must be supplied under the rules of engagement.

The following diagram shows the SMB enumeration workflow.

```mermaid
flowchart TD
  A["Port 445 open"] --> B["Send negotiate request"]
  B --> C["Read chosen dialect and capabilities"]
  C --> D["Attempt session setup"]
  D --> E{"Credentials used"}
  E -->|No| F["Record null or guest result"]
  E -->|Yes| G["Record authenticated result"]
  F --> H["List shares"]
  G --> H
  H --> I["Record share type and access note"]
  I --> J["Correlate with domain information"]
```

The diagram separates unauthenticated and authenticated paths. A reviewer can see which facts came from each.

## 3. Technical Internals: Negotiate and Share Data

The SMB2 negotiate request carries a list of dialect values. The server's response contains a dialect value, a security mode, and capabilities. The security mode indicates whether signing is enabled or required. Signing protects messages from tampering. A server that requires signing resists certain relay attacks. A tester records the signing setting because it affects later security judgments.

The session setup exchange carries authentication data. NTLM uses a challenge and response. Kerberos uses tickets. The server returns a user ID on success. A failure returns a status code. Status codes are useful evidence. `STATUS_ACCESS_DENIED` means authentication failed. `STATUS_ACCOUNT_DISABLED` reveals an account state, but a tester must not use this for account harvesting outside scope.

The tree connect request names a share. The response returns a tree ID and share type. A disk share returns a type value that identifies it as a file share. IPC$ returns a special type. The tester records the share name and type.

### Null Sessions

A null session uses an empty username and password. Older Windows systems allowed it by default. It permitted anonymous listing of shares, users, and groups. Modern systems disable it through policy. A tester checks for it in a lab. If it works, the tester records the exposed data without expanding the test. Null session access is a configuration finding, not a license to browse files.

Lab exercises often include a deliberately misconfigured SMB server to show this behavior. The tester compares a server with null sessions disabled and one with them enabled. The difference in results is the lesson. The tester records both.

### Interpreting Share Output

A share list may contain expected and unexpected entries. Expected entries include a public folder and user home shares. Unexpected entries include a backup share with a weak name or an administrative share accessible to a normal user. The tester records each entry with its type. The tester does not assume that a listed share is readable.

Write access is a separate question. A tester can check write permissions in a lab by creating and deleting a harmless marker file. This must be authorized explicitly. On a client network, the tester usually avoids it. The report should state that write access was not tested if it was not.

## 4. Practical Implementation: SMB Enumeration in a Lab

The lab has a Windows Server VM at `192.168.56.20` and a Linux VM running Samba at `192.168.56.10`. Both are personal lab systems. Written authorization is recorded. A snapshot exists for each.

```bash
# List shares with a null session in the lab.
smbclient -L \\\\192.168.56.20 -N

# List shares with an explicit lab user.
smbclient -L \\\\192.168.56.10 -U labuser

# Enumerate SMB information with a dedicated script.
enum4linux-ng -A 192.168.56.20
```

Purpose: `smbclient -L` lists shares. `-N` suppresses the password prompt for a null attempt. `-U` supplies a lab username. `enum4linux-ng -A` performs a broad set of SMB queries. Full tool documentation belongs in `05-Linux-and-Ethical-Hacking-Tools/`. This note explains how to read results.

Privileges: no special privilege is needed. The tools use ordinary SMB connections. Any password used is a lab-only value.

Expected output: the null attempt either returns a share list or access denied. The authenticated attempt returns shares such as `IPC$` and a lab share. The broad enumeration returns server information and a dialect. All output described here is illustrative. No live execution occurred.

Interpretation rules: record whether a null session worked. Record the dialect separately from the share list. Note the difference between a listed share and a readable share. Do not read file contents.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| Backslash escaping mistakes | Connection fails | Check shell quoting |
| Using real credentials | Policy breach | Use lab-only accounts |
| Assuming share list means file access | Overclaim | Test permissions only if authorized |
| Missing the dialect | Weak evidence | Read the negotiate response |

Defensive relevance: SMB connections appear in Windows security logs as logon events and in server logs as session entries. A defender can alert on repeated null session attempts. The tester records which events were generated so a blue team can validate detection.

## 5. Advanced Practice: Domains, Signing, and Misconfiguration

SMB is closely tied to Windows domains. A machine that exposes SMB often belongs to a domain. The server name and domain name from enumeration feed [[Windows-Domain-Enumeration]]. The IPC$ share supports named pipes used by remote administration protocols. Those pipes support further enumeration when authorized. The tester records the presence of IPC$ without calling administrative interfaces that change state.

SMB signing is a key defense. A server that requires signing resists relay attacks. A tester records the signing setting from the negotiate response. If signing is disabled, that is a configuration observation. It becomes a finding only after the client confirms the business context. [[Enumeration-Result-Analysis]] explains the judgment.

Misconfigurations include guest access, SMB1 support, broad share permissions, and administrative shares exposed to non-administrators. Each is a configuration fact. The tester verifies with a second method before reporting. A single tool output is not enough for a finding.

Enterprise SMB enumeration must respect data sensitivity. A file server may hold personal data. The tester limits work to metadata. The report describes share exposure without listing file contents. Data handling rules from the rules of engagement apply.

The link to vulnerability analysis is direct. A dialect and signing setting narrow the advisory set. [[Introduction-to-Vulnerability-Analysis]] explains the handoff. [[False-Positives-and-False-Negatives]] explains why share visibility alone does not prove a weakness.

### Enterprise File Service Review

A large engagement may include dozens of file servers. The tester groups them by domain and by role. Servers that serve user home folders are treated differently from servers that serve public shares. The tester records the account used for each query, because visibility changes with identity. A review that uses a single account may miss exposure that applies to another group.

### Modern Defenses

Modern Windows versions disable SMB1 by default and require signing in domain contexts. Firewalls restrict port 445 at network boundaries. EDR (endpoint detection and response) tools flag mass share enumeration. The tester adapts by using client-provided inventories and by working in a lab. Where a control blocks a query, the tester records the block as evidence of the control.

### Historical Context and Protocol Evolution

SMB began as a local file-sharing protocol in the 1980s. It was later adapted to run over TCP/IP through NetBIOS, and then directly over TCP on port 445. Each step removed a layer of complexity but kept the core idea: a client opens a session, connects to a named share, and reads or writes files. SMB1 carried a great deal of overhead and had weak integrity checks. SMB2 simplified the command set and improved performance. SMB3 introduced encryption and stronger session protection. A tester who knows this history can interpret a negotiate response with confidence. A server that selects SMB1 is making a deliberate compatibility choice. The choice is recorded as a configuration fact.

This evolution also explains why enumeration output differs between hosts. An older Samba build may list many details in a share response. A modern Windows server may return only the shares that the current account can see. The tester does not conclude that one host has fewer shares. The tester concludes that visibility depends on both protocol version and identity. That distinction is essential for accurate reporting.

### Evidence Quality and Corroboration

A share list is a self-reported view of the server. It reflects the account used for the query. A tester who changes accounts may see a different list. That is not an inconsistency. It is the access control model working as designed. The evidence table therefore records the account, the protocol version, and the timestamp beside every share entry. Without those fields, a reader cannot interpret the result.

Corroboration comes from several sources. DNS names identify the server. SMB negotiate data identifies the dialect and signing setting. [[NetBIOS-Enumeration]] may reveal a legacy name for the same host. [[Active-Directory-Enumeration]] may identify the computer account. When these sources agree, the host identity is strong. When they disagree, the tester records the conflict. A load balancer or a renamed host can explain it.

Access claims need extra care. A share appearing in a list does not mean that files can be read. A tree connect can succeed while file opens are denied. The tester records the exact level observed. If the engagement allows a write check, the tester creates and removes a harmless marker file. If it does not, the tester states that write access was not tested.

### Defensive Perspective

A defender can reduce SMB enumeration in several ways. Restricting port 445 at network boundaries hides file servers from untrusted segments. Disabling SMB1 removes a legacy protocol. Requiring signing protects session integrity. Removing guest access and null sessions eliminates anonymous visibility. Each control changes what the tester observes, and the tester records the result as evidence that the control works.

Detection engineering is equally important. Windows security logs record logon events, session setup, and share access. Repeated connections from one address are visible. A tester supplies the exact command list so a blue team can find the matching events. In a purple-team lab, the blue team should be able to identify the enumeration window from logs alone. If it cannot, the client has a monitoring gap.

### Reporting and Handoff

A report should describe SMB exposure without listing file contents. The finding names the host, the shares, the account used, and the configuration concern. It explains the business impact of excessive share visibility. It does not reproduce personal data. Data handling rules from the rules of engagement apply to every share entry.

The handoff to vulnerability analysis is specific. A dialect and signing setting narrow the advisory set. A guest-access configuration supports a configuration finding. [[Introduction-to-Vulnerability-Analysis]] explains verification. [[CVSS-v4.0]] explains scoring after the finding is confirmed. [[False-Positives-and-False-Negatives]] explains why share visibility alone is not proof of a weakness.

### Historical Perspective

SMB did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that all clients on a segment were trusted and that file sharing was a local convenience. Later revisions added dialect negotiation, signing, and encryption. The standards that define it today are the Microsoft open specifications MS-CIFS, MS-SMB2, and MS-SMB. A tester who reads the history understands why a negotiate response describes a design choice made by the vendor and the operator together. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with SMB enumeration. The first is treating a listed share as readable. The correction is to record share visibility and file access as separate observations. The second is using a privileged account for routine queries. The correction is to use a low-privilege lab account and record the identity beside each result. The third is reading file contents during enumeration. The correction is to stop at metadata unless the engagement explicitly allows content review. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from an SMB client is evidence with a source. The source is the server's own description of its shares and dialect. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A share list that agrees with a DNS hostname and an open port 445 produces a strong host record When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. SMB1 compatibility settings and guest access policies can change visibility between queries A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. An administrator can disable guest access, require signing, and restrict port 445 to trusted segments, while Windows security logs record each session setup and share connection A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. A dialect value and a signing setting narrow the advisory set, and a guest-access configuration supports a configuration finding [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Historical Perspective

SMB did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that all clients on a segment were trusted and that file sharing was a local convenience. Later revisions added dialect negotiation, signing, and encryption. The standards that define it today are the Microsoft open specifications MS-CIFS, MS-SMB2, and MS-SMB. A tester who reads the history understands why a negotiate response describes a design choice made by the vendor and the operator together. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with SMB enumeration. The first is treating a listed share as readable. The correction is to record share visibility and file access as separate observations. The second is using a privileged account for routine queries. The correction is to use a low-privilege lab account and record the identity beside each result. The third is reading file contents during enumeration. The correction is to stop at metadata unless the engagement explicitly allows content review. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from an SMB client is evidence with a source. The source is the server's own description of its shares and dialect. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A share list that agrees with a DNS hostname and an open port 445 produces a strong host record When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. SMB1 compatibility settings and guest access policies can change visibility between queries A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. An administrator can disable guest access, require signing, and restrict port 445 to trusted segments, while Windows security logs record each session setup and share connection A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. A dialect value and a signing setting narrow the advisory set, and a guest-access configuration supports a configuration finding [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- Transport and discovery: [[TCP-Enumeration]], [[Port-Enumeration]], [[Service-Enumeration]], [[Version-Detection]]
- Related protocol: [[NetBIOS-Enumeration]], [[RPC-Enumeration]]
- Domain path: [[Windows-Domain-Enumeration]], [[Active-Directory-Enumeration]]
- Quality: [[False-Positives-and-False-Negatives]], [[Enumeration-Result-Analysis]]
- Handoff: [[Introduction-to-Vulnerability-Analysis]]

## References

- [MS-SMB2: Server Message Block (SMB) Protocol Versions 2 and 3](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-smb2/) — Microsoft. Accessed 2026-11-26.
- [MS-CIFS: Common Internet File System Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-cifs/) — Microsoft. Accessed 2026-11-26.
- [MITRE ATT&CK T1135: Network Share Discovery](https://attack.mitre.org/techniques/T1135/) — MITRE. Accessed 2026-11-26.
- [MITRE ATT&CK T1021.002: SMB/Windows Admin Shares](https://attack.mitre.org/techniques/T1021/002/) — MITRE. Accessed 2026-11-26.
- [Microsoft: SMB security enhancements](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-security) — Microsoft. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [CISA: SMBv1 Security Guidance](https://www.cisa.gov/news-events/alerts) — CISA. Accessed 2026-11-26.
- [Samba Documentation](https://www.samba.org/samba/docs/) — Samba Team. Accessed 2026-11-26.
