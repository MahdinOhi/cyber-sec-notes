---
title: TCP Teardown in Wireshark
aliases:
  - Wireshark TCP Connection Termination
  - TCP FIN and RST Analysis
tags:
  - wireshark
  - tools
  - tcp
  - teardown
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TCP Teardown in Wireshark

> [!info]+ Key idea
>
> A TCP connection ends either gracefully with FIN packets or abruptly with a RST. In Wireshark you can distinguish the two with `tcp.flags.fin == 1` and `tcp.flags.reset == 1`, then use sequence numbers and the surrounding packets to decide whether the ending was normal, refused, or suspicious.

## Introduction

Every TCP connection eventually closes. The graceful path uses a FIN exchange in which each side closes its direction of the connection. The abrupt path uses a RST, which immediately discards the connection without the normal final exchange. Recognising which happened is useful when debugging an application that drops connections or when studying reset behaviour in a lab.

For protocol theory see `01-Networking-Fundamentals/Protocols/TCP-Connection-Termination.md`. This note focuses on Wireshark fields and filters.

> [!warning]+ Authorized use only
>
> Analyse prepared captures or connections to services in your own lab. Do not inject resets or disrupt connections on networks you do not control.

## The Graceful FIN Exchange

A graceful close normally takes four packets. The client sends a FIN with an ACK. The server acknowledges it. The server sends its own FIN with an ACK. The client acknowledges that FIN. Because a FIN consumes one sequence number, each acknowledgement is one higher than the FIN's sequence number.

A variation called a half-close occurs when one side finishes sending but continues to receive. In that case the FIN appears without the peer immediately sending its own FIN. The connection is not fully closed until both directions send a FIN.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: FIN ACK with sequence x
    S->>C: ACK with acknowledgement x plus one
    S->>C: FIN ACK with sequence y
    C->>S: ACK with acknowledgement y plus one
```

After the final ACK, one endpoint waits in a state called TIME_WAIT before releasing the connection. That state is not carried in packets, so Wireshark cannot show it directly; it must be inferred from the timing of later connections using the same port pair.

## The Abrupt RST Path

A RST tells the receiver to stop using the connection immediately. It carries no graceful sequence negotiation and does not require an acknowledgement. Common reasons in a lab include connecting to a closed port, an application aborting, a firewall rejecting a connection, or an idle session discarded by a device.

A RST immediately after a SYN usually means no service is listening. A RST in the middle of data transfer suggests an application error, a timeout, or an injected reset. A RST with an acknowledgement flag set indicates the sender is acknowledging data received so far while refusing to continue.

## Fields to Read

| Field | Meaning |
|---|---|
| `tcp.flags.fin` | Set in a graceful close |
| `tcp.flags.reset` | Set in an abrupt reset |
| `tcp.flags.ack` | Set in most FIN packets and in some RST packets |
| `tcp.seq` | Sequence number of the FIN or RST |
| `tcp.ack` | Acknowledgement value, often one beyond the last byte received |
| `tcp.len` | Zero for a pure FIN, ACK, or RST |
| `tcp.analysis.ack_rtt` | Delay between a segment and its acknowledgement |
| `tcp.analysis.flags` | Present when Wireshark adds an analysis note |

The relative sequence numbers shown by default make the plus-one relationship easy to see. The raw values are available through `tcp.seq_raw` when needed.

## Filters That Find Teardowns

`tcp.flags.fin == 1` selects all FIN packets.

`tcp.flags.reset == 1` selects all RST packets.

`tcp.flags.reset == 1 and tcp.flags.ack == 1` selects RST packets that also acknowledge data.

`tcp.stream eq 0 and tcp.flags.fin == 1` restricts the search to one conversation.

`tcp.flags.fin == 1 and tcp.len == 0` confirms a pure FIN with no payload, which is normal.

`tcp.flags.reset == 1 and tcp.len > 0` finds a RST carrying payload, which is unusual and worth inspecting in [[Packet-Bytes]].

```bash
# All FIN packets in a prepared capture
tshark -r lab-teardown.pcapng -Y "tcp.flags.fin == 1"

# All RST packets with key fields
tshark -r lab-teardown.pcapng -Y "tcp.flags.reset == 1" \
  -T fields -E header=y -E separator=, \
  -e frame.number -e ip.src -e ip.dst \
  -e tcp.srcport -e tcp.dstport -e tcp.seq -e tcp.ack

# End of one stream, both graceful and abrupt
tshark -r lab-teardown.pcapng \
  -Y "tcp.stream eq 0 and (tcp.flags.fin == 1 or tcp.flags.reset == 1)"
```

## Prepared PCAP Exercise

1. Start a local HTTP server with `python3 -m http.server 8000 --bind 127.0.0.1`.
2. Capture with `tshark -i lo -f "tcp port 8000" -a duration:20 -w lab-teardown.pcapng`.
3. Make one request with `curl` and allow the capture to finish.
4. Apply `tcp.flags.fin == 1` and identify the two directions of the graceful close.
5. Select a FIN and check that `tcp.len` is zero and that the acknowledgement is one higher than the peer's FIN sequence.
6. In a second lab step, connect to a local port with no listener, for example `curl http://127.0.0.1:9/`, and capture the result. Confirm that a RST appears instead of a FIN.
7. Apply `tcp.flags.reset == 1` and compare the packet with the graceful case.
8. Reproduce both views with the TShark commands above.

