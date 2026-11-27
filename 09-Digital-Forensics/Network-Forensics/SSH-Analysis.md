---
title: SSH Analysis
aliases:
  - Secure Shell Analysis
  - SSH Forensics
tags:
  - digital-forensics
  - network-forensics
  - protocol
  - encryption
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Forensics
difficulty: advanced
---

# SSH Analysis

> [!info]+ Key idea
>
> SSH encrypts remote sessions, so commands and output are hidden in a network capture. Analysis relies on version banners, handshake metadata, connection patterns, and correlation with endpoint logs.

## Introduction

Secure Shell provides encrypted remote login and command execution. It also carries file transfer through SFTP and port forwarding. For an investigator, SSH is a challenge. Payload is hidden, but metadata and behavior remain.

This note explains SSH handshake features and analysis methods. It connects to [[Encrypted-Traffic-Analysis]] for general limits and [[Network-Intrusion-Investigation]] for lateral movement.

> [!warning]+ Content limit
>
> Do not claim to know commands or output from an SSH capture. Correlation with endpoint logs is needed for that.

## Fundamentals

### What SSH provides

SSH provides:

- Encrypted communication.
- Server authentication through host keys.
- User authentication through passwords or keys.
- Remote command execution and shell access.
- Tunneling and port forwarding.

### Protocol versions

SSH version 2 is the current protocol. SSH version 1 is obsolete and insecure. A version 1 banner in traffic is an old system or a misconfigured service.

### Visible elements

| Element | Visibility |
|---|---|
| Version banner | Plain text at session start |
| Key exchange method | Plain text during negotiation |
| Server host key type | Plain text during exchange |
| Authentication | Encrypted |
| Commands | Encrypted |
| Session duration | Visible from packet timing |
| Byte counts | Visible from lengths |

### A simple example

A capture shows a TCP connection to port 22 and a banner reading `SSH-2.0-...`. The analyst reports that an SSH client connected to a server. They cannot read the commands. An authentication log on the server is needed for that.

## Technical Internals

### Session flow

The diagram below shows the SSH session phases.

```mermaid
flowchart TD
  A["TCP connection"] --> B["Version banner exchange"]
  B --> C["Key exchange negotiation"]
  C --> D["Host key verification"]
  D --> E["Encrypted authentication"]
  E --> F["Encrypted session channel"]
  F --> G["Connection teardown"]
```

Only phases A through D are visible in detail. After key exchange, payload is encrypted. Session duration and packet sizes remain visible.

### Version banners

The client and server exchange identification strings. These strings often include software name and version. They are claims and may be changed. A banner helps identify implementations but does not prove them.

### Key exchange and algorithms

The parties negotiate key exchange, encryption, and message authentication algorithms. The list is visible in the handshake. Weak algorithms may indicate an old client. Algorithm lists can also act as a fingerprint.

### Host keys

The server presents a host key. The key type and size may be visible. The client should verify it against a known hosts store. A change in host key may indicate a man-in-the-middle or a legitimate rebuild. The report lists both.

### SFTP and forwarding

SFTP runs as a subsystem over SSH. Port forwarding carries other protocols through the encrypted channel. A capture shows one SSH connection with unusual volume or duration. The analyst cannot see the forwarded protocol.

### Packet sizes and timing

Encrypted SSH packets have visible lengths. Interactive sessions show small packets with irregular timing. File transfers show large packets. Beaconing tools may show regular small packets. These features are leads, not proof.

## Forensic Analysis

### Observing SSH evidence

Observations include banners, algorithm lists, connection times, packet sizes, and volumes. Tools decode the handshake. After that, only metadata remains.

### Artifacts and conclusions

Artifacts include connection attempts and session metadata. Supported conclusions concern endpoints and visibility. Unsupported conclusions concern commands.

Supported: a connection with an SSH banner was observed at a time. Unsupported: a specific command was run. Server audit logs are needed.

### Alternative explanations

A long session may be an administrative task or a tunnel. A failed handshake may be a version mismatch or an attack. A host key change may be a rebuild or an interception. Alternatives are listed.

### Reliability and limitations

SSH analysis is limited by encryption. Capture point and coverage matter. Attribution needs endpoint and authentication logs. The report states limits.

### Correlation

SSH connections correlate with authentication logs and process evidence. A login time can be matched with a server log. A source address can be matched with a user session. See [[Network-Timeline-Analysis]].

## Practical Implementation

