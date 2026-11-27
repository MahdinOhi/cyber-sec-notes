---
title: HTTPS and TLS Analysis
aliases:
  - TLS Forensics
  - HTTPS Analysis
tags:
  - digital-forensics
  - network-forensics
  - protocol
  - encryption
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Forensics
difficulty: advanced
---

# HTTPS and TLS Analysis

> [!info]+ Key idea
>
> TLS encrypts application data, but its handshake still exposes metadata. Analysts read versions, cipher suites, certificates, server names, and fingerprints. These fields support conclusions about endpoints and clients, not about content.

## Introduction

HTTPS is HTTP carried inside Transport Layer Security. TLS provides encryption and authentication. For an investigator, it hides the payload but leaves a visible handshake. That handshake carries useful metadata.

This note explains the TLS handshake and what remains observable. It connects to [[HTTP-Analysis]] for the hidden protocol, [[Encrypted-Traffic-Analysis]] for general limits, and [[C2-Traffic-Analysis]] for fingerprinting use.

> [!warning]+ Content limit
>
> Do not claim knowledge of encrypted content. State exactly which handshake fields were observed and which values were hidden.

## Fundamentals

### What TLS provides

TLS provides:

- Confidentiality through encryption.
- Integrity through message authentication.
- Authentication through certificates.
- Key exchange to create session keys.

A client and server negotiate a version and a cipher suite. They exchange keys. Then they send encrypted records.

### Handshake overview

The handshake begins with a ClientHello. The server replies with a ServerHello, a certificate, and other messages. The client verifies the certificate and sends key material. Both sides then start encrypted communication.

The diagram below shows a simplified TLS 1.2 handshake and the visible fields.

```mermaid
sequenceDiagram
  participant C as Client
  participant S as Server
  C->>S: ClientHello versions cipher suites SNI extension
  S->>C: ServerHello chosen suite
  S->>C: Certificate chain
  S->>C: ServerHelloDone
  C->>S: ClientKeyExchange
  C->>S: ChangeCipherSpec and Finished
  S->>C: ChangeCipherSpec and Finished
  C->>S: Encrypted HTTP request
  S->>C: Encrypted HTTP response
```

In TLS 1.3 the handshake is shorter and more of it is encrypted. Server name indication is still carried in the ClientHello in many deployments. Encrypted client hello can hide it.

### Observable fields

| Field | Source | Value |
|---|---|---|
| TLS version | ClientHello and ServerHello | Negotiated version |
| Cipher suites | ClientHello | Offered suites |
| Server name | ClientHello extension | Requested name |
| Certificate | Server messages | Subject and issuer names |
| ALPN | ClientHello extension | Application protocol list |
| Record sizes | Encrypted records | Length distribution |

### A simple example

A capture shows a ClientHello with a server name for a site. The server sends a certificate with a matching subject. The analyst reports that the client requested that name and received that certificate. They do not claim to know which page was read.

## Technical Internals

### Record layer

TLS carries data in records. Each record has a content type, a version, and a length. Handshake records carry handshake messages. Application data records carry encrypted content. The record layer makes TLS visible even when payload is hidden.

### ClientHello

The ClientHello lists supported versions, a random value, cipher suites, compression methods, and extensions. Extensions carry server name indication, supported groups, signature algorithms, and application layer protocol negotiation. The order and content of these fields create a client fingerprint.

### ServerHello and certificate

The ServerHello selects a version and cipher suite. The server sends a certificate chain. The certificate contains subject names, issuer names, validity dates, and a public key. The analyst reads these values. They do not prove that the server is the legitimate owner unless the chain is validated.

### TLS 1.3 changes

TLS 1.3 removes several plaintext handshake messages. The server certificate is encrypted. Cipher suite negotiation is simpler. Key exchange is integrated into the handshake. An analyst sees fewer fields. Server name indication may still appear in the ClientHello. See current specifications for exact behavior.

### Fingerprints

A client fingerprint such as JA3 is a hash of selected ClientHello fields. A server fingerprint such as JA3S is built from ServerHello fields. Analysts compare fingerprints with known values. A match is a lead, not proof of a specific program. Applications change their fingerprints when updated.

### Session resumption and tickets

A client may resume a session using a ticket. Resumption reduces the visible handshake. The analyst may see an abbreviated exchange. Missing a full handshake does not mean no TLS occurred.

### Encrypted client hello

Encrypted client hello aims to hide the server name. When deployed, the name is not visible in the ClientHello. The analyst must rely on certificates, addresses, and behavior. The report states that the name was unavailable.

## Forensic Analysis

