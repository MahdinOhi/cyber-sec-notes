---
title: SMB Analysis
aliases:
  - Server Message Block Analysis
  - SMB Forensics
tags:
  - digital-forensics
  - network-forensics
  - protocol
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Forensics
difficulty: advanced
---

# SMB Analysis

> [!info]+ Key idea
>
> SMB carries file and printer sharing, authentication, and remote administration. Modern SMB is often encrypted or signed. Analysis focuses on session setup, share access, and file operations, with content claims limited by encryption.

## Introduction

Server Message Block is a protocol for shared files, printers, and named pipes. It runs over TCP port 445 in modern networks and over NetBIOS on port 139 in older ones. SMB is important in investigations of lateral movement and file access.

This note explains SMB versions and analysis. It connects to [[TCP-Analysis]] for transport, [[Network-Intrusion-Investigation]] for lateral movement, and [[File-Extraction-from-Captures]] for transfers.

> [!warning]+ Access rule
>
> SMB carries sensitive file data. Analyze only authorized traffic. Redact user names and file paths in reports where possible.

## Fundamentals

### What SMB does

SMB lets a client access resources on a server. The client negotiates a dialect, authenticates, connects to a share, and performs file operations. Common operations include create, read, write, and close.

### Versions

- SMB version 1 is old and insecure.
- SMB version 2 improved efficiency and security.
- SMB version 3 added encryption and better authentication.

A capture may show a negotiated dialect. The version affects what is visible.

### Ports

Port 445 carries SMB directly over TCP. Port 139 carries SMB over NetBIOS. Modern networks use port 445. The port alone does not prove the protocol.

### Common operations

| Operation | Purpose |
|---|---|
| Negotiate | Select a dialect |
| Session Setup | Authenticate the user |
| Tree Connect | Access a share |
| Create | Open or create a file |
| Read | Read file bytes |
| Write | Write file bytes |
| Close | Close a file |

### A simple example

A capture shows a negotiate request, a session setup, a tree connect to a share, and a create operation for a file. The analyst records the user name and path. They do not claim that a person performed the action without endpoint evidence.

## Technical Internals

### Session flow

The diagram below shows a typical SMB flow.

```mermaid
sequenceDiagram
  participant C as Client
  participant S as Server
  C->>S: Negotiate dialect
  S->>C: Selected dialect
  C->>S: Session Setup with authentication
  S->>C: Session established
  C->>S: Tree Connect to share
  S->>C: Share handle
  C->>S: Create file
  C->>S: Read or Write
  S->>C: Data or status
  C->>S: Close
```

Authentication may use NTLM or Kerberos. NTLM exchanges are visible in some versions. Kerberos uses tickets that are not easily read. SMB version 3 may encrypt the rest of the session.

### Authentication metadata

Session setup may include a user name, domain, and authentication method. These values are claims from the exchange. A successful status code supports that the session was accepted. It does not identify a person.

### Share and path information

Tree connect names a share. Create and read operations include file names or identifiers. Paths may be visible before encryption. They are useful for lateral movement analysis.

### Encryption and signing

SMB version 3 supports encryption. When enabled, file content and many commands are hidden. Signing protects integrity but does not hide content. The analyst checks whether encryption was negotiated before claiming content knowledge.

### Named pipes and remote administration

SMB carries named pipes used for remote administration. Tools for remote execution may use these pipes. A pattern of session setup, tree connect to administrative shares, and file writes can indicate lateral movement. Indicators need corroboration.

### NetBIOS layer

Older SMB over port 139 includes NetBIOS session service headers. Analysts decode that layer before SMB. Modern SMB over port 445 does not use it.

## Forensic Analysis

### Observing SMB evidence

Observations include dialects, user names, share names, file paths, and operation status. Tools decode SMB when not encrypted. The analyst records the negotiated version.

### Artifacts and conclusions

Artifacts include sessions, share connections, and file operations. Supported conclusions concern observed operations. Unsupported conclusions concern authorship or content when encrypted.

Supported: a session connected to a share and opened a named file. Unsupported: a named person opened it, or the file contents are known.

### Alternative explanations

Administrative share access may be normal maintenance or lateral movement. A file write may be a software update or malware. Alternatives are listed.

### Reliability and limitations

