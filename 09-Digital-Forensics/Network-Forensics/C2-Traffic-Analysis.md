---
title: C2 Traffic Analysis
aliases:
  - Command and Control Traffic Analysis
  - Beaconing Analysis
tags:
  - digital-forensics
  - network-forensics
  - intrusion
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Forensics
difficulty: advanced
---

# C2 Traffic Analysis

> [!info]+ Key idea
>
> Command and control traffic is communication between an compromised host and an operator. It often shows periodic connections, rare destinations, and distinctive fingerprints. Indicators are leads, not proof, and need corroboration.

## Introduction

Command and control, often shortened to C2, is the channel an attacker uses to direct a compromised system. Network evidence can reveal that channel through timing, destinations, and metadata. Content is often encrypted, so analysis relies on behavior.

This note explains C2 patterns and analysis. It connects to [[Network-Anomaly-Detection]] for detection, [[DNS-Tunneling-Indicators]] for a covert variant, and [[HTTPS-and-TLS-Analysis]] for fingerprints.

> [!warning]+ Indicator rule
>
> A periodic connection does not prove command and control. Software update checks and health monitors behave similarly. List alternatives and seek corroboration.

## Fundamentals

### What C2 traffic does

C2 lets an operator send instructions and receive results. A compromised host may contact a remote server at intervals. It may send small status messages and receive commands. The traffic may use web protocols, DNS, or custom protocols.

### Common patterns

- Regular intervals called beacons.
- Small, consistent request and response sizes.
- Rare or newly registered destinations.
- Unusual ports or protocols.
- Long-lived connections.
- Use of common services to blend in.

### Beaconing

A beacon is a periodic check-in. The interval may be fixed or include jitter. Jitter is random variation that makes the pattern less regular. An analyst measures intervals and looks for clusters.

### A simple example

A host contacts one external address every ten minutes. Each exchange is small. The destination is not seen elsewhere. The analyst records the pattern as a lead. They check DNS logs and endpoint processes before calling it C2.

## Technical Internals

### C2 workflow in network evidence

The diagram below shows how a beacon appears over time.

```mermaid
sequenceDiagram
  participant H as Compromised host
  participant S as Remote server
  H->>S: Check-in at t0
  S->>H: Small response
  H->>S: Check-in at t0 plus interval
  S->>H: Command
  H->>S: Result at next interval
```

The diagram shows small exchanges at intervals. The content may be encrypted. Timing and size remain visible.

### Timing analysis

An analyst collects connection start times for one destination. They compute intervals. A narrow distribution suggests automation. A wide distribution may be human activity or jitter. Retransmissions and failed attempts distort intervals.

### Destination analysis

Analysts check whether a destination is rare, new, or unrelated to business activity. They compare with DNS logs and threat intelligence. A match with intelligence is a lead. A lack of match does not prove benign activity.

### Fingerprints

TLS and HTTP fingerprints can link a client to known tooling. JA3 and similar fingerprints are hashes of handshake fields. A match is a lead because applications can change fingerprints and attackers can mimic them. See [[HTTPS-and-TLS-Analysis]].

### Protocol choices

C2 may use HTTP, TLS, DNS, ICMP, or social platforms. Using common protocols helps traffic blend in. The analyst looks for deviations within the protocol, such as odd headers or unusual paths.

### Encryption limits

Encryption hides commands and results. Metadata still shows endpoints, timing, and sizes. The report states that content was unavailable. Attribution needs endpoint evidence.

## Forensic Analysis

### Observing C2 indicators

Observations include connection times, intervals, sizes, destinations, and fingerprints. Each observation is recorded with its source. Tools may label traffic as suspicious. The label is a lead.

### Artifacts and conclusions

Artifacts include periodic connections and rare destinations. Supported conclusions concern observed patterns. Unsupported conclusions concern malicious intent.

Supported: a host contacted one address every ten minutes with small exchanges. Unsupported: the host was under attacker control. Corroboration is needed.

### Alternative explanations

Update checks, monitoring agents, and software telemetry produce regular traffic. The investigator lists these alternatives and looks for distinguishing details such as destination ownership and process identity.

### Reliability and limitations

C2 analysis is limited by encryption, coverage, and false positives. Capture gaps break interval analysis. The report states limits.

### Correlation

C2 indicators correlate with DNS logs, process lists, and endpoint telemetry. A destination can be matched with a resolved name. A process can be matched with a connection. See [[Network-Intrusion-Investigation]].

## Practical Implementation

This section uses a prepared capture. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to measure connection intervals per destination. Dependencies are Scapy and Python 3.

