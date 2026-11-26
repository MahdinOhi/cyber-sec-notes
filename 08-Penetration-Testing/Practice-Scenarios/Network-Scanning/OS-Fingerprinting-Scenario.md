---
title: OS Fingerprinting Scenario
aliases:
  - OS Fingerprinting Lab Exercise
tags:
  - penetration-testing
  - practice-scenario
  - network-scanning
  - fingerprinting
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Module 10 Practice Scenarios
difficulty: Intermediate
---

# OS Fingerprinting Scenario

This scenario teaches operating system identification from network behaviour. You run active fingerprinting with Nmap and passive observation with a packet capture. You compare both results and record uncertainty. The lab target is a local virtual machine.

> [!info]+ Key idea
>
> Operating system fingerprinting compares small differences in packet behaviour with known patterns. It produces a guess with a confidence value. Virtualization, firewalls, and proxies can distort that guess.

Code validation label: NOT_TESTED. Commands were reviewed against official documentation but were not executed in a live lab during writing.

---

## Scenario Title

Active and Passive Operating System Fingerprinting of Lab Host `10.10.30.61`.

Different operating systems build TCP and Internet Protocol (IP) packets in slightly different ways. Initial time to live (TTL), window size, and option order can differ. Fingerprinting tools collect those details and match them to a database of known signatures. The result is an estimate, not a fact.

The lab includes one Linux target and one Windows target on an isolated switch. You will fingerprint both. You will also capture ordinary traffic from the student VM and infer its likely operating system without sending a probe.

---

## Difficulty Level

| Attribute | Value |
|---|---|
| Overall difficulty | Intermediate |
| Prior knowledge needed | TCP and IP header fields, basic Nmap use |
| New concepts introduced | Active fingerprinting, passive fingerprinting, signature matching, TTL, TCP window, virtualization effects |
| Technical risk in lab | Low to moderate. Probes are read-only but can be detected. |

The difficulty comes from uncertainty. Two methods may disagree. You must decide which evidence is stronger and explain why. That decision is the learning goal.

---

## Estimated Completion Time

| Activity | Time |
|---|---|
| Review fingerprint theory and fields | 30 minutes |
| Run active fingerprinting on both targets | 40 minutes |
| Capture and read passive traffic | 45 minutes |
| Compare results and investigate disagreement | 40 minutes |
| Write the fingerprint report | 30 minutes |
| Total | About 185 minutes |

Allow extra time for reading packet fields. A first encounter with TTL and window size takes patience. The instructor can provide a labeled sample capture if needed.

---

## Learning Objectives

After finishing this scenario you can:

1. Explain what a TCP/IP stack fingerprint is.
2. Name three header fields used in fingerprinting and describe each.
3. Run Nmap OS detection against a lab host and read the confidence value.
4. Capture traffic passively and identify likely TTL and window values.
5. Compare active and passive fingerprint results.
6. Explain why virtualization can change a fingerprint.
7. Record an operating system guess with evidence and uncertainty.
8. State why fingerprinting matters for vulnerability research.

---

## Background Story

Aster Range Academy wants to understand what an observer can learn about its lab hosts. The academy has two machines: one Linux VM and one Windows VM. Both sit on the same isolated segment. Authorization AUTH-2026-11-028 permits OS detection probes against both hosts and passive capture on the segment.

The instructor has applied a packet normalization rule to one host. That rule changes some header fields. The result may not match the real operating system. This is intentional. It forces you to treat fingerprinting as evidence with limits.

Your deliverable is a short fingerprint report. For each host you record the active result, the passive result, the evidence, and a confidence judgement.

---

## Lab Architecture

The lab uses a student VM, two target VMs, and an isolated switch. The student VM runs Nmap for active probes and `tcpdump` for passive capture. The switch has no internet gateway.

```mermaid
flowchart TD
  A["Student VM 10.10.30.12"] --> B["Isolated lab switch"]
  B["Isolated lab switch"] --> C["Linux target 10.10.30.61"]
  B["Isolated lab switch"] --> D["Windows target 10.10.30.62"]
  A["Student VM 10.10.30.12"] --> E["Nmap OS detection"]
  A["Student VM 10.10.30.12"] --> F["Passive packet capture"]
  E["Nmap OS detection"] --> G["Signature match"]
  F["Passive packet capture"] --> H["TTL and window values"]
```

