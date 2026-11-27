---
title: Network Timeline Lab
aliases:
  - Network Event Timeline Lab
tags:
  - digital-forensics
  - network-forensics
  - lab
  - timeline
type: lab
category: network-forensics
difficulty: advanced
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Network Timeline Lab

> [!info]+ Key idea
>
> In this lab you merge timestamps from a packet capture, a DNS resolver log, and an authentication log into one UTC timeline. You will normalise timezone offsets, record clock sources, and learn that a merged timeline is an analytical product whose reliability depends on the clocks behind it.

## Lab Title

Network Timeline Lab: correlating packet, resolver, and host log timestamps in a controlled exercise.


## Objective

The objective of this lab is to practice network timeline on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Advanced. You need comfort with the command line, basic scripting, and the concept of timezones. The main challenge is reasoning about clock sources rather than running the commands.

## Estimated Completion Time

Four hours. Allow 30 minutes for setup, 45 minutes for generating and preserving evidence, 90 minutes for extraction and normalisation, 60 minutes for correlation and reporting, and 30 minutes for validation and cleanup.

## Learning Objectives

After completing this lab you can:

1. Generate a capture and two log sources in an isolated lab.
2. Extract timestamps from packets, resolver logs, and host logs.
3. Convert local timestamps to UTC (Coordinated Universal Time) and record the offset used.
4. Explain clock drift and why it weakens cross-source ordering.
5. Merge events into one sorted timeline with a source column.
6. Correlate a DNS lookup with a later connection using address and time keys.
7. Separate observed order from inferred causality.
8. State the limitations of a timeline built from unsynchronised clocks.


## Prerequisites

Basic TCP/IP and packet concepts. Read the packet capture notes in `Network-Forensics/` before starting.

## Background Scenario

A training team wants an analyst to reconstruct the order of a short sequence: a name lookup, a login, and a web request. The evidence comes from three sources with different timestamp formats. The sources were generated in a lab, but their clocks were not perfectly synchronised, which mirrors a real investigation. Your task is to produce a normalised timeline and a finding that describes what the order supports and what it does not.

## Evidence Description

The evidence set contains three items. The first is a synthetic PCAP (Packet Capture) file with DNS (Domain Name System) and HTTP (Hypertext Transfer Protocol) traffic. The second is a plain-text resolver log written by the lab DNS server in local time. The third is a plain-text authentication log written by the lab client, also in local time. The capture timestamp uses epoch seconds.

The clocks are deliberately set with a small offset between the client and the resolver. This offset is recorded in the lab instructions but should be applied only after the first timeline attempt. The exercise shows how a small clock difference can change the apparent order of nearby events.

## Evidence Identifiers

Assign identifiers before starting. Replace placeholder hashes with your own values.

| Identifier | Item | Source | Hash algorithm | Hash value |
|---|---|---|---|---|
| NET-TL-001 | Original capture | Sensor VM, host-only interface | SHA-256 | to be recorded by learner |
| NET-TL-001-WC | Verified working copy | Copy of NET-TL-001 | SHA-256 | must equal NET-TL-001 |
| NET-TL-002 | Resolver log | Lab resolver | SHA-256 | to be recorded by learner |
| NET-TL-003 | Client authentication log | Lab client | SHA-256 | to be recorded by learner |
| NET-TL-DER-01 | Merged UTC timeline | Derived from all sources | SHA-256 | to be recorded by learner |

Record collector, time, timezone, acquisition method, tool name, and version for each item. A matching hash supports integrity. It does not prove authenticity or correct collection.

## Authorization and Scope

Operate only on virtual machines you control on a host-only network with no production route. Do not collect logs from systems you do not own. Do not alter real authentication records. The scope is the lab client, the lab resolver, the lab web server, and the sensor during the exercise window.

> [!warning+] Clock handling
>
> Do not silently correct a clock offset. Record the original timestamp, the offset applied, and the resulting UTC value. A correction that is not documented is indistinguishable from tampering.

## Required Software

- Three virtual machines on a host-only network: client, resolver, and web server.
- A sensor interface for packet capture.
- tcpdump or Wireshark for capture.
- TShark for packet timestamp extraction.
- Python 3 for parsing and merging.
- A text editor for the evidence log.

## Tool Versions

Record actual versions on the day of the lab. This table is a planning baseline only.

