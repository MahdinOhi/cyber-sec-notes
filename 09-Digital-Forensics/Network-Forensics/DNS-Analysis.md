---
title: DNS Analysis
aliases:
  - Domain Name System Analysis
  - DNS Forensics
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

# DNS Analysis

> [!info]+ Key idea
>
> DNS analysis reads queries and responses to learn which names clients resolved and which addresses they received. Query names, response codes, and timing are useful indicators and must be correlated with other evidence.

## Introduction

The Domain Name System translates names into addresses. Almost every network activity starts with a DNS lookup. That makes DNS a rich source of evidence. A capture can show which names a host asked for, when, and what answers it got.

This note explains DNS messages, record types, and analysis methods. It connects to [[UDP-Analysis]] for transport, [[DNS-Tunneling-Indicators]] for abuse, and [[Network-Timeline-Analysis]] for time correlation.

> [!warning]+ Authorization rule
>
> DNS queries can reveal user activity. Analyze them only within documented authorization and retain them under policy.

## Fundamentals

### What DNS does

DNS maps a name such as `www.example.test` to an address. It uses a distributed database of zones. Resolvers ask authoritative servers. Caches reduce repeated queries. Responses include a time to live that says how long the answer may be cached.

### Message structure

A DNS message has a header and sections. The header contains a transaction identifier, flags, and counts. The sections are question, answer, authority, and additional.

| Field or section | Meaning |
|---|---|
| Transaction identifier | Matches a query to a response |
| QR flag | Says query or response |
| RD flag | Recursion desired |
| RA flag | Recursion available |
| RCODE | Response code such as no error or not found |
| Question | The name and record type asked for |
| Answer | Returned records |
| Authority | Information about authoritative servers |
| Additional | Extra records such as addresses of servers |

### Common record types

- A record maps a name to an IPv4 address.
- AAAA record maps a name to an IPv6 address.
- CNAME record gives an alias.
- MX record gives a mail server.
- NS record gives a name server.
- TXT record carries text.
- PTR record maps an address to a name.

### A simple example

A client sends a query for a name with type A. The response contains an A record and a time to live. The analyst records the name, the answer, and the time. That is an observation. Saying a user opened a web page is an interpretation that needs more evidence.

## Technical Internals

### Query and response flow

The resolver sends a query, usually over UDP port 53. The server replies with a matching transaction identifier. Large responses may use TCP. Zone transfers use TCP port 53. The diagram below shows the exchange.

```mermaid
sequenceDiagram
  participant C as Client resolver
  participant S as DNS server
  C->>S: Query id=1234 name=example.test type=A
  S->>C: Response id=1234 answer=192.0.2.10 ttl=300
  C->>C: Cache answer for ttl seconds
```

The transaction identifier must match. A mismatch may indicate a spoofed response or a parsing error. A query with no response may be loss or a blocked request.

### Name encoding

DNS names are encoded as length-prefixed labels. A label is preceded by a byte giving its length. The name ends with a zero byte. Compression pointers may replace repeated labels. This encoding matters when parsing raw payloads.

### Transport behavior

Most queries use UDP. A response larger than the typical limit may set a truncation flag. The resolver then retries over TCP. An analyst who only reads UDP may miss large responses. DNS over HTTPS and DNS over TLS carry DNS inside encrypted transports. See [[Encrypted-Traffic-Analysis]].

### Caching and TTL

Caching changes what an analyst sees. A client may answer from cache without sending a query. A capture at the client may show no DNS traffic for a site the user visited. A capture at the resolver may show one query that served many clients. The capture point shapes the evidence.

### Response codes

Common response codes include no error, format error, server failure, name error, and refused. A name error means the domain does not exist. Many name errors may indicate a domain generation algorithm or a typo. The code is an observation, not proof of intent.

### Edge cases

Anycast addresses, load balancing, and content delivery networks change answers over time. The same name may resolve to different addresses. An analyst records the answer as observed and does not treat it as permanent.

## Forensic Analysis

### Observing DNS evidence

Observations include query names, types, transaction identifiers, response codes, answers, and times. Tools display decoded fields. The analyst verifies transaction matching when pairing query and response.