```mermaid
flowchart TD
    A["Request to listening service"] --> B["Graceful FIN exchange"]
    C["Request to closed local port"] --> D["RST from the kernel"]
    B --> E["Filter with tcp.flags.fin"]
    D --> F["Filter with tcp.flags.reset"]
    E --> G["Compare sequence and acknowledgement values"]
    F --> G
```

## Automation with Python

A script can classify the end of each stream by looking for FIN and RST packets.

```python
"""Report how each TCP stream in a prepared capture ended."""
import json
import subprocess

command = [
    "tshark", "-r", "lab-teardown.pcapng", "-T", "json"
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

endings = {}
for packet in packets:
    layers = packet["_source"]["layers"]
    tcp = layers.get("tcp", {})
    stream = tcp.get("tcp.stream")
    if stream is None:
        continue
    if "tcp.flags.reset" in tcp and tcp.get("tcp.flags.reset") == "1":
        endings[stream] = "RST"
    elif "tcp.flags.fin" in tcp and tcp.get("tcp.flags.fin") == "1":
        endings.setdefault(stream, "FIN")

for stream, kind in sorted(endings.items(), key=lambda item: int(item[0])):
    print(f"stream {stream}: ended with {kind}")
```

The script sets RST as the stronger signal because a connection may see a FIN and later a RST. Using `setdefault` for FIN allows a RST to override it. Stream numbers are converted to integers for natural sorting.

A second script extracts FIN and RST packets with their sequence relationships.

```python
"""List teardown packets with sequence and acknowledgement values."""
import csv
import io
import subprocess

command = [
    "tshark", "-r", "lab-teardown.pcapng",
    "-Y", "tcp.flags.fin == 1 or tcp.flags.reset == 1",
    "-T", "fields", "-E", "header=y", "-E", "separator=,",
    "-e", "frame.number", "-e", "tcp.stream", "-e", "tcp.flags.str",
    "-e", "tcp.seq", "-e", "tcp.ack", "-e", "tcp.len",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
for row in csv.DictReader(io.StringIO(result.stdout)):
    print(
        f"frame {row['frame.number']} stream {row['tcp.stream']}: "
        f"{row['tcp.flags.str']} seq {row['tcp.seq']} "
        f"ack {row['tcp.ack']} payload {row['tcp.len']}"
    )
```

The `tcp.flags.str` field gives a readable summary such as `FIN, ACK` or `RST, ACK`, which makes the report understandable without decoding bit masks.

## Security Analysis

Teardown packets carry meaningful security signals in a lab.

A RST injection attempt appears as a reset whose sequence number does not match the current receive window, or whose IP identifier and time to live differ from the legitimate peer's packets. Wireshark does not label this as an attack; you compare fields across packets. The defence is transport authentication and encryption, which limits an attacker's ability to guess valid sequence numbers.

Session termination after a hijack may show a RST from an address that suddenly starts using an existing four-tuple. Correlation with [[TCP-Stream-Analysis]] helps identify the change.

Service fingerprinting sometimes uses the response to a RST or FIN probe. This is a weak signal and should not be treated as reliable attribution.

Reset flooding from a lab generator can terminate many connections. Detection is done at monitoring systems that count RST packets per endpoint; Wireshark is used to inspect what those alerts represent. Remediation belongs to network filtering and host configuration.

> [!note]+ Avoid overclaiming
>
> A RST is not proof of an attack. Applications reset connections for ordinary reasons. Correlate addresses, sequence numbers, timing, and application logs before concluding that a reset was injected.

## Common Errors

If no FIN appears, the capture may end before the application closes, or the application may abort and send a RST. Both are valid.

If a FIN appears without a matching acknowledgement, check whether the reply packet was captured or filtered out. A capture filter that excludes part of the conversation makes teardown analysis unreliable.

If a RST is seen on a loopback capture to a closed port, that is expected behaviour from the local kernel, not an attack.

If sequence numbers look random rather than relative, the profile has relative numbering disabled. Use `tcp.seq_raw` if you deliberately want the on-wire value.

## Performance Notes

Teardown analysis is cheap. For captures containing many short connections, extract `tcp.flags.fin` and `tcp.flags.reset` with `-T fields` and aggregate in Python rather than opening each packet in the GUI.

## Summary

TCP closes gracefully with FIN packets or abruptly with a RST. Use `tcp.flags.fin` and `tcp.flags.reset` to find them, check that FIN packets have zero payload and that acknowledgements advance as expected, and compare a normal close with a refused connection in the lab. Treat RST packets as evidence to interpret, not as proof of an attack.

## Worked Example: Normal Close Versus Refused Connection