| Tool | Baseline for planning | Verification command |
|---|---|---|
| Wireshark | 4.x | `wireshark -v` |
| TShark | 4.x | `tshark -v` |
| tcpdump | 4.99.x | `tcpdump --version` |
| Python | 3.11 or later | `python3 --version` |
| Operating system | Ubuntu 24.04 or similar | `cat /etc/os-release` |

## Lab Architecture

The client generates a DNS lookup, an authentication event, and an HTTP request. The resolver writes a log, the client writes a log, and the sensor records packets. Each source has its own clock. The merged timeline is a derived product built from all three.

```mermaid
flowchart TD
  A["Lab client: lookup, login, request"] --> B["Host-only virtual network"]
  B --> C["Lab resolver with plain-text log"]
  B --> D["Lab web server"]
  B --> E["Sensor capture interface"]
  E --> F["NET-TL-001 PCAP"]
  C --> G["NET-TL-002 resolver log"]
  A --> H["NET-TL-003 auth log"]
  F --> I["Packet timestamps"]
  G --> J["Log timestamps"]
  H --> J
  I --> K["UTC normalisation"]
  J --> K
  K --> L["Merged timeline NET-TL-DER-01"]
```

The diagram shows three independent sources feeding one normalisation step. The merge does not create new facts. It rearranges existing timestamps into one order. If a clock is wrong, the order is wrong, and the analyst must say so.

## Dataset Source

Generate all three sources yourself. Configure the resolver to log each query with a local timestamp. Configure the client to write a line to a local authentication log at a chosen moment. From the client, resolve a lab name, write the authentication log line, and then request a page from the web server. Start the capture before the first action and stop it after the last response.

Set the resolver clock a few seconds ahead of the client clock using a deliberate offset, and record that offset in your setup notes but not in the first timeline. Build a first timeline without correcting it, then a second timeline with the correction. Compare the two orders.

If you use public datasets instead, record the name, source page, and licence for each at the time of use. Do not assume free redistribution.

## Dataset Licensing Information

The sources you generate have no third-party licence. They are created by you from reserved names and documentation addresses. Public packet and log datasets may carry research-only terms or redistribution limits. Check the licence at the source, record a link or the licence text, and never include real private personal data in the lab logs.

## Setup Instructions

1. Create a host-only virtual network with no internet route.
2. Assign addresses inside the lab design, for example client `192.0.2.10`, resolver `198.51.100.53`, and web server `203.0.113.80`.
3. Configure the resolver to append a timestamped line for each query.
4. Configure the client to append a timestamped line to a local authentication log when instructed.
5. Set the resolver clock a few seconds ahead and record the exact offset in the setup notes.
6. Create `case06/evidence`, `case06/derived`, and `case06/notes`.
7. Identify the sensor interface with `tcpdump -D` and record it.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Capture only on the isolated lab segment. Do not sniff production traffic.

## Evidence Preservation Instructions

Stop writes to each source, then compute a SHA-256 value for the capture, the resolver log, and the authentication log. Record the identifier, source, collector, time, timezone, method, tool, and version for each. Set originals read-only. Copy each into a working area under `case06/derived` and verify that each copy hash matches its original. Record every transfer. Analyse only working copies. A matching hash supports integrity but does not prove authenticity or correct collection.

## Step-by-Step Procedure

1. Start the capture on the sensor.
2. From the client, resolve a lab name through the resolver.
3. Write the authentication log line on the client.
4. Request a page from the lab web server.
5. Stop the capture cleanly and record the packet count.
6. Hash all three originals, create working copies, and verify the copies.
7. Extract packet timestamps with TShark into a derived file.
8. Parse the resolver log and the authentication log with Python.
9. Convert all timestamps to UTC using the documented offsets, but build a first version without the clock correction.
10. Merge all events into one sorted file with columns for time, source, event, and address.
11. Apply the clock correction and build a second merged file.
12. Compare the order of the three key events in both versions.
13. Write a finding that separates observed order from inferred causality.
14. Validate the work using the Validation Procedure.

## Commands and Code

Start the capture on the sensor. Privileges are required.

```bash
sudo tcpdump -i eth0 -nn -s 0 -w case06/evidence/NET-TL-001.pcap
```

Purpose: acquire a full capture of the exercise. Expected output: a startup line and a packet count at stop. Illustrative and `NOT_TESTED`.