SMB analysis is limited by encryption, capture point, and version differences. Missing packets hide operations. The report states limits.

### Correlation

SMB observations correlate with Windows event logs and endpoint evidence. A session setup can be matched with a logon event. A file operation can be matched with file system metadata. See [[Network-Intrusion-Investigation]].

## Practical Implementation

This section uses a prepared capture. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to list SMB commands and share names. Dependencies are TShark and Scapy.

### Command example

```bash
tshark -r prepared_lab_capture.pcap -Y "smb2" -T fields -e frame.time_epoch -e smb2.cmd -e smb2.user_name -e smb2.tree
```

The command prints SMB version 2 fields. Field names depend on the dissector version and may differ for SMB version 1.

### Python extraction

```python
from collections import Counter
from scapy.all import TCP, Raw, PcapReader

# Count payload sizes on SMB port as a coarse activity indicator
sizes = Counter()
with PcapReader("prepared_lab_capture.pcap") as reader:
    for pkt in reader:
        if TCP in pkt and (pkt[TCP].dport == 445 or pkt[TCP].sport == 445) and Raw in pkt:
            sizes[len(bytes(pkt[Raw].load))] += 1
print("records", sum(sizes.values()))
for size in sorted(sizes)[:20]:
    print(size, sizes[size])
```

The code counts payload sizes on port 445. It does not decode SMB commands. It is a coarse first pass for a lab capture.

### Error handling and integrity

Encrypted SMB yields no readable commands. Malformed packets may raise errors. Keep derived output separate. Hash output kept as evidence.

### Limitations

The parser does not decode SMB fields. Use TShark or a dedicated analyzer for command detail.

> [!note]+ Validation status
>
> Examples: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation

Automated tools list sessions, shares, and file operations. They flag administrative share access and unusual user names. Flags are leads.

### Encrypted traffic

SMB version 3 encryption hides content. Metadata remains. The report states what was hidden. See [[Encrypted-Traffic-Analysis]].

### Cloud environments

Cloud file services use different protocols. Investigators adapt methods to the observed traffic. Provider logs may be needed.

### Anti-forensic considerations

Attackers use SMB for lateral movement. They may encrypt sessions. They may use administrative shares. Indicators need endpoint corroboration.

### Large-scale processing

Large captures are indexed by user and share. Analysts query specific sessions. Sampling is documented.

### Research and emerging techniques

SMB specifications are maintained by Microsoft. Check current documentation for field meanings.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Applied Examination Workflow

### Triage and prioritization

An investigation rarely starts with unlimited time. Triage decides what to examine first. For SMB Analysis, triage means identifying the records with the highest value. Recent records usually beat old ones. Records near a known event beat distant ones. Records with content beat summaries when content is needed.

The investigator writes down the triage order and the reason for it. This makes the work transparent. If time runs out, the report states which records were not examined. That statement prevents a reader from assuming full coverage. Triage also sets expectations for what the examination can deliver.

### First-hour actions

The first hour of an examination sets its quality. The investigator confirms authorization, records the evidence identifier, and verifies the hash. They make a working copy before opening anything. They write the questions they intend to answer. They also note the tools they plan to use.

For SMB analysis, first-hour actions may include checking format support and time coverage. A capture that cannot be read by the available tool must be handled with a different tool. A time range that does not cover the event changes the question. Finding these problems early saves time later.

### Scoping the data set

A broad data set slows analysis. The investigator narrows it with documented criteria. Criteria may include time range, addresses, protocols, or identifiers. Each criterion is recorded with its reason. Narrowing is not the same as ignoring. The report states what was excluded and why.

For SMB Analysis, scope may be narrowed to a specific conversation or window. The full evidence remains preserved. The working copy may be filtered into a smaller analytical file. That file is derived evidence with its own name and hash.

### Selecting a sampling method

When data is too large, sampling helps. A random sample gives a fair view of a population. A targeted sample focuses on a known area. Each method answers a different question. The investigator chooses the method that fits the question and records it.

Sampling has limits. A random sample may miss a rare event. A targeted sample cannot describe the whole population. The report states the method and the limit. A conclusion from a sample is stated as a statement about the sample, not about everything.

### Using detections as leads

