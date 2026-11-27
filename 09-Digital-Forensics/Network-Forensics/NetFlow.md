---
title: NetFlow
aliases:
  - Cisco NetFlow
  - NetFlow v5 and v9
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

# NetFlow

> [!info]+ Key idea
>
> NetFlow is a Cisco flow export protocol. Version 5 uses fixed records, while version 9 uses templates. Investigators use NetFlow to see scope and endpoints, then use richer sources for content.

## Introduction

NetFlow is one of the most common flow export protocols. It was created by Cisco for traffic accounting and later adopted for security analysis. Version 5 is simple and widely deployed. Version 9 is flexible and forms the basis of the IETF IPFIX standard.

This note explains NetFlow versions, record structure, and forensic use. It connects to [[Flow-Records]] for general concepts, [[IPFIX]] for the standard successor, and [[Network-Anomaly-Detection]] for analysis methods.

> [!warning]+ Authorization rule
>
> NetFlow data describes real communications. Access and retain it only under documented authorization and policy.

## Fundamentals

### Definition and purpose

NetFlow exports summaries of flows from a device to a collector. The exporter watches traffic, maintains a cache, and sends records when flows expire. The collector stores the records for reporting or analysis.

The original purpose was billing and capacity planning. Security teams later found the same data useful for investigations. NetFlow answers where traffic went and how much moved. It does not answer what the traffic contained.

### Versions

| Version | Structure | Notes |
|---|---|---|
| v5 | Fixed 48-byte records | Seven key fields, widely supported |
| v7 | Fixed records | Cisco Catalyst variant, largely historical |
| v8 | Aggregate records | Less common |
| v9 | Template-based | Flexible fields, documented in RFC 3954 |

Version 5 is easy to parse but rigid. Version 9 can carry many field types. IPFIX builds on version 9 concepts.

### The seven key fields of v5

NetFlow version 5 identifies a flow with seven fields:

- Source IP address
- Destination IP address
- Source port
- Destination port
- Layer 3 protocol type
- Type of service
- Input interface

Packets that match all seven belong to one flow. Adding type of service and interface to the key means that the same conversation may appear as multiple flows. Investigators should know this before counting records.

### A simple example

A NetFlow record shows a source address, a destination address, port 443, a start time, a duration, and a byte count. The investigator learns that an internal host connected to an external service over TLS. They cannot read the content. They can check whether the destination is known and whether the volume is unusual.

## Technical Internals

### Export process

The exporter maintains a flow cache. Each new packet updates an existing entry or creates a new one. The exporter sends records when a flow expires. It also sends periodic updates for long flows. Records travel over UDP in most deployments.

The diagram below shows the flow from observation to storage.

```mermaid
flowchart TD
  A["Observe packet at interface"] --> B["Match or create cache entry"]
  B --> C["Update bytes and packets"]
  C --> D{"Expiry condition"}
  D -->|Idle timeout| E["Export record"]
  D -->|Active timeout| E
  D -->|TCP fin| E
  E --> F["Collector receives UDP datagram"]
  F --> G["Store record with collector time"]
```

Exports over UDP are not guaranteed. Records can be lost. The investigator should not treat a missing record as proof of no traffic. Collector counts and exporter statistics help estimate loss.

### Version 5 record structure

A version 5 record has fixed fields. It includes the source and destination addresses, ports, protocol, type of service, flags, byte and packet counts, start and end times, input and output interfaces, and routing information. Because the layout is fixed, a parser can read records without a template.

The header includes a version number, record count, sequence number, and export time. The sequence number helps the collector detect missing records. A gap in sequence numbers is a finding worth recording.

### Version 9 templates

Version 9 separates structure from data. The exporter sends a template record that defines field types and lengths. It then sends data records that follow the template. A template has an identifier that data records reference.

This design allows new fields without changing the protocol. It also means a collector must have seen the template before it can decode data. A capture of export traffic that starts mid-template may be unreadable. Investigators preserve the whole export stream when possible.

### Timers and sampling

Idle and active timers shape records. A short idle timer splits a conversation. A long idle timer merges separate connections. Some exporters sample packets to reduce load. Sampling reduces accuracy for counts. The sampling rate is part of the evidence context.

### Collector behavior

The collector receives datagrams, decodes records, and stores them. It may add an arrival timestamp. Aggregation may combine records. Each aggregation step reduces detail and must be recorded. A collector that drops records under load creates gaps.

## Forensic Analysis

### Observing NetFlow data

