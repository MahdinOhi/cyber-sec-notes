---
title: File Extraction from Captures
aliases:
  - Network File Carving
  - Object Extraction from PCAP
tags:
  - digital-forensics
  - network-forensics
  - reconstruction
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Forensics
difficulty: advanced
---

# File Extraction from Captures

> [!info]+ Key idea
>
> File extraction recovers objects transferred over a network. It uses protocol metadata and content signatures. Every extracted object is derived evidence with its own hash and provenance.

## Introduction

A capture may contain files sent over HTTP, SMTP, FTP, SMB, or other protocols. Extraction recovers those bytes and saves them for examination. The process links a file to a conversation, a time, and a source.

This note explains extraction methods and verification. It connects to [[Network-Session-Reconstruction]] for stream rebuilding and [[Network-Evidence]] for evidence handling.

> [!warning]+ Integrity rule
>
> Extracted files are derived evidence. Give each a unique name and hash. Record the source capture, tool, version, and settings. Never treat an extracted file as the original evidence.

## Fundamentals

### Sources of files

Common sources include:

- HTTP responses and uploads.
- Email attachments in SMTP.
- FTP data connections.
- SMB file operations.
- TFTP and other simple transfers.
- Raw payloads in unusual protocols.

### Two extraction approaches

Protocol-aware extraction uses headers and commands to find file boundaries. An HTTP response has a content length. A MIME attachment has boundaries. A FTP transfer has a control command naming the file.

Signature-based carving scans bytes for file signatures. A signature (magic bytes) is a byte pattern at the start of a file. Carving works when protocol metadata is missing. It may produce incomplete or incorrect files.

### A simple example

An HTTP response has a content type of a portable document format and a body. Extraction saves the body to a file. The analyst verifies the file signature and computes a hash. The hash and the source packet time are recorded.

## Technical Internals

### Extraction workflow

The diagram below shows the extraction process.

```mermaid
flowchart TD
  A["Select conversation"] --> B["Reassemble stream"]
  B --> C{"Protocol metadata available"}
  C -->|Yes| D["Use protocol boundaries"]
  C -->|No| E["Carve by signature"]
  D --> F["Write derived file"]
  E --> F
  F --> G["Verify signature and size"]
  G --> H["Compute hash and record source"]
```

Metadata-based extraction is more reliable. Signature carving is a fallback. Both produce derived evidence.

### HTTP objects

An HTTP response includes headers that describe the body. Content-Type suggests the type. Content-Length gives the size. Transfer-Encoding may use chunks. Extraction tools follow these fields to find the body. A response may be compressed. Decompression produces another derived file.

### MIME attachments

Email messages use MIME boundaries. An attachment is encoded, often in base64. Extraction decodes the part and writes bytes. The file name may come from a Content-Disposition header. That name is a claim from the message and may be misleading.

### FTP and SMB files

FTP file bytes appear on a data connection. The file name appears on the control connection. SMB file bytes appear in write operations. Extraction links the name to the bytes by time and connection. See [[FTP-Analysis]] and [[SMB-Analysis]].

### File signatures

A signature is a short byte pattern that identifies a file type. Analysts verify extracted files by checking the first bytes. A name alone is not proof of type. A mismatch suggests a wrong boundary or a renamed file.

### Hash and provenance

Every extracted file should be hashed. The record includes the file name, hash, size, source capture, conversation identifier, timestamp range, tool name, version, and settings. This provenance lets a reviewer trace the file back to the packets.

### Encryption limits

Encrypted transfers cannot be extracted as plaintext. The bytes may be saved as ciphertext, but they cannot be identified by signature. The report states that content was unavailable. See [[Encrypted-Traffic-Analysis]].

## Forensic Analysis

### Observing extraction results

The analyst records what was extracted and how. A successful extraction has a verified signature and a plausible size. A failed extraction may be truncated or incomplete.

### Artifacts and conclusions

Artifacts include extracted files and extraction logs. Supported conclusions concern observed bytes. Unsupported conclusions concern authorship or intent.

Supported: a file with a given hash was extracted from a conversation at a time. Unsupported: a named person sent it.

### Alternative explanations

A file may be a legitimate document or malicious content. A name may be genuine or forged. A carved file may be complete or partial. Alternatives are listed.