The diagram separates active and passive paths. Active detection sends crafted probes. Passive capture only listens. Both paths lead to a guess. Keeping them separate in your notes is important because they have different evidence strength.

---

## Required Software

| Software | Purpose | Availability and licence status on 2026-11-26 |
|---|---|---|
| Nmap | Active OS detection | Free for end users under NPSL. Verified 2026-11-26 from official legal notice. |
| `tcpdump` or Wireshark | Passive capture and field reading | Free open-source tools. Confirm package availability. |
| Text editor | Write the fingerprint report | Any local editor. No licence concern. |

Active OS detection usually needs raw packet privileges. Use the lab account approved by the instructor. Do not install drivers or change global permissions for the exercise.

---

## Network Topology

| Host | Address | Role |
|---|---|---|
| Student VM | 10.10.30.12 | Probe source and capture point |
| Linux target | 10.10.30.61 | Active fingerprint target |
| Windows target | 10.10.30.62 | Active fingerprint target |
| Isolated network | 10.10.30.0/24 | No internet gateway |

Confirm both targets are running. A powered-off VM produces no fingerprint and may be mistaken for a filtered host. Check with a single TCP connection to a known open port on each host.

Confirm that your capture interface is the lab interface. On a machine with several interfaces, capturing the wrong one produces an empty file. Use `ip addr` or `ipconfig` to identify it.

---

## Scope and Authorization

> [!warning]+ Authorization boundary
>
> Send OS detection probes only to 10.10.30.61 and 10.10.30.62. Capture traffic only on the lab interface. Do not probe other hosts. Do not use evasion techniques against monitoring systems.

Authorization AUTH-2026-11-028 states:

- Authorized assets: the two named target VMs and the lab segment.
- Authorized actions: Nmap OS detection, TCP connect probes, and passive capture.
- Authorized window: the practical session.
- Prohibited actions: exploitation, evasion of monitoring, and probing other addresses.
- Defensive note: the instructor will show detection logs during review.
- Emergency stop: instructor can halt activity.

Evasion is specifically prohibited. Some tools can alter probe timing to avoid detection. Using them in this lab would defeat the defensive lesson. Keep probes ordinary and observe how they appear in logs.

---

## Initial Conditions

Confirm these before you start:

1. Your VM has address 10.10.30.12 and Nmap supports `-O`.
2. Both targets are running and reachable on one known port.
3. Your capture interface is the lab interface.
4. The instructor confirms that packet normalization is active on one host but does not reveal which.
5. Your evidence folder exists.

If OS detection fails for lack of privileges, ask the instructor for the approved method. Do not work around the permission model on your own.

---

## Starting Information

```text
Engagement: ATR-2026-028
Client: Aster Range Academy (fictional)
Targets: 10.10.30.61 and 10.10.30.62
Scanner and capture point: 10.10.30.12
Authorization: AUTH-2026-11-028
Deliverable: operating system fingerprint report
```

The brief gives addresses but no operating system names. You must infer them. Do not ask which host has the normalization rule.

---

## Reconnaissance Tasks

Review the fields first. The IP TTL field limits packet lifetime. Each router reduces it by one, so the initial value hints at the sender operating system. The TCP window field advertises receive buffer size. Default values differ across systems. TCP options and their order also differ. Nmap combines many such signals into a signature.

A signature is a pattern of several fields, not a single number. Nmap sends a set of probes that include a normal SYN, a SYN with unusual option combinations, and other carefully formed segments. It records how the target replies to each one. It then compares the combined reply pattern with a database of known stacks. The database is built from observations of real systems. When a pattern matches several entries, Nmap reports several possibilities and an accuracy value. The accuracy value reflects the quality of the match, not the security of the host.

TCP options deserve a closer look. Options are extra fields in the TCP header that negotiate behaviour such as maximum segment size and window scaling. Different stacks place these options in different orders. That order is often more distinctive than the values themselves. Packet normalization can rewrite TTL and window values but may leave option order unchanged. That is why passive reading of several fields is stronger than reading one.

Run active detection on both targets.

```bash
sudo nmap -O --osscan-limit -p 22,80 10.10.30.61,10.10.30.62
```