### Complete code

```python
from collections import defaultdict
from scapy.all import IP, TCP, PcapReader

starts = defaultdict(list)
with PcapReader("prepared_lab_capture.pcap") as reader:
    for pkt in reader:
        if IP in pkt and TCP in pkt and (pkt[TCP].flags & 0x02):
            key = (pkt[IP].src, pkt[IP].dst, int(pkt[TCP].dport))
            starts[key].append(float(pkt.time))

for key in sorted(starts):
    times = sorted(starts[key])
    gaps = [round(b - a, 2) for a, b in zip(times, times[1:])]
    if len(times) >= 3:
        print(key, "count", len(times), "gaps", gaps[:10])
```

The code groups SYN times by destination and prints intervals. A narrow interval range is a lead. Retransmitted SYNs can distort results. The output depends on the prepared capture.

### Command-line alternative

```bash
tshark -r prepared_lab_capture.pcap -Y "tls.handshake.extensions_server_name" -T fields -e frame.time_epoch -e tls.handshake.extensions_server_name
```

The command lists server names with times from TLS handshakes. It reads only.

### Error handling and integrity

Missing handshakes create gaps. Keep derived output separate. Hash output kept as evidence.

### Limitations

The code does not detect jitter statistically. It does not decrypt content. Use it for triage only.

> [!note]+ Validation status
>
> Examples: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation

Automated systems score destinations by interval regularity and rarity. They compare fingerprints with indicator lists. Scores rank leads for review. Rule versions are recorded.

### Encrypted traffic

C2 often uses encryption. Metadata remains. The analyst states what is hidden. See [[Encrypted-Traffic-Analysis]].

### Cloud environments

C2 may use cloud services as relays. Provider logs may hold the only useful records. Investigators document provider coverage.

### Anti-forensic considerations

Jitter, common services, and encryption reduce visibility. Absence of a pattern does not prove absence of C2. The report states this.

### Large-scale processing

Large environments use indexes by destination and time. Analysts query rare destinations first. Sampling is documented.

### Research and emerging techniques

C2 techniques change. Investigators update indicators and cite current sources.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Validation and Documentation

### Defining the question

Good work starts with a clear question. For C2 Traffic Analysis, the question might be whether an event occurred, when it occurred, or how it occurred. A vague question produces a vague answer. The investigator writes the question down and refines it as evidence arrives.

Questions change during an examination. A new artifact may suggest a better question. The investigator records the change and the reason. This record shows that the analysis followed the evidence rather than a fixed story.

### Selecting tools

Tools are chosen for the question, not for habit. A protocol analyzer suits content questions. A flow collector suits scope questions. A script suits repeatable counts. The investigator states why each tool was chosen and what it cannot do.

For command and control traffic, tool selection also depends on format support. A tool that cannot read the capture version will fail. A tool that cannot decode the protocol will show raw bytes. Testing on a prepared sample avoids surprises during the examination.

### Tool validation

Every tool used on command and control traffic must be validated before it supports a finding. Validation means testing the tool against data with known properties. A prepared capture with documented contents is ideal. The investigator checks that the tool reports the expected fields and counts. If the tool fails, the result is not used.

Validation also covers versions. A bug fix can change how a tool decodes a protocol. The report records the exact version. If another examiner uses a different version, any difference in output must be explained. Validation is repeated when a tool is upgraded.

### Recording the environment

Results depend on the analysis environment. The operating system, library versions, locale, and timezone settings can affect output. A timestamp printed without a timezone depends on the local setting. A text decoder may change characters based on locale.

The investigator records the environment once at the start of the examination. The record includes the operating system version, tool versions, and timezone. If the environment changes, a new record is made. This detail is small but it prevents confusion later.

### Chain of custody for derived evidence

Original evidence and derived evidence are handled differently. The original capture or record is preserved. A working copy carries the analysis. Derived items, such as exported text or extracted files, are new evidence. They need their own identifier, source, collector, time, method, and hash.

For C2 Traffic Analysis, derived evidence may include a conversation list, a field export, or a report table. Each item records which working copy produced it and with which tool. This link lets a reviewer trace a finding back to the source. Without the link, the finding stands alone and is easy to challenge.

### Reproducible workflow

A reproducible workflow has stages. The first stage inventories and hashes the evidence. The second stage decodes and extracts structured data. The third stage applies analysis rules. The fourth stage writes findings. Each stage writes to a new location and never overwrites an earlier stage.

