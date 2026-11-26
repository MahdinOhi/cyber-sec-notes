---
title: FTP Enumeration
aliases:
  - File Transfer Protocol Enumeration
  - FTP Service Enumeration
tags:
  - penetration-testing
  - enumeration
  - ftp
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: intermediate
---

# FTP Enumeration

> [!info]+ Key idea
>
> FTP enumeration reads the server greeting and issues protocol commands to identify the implementation and test whether anonymous access is allowed. Anonymous access is a configuration fact that must be verified before it becomes a finding.

> [!warning]+ Authorized labs only
>
> Connect only to lab FTP servers or systems with written permission. Do not download or upload files unless the engagement explicitly allows it.

## 1. Fundamentals: What FTP Reveals

FTP (File Transfer Protocol) is a protocol for moving files between hosts. It uses two connections. The control connection carries commands and replies on TCP (Transmission Control Protocol) port 21. The data connection carries file content on a separate port. This separation is unusual and affects how enumeration works.

FTP is old and was designed before strong authentication was common. Many deployments allow anonymous access. An anonymous login uses a generic account such as `anonymous` with an email-like password. A server that permits it reveals a directory listing to any client. That is a configuration finding when it is not intended.

FTP enumeration answers several questions. Which server implementation is present? Which features are supported? Is anonymous access allowed? Which directory is shown after login? Each answer comes from the server's replies. [[Banner-Grabbing]] covers the greeting. [[Service-Enumeration]] covers identification.

Terminology includes control connection, data connection, passive mode, active mode, and reply code. Passive mode lets the client open the data connection. Active mode lets the server open it. Reply codes are three-digit numbers such as 220, 230, and 530.

Use cases include identifying file servers, checking anonymous access in a lab, and finding misconfigured deployments. A tester records the greeting and the feature list. A tester does not guess a version from a greeting alone. [[Version-Detection]] explains corroboration.

## 2. Core Theory: Commands and Reply Codes

An FTP session begins when the server sends a 220 greeting. The client replies with USER and PASS commands. A successful login returns 230. A failure returns 530. The client may send FEAT to request a list of supported extensions. SYST returns the operating system name. PWD returns the current directory. LIST or MLSD returns a directory listing.

Reply codes follow a pattern. The first digit indicates the result. 1 means preliminary, 2 means success, 3 means more information needed, 4 means temporary failure, and 5 means permanent failure. The second digit gives a category such as syntax, information, connection, or file system. A tester reads codes to understand exactly what happened.

Anonymous access is a boundary. A tester attempts it only in the lab or with explicit permission. A successful anonymous login is recorded with the directory shown. The tester does not download files. A directory listing is already enough to establish exposure.

FTPS (FTP over TLS) adds encryption. An explicit FTPS session begins in cleartext and upgrades with AUTH TLS. An implicit FTPS session uses TLS from the start on port 990. A tester records which mode is in use. Encrypted sessions hide commands after the upgrade.

The following diagram shows a basic FTP session.

```mermaid
flowchart TD
  A["TCP connection to port 21"] --> B["Read 220 greeting"]
  B --> C["Send FEAT and SYST"]
  C --> D["Record features and system"]
  D --> E{"Anonymous allowed"}
  E -->|Yes| F["Send USER anonymous"]
  E -->|No| G["Record authenticated requirement"]
  F --> H["Record 230 and current directory"]
  H --> I["Stop at listing level"]
```

The diagram ends before file transfer. That boundary keeps enumeration separate from data access.

## 3. Technical Internals: Greetings and Features

The 220 greeting is sent immediately. It often includes the product name and version. Some servers replace it with a generic string. The tester records the exact text. A customized greeting is a configuration choice.

The FEAT command returns a multiline list. It may include MLST, UTF8, CPSV, and AUTH TLS. Each feature reveals configuration. MLST or MLSD provides a machine-readable directory listing. UTF8 supports international names. AUTH TLS shows that encryption is available.

SYST returns a system string such as `UNIX Type: L8` or `Windows_NT`. That is an operating system clue. [[Operating-System-Fingerprinting]] provides other clues. Agreement between SYST and a network fingerprint strengthens the result.

Passive mode uses the PASV command. The server replies with an address and port for the data connection. A tester in a lab may note this, but enumeration does not need a data connection. Avoiding it reduces complexity and risk.

### Reply Code Interpretation

A 230 reply confirms login. A 331 reply means a password is needed. A 530 reply means login failed. A 550 reply means a file or directory action was denied. A tester records the code rather than a paraphrase. Codes are precise and reproducible.

## 4. Practical Implementation: FTP Enumeration in a Lab

The lab has an FTP server on `192.168.56.10`. Written authorization is recorded. A lab-only test account exists.

```bash
# Read the greeting with a raw connection.
nc -nv 192.168.56.10 21

# List features and system with an FTP client.
ftp 192.168.56.10

# Fetch a header-style response with curl.
curl -I ftp://192.168.56.10/
```

Purpose: netcat reads the greeting. The FTP client allows interactive commands. curl can query FTP without a full session. Full tool documentation is in `05-Linux-and-Ethical-Hacking-Tools/`.

Privileges: no special privilege is needed.

Expected output: the greeting names the server. FEAT returns a feature list. SYST returns a system string. An anonymous attempt either succeeds or returns 530. All output described here is illustrative. No live execution occurred.

Interpretation rules: record the greeting, the feature list, and the login result separately. Do not infer a version from a greeting alone. Note whether TLS is offered.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| Sending commands before the greeting | Confusing output | Read first, then send |
| Downloading files during enumeration | Scope breach | Stop at the listing |
| Trusting a generic greeting | No version | Corroborate with a scan |
| Ignoring passive mode | Failed listing later | Note the mode, avoid the data connection |

