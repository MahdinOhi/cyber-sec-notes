---
title: Packet Analysis
aliases:
  - Network Packet Analysis
  - Protocol Analysis
tags:
  - digital-forensics
  - network-forensics
  - analysis
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Forensics
difficulty: intermediate
---

# Packet Analysis

> [!info]+ Key idea
>
> Packet analysis decodes captured frames layer by layer and turns fields into observations. The analyst reads headers, follows conversations, and separates what the capture shows from what it only suggests.

## Introduction

Packet analysis is the core examination step in network forensics. It means opening a capture and reading the frames. A protocol analyzer decodes each layer and displays fields. The analyst uses filters to focus and follows conversations to see exchanges.

This note explains the analysis workflow, filter types, and interpretation rules. It connects to [[PCAP-and-PCAPNG]] for file structure, [[Wireshark]] and [[TShark]] for tools, and [[Network-Session-Reconstruction]] for deeper work.

> [!warning]+ Working-copy rule
>
> Analyze a verified working copy. Do not let a tool write into the evidence directory. Record the tool name and version for every examination step.

## Fundamentals

### Definition and purpose

Packet analysis converts raw bytes into structured fields. A tool called a dissector (a parser for a protocol) reads each layer. The analyst reads the fields and forms observations. The purpose is to answer questions with evidence.

Common questions include: which hosts communicated, which protocol they used, what request was made, and what response came back. Each question maps to fields in one or more layers.

### Layers and fields

| Layer | Example fields | Typical question |
|---|---|---|
| Link | MAC address, VLAN identifier | Which local interface sent the frame |
| Network | IP address, TTL, fragmentation | Which hosts communicated |
| Transport | Ports, flags, sequence numbers | Which application and how the session behaved |
| Application | Query name, request method, status | What the application did |

### Two kinds of filters

Capture filters run before storage. They use Berkeley Packet Filter syntax and decide which frames are written. Display filters run after storage. They select which stored frames are shown. Confusing the two is a common error.

A capture filter cannot see application fields. A display filter can. A capture filter that excludes traffic cannot be undone. A display filter changes nothing in the file. See [[Packet-Capture]].

### A simple example

An analyst opens a prepared capture. They apply a display filter for DNS. The tool shows a query and response. The analyst reads the query name from the packet detail pane. That reading is an observation. Saying the user visited the site is an interpretation.

## Technical Internals

### Dissection process

A protocol analyzer starts with the link-layer type from the file header. It decodes the frame, then passes the payload to the next dissector. Each dissector reads its own fields. The result is a tree of layers.

The diagram below shows the dissection and interpretation path.

```mermaid
flowchart TD
  A["Read frame bytes"] --> B["Decode link layer"]
  B --> C["Decode network layer"]
  C --> D["Decode transport layer"]
  D --> E["Decode application layer"]
  E --> F["Display field tree"]
  F --> G["Apply display filter"]
  G --> H["Record observation"]
  H --> I["Form interpretation"]
```

Dissectors depend on port numbers and heuristics. A service on a nonstandard port may be mislabeled. An analyst verifies the label by reading fields, not by trusting the name.

### Capture filters in detail

Capture filters use primitives such as `host`, `net`, `port`, `tcp`, `udp`, `icmp`, and `ether host`. They combine with `and`, `or`, and `not`. The filter is compiled into a program that the capture library applies in kernel space.

Because the filter runs before storage, excluded frames are gone. A capture taken with `port 80` will not show DNS. The analyst must know the filter used for a capture before interpreting what is absent.

### Display filters in detail

Display filters reference protocol field names. Examples include `ip.addr == 192.0.2.10`, `tcp.port == 443`, `dns.qry.name contains "lab"`, and `http.request.method == "GET"`. Comparisons use operators such as `==`, `!=`, `contains`, and `matches`.

Field names depend on the dissector. An analyst checks the field reference when unsure. A filter that matches nothing may use a wrong field name rather than indicate no traffic.

### Following conversations

A conversation is the set of packets between two endpoints. Tools group packets by address and port pairs. Following a stream reassembles payload in order. Reassembly uses sequence numbers for TCP. See [[TCP-Analysis]] and [[Network-Session-Reconstruction]].

### Protocol hierarchy and endpoints

