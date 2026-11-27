---
title: Network Intrusion Investigation
aliases:
  - Network Intrusion Forensic Investigation
  - Network Incident Investigation
tags:
  - digital-forensics
  - network-forensics
  - investigation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Forensics
difficulty: advanced
---

# Network Intrusion Investigation

> [!info]+ Key idea
>
> A network intrusion investigation tests hypotheses against network evidence. It uses flows to find scope, captures to inspect content, and logs for context. Findings state what is supported and what remains unknown.

## Introduction

An intrusion investigation asks what happened, how, and how widely. Network evidence often provides the first clues. The investigator moves from triage to hypothesis testing and then to a documented conclusion.

This note describes the investigation workflow. It connects to [[Network-Evidence]] for sources, [[Network-Timeline-Analysis]] for sequencing, and [[C2-Traffic-Analysis]] for a common finding.

> [!warning]+ Authorization rule
>
> Investigate only within written scope. Network evidence can expose many users. Limit access and redact reports.

## Fundamentals

### Investigation questions

Common questions include:

- Did an unauthorized party access the network?
- Which systems were involved?
- How did access occur?
- What data moved?
- Is activity still ongoing?
- What evidence supports each answer?

### Phases

The investigation follows phases.

1. Scope and authorization.
2. Evidence identification and preservation.
3. Triage and prioritization.
4. Hypothesis development.
5. Testing against evidence.
6. Correlation with other sources.
7. Reporting with limits.

### Hypotheses

A hypothesis is a testable explanation. A weak hypothesis says an attack happened. A strong hypothesis names a time, source, destination, and behavior. The investigator tests the strong version.

### A simple example

An alert reports a suspicious outbound connection. The investigator checks flows and finds a series of connections to one address. They check capture for that window and see regular small transfers. They check DNS logs for the domain. They form a hypothesis of beaconing and test it against timing and payload metadata.

## Technical Internals

### Investigation workflow

The diagram below shows the phases and feedback loops.

```mermaid
flowchart TD
  A["Scope and authorize"] --> B["Preserve evidence"]
  B --> C["Triage with flows and alerts"]
  C --> D["Develop hypotheses"]
  D --> E["Test with captures and logs"]
  E --> F{"Evidence supports"}
  F -->|No| D
  F -->|Yes| G["Correlate across sources"]
  G --> H["Build timeline"]
  H --> I["Report findings and limits"]
```

The loop between hypothesis and testing is central. A hypothesis that fails is revised. The record shows how the conclusion emerged.

### Triage sources

Triage uses fast sources first. Flow records show scope. Alerts show candidate events. Firewall logs show allowed and denied connections. DNS logs show names. Capture is examined after the window is known.

### Attack stages in network evidence

Network evidence can show several stages.

- Reconnaissance appears as scanning and unusual queries.
- Initial access appears as a download or a suspicious login.
- Command and control appears as periodic connections.
- Lateral movement appears as internal connections and administrative protocols.
- Exfiltration appears as large outbound transfers.

These stages are a model, not a script. An investigation may start in the middle. The MITRE ATT&CK model is cited in the references of this note.

### Observable indicators

Indicators include unusual ports, rare destinations, high volume, regular intervals, malformed packets, and new protocols. Each indicator has alternatives. The investigator records both.

### Evidence preservation during response

An active incident creates pressure to act. Containment may change the network. The investigator records what was done and when. Evidence collected before containment is preserved. Changes after containment are documented as part of the timeline.

### Correlation methods

Correlation matches events by time, address, user, and identifier. Times must be normalized. Addresses must be interpreted with network address translation. User identity needs authentication logs. See [[DHCP-Analysis]] and [[Network-Timeline-Analysis]].

## Forensic Analysis

### Testing a hypothesis

Testing means looking for evidence that could disprove the hypothesis. An investigator checks capture coverage, clock accuracy, and alternative explanations. A hypothesis that survives testing is reported with its limits.

### Supported and unsupported conclusions

Supported: the capture shows regular connections to one external address. Unsupported: the connections were malicious command and control. Other evidence is needed for that.

### Alternative explanations

A periodic connection may be a health check or an update service. A scan may be authorized testing. A large upload may be a backup. The investigator lists alternatives and identifies distinguishing evidence.

