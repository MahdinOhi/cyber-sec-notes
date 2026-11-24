---
title: Conversations
aliases:
  - Wireshark Conversations Window
  - Conversation Statistics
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

# Conversations

> [!info]+ Key idea
>
> A conversation is a two-way exchange between endpoints, such as one TCP connection identified by addresses and ports. The Conversations window ranks those exchanges by packets and bytes, letting you find the busiest flows in a prepared capture and then filter straight down to one of them.

## Introduction

When you open an unfamiliar capture, you often want to know who is talking to whom and how much. The Conversations window answers that. It groups packets into pairs of endpoints for each protocol and reports counts, byte totals, and duration. From a row you can apply a display filter or follow the stream.

This note complements [[Endpoints]], which aggregates by single address rather than pairs, and [[IO-Graphs]], which shows traffic over time. The three views answer different questions and are most useful together.

> [!warning]+ Authorized use only
>
> Analyse prepared captures or traffic generated in your own lab. A conversation list can expose the addresses of people who did not agree to be monitored.

## What Counts as a Conversation

The definition depends on the protocol.

- Ethernet conversations are identified by pairs of MAC addresses.
- IP conversations are identified by pairs of IP addresses, ignoring ports.
- TCP conversations are identified by the four-tuple of source address, source port, destination address, and destination port.
- UDP conversations use the same address and port pair approach.
- Other protocols have their own identifiers, such as a token ring source and destination.

The TCP definition is the most important because it matches the stream numbering used by [[TCP-Stream-Analysis]] and [[Follow-TCP-Stream]]. A client that opens six connections to one server produces six TCP conversations but one IP conversation.

```mermaid
flowchart TD
    A["Packets in capture"] --> B["Group by protocol"]
    B --> C["Ethernet by MAC pair"]
    B --> D["IP by address pair"]
    B --> E["TCP by four-tuple"]
    E --> F["Each row is one stream"]
    F --> G["Sort by packets or bytes"]
```

## Reading the Window

Open Statistics, then Conversations. The window has tabs for protocols such as Ethernet, IPv4, IPv6, TCP, and UDP. Each tab shows a table with columns for the two addresses, ports where relevant, packets, bytes, and packets and bytes in each direction. Options let you include the network layer address in a TCP conversation row and display names instead of numbers.

Key columns and their meaning:

- Address A and Address B identify the two endpoints. Port A and Port B appear for transport protocols.
- Packets is the total number of packets in the conversation, counting both directions.
- Bytes is the total frame or payload volume, depending on the protocol and version.
- Packets A to B and B to A show directionality. A mostly one-way conversation can indicate streaming or a bulk transfer.
- Duration, where present, shows the time between the first and last packet.

Sorting by bytes usually finds large transfers; sorting by packets often finds chatty protocols or scanning.

## Using a Conversation Row

Right-clicking a row opens actions that are more useful than manual typing.

- Apply as Filter lets you build a display filter from that conversation. Wireshark inserts the appropriate address and port fields.
- Prepare as Filter places the expression in the filter bar without applying it, so you can refine it first.
- Follow Stream opens the reassembled dialogue for a TCP or UDP conversation.
- Colourize Conversation applies a colouring rule to every packet in that conversation.
- Find selected packet jumps to a packet in the conversation.

> [!tip]+ Start from the busiest row
>
> Sort by bytes, apply a filter from the top row, and then read the protocol hierarchy of the filtered set. This is a fast path from a large capture to a specific application conversation.

## TShark Conversation Statistics

TShark prints conversation tables with the `-z` family of options. Names vary slightly by version, so confirm with `tshark -z help`.

```bash
# TCP conversations
tshark -r lab-conv.pcapng -q -z conv,tcp

# UDP conversations
tshark -r lab-conv.pcapng -q -z conv,udp

# IP conversations
tshark -r lab-conv.pcapng -q -z conv,ip

# Ethernet conversations with names disabled
tshark -r lab-conv.pcapng -q -z conv,eth
```

The `-q` option suppresses per-packet output. The resulting table lists address and port pairs with packet and byte counters for each direction, mirroring the GUI. Add `-n` to disable name resolution and keep output deterministic in scripts.

Restricting the analysis with a display filter may or may not affect a statistics option depending on the option; check the manual page note that statistics are calculated independently of the main display filter but often accept their own filter parameter. Where supported, append a filter after a comma.

## Prepared PCAP Exercise

Use a prepared mixed capture named `lab-conv.pcapng`, or generate one with several local connections.