### Artifacts and conclusions

Artifacts include queries, responses, cache-related behavior, and failures. Supported conclusions concern names resolved and answers received. Unsupported conclusions concern user behavior.

Supported: the capture contains a query for a name at a time. Unsupported: a person typed the name. Software may generate the query.

### Alternative explanations

A long name may be a legitimate service or tunneling. Many name errors may be a misconfigured application or a generation algorithm. A new domain may be a new service or command and control. The investigator lists alternatives.

### Reliability and limitations

DNS analysis is limited by capture point, caching, encryption, and spoofing. A resolver-side capture sees many clients. A client-side capture sees only that host. Encrypted DNS hides names from a network sensor.

### Correlation

DNS evidence is strongest with flows and logs. A resolved address can be matched with a connection. A query time can be matched with a web log. A name can be matched with a DNS server log. See [[C2-Traffic-Analysis]] and [[DNS-Tunneling-Indicators]].

## Practical Implementation

This section uses a prepared capture. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to extract DNS query names and response codes. Dependencies are TShark and Scapy.

### Command example

```bash
tshark -r prepared_lab_capture.pcap -Y "dns" -T fields -e frame.time_epoch -e dns.id -e dns.flags.response -e dns.qry.name -e dns.resp.name -e dns.flags.rcode
```

The command prints DNS fields with times. The response flag distinguishes queries from answers. Exact values depend on the prepared capture.

### Python extraction with Scapy

```python
from scapy.all import IP, UDP, DNS, PcapReader

records = []
with PcapReader("prepared_lab_capture.pcap") as reader:
    for pkt in reader:
        if DNS in pkt and IP in pkt:
            qname = None
            if pkt[DNS].qd:
                qname = pkt[DNS].qd.qname.decode("ascii", "replace")
            records.append((
                float(pkt.time),
                int(pkt[DNS].id),
                int(pkt[DNS].qr),
                qname,
                int(pkt[DNS].rcode),
            ))
for row in records[:25]:
    print(row)
```

The code reads DNS layers and prints time, identifier, query or response flag, name, and response code. The slice limits output. Exact values depend on the prepared file.

### IOC extraction

Indicators such as suspicious domains can be collected into a list. The example below writes unique query names to a working file.

```python
from scapy.all import DNS, PcapReader

names = set()
with PcapReader("prepared_lab_capture.pcap") as reader:
    for pkt in reader:
        if DNS in pkt and pkt[DNS].qd:
            names.add(pkt[DNS].qd.qname.decode("ascii", "replace"))
with open("dns_ioc_list.txt", "w", encoding="utf-8") as out:
    for name in sorted(names):
        out.write(name + "\n")
```

The output file is derived evidence. It is not the original capture. Record its source and hash.

### Error handling and integrity

Compression and malformed names may cause decode errors. Catch them and record failures. Keep derived output separate from evidence.

### Limitations

The parser does not pair queries with responses. It does not follow DNS over TCP. It does not decode every record type. Use a full analyzer for case work.

> [!note]+ Validation status
>
> Examples: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation

Automated DNS analysis builds per-host name lists and flags rare or long names. It records the threshold. Flags are leads for review.

### Encrypted DNS

DNS over HTTPS and DNS over TLS hide names from network capture. Metadata such as destination and volume remains. The report states that names are unavailable. See [[Encrypted-Traffic-Analysis]].

### Cloud environments

Cloud resolvers may log names centrally. Provider logs become the main source. Investigators map provider fields to standard DNS concepts.

### Anti-forensic considerations

Attackers use long labels, high query rates, and unusual record types to tunnel data. These behaviors are indicators. See [[DNS-Tunneling-Indicators]].

### Large-scale processing

Large DNS data sets use indexes by name and time. Analysts query specific names or clients. Sampling is documented.

### Research and emerging techniques

DNS standards and encryption deployments change. Check current documentation before interpreting new record types or transports.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Forensic Practice and Reporting

### Defining scope and authorization

Before any work on DNS analysis, the investigator defines the scope. The scope states which systems, networks, and time ranges are in question. It states who authorized the work. It also states what is out of scope. A clear scope protects the investigation and the people affected by it. Work that goes beyond scope can taint the evidence and weaken the case.

