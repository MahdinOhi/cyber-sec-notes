---
title: PCAP and PCAPNG
aliases:
  - Capture File Formats
  - PCAP File Format
tags:
  - digital-forensics
  - network-forensics
  - file-format
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Forensics
difficulty: advanced
---

# PCAP and PCAPNG

> [!info]+ Key idea
>
> PCAP and PCAPNG are the main capture file formats. PCAP uses a simple global header and packet records. PCAPNG uses blocks that can carry multiple interfaces, comments, and statistics. Format details affect timestamp accuracy and metadata.

## Introduction

Capture files store packets in a standard format so that any tool can read them. The older format is PCAP, created for libpcap. The newer format is PCAPNG, designed to fix PCAP limits. An investigator must understand both to verify evidence and interpret timestamps.

This note describes both formats, their headers, and their metadata. It connects to [[Packet-Capture]] for how files are created and [[Packet-Analysis]] for how they are read.

> [!warning]+ Integrity rule
>
> Preserve the original file and hash it. Convert formats only on a working copy. Record the tool and version used for any conversion.

## Fundamentals

### PCAP

PCAP is a simple container. It has a global header followed by packet records. The global header records a magic number, version, timezone correction, accuracy, snapshot length, and link-layer type. Each packet record has a timestamp, captured length, and original length.

The format is compact and widely supported. It has limits. It stores one time resolution for the whole file. It has no standard place for comments or multiple interfaces.

### PCAPNG

PCAPNG is a block-based format. Each block has a type, length, body, and trailing length. Blocks can describe sections, interfaces, packets, name resolution, and statistics. The format supports multiple interfaces and multiple time resolutions.

The diagram below shows the block structure concept.

```mermaid
flowchart TD
  A["Section Header Block"] --> B["Interface Description Block"]
  B --> C["Enhanced Packet Block"]
  B --> D["Interface Statistics Block"]
  A --> E["Name Resolution Block"]
  C --> F["Packet data and timestamp"]
```

The section header defines the file. The interface block defines an observation interface and its timestamp resolution. The enhanced packet block carries one packet and references an interface. The name resolution block may store address-to-name mappings.

### Why the format matters

Format details affect conclusions. Timestamp resolution determines how precisely events can be ordered. Link-layer type determines how frames are decoded. Interface definitions determine which timestamp units apply. An investigator who ignores these details can misread times or fields.

## Technical Internals

### PCAP global header

The global header begins with a magic number. Common values indicate byte order and timestamp resolution. Microsecond formats use one family of values. Nanosecond formats use another. The header also records a version, normally 2.4, a timezone correction, a timestamp accuracy field, the snapshot length, and the link-layer type.

The timezone correction field is often zero. A zero value does not mean the file is in Coordinated Universal Time. It means the field was not used. The investigator relies on collection records for timezone.

### PCAP packet record

Each record contains seconds, fractional seconds, captured length, and original length, followed by frame bytes. The fractional part is usually microseconds. In nanosecond files it is nanoseconds. The length fields let the analyst detect truncation.

The seconds value is normally an offset from the Unix epoch. An offset is a count of seconds since 1970-01-01 00:00:00 Coordinated Universal Time. The file does not carry a timezone label. Interpretation depends on documentation.

### Link-layer type

The link-layer type tells the tool how to decode the frame. Ethernet is common. Other values include raw IP, loopback, wireless, and virtual interfaces. A wrong link type produces nonsense decoding. The investigator verifies the value before analysis.

### PCAPNG blocks

Common PCAPNG block types include:

- Section Header Block, which starts a section and sets byte order.
- Interface Description Block, which defines an interface and timestamp units.
- Enhanced Packet Block, which carries a packet with an interface identifier and timestamp.
- Simple Packet Block, which carries a packet without full timestamp detail.
- Name Resolution Block, which maps addresses to names.
- Interface Statistics Block, which records counters for an interface.

Enhanced packet blocks carry a high and low timestamp part. The interface definition gives the units. A file can contain interfaces with different resolutions.

### Byte order and options

Both formats support byte order differences. PCAP uses the magic number to signal order. PCAPNG stores byte order in the section header. Options in PCAPNG can carry comments, hardware descriptions, and filter information. Options must be read with care because they are informational, not guaranteed.

### Timestamp precision

PCAP usually stores microsecond resolution. Some variants store nanoseconds. PCAPNG can declare resolution per interface. Higher resolution does not mean higher accuracy. The sensor clock may still drift. The investigator records precision and accuracy separately.

## Forensic Analysis

### Observing file structure

The investigator verifies the file format before analysis. They read the header, check the link type, and confirm the time range. They check whether multiple interfaces exist. They record the snapshot length and note truncation.

### Artifacts and metadata

The file itself is evidence. Its header and blocks are artifacts of collection. Metadata may include interface names, comments, and statistics. Derived metadata, such as a conversation list, is new evidence.

### Supported and unsupported conclusions