A protocol hierarchy lists how many packets belong to each protocol. Endpoint lists show addresses and ports. Conversation lists show pairs and volumes. These three views guide the examination. They are starting points, not findings.

### Timestamps in the analyzer

The analyzer displays time in several formats. Analysts often use epoch time or Coordinated Universal Time. Relative time shows the offset from the first packet. Relative time helps see gaps but hides absolute time. The report should use absolute normalized time.

## Forensic Analysis

### Observing and recording

The analyst records each observation with its source. A source may be a field name, a filtered view, or a tool statistic. Writing the source makes the observation repeatable.

### Artifact interpretation

Common artifacts include handshakes, queries, requests, responses, and teardowns. Each artifact has alternatives. A handshake may be a real connection attempt or a scan. A query may be a user action or an automatic check.

### Supported and unsupported conclusions

Supported: the capture contains an HTTP request with a given method and host. Unsupported: a person typed the request. A process may have generated it. Attribution needs endpoint evidence.

### Reliability and limitations

Analysis is limited by capture coverage, truncation, dissection accuracy, and encryption. A dissector may mislabel a protocol. A truncated packet may hide a field. Encryption hides payload. The report states these limits.

### Correlation

Packet observations are compared with logs and other evidence. A request time can be matched with a web server log. A query name can be matched with a DNS log. A connection can be matched with a process list. See [[HTTP-Analysis]] and [[DNS-Analysis]].

## Practical Implementation

This section uses prepared captures. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to extract DNS query names and HTTP hosts from a prepared capture. Dependencies are TShark and Python with Scapy.

### TShark field extraction

```bash
tshark -r prepared_lab_capture.pcap -Y "dns.qry.name" -T fields -e frame.time_epoch -e dns.qry.name
tshark -r prepared_lab_capture.pcap -Y "http.host" -T fields -e frame.time_epoch -e http.host -e http.request.method
```

The first command prints DNS query names with times. The second prints HTTP hosts and methods. Each reads only. Expected output is a list of fields. Exact values depend on the prepared capture.

### Scapy metadata extraction

```python
from scapy.all import IP, UDP, DNS, TCP, Raw, PcapReader

def extract(path):
    dns_names, http_hosts = set(), set()
    with PcapReader(path) as reader:
        for pkt in reader:
            if DNS in pkt and UDP in pkt:
                for q in pkt[DNS].qd or []:
                    dns_names.add(bytes(q.qname).decode("ascii", "replace"))
            if TCP in pkt and Raw in pkt:
                payload = bytes(pkt[Raw].load)
                if payload.startswith(b"GET ") or payload.startswith(b"POST "):
                    for line in payload.split(b"\r\n"):
                        if line.lower().startswith(b"host:"):
                            http_hosts.add(line[5:].strip().decode("ascii", "replace"))
    return dns_names, http_hosts

names, hosts = extract("prepared_lab_capture.pcap")
print("dns", sorted(names))
print("http", sorted(hosts))
```

The code reads DNS question names from DNS layers. It finds HTTP requests by checking payload prefixes. It parses the Host header from raw bytes. This is a simple parser and does not handle all HTTP cases.

### Error handling and integrity

Bad decoding may raise errors. Catch them and record failures. Do not write output into the evidence directory. Label derived output as analytical output.

### Limitations

Scapy does not reassemble TCP streams by default. TLS payload is unreadable. The HTTP parser misses fragmented requests. Use a full analyzer for case work.

> [!note]+ Validation status
>
> Examples: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation and IOC extraction

Automated analysis extracts indicators such as domain names, addresses, and URLs. It writes them to a structured file for comparison with threat intelligence. Each indicator records its source packet and time. See [[Data-Exfiltration-Indicators]].

### Encrypted traffic

Display filters cannot see inside TLS. Analysts use handshake metadata and flow features. The report states that content is unknown. See [[Encrypted-Traffic-Analysis]].

### Cloud and virtualization

Virtual interfaces add encapsulation. Analysts decode outer and inner headers. Container networks change addresses quickly. Correlation with provider logs is often needed.

### Anti-forensic indicators

Fragmentation, unusual ports, and short connections can complicate analysis. These are leads. They do not prove intent.

### Large-scale processing

Large captures require indexes and targeted filtering. Analysts narrow by time and address. Sampling is documented.

### Research and emerging techniques

