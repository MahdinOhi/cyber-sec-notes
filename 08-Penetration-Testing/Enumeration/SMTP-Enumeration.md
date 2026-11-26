---
title: SMTP Enumeration
aliases:
  - Simple Mail Transfer Protocol Enumeration
  - Mail Service Enumeration
tags:
  - penetration-testing
  - enumeration
  - smtp
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: intermediate
---

# SMTP Enumeration

> [!info]+ Key idea
>
> SMTP enumeration reads the mail server greeting and extension list, then uses standard commands to check configuration. User verification must be limited to authorized lab accounts and must never become credential harvesting.

> [!warning]+ Authorized labs only
>
> Query lab mail servers or systems with written permission. Do not send mail, relay messages, or test real user lists.

## 1. Fundamentals: What SMTP Exposes

SMTP (Simple Mail Transfer Protocol) moves email between mail servers and from clients to servers. It uses TCP (Transmission Control Protocol) port 25 for server-to-server transfer. Submission uses port 587. SMTPS uses port 465. A tester enumerates SMTP to learn the mail infrastructure and its configuration.

An SMTP session begins with a 220 greeting. The greeting often includes the server hostname and product. The client sends EHLO to list extensions. The reply lists capabilities such as STARTTLS, AUTH, and SIZE. Those lines reveal configuration without authentication.

SMTP historically included commands that verify user accounts. VRFY and EXPN were designed for troubleshooting. Many servers disable them because they leak account names. A tester checks their behavior only in a lab or with explicit permission. RCPT TO can also reveal whether an address is accepted, but testing it against real users is out of scope.

Use cases include finding mail servers from MX records, identifying the mail transfer agent, and checking for open relay behavior. [[DNS-Enumeration]] explains how MX records locate mail servers. [[Banner-Grabbing]] covers the greeting.

Terminology includes MTA (mail transfer agent), relay, envelope, extension, and STARTTLS. A relay forwards mail for other domains. An open relay accepts mail from anyone to anywhere. STARTTLS upgrades a cleartext connection to TLS (Transport Layer Security).

## 2. Core Theory: Session Flow and Reply Codes

The session follows a fixed sequence. The server sends 220. The client sends EHLO with its hostname. The server replies with 250 and a list of extensions. The client may issue MAIL FROM, RCPT TO, and DATA to send a message. A tester stops before DATA during enumeration.

Reply codes follow the FTP-style pattern. 220 means service ready. 250 means requested action completed. 251 means user not local but forwarding. 354 means start mail input. 421 means service unavailable. 530 means authentication required. 550 means mailbox unavailable. The tester records codes precisely.

Extensions matter. STARTTLS shows that encryption is available. AUTH shows the authentication mechanisms. SIZE shows the maximum message size. 8BITMIME and SMTPUTF8 show content support. Each line is a configuration fact.

The following diagram shows the safe enumeration path.

```mermaid
flowchart TD
  A["TCP connection to port 25"] --> B["Read 220 greeting"]
  B --> C["Send EHLO"]
  C --> D["Read extension list"]
  D --> E["Note STARTTLS and AUTH"]
  E --> F{"User check authorized in lab"}
  F -->|Yes| G["Test a known lab account"]
  F -->|No| H["Skip user verification"]
  G --> I["Record reply code"]
  H --> J["Stop before MAIL FROM and DATA"]
  I --> J
```

The diagram ends before any message is sent. That boundary prevents accidental mail delivery.

## 3. Technical Internals: Greeting and Extensions

The greeting line is sent as soon as the connection opens. Some servers include a version. Others include only a hostname. The tester records the full line. A privacy-focused server may use a generic greeting. That is a configuration choice.

EHLO replaced the older HELO command. EHLO requests extensions. The server replies with a multiline response. Each line begins with 250. The last line also begins with 250 but marks the end. A tester reads the entire list.

STARTTLS behavior is important. A server that advertises STARTTLS supports encryption. A server that requires it rejects commands before the upgrade. The tester records whether encryption is optional or required. After STARTTLS, the session is encrypted and the tester may send EHLO again.

AUTH mechanisms appear in the extension list. Common values include PLAIN, LOGIN, and CRAM-MD5. The tester records the list without attempting authentication. Credential testing belongs to a separate activity.

### User Verification Boundaries

VRFY and EXPN are legacy commands. VRFY confirms whether a mailbox exists. EXPN expands a mailing list. A tester uses them only against lab accounts created for the exercise. If the server disables them, the tester records a 252 or 502 reply. A disabled command is evidence of hardening.

RCPT TO verification is also limited. A tester uses only a lab address. Sending RCPT TO for arbitrary addresses could reveal a real user list. The boundary is explicit in the engagement plan.

## 4. Practical Implementation: SMTP Enumeration in a Lab

The lab has a mail server on `192.168.56.10`. A lab-only account is available. Written authorization is recorded.

```bash
# Read the greeting and extensions.
nc -nv 192.168.56.10 25

# Issue a Python session that stops before sending mail.
python3 -c "import smtplib; s=smtplib.SMTP('192.168.56.10',25); print(s.ehlo()); s.quit()"
```

Purpose: netcat allows manual commands. The Python snippet uses the standard library to send EHLO and quit. No message is sent. Full tool documentation is in `05-Linux-and-Ethical-Hacking-Tools/`.

Privileges: no special privilege is needed.

Expected output: the greeting returns 220. EHLO returns 250 with a feature list. All output described here is illustrative. No live execution occurred.