Automation helps at each stage. A script can compute hashes, list protocols, and record times. Automation must fail safely. If a hash mismatch occurs, the workflow stops. If a file is missing, the workflow reports the gap. A workflow that continues after an error can produce misleading results.

### Handling large volumes

Volume is a practical constraint. A large capture may take hours to process. The investigator estimates size and time before starting. Processing is done in stages so that partial results remain useful. A failure in a late stage does not destroy earlier work.

When volume is high, sampling may be needed. Sampling must be described. A random sample supports different statements than a targeted sample. The report names the method and its limits. A sampled result never supports a claim about everything that was not sampled.

### Maintaining objectivity

Objectivity is a discipline. The examiner updates a hypothesis when evidence changes. They look for evidence that contradicts their first idea. They record both supporting and contradicting observations. A report that contains only supporting evidence is a warning sign.

For command and control traffic, objectivity is helped by written questions and recorded filters. When a filter changes, the reason is written. When a conclusion changes, the new evidence is named. This record shows how the thinking developed.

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

For C2 Traffic Analysis, a correction may change a time or a count. The evidence still supports the rest of the finding if the underlying data is sound. A transparent correction builds trust. A hidden correction destroys it.

### Archiving the case

At the end, evidence and records are archived together. The archive includes the original, the working copies, derived evidence, notes, scripts, and the final report. Each item has an identifier and a hash. Access to the archive is controlled and logged.

Retention follows policy and law. Some records must be kept for years. Others may be disposed of when the case ends. Disposal is recorded. Nothing is deleted without authorization.

### Common pitfalls and when to stop

Students repeat a few errors. They treat a tool label as a verified fact. They ignore timezone differences. They assume that missing data means no activity. They conflate a capture filter with a display filter. They report an address as a person. Each pitfall has a fix: verify labels, normalize times, state coverage, use the correct filter, and separate addresses from identities.

An examination ends when the questions are answered or the evidence is exhausted. Continuing after the evidence runs out leads to speculation. The report states which questions remain open and why. An open question with a clear reason is a valid outcome.

<!-- DEEP_PRACTICE_BLOCK -->

## Deep Practice Notes

### How to frame the examination

Every examination of command and control traffic starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For C2 Traffic Analysis, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For command and control traffic, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For C2 Traffic Analysis, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from command and control traffic are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For command and control traffic, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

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

During an examination of command and control traffic, the evidence record changes often. New derived files appear. Tools produce output that may be kept. Times are corrected as more is learned. The investigator updates the record at each step rather than at the end. A record built from memory after the case is unreliable.

Each update names the item, the change, the reason, and the time. The original entry is never erased. A correction appears as a new line that refers to the old one. This practice keeps the history visible and lets a reviewer follow how the work developed.

### Reading tool labels critically

Analyzers assign labels to traffic. A label may come from a port number, a signature, or a heuristic. Each basis has a different strength. A port-based label is weak because any application can use any port. A signature-based label is stronger when the signature is specific. A heuristic label depends on its rules.

For C2 Traffic Analysis, a label should be checked against raw fields before it supports a finding. The analyst reads the relevant bytes and compares them with the tool's description. If they disagree, the raw fields win. The disagreement is recorded because it may reveal a new protocol or a tool bug.

### Explaining uncertainty plainly

Uncertainty should be written in ordinary words. A clear sentence says what is known and what is not. For example, the capture shows a connection, but the capture point limits what can be said about other segments. Another example, the timestamp comes from the sensor clock, and drift was not independently verified.

Plain statements are better than scores that look precise. A reader can judge a plain statement. A reader cannot easily judge an invented percentage. The report uses words such as supports, suggests, and does not distinguish between, each tied to specific evidence.

### Closing the case

The examination closes when the questions are answered or the evidence is exhausted. The investigator writes which questions remain open. They list the evidence that was not examined and the reason. They confirm that originals are preserved and that derived output is hashed and stored.

A closing checklist asks whether hashes were verified, times were normalized, tools were recorded, alternatives were listed, and limits were stated. A yes to each question means the work is ready for review. The case record is then archived under access control.

## Summary

C2 analysis looks for periodic, rare, and distinctive communication. Measure intervals and inspect metadata. Treat indicators as leads and corroborate with endpoint evidence. State encryption and coverage limits.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [NIST SP 800-61 Revision 2, Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST. 2012. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy Project. Accessed 2026-11-27.
- [RFC 8446, The Transport Layer Security Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF. 2018. Accessed 2026-11-27.
- [JA3 fingerprinting project](https://github.com/salesforce/ja3) — Salesforce. Accessed 2026-11-27.
