---
title: SMTP Analysis
aliases:
  - Simple Mail Transfer Protocol Analysis
  - Email Traffic Forensics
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

# SMTP Analysis

> [!info]+ Key idea
>
> SMTP carries email between servers. In plain SMTP, commands, headers, and message bodies are readable. Analysts extract addresses, subjects, and attachments, while remembering that encryption often hides this detail.

## Introduction

The Simple Mail Transfer Protocol moves email between mail servers and from clients to servers. A capture of plain SMTP can show the conversation, the message headers, and the body. That makes it useful for investigating phishing and data leakage.

This note explains SMTP commands and MIME content. It connects to [[TCP-Analysis]] for transport, [[File-Extraction-from-Captures]] for attachments, and [[Data-Exfiltration-Indicators]] for large messages.

> [!warning]+ Privacy rule
>
> Email content is sensitive. Examine only material relevant to authorized scope. Redact addresses and content in reports where possible.

## Fundamentals

### What SMTP does

SMTP uses a client-server conversation over TCP. The client sends commands. The server replies with status codes. A message is transferred after the envelope is agreed.

### Ports

Port 25 is the traditional server-to-server port. Port 587 is used for message submission with authentication. Port 465 is used for implicit TLS in many deployments. The port alone does not prove the protocol.

### Common commands

| Command | Purpose |
|---|---|
| EHLO or HELO | Greeting and capability request |
| MAIL FROM | Sender envelope address |
| RCPT TO | Recipient envelope address |
| DATA | Start of message content |
| QUIT | End of session |
| STARTTLS | Upgrade to TLS |

### Message structure

A message has headers and a body. Headers include From, To, Subject, Date, and Message-ID. MIME (Multipurpose Internet Mail Extensions) defines how attachments and multiple parts are encoded. Base64 is a common encoding for binary attachments.

### A simple example

A capture shows EHLO, MAIL FROM, RCPT TO, and DATA. The message has a Subject and a text body. The analyst records the envelope addresses and subject. They do not claim the sender address is genuine; SMTP envelope addresses can be forged.

## Technical Internals

### Session flow

The diagram below shows a basic SMTP transfer.

```mermaid
sequenceDiagram
  participant C as Client
  participant S as Server
  C->>S: TCP SYN and 220 greeting
  C->>S: EHLO client
  S->>C: 250 capabilities
  C->>S: MAIL FROM sender
  C->>S: RCPT TO recipient
  C->>S: DATA
  S->>C: 354 continue
  C->>S: Headers and body
  C->>S: Dot on its own line
  S->>C: 250 queued
  C->>S: QUIT
```

The dot on its own line ends the message. A reassembled stream is needed to read the full body. See [[Network-Session-Reconstruction]].

### Envelope versus headers

The envelope addresses come from MAIL FROM and RCPT TO commands. The From and To headers are part of the message. They may differ. The envelope is used for delivery. The headers are displayed to the user. An analyst records both and does not treat them as the same.

### Status codes

Codes beginning with 2 mean success. Codes beginning with 3 mean the server needs more input. Codes beginning with 4 mean a temporary failure. Codes beginning with 5 mean a permanent failure. A sequence of failures may indicate a bad address or an attack.

### MIME and attachments

MIME divides a message into parts. Each part has a content type and encoding. Attachments are often base64 encoded. An analyst decodes base64 to recover the original bytes. The result is derived evidence and needs its own hash.

### STARTTLS and encryption

STARTTLS upgrades a plain connection to TLS. Before the upgrade, commands and responses are readable. After the upgrade, the message is hidden. A capture may show the envelope but not the body. Implicit TLS on port 465 hides everything from the start.

### Authentication

SMTP authentication may use a login mechanism. Credentials can be encoded but not encrypted on a plain connection. Analysts must not reproduce credentials in reports. Redaction is required.

## Forensic Analysis

### Observing SMTP evidence

Observations include commands, responses, envelope addresses, headers, and body content. Tools decode the stream. The analyst records which parts were visible.

### Artifacts and conclusions

Artifacts include messages, attachments, and session details. Supported conclusions concern observed messages. Unsupported conclusions concern authorship.

Supported: a message with a given subject was sent from one envelope address to another. Unsupported: the named person wrote it. Addresses can be forged.

### Alternative explanations

A forged From header may be spam or a legitimate mailing list. A large attachment may be a report or stolen data. A failed delivery may be a typo or a blocked sender. Alternatives are listed.

