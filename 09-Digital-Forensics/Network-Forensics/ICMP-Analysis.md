---
title: ICMP Analysis
aliases:
  - Internet Control Message Protocol Analysis
  - ICMP Forensics
tags:
  - digital-forensics
  - network-forensics
  - protocol
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Forensics
difficulty: intermediate
---

# ICMP Analysis

> [!info]+ Key idea
>
> ICMP reports network conditions and supports diagnostic tools. Echo requests, unreachable messages, and time-exceeded messages reveal reachability and path behavior. ICMP payloads can also carry hidden data.

## Introduction

The Internet Control Message Protocol carries control and error messages for IP. Tools such as ping and traceroute use it. Investigators read ICMP to understand reachability, path changes, and tunneling.

This note explains ICMP message types and analysis. It connects to [[ARP-Analysis]] for local address discovery and [[DNS-Tunneling-Indicators]] for covert channels.

> [!warning]+ Dual-use rule
>
> ICMP has legitimate diagnostic uses. An unusual ICMP pattern is a lead, not proof of malicious intent. List alternatives before concluding.

## Fundamentals

### What ICMP does

ICMP reports errors and provides diagnostics. A router sends a time-exceeded message when a packet's time to live expires. A host sends a destination-unreachable message when it cannot deliver a packet. Echo messages test reachability.

### Message types

| Type | Meaning |
|---|---|
| 0 | Echo reply |
| 3 | Destination unreachable |
| 5 | Redirect |
| 8 | Echo request |
| 11 | Time exceeded |
| 12 | Parameter problem |

Each type has codes that give more detail. A destination-unreachable message may indicate an unreachable network, host, port, or fragmentation problem.

### Echo and traceroute

Ping sends an echo request and expects a reply. Traceroute sends packets with increasing time-to-live values and collects time-exceeded messages from routers. The pattern reveals the path.

### ICMPv6

IPv6 uses ICMPv6 for errors, neighbor discovery, and router advertisements. ICMPv6 is more central to IPv6 operation than ICMP is to IPv4. Use the right protocol family when analyzing.

## Technical Internals

### Message structure

An ICMP message has a type, a code, a checksum, and a body. Echo messages include an identifier and sequence number. Error messages include the IP header and the first bytes of the packet that caused the error.

The diagram below shows echo and time-exceeded flows.

```mermaid
flowchart TD
  A["Host sends echo request TTL=64"] --> B["Router or target receives"]
  B --> C{"TTL expired"}
  C -->|Yes| D["Router sends time exceeded"]
  C -->|No| E["Target sends echo reply"]
  E --> F["Host records round trip"]
```

The diagram explains traceroute. Each router along the path may send a time-exceeded message. The source address of that message identifies the router.

### Payload behavior

Echo messages may carry arbitrary data. Some implementations repeat a fixed pattern. Others include timestamps. Large or unusual payloads may indicate tunneling. An analyst reads payload bytes when present.

### Error message quoting

Error messages quote the triggering packet. This helps match an error to a flow. A destination-unreachable message with a quoted TCP header can be matched to a connection attempt. The quoted data may be truncated.

### Rate and timing

High rates of echo requests may indicate scanning or denial of service. Regular timing may indicate monitoring. Timestamp values in payloads may reveal clock properties. The analyst records rates and intervals.

### Tunneling potential

ICMP payloads can carry encoded data. Tunneling tools use echo request and reply payloads to move data. Indicators include large payloads, unusual byte patterns, and regular exchanges. See [[DNS-Tunneling-Indicators]] for the parallel concept.

## Forensic Analysis

### Observing ICMP evidence

Observations include types, codes, identifiers, sequence numbers, payload sizes, and rates. Tools decode type and code labels. The analyst verifies labels against documented values.

### Artifacts and conclusions

Artifacts include reachability results, path information, and error reports. Supported conclusions concern observed messages. Unsupported conclusions concern network state beyond the capture.

Supported: a host sent echo requests to an address and received replies. Unsupported: the network path was healthy throughout the period.

### Alternative explanations

A flood of echo requests may be a diagnostic tool or an attack. Large payloads may be a vendor feature or tunneling. Time-exceeded messages may be normal traceroute or a routing loop. Alternatives are listed.

### Reliability and limitations

ICMP evidence is limited by capture point and filtering. Some networks block ICMP. Absence of replies does not prove absence of the target. Payload may be truncated.

### Correlation

ICMP correlates with flows and firewall logs. A destination-unreachable message can be matched with a denied connection. A scan pattern can be matched with alert data. See [[Network-Anomaly-Detection]].

## Practical Implementation

This section uses a prepared capture. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to count ICMP types and payload sizes. Dependencies are TShark and Scapy.

### Command example

```bash
tshark -r prepared_lab_capture.pcap -Y "icmp" -T fields -e frame.time_epoch -e icmp.type -e icmp.code -e icmp.ident -e icmp.seq
```