1. Start two local servers on ports 8000 and 8001 with `python3 -m http.server`.
2. Capture with `tshark -i lo -a duration:20 -w lab-conv.pcapng` while making several requests to each server.
3. Open Statistics, then Conversations, and select the TCP tab.
4. Identify the conversation with the largest byte count. Confirm that it corresponds to one of your requests.
5. Right-click that row and choose Apply as Filter, then Selected. Confirm that the packet list now shows only that conversation.
6. From the filtered list, open Follow TCP Stream and read the exchange.
7. Switch to the IP tab and confirm that all local connections collapse into one IP conversation.
8. Run `tshark -q -z conv,tcp` and compare the rows with the GUI.

```mermaid
flowchart TD
    A["Several local requests"] --> B["Capture mixed file"]
    B --> C["Open Conversations TCP tab"]
    C --> D["Sort by bytes"]
    D --> E["Apply filter from the top row"]
    E --> F["Follow the stream to read content"]
```

## Automation with Python

A script can extract address and port pairs from field output and count packets per conversation.

```python
"""Count TCP packets per four-tuple from field output."""
import csv
import io
import subprocess
from collections import Counter

command = [
    "tshark", "-r", "lab-conv.pcapng", "-Y", "tcp",
    "-T", "fields", "-E", "header=y", "-E", "separator=,",
    "-e", "ip.src", "-e", "tcp.srcport",
    "-e", "ip.dst", "-e", "tcp.dstport",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
rows = list(csv.DictReader(io.StringIO(result.stdout)))

pairs = Counter()
for row in rows:
    forward = (
        row["ip.src"], row["tcp.srcport"], row["ip.dst"], row["tcp.dstport"]
    )
    reverse = (
        row["ip.dst"], row["tcp.dstport"], row["ip.src"], row["tcp.srcport"]
    )
    pairs[min(forward, reverse)] += 1

for key, count in pairs.most_common():
    print(f"{key[0]}:{key[1]} to {key[2]}:{key[3]} - {count} packets")
```

Normalising the four-tuple by choosing the lexicographically smaller orientation merges the two directions into one conversation, matching Wireshark's behaviour.

A second script parses the textual `-z conv,tcp` table for a quick report.

```python
"""Print the raw TShark TCP conversation table."""
import subprocess

command = [
    "tshark", "-n", "-r", "lab-conv.pcapng", "-q", "-z", "conv,tcp"
]
result = subprocess.run(command, capture_output=True, text=True, check=True)

for line in result.stdout.splitlines():
    if "|" in line or "Address" in line:
        print(line.rstrip())
```

Filtering lines containing a pipe character keeps the data rows of the table while dropping most TShark diagnostic text. The output format is stable enough for a lab report but should not be treated as a long-term API; field extraction is more portable.

## Security Analysis

Conversation statistics support several lab investigations.

Top talkers are found by sorting on bytes. An unexpected host dominating traffic may be generating a bulk transfer or an unwanted process. Follow up with [[Endpoints]] and [[IO-Graphs]].

Scanning appears as many conversations with a single packet each from one source to many destination ports. The IP conversation view collapses these, so use the TCP tab. Detection at scale is a monitoring task; Wireshark is used to inspect representative packets.

Many short conversations to one server can indicate connection churn or a denial of service attempt. Compare packet counts and durations, then inspect handshake and teardown packets with [[TCP-Handshake-Wireshark]] and [[TCP-Teardown-Wireshark]].

Clear-text data in a busy conversation can be reviewed with [[Follow-TCP-Stream]]. Remediation for exposed data is encryption and application changes, not a Wireshark setting.

> [!note]+ Evidence, not verdict
>
> A large conversation is not evidence of malicious activity. Correlate with protocol, content, timing, and an authorized baseline before drawing conclusions.

## Common Errors

If a row seems to be missing, check the selected protocol tab. TCP, UDP, and IP tables answer different questions.

If a single connection appears as two rows, the display options may be separating directions. Check the conversation options in the window.

If TShark conversation output is empty, confirm the file contains the protocol and that the option name is supported by your version.

If name resolution makes output hard to read, use `-n` in TShark or disable name resolution in the GUI as explained in [[Name-Resolution]].

## Performance Notes

Conversation statistics scan all packets. On big files, use `-n` to avoid lookup delays and consider slicing a sample with `editcap`. Computing counts directly from field output in Python gives you full control over aggregation.

## Summary

Conversations group packets into two-way exchanges by protocol-specific identifiers. Sort by bytes or packets, apply a filter directly from a row, and follow interesting flows into the stream view. Reproduce the same ranking in scripts with `-z conv` or with field extraction and normalised four-tuples.

## Worked Example: From Conversation to Evidence

A prepared capture contains a web request, a DNS lookup, and some ARP traffic. Open the Conversations window and look at the TCP tab first. Sort by bytes and identify the largest exchange. Note the two ports: one is likely the ephemeral client port and the other the server port, such as 8000 in a local lab.