### Reliability and limitations

Extraction is limited by capture completeness, encryption, protocol complexity, and tool accuracy. Gaps produce incomplete files. The report states these limits.

### Correlation

Extracted files correlate with endpoint evidence. A hash can be compared with a file on disk. A name can be matched with a log. A time can be matched with a user session. See [[Network-Intrusion-Investigation]].

## Practical Implementation

This section uses a prepared capture. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to extract HTTP objects with TShark and verify them with Python. Dependencies are TShark, Scapy, and Python 3.

### Command example

```bash
tshark -r prepared_lab_capture.pcap --export-objects http,extracted_objects
```

The command exports HTTP objects into a directory. The directory must exist or be created first. It writes derived files. The original capture is unchanged.

### Python verification

```python
import hashlib
import os

folder = "extracted_objects"
for name in sorted(os.listdir(folder)):
    path = os.path.join(folder, name)
    if not os.path.isfile(path):
        continue
    data = open(path, "rb").read()
    print(name, len(data), hashlib.sha256(data).hexdigest(), data[:8].hex())
```

The code prints file name, size, hash, and the first eight bytes. The first bytes help verify the file type. Exact values depend on the prepared capture.

### Base64 attachment example

```python
import base64
import hashlib

encoded = "JVBERi0xLjQK"
data = base64.b64decode(encoded + "==")
print(len(data), hashlib.sha256(data).hexdigest(), data[:8])
```

The string is a short illustrative fragment, not a complete file. In real work, decode the MIME part from a reassembled message. Do not treat this output as a recovered file.

### Error handling and integrity

Write output only to a working directory. Hash each file. Record the source conversation. Handle malformed encodings with error messages.

### Limitations

TShark export depends on dissector support. Encrypted objects are not recovered. Carving tools may produce false positives.

> [!note]+ Validation status
>
> Examples: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation

Automated pipelines extract objects, hash them, and compare hashes with known indicators. Results are leads. Provenance is stored for each object.

### Encrypted traffic

Encryption prevents extraction of readable files. Analysts state the limit. Metadata may still show transfer sizes and times.

### Cloud environments

Cloud transfers often use HTTPS. Extraction is not possible from encrypted capture. Provider logs and endpoint evidence become the sources.

### Anti-forensic considerations

Attackers may encrypt payloads or embed files in unusual protocols. Carving may still find signatures. Findings need corroboration.

### Large-scale processing

Large captures produce many objects. Index by hash and source conversation. Store objects in a controlled repository.

### Research and emerging techniques

Extraction tools evolve with protocols. Validate on synthetic captures with known files before case work.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Applied Examination Workflow

### Triage and prioritization

An investigation rarely starts with unlimited time. Triage decides what to examine first. For File Extraction from Captures, triage means identifying the records with the highest value. Recent records usually beat old ones. Records near a known event beat distant ones. Records with content beat summaries when content is needed.

The investigator writes down the triage order and the reason for it. This makes the work transparent. If time runs out, the report states which records were not examined. That statement prevents a reader from assuming full coverage. Triage also sets expectations for what the examination can deliver.

### First-hour actions

The first hour of an examination sets its quality. The investigator confirms authorization, records the evidence identifier, and verifies the hash. They make a working copy before opening anything. They write the questions they intend to answer. They also note the tools they plan to use.

For file extraction, first-hour actions may include checking format support and time coverage. A capture that cannot be read by the available tool must be handled with a different tool. A time range that does not cover the event changes the question. Finding these problems early saves time later.

### Scoping the data set

A broad data set slows analysis. The investigator narrows it with documented criteria. Criteria may include time range, addresses, protocols, or identifiers. Each criterion is recorded with its reason. Narrowing is not the same as ignoring. The report states what was excluded and why.

For File Extraction from Captures, scope may be narrowed to a specific conversation or window. The full evidence remains preserved. The working copy may be filtered into a smaller analytical file. That file is derived evidence with its own name and hash.

### Selecting a sampling method

When data is too large, sampling helps. A random sample gives a fair view of a population. A targeted sample focuses on a known area. Each method answers a different question. The investigator chooses the method that fits the question and records it.