For DNS Analysis, scope affects which records are collected and how they are read. The investigator writes the scope before opening any evidence. If new evidence appears during the examination, the scope is updated in writing. The update records who approved it and when. Scope is a living document, not a form completed once and forgotten. A narrow scope may need to widen when an incident spreads. A wide scope may need to narrow when privacy concerns appear. Both changes are recorded.

### Preserving the original

The original evidence stays intact. The investigator computes a hash on it and stores the result. A working copy is made from the original. All analysis happens on that copy. Extracted files, exported text, and generated reports are derived evidence. Each gets its own identifier and hash.

This rule is easy to state and easy to break. Graphical tools may write settings into a file. Scripts may write output into the evidence directory. The investigator prevents this by using read-only mounts and separate output paths. Every tool that touches evidence is recorded with its version. A matching hash supports integrity. It does not prove authenticity or correct collection.

### Evidence handling in practice

Handling evidence is a sequence of small decisions. Each decision should leave a record. When a file is copied, the copy gets a new name and a new hash entry. When a tool opens a file, the tool name and time are noted. When a result is saved, the source file is listed. These habits build a trail that a reviewer can follow.

For DNS Analysis, handling also includes protecting the context. A capture file without its collection notes is only a stream of bytes. The notes explain where it came from and what it covers. Keep the notes with the file. If the notes are separate, record the link between them.

### Observation, interpretation, assumption

A finding has three parts. Observation is what the tool showed. Interpretation is what the observation means. Assumption is what must be true for the interpretation to hold. The report keeps these parts separate.

Consider DNS Analysis. An observation might be a field value, a count, or a timestamp. The interpretation explains the event that produced it. The assumption may concern clock accuracy, capture coverage, or device configuration. If the assumption fails, the interpretation changes. Stating the assumption lets the reader judge the finding for themselves. A finding that blends all three parts is hard to defend.

### Alternative explanations

A single observation rarely proves one explanation. The investigator asks what else could produce the same evidence. For DNS analysis, common alternatives include misconfiguration, normal background activity, and collection error. Each alternative is listed with the evidence that would support or reject it. This habit reduces confirmation bias.

Listing alternatives is not a sign of weakness. It shows that the examiner considered the evidence fairly. A conclusion that survives several alternatives is stronger than one that ignores them. The report states which alternatives were ruled out and which remain open.

### Time normalization in practice

Time work is a source of frequent error. Every timestamp is converted to Coordinated Universal Time before comparison. The original value and the converted value are both kept. The conversion records the timezone offset used. Clock drift between sensors is estimated from shared events and recorded as a range.

For DNS analysis, a wrong time conversion can reorder events and change the story. The investigator checks timezone markers on each source. A source without a marker is treated as uncertain. The report states that uncertainty rather than guessing.

### Working with incomplete evidence

Evidence is rarely complete. Packets are dropped, logs roll over, and captures end early. The investigator describes what is missing before drawing conclusions. An absence in the available evidence is not proof of absence in the network.

When DNS analysis has gaps, the report states the gap and its effect. If a window is missing, the report says which conclusions cannot be made. If a field is truncated, the report says which content could not be read. A clear gap protects the finding from challenge.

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

Every examination of DNS analysis starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For DNS Analysis, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For DNS analysis, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For DNS Analysis, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from DNS analysis are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For DNS analysis, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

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

DNS analysis reads query names, types, answers, and response codes. Pair queries and responses with transaction identifiers. Account for caching and capture point. Correlate resolved addresses with connections and logs. State what encryption hides.

## References

- [RFC 1035, Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. 1987. Accessed 2026-11-27.
- [RFC 1034, Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF. 1987. Accessed 2026-11-27.
- [RFC 7858, Specification for DNS over Transport Layer Security](https://www.rfc-editor.org/rfc/rfc7858) — IETF. 2016. Accessed 2026-11-27.
- [RFC 8484, DNS Queries over HTTPS](https://www.rfc-editor.org/rfc/rfc8484) — IETF. 2018. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy Project. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
