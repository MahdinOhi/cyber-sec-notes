---
title: SSH Enumeration
aliases:
  - Secure Shell Enumeration
  - SSH Service Enumeration
tags:
  - penetration-testing
  - enumeration
  - ssh
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: intermediate
---

# SSH Enumeration

> [!info]+ Key idea
>
> SSH enumeration reads the version string exchanged before encryption and records the algorithms and authentication methods the server offers. The version is reliable; the deeper configuration requires a client handshake and authorization.

> [!warning]+ Authorized labs only
>
> Connect only to lab SSH servers or systems with written permission. Do not attempt logins or test passwords during enumeration.

## 1. Fundamentals: What SSH Exposes

SSH (Secure Shell) is a protocol for encrypted remote login and command execution. It runs on TCP (Transmission Control Protocol) port 22 by default. Administrators use it to manage Linux and network devices. Because it is encrypted, many testers assume it reveals nothing before login. That assumption is wrong.

The SSH protocol requires a version exchange before encryption begins. Both sides send a line that names the protocol version and the implementation. The line looks like `SSH-2.0-OpenSSH_8.9p1`. This is one of the most reliable enumeration facts available. [[Banner-Grabbing]] explains how the string is read. [[Version-Detection]] explains how it supports advisory checks.

After the version exchange, the client and server negotiate algorithms for key exchange, encryption, and message authentication. A client tool can display the list the server supports. That list reveals configuration choices. Older algorithms may still be enabled. The tester records what the server offers.

SSH enumeration answers several questions. Which implementation and version are present? Which protocol versions are supported? Which host key algorithms are offered? Which authentication methods are advertised? Each answer is a configuration fact. [[Linux-System-Enumeration]] covers local analysis after authorized access.

Terminology includes version string, key exchange, host key, cipher, MAC (message authentication code), and public key authentication. A host key identifies the server. A cipher encrypts data. A MAC protects integrity. Public key authentication uses a key pair instead of a password.

## 2. Core Theory: The Pre-Encryption Exchange

SSH begins with a plain-text handshake. The client sends its identification string. The server sends its own. Both must agree on a protocol version. SSH-2 is the current version. SSH-1 is obsolete and insecure. A server that still offers SSH-1 is a configuration concern.

After identification, each side sends a KEXINIT (key exchange initialization) packet. The packet lists supported algorithms in preference order. The client and server choose the first algorithm that both support. A tester with a client tool can read the negotiation result from a verbose log.

Authentication follows key exchange. The server advertises methods such as public key, password, and keyboard-interactive. The tester records the advertised methods without attempting authentication. Attempting logins belongs to a separate authorized activity.

The following diagram shows the early SSH flow.

```mermaid
flowchart TD
  A["TCP connection to port 22"] --> B["Server sends version string"]
  B --> C["Client sends version string"]
  C --> D["Exchange KEXINIT algorithm lists"]
  D --> E["Agree on algorithms and exchange keys"]
  E --> F["Authentication methods requested"]
  F --> G["Record version, algorithms, and methods"]
  G --> H["Stop before any login attempt"]
```

The last step defines the boundary. Enumeration stops before authentication.

## 3. Technical Internals: Identification and Algorithms

The identification string has a fixed format. It begins with `SSH-`, followed by the protocol version, a hyphen, and a software version. An optional comment follows a space. RFC 4253 requires this exchange to be line-based and terminated by CRLF (carriage return and line feed). The tester can read it with a raw connection.

The KEXINIT packet contains name lists. These include key exchange methods, server host key algorithms, encryption algorithms, message authentication codes, and compression algorithms. The order expresses preference. A tester records the first few entries because they indicate the server's preferred configuration.

Host key algorithms matter. RSA (Rivest-Shamir-Adleman), ECDSA (Elliptic Curve Digital Signature Algorithm), and Ed25519 are common. A server that still offers DSA (Digital Signature Algorithm) or SSH-1 style keys is using legacy settings. The tester records the observation.

Cipher and MAC lists matter as well. Modern deployments prefer AES-GCM (Advanced Encryption Standard in Galois/Counter Mode) and ChaCha20 with poly1305. Older CBC (cipher block chaining) modes are less preferred. The tester does not declare a vulnerability from a list alone. The client's policy determines which algorithms are acceptable.

### Verifying a Version

The string from a raw connection is a claim. The tester corroborates it with a version-detection scan and with the client inventory. Agreement produces a strong fact. A mismatch may be caused by a proxy or a customized banner. The tester records both values.

## 4. Practical Implementation: SSH Enumeration in a Lab

The lab has an OpenSSH server on a Linux VM at `192.168.56.10`. Written authorization is recorded.

```bash
# Read the raw SSH version string.
nc -nv 192.168.56.10 22

# Show version-detection data from a scan.
nmap -sV -p 22 192.168.56.10

# Observe the algorithm negotiation without logging in.
ssh -vvv -o BatchMode=yes -o ConnectTimeout=3 labuser@192.168.56.10 exit
```

Purpose: netcat reads the version line. Nmap correlates it with signatures. The verbose ssh command displays the negotiation. `BatchMode` prevents password prompts. Full tool documentation is in `05-Linux-and-Ethical-Hacking-Tools/`.

Privileges: no special privilege is needed.

Expected output: the version line names OpenSSH and a release. The verbose log lists matching algorithms. All output described here is illustrative. No live execution occurred.

Interpretation rules: record the full version string. Record preferred algorithms. Do not attempt authentication. Stop if a prompt appears.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| Waiting too long on a raw connection | Server timeout | Read the first line and close |
| Allowing a password prompt | Boundary breach | Use BatchMode |
| Trusting a customized banner | Wrong version | Corroborate with a scan |
| Ignoring SSH-1 support | Missed legacy setting | Check the version list |