The investigator records the exporter version, template set, time range, and field list. They check sequence numbers for gaps. They note sampling and timer settings where available. These facts define what the data can support.

### Artifacts and conclusions

NetFlow artifacts include conversations, volume, duration, and destinations. Supported conclusions concern communication scope. Unsupported conclusions concern content.

Supported: an internal host sent a large volume to an external address during a window. Unsupported: the host sent a specific file. Content requires full capture or application logs.

### Alternative explanations

A spike may be a backup or an attack. A new destination may be a new service or a command and control server. A scan may be authorized testing. The investigator lists alternatives and seeks distinguishing evidence.

### Reliability and limitations

NetFlow coverage is limited to devices that export it. Traffic that bypasses those devices is invisible. UDP export can lose records. Sampling can undercount. Version differences change fields. The report states these limits.

### Correlation

NetFlow is most useful with other sources. Match destinations with DNS logs. Match times with full capture. Match source addresses with DHCP and authentication logs. See [[DNS-Analysis]], [[DHCP-Analysis]], and [[Network-Intrusion-Investigation]].

## Practical Implementation

This section uses prepared records and a Python parser. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to parse a simple version 5 style CSV export and list top talkers. Dependencies are Python 3 and a prepared file.

### Complete code

```python
import csv
from collections import defaultdict

PATH = "prepared_netflow_v5.csv"
bytes_by_src = defaultdict(int)

with open(PATH, newline="", encoding="utf-8") as fh:
    for row in csv.DictReader(fh):
        bytes_by_src[row["src"]] += int(row["bytes"])

for src in sorted(bytes_by_src, key=bytes_by_src.get, reverse=True)[:10]:
    print(src, bytes_by_src[src])
```

`csv.DictReader` reads named columns. `defaultdict` accumulates totals. The slice selects the ten largest sources. Exact values depend on the prepared file.

### Command-line alternative

```bash
tshark -r prepared_netflow_export.pcap -Y "cflow" -T fields -e cflow.srcaddr -e cflow.dstaddr -e cflow.bytes
```

The command reads a prepared capture of flow export packets. The `cflow` filter selects Cisco NetFlow packets. Field names depend on the dissector version. Check available fields with the tool's field list.

### Error handling and integrity

Column names vary by exporter. Verify them before processing. Keep derived output in a working directory. Hash any output kept as evidence.

### Limitations

The CSV example is not a binary NetFlow parser. Real exports need a dedicated parser. The dissector may not support every version. Neither example verifies sequence numbers.

> [!note]+ Validation status
>
> Examples: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation

Automated NetFlow analysis builds baselines per host and flags deviations. It records the baseline window and threshold. Flags are reviewed by an analyst before becoming findings.

### Encrypted traffic

NetFlow remains useful when payload is encrypted. It shows volume and endpoints. This makes it a key source in modern investigations. Content claims are not supported.

### Cloud environments

Cloud providers may export flow-like data with different field names. Investigators map fields to standard concepts. Coverage and retention depend on the provider.

### Anti-forensic considerations

An adversary may use many small flows to avoid thresholds. They may use long, low-rate connections. They may route traffic through systems outside the exporter. Analysis should consider rate and coverage.

### Large-scale processing

Large collections need databases and indexed queries. Filter by time and address before aggregation. Document any sampling. State results as sample results.

### Research and emerging techniques

NetFlow coexists with IPFIX. New field definitions appear in templates. Investigators validate each field with documentation and lab tests.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Validation and Documentation

### Defining the question

Good work starts with a clear question. For NetFlow, the question might be whether an event occurred, when it occurred, or how it occurred. A vague question produces a vague answer. The investigator writes the question down and refines it as evidence arrives.

Questions change during an examination. A new artifact may suggest a better question. The investigator records the change and the reason. This record shows that the analysis followed the evidence rather than a fixed story.

### Selecting tools

Tools are chosen for the question, not for habit. A protocol analyzer suits content questions. A flow collector suits scope questions. A script suits repeatable counts. The investigator states why each tool was chosen and what it cannot do.

For NetFlow, tool selection also depends on format support. A tool that cannot read the capture version will fail. A tool that cannot decode the protocol will show raw bytes. Testing on a prepared sample avoids surprises during the examination.

### Tool validation

Every tool used on NetFlow must be validated before it supports a finding. Validation means testing the tool against data with known properties. A prepared capture with documented contents is ideal. The investigator checks that the tool reports the expected fields and counts. If the tool fails, the result is not used.

