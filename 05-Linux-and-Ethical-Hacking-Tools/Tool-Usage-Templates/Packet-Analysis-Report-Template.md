---
title: Packet Analysis Report Template
aliases:
  - Packet Analysis Report Template
  - PCAP Analysis Report Template
tags:
  - template
  - report
  - wireshark
  - packet-analysis
type: template
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Packet Analysis Report Template

> [!info]+ Key idea
> A packet analysis report turns a capture file into a clear account of what happened on the wire, with the scope and capture method recorded, each conclusion tied to specific packets, severity explained, remediation proposed, and raw evidence kept in the appendix. This template provides that complete structure.

> [!warning]+ Authorized scope
> Analyse only prepared capture files or traffic you generated in your own lab. Never capture or publish traffic from a shared network, and never include real credentials or personal data in a report.

## 1. Purpose of this template

A capture file is raw evidence. By itself it says very little to a reader who does not know the protocol. The analyst's job is to convert packets into a narrative: which hosts spoke, which protocols they used, what the fields meant, and whether anything looked wrong. The report is where that conversion is recorded.

This template requires the six standard parts of a report in this domain: scope, methodology, findings with evidence, severity with rationale, remediation, and appendix. For packet analysis, evidence means frame numbers, protocol layers, and exact display filters. A conclusion without a frame number is not verifiable. The appendix stores the capture metadata, the filter list, and the relevant packet excerpts.

The template also separates what the capture proves from what it suggests. A retransmission proves that a segment was sent again; it suggests loss, but the cause needs more evidence. Keeping that distinction is what makes the report trustworthy.

## 2. When to use this template

Use this template after a Wireshark or tcpdump exercise with a prepared capture or a lab-generated capture. It fits protocol studies of Ethernet, ARP, DNS, DHCP, TCP, and TLS, as well as analysis of a suspicious prepared PCAP. Use [[Port-Scan-Report-Template]] when the subject is scan results rather than packet behaviour, and [[Web-Security-Testing-Report-Template]] when the subject is application logic rather than traffic.

Do not use this template for a capture procedure lab, which uses [[Practical-Lab-Template]]. Do not use it as a forensic report for a real incident; this domain treats network forensics in another section by path, and that work has its own legal requirements.

## 3. The template structure

The block below is a complete worked skeleton using a fictional prepared capture. Keep the required headings in a real report.

```text
# Packet Analysis Report: lab-dns-tcp.pcapng

## 1. Executive Summary
This report analyses a prepared capture from an isolated lab network. The
conversation shows a DNS lookup followed by a TCP exchange with one
retransmission. No credential or personal data appears in the capture.

## 2. Scope
Evidence file: lab-dns-tcp.pcapng, generated for this exercise.
Network: host-only lab segment 192.168.56.0/24.
Hosts in scope: 192.168.56.10 and 192.168.56.20 only.
Excluded: all other traffic and any public capture source.
Analysis window: 2026-11-25, offline review of a prepared file.

## 3. Methodology
Capture: the file was supplied as a prepared teaching capture, not captured
during this analysis.
Tool: Wireshark 4.x and tshark on Ubuntu 24.04.
Display filters used: dns, tcp.flags.syn == 1, tcp.analysis.retransmission,
and ip.addr == 192.168.56.20.
Procedure: list conversations, follow the DNS stream, then inspect TCP flags
and sequence numbers for the exchange, then record frame numbers for each claim.

## 4. Findings and Evidence
A-01: A DNS query for www.lab-example.local returned one A record.
Evidence: frames 12 and 15 in the capture. The query name and response address
are recorded in Appendix A.
A-02: The TCP exchange shows one retransmitted segment.
Evidence: frame 41 is marked tcp.analysis.retransmission by Wireshark. The
sequence number matches frame 39. Appendix B.
A-03: No plaintext credential was observed.
Evidence: a search for common authentication fields returned no frames. This
is an observation about this capture only.

## 5. Severity and Rationale
A-01: Informational. Rationale: a DNS lookup is normal behaviour and no
anomalous domain was observed.
A-02: Low. Rationale: a single retransmission usually indicates transient loss
and is not evidence of an attack. Severity would rise if repeated retransmission
accompanied a reset pattern.
A-03: Informational. Rationale: the absence of credentials in this capture says
nothing about other captures or about encryption in use.

## 6. Remediation
A-02: investigate the lab virtual switch for transient congestion if the pattern
repeats. Keep capture files in a limited access folder and delete them after the
exercise.

## 7. Limitations
The capture is prepared and short. It cannot prove what happened outside its
window. Timestamps depend on the capture host clock. Encrypted payloads were not
decrypted.

## 8. Appendix
Appendix A: DNS frames 12 and 15 with decoded fields.
Appendix B: TCP frames 39 and 41 with sequence and acknowledgment numbers.
Appendix C: display filter list.
Appendix D: capture file metadata including snap length and link type.
```