### Observing TLS evidence

Observations include versions, suites, extensions, certificate fields, and record sizes. Tools may label a handshake as a specific TLS version. Verify with the recorded fields.

### Artifacts and conclusions

Artifacts include handshakes, certificates, and fingerprints. Supported conclusions concern endpoints and negotiated parameters. Unsupported conclusions concern content.

Supported: a ClientHello contained a given server name. Unsupported: the user viewed a specific page. The request is encrypted.

### Alternative explanations

A rare fingerprint may be a new application or a modified client. A certificate for a name may be legitimate or cloned. A short handshake may be resumption or a partial capture. Alternatives are listed.

### Reliability and limitations

TLS analysis is limited by encryption, version differences, resumption, and encrypted client hello. Certificate subjects are claims. The report states limits.

### Correlation

TLS metadata correlates with DNS and flow records. A server name can be matched with a DNS query. A connection time can be matched with a flow. A fingerprint can be compared with endpoint process evidence. See [[DNS-Analysis]] and [[C2-Traffic-Analysis]].

## Practical Implementation

This section uses a prepared capture. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to extract TLS handshake metadata. Dependencies are TShark and Scapy.

### Command example

```bash
tshark -r prepared_lab_capture.pcap -Y "tls.handshake.type == 1" -T fields -e frame.time_epoch -e tls.handshake.version -e tls.handshake.extensions_server_name
```

The command selects ClientHello messages and prints version and server name. Field names depend on the dissector version.

### Python extraction

```python
from scapy.all import TCP, Raw, PcapReader

hellos = []
with PcapReader("prepared_lab_capture.pcap") as reader:
    for pkt in reader:
        if TCP in pkt and Raw in pkt:
            data = bytes(pkt[Raw].load)
            if data and data[0] == 0x16 and len(data) > 5 and data[5] == 0x01:
                hellos.append((float(pkt.time), len(data)))
print("client_hello_records", len(hellos))
for row in hellos[:10]:
    print(row)
```

The code checks for a TLS handshake record with a ClientHello message. Byte 0x16 marks a handshake record. Byte 0x01 marks a ClientHello. The code reads only and prints counts and lengths. It does not parse extensions.

### Error handling and integrity

Encrypted records cannot be parsed beyond the record header. Malformed records may raise errors. Keep derived output separate. Hash any output kept as evidence.

### Limitations

The parser does not decode extensions or certificates. TLS 1.3 hides more fields. Use a full analyzer for case work.

> [!note]+ Validation status
>
> Examples: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation

Automated tools extract fingerprints and compare them with indicator lists. Results are leads. Rule sets and versions are recorded.

### Encrypted traffic limits

TLS hides content by design. Metadata remains useful. The analyst states what is hidden before drawing conclusions. See [[Encrypted-Traffic-Analysis]].

### Cloud environments

Cloud TLS terminations may split a connection. The client talks TLS to a load balancer, and the backend uses another connection. Capture location decides what is visible.

### Anti-forensic considerations

Attackers use TLS to hide command and control. They may mimic common fingerprints. They may use encrypted client hello. Fingerprint matches need corroboration.

### Large-scale processing

Large captures are indexed by certificate and server name. Analysts query specific indicators. Sampling is documented.

### Research and emerging techniques

TLS specifications and extensions change. Check current documents for field behavior. Validate parsers on synthetic captures.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Forensic Practice and Reporting

### Defining scope and authorization

Before any work on TLS analysis, the investigator defines the scope. The scope states which systems, networks, and time ranges are in question. It states who authorized the work. It also states what is out of scope. A clear scope protects the investigation and the people affected by it. Work that goes beyond scope can taint the evidence and weaken the case.

For HTTPS and TLS Analysis, scope affects which records are collected and how they are read. The investigator writes the scope before opening any evidence. If new evidence appears during the examination, the scope is updated in writing. The update records who approved it and when. Scope is a living document, not a form completed once and forgotten. A narrow scope may need to widen when an incident spreads. A wide scope may need to narrow when privacy concerns appear. Both changes are recorded.

### Preserving the original

The original evidence stays intact. The investigator computes a hash on it and stores the result. A working copy is made from the original. All analysis happens on that copy. Extracted files, exported text, and generated reports are derived evidence. Each gets its own identifier and hash.

This rule is easy to state and easy to break. Graphical tools may write settings into a file. Scripts may write output into the evidence directory. The investigator prevents this by using read-only mounts and separate output paths. Every tool that touches evidence is recorded with its version. A matching hash supports integrity. It does not prove authenticity or correct collection.