Dissectors change with tool versions. Validate new dissectors on synthetic captures. Cite current documentation.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Forensic Practice and Reporting

### Defining scope and authorization

Before any work on packet analysis, the investigator defines the scope. The scope states which systems, networks, and time ranges are in question. It states who authorized the work. It also states what is out of scope. A clear scope protects the investigation and the people affected by it. Work that goes beyond scope can taint the evidence and weaken the case.

For Packet Analysis, scope affects which records are collected and how they are read. The investigator writes the scope before opening any evidence. If new evidence appears during the examination, the scope is updated in writing. The update records who approved it and when. Scope is a living document, not a form completed once and forgotten. A narrow scope may need to widen when an incident spreads. A wide scope may need to narrow when privacy concerns appear. Both changes are recorded.

### Preserving the original

The original evidence stays intact. The investigator computes a hash on it and stores the result. A working copy is made from the original. All analysis happens on that copy. Extracted files, exported text, and generated reports are derived evidence. Each gets its own identifier and hash.

This rule is easy to state and easy to break. Graphical tools may write settings into a file. Scripts may write output into the evidence directory. The investigator prevents this by using read-only mounts and separate output paths. Every tool that touches evidence is recorded with its version. A matching hash supports integrity. It does not prove authenticity or correct collection.

### Evidence handling in practice

Handling evidence is a sequence of small decisions. Each decision should leave a record. When a file is copied, the copy gets a new name and a new hash entry. When a tool opens a file, the tool name and time are noted. When a result is saved, the source file is listed. These habits build a trail that a reviewer can follow.

For Packet Analysis, handling also includes protecting the context. A capture file without its collection notes is only a stream of bytes. The notes explain where it came from and what it covers. Keep the notes with the file. If the notes are separate, record the link between them.

### Observation, interpretation, assumption

A finding has three parts. Observation is what the tool showed. Interpretation is what the observation means. Assumption is what must be true for the interpretation to hold. The report keeps these parts separate.

Consider Packet Analysis. An observation might be a field value, a count, or a timestamp. The interpretation explains the event that produced it. The assumption may concern clock accuracy, capture coverage, or device configuration. If the assumption fails, the interpretation changes. Stating the assumption lets the reader judge the finding for themselves. A finding that blends all three parts is hard to defend.

### Alternative explanations

A single observation rarely proves one explanation. The investigator asks what else could produce the same evidence. For packet analysis, common alternatives include misconfiguration, normal background activity, and collection error. Each alternative is listed with the evidence that would support or reject it. This habit reduces confirmation bias.

Listing alternatives is not a sign of weakness. It shows that the examiner considered the evidence fairly. A conclusion that survives several alternatives is stronger than one that ignores them. The report states which alternatives were ruled out and which remain open.

### Time normalization in practice

Time work is a source of frequent error. Every timestamp is converted to Coordinated Universal Time before comparison. The original value and the converted value are both kept. The conversion records the timezone offset used. Clock drift between sensors is estimated from shared events and recorded as a range.

For packet analysis, a wrong time conversion can reorder events and change the story. The investigator checks timezone markers on each source. A source without a marker is treated as uncertain. The report states that uncertainty rather than guessing.

### Working with incomplete evidence

Evidence is rarely complete. Packets are dropped, logs roll over, and captures end early. The investigator describes what is missing before drawing conclusions. An absence in the available evidence is not proof of absence in the network.

When packet analysis has gaps, the report states the gap and its effect. If a window is missing, the report says which conclusions cannot be made. If a field is truncated, the report says which content could not be read. A clear gap protects the finding from challenge.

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

Every examination of packet analysis starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For Packet Analysis, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For packet analysis, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For Packet Analysis, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from packet analysis are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For packet analysis, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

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

Packet analysis decodes frames and records observations. Use the correct filter type and verify protocol labels. Separate observations from interpretations and state coverage limits. Work on copies and record tool versions.

## References

- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation. Accessed 2026-11-27.
- [pcap-filter man page](https://www.tcpdump.org/manpages/pcap-filter.7.html) — The Tcpdump Group. Accessed 2026-11-27.
- [TShark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy Project. Accessed 2026-11-27.
- [RFC 793, Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF. 1981. Accessed 2026-11-27.
- [RFC 1035, Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. 1987. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
