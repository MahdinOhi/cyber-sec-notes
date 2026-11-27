---
title: Full Packet Capture
aliases:
  - Full Packet Capture Strategy
  - FPC
tags:
  - digital-forensics
  - network-forensics
  - capture
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Forensics
difficulty: intermediate
---

# Full Packet Capture

> [!info]+ Key idea
>
> Full packet capture stores packet payloads as well as headers. It gives the richest network evidence but costs storage and raises privacy concerns. Good capture strategy balances coverage, retention, and protection of the recorded data.

## Introduction

Full packet capture means recording complete frames, including payload, for a defined period. It differs from flow capture, which records only conversation summaries. Full capture can recover files, read messages, and reveal application details. It also produces large files and captures sensitive content.

This note explains when full capture is worth the cost and how to manage it. It connects to [[Packet-Capture]] for the mechanics of capture, to [[Flow-Records]] for the cheaper alternative, and to [[File-Extraction-from-Captures]] for payload recovery.

> [!warning]+ Privacy and scope rule
>
> Full capture can record personal data. Capture only within documented authorization. Restrict access to the stored files and define retention. For learning, use prepared captures or isolated lab networks.

## Fundamentals

### Definition

A full packet capture stores the entire frame up to the configured snapshot length. When the snapshot length is large enough to include all payload, the capture is called full. The term is relative. A capture with a 128-byte snapshot length is not full, even though the tool calls it a capture.

Full capture answers content questions. It can show the body of an email, the content of a web page, or the bytes of a transferred file. It can also show protocol fields that flow records omit.

### When to use full capture

Full capture is most useful when:

- Content matters, such as recovering a file or message.
- An incident is active and the window is short.
- A high-value segment needs deep monitoring.
- Flow records have identified a window worth inspecting.

It is less useful for long-term scope analysis. A flow record can show months of traffic in a small file. A full capture of the same period may be impossible to keep.

### Comparison with flow capture

| Attribute | Full capture | Flow capture |
|---|---|---|
| Payload | Yes | No |
| Storage cost | High | Low |
| Retention | Days | Months |
| Content questions | Yes | No |
| Scope questions | Yes, but costly | Yes |
| Privacy exposure | High | Lower |

The two are complements. Many organizations keep flows for months and full capture for days. Investigators use flows to find a window, then hope the capture still exists for that window. See [[NetFlow]] and [[IPFIX]].

### A simple example

An analyst sees a spike in outbound traffic in flow records. The spike occurred yesterday. The organization keeps full capture for seven days. The analyst retrieves the capture for that hour and finds a large upload to an unfamiliar address. Without full capture, they would know only the volume and destination.

## Technical Internals

### Capture architecture

A full capture system has sensors, storage, and indexes. Sensors record frames at chosen points. Storage holds the capture files. An index records which files cover which times and addresses. The index lets an investigator find the right file without opening every file.

The diagram below shows the architecture and the retrieval path.

```mermaid
flowchart TD
  A["Sensors at chosen points"] --> B["Capture writer"]
  B --> C["Sealed capture files"]
  C --> D["Hash and inventory store"]
  C --> E["Time and address index"]
  E --> F["Query by time or endpoint"]
  F --> G["Retrieve relevant capture"]
  G --> H["Analyze verified working copy"]
```

The index is not evidence. It is a tool for finding evidence. Its entries should match the sealed files. An index that is out of date can send an investigator to the wrong file. The investigator verifies the file hash after retrieval.

### Storage planning

Storage size depends on traffic rate and retention. A simple estimate multiplies average bytes per second by the number of seconds retained. The result should include space for indexes and overhead. A system that fills up stops capturing.

Compression reduces size but costs processor time. Some formats support compression natively. Others compress the file after capture. Compression must not change the evidence. The original file and the compressed copy need separate hashes.

### Snapshot length and full capture

A full capture needs a snapshot length equal to or greater than the link's maximum frame size. If the value is too small, payload is cut. The investigator reads both captured length and original length in the file. When they differ often, the capture is not full.

Some links add encapsulation headers. The snapshot length must cover those too. A capture of a virtual network may include outer headers that reduce the space available for payload. Testing on a lab link confirms the setting.

### Retention and rotation

Capture files rotate by time or size. A new file starts at a fixed interval, such as one hour. Rotation limits the size of each file and makes retrieval easier. Each file is sealed and hashed at rotation.

Retention decides how long files stay. A short retention saves space but loses evidence quickly. A long retention helps investigations but raises privacy and cost. The policy is written down and applied consistently.

### Integrity and access control

Full capture files hold sensitive content. Access is limited to authorized personnel. Each access is logged with user, time, and purpose. Files are stored on a controlled system. Copies are made through a documented process and verified by hash.