Alerts and detections are leads, not findings. An alert may be a true positive, a false positive, or a mislabeled event. The investigator treats each alert as a question. They examine the underlying evidence before repeating the alert in a report.

For SMB analysis, a detection may point to a time, an address, or a protocol. The examiner checks that time against the capture coverage. They verify the address against configuration. They confirm that the protocol was decoded correctly. Only then does the alert become a supported observation.

### Building a timeline

Timeline work turns scattered observations into an ordered sequence. Every item is converted to Coordinated Universal Time. Timezone offsets and clock drift are recorded. Events from different sources are placed on one axis and compared.

For SMB Analysis, timeline items may include record times, field times, and derived times. Each item cites its source. A timeline that mixes sources without labels is hard to review. The investigator labels each row with the evidence identifier and the tool that produced it. Gaps in the timeline are marked, not hidden.

### Correlation with other sources

Correlation increases confidence. A finding in SMB analysis is compared with logs, endpoint evidence, and configuration. Agreement supports the finding. Disagreement is investigated. It may reveal a timezone error, a different capture point, or a transformation such as network address translation.

The investigator records each comparison and its result. A correlation table with columns for event, time, source, and status is useful. The table becomes part of the working notes. It also helps a reviewer follow the reasoning. A mismatch is recorded with the same care as a match.

### Avoiding tunnel vision

Tunnel vision occurs when an examiner focuses on one theory and stops looking. It is a common risk in investigations. The countermeasure is to write alternatives and test them. The examiner asks what evidence would disprove the current theory. If that evidence exists, the theory must change.

For SMB Analysis, tunnel vision may appear when a single artifact seems decisive. The examiner steps back and lists other explanations. They check whether the artifact could be normal activity. They check whether collection settings created it. This pause improves the finding.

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

Every examination of SMB analysis starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For SMB Analysis, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For SMB analysis, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For SMB Analysis, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from SMB analysis are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For SMB analysis, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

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

During an examination of SMB analysis, the evidence record changes often. New derived files appear. Tools produce output that may be kept. Times are corrected as more is learned. The investigator updates the record at each step rather than at the end. A record built from memory after the case is unreliable.

Each update names the item, the change, the reason, and the time. The original entry is never erased. A correction appears as a new line that refers to the old one. This practice keeps the history visible and lets a reviewer follow how the work developed.

### Reading tool labels critically

Analyzers assign labels to traffic. A label may come from a port number, a signature, or a heuristic. Each basis has a different strength. A port-based label is weak because any application can use any port. A signature-based label is stronger when the signature is specific. A heuristic label depends on its rules.

For SMB Analysis, a label should be checked against raw fields before it supports a finding. The analyst reads the relevant bytes and compares them with the tool's description. If they disagree, the raw fields win. The disagreement is recorded because it may reveal a new protocol or a tool bug.

### Explaining uncertainty plainly

Uncertainty should be written in ordinary words. A clear sentence says what is known and what is not. For example, the capture shows a connection, but the capture point limits what can be said about other segments. Another example, the timestamp comes from the sensor clock, and drift was not independently verified.

Plain statements are better than scores that look precise. A reader can judge a plain statement. A reader cannot easily judge an invented percentage. The report uses words such as supports, suggests, and does not distinguish between, each tied to specific evidence.

### Closing the case

The examination closes when the questions are answered or the evidence is exhausted. The investigator writes which questions remain open. They list the evidence that was not examined and the reason. They confirm that originals are preserved and that derived output is hashed and stored.

A closing checklist asks whether hashes were verified, times were normalized, tools were recorded, alternatives were listed, and limits were stated. A yes to each question means the work is ready for review. The case record is then archived under access control.

## Summary

SMB carries file sharing and remote administration. Read the negotiated version first. Analyze sessions, shares, and operations within visibility limits. Correlate with Windows logs and endpoint evidence before attributing actions.

## References

- [MS-SMB2 specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-smb2/) — Microsoft. Accessed 2026-11-27.
- [RFC 1001, NetBIOS over TCP/IP](https://www.rfc-editor.org/rfc/rfc1001) — IETF. 1987. Accessed 2026-11-27.
- [RFC 1002, NetBIOS over TCP/IP Implementation](https://www.rfc-editor.org/rfc/rfc1002) — IETF. 1987. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy Project. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