Defensive relevance: FTP servers log logins and commands. A defender can alert on anonymous logins and repeated FEAT commands. The tester records the artifacts.

## 5. Advanced Practice: Misconfiguration and Handoff

Anonymous FTP is the most common finding. A tester verifies it by observing a 230 reply after an anonymous USER and PASS. The finding describes the exposure and the directory shown. It does not list file contents. [[Enumeration-Result-Analysis]] explains the judgment.

Other misconfigurations include cleartext FTP where FTPS is available, weak feature sets, and system strings that reveal patch levels. Each is a configuration fact. Verification is required. [[Introduction-to-Vulnerability-Analysis]] explains the handoff.

Enterprise FTP enumeration is targeted. The tester reads the inventory for file transfer hosts. Broad anonymous checks across a network require explicit authorization. Cloud environments often replace FTP with managed object storage. [[Cloud-Service-Enumeration]] covers that path.

A final caution: a directory listing can contain personal data. The tester records only the fact that a listing was available. The report does not reproduce the data. Data handling rules from the engagement apply.

### Historical Perspective

FTP did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that file transfer users were trusted and that a control connection was enough to manage a session. Later revisions added a separate data connection, feature negotiation, and TLS extensions. The standards that define it today are RFC 959, RFC 2228, and RFC 4217. A tester who reads the history understands why a three-digit reply code describes the exact state of the session, not a vague success or failure. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with FTP enumeration. The first is downloading a file to prove access. The correction is to stop at the directory listing and record the reply codes. The second is treating the greeting as a verified version. The correction is to corroborate the greeting with a version-detection scan. The third is opening a data connection unnecessarily. The correction is to use only control commands during enumeration. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from an FTP client or a raw control connection is evidence with a source. The source is the server's greeting and replies to FEAT and SYST. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A system string that agrees with a network OS guess strengthens the platform conclusion When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. a firewall may allow the control connection while blocking the separate data connection A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can disable anonymous access, require FTPS, restrict file roots, and alert on repeated anonymous login attempts A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Anonymous access and outdated server software support configuration and version findings [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Further Historical Perspective

The FTP control channel did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that a separate data channel was an acceptable design for file transfer. Later revisions added passive mode and explicit TLS extensions. The standards that define it today are RFC 959 and RFC 4217. A tester who reads the history understands why the control channel reveals configuration even when the data channel is blocked. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Further Common Mistakes and Corrections

Beginners make predictable errors with FTP enumeration in an engagement. The first is confusing a 331 reply with a successful login. The correction is to read the code carefully and record the exact value. The second is assuming anonymous access is always a finding. The correction is to check whether anonymous access is an intentional public service. The third is ignoring the TLS upgrade command. The correction is to note whether AUTH TLS is advertised. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Further Evidence, Corroboration, and Limits

Output from an interactive FTP client is evidence with a source. The source is control replies to greetings, FEAT, SYST, and login commands. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A feature list that mentions TLS and a scan signature that names the same product agree on the implementation When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. passive mode addresses may be rewritten by network address translation A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Further Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can disable anonymous login, restrict the accessible root, require TLS, and log control commands A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Further Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Anonymous access and outdated software support configuration and version findings [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

The closing rule for FTP enumeration is to stay on the control channel. Reply codes and feature lists are enough to describe the service. File content belongs to a different activity with its own scope.

### Advanced Historical Perspective

FTP directory exposure did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that a public read directory was harmless. Later revisions added chroot jails, explicit user lists, and TLS enforcement. The standards that define it today are RFC 959 and RFC 4217. A tester who reads the history understands why a directory listing is exposure even when the files are not sensitive. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Advanced Common Mistakes and Corrections

Beginners make predictable errors with FTP configuration review. The first is listing files outside the permitted root. The correction is to stay within the directory shown after login. The second is reporting anonymous access without context. The correction is to explain whether the service is intended to be public. The third is forgetting the passive port range. The correction is to note the mode in the evidence log without opening a data connection. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Advanced Evidence, Corroboration, and Limits

Output from an interactive FTP session is evidence with a source. The source is control replies after login. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A public directory that matches the client's documented file drop confirms intended behavior When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. the greeting may be generated by a front-end proxy A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Advanced Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can jail users to a directory, disable anonymous login, and require encrypted transport A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Advanced Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Configuration context decides whether anonymous access becomes a finding [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- Related: [[Service-Enumeration]], [[Version-Detection]], [[Banner-Grabbing]], [[TCP-Enumeration]]
- Contrast: [[SSH-Enumeration]], [[HTTP-and-HTTPS-Enumeration]]
- Quality: [[False-Positives-and-False-Negatives]], [[Enumeration-Result-Analysis]]
- Handoff: [[Introduction-to-Vulnerability-Analysis]]

## References

- [RFC 959: File Transfer Protocol](https://www.rfc-editor.org/rfc/rfc959) — IETF. 1985. Accessed 2026-11-26.
- [RFC 2228: FTP Security Extensions](https://www.rfc-editor.org/rfc/rfc2228) — IETF. 1997. Accessed 2026-11-26.
- [RFC 4217: Securing FTP with TLS](https://www.rfc-editor.org/rfc/rfc4217) — IETF. 2005. Accessed 2026-11-26.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [Nmap Reference Guide: Service and Version Detection](https://nmap.org/book/version-detect.html) — Nmap Project. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) — OWASP. Accessed 2026-11-26.