Encryption at rest protects stored files. Encryption must not prevent authorized analysis. Keys are managed separately from the data. A lost key can make evidence unreadable.

## Forensic Analysis

### Observing coverage

The first question is coverage. Which segments were recorded, and for which times? The investigator reads the index and confirms the files exist. They check that the event time falls inside a captured window.

If the window is missing, the analysis must rely on other evidence. A missing window is stated in the report. The investigator does not assume that the capture system worked perfectly.

### Artifacts and recovery

Full captures contain headers and payload. Common artifacts include complete conversations, transferred files, email messages, and protocol handshakes. Recovery depends on the protocol and on whether the bytes were recorded.

Encrypted payload can still be recovered as bytes, but it cannot be read. The investigator labels recovered objects with their source and hash. Each object is derived evidence. See [[File-Extraction-from-Captures]].

### Supported and unsupported conclusions

A full capture supports statements about recorded packets. It can show a specific request and response. It can show the bytes of a file transfer. It cannot show traffic that never reached the sensor.

A common mistake is to treat a full capture as complete. The capture covers a point and a window. Anything outside those bounds is unseen. The report states the point and the window.

### Alternative explanations

A large transfer may be legitimate or malicious. A short connection may be a failure or a beacon. A strange protocol may be a new application. The investigator lists alternatives and checks which evidence distinguishes them.

### Reliability and limitations

Full capture is limited by sensor placement, drop counts, snapshot length, and retention. Encryption hides content. Network address translation changes addresses. Privacy rules may restrict how much content can be examined. Each limit belongs in the report.

### Correlation

Full capture becomes stronger with flows and logs. Flows show whether the window is representative. Logs provide user context. DNS logs map names to addresses. Endpoint evidence links a process to a connection. See [[Network-Intrusion-Investigation]].

## Practical Implementation

This section uses prepared captures only. It shows how to check whether a capture contains payload and how to list conversations. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to verify capture completeness by comparing captured length with original length. Dependencies are Scapy and Python 3. Install Scapy with pip.

```bash
python3 -m pip install scapy
```

### Complete code

```python
from scapy.all import PcapReader

path = "prepared_lab_capture.pcap"
truncated = 0
total = 0
with PcapReader(path) as reader:
    for pkt in reader:
        total += 1
        if getattr(pkt, "wirelen", 0) > len(bytes(pkt)):
            truncated += 1
print("total", total)
print("truncated", truncated)
```

`PcapReader` streams the file. `wirelen` is the original frame length recorded in the capture. `len(bytes(pkt))` is the captured length. When the original is larger, the frame was truncated. The code reads only and prints counts.

### Using TShark to confirm

```bash
tshark -r prepared_lab_capture.pcap -q -z io,stat,0
```

The command prints input-output statistics for the whole file. It reads only. Expected output includes frame counts and byte counts. Exact values depend on the prepared capture.

### Error handling and integrity

A missing file or an unreadable format causes an error. Record the error and continue with another copy if needed. Never write derived output into the evidence directory. Use a separate working path and label the output.

### Limitations

The Python check may misread some link types. It does not decode protocols. The TShark statistics depend on dissectors. Both tools describe the file, not the network.

> [!note]+ Validation status
>
> Commands and Python example: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation

Automated systems seal, hash, and index each capture file. They verify storage capacity and alert on failures. They apply retention rules and log deletions. Automation removes routine work but needs monitoring.

### Privacy controls

Full capture raises privacy issues. Controls include narrow scope, short retention, access limits, and content redaction in reports. An investigator examines only what the question requires. Report excerpts are limited to relevant material.

### Encrypted traffic

Encryption reduces the value of payload. Full capture still provides metadata and handshake details. The investigator states what is hidden. They avoid claims about content that cannot be read.

### Cloud environments

Cloud full capture uses virtual taps and provider tools. Duration and scope may be limited. Virtual networks change endpoints quickly. Provider logs become important for attribution and retention.

### Anti-forensic considerations

An adversary may flood a link to fill storage. They may encrypt traffic to reduce content value. They may use protocols the sensor cannot decode. These behaviors create indicators and increase the chance of gaps.

### Large-scale processing

Large systems use distributed sensors and central indexes. Analysts query the index first. Retrieval copies the relevant file to a working area. The copy is verified by hash before analysis.

### Research and emerging techniques

Capture systems adapt to new link speeds and protocols. Higher speeds need faster storage. New encapsulation changes frame layout. Test tools on synthetic captures before case work.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Validation and Documentation

### Defining the question

Good work starts with a clear question. For Full Packet Capture, the question might be whether an event occurred, when it occurred, or how it occurred. A vague question produces a vague answer. The investigator writes the question down and refines it as evidence arrives.

Questions change during an examination. A new artifact may suggest a better question. The investigator records the change and the reason. This record shows that the analysis followed the evidence rather than a fixed story.