Purpose: perform OS detection on two hosts that have at least one open port. The `-O` flag enables detection. `--osscan-limit` restricts probes to hosts with a known open port, which reduces noise. Expected output includes a guessed operating system and an accuracy value. This output is illustrative, not captured from a real run. Nmap may say that the host is a virtual machine or a device with a customized stack. Record that wording exactly.

Add version detection if you want more context for the report.

```bash
sudo nmap -O -sV --osscan-limit -p 22,80 10.10.30.61,10.10.30.62
```

Purpose: combine OS and service information. Expected output adds service columns. This output is illustrative. Do not use the service name as proof of the operating system. Services run on many systems.

For full flag explanations, see [[Operating-System-Fingerprinting]] and [[Nmap-for-Enumeration]].

---

## Enumeration Tasks

Passive fingerprinting reads traffic you did not create. In this lab you generate ordinary connections with `curl` and capture the replies. You are not sending crafted probes. The capture is allowed by the authorization.

Start a capture in one terminal.

```bash
sudo tcpdump -ni eth0 -c 40 -w lab-passive.pcap 'tcp port 80'
```

Purpose: capture forty TCP segments on port 80 to a file. Replace `eth0` with your lab interface name. Expected output shows the number of packets captured. This output is illustrative.

In a second terminal, generate normal traffic.

```bash
curl -s -o /dev/null http://10.10.30.61/ ; curl -s -o /dev/null http://10.10.30.62/
```

Purpose: create ordinary HTTP requests. The `-o /dev/null` flag discards page content. Expected output is empty. This output is illustrative.

Read the captured fields with `tcpdump`.

```bash
sudo tcpdump -nn -r lab-passive.pcap -c 10 'tcp[tcpflags] & tcp-syn != 0'
```

Purpose: display SYN and SYN-ACK segments with TTL and window values. Expected output includes lines with `ttl` and `win` fields. This output is illustrative. Compare values between the two targets. A difference supports the idea that the hosts use different stacks.

If Wireshark is available, open the capture and inspect the Internet Protocol header and Transmission Control Protocol header of a SYN-ACK. Record the TTL, window size, and option order. These are the same kinds of fields Nmap uses.

Compare active and passive results. If they agree, confidence increases. If they disagree, look for a cause. The normalization rule in this lab is one cause. A firewall that rewrites TTL is another.

---

## Vulnerability Analysis Tasks

An operating system guess is context, not a vulnerability. It helps you choose later research. It is not a finding on its own.

The practical value is efficiency. If the stack looks like a Linux family, later version research can focus on Linux package advisories. If it looks like a Windows family, research can focus on vendor bulletins for that product line. This saves time and avoids irrelevant checks. It never replaces direct evidence. A tester who says "the host is probably Linux, so it must have this issue" has replaced evidence with a stereotype.

Valid notes include:

- Active detection suggests a Linux family for the first host with high accuracy.
- Passive TTL and window values differ between the two hosts.
- One result conflicts with the other, so confidence is reduced.

Invalid notes include:

- The host is vulnerable because it runs Linux.
- The Windows host is unpatched because it answered a probe.
- Packet normalization proves a security control is strong.

Write questions for a later phase. If you research a version, use [[Software-Version-Analysis]] and cite vendor advisories. Do not assign a severity score here.

---

## Exploitation Validation Tasks

No exploitation is authorized or performed. Active OS detection sends crafted probes and reads replies. It does not execute code. It does create distinctive traffic that monitoring can detect.

Record "no exploit executed" in your notes. During review the instructor may show detection logs. Compare those logs with your probe timing. Understanding the defensive view is part of professional testing.

Do not attempt to bypass detection. The rules of engagement forbid it. A tester who hides activity from monitoring without authorization creates a serious trust problem.

---

## Privilege Analysis Tasks

Not applicable. You used no account and gained no access. No token or group membership was examined.

Write one sentence stating that no credentials were used. Add a note that raw packet privileges were used only for scanning and capture, not for access to the targets. That distinction matters in a report.

---

## Evidence Collection Tasks

Save active output and the capture file.

```bash
sudo nmap -O -oA os-scan-01 --osscan-limit -p 22,80 10.10.30.61,10.10.30.62
```

Purpose: save OS detection results in three formats. Expected output is three files. This output is illustrative.

```text
evidence/
  os-scan-01.nmap
  os-scan-01.gnmap
  os-scan-01.xml
  lab-passive.pcap
  field-notes.md
  fingerprint-report.md
```

