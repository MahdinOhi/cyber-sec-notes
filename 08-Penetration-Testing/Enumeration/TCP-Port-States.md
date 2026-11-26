---
title: TCP Port States
aliases:
  - Port States
  - Nmap Port States
tags:
  - penetration-testing
  - enumeration
  - tcp
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: intermediate
---

# TCP Port States

> [!info]+ Key idea
>
> TCP port states describe what a scanner can conclude from a reply. Open, closed, filtered, unfiltered, open-or-filtered, and closed-or-filtered each carry a different level of certainty.

> [!warning]+ Authorized labs only
>
> Probe only lab hosts or systems with written permission. A state describes one observation from one vantage point at one time.

## 1. Fundamentals: Why States Exist

A scanner cannot always say whether a port is open. The target may reply, may refuse, or may say nothing. A firewall may interfere. To represent this uncertainty, scanners use a small set of states. Learning these states is essential to reading scan output correctly.

The six standard states are open, closed, filtered, unfiltered, open-or-filtered, and closed-or-filtered. Each is a conclusion from a specific probe and reply. A state is not a permanent property of the host. It is an observation. [[Port-Enumeration]] explains how ports are probed. [[TCP-Enumeration]] explains the handshake.

Open means a process accepted a connection. Closed means the host replied that no process listens. Filtered means a device blocked the probe. Unfiltered means the port is reachable but the scanner cannot determine whether it is open. The two combined states mean the scanner cannot distinguish between two possibilities.

Terminology includes SYN, SYN-ACK, RST, ACK, FIN, and ICMP (Internet Control Message Protocol). These are control bits and messages used during probing. A tester reads replies to assign a state.

Use cases include building a service inventory, identifying firewall policy, and avoiding false findings. A tester who reports a filtered port as closed creates a false negative. [[False-Positives-and-False-Negatives]] covers that error.

## 2. Core Theory: Mapping Replies to States

A SYN probe to an open port returns SYN-ACK. A SYN probe to a closed port returns RST. A SYN probe that produces no reply or an ICMP error is filtered. These three rules cover most scans.

A connect scan uses the operating system. A successful connection means open. A refusal means closed. A timeout means filtered. The results map to the same states. The difference is visibility, not meaning.

FIN, NULL, and XMAS probes produce weaker conclusions. A RST reply suggests closed. Silence may mean open or filtered. That is why those techniques often produce open-or-filtered. [[Scanning-Techniques-Concepts]] compares techniques.

An ACK probe produces filtering information. A RST reply suggests unfiltered. No reply suggests filtered. The probe does not find open ports. It maps firewall behavior.

ICMP errors matter. An administratively prohibited message indicates filtering. A port-unreachable message indicates a closed port for UDP. For TCP scans, ICMP errors usually indicate filtering by an intermediate device.

The following flowchart shows state assignment for a SYN scan.

```mermaid
flowchart TD
  A["Send SYN probe"] --> B{"Reply received"}
  B -->|SYN-ACK| C["Open"]
  B -->|RST| D["Closed"]
  B -->|ICMP error| E["Filtered"]
  B -->|No reply| F["Filtered or open depending on tool"]
  F --> G["Record exact state and method"]
  C --> G
  D --> G
  E --> G
```

The flowchart shows why the exact state string must be recorded.

## 3. Technical Internals: State Tables and Ambiguity

The table below maps probes to states. It is a reference for interpreting output.

| Probe | Reply | State | Confidence |
|---|---|---|---|
| SYN | SYN-ACK | Open | High |
| SYN | RST | Closed | High |
| SYN | No reply | Filtered | Medium |
| SYN | ICMP error | Filtered | Medium |
| Connect | Success | Open | High |
| Connect | Refused | Closed | High |
| Connect | Timeout | Filtered | Medium |
| FIN | No reply | Open-or-filtered | Low |
| FIN | RST | Closed | Medium |
| ACK | RST | Unfiltered | Medium |
| ACK | No reply | Filtered | Medium |

### Open-or-Filtered

This state means the probe produced no reply. The port may be open with a service that ignores the probe. It may also be filtered by a firewall. A tester cannot tell from one probe. The correct response is a second probe with a different technique. If that probe returns SYN-ACK, the port is open. If it still produces silence, the state remains unresolved.

### Closed-or-Filtered

This state appears when an ICMP error suggests a closed port but filtering cannot be ruled out. A tester records it as given. The tester does not convert it to closed. [[UDP-Enumeration]] explains similar ambiguity in UDP scanning.

