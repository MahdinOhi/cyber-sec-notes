---
title: Scanning Techniques Concepts
aliases:
  - Port Scanning Techniques
  - Scan Technique Comparison
tags:
  - penetration-testing
  - enumeration
  - scanning
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: intermediate
---

# Scanning Techniques Concepts

> [!info]+ Key idea
>
> Scanning techniques differ in which packets they send and which replies they trust. SYN, connect, FIN, NULL, XMAS, ACK, and UDP scans each trade speed, privilege needs, reliability, and visibility.

> [!warning]+ Authorized labs only
>
> Use these techniques only on lab hosts or systems with written permission. Some techniques are more visible or more likely to affect fragile devices.

## 1. Fundamentals: A Toolkit of Probes

No single scan works everywhere. A firewall may block one probe and allow another. An operating system may ignore a technique that another stack answers. A tester selects a technique based on the question and the environment.

TCP scans dominate because most services use TCP. A SYN scan is fast and quiet. A connect scan works without special privileges. A FIN or NULL scan can reveal stack behavior. An ACK scan maps filtering. UDP scans find services that have no handshake. [[TCP-Enumeration]] and [[UDP-Enumeration]] cover the transports. [[TCP-Port-States]] defines the resulting states.

Terminology includes raw socket, handshake, flag, stateful filtering, and vantage point. A raw socket lets a tester build packets. The handshake is the TCP setup exchange. A flag is a control bit. Stateful filtering tracks connections. The vantage point is the network position of the scanner.

Use cases include host discovery, port discovery, firewall mapping, and OS fingerprinting. A tester records the technique beside each result. That record explains what the client's logs may contain.

## 2. Core Theory: How Techniques Work

A SYN scan sends a SYN segment. A SYN-ACK means open. A RST means closed. Silence suggests filtered. The scanner sends RST after a SYN-ACK to avoid completing the connection. This is the default for many assessments because it is fast and produces fewer application logs.

A connect scan asks the operating system to complete the handshake. A successful connection means open. A refusal means closed. A timeout means filtered. It needs no special privilege and leaves completed connections in logs.

A FIN scan sends a segment with the FIN flag. RFC 793 says a closed port replies with RST and an open port ignores it. Many stacks differ. The result is often open-or-filtered. A NULL scan sets no flags. An XMAS scan sets FIN, URG (urgent), and PUSH. Both rely on the same RFC behavior.

An ACK scan sets only the ACK flag. It does not find open ports. It maps filtering by examining RST replies and ICMP (Internet Control Message Protocol) errors. A tester uses it to explain why a SYN scan returned filtered states.

An ICMP scan uses echo requests for host discovery. It does not find ports. Many hosts block it. A tester combines it with TCP discovery probes. [[Port-Enumeration]] explains discovery.

The following diagram shows the scanning workflow.

```mermaid
flowchart TD
  A["Authorized target list"] --> B["Host discovery"]
  B --> C["Choose TCP technique"]
  B --> D["Choose UDP technique"]
  C --> E["SYN or connect scan"]
  C --> F["FIN NULL XMAS or ACK probe"]
  D --> G["Protocol-specific UDP probe"]
  E --> H["Classify port states"]
  F --> H
  G --> H
  H --> I["Corroborate ambiguous results"]
  I --> J["Service and version detection"]
```

The diagram shows that technique choice happens before classification. A result cannot be interpreted without knowing the technique.

## 3. Technical Internals: Flags and Replies

The TCP header contains six common flags. SYN starts a connection. ACK acknowledges data. FIN ends a connection. RST resets a connection. PSH pushes data. URG marks urgent data. A scan sets one or more flags and reads the reply.

The table below summarizes techniques.

| Technique | Flags sent | Open indication | Privilege | Visibility |
|---|---|---|---|---|
| SYN | SYN | SYN-ACK | Raw socket | Low at app layer |
| Connect | Full handshake | Success | None | High in service logs |
| FIN | FIN | Silence | Raw socket | Medium |
| NULL | None | Silence | Raw socket | Medium |
| XMAS | FIN URG PUSH | Silence | Raw socket | Medium |
| ACK | ACK | RST means unfiltered | Raw socket | Medium |
| UDP | Datagram | Reply | Raw socket | Low in some logs |

Stack behavior varies. Some systems send RST for FIN on an open port. Some normalize TTL values. A technique that works on Linux may fail on Windows. A tester corroborates unusual results with a SYN scan.

Timing affects accuracy. A scanner waits for replies. A short timeout produces false filtered states. A long timeout slows the scan. Rate limiting on the target can produce the same effect. The tester adjusts timing in the lab and records the setting.

Fragmentation is sometimes discussed as an evasion technique. It can affect how a target reassembles packets. A tester must not use it outside a lab because it can affect third-party devices and produces unreliable results. The professional default is a standard probe with documented scope.

### Stateful Filtering

A stateful firewall tracks connections. It may allow replies to known connections and block unsolicited packets. A SYN scan produces many half-open connections. A stateful device may rate-limit them. An ACK probe may pass where a SYN is blocked. That is why ACK scans help explain filtering.

## 4. Practical Implementation: Comparing Techniques in a Lab

The lab has a Linux VM at `192.168.56.10` and a Windows VM at `192.168.56.20`. Written authorization is recorded.

```bash
# SYN scan on the Linux lab host.
nmap -sS -p 1-1000 192.168.56.10

# Connect scan for comparison.
nmap -sT -p 1-1000 192.168.56.10

# ACK scan to map filtering.
nmap -sA -p 1-1000 192.168.56.20
```