Add a header to each file with the command, targets, date, and authorization reference. Do not modify the packet capture. Put field readings in `field-notes.md`.

Mark all output as illustrative if it came from the lab dataset. Never present invented field values as captured evidence.

---

## Reporting Tasks

Write a report with one section per target. In each section include:

1. Active result and accuracy value.
2. Passive field values you observed.
3. Agreement or disagreement between methods.
4. A confidence judgement with a reason.

Add a methods statement naming the flags and the capture interface. Include the authorization reference. Add a limitations statement covering virtualization, packet normalization, firewalls, and proxies. These factors can change fingerprints without changing the operating system.

Peer-review by asking a classmate to explain why you trusted one result over the other. If they cannot follow your reasoning, rewrite the section.

---

## Expected Observations

A correct submission shows two active results with accuracy values. It shows passive field values from the capture. It shows at least one case where the evidence is not conclusive.

You should see a disagreement or a low accuracy value on one host. That is intentional. A submission with perfect certainty on both hosts probably ignored the normalization rule.

You should not report a vulnerability. If your report contains a severity rating, you have left the scope of this scenario.

---

## Hints

Use `--osscan-limit` to keep probes targeted. It requires an open port, which you already know from earlier scans.

Read TTL and window values from SYN-ACK segments. Those are the reply packets that reveal the target stack.

Compare methods, do not average them. Two different signals with different reliability should be discussed, not merged into one number.

Treat a virtual machine result as a likely outcome in this lab. Most training targets are virtual.

Measure the accuracy value before you write the conclusion. Nmap may report several candidate systems with similar scores. In that case the honest conclusion is a family, not a product. Write "likely Linux family" rather than a specific distribution. A reviewer can then see exactly how far the evidence reached.

Keep the capture file untouched. Analysis belongs in a separate notes file. Record which capture filter you used, because a filter that excludes SYN packets removes the most useful evidence.

---

## Common Mistakes

Treating an OS guess as a verified fact. It is a probability with a confidence value.

Capturing on the wrong interface. An empty capture is not evidence of a silent host.

Skipping the limitations section. Fingerprinting is easily distorted.

Using evasion to avoid detection logs. That is forbidden in this engagement.

Using a service name as proof of an operating system. Services are portable.

Editing the capture file. Raw evidence must stay raw.

---

## Cleanup Instructions

1. Save all evidence files including the packet capture.
2. Confirm no capture process remains. Check with `ps` on Linux.
3. Confirm no OS detection scan is still running.
4. Restore the student VM snapshot if requested.
5. Delete temporary captures outside the evidence folder.
6. Do not publish the fingerprint report outside the course.

```powershell
Get-Process nmap,tcpdump -ErrorAction SilentlyContinue | Select-Object Id,ProcessName
```

Purpose: confirm no scan or capture process remains. Privileges: none. Expected output is empty. This output is illustrative.

---

## Discussion Questions

1. Which header fields are most useful in OS fingerprinting?
2. Why does a router reduce TTL and how does that affect passive inference?
3. Why can virtualization change a fingerprint?
4. What does Nmap accuracy value actually represent?
5. How did the normalization rule affect your confidence?
6. What defensive signal does active OS detection create?
7. Why is fingerprinting useful before vulnerability research?

---

## Further Learning Resources

- [[Operating-System-Fingerprinting]] — theory and signature matching.
- [[Nmap-for-Enumeration]] — flag reference.
- [[Reconnaissance-vs-Scanning-vs-Enumeration]] — phase boundaries.
- [[False-Positives-and-False-Negatives]] — handling uncertain results.
- `01-Networking-Fundamentals/` — IP and TCP header fields in detail.
- `03-Network-Security/` — detection and monitoring concepts.

---

## References

- [RFC 791 — Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF. 1981. Accessed 2026-11-26.
- [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — IETF. 2022. Accessed 2026-11-26.
- [Nmap Reference Guide — OS Detection](https://nmap.org/book/man-os-detection.html) — Nmap Project. Accessed 2026-11-26.
- [Nmap Legal Notices](https://nmap.org/book/man-legal.html) — Nmap Project. Accessed 2026-11-26.
- [Wireshark Documentation](https://www.wireshark.org/docs/) — Wireshark Foundation. Accessed 2026-11-26.
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. 1996. Accessed 2026-11-26.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
