---
title: Statistics in Wireshark
aliases:
  - Wireshark Statistics Menu
  - Capture Statistics in Wireshark
tags:
  - wireshark
  - tools
  - statistics
  - analysis
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Statistics in Wireshark

> [!info]+ Key idea
>
> Wireshark's Statistics menu turns a packet list into summaries: file properties, protocol hierarchy, packet lengths, conversations, endpoints, I/O graphs, flow graphs, and protocol-specific counters. These views answer questions about volume and proportion before you drill into individual packets with display filters.

## Introduction

After opening a capture, the most useful first question is often not "what is in packet 42" but "what kind of traffic dominates this file". Statistics windows answer that question. They aggregate packets by protocol, address, conversation, size, or time and let you decide where detailed analysis is worthwhile.

This note covers the general statistics tools. Three closely related topics have dedicated notes: [[Conversations]], [[Endpoints]], and [[IO-Graphs]]. Protocol-specific statistics for DNS and HTTP are introduced here and explored further in [[DNS-Analysis-Wireshark]] and [[HTTP-Analysis-Wireshark]].

> [!warning]+ Authorized use only
>
> Generate statistics only from prepared captures or traffic recorded in your own lab. Aggregate views can still expose the addresses and behaviour of people who did not consent to monitoring.

## Starting with Capture File Properties

Statistics, then Capture File Properties, shows metadata about the file: the file name, format, size, packet count, capture duration, elapsed time, and interfaces. It also reports the link-layer type and whether the capture was made with a filter.

This is the sanity check before any analysis. A file with zero packets is useless. A duration much shorter than expected suggests the capture stopped early. A packet count far lower than expected can indicate a capture filter or dropped packets.

```bash
# Print capture file metadata from the command line
capinfos lab-mixed.pcapng

# Print selected values in a compact form
capinfos -c -d -u lab-mixed.pcapng
```

The `-c`, `-d`, and `-u` options select packet count, duration, and capture duration respectively. `capinfos` is part of the Wireshark distribution and reads the same file as the GUI.

## Protocol Hierarchy

The Protocol Hierarchy window groups packets by protocol layer and shows counts and percentages for each. It is organised as a tree following the dissection chain, so you can see, for example, what fraction of frames are IPv4, how many of those are TCP, and how many TCP packets are HTTP.

This view answers questions such as:

- Is the capture mostly ARP noise or application traffic?
- Are there unexpected protocols present?
- How much of the traffic is encrypted, indicated by TLS under TCP?

The percentages are based on packet counts, not byte counts. A small number of large packets can dominate traffic volume while appearing minor in the hierarchy. Check the packet length statistics to balance the picture.

## Packet Lengths

The Packet Lengths window groups frames into size ranges and reports counts and percentages. It reveals whether a capture is dominated by small acknowledgements or large data transfers. Combined with Protocol Hierarchy, it tells you where the bytes are.

Typical interpretation in a lab: many small frames with few large ones suggests interactive traffic or a high handshake count. Many frames in the largest buckets suggests file transfer or streaming.

## Resolved Addresses

The Resolved Addresses window lists the name-resolution results Wireshark applied to the capture. Because name resolution can be misleading and can generate additional traffic, it is covered separately in [[Name-Resolution]]. Use this window to understand whether names shown in other views came from DNS, a hosts file, or MAC address lookup.

## Flow Graph

The Flow Graph window shows packets as arrows between endpoints over time. It is useful for understanding the order of requests and replies in a protocol exchange, especially when several protocols interact. Unlike a sequence diagram you draw yourself, the flow graph is generated from the capture.

Opening Statistics, then Flow Graph, on a prepared DNS and HTTP capture shows a client resolving a name and then connecting to the resolved address. This is an excellent way to see dependencies between protocols.

## Service Response Time

Several service response time windows measure how long a server takes to answer a request. Examples include SMB2 and some database protocols. Availability depends on the dissectors in your version. These windows are most useful with a capture that contains complete request and response pairs.

## Protocol-Specific Statistics

Wireshark provides dedicated windows for protocols such as DNS, HTTP, and IPv4 and IPv6 statistics. The DNS window counts query types and response codes. The HTTP window shows requests, load distribution, and request sequences. These were introduced in [[DNS-Analysis-Wireshark]] and [[HTTP-Analysis-Wireshark]].

For many of these views, TShark offers a command-line equivalent through `-z`. The exact list depends on the build.

```bash
# List the statistics available in this installation
tshark -z help

# Print the protocol hierarchy for a prepared capture
tshark -r lab-mixed.pcapng -q -z io,phs

# Print packet length statistics
tshark -r lab-mixed.pcapng -q -z io,stat,0

# Print DNS statistics if available
tshark -r lab-mixed.pcapng -q -z dns,tree
```

The `-q` option suppresses per-packet output so only the statistics are printed. The `-z io,phs` form produces the protocol hierarchy statistics equivalent. `-z io,stat,0` prints a simple packet and byte summary for the whole file. Check availability with `-z help` before depending on a specific option.

