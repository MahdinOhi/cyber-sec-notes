---
title: TCP Analysis
aliases:
  - Transmission Control Protocol Analysis
  - TCP Forensics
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

# TCP Analysis

> [!info]+ Key idea
>
> TCP analysis reads connection state from sequence numbers, flags, and windows. It reveals how sessions started, carried data, and ended. Sequence numbers also allow reliable reconstruction of transmitted streams.

## Introduction

The Transmission Control Protocol provides reliable, ordered delivery. It does this with sequence numbers, acknowledgments, and retransmission. For an investigator, these mechanisms are evidence. Flags show connection state. Sequence numbers show data order and gaps. Window values show flow control.

This note explains TCP fields and how to interpret them. It connects to [[Packet-Analysis]] for general decoding, [[Network-Session-Reconstruction]] for stream rebuilding, and [[UDP-Analysis]] for the contrast.

> [!warning]+ Coverage rule
>
> Connection conclusions depend on captured packets. A missing handshake or teardown may be a gap, not a protocol behavior. State capture coverage before interpreting TCP state.

## Fundamentals

### What TCP provides

TCP provides:

- Reliable delivery through acknowledgments and retransmission.
- Ordered delivery through sequence numbers.
- Connection setup and teardown through flags.
- Flow control through the receive window.
- Congestion control through adaptive sending rates.

These features make TCP suitable for web, email, file transfer, and many other applications.

### The TCP header

| Field | Purpose |
|---|---|
| Source port | Identifies the sending application |
| Destination port | Identifies the receiving application |
| Sequence number | Position of this segment's data in the stream |
| Acknowledgment number | Next byte the sender expects to receive |
| Data offset | Header length in 32-bit words |
| Flags | Control bits such as SYN, ACK, FIN, RST |
| Window | Receive window size for flow control |
| Checksum | Detects corruption |
| Urgent pointer | Marks urgent data |

### Flags and their meaning

- SYN requests a connection and carries the initial sequence number.
- ACK acknowledges received data.
- FIN requests an orderly close.
- RST resets a connection abruptly.
- PSH asks the receiver to deliver data quickly.
- URG marks urgent data.

A SYN with ACK is the second step of a handshake. A FIN with ACK is part of a close. Flags combine in one segment.

### A simple example

A client opens a connection to a server. The client sends SYN. The server replies SYN-ACK. The client sends ACK. Data flows. The client sends FIN, the server acknowledges, and the server sends its own FIN. The client acknowledges. The capture shows this sequence in order.

## Technical Internals

### Three-way handshake

The client chooses an initial sequence number and sends SYN. The server replies with SYN-ACK, acknowledging the client's number plus one and giving its own initial number. The client sends ACK, acknowledging the server's number plus one. After this exchange, data can flow.

The diagram below shows the handshake and teardown with sequence numbers.

```mermaid
sequenceDiagram
  participant C as Client
  participant S as Server
  C->>S: SYN seq=x
  S->>C: SYN-ACK seq=y ack=x+1
  C->>S: ACK ack=y+1
  C->>S: Data seq=x+1
  S->>C: ACK ack=x+1+len
  C->>S: FIN seq=x+1+len
  S->>C: ACK ack=x+2+len
  S->>C: FIN seq=y+1
  C->>S: ACK ack=y+2
```

The diagram uses symbolic sequence values. In a real capture the numbers are large. Tools often show relative numbers by subtracting the initial value. Relative numbers are easier to read. Absolute numbers belong in the report when precision matters.

### Sequence and acknowledgment numbers

The sequence number identifies the first byte of data in a segment. The acknowledgment number identifies the next byte the receiver expects. If a sender transmits bytes 1000 through 1999, the receiver acknowledges 2000.

Sequence numbers count bytes, not packets. A segment with no data does not advance the sequence number, except that SYN and FIN each consume one sequence space. This detail matters when computing expected acknowledgments.

### Retransmission and duplicate detection

If an acknowledgment does not arrive, the sender retransmits. In a capture, a retransmission appears as a segment with the same sequence number and data. Fast retransmission occurs after several duplicate acknowledgments. Selective acknowledgment allows the receiver to report multiple gaps.

An investigator distinguishes retransmission from duplication. A retransmission may indicate loss. A duplicate capture entry may indicate a sensor problem. Timing and byte content help tell them apart.

### Window and flow control