The command prints ICMP fields. Exact values depend on the prepared capture.

### Python example

```python
from collections import Counter
from scapy.all import ICMP, PcapReader

types = Counter()
sizes = Counter()
with PcapReader("prepared_lab_capture.pcap") as reader:
    for pkt in reader:
        if ICMP in pkt:
            types[int(pkt[ICMP].type)] += 1
            sizes[len(bytes(pkt[ICMP].payload))] += 1
print("types", sorted(types.items()))
print("sizes", sorted(sizes.items())[:20])
```

The code counts messages by type and groups payload sizes. Large unusual sizes are leads. The code reads only.

### Error handling and integrity

ICMPv6 uses a different class in Scapy. Handle both families separately. Keep derived output separate. Hash output kept as evidence.

### Limitations

The parser does not decode quoted headers in detail. It does not detect tunneling patterns.

> [!note]+ Validation status
>
> Examples: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation

Automated analysis flags high rates, large payloads, and unusual type-code pairs. Flags are leads. Thresholds are recorded.

### Encrypted traffic

ICMP itself is not encrypted. It may carry encrypted data as payload. The report states that payload content is unknown when bytes are unreadable.

### Cloud environments

Cloud providers may block or rate-limit ICMP. Coverage depends on provider policy. Investigators document what is permitted.

### Anti-forensic considerations

Tunneling and scanning use ICMP. These behaviors are indicators. They need corroboration from other sources.

### Large-scale processing

Large ICMP datasets are indexed by time and type. Analysts query specific patterns. Sampling is documented.

### Research and emerging techniques

ICMPv6 behavior differs from ICMP. Validate methods per address family and check current specifications.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Validation and Documentation

### Defining the question

Good work starts with a clear question. For ICMP Analysis, the question might be whether an event occurred, when it occurred, or how it occurred. A vague question produces a vague answer. The investigator writes the question down and refines it as evidence arrives.

Questions change during an examination. A new artifact may suggest a better question. The investigator records the change and the reason. This record shows that the analysis followed the evidence rather than a fixed story.

### Selecting tools

Tools are chosen for the question, not for habit. A protocol analyzer suits content questions. A flow collector suits scope questions. A script suits repeatable counts. The investigator states why each tool was chosen and what it cannot do.

For ICMP analysis, tool selection also depends on format support. A tool that cannot read the capture version will fail. A tool that cannot decode the protocol will show raw bytes. Testing on a prepared sample avoids surprises during the examination.

### Tool validation

Every tool used on ICMP analysis must be validated before it supports a finding. Validation means testing the tool against data with known properties. A prepared capture with documented contents is ideal. The investigator checks that the tool reports the expected fields and counts. If the tool fails, the result is not used.

Validation also covers versions. A bug fix can change how a tool decodes a protocol. The report records the exact version. If another examiner uses a different version, any difference in output must be explained. Validation is repeated when a tool is upgraded.

### Recording the environment

Results depend on the analysis environment. The operating system, library versions, locale, and timezone settings can affect output. A timestamp printed without a timezone depends on the local setting. A text decoder may change characters based on locale.

The investigator records the environment once at the start of the examination. The record includes the operating system version, tool versions, and timezone. If the environment changes, a new record is made. This detail is small but it prevents confusion later.

### Chain of custody for derived evidence

Original evidence and derived evidence are handled differently. The original capture or record is preserved. A working copy carries the analysis. Derived items, such as exported text or extracted files, are new evidence. They need their own identifier, source, collector, time, method, and hash.

For ICMP Analysis, derived evidence may include a conversation list, a field export, or a report table. Each item records which working copy produced it and with which tool. This link lets a reviewer trace a finding back to the source. Without the link, the finding stands alone and is easy to challenge.

### Reproducible workflow

A reproducible workflow has stages. The first stage inventories and hashes the evidence. The second stage decodes and extracts structured data. The third stage applies analysis rules. The fourth stage writes findings. Each stage writes to a new location and never overwrites an earlier stage.

Automation helps at each stage. A script can compute hashes, list protocols, and record times. Automation must fail safely. If a hash mismatch occurs, the workflow stops. If a file is missing, the workflow reports the gap. A workflow that continues after an error can produce misleading results.

### Handling large volumes

Volume is a practical constraint. A large capture may take hours to process. The investigator estimates size and time before starting. Processing is done in stages so that partial results remain useful. A failure in a late stage does not destroy earlier work.

When volume is high, sampling may be needed. Sampling must be described. A random sample supports different statements than a targeted sample. The report names the method and its limits. A sampled result never supports a claim about everything that was not sampled.

### Maintaining objectivity

Objectivity is a discipline. The examiner updates a hypothesis when evidence changes. They look for evidence that contradicts their first idea. They record both supporting and contradicting observations. A report that contains only supporting evidence is a warning sign.