## Prepared PCAP Exercise

Use a prepared mixed capture named `lab-mixed.pcapng` containing locally generated ARP, DNS, TCP, and HTTP traffic, or generate one in the lab.

1. Start a local web server on `127.0.0.1:8000` and capture with `tshark -i lo -a duration:20 -w lab-mixed.pcapng` while making requests.
2. Open Statistics, then Capture File Properties. Record packet count and duration.
3. Open Protocol Hierarchy. Identify the largest protocol by packet count.
4. Open Packet Lengths. Identify the most common size range.
5. Open Flow Graph and find the relationship between DNS lookups and subsequent connections, if both are present.
6. Run `capinfos`, `tshark -q -z io,phs`, and `tshark -q -z io,stat,0` and compare with the GUI views.
7. Explain why packet percentages and byte percentages can rank protocols differently.

```mermaid
flowchart TD
    A["Prepared mixed capture"] --> B["Check file properties"]
    B --> C["Inspect protocol hierarchy"]
    C --> D["Inspect packet lengths"]
    D --> E["Open flow graph for ordering"]
    E --> F["Confirm with TShark statistics"]
```

## Automation with Python

TShark statistics output is plain text, so Python can parse it. A more portable approach is to extract fields with `-T fields` and compute summaries yourself.

```python
"""Compute a simple protocol count summary using field output."""
import csv
import io
import subprocess
from collections import Counter

command = [
    "tshark", "-r", "lab-mixed.pcapng",
    "-T", "fields", "-E", "header=y", "-E", "separator=,",
    "-e", "frame.number", "-e", "_ws.col.Protocol",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
rows = list(csv.DictReader(io.StringIO(result.stdout)))

counts = Counter(row["_ws.col.Protocol"] for row in rows)
total = len(rows)
for protocol, count in counts.most_common():
    print(f"{protocol}: {count} packets ({count / total:.1%})")
```

The `_ws.col.Protocol` field mirrors the protocol column shown in the packet list. This reproduces the top level of the hierarchy without parsing TShark's formatted statistics table.

A second script computes byte volume per protocol, which balances the packet-count view.

```python
"""Compute bytes per protocol from frame lengths and protocol column."""
import csv
import io
import subprocess
from collections import defaultdict

command = [
    "tshark", "-r", "lab-mixed.pcapng",
    "-T", "fields", "-E", "header=y", "-E", "separator=,",
    "-e", "_ws.col.Protocol", "-e", "frame.len",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)

bytes_by_protocol = defaultdict(int)
for row in csv.DictReader(io.StringIO(result.stdout)):
    bytes_by_protocol[row["_ws.col.Protocol"]] += int(row["frame.len"])

for protocol, total in sorted(
    bytes_by_protocol.items(), key=lambda item: item[1], reverse=True
):
    print(f"{protocol}: {total} bytes")
```

Comparing the two outputs demonstrates why a protocol can rank first by packets but last by bytes.

## Security Analysis

Statistics support investigation in several ways.

A sudden protocol that is unexpected on the lab network stands out in the hierarchy. For example, an unusual tunnelling protocol appearing in a prepared capture is a lead worth following with a display filter.

A high count of small packets from one endpoint can indicate scanning or heartbeat traffic. Follow up with [[Conversations]] and [[Endpoints]] to identify the hosts.

A large byte volume to an unfamiliar destination can indicate data movement worth reviewing with [[TCP-Stream-Analysis]] and [[IO-Graphs]].

A discrepancy between the capture duration and the activity pattern can show that the capture was stopped early or that a device was idle. Check file properties before drawing conclusions.

> [!note]+ From aggregate to evidence
>
> Statistics tell you where to look, not what happened. Every conclusion should be followed by packet-level evidence: a field value, a stream, or a byte view. Keep all examples in the lab.

## Common Errors

If the hierarchy shows mostly Data, the payload was not decoded. Check Decode As and the enabled protocols described in [[Protocol-Dissection]].

If percentages do not match a tutorial, remember that the hierarchy counts packets rather than bytes and that display filters do not affect the statistics windows in the same way they affect the packet list. Confirm by checking whether a filter was active.

If TShark statistics output is empty, add `-q` and confirm the option exists with `-z help`. Some options are version-specific.

If `capinfos` reports an unexpected link type, the file may have been written on a different interface. Dissection may be affected.

## Performance Notes

Statistics windows scan the whole file. On large captures this can take time. Use `editcap` to slice a smaller sample first, or compute summaries from field output in Python where you control the aggregation. TShark with `-q -z` avoids rendering and is suitable for scripts.

## Summary

Start every capture review with file properties, protocol hierarchy, and packet lengths. Use flow graphs to understand ordering, protocol-specific windows for counters, and TShark or Python to reproduce the summaries. Treat statistics as a map that points toward packet-level evidence, not as a conclusion in itself.