A capture supports statements about packets it contains. It supports statements about its own recorded metadata. It does not support claims about clock accuracy beyond documentation.

Supported: the file declares Ethernet link type and microsecond resolution. Unsupported: the timestamps are correct to the microsecond. Accuracy depends on the sensor clock.

### Alternative explanations

A strange timestamp may come from a wrong timezone, a misconfigured sensor, or a conversion tool. A decoding failure may come from a wrong link type or a malformed frame. The investigator lists causes and checks each.

### Reliability and limitations

PCAP has limited metadata and one resolution. PCAPNG is richer but more complex. Both formats depend on the sensor. Neither proves that all traffic was recorded. See [[Network-Forensic-Limitations]].

### Correlation

Capture file metadata supports correlation. Interface names can be matched with sensor records. Time ranges can be matched with log windows. Name resolution blocks can be compared with DNS logs. See [[Network-Timeline-Analysis]].

## Practical Implementation

This section uses prepared files. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to read capture file headers and verify basic properties. Dependencies are Scapy and Python 3.

### Complete code

```python
from scapy.all import PcapReader, get_if_list

path = "prepared_lab_capture.pcap"
count = 0
first = None
last = None
with PcapReader(path) as reader:
    for pkt in reader:
        count += 1
        t = float(pkt.time)
        if first is None or t < first:
            first = t
        if last is None or t > last:
            last = t
print("packets", count)
print("first_epoch", first)
print("last_epoch", last)
```

`PcapReader` reads both formats when supported. `pkt.time` gives the packet timestamp as an epoch value. The code reports counts and the time range. Exact values depend on the prepared file.

### Command-line check

```bash
capinfos prepared_lab_capture.pcap
```

`capinfos` is part of the Wireshark suite. It prints file type, packet count, time range, link type, and hash values. It reads only. Use it to verify a capture before analysis.

### Error handling and integrity

Some tools convert PCAPNG to PCAP on read. That conversion may drop metadata. Never convert the original. Work on a copy and record the conversion tool and version.

### Limitations

Scapy may not expose every PCAPNG option. `capinfos` output depends on the Wireshark version. Neither tool validates the sensor clock.

> [!note]+ Validation status
>
> Examples: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation

Automated intake reads file headers, computes hashes, and records metadata in an inventory. It flags mismatches between declared and observed properties. It never modifies the input.

### Encrypted traffic

File formats store bytes regardless of encryption. Encrypted payloads appear as data. Metadata remains readable. The investigator states what the file can and cannot show.

### Cloud environments

Cloud captures may be delivered as PCAPNG with provider-specific options. Investigators document those options. Time ranges may be short. Provider clocks must be checked.

### Anti-forensic considerations

A file can be edited. An investigator checks hashes and header consistency. Unexpected gaps in timestamps may indicate editing or capture loss. Both possibilities are recorded.

### Large-scale processing

Large files are indexed by time. Analysts read only the needed range. Indexes are derived data and are labeled. Original files remain sealed.

### Research and emerging techniques

Capture formats continue to evolve. Check current tool documentation for support. Validate new format features on synthetic files before case work.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Applied Examination Workflow

### Triage and prioritization

An investigation rarely starts with unlimited time. Triage decides what to examine first. For PCAP and PCAPNG, triage means identifying the records with the highest value. Recent records usually beat old ones. Records near a known event beat distant ones. Records with content beat summaries when content is needed.

The investigator writes down the triage order and the reason for it. This makes the work transparent. If time runs out, the report states which records were not examined. That statement prevents a reader from assuming full coverage. Triage also sets expectations for what the examination can deliver.

### First-hour actions

The first hour of an examination sets its quality. The investigator confirms authorization, records the evidence identifier, and verifies the hash. They make a working copy before opening anything. They write the questions they intend to answer. They also note the tools they plan to use.

For PCAP and PCAPNG, first-hour actions may include checking format support and time coverage. A capture that cannot be read by the available tool must be handled with a different tool. A time range that does not cover the event changes the question. Finding these problems early saves time later.

### Scoping the data set

A broad data set slows analysis. The investigator narrows it with documented criteria. Criteria may include time range, addresses, protocols, or identifiers. Each criterion is recorded with its reason. Narrowing is not the same as ignoring. The report states what was excluded and why.

For PCAP and PCAPNG, scope may be narrowed to a specific conversation or window. The full evidence remains preserved. The working copy may be filtered into a smaller analytical file. That file is derived evidence with its own name and hash.

### Selecting a sampling method

When data is too large, sampling helps. A random sample gives a fair view of a population. A targeted sample focuses on a known area. Each method answers a different question. The investigator chooses the method that fits the question and records it.

Sampling has limits. A random sample may miss a rare event. A targeted sample cannot describe the whole population. The report states the method and the limit. A conclusion from a sample is stated as a statement about the sample, not about everything.

### Using detections as leads