### Reliability and limitations

SMTP analysis is limited by encryption, capture point, truncation, and forged headers. The report states what was visible and what was hidden.

### Correlation

SMTP observations correlate with mail server logs and endpoint evidence. A message identifier can be matched with a log. A time can be matched with a user session. See [[Data-Exfiltration-Indicators]].

## Practical Implementation

This section uses a prepared capture. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to extract envelope addresses and subjects from a prepared capture. Dependencies are TShark and Python.

### Command example

```bash
tshark -r prepared_lab_capture.pcap -Y "smtp" -T fields -e frame.time_epoch -e smtp.cmd.command -e smtp.req.parameter -e smtp.response.code
```

The command prints SMTP commands and responses. Field names depend on the dissector version.

### Python extraction from a reassembled text file

```python
import re

with open("reassembled_smtp_stream.txt", encoding="utf-8", errors="replace") as fh:
    text = fh.read()

senders = re.findall(r"(?im)^MAIL FROM:\s*<([^>]*)>", text)
recipients = re.findall(r"(?im)^RCPT TO:\s*<([^>]*)>", text)
subjects = re.findall(r"(?im)^Subject:\s*(.*)$", text)

print("senders", sorted(set(senders)))
print("recipients", sorted(set(recipients)))
print("subjects", sorted(set(subjects)))
```

The code reads a reassembled stream and extracts envelope addresses and subjects with regular expressions. It does not decode MIME. The input file is derived evidence from a prepared capture.

### Error handling and integrity

Regular expressions may miss folded headers. Encrypted streams cannot be parsed. Keep derived output separate. Hash any output kept as evidence.

### Limitations

The parser does not reassemble TCP streams. It does not decode attachments. Use a full analyzer for case work.

> [!note]+ Validation status
>
> Examples: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation

Automated extraction builds lists of senders, recipients, and attachments. It flags unusual volume or external destinations. Flags are leads.

### Encrypted email

STARTTLS and implicit TLS hide message content. Metadata such as endpoints and timing remains. The report states that content was unavailable.

### Cloud environments

Cloud mail providers use proprietary transports. Provider logs become the main source. Investigators map provider fields to standard concepts.

### Anti-forensic considerations

Attackers forge headers and use encryption. They may send data in attachments. Analysis states these limits.

### Large-scale processing

Large mail captures use indexes by address and time. Analysts query specific senders. Sampling is documented.

### Research and emerging techniques

Mail transports change. Validate parsers on synthetic messages. Cite current specifications.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Forensic Practice and Reporting

### Defining scope and authorization

Before any work on SMTP analysis, the investigator defines the scope. The scope states which systems, networks, and time ranges are in question. It states who authorized the work. It also states what is out of scope. A clear scope protects the investigation and the people affected by it. Work that goes beyond scope can taint the evidence and weaken the case.

For SMTP Analysis, scope affects which records are collected and how they are read. The investigator writes the scope before opening any evidence. If new evidence appears during the examination, the scope is updated in writing. The update records who approved it and when. Scope is a living document, not a form completed once and forgotten. A narrow scope may need to widen when an incident spreads. A wide scope may need to narrow when privacy concerns appear. Both changes are recorded.

### Preserving the original

The original evidence stays intact. The investigator computes a hash on it and stores the result. A working copy is made from the original. All analysis happens on that copy. Extracted files, exported text, and generated reports are derived evidence. Each gets its own identifier and hash.

This rule is easy to state and easy to break. Graphical tools may write settings into a file. Scripts may write output into the evidence directory. The investigator prevents this by using read-only mounts and separate output paths. Every tool that touches evidence is recorded with its version. A matching hash supports integrity. It does not prove authenticity or correct collection.

### Evidence handling in practice

Handling evidence is a sequence of small decisions. Each decision should leave a record. When a file is copied, the copy gets a new name and a new hash entry. When a tool opens a file, the tool name and time are noted. When a result is saved, the source file is listed. These habits build a trail that a reviewer can follow.

For SMTP Analysis, handling also includes protecting the context. A capture file without its collection notes is only a stream of bytes. The notes explain where it came from and what it covers. Keep the notes with the file. If the notes are separate, record the link between them.

### Observation, interpretation, assumption

A finding has three parts. Observation is what the tool showed. Interpretation is what the observation means. Assumption is what must be true for the interpretation to hold. The report keeps these parts separate.

