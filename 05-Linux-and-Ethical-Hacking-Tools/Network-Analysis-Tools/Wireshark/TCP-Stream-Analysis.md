---
title: TCP Stream Analysis
aliases:
  - Wireshark TCP Stream Analysis
  - TCP Conversation Analysis
tags:
  - wireshark
  - tools
  - tcp
  - analysis
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TCP Stream Analysis

> [!info]+ Key idea
>
> A TCP stream is one logical conversation identified by the four-tuple of source address, source port, destination address, and destination port. Wireshark numbers streams, tracks sequence and acknowledgement numbers across them, and adds analysis fields that reveal retransmissions, duplicate acknowledgements, window problems, and delays.

## Introduction

TCP carries most of the traffic you will meet in a security lab: web requests, Secure Shell sessions, database connections, and file transfers. Analysing a TCP stream means following one conversation from its opening SYN to its final FIN or RST, checking that sequence numbers advance correctly, and looking for signs of loss, delay, or manipulation.

Wireshark helps in two ways. It groups packets into streams and lets you isolate one conversation, and it performs TCP analysis that adds fields describing problems it detects. This note explains the fields and the analysis. The companion note [[Follow-TCP-Stream]] covers the reassembled text view, and [[TCP-Handshake-Wireshark]], [[TCP-Retransmissions-Wireshark]], and [[TCP-Teardown-Wireshark]] cover specific phases.

> [!warning]+ Authorized use only
>
> Generate streams only against local services in an isolated lab or use prepared captures. Never reconstruct conversations from traffic you were not authorized to capture.

## What Defines a Stream

Wireshark assigns a stream number to each unique four-tuple. The first conversation in a file is stream 0, the next is stream 1, and so on. All packets in both directions of that conversation share the number. The display filter `tcp.stream eq 0` selects them.

The four-tuple matters because the same pair of hosts can have many simultaneous connections, each on a different port pair. A browser opening six connections to a local server produces six streams, not one. Stream numbers are assigned in order of first appearance in the capture, so they are file-specific; stream 0 in one file is not necessarily the same connection as stream 0 in another.

## TCP Fields That Matter

The following table lists the header fields you will read most often.

| Field | Meaning | Why it matters in analysis |
|---|---|---|
| `tcp.srcport`, `tcp.dstport` | Ports at each end | Identify the service and define the four-tuple |
| `tcp.seq` | Sequence number of the first data byte in this segment | Detects gaps, duplicates, and out-of-order delivery |
| `tcp.seq_raw` | Unrelative sequence number | Useful with relative numbering disabled |
| `tcp.ack` | Next byte the sender expects from the peer | Confirms receipt and reveals delayed acknowledgements |
| `tcp.flags` | Control bits | Shows SYN, ACK, FIN, RST, PSH, and URG |
| `tcp.len` | Length of payload in this segment | Distinguishes pure ACKs from data segments |
| `tcp.window_size` | Advertised receive window | Reveals flow-control limits and zero-window conditions |
| `tcp.window_size_value` | Raw window before scaling | Used when window scaling is negotiated |
| `tcp.options.wscale.shift` | Window scale multiplier | Explains large effective windows |
| `tcp.checksum` | Header and payload checksum | Detects corruption, subject to offloading effects |

By default Wireshark displays relative sequence numbers, starting from zero for each direction. This makes conversations much easier to read because you see bytes sent rather than large random starting values. The preference can be changed, and `tcp.seq_raw` gives the on-wire value when needed.

## The Handshake, Data and Teardown

A complete stream usually has three phases. The handshake opens the connection, data flows in both directions, and a teardown closes it.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN, sequence number x
    S->>C: SYN ACK, sequence y, acknowledge x plus one
    C->>S: ACK, acknowledge y plus one
    C->>S: PSH ACK, data bytes x plus one onward
    S->>C: ACK, acknowledge received bytes
    S->>C: FIN ACK
    C->>S: ACK
    C->>S: FIN ACK
    S->>C: ACK