### Reliability and limitations

Investigation conclusions depend on coverage and integrity. Missing capture windows create gaps. Encryption hides content. Network address translation weakens attribution. The report states these limits.

### Reporting

The report leads with findings and confidence. It lists evidence for each finding. It states alternatives and gaps. It avoids claims about intent unless evidence supports them.

## Practical Implementation

This section uses prepared evidence. The code is labeled NOT_TESTED.

### Objective and dependencies

The objective is to find periodic outbound connections in a prepared capture. Dependencies are TShark and Python 3.

### Command example

```bash
tshark -r prepared_lab_capture.pcap -Y "tcp.flags.syn == 1" -T fields -e frame.time_epoch -e ip.src -e ip.dst -e tcp.dstport
```

The command lists TCP SYN packets with times. These are connection attempts. Exact values depend on the prepared capture.

### Python interval analysis

```python
from collections import defaultdict
from scapy.all import IP, TCP, PcapReader

times = defaultdict(list)
with PcapReader("prepared_lab_capture.pcap") as reader:
    for pkt in reader:
        if IP in pkt and TCP in pkt and (pkt[TCP].flags & 0x02):
            key = (pkt[IP].src, pkt[IP].dst, int(pkt[TCP].dport))
            times[key].append(float(pkt.time))

for key in sorted(times):
    stamps = sorted(times[key])
    if len(stamps) > 2:
        gaps = [round(b - a, 2) for a, b in zip(stamps, stamps[1:])]
        print(key, len(stamps), gaps[:10])
```

The code groups SYN times by conversation and prints intervals. Regular intervals are a lead. Retransmitted SYNs may distort the result.

### Error handling and integrity

Missing handshakes and capture gaps affect intervals. Keep derived output separate. Hash any output kept as evidence.

### Limitations

The code does not identify beaconing by itself. It produces intervals for review. Use a full analyzer and correlation for findings.

> [!note]+ Validation status
>
> Examples: NOT_TESTED. Illustrative output only.

## Advanced Analysis

### Automation

Automated tools score connections by rarity, interval regularity, and volume. Scores rank leads. Analysts review the top leads. Thresholds are recorded.

### Encrypted traffic

Encryption hides content but not metadata. Beaconing analysis relies on timing and size. The report states that content was unavailable.

### Cloud environments

Cloud incidents involve provider logs and virtual networks. Investigators map provider fields to standard concepts. Coverage may be limited.

### Anti-forensic considerations

Attackers add jitter to intervals and use common services. Analysis accounts for this. A lack of regularity does not prove benign intent.

### Large-scale processing

Large incidents use indexes and parallel processing. Analysts query by indicator and time. Sampling is documented.

### Research and emerging techniques

Attack techniques change. Investigators update detection methods and cite current sources.

<!-- FORENSIC_PRACTICE_BLOCK -->

## Applied Examination Workflow

### Triage and prioritization

An investigation rarely starts with unlimited time. Triage decides what to examine first. For Network Intrusion Investigation, triage means identifying the records with the highest value. Recent records usually beat old ones. Records near a known event beat distant ones. Records with content beat summaries when content is needed.

The investigator writes down the triage order and the reason for it. This makes the work transparent. If time runs out, the report states which records were not examined. That statement prevents a reader from assuming full coverage. Triage also sets expectations for what the examination can deliver.

### First-hour actions

The first hour of an examination sets its quality. The investigator confirms authorization, records the evidence identifier, and verifies the hash. They make a working copy before opening anything. They write the questions they intend to answer. They also note the tools they plan to use.

For intrusion investigation, first-hour actions may include checking format support and time coverage. A capture that cannot be read by the available tool must be handled with a different tool. A time range that does not cover the event changes the question. Finding these problems early saves time later.

### Scoping the data set

A broad data set slows analysis. The investigator narrows it with documented criteria. Criteria may include time range, addresses, protocols, or identifiers. Each criterion is recorded with its reason. Narrowing is not the same as ignoring. The report states what was excluded and why.

For Network Intrusion Investigation, scope may be narrowed to a specific conversation or window. The full evidence remains preserved. The working copy may be filtered into a smaller analytical file. That file is derived evidence with its own name and hash.