Defensive relevance: SSH servers log connections that end before authentication. A defender can alert on repeated short connections. The tester records the artifacts for the blue team.

## 5. Advanced Practice: Hardening and Handoff

SSH hardening includes disabling SSH-1, removing legacy ciphers, requiring modern host keys, and enforcing key-based authentication. A tester records which settings are visible without login. Deeper verification requires an authorized client session.

Misconfigurations include old algorithm support, root login allowed by policy, and weak key exchange settings. Root login cannot be confirmed without a login attempt. The tester records only what was observed. [[Enumeration-Result-Analysis]] explains the judgment.

Enterprise SSH enumeration uses inventories to avoid scanning every host. The tester focuses on management servers and jump hosts. Cloud environments may expose SSH through a bastion. [[Cloud-Service-Enumeration]] covers cloud specifics.

The handoff to vulnerability analysis is direct. A version string narrows the advisory set. [[Introduction-to-Vulnerability-Analysis]] explains verification. [[False-Positives-and-False-Negatives]] explains why a version alone is not a finding.

### Historical Perspective

SSH did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that a remote shell could be protected by a single shared secret and a simple handshake. Later revisions added a formal key exchange, host keys, and a negotiable cipher suite. The standards that define it today are RFC 4251, RFC 4252, and RFC 4253. A tester who reads the history understands why the version string is exchanged before encryption because both sides must agree on a protocol. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with SSH enumeration. The first is attempting a login to confirm a version. The correction is to read the version string and stop before authentication. The second is assuming a customized banner proves the installed release. The correction is to corroborate with a version-detection scan and the client inventory. The third is ignoring the algorithm list. The correction is to record the preferred key exchange, cipher, and host key algorithms. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from an SSH client in verbose mode is evidence with a source. The source is the server's identification string and algorithm name lists. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A version string that agrees with a scan signature and a lab inventory entry produces a strong fact When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. a proxy or a load balancer may terminate the connection and present its own version string A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. An administrator can disable legacy protocol versions, remove weak ciphers, enforce modern host keys, and alert on short connections that end before authentication A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. A verified version string narrows the advisory set for the SSH implementation [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Further Historical Perspective

The SSH handshake did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that a host key could be trusted without an independent verification step. Later revisions added fingerprint comparison and certificate-based host authentication. The standards that define it today are RFC 4253 together with current OpenSSH documentation. A tester who reads the history understands why a host key fingerprint is an identity claim that must be checked against an independent source. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Further Common Mistakes and Corrections

Beginners make predictable errors with SSH enumeration at scale. The first is recording only the first line of the version string. The correction is to keep the full string including the distribution suffix. The second is ignoring the authentication method list. The correction is to note which methods the server advertises without testing them. The third is treating a refused connection as a service absence. The correction is to record the refusal and corroborate with a port scan. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Further Evidence, Corroboration, and Limits

Output from a raw connection and a verbose SSH client is evidence with a source. The source is the identification string and the negotiated algorithm set. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A version string and a lab inventory entry that agree produce a reliable software fact When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. a jump host may terminate the connection and present its own identity A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Further Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can publish host key fingerprints, disable legacy algorithms, and monitor for repeated pre-authentication disconnects A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Further Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. A verified implementation and release enable a targeted advisory check [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

The closing rule for SSH enumeration is restraint. Read what the protocol publishes before encryption, record it with the method, and stop. Anything deeper requires a separate decision and a separate authorization.

### Advanced Historical Perspective

SSH key management did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that host keys were installed once and never changed. Later revisions added key rotation and published fingerprints. The standards that define it today are RFC 4253 and RFC 8332. A tester who reads the history understands why a host key fingerprint is useful only when the client has a trusted value to compare with. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Advanced Common Mistakes and Corrections

Beginners make predictable errors with SSH key exposure. The first is accepting a changed host key without question. The correction is to compare the fingerprint with the client inventory. The second is assuming key-based authentication cannot be misconfigured. The correction is to record the advertised methods and leave testing to a separate step. The third is ignoring the client version string. The correction is to record both client and server identifiers in the evidence log. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Advanced Evidence, Corroboration, and Limits

Output from a verbose SSH client is evidence with a source. The source is the server key exchange and identification data. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A fingerprint that matches the lab inventory confirms the expected host identity When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. a rebuilt virtual machine may have a new host key without any security incident A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Advanced Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can publish fingerprints, rotate keys deliberately, and alert on unexpected key changes A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Advanced Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Identity and version facts support both advisory checks and host verification [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- Related: [[Service-Enumeration]], [[Version-Detection]], [[Banner-Grabbing]], [[TCP-Enumeration]]
- Platform: [[Linux-System-Enumeration]], [[Cloud-Service-Enumeration]]
- Quality: [[False-Positives-and-False-Negatives]], [[Enumeration-Result-Analysis]]
- Handoff: [[Introduction-to-Vulnerability-Analysis]]

## References

- [RFC 4253: The Secure Shell Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253) — IETF. 2006. Accessed 2026-11-26.
- [RFC 4252: The Secure Shell Authentication Protocol](https://www.rfc-editor.org/rfc/rfc4252) — IETF. 2006. Accessed 2026-11-26.
- [RFC 4251: The Secure Shell Protocol Architecture](https://www.rfc-editor.org/rfc/rfc4251) — IETF. 2006. Accessed 2026-11-26.
- [OpenSSH Manual Pages](https://man.openbsd.org/ssh) — OpenBSD Project. Accessed 2026-11-26.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [Nmap Reference Guide: Service and Version Detection](https://nmap.org/book/version-detect.html) — Nmap Project. Accessed 2026-11-26.
