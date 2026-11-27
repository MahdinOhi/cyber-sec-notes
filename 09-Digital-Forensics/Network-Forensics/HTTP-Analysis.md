---
title: HTTP Analysis
aliases:
  - Hypertext Transfer Protocol Analysis
  - Web Traffic Forensics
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

# HTTP Analysis

> [!info]+ Key idea
>
> HTTP analysis reads request and response metadata such as methods, uniform resource identifiers, headers, and status codes. Plain HTTP exposes this detail; HTTPS hides it inside TLS. Metadata still supports useful conclusions.

## Introduction

The Hypertext Transfer Protocol carries web requests and responses. In plain HTTP, the request line and headers are readable in a capture. That makes HTTP a rich evidence source. Analysts use it to see what resources were requested and what the server returned.

This note explains HTTP messages and analysis. It connects to [[TCP-Analysis]] for transport, [[HTTPS-and-TLS-Analysis]] for encryption, and [[File-Extraction-from-Captures]] for object recovery.

> [!warning]+ Privacy rule
>
> HTTP content can include personal data and credentials. Examine only relevant material within authorized scope. Redact sensitive values in reports.

## Fundamentals

### What HTTP does

HTTP is a request-response protocol. A client sends a request with a method and a target. A server sends a response with a status code and headers. The body carries content such as HTML, images, or data.

### Request structure

A request has a method, a target, a version, headers, and an optional body.

| Part | Example | Meaning |
|---|---|---|
| Method | GET, POST, PUT, DELETE | The action requested |
| Target | /index.html | The resource requested |
| Version | HTTP/1.1 | Protocol version |
| Host header | example.test | The site name |
| User-Agent | client identifier | Software that made the request |
| Content-Type | application/json | Body format |

### Response structure

A response has a version, a status code, a reason phrase, headers, and a body. Status codes are grouped. Codes in the 200 range mean success. Codes in the 300 range mean redirection. Codes in the 400 range mean client error. Codes in the 500 range mean server error.

### A simple example

A request line reads `GET /report.pdf HTTP/1.1`. The Host header names a site. The response status is 200 and the content type is a PDF. The analyst records these fields. They do not claim that a person read the document.

## Technical Internals

### Message exchange

The client opens a TCP connection, sends a request, and reads a response. HTTP/1.1 may reuse a connection for several requests. The diagram below shows the exchange.

```mermaid
sequenceDiagram
  participant C as Client
  participant S as Server
  C->>S: TCP SYN
  S->>C: TCP SYN-ACK
  C->>S: TCP ACK
  C->>S: GET /resource HTTP/1.1 with Host header
  S->>C: 200 OK with Content-Type and body
  C->>S: TCP FIN
```

The handshake and request appear in the same capture. The analyst reads both. A display filter for HTTP shows only the application messages.

### Headers of forensic interest

- Host identifies the requested site.
- User-Agent identifies the client software.
- Referer shows the page that led to the request.
- Content-Type describes the body.
- Content-Length gives the body size.
- Set-Cookie shows session cookies.
- Authorization may carry credentials and must be redacted in reports.

Headers are supplied by the client and can be forged. The analyst treats them as claims, not verified identities.

### Request methods

GET retrieves a resource. POST sends data. PUT creates or replaces a resource. DELETE removes one. HEAD retrieves headers only. Methods are chosen by the application and can be unusual. A rare method may be legitimate or suspicious.

### Status codes and redirects

A redirect returns a location header. The client then requests a new target. An analyst follows the chain to see the final destination. A chain through many domains may indicate tracking or redirection abuse.

### Bodies and content

Bodies may be HTML, JSON, images, or binary data. Content-Type gives a hint. The analyst verifies with file signatures when extracting. See [[File-Extraction-from-Captures]].

### HTTP versions and transports

HTTP/1.1 uses text messages. HTTP/2 uses binary frames over TLS in most deployments. HTTP/3 uses QUIC over UDP. These versions change what a network sensor can see. The report states the version observed.

## Forensic Analysis

### Observing HTTP evidence

Observations include request lines, headers, status codes, content types, and bodies. Tools decode these fields. The analyst records the source of each observation.

### Artifacts and conclusions

Artifacts include visited paths, submitted parameters, downloaded objects, and cookies. Supported conclusions concern observed requests and responses. Unsupported conclusions concern user identity or intent.

Supported: a request with a given method and target was observed at a time. Unsupported: a named person made the request. A browser or script may have generated it.

### Alternative explanations