```

The SYN consumes one sequence number even though it carries no payload, which is why the first acknowledgement is for x plus one. Data sequence numbers then advance by the number of payload bytes. A FIN also consumes one sequence number.

A RST produces an abrupt end rather than the graceful FIN exchange. It can indicate a refused connection, a timeout, a firewall, or an injected reset. In a lab, a RST after a SYN often means no service is listening on the target port.

## Fields Added by TCP Analysis

Wireshark compares segments within a stream and adds fields that do not exist on the wire. The most useful are:

- `tcp.analysis.flags`, a parent field present when any analysis flag is set.
- `tcp.analysis.retransmission`, set when a segment appears to be sent again.
- `tcp.analysis.duplicate_ack`, set when an acknowledgement is repeated.
- `tcp.analysis.fast_retransmission`, set after enough duplicate acknowledgements.
- `tcp.analysis.spurious_retransmission`, set when data was acknowledged before the retransmission was sent.
- `tcp.analysis.out_of_order`, set when a segment arrives with a later sequence number before an earlier one.
- `tcp.analysis.lost_segment`, set when the next expected sequence number is missing.
- `tcp.analysis.zero_window`, set when the receiver advertises a window of zero.
- `tcp.analysis.keep_alive` and `tcp.analysis.keep_alive_ack`, set for zero-window probing.
- `tcp.analysis.ack_rtt`, the time between a data segment and its acknowledgement.
- `tcp.analysis.initial_rtt`, the round-trip time measured during the handshake.

These fields are the basis of expert information about TCP and are described further in [[Expert-Information]] and [[TCP-Retransmissions-Wireshark]]. They depend on a complete capture. If the capture starts after the handshake, some fields cannot be computed.

## TCP Stream Graphs

Wireshark's Statistics menu includes TCP Stream Graphs. They are separate from the general I/O Graphs window covered in [[IO-Graphs]], because they are built specifically from TCP sequence and acknowledgement data.

- Time-Sequence Graph, often called the tcptrace style, plots sequence number against time for one direction. Steep steps are data transfers, and flat lines are pauses. A V-shaped pattern can reveal retransmissions.
- Time-Sequence Graph with ACKs adds acknowledgement points, making it easier to see how quickly the receiver responds.
- Round Trip Time Graph plots the delay between a segment and its acknowledgement.
- Throughput Graph plots bytes transferred per second.
- Window Scaling Graph plots the advertised window over time, showing flow-control limits.

These graphs help answer questions that a packet list cannot: is the server slow to acknowledge, is the receiver window constraining throughput, or is loss causing repeated retransmissions?

## Prepared PCAP Exercise

The exercise generates a clean local stream and then examines it field by field.

1. Start a local HTTP server with `python3 -m http.server 8000 --bind 127.0.0.1`.
2. Start a capture with `tshark -i lo -f "tcp port 8000" -a duration:20 -w lab-stream.pcapng`.
3. From another terminal, run `curl http://127.0.0.1:8000/` once.
4. Stop the capture and list streams with `tshark -r lab-stream.pcapng -q -z conv,tcp`.
5. Select one packet of the conversation and apply `tcp.stream eq 0`.
6. In Wireshark, open Statistics, then TCP Stream Graphs, then Round Trip Time Graph.
7. Find the SYN packet and record `tcp.seq`, `tcp.flags`, and the acknowledgement value in the SYN-ACK.
8. Run the TShark commands below and compare their output with the GUI.

```bash
# All packets of the first stream
tshark -r lab-stream.pcapng -Y "tcp.stream eq 0"

# Only handshake packets
tshark -r lab-stream.pcapng -Y "tcp.stream eq 0 and tcp.flags.syn == 1"

# Round-trip time values from analysis
tshark -r lab-stream.pcapng -Y "tcp.analysis.ack_rtt" -T fields \
  -e frame.number -e tcp.stream -e tcp.analysis.ack_rtt

# TCP conversation summary
tshark -r lab-stream.pcapng -q -z conv,tcp
```

The `-q -z conv,tcp` combination prints a conversation table at the end of processing without per-packet lines. It shows addresses, ports, and packet and byte counts for each direction.

## Automation with Python

A Python script can use TShark's JSON output to reconstruct the sequence number progression of a stream and report each step in plain language.

```python
"""Summarise sequence and acknowledgement progression for TCP stream 0."""
import json
import subprocess

command = [
    "tshark", "-r", "lab-stream.pcapng",
    "-Y", "tcp.stream eq 0", "-T", "json",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

for packet in packets:
    tcp = packet["_source"]["layers"].get("tcp", {})
    number = packet["_source"]["layers"].get("frame", {}).get("frame.number")
    seq = tcp.get("tcp.seq", "?")
    ack = tcp.get("tcp.ack", "?")
    flags = tcp.get("tcp.flags.str", "")
    length = tcp.get("tcp.len", "0")
    print(
        f"frame {number}: flags {flags}, seq {seq}, ack {ack}, payload {length}"
    )
```

The `tcp.flags.str` field gives a readable flag summary such as `SYN` or `PSH, ACK`, which is easier to interpret than the numeric mask. The script relies on stable field names from the display filter reference.

A second script extracts analysis flags and reports when Wireshark detected a problem.

```python
"""Report TCP analysis flags found in a prepared capture."""
import json
import subprocess

command = [
    "tshark", "-r", "lab-stream.pcapng",
    "-Y", "tcp.analysis.flags", "-T", "json",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

watch = {
    "tcp.analysis.retransmission": "retransmission",
    "tcp.analysis.duplicate_ack": "duplicate acknowledgement",
    "tcp.analysis.zero_window": "zero window",
    "tcp.analysis.out_of_order": "out of order segment",
}

for packet in packets:
    tcp = packet["_source"]["layers"].get("tcp", {})
    frame = packet["_source"]["layers"].get("frame", {})
    found = [label for field, label in watch.items() if field in tcp]
    if found:
        print(f"frame {frame.get('frame.number')}: " + ", ".join(found))
```

This pattern is useful in a reporting script because it converts field presence into human-readable events. A clean lab capture may produce no output, which is itself a valid result and should be reported as such rather than treated as a failure.

## Security Analysis

TCP stream analysis supports several defensive and offensive learning goals in the lab.