## Worked Example: Triaging an Unknown Capture

A prepared file arrives with no description. A repeatable triage sequence turns it into a set of questions.

Start with Capture File Properties. Record packet count, duration, link-layer type, and snapshot length. A file with few packets over a long duration suggests a quiet link; a short duration with many packets suggests a burst. An unexpected link type warns that decoding may be unreliable.

Open Protocol Hierarchy next. If most packets are ARP, the capture may cover a short local event such as device discovery. If TLS dominates, application content will be unavailable without keys, as explained in [[TLS-Analysis-Wireshark]]. If a protocol you did not expect appears, note it as a lead.

Open Packet Lengths. A distribution dominated by small frames points to handshakes, acknowledgements, or scanning; a distribution with many large frames points to data transfer. Compare this with the hierarchy: a protocol that is common by packets may be minor by bytes, and vice versa.

Open Conversations and sort by bytes to find the heaviest exchange, then Endpoints to find the busiest host. These two views are covered in [[Conversations]] and [[Endpoints]]. Open I/O Graphs to see whether activity is steady or bursty, as described in [[IO-Graphs]].

Finally, open Expert Information and read the messages. Check for capture drops before interpreting any loss. At this point you have a short list of protocols, hosts, conversations, and time ranges to investigate with display filters, rather than an unstructured file.

## Advanced Statistics Techniques

Statistics and display filters interact in ways worth understanding. Many statistics windows operate on the whole file regardless of the active display filter, while TShark `-z` options often accept an optional filter parameter. Check the manual page note for each option and confirm with a small test file before trusting a number in a report.

Combining protocol hierarchy with a saved filter is a reliable workflow: apply the filter in the packet list, then open the hierarchy window and check whether it reflects the filtered set in your version. If it does not, extract fields with `tshark -Y ... -T fields` and aggregate in Python instead.

For protocol-specific counts, TShark field extraction is often clearer than a formatted statistics table. Counting values of `dns.flags.rcode` or `http.response.code` with a Python counter gives exactly the categories you need and survives version changes. The examples in [[DNS-Analysis-Wireshark]] and [[HTTP-Analysis-Wireshark]] use this approach.

When a file is very large, take a representative slice with `editcap` before opening statistics. The slice should be long enough to include several complete conversations; a few seconds may be enough for a busy lab capture but not for a quiet one.

## Common Mistakes

Treating packet percentages as byte percentages is the most common error. The protocol hierarchy counts packets, so a protocol with many small frames can dominate while carrying little data. Always check Packet Lengths as a counterweight.

Assuming statistics windows respect the display filter is another. Behaviour differs between windows and versions. Verify with a known filter on a prepared file before relying on it.

Forgetting to disable name resolution makes tables hard to compare between runs. Use `-n` in TShark, as explained in [[Name-Resolution]].

Finally, drawing conclusions from statistics alone is a mistake. A ranked table tells you where to look; the evidence is in packet fields and bytes. Record the filter and time range alongside every number you report.

## Further Practice

Use the prepared capture `lab-mixed.pcapng` for these exercises.

1. Record the top three protocols by packet count from the hierarchy and the top three by bytes from a Python aggregation of `frame.len`. Explain the difference in one sentence per protocol.
2. Use the Resolved Addresses window to identify whether any displayed names came from outside the capture. Disable resolution and confirm the raw addresses.
3. Open the Flow Graph and find one request and its response. Note the frame numbers and verify the relationship with the generated reference field in the packet tree.

Every statistic should be accompanied by the file, filter, and profile used to produce it.

## Version and Compatibility Notes

The Statistics menu grows with each release. Some windows, such as the DNS and HTTP views, exist in most builds; others appear only when the relevant dissector is enabled. If a window is missing, check the enabled protocols in the active profile as described in [[Protocol-Dissection]].

TShark `-z` options are version-dependent. Run `tshark -z help` and use the name your installation reports. The `-q` flag is needed to suppress per-packet output when reading a file for statistics.

Column semantics vary: some windows count packets, some count bytes, and some include framing overhead. State which measure you used in a report instead of assuming the two are interchangeable.

## Quick Reference

| Question | View |
|---|---|
| How many packets and how long? | Capture File Properties or `capinfos` |
| Which protocols dominate by packets? | Protocol Hierarchy |
| Are frames mostly small or large? | Packet Lengths |
| Which hosts talk most? | Conversations and Endpoints |
| When did activity occur? | I/O Graphs or Flow Graph |
| What decoded fields exist? | Display Filter Reference |

Statistics are a map, not a conclusion. Every lead should end in packet-level evidence: a field value, a stream, or a byte view. State the measure you used, because packet counts and byte counts often rank protocols differently.

## References

- [Wireshark User's Guide, Statistics](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [capinfos(1) manual page](https://www.wireshark.org/docs/man-pages/capinfos.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [editcap(1) manual page](https://www.wireshark.org/docs/man-pages/editcap.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