A POST may be a form submission or an automatic update. A large upload may be a backup or exfiltration. A rare User-Agent may be a new browser or a forged value. Alternatives are listed.

### Reliability and limitations

HTTP analysis is limited by encryption, capture point, truncation, and header forgery. A proxy may change headers. A truncated capture may lack the body. The report states these limits.

### Correlation

HTTP observations correlate with web server logs and endpoint evidence. A path and time can be matched with an access log. A download can be matched with a file on disk. See [[Network-Intrusion-Investigation]].

## Practical Implementation

This section uses a prepared capture. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to extract HTTP request metadata and status codes. Dependencies are TShark and Scapy.

### Command example

```bash
tshark -r prepared_lab_capture.pcap -Y "http.request || http.response" -T fields -e frame.time_epoch -e http.request.method -e http.host -e http.request.uri -e http.response.code
```

The command prints request and response fields. Exact values depend on the prepared capture.

### Python metadata extraction

```python
from scapy.all import TCP, Raw, PcapReader

hosts = set()
paths = set()
with PcapReader("prepared_lab_capture.pcap") as reader:
    for pkt in reader:
        if TCP in pkt and Raw in pkt:
            data = bytes(pkt[Raw].load)
            if data[:4] in (b"GET ", b"POST", b"PUT ", b"HEAD"):
                parts = data.split(b"\r\n")
                paths.add(parts[0].decode("ascii", "replace"))
                for line in parts[1:]:
                    if line[:5].lower() == b"host:":
                        hosts.add(line[5:].strip().decode("ascii", "replace"))
print("hosts", sorted(hosts))
print("paths", sorted(paths))
```

The code checks payload prefixes for request methods. It parses the first line and the Host header. It is a simple parser and does not reassemble streams.

### IOC extraction

Domains and paths can be written to a working file for comparison. The output is derived evidence. Record its source and hash.

### Error handling and integrity

Fragmented requests may not start at the beginning of the payload. Skip them or reassemble first. Keep derived output separate.

### Limitations

TLS hides HTTP in most web traffic. The parser misses chunked bodies and HTTP/2. Use a full analyzer for case work.

> [!note]+ Validation status
>
> Examples: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation

Automated extraction builds lists of hosts, paths, and downloads per client. It flags rare destinations and large responses. Flags are leads.

### Encrypted traffic

HTTPS hides request detail. Metadata such as destination, timing, and size remains. Some information may come from certificates and server names. See [[HTTPS-and-TLS-Analysis]].

### Cloud environments

Web traffic to cloud providers may share one address across many sites. The Host header is essential on plain HTTP. Under TLS, provider logs may be needed.

### Anti-forensic considerations

Attackers may use encryption to hide requests. They may forge headers. They may split requests across packets. Analysis states these limits.

### Large-scale processing

Large web captures use indexes by host and time. Analysts query specific sites. Sampling is documented.

### Research and emerging techniques

HTTP versions change. Validate dissectors for HTTP/2 and HTTP/3 on synthetic captures. Cite current specifications.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Applied Examination Workflow

### Triage and prioritization

An investigation rarely starts with unlimited time. Triage decides what to examine first. For HTTP Analysis, triage means identifying the records with the highest value. Recent records usually beat old ones. Records near a known event beat distant ones. Records with content beat summaries when content is needed.

The investigator writes down the triage order and the reason for it. This makes the work transparent. If time runs out, the report states which records were not examined. That statement prevents a reader from assuming full coverage. Triage also sets expectations for what the examination can deliver.

### First-hour actions

The first hour of an examination sets its quality. The investigator confirms authorization, records the evidence identifier, and verifies the hash. They make a working copy before opening anything. They write the questions they intend to answer. They also note the tools they plan to use.

For HTTP analysis, first-hour actions may include checking format support and time coverage. A capture that cannot be read by the available tool must be handled with a different tool. A time range that does not cover the event changes the question. Finding these problems early saves time later.

### Scoping the data set

A broad data set slows analysis. The investigator narrows it with documented criteria. Criteria may include time range, addresses, protocols, or identifiers. Each criterion is recorded with its reason. Narrowing is not the same as ignoring. The report states what was excluded and why.

For HTTP Analysis, scope may be narrowed to a specific conversation or window. The full evidence remains preserved. The working copy may be filtered into a smaller analytical file. That file is derived evidence with its own name and hash.

### Selecting a sampling method

When data is too large, sampling helps. A random sample gives a fair view of a population. A targeted sample focuses on a known area. Each method answers a different question. The investigator chooses the method that fits the question and records it.