Sampling has limits. A random sample may miss a rare event. A targeted sample cannot describe the whole population. The report states the method and the limit. A conclusion from a sample is stated as a statement about the sample, not about everything.

### Using detections as leads

Alerts and detections are leads, not findings. An alert may be a true positive, a false positive, or a mislabeled event. The investigator treats each alert as a question. They examine the underlying evidence before repeating the alert in a report.

For file extraction, a detection may point to a time, an address, or a protocol. The examiner checks that time against the capture coverage. They verify the address against configuration. They confirm that the protocol was decoded correctly. Only then does the alert become a supported observation.

### Building a timeline

Timeline work turns scattered observations into an ordered sequence. Every item is converted to Coordinated Universal Time. Timezone offsets and clock drift are recorded. Events from different sources are placed on one axis and compared.

For File Extraction from Captures, timeline items may include record times, field times, and derived times. Each item cites its source. A timeline that mixes sources without labels is hard to review. The investigator labels each row with the evidence identifier and the tool that produced it. Gaps in the timeline are marked, not hidden.

### Correlation with other sources

Correlation increases confidence. A finding in file extraction is compared with logs, endpoint evidence, and configuration. Agreement supports the finding. Disagreement is investigated. It may reveal a timezone error, a different capture point, or a transformation such as network address translation.

The investigator records each comparison and its result. A correlation table with columns for event, time, source, and status is useful. The table becomes part of the working notes. It also helps a reviewer follow the reasoning. A mismatch is recorded with the same care as a match.

### Avoiding tunnel vision

Tunnel vision occurs when an examiner focuses on one theory and stops looking. It is a common risk in investigations. The countermeasure is to write alternatives and test them. The examiner asks what evidence would disprove the current theory. If that evidence exists, the theory must change.

For File Extraction from Captures, tunnel vision may appear when a single artifact seems decisive. The examiner steps back and lists other explanations. They check whether the artifact could be normal activity. They check whether collection settings created it. This pause improves the finding.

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

Every examination of file extraction starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For File Extraction from Captures, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For file extraction, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For File Extraction from Captures, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from file extraction are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For file extraction, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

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

During an examination of file extraction, the evidence record changes often. New derived files appear. Tools produce output that may be kept. Times are corrected as more is learned. The investigator updates the record at each step rather than at the end. A record built from memory after the case is unreliable.

Each update names the item, the change, the reason, and the time. The original entry is never erased. A correction appears as a new line that refers to the old one. This practice keeps the history visible and lets a reviewer follow how the work developed.

### Reading tool labels critically

Analyzers assign labels to traffic. A label may come from a port number, a signature, or a heuristic. Each basis has a different strength. A port-based label is weak because any application can use any port. A signature-based label is stronger when the signature is specific. A heuristic label depends on its rules.

For File Extraction from Captures, a label should be checked against raw fields before it supports a finding. The analyst reads the relevant bytes and compares them with the tool's description. If they disagree, the raw fields win. The disagreement is recorded because it may reveal a new protocol or a tool bug.

### Explaining uncertainty plainly

Uncertainty should be written in ordinary words. A clear sentence says what is known and what is not. For example, the capture shows a connection, but the capture point limits what can be said about other segments. Another example, the timestamp comes from the sensor clock, and drift was not independently verified.

Plain statements are better than scores that look precise. A reader can judge a plain statement. A reader cannot easily judge an invented percentage. The report uses words such as supports, suggests, and does not distinguish between, each tied to specific evidence.

### Closing the case

The examination closes when the questions are answered or the evidence is exhausted. The investigator writes which questions remain open. They list the evidence that was not examined and the reason. They confirm that originals are preserved and that derived output is hashed and stored.

A closing checklist asks whether hashes were verified, times were normalized, tools were recorded, alternatives were listed, and limits were stated. A yes to each question means the work is ready for review. The case record is then archived under access control.

## Summary

File extraction recovers transferred objects from captures. Prefer protocol metadata over signature carving. Verify each file and hash it. Record provenance and treat every extracted object as derived evidence.

## References

- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [TShark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation. Accessed 2026-11-27.
- [RFC 2045, MIME Part One](https://www.rfc-editor.org/rfc/rfc2045) — IETF. 1996. Accessed 2026-11-27.
- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. 2022. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy Project. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