Consider SMTP Analysis. An observation might be a field value, a count, or a timestamp. The interpretation explains the event that produced it. The assumption may concern clock accuracy, capture coverage, or device configuration. If the assumption fails, the interpretation changes. Stating the assumption lets the reader judge the finding for themselves. A finding that blends all three parts is hard to defend.

### Alternative explanations

A single observation rarely proves one explanation. The investigator asks what else could produce the same evidence. For SMTP analysis, common alternatives include misconfiguration, normal background activity, and collection error. Each alternative is listed with the evidence that would support or reject it. This habit reduces confirmation bias.

Listing alternatives is not a sign of weakness. It shows that the examiner considered the evidence fairly. A conclusion that survives several alternatives is stronger than one that ignores them. The report states which alternatives were ruled out and which remain open.

### Time normalization in practice

Time work is a source of frequent error. Every timestamp is converted to Coordinated Universal Time before comparison. The original value and the converted value are both kept. The conversion records the timezone offset used. Clock drift between sensors is estimated from shared events and recorded as a range.

For SMTP analysis, a wrong time conversion can reorder events and change the story. The investigator checks timezone markers on each source. A source without a marker is treated as uncertain. The report states that uncertainty rather than guessing.

### Working with incomplete evidence

Evidence is rarely complete. Packets are dropped, logs roll over, and captures end early. The investigator describes what is missing before drawing conclusions. An absence in the available evidence is not proof of absence in the network.

When SMTP analysis has gaps, the report states the gap and its effect. If a window is missing, the report says which conclusions cannot be made. If a field is truncated, the report says which content could not be read. A clear gap protects the finding from challenge.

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

Every examination of SMTP analysis starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For SMTP Analysis, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For SMTP analysis, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For SMTP Analysis, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from SMTP analysis are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For SMTP analysis, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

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

During an examination of SMTP analysis, the evidence record changes often. New derived files appear. Tools produce output that may be kept. Times are corrected as more is learned. The investigator updates the record at each step rather than at the end. A record built from memory after the case is unreliable.

Each update names the item, the change, the reason, and the time. The original entry is never erased. A correction appears as a new line that refers to the old one. This practice keeps the history visible and lets a reviewer follow how the work developed.

### Reading tool labels critically

Analyzers assign labels to traffic. A label may come from a port number, a signature, or a heuristic. Each basis has a different strength. A port-based label is weak because any application can use any port. A signature-based label is stronger when the signature is specific. A heuristic label depends on its rules.

For SMTP Analysis, a label should be checked against raw fields before it supports a finding. The analyst reads the relevant bytes and compares them with the tool's description. If they disagree, the raw fields win. The disagreement is recorded because it may reveal a new protocol or a tool bug.

### Explaining uncertainty plainly

Uncertainty should be written in ordinary words. A clear sentence says what is known and what is not. For example, the capture shows a connection, but the capture point limits what can be said about other segments. Another example, the timestamp comes from the sensor clock, and drift was not independently verified.

Plain statements are better than scores that look precise. A reader can judge a plain statement. A reader cannot easily judge an invented percentage. The report uses words such as supports, suggests, and does not distinguish between, each tied to specific evidence.

### Closing the case

The examination closes when the questions are answered or the evidence is exhausted. The investigator writes which questions remain open. They list the evidence that was not examined and the reason. They confirm that originals are preserved and that derived output is hashed and stored.

A closing checklist asks whether hashes were verified, times were normalized, tools were recorded, alternatives were listed, and limits were stated. A yes to each question means the work is ready for review. The case record is then archived under access control.

## Summary

SMTP analysis reads commands, envelope addresses, headers, and bodies. Separate envelope from header addresses. Recognize STARTTLS limits and forged fields. Correlate with mail logs before attributing authorship.

## References

- [RFC 5321, Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — IETF. 2008. Accessed 2026-11-27.
- [RFC 5322, Internet Message Format](https://www.rfc-editor.org/rfc/rfc5322) — IETF. 2008. Accessed 2026-11-27.
- [RFC 3207, SMTP Service Extension for Secure SMTP over TLS](https://www.rfc-editor.org/rfc/rfc3207) — IETF. 2002. Accessed 2026-11-27.
- [RFC 2045, MIME Part One: Format of Internet Message Bodies](https://www.rfc-editor.org/rfc/rfc2045) — IETF. 1996. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