## 4. How to fill each section

### 4.1 Executive summary and scope

The summary describes the capture and the headline conversation in plain language. Scope names the evidence file, the lab network, the hosts in scope, and the exclusions. State whether the file was prepared or captured for the exercise, because that determines what claims can be made. Never include real user traffic or credentials, and say explicitly that the capture contains generated or prepared data.

### 4.2 Methodology

Record the tool and version, the capture source, and every display filter used. A filter is part of the method: if a reader wants to verify a finding, they need the exact expression. Explain the procedure in order, from listing conversations to following streams to inspecting flags and acknowledging numbers. Where tshark was used, give the command with its filter expression. State that conclusions are tied to frame numbers, because that is what makes the report checkable.

### 4.3 Findings and evidence

Each finding names an observed fact and cites frame numbers. For DNS, record the query name, the response, and the record type. For TCP, record flags, sequence numbers, acknowledgment numbers, and any Wireshark expert annotations. For TLS, record the handshake stages visible without claiming to read encrypted content. Distinguish proof from suggestion: a retransmission is proof of a repeated segment and only a suggestion of loss. Keep findings about absence, such as no credentials observed, clearly limited to the capture examined.

### 4.4 Severity and rationale

Packet level findings are frequently informational or low. That is correct. Use the domain scale and explain the factor that sets the rating, such as whether the pattern is normal protocol behaviour, whether it repeats, and whether it exposes data. State what additional evidence would change the rating. Do not assign high severity to a normal handshake or a single retransmission.

### 4.5 Remediation, limitations, and appendix

Remediation for packet findings is usually about configuration or evidence handling: fix congestion if a pattern repeats, restrict capture file access, and delete files after the lab. Limitations must name the capture window, clock dependence, encryption, and the prepared nature of the file. The appendix stores decoded frames, the filter list, and capture metadata such as link type and snap length.

## 5. Worked example

The skeleton above models disciplined evidence. A-02 names the exact frames and the sequence number that links them, so a reader can load the capture and confirm the claim. A-03 is explicitly limited to this capture, which prevents an overbroad conclusion. Remediation is modest and matches the finding, which is appropriate for a teaching report.

When you adapt the example, keep frame numbers consistent with your own capture and never reuse the illustrative numbers for a different file. If you analyse a suspicious prepared PCAP, describe the anomalous pattern in findings and keep the interpretation in severity with rationale.

A short Mermaid flowchart can show the analysis sequence in the methodology section. Keep labels quoted and avoid semicolons.

```mermaid
flowchart TD
    n10["Load capture"] --> n11["List conversations"]
    n12["List conversations"] --> n13["Apply display filters"]
    n14["Apply display filters"] --> n15["Record frame numbers"]
    n16["Record frame numbers"] --> n17["Write findings"]
```

## 6. Common mistakes to avoid