This section uses a prepared capture. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to extract SSH banners and count connections. Dependencies are TShark and Scapy.

### Command example

```bash
tshark -r prepared_lab_capture.pcap -Y "ssh" -T fields -e frame.time_epoch -e ip.src -e ip.dst -e ssh.protocol
```

The command prints SSH protocol strings. Field names depend on the dissector version.

### Python banner extraction

```python
from scapy.all import TCP, Raw, PcapReader

banners = []
with PcapReader("prepared_lab_capture.pcap") as reader:
    for pkt in reader:
        if TCP in pkt and Raw in pkt:
            data = bytes(pkt[Raw].load)
            if data.startswith(b"SSH-"):
                banners.append((float(pkt.time), data.split(b"\r\n", 1)[0].decode("ascii", "replace")))
for row in banners[:20]:
    print(row)
```

The code detects version banners by the `SSH-` prefix. It prints the banner line. No credentials or commands are present in a banner.

### Error handling and integrity

Banners may be split across packets. Handle partial data safely. Keep derived output separate. Hash output kept as evidence.

### Limitations

The parser cannot read commands or results. It does not decode key exchange in detail. Use server logs for content.

> [!note]+ Validation status
>
> Examples: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation

Automated tools list SSH connections and flag unusual sources or durations. Flags are leads. Correlation with authentication logs is essential.

### Encrypted traffic limits

SSH is designed to hide content. Network evidence is limited to metadata. The analyst states this clearly. See [[Encrypted-Traffic-Analysis]].

### Cloud environments

Cloud SSH access may go through a bastion host. Provider logs record sessions. Investigators use those logs for attribution.

### Anti-forensic considerations

Attackers use SSH for lateral movement and tunneling. They may use port forwarding to hide protocols. Indicators need corroboration.

### Large-scale processing

Large captures are indexed by address and time. Analysts query specific sessions. Sampling is documented.

### Research and emerging techniques

SSH algorithms change. Check current specifications when interpreting negotiation fields.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Validation and Documentation

### Defining the question

Good work starts with a clear question. For SSH Analysis, the question might be whether an event occurred, when it occurred, or how it occurred. A vague question produces a vague answer. The investigator writes the question down and refines it as evidence arrives.

Questions change during an examination. A new artifact may suggest a better question. The investigator records the change and the reason. This record shows that the analysis followed the evidence rather than a fixed story.

### Selecting tools

Tools are chosen for the question, not for habit. A protocol analyzer suits content questions. A flow collector suits scope questions. A script suits repeatable counts. The investigator states why each tool was chosen and what it cannot do.

For SSH analysis, tool selection also depends on format support. A tool that cannot read the capture version will fail. A tool that cannot decode the protocol will show raw bytes. Testing on a prepared sample avoids surprises during the examination.

### Tool validation

Every tool used on SSH analysis must be validated before it supports a finding. Validation means testing the tool against data with known properties. A prepared capture with documented contents is ideal. The investigator checks that the tool reports the expected fields and counts. If the tool fails, the result is not used.

Validation also covers versions. A bug fix can change how a tool decodes a protocol. The report records the exact version. If another examiner uses a different version, any difference in output must be explained. Validation is repeated when a tool is upgraded.

### Recording the environment

Results depend on the analysis environment. The operating system, library versions, locale, and timezone settings can affect output. A timestamp printed without a timezone depends on the local setting. A text decoder may change characters based on locale.

The investigator records the environment once at the start of the examination. The record includes the operating system version, tool versions, and timezone. If the environment changes, a new record is made. This detail is small but it prevents confusion later.

### Chain of custody for derived evidence

Original evidence and derived evidence are handled differently. The original capture or record is preserved. A working copy carries the analysis. Derived items, such as exported text or extracted files, are new evidence. They need their own identifier, source, collector, time, method, and hash.

For SSH Analysis, derived evidence may include a conversation list, a field export, or a report table. Each item records which working copy produced it and with which tool. This link lets a reviewer trace a finding back to the source. Without the link, the finding stands alone and is easy to challenge.

### Reproducible workflow

A reproducible workflow has stages. The first stage inventories and hashes the evidence. The second stage decodes and extracts structured data. The third stage applies analysis rules. The fourth stage writes findings. Each stage writes to a new location and never overwrites an earlier stage.

Automation helps at each stage. A script can compute hashes, list protocols, and record times. Automation must fail safely. If a hash mismatch occurs, the workflow stops. If a file is missing, the workflow reports the gap. A workflow that continues after an error can produce misleading results.