For ICMP analysis, objectivity is helped by written questions and recorded filters. When a filter changes, the reason is written. When a conclusion changes, the new evidence is named. This record shows how the thinking developed.

### Peer review

Peer review checks the work of the examiner. A reviewer verifies the hash, repeats a key filter, and compares findings with observations. The reviewer asks whether any conclusion outruns the evidence. They also ask whether alternative explanations were considered. Review findings and their resolution are recorded.

### Documentation standards

Documentation should be complete enough for a stranger to follow. It includes the evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash, verification status, storage location, and transfer history. It also includes every examination step.

Short notes taken during analysis are useful but must be kept with the case record. Loose notes that are lost break the chain of explanation. A disciplined investigator writes observations as they happen and later organizes them into the report.

### Testimony readiness

A finding may be explained in a formal setting. The examiner should be able to state what they did, why they did it, and what the result was. Clear notes make this possible. The examiner distinguishes what they saw from what they concluded. They avoid claims beyond the evidence.

Preparation includes reviewing the report, the hashes, and the tool versions. It also includes revisiting alternative explanations. A reviewer may ask why another explanation was rejected. The answer should refer to evidence, not preference.

### Revision and correction

Mistakes happen. A wrong filter, a bad timezone, or a miscopied value can enter a report. The correction is documented, not hidden. The report records what changed and why. The original record stays intact so the change can be reviewed.

For ICMP Analysis, a correction may change a time or a count. The evidence still supports the rest of the finding if the underlying data is sound. A transparent correction builds trust. A hidden correction destroys it.

### Archiving the case

At the end, evidence and records are archived together. The archive includes the original, the working copies, derived evidence, notes, scripts, and the final report. Each item has an identifier and a hash. Access to the archive is controlled and logged.

Retention follows policy and law. Some records must be kept for years. Others may be disposed of when the case ends. Disposal is recorded. Nothing is deleted without authorization.

### Common pitfalls and when to stop

Students repeat a few errors. They treat a tool label as a verified fact. They ignore timezone differences. They assume that missing data means no activity. They conflate a capture filter with a display filter. They report an address as a person. Each pitfall has a fix: verify labels, normalize times, state coverage, use the correct filter, and separate addresses from identities.

An examination ends when the questions are answered or the evidence is exhausted. Continuing after the evidence runs out leads to speculation. The report states which questions remain open and why. An open question with a clear reason is a valid outcome.

<!-- DEEP_PRACTICE_BLOCK -->

## Deep Practice Notes

### How to frame the examination

Every examination of ICMP analysis starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For ICMP Analysis, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For ICMP analysis, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For ICMP Analysis, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from ICMP analysis are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For ICMP analysis, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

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

During an examination of ICMP analysis, the evidence record changes often. New derived files appear. Tools produce output that may be kept. Times are corrected as more is learned. The investigator updates the record at each step rather than at the end. A record built from memory after the case is unreliable.

Each update names the item, the change, the reason, and the time. The original entry is never erased. A correction appears as a new line that refers to the old one. This practice keeps the history visible and lets a reviewer follow how the work developed.

### Reading tool labels critically

Analyzers assign labels to traffic. A label may come from a port number, a signature, or a heuristic. Each basis has a different strength. A port-based label is weak because any application can use any port. A signature-based label is stronger when the signature is specific. A heuristic label depends on its rules.

For ICMP Analysis, a label should be checked against raw fields before it supports a finding. The analyst reads the relevant bytes and compares them with the tool's description. If they disagree, the raw fields win. The disagreement is recorded because it may reveal a new protocol or a tool bug.

### Explaining uncertainty plainly

Uncertainty should be written in ordinary words. A clear sentence says what is known and what is not. For example, the capture shows a connection, but the capture point limits what can be said about other segments. Another example, the timestamp comes from the sensor clock, and drift was not independently verified.

Plain statements are better than scores that look precise. A reader can judge a plain statement. A reader cannot easily judge an invented percentage. The report uses words such as supports, suggests, and does not distinguish between, each tied to specific evidence.

### Closing the case

The examination closes when the questions are answered or the evidence is exhausted. The investigator writes which questions remain open. They list the evidence that was not examined and the reason. They confirm that originals are preserved and that derived output is hashed and stored.

A closing checklist asks whether hashes were verified, times were normalized, tools were recorded, alternatives were listed, and limits were stated. A yes to each question means the work is ready for review. The case record is then archived under access control.

## Summary

ICMP reports errors and supports diagnostics. Read types, codes, identifiers, and payload sizes. Treat unusual patterns as leads. Correlate with flows and logs and state capture limits.

## References

- [RFC 792, Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF. 1981. Accessed 2026-11-27.
- [RFC 4443, Internet Control Message Protocol for IPv6](https://www.rfc-editor.org/rfc/rfc4443) — IETF. 2006. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy Project. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