The most common mistake is stating a conclusion with no frame number. The second is treating a Wireshark annotation as proof of cause; the expert info system labels patterns, it does not diagnose the network. A third is claiming to read encrypted payloads. A fourth is including real traffic in a teaching report. A fifth is omitting the filter list, which makes verification impossible. Finally, do not confuse capture time with packet time when the clock is not synchronised.

## 7. Safety and ethics reminder

State that the capture was prepared or generated in the lab and contains no real personal data. Remind the reader that packet captures can contain secrets, so files must be stored with limited access and deleted after the exercise. Where a finding suggests a security issue, pair it with remediation. Link to [[Practical-Lab-Template]] for the capture exercise and to [[Command-Reference-Template]] for the exact tshark or tcpdump options used.

## Reading protocol layers without overclaiming

A packet report is strongest when each finding names the layer it came from. An Ethernet finding concerns frames and MAC addresses on the local link. An IP finding concerns addressing and fragmentation. A transport finding concerns ports, flags, sequence numbers, and acknowledgments. An application finding concerns a decoded protocol such as DNS or HTTP. Naming the layer prevents a common beginner error, which is attributing a symptom to the wrong part of the stack. A DNS lookup that fails because of a name error is not a TCP problem, even though DNS may have used TCP.

Wireshark expert annotations are useful signals, not verdicts. A label such as retransmission describes a pattern in the capture. It does not prove why the pattern happened. Write the annotation as evidence and keep the explanation as interpretation. When you claim loss, say what would support that claim, such as repeated sequence numbers across several frames. When you claim scanning behaviour, describe the address and port pattern you observed and name the frame range. Avoid stating intent, because a capture alone rarely proves who did something or why.

Encrypted traffic needs special care. A TLS handshake reveals which versions and cipher suites were offered, but it does not reveal the application data. Do not write findings about message content unless you actually decrypted the session with keys generated in the lab. Say plainly that payload contents were not available. This honesty is more valuable than a guess and it teaches the reader an important boundary of packet analysis.

## Pre-save validation checklist

Check that Scope names the evidence file, the private network, and the hosts in scope. Confirm Methodology lists the tool version, the capture source, and every display filter used. Verify that each finding cites frame numbers and that the interpretation is clearly separated from the observation. Check that severity entries have a rationale and that remediation covers configuration or evidence handling. Confirm Limitations names the capture window, clock dependence, and encryption, and that every reference ends with Accessed 2026-11-25.

A final read-through should ask whether a reader could load the capture and reproduce each finding using only the filters listed in Methodology. If the answer is no, add the missing filter or remove the finding. Check that frame numbers refer to the file you analysed and not to an earlier example, because reusing numbers from a different capture is a common copy error. Where you describe a conversation, name the two endpoints by their private addresses so the reader can follow it. Keep the tone measured: packet analysis reports are most convincing when they state exactly what the bytes show and stop there.

## References

- Wireshark User Guide — Wireshark Foundation, current. https://www.wireshark.org/docs/wsug_html_chunked/. Accessed 2026-11-25.
- Wireshark Display Filter Reference — Wireshark Foundation, current. https://www.wireshark.org/docs/dfref/. Accessed 2026-11-25.
- tshark man page — Wireshark Foundation, current. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- tcpdump man page — tcpdump.org, current. https://www.tcpdump.org/manpages/tcpdump.1.html. Accessed 2026-11-25.
- RFC 9293 Transmission Control Protocol — IETF, 2022. https://www.rfc-editor.org/rfc/rfc9293. Accessed 2026-11-25.
- RFC 1035 Domain Names Implementation and Specification — IETF, 1987. https://www.rfc-editor.org/rfc/rfc1035. Accessed 2026-11-25.
- PCAP Next Generation file format — Wireshark Foundation, current. https://pcapng.github.io/pcapng/. Accessed 2026-11-25.
- NIST SP 800-115 Technical Guide to Information Security Testing — NIST, 2008. https://csrc.nist.gov/pubs/sp/800/115/final. Accessed 2026-11-25.