### Evidence handling in practice

Handling evidence is a sequence of small decisions. Each decision should leave a record. When a file is copied, the copy gets a new name and a new hash entry. When a tool opens a file, the tool name and time are noted. When a result is saved, the source file is listed. These habits build a trail that a reviewer can follow.

For HTTPS and TLS Analysis, handling also includes protecting the context. A capture file without its collection notes is only a stream of bytes. The notes explain where it came from and what it covers. Keep the notes with the file. If the notes are separate, record the link between them.

### Observation, interpretation, assumption

A finding has three parts. Observation is what the tool showed. Interpretation is what the observation means. Assumption is what must be true for the interpretation to hold. The report keeps these parts separate.

Consider HTTPS and TLS Analysis. An observation might be a field value, a count, or a timestamp. The interpretation explains the event that produced it. The assumption may concern clock accuracy, capture coverage, or device configuration. If the assumption fails, the interpretation changes. Stating the assumption lets the reader judge the finding for themselves. A finding that blends all three parts is hard to defend.

### Alternative explanations

A single observation rarely proves one explanation. The investigator asks what else could produce the same evidence. For TLS analysis, common alternatives include misconfiguration, normal background activity, and collection error. Each alternative is listed with the evidence that would support or reject it. This habit reduces confirmation bias.

Listing alternatives is not a sign of weakness. It shows that the examiner considered the evidence fairly. A conclusion that survives several alternatives is stronger than one that ignores them. The report states which alternatives were ruled out and which remain open.

### Time normalization in practice

Time work is a source of frequent error. Every timestamp is converted to Coordinated Universal Time before comparison. The original value and the converted value are both kept. The conversion records the timezone offset used. Clock drift between sensors is estimated from shared events and recorded as a range.

For TLS analysis, a wrong time conversion can reorder events and change the story. The investigator checks timezone markers on each source. A source without a marker is treated as uncertain. The report states that uncertainty rather than guessing.

### Working with incomplete evidence

Evidence is rarely complete. Packets are dropped, logs roll over, and captures end early. The investigator describes what is missing before drawing conclusions. An absence in the available evidence is not proof of absence in the network.

When TLS analysis has gaps, the report states the gap and its effect. If a window is missing, the report says which conclusions cannot be made. If a field is truncated, the report says which content could not be read. A clear gap protects the finding from challenge.

### Uncertainty and confidence

Uncertainty is a normal part of forensic work. It comes from missing packets, clock drift, incomplete logs, and encryption. The investigator states uncertainty directly. Vague words such as probably should be replaced with a clear statement of what is known and what is not. Confidence is expressed in words, not in invented percentages.

A useful phrase is "the evidence supports" followed by the exact claim. Another is "the evidence does not distinguish between." These phrases are precise. They tell the reader the strength of the finding without exaggeration.

### Reporting to a decision maker

The report leads with the findings and their limits. It then explains the evidence and the method. Technical detail belongs in an appendix. A decision maker needs to know what happened, how strongly the evidence supports it, and what remains unknown. The report never hides a gap. A clearly stated gap is more useful than an unsupported certainty.

Write short sentences and define each abbreviation at first use. Use the same term for the same object throughout the report. A reader should not have to guess whether two labels mean the same thing. Consistency is part of clarity.

### Reproducibility

Another examiner should be able to repeat the work. The report records tool names, versions, commands, filters, and settings. For code, the exact script belongs in an appendix. For graphical work, the steps and settings are described. Reproducibility turns a personal result into a defensible finding.

### Ethics and duty

An investigator has a duty to be accurate and fair. This duty continues when the evidence points somewhere unexpected. The examiner does not reshape findings to please a client or an employer. They report what the evidence supports and stop where it ends. Privacy also matters. Reports include only what is relevant to the authorized question.

### Final checks before reporting

Before a report is issued, the examiner runs a short checklist. Are all hashes verified? Are all timezone conversions recorded? Are observations separated from interpretations? Are alternatives listed? Are tool versions present? Are gaps stated? A yes to each question means the report is ready. A no means the report needs work.

<!-- DEEP_PRACTICE_BLOCK -->

## Deep Practice Notes

### How to frame the examination

Every examination of TLS analysis starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For HTTPS and TLS Analysis, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For TLS analysis, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For HTTPS and TLS Analysis, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from TLS analysis are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For TLS analysis, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

### Cloud and virtual environments

Cloud and virtual networks change where evidence lives. A virtual tap may record only part of a flow. A provider may keep logs for a short period. Addresses may be assigned dynamically. The investigator documents the provider, region, and retention.