### Handling large volumes

Volume is a practical constraint. A large capture may take hours to process. The investigator estimates size and time before starting. Processing is done in stages so that partial results remain useful. A failure in a late stage does not destroy earlier work.

When volume is high, sampling may be needed. Sampling must be described. A random sample supports different statements than a targeted sample. The report names the method and its limits. A sampled result never supports a claim about everything that was not sampled.

### Maintaining objectivity

Objectivity is a discipline. The examiner updates a hypothesis when evidence changes. They look for evidence that contradicts their first idea. They record both supporting and contradicting observations. A report that contains only supporting evidence is a warning sign.

For SSH analysis, objectivity is helped by written questions and recorded filters. When a filter changes, the reason is written. When a conclusion changes, the new evidence is named. This record shows how the thinking developed.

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

For SSH Analysis, a correction may change a time or a count. The evidence still supports the rest of the finding if the underlying data is sound. A transparent correction builds trust. A hidden correction destroys it.

### Archiving the case

At the end, evidence and records are archived together. The archive includes the original, the working copies, derived evidence, notes, scripts, and the final report. Each item has an identifier and a hash. Access to the archive is controlled and logged.

Retention follows policy and law. Some records must be kept for years. Others may be disposed of when the case ends. Disposal is recorded. Nothing is deleted without authorization.

### Common pitfalls and when to stop

Students repeat a few errors. They treat a tool label as a verified fact. They ignore timezone differences. They assume that missing data means no activity. They conflate a capture filter with a display filter. They report an address as a person. Each pitfall has a fix: verify labels, normalize times, state coverage, use the correct filter, and separate addresses from identities.

An examination ends when the questions are answered or the evidence is exhausted. Continuing after the evidence runs out leads to speculation. The report states which questions remain open and why. An open question with a clear reason is a valid outcome.

<!-- DEEP_PRACTICE_BLOCK -->

## Deep Practice Notes

### How to frame the examination

Every examination of SSH analysis starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For SSH Analysis, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For SSH analysis, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For SSH Analysis, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from SSH analysis are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For SSH analysis, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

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

During an examination of SSH analysis, the evidence record changes often. New derived files appear. Tools produce output that may be kept. Times are corrected as more is learned. The investigator updates the record at each step rather than at the end. A record built from memory after the case is unreliable.

Each update names the item, the change, the reason, and the time. The original entry is never erased. A correction appears as a new line that refers to the old one. This practice keeps the history visible and lets a reviewer follow how the work developed.

### Reading tool labels critically

Analyzers assign labels to traffic. A label may come from a port number, a signature, or a heuristic. Each basis has a different strength. A port-based label is weak because any application can use any port. A signature-based label is stronger when the signature is specific. A heuristic label depends on its rules.

For SSH Analysis, a label should be checked against raw fields before it supports a finding. The analyst reads the relevant bytes and compares them with the tool's description. If they disagree, the raw fields win. The disagreement is recorded because it may reveal a new protocol or a tool bug.

### Explaining uncertainty plainly

Uncertainty should be written in ordinary words. A clear sentence says what is known and what is not. For example, the capture shows a connection, but the capture point limits what can be said about other segments. Another example, the timestamp comes from the sensor clock, and drift was not independently verified.

Plain statements are better than scores that look precise. A reader can judge a plain statement. A reader cannot easily judge an invented percentage. The report uses words such as supports, suggests, and does not distinguish between, each tied to specific evidence.

### Closing the case

The examination closes when the questions are answered or the evidence is exhausted. The investigator writes which questions remain open. They list the evidence that was not examined and the reason. They confirm that originals are preserved and that derived output is hashed and stored.

A closing checklist asks whether hashes were verified, times were normalized, tools were recorded, alternatives were listed, and limits were stated. A yes to each question means the work is ready for review. The case record is then archived under access control.

## Summary

SSH hides commands and output. Analyze banners, algorithms, timing, and volume. Correlate with authentication and endpoint logs for content claims. State encryption limits in every finding.

## References

- [RFC 4251, The Secure Shell Protocol Architecture](https://www.rfc-editor.org/rfc/rfc4251) — IETF. 2006. Accessed 2026-11-27.
- [RFC 4253, The Secure Shell Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253) — IETF. 2006. Accessed 2026-11-27.
- [RFC 4254, The Secure Shell Connection Protocol](https://www.rfc-editor.org/rfc/rfc4254) — IETF. 2006. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy Project. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