### Unfiltered

Unfiltered does not mean open. It means the probe reached the port and the target replied in a way that shows no firewall blocked it. An ACK that returns RST produces this state. The tester needs another probe to determine whether a process listens.

### State Changes Over Time

States can change. A service may start or stop. A firewall rule may be updated. A load balancer may shift traffic. The tester records a timestamp beside each state. A state observed two hours ago may not describe the current system. [[Enumeration-Result-Analysis]] explains freshness rules.

## 4. Practical Implementation: Reading States in a Lab

The lab has a target VM at `192.168.56.10`. Written authorization is recorded. The tester runs two scans with different techniques.

```bash
# SYN scan for precise states.
nmap -sS -p 22,80,443,8080 192.168.56.10

# Connect scan for comparison.
nmap -sT -p 22,80,443,8080 192.168.56.10

# ACK scan for filtering behavior.
nmap -sA -p 22,80,443,8080 192.168.56.10
```

Purpose: `-sS` uses SYN probes. `-sT` uses full connections. `-sA` uses ACK probes for firewall mapping. Full tool documentation is in `05-Linux-and-Ethical-Hacking-Tools/`.

Privileges: SYN and ACK scans need raw socket access. Connect scans do not.

Expected output: SYN reports open for some ports. Connect reports the same. ACK reports unfiltered or filtered. All output described here is illustrative. No live execution occurred.

Interpretation rules: record exact state strings. Compare techniques. Treat combined states as unresolved. Note the timestamp.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| Reading filtered as closed | False negative | Keep the filtered label |
| Reading unfiltered as open | False positive | Use a SYN probe to confirm |
| Ignoring combined states | Wrong inventory | Label unresolved |
| Comparing scans from different times | False conflict | Record timestamps |

Defensive relevance: a defender sees different packets for each technique. A firewall log can show ACK probes used for mapping. The tester records the artifacts.

## 5. Advanced Practice: Reporting States and Handoff

A report should list states exactly as observed. A table with host, port, state, technique, and timestamp is clear. A reader can see that one port is open and another is filtered. The report then explains any ambiguity. [[Enumeration-Result-Analysis]] explains the analysis step.

States guide vulnerability analysis. Only open ports normally receive deeper checks. Filtered ports are recorded as policy evidence. A combined state may need a second probe. [[Introduction-to-Vulnerability-Analysis]] explains the handoff. [[False-Positives-and-False-Negatives]] explains the cost of wrong states.

At enterprise scale, state data helps map firewall policy. A tester groups filtered ports by address range. Patterns reveal rules. That information is useful to the client even when no vulnerability is found.

Research directions include statistical models of scan replies and better handling of rate limiting. These methods improve accuracy. They do not remove ambiguity.

### Historical Perspective

Port state interpretation did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that a scanner state was a permanent property of a port. Later revisions added state labels that express the limits of a single observation. The standards that define it today are RFC 793 and Nmap port state documentation. A tester who reads the history understands why a combined state is a statement about uncertainty, not a failure of the tool. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Common Mistakes and Corrections

Beginners make predictable errors with state interpretation. The first is converting open-or-filtered to closed. The correction is to keep the exact state and try a second probe. The second is treating unfiltered as open. The correction is to confirm with a SYN probe. The third is comparing states from different times. The correction is to record a timestamp beside each state. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Evidence, Corroboration, and Limits