Purpose: the three commands exercise different techniques on the same lab range. Full tool documentation is in `05-Linux-and-Ethical-Hacking-Tools/`.

Privileges: SYN and ACK need root. Connect does not.

Expected output: SYN and connect agree on most ports. ACK reports unfiltered or filtered states. All output described here is illustrative. No live execution occurred.

Interpretation rules: compare results. Explain disagreements by technique behavior. Record the command used. Do not discard odd results.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| Using FIN results as proof of open | False conclusion | Corroborate with SYN |
| No raw socket privilege | Technique fails | Use connect or root |
| Aggressive timing | False filtered states | Slow the scan |
| Ignoring OS differences | Wrong expectations | Test on both lab hosts |

Defensive relevance: each technique produces different telemetry. An IDS (intrusion detection system) may alert on SYN sequences but not on connect scans. The tester records the command list so a blue team can validate detection.

## 5. Advanced Practice: Selection and Boundaries

Technique selection is a professional decision. A tester asks what question needs answering. For a reliable port inventory, SYN is best. For a host without raw socket access, connect is fine. For firewall mapping, ACK is useful. For UDP services, protocol-specific probes win. Documenting the choice is part of methodology.

Evasion techniques must stay inside the lab. Decoy addresses can involve third parties. Fragmentation can affect middleboxes. Spoofed sources can involve innocent hosts. A professional engagement uses agreed scope and rate limits instead. [[False-Positives-and-False-Negatives]] explains how unusual techniques can also reduce accuracy.

Enterprise scanning uses conservative defaults. A tester scans in windows agreed with the client. Rate limits protect fragile systems. Results are stored with the technique label. [[Enumeration-Automation]] explains the pipeline.

The handoff to vulnerability analysis is direct. Reliable states identify services to check. [[Introduction-to-Vulnerability-Analysis]] explains verification. [[Enumeration-Result-Analysis]] explains evidence judgment.

### Historical Perspective

Scan technique selection did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that one scan technique was sufficient for every target. Later revisions added a technique set matched to the question and the environment. The standards that define it today are RFC 793, RFC 768, and Nmap technique documentation. A tester who reads the history understands why a technique determines both what the tester learns and what the defender can see. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with scan technique choice. The first is using FIN results without corroboration. The correction is to confirm unusual results with SYN. The second is choosing the fastest technique by default. The correction is to choose the technique that answers the question safely. The third is using evasion tricks outside the lab. The correction is to use agreed scope and rate limits instead. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from a scanner with multiple techniques is evidence with a source. The source is crafted packets and their replies. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. An ACK result that matches a filtered SYN result supports a firewall policy conclusion When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. stack behavior varies, so a technique may fail on some systems A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can recognize technique signatures and tune alerts using the tester's command list A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Reliable states from a chosen technique feed analysis [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Further Historical Perspective

Technique trade-offs did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that the quietest technique was always the best choice. Later revisions added a balanced view of speed, accuracy, privilege, and visibility. The standards that define it today are Nmap technique documentation and NIST SP 800-115. A tester who reads the history understands why visibility is not the same as authorization. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Further Common Mistakes and Corrections

Beginners make predictable errors with technique trade-off review. The first is preferring a quiet scan without authorization. The correction is to confirm scope before any packet. The second is assuming stealth techniques are more accurate. The correction is to validate accuracy with a standard probe. The third is ignoring the target's fragility. The correction is to use conservative timing in the lab. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Further Evidence, Corroboration, and Limits

Output from a scanner with configurable techniques is evidence with a source. The source is the chosen probe and its reply. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A connect scan that agrees with a SYN scan confirms the port inventory When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. no technique removes the need for authorization A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Further Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can map technique signatures to alert rules and test them in purple-team labs A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Further Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Well-chosen techniques produce reliable inputs [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Advanced Historical Perspective

Technique evidence notes did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that the command line alone explained the technique. Later revisions added a short note describing what each probe sent and what it proved. The standards that define it today are Nmap technique documentation. A tester who reads the history understands why a reviewer needs the technique to judge the reliability of a state. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Advanced Common Mistakes and Corrections

Beginners make predictable errors with technique documentation. The first is writing only the port list. The correction is to write the technique and timing beside the list. The second is assuming all tools use the same probe. The correction is to name the tool and version in the evidence log. The third is changing technique mid-scan without a note. The correction is to record the change and the reason. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Advanced Evidence, Corroboration, and Limits

Output from a documented scan run is evidence with a source. The source is the command, tool version, and reply data. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A disagreement between two tools is explained by their different probes When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. tool behavior can change between releases A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Advanced Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can match technique notes to alert signatures A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Advanced Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Documented technique choices make states interpretable [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- Transport: [[TCP-Enumeration]], [[UDP-Enumeration]], [[TCP-Port-States]], [[Port-Enumeration]]
- Analysis: [[Enumeration-Result-Analysis]], [[False-Positives-and-False-Negatives]]
- Automation: [[Enumeration-Automation]]
- Handoff: [[Introduction-to-Vulnerability-Analysis]]

## References

- [Nmap Reference Guide: Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project. Accessed 2026-11-26.
- [Nmap Reference Guide: Port States](https://nmap.org/book/port-states.html) — Nmap Project. Accessed 2026-11-26.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF. 1981. Accessed 2026-11-26.
- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768) — IETF. 1980. Accessed 2026-11-26.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) — OWASP. Accessed 2026-11-26.