Interpretation rules: record the greeting, the extension list, and any reply codes. Do not send MAIL FROM or DATA. Do not verify real users.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| Sending DATA accidentally | Mail delivered | Stop at EHLO |
| Testing real user names | Policy breach | Use only lab accounts |
| Ignoring STARTTLS | Wrong security picture | Note whether encryption is offered |
| Misreading 252 as success | False user finding | Record the exact code |

Defensive relevance: mail servers log connections and commands. A defender can alert on repeated VRFY attempts. The tester records the artifacts.

## 5. Advanced Practice: Open Relay and Hardening

Open relay is a classic mail misconfiguration. A tester checks for it only with explicit authorization and a lab-only destination. An open relay allows unauthorized third parties to send mail through the server. The tester records the configuration without sending a real message. [[Enumeration-Result-Analysis]] explains the judgment.

Hardening includes disabling VRFY and EXPN, requiring STARTTLS, requiring authentication for submission, and restricting relay to authorized domains. A tester records which settings are visible. Deeper verification requires a controlled test with client approval.

Enterprise SMTP enumeration starts with MX records from DNS. The tester maps each mail server to an address. Cloud mail providers may hide the backend. The tester records what is visible from outside. [[Cloud-Service-Enumeration]] covers cloud services.

The handoff is direct. A mail transfer agent version narrows advisory checks. [[Introduction-to-Vulnerability-Analysis]] explains verification. [[False-Positives-and-False-Negatives]] explains why a greeting alone is not a finding.

### Historical Perspective

SMTP did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that mail servers would relay only for known partners on a trusted network. Later revisions added extension negotiation, authentication, and TLS upgrades. The standards that define it today are RFC 5321, RFC 3207, and RFC 4954. A tester who reads the history understands why the extension list is a configuration statement published by the server before any authentication. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with SMTP enumeration. The first is sending a test message during enumeration. The correction is to stop at EHLO and record the extensions. The second is verifying real user addresses. The correction is to use only lab accounts created for the exercise. The third is assuming STARTTLS is required because it is advertised. The correction is to record whether encryption is optional or enforced. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from a mail client library or a raw control connection is evidence with a source. The source is the server greeting and the multiline EHLO response. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. An MX name that matches a greeting hostname and a live port 25 confirms the mail server role When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. a smart host may answer for a domain without holding any mailboxes A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can disable VRFY and EXPN, require authentication, enforce TLS, and restrict relay to authorized domains A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. A mail transfer agent version and relay policy support targeted configuration review [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Further Historical Perspective

The SMTP conversation did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that mail servers could be trusted to relay only for local users. Later revisions added authenticated submission and transport encryption. The standards that define it today are RFC 5321 and RFC 3207. A tester who reads the history understands why the multiline extension reply is a published configuration statement. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Further Common Mistakes and Corrections

Beginners make predictable errors with mail service enumeration. The first is reading a 250 reply as proof that a user exists. The correction is to record the exact command and code and avoid real user tests. The second is assuming the greeting hostname is the final destination. The correction is to compare it with the MX record and the receiving domain. The third is sending a message to test relay. The correction is to stop at EHLO and use only lab destinations if relay is in scope. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Further Evidence, Corroboration, and Limits

Output from a raw TCP connection to the mail port is evidence with a source. The source is the 220 greeting and the 250 extension list. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A hostname in the greeting that matches an MX record confirms the mail role When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. a provider edge may terminate the connection before the real mail server A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Further Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can restrict relay, disable legacy verification commands, require TLS, and alert on repeated connection attempts A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Further Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Mail configuration facts support targeted configuration review and advisory checks [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

The closing rule for mail enumeration is to observe without delivering. A greeting and an extension list describe the service. Sending mail or testing real accounts changes the nature of the test.

### Advanced Historical Perspective

Mail routing context did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that a domain's mail was handled by a single server. Later revisions added multipleMX records, priority values, and smart hosts. The standards that define it today are RFC 5321 and RFC 1035. A tester who reads the history understands why MX priority determines which server receives mail first. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Advanced Common Mistakes and Corrections

Beginners make predictable errors with mail infrastructure mapping. The first is probing only the lowest numbered MX host. The correction is to record every MX record in the lab zone. The second is assuming the greeting name is the canonical hostname. The correction is to compare it with DNS and certificate names. The third is testing account existence on a public provider. The correction is to restrict verification to lab accounts only. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Advanced Evidence, Corroboration, and Limits

Output from a mail client and a DNS resolver is evidence with a source. The source is MX records and SMTP replies. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A greeting that matches the highest priority MX record confirms the primary mail path When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. a provider may route mail differently from the published MX priority A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Advanced Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can publish accurate MX records, restrict relay, and monitor connection patterns A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Advanced Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Mail topology informs configuration review and phishing-resistance assessment [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- Related: [[DNS-Enumeration]], [[Service-Enumeration]], [[Version-Detection]], [[Banner-Grabbing]]
- Contrast: [[FTP-Enumeration]], [[HTTP-and-HTTPS-Enumeration]]
- Quality: [[False-Positives-and-False-Negatives]], [[Enumeration-Result-Analysis]]
- Handoff: [[Introduction-to-Vulnerability-Analysis]]

## References

- [RFC 5321: Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — IETF. 2008. Accessed 2026-11-26.
- [RFC 3207: SMTP Service Extension for Secure SMTP over TLS](https://www.rfc-editor.org/rfc/rfc3207) — IETF. 2002. Accessed 2026-11-26.
- [RFC 4954: SMTP Service Extension for Authentication](https://www.rfc-editor.org/rfc/rfc4954) — IETF. 2007. Accessed 2026-11-26.
- [RFC 1035: Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. 1987. Accessed 2026-11-26.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) — OWASP. Accessed 2026-11-26.