Field names in provider records may differ from standard names. The analyst maps each field before analysis. The mapping is recorded so that another examiner can repeat the work.

### Anti-forensic behavior

Anti-forensic behavior aims to reduce or confuse evidence. It includes encryption, fragmentation, noise, spoofing, and rapid address changes. These behaviors create indicators. They also create gaps.

The analyst records anti-forensic indicators as questions. An unusual pattern may be an attack or a configuration choice. Corroboration from independent sources is needed before intent can be discussed.

### Large-scale work

Large networks produce more data than one analyst can read. Teams use indexes, filters, and parallel processing. They retrieve only the windows and endpoints relevant to the question. Sampling reduces volume but limits conclusions.

Every sampling decision is recorded. A result from a sample is reported as a result about the sample. It cannot support a claim about traffic that was not sampled.

### Structuring the final report

A clear report has four parts. The first part states the question and scope. The second lists the evidence and the method. The third presents findings with their support. The fourth states limits, alternatives, and open questions. Technical detail goes in an appendix.

Each finding separates observation, interpretation, and assumption. Each finding names the evidence that supports it. No finding claims more than the evidence allows. This structure makes the report useful to both technical and non-technical readers.

### Review and self-check

Before delivery, the examiner reviews the work. They verify hashes, check timezone conversions, and confirm that every tool version is recorded. They look for findings that outrun the evidence. They check that alternatives and gaps are present.

A useful final question is whether a skeptical reader could repeat the work. If the answer is no, the report needs more detail. Reproducibility is the difference between an opinion and a forensic finding.

### Continued development

Methods change as protocols and tools change. The examiner tests new tools on synthetic data before case work. They read current standards and vendor documentation. They keep a record of what was learned from each case.

Skill improves through deliberate practice. Reviewing a past case with fresh eyes often reveals a better method. The disciplined examiner treats their own workflow as a subject of improvement.

<!-- FINAL_PRACTICE_BLOCK -->

## Final Examination Notes

### Keeping the evidence record current

During an examination of TLS analysis, the evidence record changes often. New derived files appear. Tools produce output that may be kept. Times are corrected as more is learned. The investigator updates the record at each step rather than at the end. A record built from memory after the case is unreliable.

Each update names the item, the change, the reason, and the time. The original entry is never erased. A correction appears as a new line that refers to the old one. This practice keeps the history visible and lets a reviewer follow how the work developed.

### Reading tool labels critically

Analyzers assign labels to traffic. A label may come from a port number, a signature, or a heuristic. Each basis has a different strength. A port-based label is weak because any application can use any port. A signature-based label is stronger when the signature is specific. A heuristic label depends on its rules.

For HTTPS and TLS Analysis, a label should be checked against raw fields before it supports a finding. The analyst reads the relevant bytes and compares them with the tool's description. If they disagree, the raw fields win. The disagreement is recorded because it may reveal a new protocol or a tool bug.

### Explaining uncertainty plainly

Uncertainty should be written in ordinary words. A clear sentence says what is known and what is not. For example, the capture shows a connection, but the capture point limits what can be said about other segments. Another example, the timestamp comes from the sensor clock, and drift was not independently verified.

Plain statements are better than scores that look precise. A reader can judge a plain statement. A reader cannot easily judge an invented percentage. The report uses words such as supports, suggests, and does not distinguish between, each tied to specific evidence.

### Closing the case

The examination closes when the questions are answered or the evidence is exhausted. The investigator writes which questions remain open. They list the evidence that was not examined and the reason. They confirm that originals are preserved and that derived output is hashed and stored.

A closing checklist asks whether hashes were verified, times were normalized, tools were recorded, alternatives were listed, and limits were stated. A yes to each question means the work is ready for review. The case record is then archived under access control.

## Summary

TLS hides content but exposes handshake metadata. Read versions, suites, names, certificates, and fingerprints carefully. Verify labels and state encryption limits. Correlate with DNS and flow evidence for stronger findings.

## References

- [RFC 8446, The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF. 2018. Accessed 2026-11-27.
- [RFC 5246, The Transport Layer Security (TLS) Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF. 2008. Accessed 2026-11-27.
- [RFC 6066, Extension Definitions for TLS](https://www.rfc-editor.org/rfc/rfc6066) — IETF. 2011. Accessed 2026-11-27.
- [RFC 7301, Application-Layer Protocol Negotiation](https://www.rfc-editor.org/rfc/rfc7301) — IETF. 2014. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [JA3 fingerprinting project](https://github.com/salesforce/ja3) — Salesforce. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy Project. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