The window field tells the sender how much data the receiver can accept. A shrinking window may indicate a busy receiver. A zero window stops sending. Window scaling, defined in RFC 7323, allows large windows. The scale factor appears in the handshake options.

### Connection state

TCP connections pass through states. A connection begins closed, moves through SYN sent and SYN received, becomes established, then passes through closing states. A reset moves directly to closed. The diagram below shows the main states.

```mermaid
stateDiagram-v2
  [*] --> Closed
  Closed --> SYN_SENT: send SYN
  SYN_SENT --> Established: receive SYN-ACK and send ACK
  Closed --> SYN_RECEIVED: receive SYN
  SYN_RECEIVED --> Established: receive ACK
  Established --> FIN_WAIT: send FIN
  Established --> CLOSE_WAIT: receive FIN
  FIN_WAIT --> Closed: complete close
  CLOSE_WAIT --> Closed: send FIN and complete
  Established --> Closed: receive RST
```

State diagrams help interpret a single packet. A SYN-ACK without a prior SYN may be a late response or a gap in capture. A RST may be a refusal or an abort. The surrounding packets decide.

### Teardown differences

An orderly close uses FIN in each direction. An abrupt close uses RST. A RST after a request may indicate a closed port. A RST during data transfer may indicate an application error or an active block. The investigator reads context before concluding.

## Forensic Analysis

### Observing TCP evidence

Observations include handshake presence, flags, sequence numbers, acknowledgments, window values, and retransmissions. Tools often flag these events with labels such as retransmission or duplicate acknowledgment. Labels are leads. Verify them against fields.

### Artifacts and conclusions

Artifacts include connection attempts, established sessions, data transfers, and closes. Supported conclusions concern observed segments. Unsupported conclusions concern intent.

Supported: the capture shows a SYN to a port and a RST in reply. Unsupported: the port was intentionally closed by an administrator. The RST may come from a host or a device acting for it.

### Alternative explanations

A missing handshake may be a capture gap. A retransmission may be network loss or a duplicate capture. A RST may be a refusal, a timeout, or a security device. The investigator lists alternatives.

### Reliability and limitations

Analysis depends on seeing both directions. A one-sided capture cannot confirm acknowledgments. NAT may change ports midstream. Capture loss breaks sequence checks. Encryption hides payload but not TCP behavior.

### Correlation

TCP observations correlate with application logs. A connection time can be matched with a web log. A reset can be matched with an error. A scan pattern can be matched with firewall logs. See [[Network-Intrusion-Investigation]].

## Practical Implementation

This section uses a prepared capture. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to list TCP conversations and flag resets. Dependencies are TShark and Scapy.

### Command example

```bash
tshark -r prepared_lab_capture.pcap -Y "tcp.flags.reset == 1" -T fields -e frame.time_epoch -e ip.src -e ip.dst -e tcp.srcport -e tcp.dstport
```

The command selects packets with the reset flag set. It prints time and address fields. Exact values depend on the prepared capture.

### Python example

```python
from scapy.all import IP, TCP, PcapReader

def syn_count(path):
    n = 0
    with PcapReader(path) as reader:
        for pkt in reader:
            if IP in pkt and TCP in pkt and pkt[TCP].flags & 0x02:
                n += 1
    return n

print("syn_packets", syn_count("prepared_lab_capture.pcap"))
```

The code counts segments with the SYN bit set. The value 0x02 is the SYN flag mask. The code reads only and prints a count.

### Error handling and integrity

Flag values may be shown symbolically by tools but numerically in code. Verify the mask. Keep derived output separate. Hash any output kept as evidence.

### Limitations

The count includes retransmitted SYNs. It does not group by conversation. Scapy does not apply relative sequence numbering by default.

> [!note]+ Validation status
>
> Examples: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation

Automated analysis flags half-open connections, repeated resets, and unusual flag combinations. Each flag is a lead. The rule set and thresholds are recorded.

### Stream reconstruction

Sequence numbers allow byte-level reconstruction. The analyst follows a stream in both directions. Gaps appear where packets are missing. See [[Network-Session-Reconstruction]].

### Encrypted traffic

TCP metadata remains visible under encryption. Handshake behavior, timing, and volume are useful. Payload content is not available.

### Cloud environments

Virtual networks may alter TCP behavior through offloading. Checksums may appear incorrect because of offload. Investigators verify with capture point documentation.

### Anti-forensic considerations

Attackers may use resets to hide sessions. They may fragment traffic. They may use long-lived connections. Flag patterns are indicators, not proof.

### Large-scale processing