### Selecting a sampling method

When data is too large, sampling helps. A random sample gives a fair view of a population. A targeted sample focuses on a known area. Each method answers a different question. The investigator chooses the method that fits the question and records it.

Sampling has limits. A random sample may miss a rare event. A targeted sample cannot describe the whole population. The report states the method and the limit. A conclusion from a sample is stated as a statement about the sample, not about everything.

### Using detections as leads

Alerts and detections are leads, not findings. An alert may be a true positive, a false positive, or a mislabeled event. The investigator treats each alert as a question. They examine the underlying evidence before repeating the alert in a report.

For intrusion investigation, a detection may point to a time, an address, or a protocol. The examiner checks that time against the capture coverage. They verify the address against configuration. They confirm that the protocol was decoded correctly. Only then does the alert become a supported observation.

### Building a timeline

Timeline work turns scattered observations into an ordered sequence. Every item is converted to Coordinated Universal Time. Timezone offsets and clock drift are recorded. Events from different sources are placed on one axis and compared.

For Network Intrusion Investigation, timeline items may include record times, field times, and derived times. Each item cites its source. A timeline that mixes sources without labels is hard to review. The investigator labels each row with the evidence identifier and the tool that produced it. Gaps in the timeline are marked, not hidden.

### Correlation with other sources

Correlation increases confidence. A finding in intrusion investigation is compared with logs, endpoint evidence, and configuration. Agreement supports the finding. Disagreement is investigated. It may reveal a timezone error, a different capture point, or a transformation such as network address translation.

The investigator records each comparison and its result. A correlation table with columns for event, time, source, and status is useful. The table becomes part of the working notes. It also helps a reviewer follow the reasoning. A mismatch is recorded with the same care as a match.

### Avoiding tunnel vision

Tunnel vision occurs when an examiner focuses on one theory and stops looking. It is a common risk in investigations. The countermeasure is to write alternatives and test them. The examiner asks what evidence would disprove the current theory. If that evidence exists, the theory must change.

For Network Intrusion Investigation, tunnel vision may appear when a single artifact seems decisive. The examiner steps back and lists other explanations. They check whether the artifact could be normal activity. They check whether collection settings created it. This pause improves the finding.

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

Every examination of intrusion investigation starts with a written frame. The frame states the question, the evidence in scope, the time window, and the authorized methods. It also states what is out of scope. A frame keeps the work focused when new evidence appears. If the frame changes, the change is written down with a time and a reason.

The frame controls which tools an analyst uses. A content question needs a protocol analyzer. A scope question needs flow records. A timing question needs timestamps from several sources. Choosing the tool after writing the frame reduces wasted effort and arbitrary filtering.

### Building an evidence inventory

An inventory lists every item of evidence with its identifier, source, collector, date, time, timezone, method, tool version, hash, verification status, storage location, and transfer history. For Network Intrusion Investigation, the inventory may include a capture file, a flow export, a log file, and derived outputs. Each item appears once with a unique identifier.

The inventory is updated whenever a new item is created. An extracted file, a field export, or a report table is a new item. It records the parent item from which it came. This parent-child link lets a reviewer trace any result back to the source evidence.

### Note-taking during examination

Working notes are written as the examination proceeds. Each note records the time, the tool, the command or filter, and the observed result. Notes are kept with the case record. Loose notes that are not filed break the chain of explanation.

A useful note format has three lines. The first line says what was done. The second says what the tool showed. The third says what the analyst thinks it means. This format keeps observation and interpretation separate from the start. It also makes writing the final report much easier.

### Verifying tool output

Tool output is not automatically correct. A dissector may label a protocol by port alone. A parser may drop malformed records. A filter may use a field name that does not exist. The analyst verifies output with a second method when the result matters.

For intrusion investigation, verification may mean reading raw fields after using a decoded view. It may mean repeating a count with a different tool. It may mean checking that a timestamp matches the source record. Verification is recorded. A result that cannot be verified is labeled as tentative.

### Working with time carefully

Time is the most common source of error in network work. Each source has a clock and a timezone. A packet timestamp comes from the sensor. A log timestamp comes from the device. A flow timestamp comes from the exporter. These clocks may disagree.