Extract packet timestamps with TShark.

```bash
tshark -r case06/derived/NET-TL-001-WC.pcap -Y "dns || http" -T fields -e frame.time_epoch -e ip.src -e ip.dst -e dns.qry.name -e http.request.uri -E separator=, > case06/derived/packet-times.csv
```

Purpose: build a derived file of packet timestamps and event values. Expected output: one row per matching frame. Interpretation: the epoch value is already timezone independent. Limitations: the capture host clock may drift from other hosts.

Parse and merge the three sources with Python.

```python
import csv
from datetime import datetime, timezone, timedelta

events = []

with open("case06/derived/packet-times.csv") as handle:
    for row in csv.reader(handle):
        if len(row) >= 3:
            stamp = datetime.fromtimestamp(float(row[0]), tz=timezone.utc)
            events.append((stamp, "capture", "packet", row[1]))

with open("case06/derived/NET-TL-002-WC.log") as handle:
    for line in handle:
        if not line.strip():
            continue
        raw, name = line.strip().split(maxsplit=1)
        local = datetime.strptime(raw, "%Y-%m-%dT%H:%M:%S")
        utc = local.replace(tzinfo=timezone(timedelta(hours=0))).astimezone(timezone.utc)
        events.append((utc, "resolver", "query", name))

with open("case06/derived/NET-TL-003-WC.log") as handle:
    for line in handle:
        if not line.strip():
            continue
        raw, user = line.strip().split(maxsplit=1)
        local = datetime.strptime(raw, "%Y-%m-%dT%H:%M:%S")
        utc = local.replace(tzinfo=timezone(timedelta(hours=0))).astimezone(timezone.utc)
        events.append((utc, "auth", "login", user))

events.sort(key=lambda item: item[0])
with open("case06/derived/NET-TL-DER-01.csv", "w", newline="") as handle:
    writer = csv.writer(handle)
    for stamp, source, event, value in events:
        writer.writerow([stamp.isoformat(), source, event, value])
```

Objective: produce one sorted UTC timeline with a source column. Dependencies: Python 3 standard library. Structure: three readers append tuples to one list, which is sorted and written. Key functions: `strptime` parses local strings, `replace(tzinfo=...)` assigns the source timezone, and `astimezone` converts to UTC. Execution: run from the case directory. Expected output: one CSV file with four columns. Interpretation: order is meaningful only to the precision of the worst clock. Error handling: blank lines are skipped. Evidence implications: the file is derived and must be hashed. Limitations: the timezone offset is assumed from setup notes, not detected from the log.

Apply the clock correction to the resolver log by changing the offset from zero to the measured value, then rerun the script and compare the order of the query event relative to the login event.

## Expected Output

Expect the following artifacts. No specific timestamps are asserted; any example here is illustrative and labelled `NOT_TESTED`.

| Artifact | Expected content | Validation |
|---|---|---|
| Original capture | DNS and HTTP frames | Hash recorded, read-only |
| Resolver log | Timestamped query lines | Hash recorded, read-only |
| Authentication log | Timestamped login line | Hash recorded, read-only |
| Packet timestamp file | Epoch time rows | Row count near matching frame count |
| Merged timeline | Sorted UTC rows with source column | All sources represented |
| Finding | Observed order and uncertainty | Clock sources recorded |

Illustrative timeline row: `2026-11-27T10:00:12+00:00,capture,packet,192.0.2.10`. This is a format example only and must not be reported as captured data.

## Technical Explanation

A timestamp is only meaningful with a clock source and a timezone. Epoch seconds count from a fixed point and are timezone independent. A local time string such as `2026-11-27T10:00:12` is ambiguous until an offset is attached. Applying the wrong offset shifts every event from that source equally.

Clock drift is the gradual divergence of a clock from true time. Two hosts set to the same time can differ by seconds after hours of operation. Network Time Protocol (NTP) reduces drift but does not eliminate it. In a short lab the offset is deliberate; in a real case it must be estimated from configuration records and independent events. [[Clock-Synchronization]] explains the mechanism in detail.

A related problem is timestamp precision. A packet capture may record microseconds, while an application log may record only whole seconds. An event that appears later in the capture can share the same logged second as an earlier host event. The merged timeline should preserve the original precision in a separate column, so a reader can see that two times are equal at second precision but not at microsecond precision. Rounding everything to the same format hides this distinction.

