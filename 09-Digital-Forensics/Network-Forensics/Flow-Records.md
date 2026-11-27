---
title: Flow Records
aliases:
  - Network Flow Records
  - Flow Data
tags:
  - digital-forensics
  - network-forensics
  - flow
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Forensics
difficulty: intermediate
---

# Flow Records

> [!info]+ Key idea
>
> A flow record summarizes a conversation between endpoints. It records addresses, ports, times, and counts, but not payload. Flow records give long-term visibility at low cost and guide deeper capture analysis.

## Introduction

A flow record is a compact summary of network traffic. Instead of storing every packet, a device stores one record for a conversation. The record says who talked, when, how long, and how much data moved. This makes flows cheap to store and fast to search.

This note explains what a flow record contains and how it is created. It connects to [[NetFlow]] and [[IPFIX]] for specific export protocols, and to [[Full-Packet-Capture]] for the complementary evidence source.

> [!warning]+ Scope rule
>
> Flow records still describe real users and systems. Collect and analyze them only within documented authorization. Retain them according to policy.

## Fundamentals

### Definition

A flow is a set of packets that share a set of key attributes. The most common key has five fields: source address, source port, destination address, destination port, and protocol. Packets with the same five fields belong to the same flow. A flow record adds counts and times.

The record does not contain payload. It cannot show a file, a message, or a query name. It can show that a conversation happened and how large it was.

### Common fields

| Field | Meaning |
|---|---|
| Source address | Address that sent the first packet |
| Destination address | Address that received it |
| Source port | Transport port at the sender |
| Destination port | Transport port at the receiver |
| Protocol | Transport protocol number |
| Start time | Time of the first packet |
| End time | Time of the last packet |
| Packet count | Number of packets in the flow |
| Byte count | Number of bytes in the flow |
| TCP flags | Logical OR of flags seen |

Some exporters add interface numbers, type of service, autonomous system numbers, and next-hop addresses. These extra fields help explain routing.

### Why flows matter

Flows scale. A network that produces terabytes of packet data per day can produce a few gigabytes of flow data. Organizations keep flows for months. This makes flows the first source an investigator checks for scope.

Flows also reveal patterns. A host that contacts hundreds of destinations may be scanning. A host that sends a steady stream to one address may be exfiltrating data. A host that speaks an unusual protocol may be compromised. See [[Network-Anomaly-Detection]].

### A simple example

A flow record shows that an internal host sent 300 megabytes to an external address over ten minutes. The record does not say what was sent. The investigator uses the destination and time to search full capture. If capture no longer exists, the report states that only volume is known.

## Technical Internals

### Flow creation

A flow exporter watches traffic at an observation point. For each packet, it computes a key. If a matching flow exists in its cache, it updates byte and packet counts. If not, it creates a new entry. The cache entry expires when the flow is idle or when timers fire.

The diagram below shows the flow creation and export process.

```mermaid
flowchart TD
  A["Packet arrives at observation point"] --> B["Compute key fields"]
  B --> C{"Matching active flow"}
  C -->|Yes| D["Update counts and end time"]
  C -->|No| E["Create new flow entry"]
  D --> F{"Idle timeout or fin"}
  E --> F
  F -->|Yes| G["Export flow record"]
  F -->|No| D
  G --> H["Collector stores record"]
```

The timeout matters. A long conversation may be split into several records. An investigator who counts records instead of conversations may overstate activity. The exporter configuration is part of the evidence context.

### Key fields and direction

The key defines what a flow is. Changing the key changes the records. Some exporters include interface or type of service in the key. Others do not. Two packets with the same five fields but different interfaces may be one flow or two, depending on configuration.

Direction also matters. A flow from A to B and a flow from B to A are separate records. An analyst must combine them to see a conversation. Tools that use a bidirectional key do this automatically but must be documented.

### Flow expiration

Exporters expire flows for several reasons. An idle timer removes flows with no packets for a period. An active timer removes long flows even when traffic continues. A fin flag may end a TCP flow immediately. Cache pressure can force early export.

Each rule changes the resulting records. The investigator asks for exporter configuration when interpreting durations and counts.

### Collection and storage

A collector receives records over a network protocol. It stores them in a database or flat files. The collector may aggregate records to reduce size. Aggregation loses detail and must be recorded.