Sampling has limits. A random sample may miss a rare event. A targeted sample cannot describe the whole population. The report states the method and the limit. A conclusion from a sample is stated as a statement about the sample, not about everything.

### Using detections as leads

Alerts and detections are leads, not findings. An alert may be a true positive, a false positive, or a mislabeled event. The investigator treats each alert as a question. They examine the underlying evidence before repeating the alert in a report.

For HTTP analysis, a detection may point to a time, an address, or a protocol. The examiner checks that time against the capture coverage. They verify the address against configuration. They confirm that the protocol was decoded correctly. Only then does the alert become a supported observation.

### Building a timeline

Timeline work turns scattered observations into an ordered sequence. Every item is converted to Coordinated Universal Time. Timezone offsets and clock drift are recorded. Events from different sources are placed on one axis and compared.

For HTTP Analysis, timeline items may include record times, field times, and derived times. Each item cites its source. A timeline that mixes sources without labels is hard to review. The investigator labels each row with the evidence identifier and the tool that produced it. Gaps in the timeline are marked, not hidden.

### Correlation with other sources

Correlation increases confidence. A finding in HTTP analysis is compared with logs, endpoint evidence, and configuration. Agreement supports the finding. Disagreement is investigated. It may reveal a timezone error, a different capture point, or a transformation such as network address translation.

The investigator records each comparison and its result. A correlation table with columns for event, time, source, and status is useful. The table becomes part of the working notes. It also helps a reviewer follow the reasoning. A mismatch is recorded with the same care as a match.

### Avoiding tunnel vision

Tunnel vision occurs when an examiner focuses on one theory and stops looking. It is a common risk in investigations. The countermeasure is to write alternatives and test them. The examiner asks what evidence would disprove the current theory. If that evidence exists, the theory must change.

For HTTP Analysis, tunnel vision may appear when a single artifact seems decisive. The examiner steps back and lists other explanations. They check whether the artifact could be normal activity. They check whether collection settings created it. This pause improves the finding.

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

Every examination of HTTP analysis starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For HTTP Analysis, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For HTTP analysis, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For HTTP Analysis, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from HTTP analysis are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For HTTP analysis, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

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

During an examination of HTTP analysis, the evidence record changes often. New derived files appear. Tools produce output that may be kept. Times are corrected as more is learned. The investigator updates the record at each step rather than at the end. A record built from memory after the case is unreliable.

Each update names the item, the change, the reason, and the time. The original entry is never erased. A correction appears as a new line that refers to the old one. This practice keeps the history visible and lets a reviewer follow how the work developed.

### Reading tool labels critically

Analyzers assign labels to traffic. A label may come from a port number, a signature, or a heuristic. Each basis has a different strength. A port-based label is weak because any application can use any port. A signature-based label is stronger when the signature is specific. A heuristic label depends on its rules.

For HTTP Analysis, a label should be checked against raw fields before it supports a finding. The analyst reads the relevant bytes and compares them with the tool's description. If they disagree, the raw fields win. The disagreement is recorded because it may reveal a new protocol or a tool bug.

### Explaining uncertainty plainly

Uncertainty should be written in ordinary words. A clear sentence says what is known and what is not. For example, the capture shows a connection, but the capture point limits what can be said about other segments. Another example, the timestamp comes from the sensor clock, and drift was not independently verified.

Plain statements are better than scores that look precise. A reader can judge a plain statement. A reader cannot easily judge an invented percentage. The report uses words such as supports, suggests, and does not distinguish between, each tied to specific evidence.

### Closing the case

The examination closes when the questions are answered or the evidence is exhausted. The investigator writes which questions remain open. They list the evidence that was not examined and the reason. They confirm that originals are preserved and that derived output is hashed and stored.

A closing checklist asks whether hashes were verified, times were normalized, tools were recorded, alternatives were listed, and limits were stated. A yes to each question means the work is ready for review. The case record is then archived under access control.

## Summary

HTTP analysis reads methods, targets, headers, and status codes. Verify fields rather than trusting labels. Separate observations from user attribution. Recognize that encryption hides this detail and state the limit.

## References

- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. 2022. Accessed 2026-11-27.
- [RFC 9112, HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — IETF. 2022. Accessed 2026-11-27.
- [RFC 9113, HTTP/2](https://www.rfc-editor.org/rfc/rfc9113) — IETF. 2022. Accessed 2026-11-27.
- [RFC 793, Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF. 1981. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy Project. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