Merging sources does not establish causality. If a DNS query appears before a login in the timeline, that is an observed order. Saying that the login was caused by the query is an interpretation that requires more evidence. Near-simultaneous events whose timestamps are within the clock uncertainty cannot be confidently ordered at all. The honest report says that their relative order is indeterminate.

## Evidence Interpretation

An observation is a timestamped event from a named source. An interpretation is a statement such as "the lookup preceded the request". An assumption would be "the lookup caused the request". Keep these separate in the finding.

Supported conclusions include the events present in each source, their converted times under the stated offsets, and the order of events separated by more than the clock uncertainty. Unsupported conclusions include the exact order of events within the uncertainty window and any causal link between them. The second timeline, built with the corrected offset, may reverse the order of two close events. That reversal is the most important teaching point in the lab.

A timeline also makes gaps visible. A long absence of events may mean nothing happened, or it may mean a source stopped logging. Distinguish those possibilities by checking each source independently. A continuous packet capture with an empty resolver log suggests caching or a different resolver, not a quiet network.

## Alternative Explanations

If the DNS query appears after the login in the first timeline, explanations include a real order of events, a resolver clock that was ahead, an incorrect timezone offset, or a log writer that buffered its output. If a source is missing an expected event, explanations include a capture gap, a logging failure, a different resolver, or a cache hit that produced no query.

Each explanation implies a different check. Compare the clock settings, inspect the log writer configuration, and look for a cached answer in the capture. [[Missing-Log-Analysis]] describes how to reason about absent records. Never resolve the ambiguity by deleting an inconvenient event. Document it instead.

Consider the specific case where the authentication log timestamp falls a fraction of a second before the DNS query in the first timeline. That narrow gap is smaller than the deliberate clock offset. After correction the order reverses. Neither version is "the truth" until the clock source is assessed. A good finding reports the corrected order, states the offset applied, and notes that the two events are close enough that the order would be uncertain if the offset were unknown. This is more defensible than picking whichever version fits a preferred story.

## Validation Procedure

1. Confirm each working copy hash matches its original.
2. Confirm every source appears in the merged timeline.
3. Confirm the epoch conversion produces the expected UTC year and day.
4. Confirm the first and second timelines differ only where the clock correction applies.
5. Confirm the corrected order matches the sequence of actions you performed.
6. Confirm every derived artifact has a hash in the evidence log.
7. Confirm the originals remain read-only.
8. Confirm the finding states the clock uncertainty and does not claim causality from order alone.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The lab uses small offsets and a short window, so drift is simplified into a fixed offset. Real clocks drift continuously and may jump when corrected. The log formats are plain and chosen for teaching; real logs vary widely. The capture clock may not be synchronised at all. The merge script assumes fixed offsets and cannot detect a mistake in the setup notes. A timeline is an analytical product, not primary evidence, and its reliability is bounded by its worst clock.


## Troubleshooting

If the capture is empty, check the capture filter and interface. Packet truncation limits reconstruction; record the snap length. Encrypted payloads cannot be read; use metadata and endpoint logs instead.

## Cleanup Instructions

Stop the resolver and web server. Keep all originals, working copies, hash records, and both merged timelines in the case directory. Keep the setup note that records the deliberate offset, because it explains the difference between the two timelines. Do not copy lab logs into a production logging system. If the lab is complete, remove the virtual machines after recording disposal.

## Review Questions

1. Why is a local timestamp ambiguous without a timezone offset?
2. What is clock drift and how does it affect event ordering?
3. Why are epoch seconds useful in a merged timeline?
4. What changed between your first and second timelines?
5. Why does event order not establish causality?
6. Give two alternative explanations for a missing DNS query in the timeline.
7. How would NTP reduce the uncertainty in a real case?
8. Why must the original timestamp be preserved alongside the converted value?
9. What does a source column add to the merged file?
10. How would you report two events that fall within the clock uncertainty?

## References

- [RFC 5905: Network Time Protocol Version 4](https://www.rfc-editor.org/rfc/rfc5905) — IETF. Accessed 2026-11-27.
- [RFC 3339: Date and Time on the Internet](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [tshark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation. Accessed 2026-11-27.
- [Python datetime documentation](https://docs.python.org/3/library/datetime.html) — Python Software Foundation. Accessed 2026-11-27.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