Collector time may differ from exporter time. The exporter usually timestamps its records. The collector adds an arrival time. The two times differ by network delay. Use exporter time for the event and record collector time separately.

### Evidence metadata

A flow record set should be recorded with an identifier, source exporter, collector, time range, export protocol and version, tool name and version, hash, verification status, storage location, and transfer history. A hash supports integrity for exported files. Database records need a different integrity approach, such as controlled access and audit logs.

## Forensic Analysis

### Observing flow data

Analysis starts by describing the data set. The investigator records the time range, the number of records, the exporters involved, and the fields present. Missing fields are noted. A record set without start and end times limits timeline work.

### Artifacts and conclusions

Flow artifacts include conversations, volume, duration, and destination sets. They support statements about communication scope. They do not support statements about content.

Supported: an internal address sent 300 megabytes to an external address in a ten-minute window. Unsupported: the transfer contained a specific document. The second claim needs full capture or application logs.

### Alternative explanations

A large transfer may be a backup, a video call, or data theft. A scanning pattern may be a vulnerability scanner run by the security team. An unusual port may be a new application. The investigator lists alternatives and seeks distinguishing evidence.

### Reliability and limitations

Flow reliability depends on exporter coverage. A flow exporter on one router sees traffic crossing that router only. Local traffic may be invisible. Sampling may reduce records. Cache overflow may cause misses. The report states coverage.

### Correlation

Flows guide the search for other evidence. A suspicious destination in flows can be matched with DNS logs. A time window can be matched with full capture. A source address can be matched with DHCP records. See [[DHCP-Analysis]], [[DNS-Analysis]], and [[Network-Timeline-Analysis]].

## Practical Implementation

This section uses a prepared flow file in text form. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to summarize flow records by destination and count bytes. Dependencies are Python 3 and a prepared comma-separated file. No third-party library is needed.

### Complete code

```python
import csv
from collections import defaultdict

PATH = "prepared_flow_records.csv"
totals = defaultdict(int)

with open(PATH, newline="", encoding="utf-8") as fh:
    for row in csv.DictReader(fh):
        totals[row["dst"]] += int(row["bytes"])

for dst in sorted(totals, key=totals.get, reverse=True):
    print(dst, totals[dst])
```

`csv.DictReader` reads each row as a dictionary. `defaultdict` accumulates byte totals by destination. The output lists destinations from highest to lowest volume. Exact values depend on the prepared file.

### Command-line alternative

```bash
awk -F, 'NR>1 {sum[$5]+=$9} END {for (d in sum) print sum[d], d}' prepared_flow_records.csv | sort -nr
```

The command assumes the fifth field is the destination and the ninth is bytes. Check the file layout before using it. It reads only and prints to standard output.

### Error handling and integrity

Bad rows and missing fields cause errors. Validate the column names before processing. Keep derived output in a working directory. Hash the output if it becomes part of the record.

### Limitations

The scripts assume a simple format. Real flow exports are binary and need a parser. Aggregated records may already combine conversations. Neither script validates time ranges.

> [!note]+ Validation status
>
> Examples: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation

Automated flow analysis builds daily summaries and flags changes. It compares each host against a baseline. It records the baseline method and the threshold. Automated flags are leads, not findings.

### Encrypted traffic

Flows work well with encryption because they do not need payload. Volume and timing remain visible. The rise of encryption has increased the value of flow records. The investigator still states that content is unknown.

### Cloud environments

Cloud providers produce flow-like records for virtual networks. Field names and retention vary. Investigators map provider fields to standard concepts before analysis. Coverage may be limited to certain regions or interfaces.

### Anti-forensic considerations

An adversary may split traffic into many small flows to avoid thresholds. They may use encryption to hide content. They may send traffic at low rates over long periods. Flow analysis should consider rate and duration, not just totals.

### Large-scale processing

Large collections require a database and indexed queries. Analysts filter by time and address before aggregation. Sampling is documented. Results from samples are stated as sample results.

### Research and emerging techniques

Flow standards continue to evolve. Investigators check current specifications for field definitions. New exporters may add fields for applications or users. Validate each new field in a lab.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Forensic Practice and Reporting

### Defining scope and authorization

Before any work on flow records, the investigator defines the scope. The scope states which systems, networks, and time ranges are in question. It states who authorized the work. It also states what is out of scope. A clear scope protects the investigation and the people affected by it. Work that goes beyond scope can taint the evidence and weaken the case.