### Selecting tools

Tools are chosen for the question, not for habit. A protocol analyzer suits content questions. A flow collector suits scope questions. A script suits repeatable counts. The investigator states why each tool was chosen and what it cannot do.

For full packet capture, tool selection also depends on format support. A tool that cannot read the capture version will fail. A tool that cannot decode the protocol will show raw bytes. Testing on a prepared sample avoids surprises during the examination.

### Tool validation

Every tool used on full packet capture must be validated before it supports a finding. Validation means testing the tool against data with known properties. A prepared capture with documented contents is ideal. The investigator checks that the tool reports the expected fields and counts. If the tool fails, the result is not used.

Validation also covers versions. A bug fix can change how a tool decodes a protocol. The report records the exact version. If another examiner uses a different version, any difference in output must be explained. Validation is repeated when a tool is upgraded.

### Recording the environment

Results depend on the analysis environment. The operating system, library versions, locale, and timezone settings can affect output. A timestamp printed without a timezone depends on the local setting. A text decoder may change characters based on locale.

The investigator records the environment once at the start of the examination. The record includes the operating system version, tool versions, and timezone. If the environment changes, a new record is made. This detail is small but it prevents confusion later.

### Chain of custody for derived evidence

Original evidence and derived evidence are handled differently. The original capture or record is preserved. A working copy carries the analysis. Derived items, such as exported text or extracted files, are new evidence. They need their own identifier, source, collector, time, method, and hash.

For Full Packet Capture, derived evidence may include a conversation list, a field export, or a report table. Each item records which working copy produced it and with which tool. This link lets a reviewer trace a finding back to the source. Without the link, the finding stands alone and is easy to challenge.

### Reproducible workflow

A reproducible workflow has stages. The first stage inventories and hashes the evidence. The second stage decodes and extracts structured data. The third stage applies analysis rules. The fourth stage writes findings. Each stage writes to a new location and never overwrites an earlier stage.

Automation helps at each stage. A script can compute hashes, list protocols, and record times. Automation must fail safely. If a hash mismatch occurs, the workflow stops. If a file is missing, the workflow reports the gap. A workflow that continues after an error can produce misleading results.

### Handling large volumes

Volume is a practical constraint. A large capture may take hours to process. The investigator estimates size and time before starting. Processing is done in stages so that partial results remain useful. A failure in a late stage does not destroy earlier work.

When volume is high, sampling may be needed. Sampling must be described. A random sample supports different statements than a targeted sample. The report names the method and its limits. A sampled result never supports a claim about everything that was not sampled.

### Maintaining objectivity

Objectivity is a discipline. The examiner updates a hypothesis when evidence changes. They look for evidence that contradicts their first idea. They record both supporting and contradicting observations. A report that contains only supporting evidence is a warning sign.

For full packet capture, objectivity is helped by written questions and recorded filters. When a filter changes, the reason is written. When a conclusion changes, the new evidence is named. This record shows how the thinking developed.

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

For Full Packet Capture, a correction may change a time or a count. The evidence still supports the rest of the finding if the underlying data is sound. A transparent correction builds trust. A hidden correction destroys it.

### Archiving the case

At the end, evidence and records are archived together. The archive includes the original, the working copies, derived evidence, notes, scripts, and the final report. Each item has an identifier and a hash. Access to the archive is controlled and logged.

Retention follows policy and law. Some records must be kept for years. Others may be disposed of when the case ends. Disposal is recorded. Nothing is deleted without authorization.

### Common pitfalls and when to stop

Students repeat a few errors. They treat a tool label as a verified fact. They ignore timezone differences. They assume that missing data means no activity. They conflate a capture filter with a display filter. They report an address as a person. Each pitfall has a fix: verify labels, normalize times, state coverage, use the correct filter, and separate addresses from identities.

An examination ends when the questions are answered or the evidence is exhausted. Continuing after the evidence runs out leads to speculation. The report states which questions remain open and why. An open question with a clear reason is a valid outcome.

<!-- DEEP_PRACTICE_BLOCK -->

## Deep Practice Notes

### How to frame the examination

Every examination of full packet capture starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For Full Packet Capture, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For full packet capture, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For Full Packet Capture, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from full packet capture are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For full packet capture, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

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

Full packet capture stores payload and gives the richest evidence. It costs storage and raises privacy concerns. Strategy defines where to capture, how long to retain, and who may access the data. Preserve the original, verify hashes, and analyze working copies.

## References

- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) — The Tcpdump Group. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy Project. Accessed 2026-11-27.
- [RFC 793, Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF. 1981. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [RFC 7011, IP Flow Information Export (IPFIX) Protocol](https://www.rfc-editor.org/rfc/rfc7011) — IETF. Accessed 2026-11-27.
- [SWGDE Best Practices](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