Port scanning appears as SYNs to many ports or hosts, often with no completing handshake. A SYN scan produces a half-open connection that ends with a RST rather than a full teardown. Detection at a sensor looks for one source generating SYNs across many destinations or ports in a short time.

Data exfiltration appears as unusually large streams to an unexpected destination. The Conversations window, covered in [[Conversations]], ranks endpoints by bytes, making large transfers visible.

Reset injection appears as a RST whose sequence number does not fit the current window or whose IP identifier and TTL differ from the legitimate peer's packets. Wireshark will not label this as an attack; you must compare fields across packets. Mitigation belongs to the network and host defences studied in the network security domain.

Manipulation of a clear-text protocol is visible after reassembling the stream, which is why [[Follow-TCP-Stream]] matters. Encrypted traffic needs keys, as described in [[TLS-Analysis-Wireshark]].

> [!note]+ Limits of inference
>
> Wireshark reports what the capture shows. A retransmission can be caused by real loss, by capture drops on the monitoring host, or by offloading. Always check Expert Information for capture drops before concluding that the network lost a packet.

## Common Errors and Troubleshooting

If no analysis fields appear, confirm the capture includes the handshake and that TCP analysis is enabled in preferences. If every checksum is reported as bad, suspect checksum offloading on the capturing host rather than a corrupt network; the interface may compute the checksum after the capture point. This is documented in the User's Guide section on checksums.

If a stream ends with RST, check whether a service was listening. If stream numbers do not match a tutorial, remember that numbering follows first appearance in the file.

If the Round Trip Time Graph is empty, capture traffic with a real request and response rather than only SYNs. Local loopback traffic has very small round-trip times, which is expected.

## Performance Notes

Two-pass analysis with `-2` improves fields that depend on later packets and computes reassembly dependencies correctly. It needs a seekable file and cannot be used on live traffic or pipes. For large captures, filter on `tcp.stream` before generating graphs, and use `-q -z` statistics rather than printing every packet.

## Summary

TCP stream analysis groups packets by the four-tuple, tracks sequence and acknowledgement numbers, and adds fields that expose loss and delay. Learn the core header fields, recognise the handshake and teardown, and use stream graphs and analysis flags to explain behaviour. Confirm conclusions with a complete capture and be cautious about capture drops and offloading.

## Worked Example: Reading a Complete Stream

Select the first SYN of a local HTTP conversation and apply `tcp.stream eq 0`. The packet list now contains the whole connection in order. Read it in four phases.

The handshake consists of SYN, SYN-ACK, and ACK. Note the initial sequence numbers. With relative numbering enabled, the client's first data byte will have a sequence number near one, because the SYN consumed the initial position.

The request phase begins when the client sends data with `tcp.len` greater than zero. Its sequence number advances by the payload length. The server replies with an acknowledgement whose value equals the client's sequence number plus the number of bytes received.

The response phase reverses direction. The server sends its own data with its own sequence numbers, and the client acknowledges them. If the response is large, it spans several segments, and Wireshark may show a reassembled HTTP packet.

The teardown uses FIN packets or a RST, as covered in [[TCP-Teardown-Wireshark]]. Add `tcp.flags.fin == 1 or tcp.flags.reset == 1` to the stream filter to see only the ending.

Now apply `tcp.analysis.flags` within the same stream. A clean loopback exchange should produce few or no entries. If retransmissions appear, check [[Expert-Information]] for capture drops before concluding that the network lost data.

## Window Scaling and Flow Control

The advertised window tells the sender how much data the receiver is willing to buffer. The raw field is sixteen bits, so window scaling was defined to allow larger values. During the handshake, each side offers a scale factor in an option. If both offer it, the effective window is the advertised value multiplied by two raised to the scale factor.

A window that falls to zero is reported by `tcp.analysis.zero_window`. The sender then sends small probes to see whether space has opened, which Wireshark marks with keep-alive fields. This is normal behaviour for an application that has stopped reading its socket, but it explains a sudden pause in throughput.

The Window Scaling stream graph plots this over time and is one of the TCP Stream Graphs described earlier. Compare it with the throughput graph: if throughput falls exactly as the window shrinks, flow control is the likely cause.

## Common Mistakes

Assuming stream numbers are stable across files is the first mistake. They are assigned by first appearance, so stream 0 in two captures may be different connections. Always record addresses and ports with the number.

Filtering on `tcp.port` when you mean one direction is the second. The field matches source or destination. Use `tcp.srcport` or `tcp.dstport` when direction matters.

Treating analysis fields as transmitted data is the third. Fields such as `tcp.analysis.retransmission` are inferred. Cite the underlying sequence numbers when explaining a finding.

Finally, forgetting that a display filter can hide required packets affects reassembly. If you filter narrowly and then follow a stream, missing segments may produce gaps. Clear the filter first, select a packet, and let Wireshark choose the full stream.

## References

- [Wireshark User's Guide, TCP Analysis and TCP Stream Graphs](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation, current. Accessed 2026-11-25.
- [RFC 9293, Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — IETF, 2022. Accessed 2026-11-25.
- [Wireshark Expert Information documentation](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