Output from a TCP scanner is evidence with a source. The source is the reply to a specific probe at a specific time. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A port that is open in both SYN and connect results is a reliable open port When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. a middlebox can change the reply after the scan A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can map firewall policy from filtered states and monitor unusual probe patterns A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Accurate states define where deeper checks are worthwhile [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Further Historical Perspective

State vocabulary did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that open and closed covered every possible result. Later revisions added combined states that describe genuine uncertainty. The standards that define it today are Nmap port state documentation. A tester who reads the history understands why the vocabulary exists to prevent the tester from overstating a conclusion. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Further Common Mistakes and Corrections

Beginners make predictable errors with state reporting. The first is simplifying combined states in the report. The correction is to use the exact tool label. The second is ignoring the technique column. The correction is to record the technique beside each state. The third is assuming a filtered port is safe. The correction is to describe it as protected by policy, not absent. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Further Evidence, Corroboration, and Limits

Output from a scanner output reader is evidence with a source. The source is state labels produced by a specific technique. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. An open state from two techniques is stronger than one open state When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. states describe reachability, not the safety of the service A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Further Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can review filtered ports as evidence of policy effectiveness A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Further Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Precise states prevent misdirected analysis [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

### Advanced Historical Perspective

States in reports did not appear fully formed. Its design reflects the constraints of the era in which it was created. Early versions assumed that a reader knew the difference between filtered and closed. Later revisions added a short glossary and exact labels in the inventory. The standards that define it today are Nmap port state documentation. A tester who reads the history understands why precise vocabulary prevents a reader from drawing the wrong conclusion. That understanding prevents a common error: treating every observed value as intentional. Some values are legacy artifacts. Others are deliberate configuration choices. Distinguishing the two is part of accurate enumeration.

In a lab, this history is easy to observe. A tester can compare an older implementation with a current one and record the differences. The older system usually reveals more. The current system usually hides more. Both are legitimate. The tester records what was observed rather than what was expected. This habit carries over to client work, where assumptions about versions are often wrong.

### Advanced Common Mistakes and Corrections

Beginners make predictable errors with port state reporting. The first is summarizing all non-open ports as closed. The correction is to list each state separately. The second is using the word vulnerable for a state. The correction is to reserve vulnerability language for verified findings. The third is omitting the technique. The correction is to include the technique in every row. None of these errors is a knowledge gap in the tool. Each is a gap in reasoning about the protocol.

A fourth error is more subtle. A tester may finish an enumeration step with a single observation. One reply rarely establishes a fact. The tester repeats the query, tries a second method, and records the method beside the result. If the two methods disagree, the tester writes that down. Conflict is information. Hiding it produces a report that looks clean but cannot be defended when the client asks how a conclusion was reached.

### Advanced Evidence, Corroboration, and Limits

Output from a scanner report is evidence with a source. The source is state labels with technique and timestamp. A reviewer needs to know that source to judge the claim. The tester records the exact command, the target address, the time, and the identity used. Without those fields, a result cannot be reproduced. Reproducibility is a requirement, not a luxury.

Corroboration strengthens the claim. A filtered port described accurately supports a firewall policy observation When other sources agree with the observation, the fact is strong. When they conflict, the tester keeps both and explains the difference. Common explanations include middleboxes, load balancers, caching, and renamed hosts. The tester does not resolve a conflict by deleting one result.

Limits must be stated. a state is a single observation and may change A limitation written in the report protects the tester. A limitation hidden by silence weakens the whole assessment.

### Advanced Defensive Measures and Detection

The same protocol behavior that supports enumeration also supports detection. A defender can compare its own firewall logs with reported states A defender who understands these signals can build alerts and reduce exposure. The tester provides the exact probe list to the blue team. That list makes the detection exercise measurable.

Controls change results. When a control blocks a query, the tester records the block as evidence that the control works. An absent service may be a filtered service. The report should distinguish "not present" from "not observed". That distinction is one of the most important habits in enumeration.

Data handling also matters. Enumeration can reveal names, addresses, and configuration values. The tester copies only what the engagement needs. Personal data stays out of the report. The client's rules define the boundary, and the tester follows them.

### Advanced Reporting and Handoff

A finding begins with a verified observation, not a raw output line. The tester states what was seen, which method produced it, and how it was verified. The report separates observation from interpretation. That separation lets the reader audit the conclusion.

The handoff to vulnerability analysis is where enumeration pays off. Clear states guide follow-up checks [[Introduction-to-Vulnerability-Analysis]] explains the verification process. [[False-Positives-and-False-Negatives]] explains the cost of unsupported claims. [[CVSS-v4.0]] explains scoring after a finding is confirmed. [[Enumeration-Result-Analysis]] explains how the tester weighs evidence before writing.

Retesting closes the loop. After remediation, the tester repeats the same enumeration step with the same method. A changed result shows that the fix worked. An unchanged result shows that it did not. Evidence written with enough detail supports that comparison.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- Related: [[Port-Enumeration]], [[TCP-Enumeration]], [[UDP-Enumeration]], [[Scanning-Techniques-Concepts]]
- Analysis: [[Enumeration-Result-Analysis]], [[False-Positives-and-False-Negatives]]
- Handoff: [[Introduction-to-Vulnerability-Analysis]]

## References

- [Nmap Reference Guide: Port States](https://nmap.org/book/port-states.html) — Nmap Project. Accessed 2026-11-26.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF. 1981. Accessed 2026-11-26.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF. 1981. Accessed 2026-11-26.
- [Nmap Reference Guide: Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project. Accessed 2026-11-26.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) — OWASP. Accessed 2026-11-26.