Open a prepared capture containing two connections: one to a listening lab service and one to a closed port. Apply `tcp.flags.fin == 1 or tcp.flags.reset == 1`.

For the successful connection, four FIN-related packets should appear in a recognizable order. The first FIN comes from the side that closes first, with a sequence number at the end of its data. The peer acknowledges that sequence number plus one. The peer then sends its own FIN, which the first side acknowledges. Each packet has `tcp.len` of zero because FIN and pure ACK segments carry no payload.

For the refused connection, a single RST follows the opening SYN. Its sequence number is typically zero or small, and it may carry the acknowledgement flag. There is no FIN exchange. The display filter `tcp.flags.reset == 1` isolates it.

Comparing the two teaches a practical rule: a RST at the start of a connection usually means nobody is listening, while a RST after data has flowed means the connection was aborted. A FIN exchange at the end of data means an orderly shutdown.

Use [[Follow-TCP-Stream]] on the successful conversation to confirm that the application data ended before the FIN. Then use [[TCP-Handshake-Wireshark]] on the refused one to confirm that the handshake never completed.

## Half-Close and TIME_WAIT

A half-close occurs when one side sends a FIN but continues to receive data. In the capture you see one FIN and its acknowledgement, then more data flowing in the opposite direction, and only later a FIN from the other side. This is normal for applications that finish sending a request but continue reading a long response. Do not treat the first FIN as the end of the connection.

TIME_WAIT is a state that one endpoint enters after the final ACK. It is not carried in any packet, so Wireshark cannot label it. You can infer it when a connection ends cleanly and the same port pair is reused after a short delay. The state exists to ensure that late duplicate packets from the old connection are not mistaken for part of a new one.

A connection that ends with RST does not pass through TIME_WAIT. This matters when interpreting port exhaustion in a lab: many cleanly closed connections can leave sockets in TIME_WAIT for a period, while reset connections release resources immediately.

## Common Mistakes

Assuming every connection ends with four packets is the first mistake. A half-close, a RST, or an incomplete capture all produce fewer packets, and none of these is automatically an error.

Treating a RST as proof of an attack is the second. Applications abort connections routinely, and a closed local port generates a RST by design. Compare sequence numbers, addresses, and timing before drawing a conclusion.

Confusing the FIN sequence number with the acknowledgement value is the third. Each FIN consumes one sequence number, so the acknowledgement is that value plus one. Relative numbering makes this easy to see; disable it only when you specifically need raw values.

Forgetting that a display filter can hide the teardown is the fourth. If you filter on application data, FIN and RST packets will be excluded because they carry no payload. Clear the filter before studying how a stream ended.

## Further Practice

Use the prepared capture `lab-teardown.pcapng` for these exercises.

1. Group packets by stream using TShark field output and classify each stream's ending with the script shown earlier. Report how many ended with FIN and how many with RST.
2. For one FIN exchange, verify that each acknowledgement equals the FIN's sequence number plus one when relative numbering is enabled.
3. For one RST, inspect the preceding packets. Decide whether it followed a completed handshake, an abandoned handshake, or a period of data transfer, and cite the frame numbers.

Teardown classification is strongest when stated with the stream number, the ending type, and the evidence from surrounding packets.

## Common Teardown Patterns in the Lab

A local HTTP request that completes normally produces a clean FIN exchange. A request to a port with no listener produces a RST immediately after the SYN. A client that gives up mid-transfer produces a RST after some data. A half-close appears when one side stops sending but continues to receive a long response.

These four patterns cover most of what a beginner will meet. Recognising them prevents the common error of treating every RST as suspicious.

## Version and Compatibility Notes

Flag fields are stable, but `tcp.flags.str` is a value string whose wording can change. Use the numeric Boolean fields in scripts and keep the string field for human-readable reports.

Relative sequence numbering is a profile preference. If the plus-one relationship is not visible, check the profile before questioning the capture. Use `tcp.seq_raw` when you need the on-wire value.

Generated reference fields benefit from two-pass analysis with `-2` on a saved file. Live captures and pipes cannot use two-pass mode.

## Quick Reference

| Question | Display filter |
|---|---|
| Show all FIN packets | `tcp.flags.fin == 1` |
| Show all RST packets | `tcp.flags.reset == 1` |
| Show acknowledging resets | `tcp.flags.reset == 1 and tcp.flags.ack == 1` |
| Show endings for one stream | `tcp.stream eq 0 and (tcp.flags.fin == 1 or tcp.flags.reset == 1)` |
| Show pure FIN with no payload | `tcp.flags.fin == 1 and tcp.len == 0` |

A clean FIN exchange has four packets and each acknowledgement is one higher than the FIN sequence number. A RST ends the connection immediately. Use the stream filter to see the ending in context, and remember that a display filter on application data hides FIN and RST packets because they carry no payload.

## References

- [Wireshark User's Guide, TCP Analysis](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [Display Filter Reference, TCP](https://www.wireshark.org/docs/dfref/t/tcp.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [RFC 9293, Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — IETF, 2022. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