Alerts and detections are leads, not findings. An alert may be a true positive, a false positive, or a mislabeled event. The investigator treats each alert as a question. They examine the underlying evidence before repeating the alert in a report.

For PCAP and PCAPNG, a detection may point to a time, an address, or a protocol. The examiner checks that time against the capture coverage. They verify the address against configuration. They confirm that the protocol was decoded correctly. Only then does the alert become a supported observation.

### Building a timeline

Timeline work turns scattered observations into an ordered sequence. Every item is converted to Coordinated Universal Time. Timezone offsets and clock drift are recorded. Events from different sources are placed on one axis and compared.

For PCAP and PCAPNG, timeline items may include record times, field times, and derived times. Each item cites its source. A timeline that mixes sources without labels is hard to review. The investigator labels each row with the evidence identifier and the tool that produced it. Gaps in the timeline are marked, not hidden.

### Correlation with other sources

Correlation increases confidence. A finding in PCAP and PCAPNG is compared with logs, endpoint evidence, and configuration. Agreement supports the finding. Disagreement is investigated. It may reveal a timezone error, a different capture point, or a transformation such as network address translation.

The investigator records each comparison and its result. A correlation table with columns for event, time, source, and status is useful. The table becomes part of the working notes. It also helps a reviewer follow the reasoning. A mismatch is recorded with the same care as a match.

### Avoiding tunnel vision

Tunnel vision occurs when an examiner focuses on one theory and stops looking. It is a common risk in investigations. The countermeasure is to write alternatives and test them. The examiner asks what evidence would disprove the current theory. If that evidence exists, the theory must change.

For PCAP and PCAPNG, tunnel vision may appear when a single artifact seems decisive. The examiner steps back and lists other explanations. They check whether the artifact could be normal activity. They check whether collection settings created it. This pause improves the finding.

### Encrypted and cloud considerations

Encryption limits content analysis. It does not remove all evidence. Addresses, ports, sizes, and timing often remain. Handshake metadata may remain visible. The investigator states what encryption hides before drawing conclusions about payloads.

Cloud services add another layer. Traffic to a cloud provider may serve many tenants behind one address. Attribution needs provider logs. Retention is controlled by the provider. The report states which provider records were available and which were not.

### Anti-forensic awareness

An adversary may try to reduce or confuse evidence. Common approaches include high-volume noise, encryption, short-lived connections, and protocols that sensors do not decode. These behaviors create indicators. They also increase the chance of gaps.

The investigator treats anti-forensic indicators as questions, not conclusions. Unusual traffic may be an attack or a legitimate change. Each indicator is recorded with its alternative explanations. This discipline prevents the report from overstating intent.

### Large-scale processing

Large environments generate more data than one analyst can read. Investigators use indexes, filters, and parallel processing. They sample when necessary and document the sampling. A sampled result can support a statement about what was seen. It cannot support a statement about what was absent.

Storage and retention policies shape what is available. Full capture may be kept for days while summaries last months. The investigator asks for retention figures early. If the relevant window has aged out, the report says so.

### Writing the narrative

The report tells a clear story. It starts with the question, then the evidence, then the findings, then the limits. Each finding points to the evidence that supports it. Each limit points to the reason it exists. The narrative avoids dramatic language and sticks to what the evidence shows.

A good test is to read the report without the technical appendix. If the main findings are still clear, the narrative works. If not, the report needs restructuring.

### Lessons learned

After the case, the team reviews what worked. They note which tools helped and which failed. They note gaps in coverage and documentation. These lessons improve the next examination. A lessons-learned record is part of professional growth.

### Keeping skills current

Networks and protocols change. New transports, new encryption, and new virtualization change what evidence exists. The investigator updates methods and cites current specifications. Every new method is tested on synthetic data before it is used on case evidence.

Continued learning is part of professional practice. Reading standards, testing tools, and reviewing cases builds skill. A method that worked last year may need revision. The disciplined examiner treats their own workflow as something to improve, not something to defend.

<!-- DEEP_PRACTICE_BLOCK -->

## Deep Practice Notes

### How to frame the examination

Every examination of PCAP and PCAPNG starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For PCAP and PCAPNG, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For PCAP and PCAPNG, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For PCAP and PCAPNG, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from PCAP and PCAPNG are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For PCAP and PCAPNG, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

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

PCAP and PCAPNG store captured packets. PCAP is simple and limited. PCAPNG is block-based and carries richer metadata. Format details affect decoding and timestamp interpretation. Verify headers, preserve originals, and analyze copies.

## References

- [Wireshark File Format Documentation](https://www.wireshark.org/docs/wsug_html_chunked/ChapterFileFormats.html) — Wireshark Foundation. Accessed 2026-11-27.
- [PCAPNG Specification](https://github.com/pcapng/pcapng) — PCAPNG Project. Accessed 2026-11-27.
- [libpcap and tcpdump](https://www.tcpdump.org/) — The Tcpdump Group. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy Project. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE Best Practices](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