Validation also covers versions. A bug fix can change how a tool decodes a protocol. The report records the exact version. If another examiner uses a different version, any difference in output must be explained. Validation is repeated when a tool is upgraded.

### Recording the environment

Results depend on the analysis environment. The operating system, library versions, locale, and timezone settings can affect output. A timestamp printed without a timezone depends on the local setting. A text decoder may change characters based on locale.

The investigator records the environment once at the start of the examination. The record includes the operating system version, tool versions, and timezone. If the environment changes, a new record is made. This detail is small but it prevents confusion later.

### Chain of custody for derived evidence

Original evidence and derived evidence are handled differently. The original capture or record is preserved. A working copy carries the analysis. Derived items, such as exported text or extracted files, are new evidence. They need their own identifier, source, collector, time, method, and hash.

For NetFlow, derived evidence may include a conversation list, a field export, or a report table. Each item records which working copy produced it and with which tool. This link lets a reviewer trace a finding back to the source. Without the link, the finding stands alone and is easy to challenge.

### Reproducible workflow

A reproducible workflow has stages. The first stage inventories and hashes the evidence. The second stage decodes and extracts structured data. The third stage applies analysis rules. The fourth stage writes findings. Each stage writes to a new location and never overwrites an earlier stage.

Automation helps at each stage. A script can compute hashes, list protocols, and record times. Automation must fail safely. If a hash mismatch occurs, the workflow stops. If a file is missing, the workflow reports the gap. A workflow that continues after an error can produce misleading results.

### Handling large volumes

Volume is a practical constraint. A large capture may take hours to process. The investigator estimates size and time before starting. Processing is done in stages so that partial results remain useful. A failure in a late stage does not destroy earlier work.

When volume is high, sampling may be needed. Sampling must be described. A random sample supports different statements than a targeted sample. The report names the method and its limits. A sampled result never supports a claim about everything that was not sampled.

### Maintaining objectivity

Objectivity is a discipline. The examiner updates a hypothesis when evidence changes. They look for evidence that contradicts their first idea. They record both supporting and contradicting observations. A report that contains only supporting evidence is a warning sign.

For NetFlow, objectivity is helped by written questions and recorded filters. When a filter changes, the reason is written. When a conclusion changes, the new evidence is named. This record shows how the thinking developed.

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

For NetFlow, a correction may change a time or a count. The evidence still supports the rest of the finding if the underlying data is sound. A transparent correction builds trust. A hidden correction destroys it.

### Archiving the case

At the end, evidence and records are archived together. The archive includes the original, the working copies, derived evidence, notes, scripts, and the final report. Each item has an identifier and a hash. Access to the archive is controlled and logged.

Retention follows policy and law. Some records must be kept for years. Others may be disposed of when the case ends. Disposal is recorded. Nothing is deleted without authorization.

### Common pitfalls and when to stop

Students repeat a few errors. They treat a tool label as a verified fact. They ignore timezone differences. They assume that missing data means no activity. They conflate a capture filter with a display filter. They report an address as a person. Each pitfall has a fix: verify labels, normalize times, state coverage, use the correct filter, and separate addresses from identities.

An examination ends when the questions are answered or the evidence is exhausted. Continuing after the evidence runs out leads to speculation. The report states which questions remain open and why. An open question with a clear reason is a valid outcome.

<!-- DEEP_PRACTICE_BLOCK -->

## Deep Practice Notes

### How to frame the examination

Every examination of NetFlow starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For NetFlow, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For NetFlow, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For NetFlow, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from NetFlow are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For NetFlow, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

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

NetFlow exports flow summaries from network devices. Version 5 uses fixed records and version 9 uses templates. It supports scope conclusions but not content claims. Record version, timers, sampling, and coverage with the evidence.

## References

- [RFC 3954, Cisco Systems NetFlow Services Export Version 9](https://www.rfc-editor.org/rfc/rfc3954) — IETF. 2004. Accessed 2026-11-27.
- [RFC 7011, IP Flow Information Export (IPFIX) Protocol](https://www.rfc-editor.org/rfc/rfc7011) — IETF. Accessed 2026-11-27.
- [RFC 5476, Architecture for IP Flow Information Export](https://www.rfc-editor.org/rfc/rfc5476) — IETF. Accessed 2026-11-27.
- [RFC 3917, Requirements for IP Flow Information Export](https://www.rfc-editor.org/rfc/rfc3917) — IETF. Accessed 2026-11-27.
- [Cisco NetFlow Documentation](https://www.cisco.com/c/en/us/products/ios-nx-os-software/netflow/index.html) — Cisco. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