Large captures are indexed by conversation. Analysts retrieve only the sessions of interest. Filtering is documented.

### Research and emerging techniques

TCP extensions change fields. Validate flag and option interpretation with current documentation.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Applied Examination Workflow

### Triage and prioritization

An investigation rarely starts with unlimited time. Triage decides what to examine first. For TCP Analysis, triage means identifying the records with the highest value. Recent records usually beat old ones. Records near a known event beat distant ones. Records with content beat summaries when content is needed.

The investigator writes down the triage order and the reason for it. This makes the work transparent. If time runs out, the report states which records were not examined. That statement prevents a reader from assuming full coverage. Triage also sets expectations for what the examination can deliver.

### First-hour actions

The first hour of an examination sets its quality. The investigator confirms authorization, records the evidence identifier, and verifies the hash. They make a working copy before opening anything. They write the questions they intend to answer. They also note the tools they plan to use.

For TCP analysis, first-hour actions may include checking format support and time coverage. A capture that cannot be read by the available tool must be handled with a different tool. A time range that does not cover the event changes the question. Finding these problems early saves time later.

### Scoping the data set

A broad data set slows analysis. The investigator narrows it with documented criteria. Criteria may include time range, addresses, protocols, or identifiers. Each criterion is recorded with its reason. Narrowing is not the same as ignoring. The report states what was excluded and why.

For TCP Analysis, scope may be narrowed to a specific conversation or window. The full evidence remains preserved. The working copy may be filtered into a smaller analytical file. That file is derived evidence with its own name and hash.

### Selecting a sampling method

When data is too large, sampling helps. A random sample gives a fair view of a population. A targeted sample focuses on a known area. Each method answers a different question. The investigator chooses the method that fits the question and records it.

Sampling has limits. A random sample may miss a rare event. A targeted sample cannot describe the whole population. The report states the method and the limit. A conclusion from a sample is stated as a statement about the sample, not about everything.

### Using detections as leads

Alerts and detections are leads, not findings. An alert may be a true positive, a false positive, or a mislabeled event. The investigator treats each alert as a question. They examine the underlying evidence before repeating the alert in a report.

For TCP analysis, a detection may point to a time, an address, or a protocol. The examiner checks that time against the capture coverage. They verify the address against configuration. They confirm that the protocol was decoded correctly. Only then does the alert become a supported observation.

### Building a timeline

Timeline work turns scattered observations into an ordered sequence. Every item is converted to Coordinated Universal Time. Timezone offsets and clock drift are recorded. Events from different sources are placed on one axis and compared.

For TCP Analysis, timeline items may include record times, field times, and derived times. Each item cites its source. A timeline that mixes sources without labels is hard to review. The investigator labels each row with the evidence identifier and the tool that produced it. Gaps in the timeline are marked, not hidden.

### Correlation with other sources

Correlation increases confidence. A finding in TCP analysis is compared with logs, endpoint evidence, and configuration. Agreement supports the finding. Disagreement is investigated. It may reveal a timezone error, a different capture point, or a transformation such as network address translation.

The investigator records each comparison and its result. A correlation table with columns for event, time, source, and status is useful. The table becomes part of the working notes. It also helps a reviewer follow the reasoning. A mismatch is recorded with the same care as a match.

### Avoiding tunnel vision

Tunnel vision occurs when an examiner focuses on one theory and stops looking. It is a common risk in investigations. The countermeasure is to write alternatives and test them. The examiner asks what evidence would disprove the current theory. If that evidence exists, the theory must change.

For TCP Analysis, tunnel vision may appear when a single artifact seems decisive. The examiner steps back and lists other explanations. They check whether the artifact could be normal activity. They check whether collection settings created it. This pause improves the finding.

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

Every examination of TCP analysis starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For TCP Analysis, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For TCP analysis, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For TCP Analysis, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from TCP analysis are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For TCP analysis, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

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

TCP analysis reads flags, sequence numbers, and windows. Handshakes and teardowns show connection state. Sequence numbers support reconstruction and gap detection. Verify labels, state coverage, and separate observations from conclusions.

## References

- [RFC 793, Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF. 1981. Accessed 2026-11-27.
- [RFC 7323, TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323) — IETF. 2014. Accessed 2026-11-27.
- [RFC 2018, TCP Selective Acknowledgment Options](https://www.rfc-editor.org/rfc/rfc2018) — IETF. 1996. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy Project. Accessed 2026-11-27.
- [TShark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