For Flow Records, scope affects which records are collected and how they are read. The investigator writes the scope before opening any evidence. If new evidence appears during the examination, the scope is updated in writing. The update records who approved it and when. Scope is a living document, not a form completed once and forgotten. A narrow scope may need to widen when an incident spreads. A wide scope may need to narrow when privacy concerns appear. Both changes are recorded.

### Preserving the original

The original evidence stays intact. The investigator computes a hash on it and stores the result. A working copy is made from the original. All analysis happens on that copy. Extracted files, exported text, and generated reports are derived evidence. Each gets its own identifier and hash.

This rule is easy to state and easy to break. Graphical tools may write settings into a file. Scripts may write output into the evidence directory. The investigator prevents this by using read-only mounts and separate output paths. Every tool that touches evidence is recorded with its version. A matching hash supports integrity. It does not prove authenticity or correct collection.

### Evidence handling in practice

Handling evidence is a sequence of small decisions. Each decision should leave a record. When a file is copied, the copy gets a new name and a new hash entry. When a tool opens a file, the tool name and time are noted. When a result is saved, the source file is listed. These habits build a trail that a reviewer can follow.

For Flow Records, handling also includes protecting the context. A capture file without its collection notes is only a stream of bytes. The notes explain where it came from and what it covers. Keep the notes with the file. If the notes are separate, record the link between them.

### Observation, interpretation, assumption

A finding has three parts. Observation is what the tool showed. Interpretation is what the observation means. Assumption is what must be true for the interpretation to hold. The report keeps these parts separate.

Consider Flow Records. An observation might be a field value, a count, or a timestamp. The interpretation explains the event that produced it. The assumption may concern clock accuracy, capture coverage, or device configuration. If the assumption fails, the interpretation changes. Stating the assumption lets the reader judge the finding for themselves. A finding that blends all three parts is hard to defend.

### Alternative explanations

A single observation rarely proves one explanation. The investigator asks what else could produce the same evidence. For flow records, common alternatives include misconfiguration, normal background activity, and collection error. Each alternative is listed with the evidence that would support or reject it. This habit reduces confirmation bias.

Listing alternatives is not a sign of weakness. It shows that the examiner considered the evidence fairly. A conclusion that survives several alternatives is stronger than one that ignores them. The report states which alternatives were ruled out and which remain open.

### Time normalization in practice

Time work is a source of frequent error. Every timestamp is converted to Coordinated Universal Time before comparison. The original value and the converted value are both kept. The conversion records the timezone offset used. Clock drift between sensors is estimated from shared events and recorded as a range.

For flow records, a wrong time conversion can reorder events and change the story. The investigator checks timezone markers on each source. A source without a marker is treated as uncertain. The report states that uncertainty rather than guessing.

### Working with incomplete evidence

Evidence is rarely complete. Packets are dropped, logs roll over, and captures end early. The investigator describes what is missing before drawing conclusions. An absence in the available evidence is not proof of absence in the network.

When flow records has gaps, the report states the gap and its effect. If a window is missing, the report says which conclusions cannot be made. If a field is truncated, the report says which content could not be read. A clear gap protects the finding from challenge.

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

Every examination of flow records starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For Flow Records, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For flow records, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For Flow Records, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from flow records are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For flow records, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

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

## Summary

Flow records summarize conversations with addresses, ports, times, and counts. They give long-term scope at low cost but no content. Use them to find windows and endpoints, then turn to full capture or logs for detail. State exporter coverage and sampling limits.

## References

- [RFC 7011, IP Flow Information Export (IPFIX) Protocol](https://www.rfc-editor.org/rfc/rfc7011) — IETF. Accessed 2026-11-27.
- [RFC 7012, Information Model for IP Flow Information Export](https://www.rfc-editor.org/rfc/rfc7012) — IETF. Accessed 2026-11-27.
- [RFC 3954, Cisco Systems NetFlow Services Export Version 9](https://www.rfc-editor.org/rfc/rfc3954) — IETF. 2004. Accessed 2026-11-27.
- [RFC 5476, Architecture for IP Flow Information Export](https://www.rfc-editor.org/rfc/rfc5476) — IETF. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [SWGDE Best Practices](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