Right-click the row and prepare a filter rather than applying it immediately. The generated expression uses the address and port fields for that layer. Apply it, then open the packet list. The first three packets should be the handshake described in [[TCP-Handshake-Wireshark]]. The following packets carry HTTP; use [[HTTP-Analysis-Wireshark]] to read the method and status.

Now switch to the UDP tab. A DNS exchange appears as a conversation between the client's ephemeral port and port 53. Apply a filter from that row and confirm that `dns.flags.response == 0` selects the query while `dns.flags.response == 1` selects the reply, as covered in [[DNS-Analysis-Wireshark]].

Finally switch to the Ethernet tab. The ARP request and reply form a conversation between two MAC addresses, with a broadcast destination in the request. See [[ARP-Analysis-Wireshark]] for the field meanings. This walkthrough shows that each tab answers a different question and that a single capture can contain several independent conversations at once.

## Advanced Conversation Analysis

Directional counts are often more informative than totals. A conversation where one side sends thousands of packets and the other sends a few acknowledgements looks very different from a balanced request and response exchange. In a lab, a large upload produces high packets A to B, while a large download produces high packets B to A.

Duration matters too. Two conversations with the same byte count can represent very different behaviour: one a quick burst, the other a slow trickle over minutes. Combine the conversation table with [[IO-Graphs]] to see the shape.

Transport conversations are built from the four-tuple, so a client that reuses the same ephemeral port for a new connection after the first closes may be represented as a separate row with identical addresses and ports but a different time range. Wireshark distinguishes them because the conversation identifiers include the packets themselves. When scripting, group by four-tuple plus a time gap if you need to reproduce this behaviour.

Name resolution affects readability but not grouping. Use `-n` in TShark for deterministic tables, as explained in [[Name-Resolution]]. If two rows appear identical except for names, compare raw addresses before concluding that Wireshark duplicated a conversation.

## Common Mistakes

Sorting by packets when you care about volume is a frequent mistake. Handshake and acknowledgement traffic inflates packet counts without moving much data. Sort by bytes for volume questions and by packets for chattiness questions.

Assuming an IP conversation equals a TCP conversation is another. The IP tab collapses all connections between two hosts into one row; the TCP tab separates them by port. Use the layer that matches your question.

Applying a conversation filter does not remove packets from the file. It only changes the view. To produce a smaller file, combine the filter with `-w` in TShark as described in [[Exporting-Packets]].

Finally, a conversation with no traffic in one direction is not necessarily a failure. Many protocols are one-way, and a half-close in TCP legitimately leaves one direction active after the other sends a FIN; see [[TCP-Teardown-Wireshark]].

## Further Practice

Use the prepared capture `lab-conv.pcapng` for these exercises.

1. Open the UDP tab and find the conversation with the highest packet count. Apply a filter from the row and confirm with `tshark -n -r lab-conv.pcapng -Y "udp"` that the packets are indeed UDP.
2. Repeat the ranking in Python using `ip.src`, `ip.dst`, `ip.proto`, and `frame.len`. Compare your top three rows with the GUI. Differences usually come from counting conventions such as whether both directions are merged.
3. Choose a conversation with an unusually short duration and inspect its packets. Decide whether it is a single request and reply, a failed handshake, or a scan probe. Cite the flags you used to decide.

Always record the protocol tab, because the same traffic produces different rows in the Ethernet, IP, and transport tabs.

## Version and Compatibility Notes

Statistics option names changed across Wireshark releases. Some versions use `conv,tcp`, others accept a filter suffix, and a few older builds use different names. Run `tshark -z help` and use the option your installation reports. The GUI window is more stable and is a good reference when a command-line option fails.

Field names used in conversation filters are stable, but `_ws.col.Protocol` and other column fields may differ between profiles. Disable name resolution with `-n` for reproducible output, as explained in [[Name-Resolution]].

When comparing a GUI conversation table with a TShark table, check whether both count bytes at the same layer. Ethernet statistics include the frame header; IP and transport statistics use different boundaries. The numbers are not meant to be identical.

## Quick Reference

| Task | Method |
|---|---|
| Find the busiest flow | Conversations tab, sort by bytes |
| Isolate that flow | Right-click, Apply as Filter |
| Read its content | Follow TCP Stream |
| Rank flows from a script | `tshark -q -z conv,tcp` |
| Compute your own ranking | `-T fields` with address and port fields |

Remember that the Ethernet, IP, and transport tabs describe the same packets at different layers. Choose the tab that matches the question, and record it with any number you report. A flow that is largest by packets is not necessarily largest by bytes.

## References

- [Wireshark User's Guide, Conversations](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