The analyst writes down the timezone of each source. They convert every time to Coordinated Universal Time and keep the original value. They estimate drift from events seen by more than one source. The estimate is written as a range. A conclusion that depends on a one-second difference must be checked against that range.

### Recognizing gaps

A gap is a period or source with no evidence. Gaps arise from retention limits, sensor outages, filters, sampling, and encryption. The analyst lists gaps early. A gap changes which questions can be answered.

For Network Intrusion Investigation, a gap may mean that a connection cannot be confirmed or that a time cannot be compared. The report states the gap and its effect. An analyst must never fill a gap with an assumption and then present the result as evidence.

### Choosing between competing explanations

Most observations support more than one explanation. The investigator writes at least two explanations for each important observation. They then look for evidence that would separate them. If no separating evidence exists, the finding stays narrow.

This practice is not hesitation. It is how an examiner avoids confirmation bias. A conclusion that survives several alternatives is stronger. A conclusion that ignores them is fragile.

### Quantifying without false precision

Counts and rates are useful. They should be reported with their basis. A count of packets is a count of recorded packets, not of all packets on the wire. A rate depends on the time window chosen. The analyst states the window and any sampling.

Percentages and scores can suggest false precision. A statistical score from a simple script is a ranking aid. It is not a measured probability. The report describes what the score means and what it does not mean.

### Correlation in practice

Correlation compares events across sources. The analyst builds a table with columns for event, source, original time, normalized time, and status. Events from intrusion investigation are placed beside events from logs and endpoints. A match is recorded with the fields that matched. A mismatch is recorded with the reason it could not be resolved.

Correlation is strongest when independent sources agree. It is weakest when one source is derived from another. An analyst checks whether two records are truly independent before treating agreement as confirmation.

### Encryption and what it changes

Encryption removes content from view. It does not remove communication. Addresses, timing, and sizes remain. Handshake fields may remain. The analyst states which fields were visible and which were hidden.

For intrusion investigation, encryption may mean that a key question cannot be answered from network evidence. The report says so. Endpoint evidence or provider logs may fill part of the gap. Any such source is named with its own limits.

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

During an examination of intrusion investigation, the evidence record changes often. New derived files appear. Tools produce output that may be kept. Times are corrected as more is learned. The investigator updates the record at each step rather than at the end. A record built from memory after the case is unreliable.

Each update names the item, the change, the reason, and the time. The original entry is never erased. A correction appears as a new line that refers to the old one. This practice keeps the history visible and lets a reviewer follow how the work developed.

### Reading tool labels critically

Analyzers assign labels to traffic. A label may come from a port number, a signature, or a heuristic. Each basis has a different strength. A port-based label is weak because any application can use any port. A signature-based label is stronger when the signature is specific. A heuristic label depends on its rules.

For Network Intrusion Investigation, a label should be checked against raw fields before it supports a finding. The analyst reads the relevant bytes and compares them with the tool's description. If they disagree, the raw fields win. The disagreement is recorded because it may reveal a new protocol or a tool bug.

### Explaining uncertainty plainly

Uncertainty should be written in ordinary words. A clear sentence says what is known and what is not. For example, the capture shows a connection, but the capture point limits what can be said about other segments. Another example, the timestamp comes from the sensor clock, and drift was not independently verified.

Plain statements are better than scores that look precise. A reader can judge a plain statement. A reader cannot easily judge an invented percentage. The report uses words such as supports, suggests, and does not distinguish between, each tied to specific evidence.

### Closing the case

The examination closes when the questions are answered or the evidence is exhausted. The investigator writes which questions remain open. They list the evidence that was not examined and the reason. They confirm that originals are preserved and that derived output is hashed and stored.

A closing checklist asks whether hashes were verified, times were normalized, tools were recorded, alternatives were listed, and limits were stated. A yes to each question means the work is ready for review. The case record is then archived under access control.

## Summary

Network intrusion investigations move from triage to hypothesis testing. Use flows for scope, captures for content, and logs for context. Test against disconfirming evidence. Report findings with alternatives, gaps, and limits.

## References

- [NIST SP 800-61 Revision 2, Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST. 2012. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy Project. Accessed 2026-11-27.
- [SWGDE Best Practices](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
