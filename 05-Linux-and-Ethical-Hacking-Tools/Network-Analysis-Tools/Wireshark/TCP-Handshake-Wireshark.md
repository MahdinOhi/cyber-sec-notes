---
title: TCP Handshake in Wireshark
aliases:
  - Wireshark TCP Three-Way Handshake
  - Analysing TCP Connection Setup
tags:
  - wireshark
  - tools
  - tcp
  - handshake
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TCP Handshake in Wireshark

> [!info]+ Key idea
>
> The TCP three-way handshake opens a connection with a SYN, a SYN-ACK, and an ACK. In Wireshark you can isolate those frames with `tcp.flags.syn == 1` and read the initial sequence numbers, window size, and options such as maximum segment size and window scaling that determine how the connection behaves.

## Introduction

Before TCP can carry data, both ends must agree to communicate and synchronise their sequence numbers. This is the three-way handshake. For the protocol theory, see `01-Networking-Fundamentals/Protocols/TCP-Three-Way-Handshake.md`. This note focuses on what the handshake looks like in Wireshark and how to analyse it.

The handshake is also a rich source of security evidence. A SYN with no reply suggests a filtered or closed port. A SYN followed by RST suggests a closed port. A rapid series of SYNs to many ports is the signature of a port scan. All of these can be demonstrated safely in a lab.

> [!warning]+ Authorized use only
>
> Generate handshake traffic only against services in your own lab or use prepared captures. Do not scan systems you do not own or have explicit permission to test.

## The Three Packets

A normal handshake consists of three segments.

The client sends a SYN. The SYN flag is set, the acknowledgement flag is not, and the segment carries an initial sequence number chosen by the client. It also carries options such as maximum segment size, window scaling, timestamps, and selective acknowledgement permission.

The server replies with SYN-ACK. Both SYN and ACK flags are set. The acknowledgement number is the client's initial sequence number plus one, because the SYN consumed one sequence number. The server announces its own initial sequence number and its options.

The client sends an ACK acknowledging the server's sequence number plus one. After this packet the connection is established and data can flow.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN with initial sequence x and options
    S->>C: SYN ACK with sequence y and acknowledgement x plus one
    C->>S: ACK with acknowledgement y plus one
    Note over C,S: Connection is established
```

## Fields to Read in Each Packet

The following fields appear in the TCP node of the Packet Details pane.

| Field | What to check |
|---|---|
| `tcp.flags.syn` | One in the SYN and SYN-ACK, zero in the final ACK |
| `tcp.flags.ack` | Zero in the first SYN, one in the other two packets |
| `tcp.seq` | Initial sequence number for that direction |
| `tcp.ack` | One more than the peer's initial sequence number |
| `tcp.window_size` | Advertised receive window, often scaled |
| `tcp.options.mss_val` | Maximum segment size offered by the sender |
| `tcp.options.wscale.shift` | Window scale factor, when present |
| `tcp.options.timestamp.tsval` | Timestamp value when the timestamp option is used |
| `tcp.options.sack_perm` | Whether selective acknowledgement is permitted |
| `tcp.analysis.initial_rtt` | Round-trip time computed from the handshake |

The `tcp.seq` value shown by default is relative, starting near zero for each direction. This is much easier to read than the raw random initial sequence number. The field `tcp.seq_raw` gives the on-wire value when you need it.

The maximum segment size option tells the peer the largest TCP payload it is willing to receive. It is computed from the interface maximum transmission unit minus the IP and TCP headers. A smaller than expected value can indicate tunnelling or a misconfigured interface.

Window scaling allows a receiver to advertise a window larger than the 16-bit field permits. The advertised window is multiplied by two raised to the shift count. If one side offers scaling and the other does not, scaling is disabled for that direction.

## Filters for Handshake Analysis

`tcp.flags.syn == 1` selects both SYN and SYN-ACK packets. This is the starting point.

`tcp.flags.syn == 1 and tcp.flags.ack == 0` selects only the client's opening SYN. It is the standard filter for finding connection attempts.

`tcp.flags.syn == 1 and tcp.flags.ack == 1` selects SYN-ACK replies, which tell you the server accepted the connection.

`tcp.flags.reset == 1` selects RST packets. A RST immediately after a SYN usually means the port is closed or a firewall rejected the attempt.

`tcp.stream eq 0 and tcp.flags.syn == 1` restricts handshake inspection to one conversation.

`tcp.options.wscale.shift` selects packets carrying the window scaling option, which is normally present in the first two packets of a modern handshake.

`tcp.analysis.initial_rtt` selects the final ACK when Wireshark has computed the initial round-trip time.

```bash
# Opening SYNs only
tshark -r lab-handshake.pcapng -Y "tcp.flags.syn == 1 and tcp.flags.ack == 0"

# SYN and SYN-ACK together with key fields
tshark -r lab-handshake.pcapng \
  -Y "tcp.flags.syn == 1" \
  -T fields -E header=y -E separator=, \
  -e frame.number -e ip.src -e ip.dst \
  -e tcp.srcport -e tcp.dstport \
  -e tcp.flags.str -e tcp.seq -e tcp.ack -e tcp.window_size

# Handshake options on the first SYN
tshark -r lab-handshake.pcapng \
  -Y "tcp.flags.syn == 1 and tcp.flags.ack == 0" -V
```

The `-V` form prints the full tree including the options subsection, which is where maximum segment size and window scaling appear.

## Prepared PCAP Exercise

1. Start a local HTTP server with `python3 -m http.server 8000 --bind 127.0.0.1`.
2. Capture with `tshark -i lo -f "tcp port 8000" -c 20 -w lab-handshake.pcapng`.
3. Make one request with `curl` and let the capture finish.
4. Apply `tcp.flags.syn == 1 and tcp.flags.ack == 0`. Confirm that one opening SYN is present for a single request.
5. Select the SYN and expand the TCP node. Record `tcp.seq`, `tcp.window_size`, `tcp.options.mss_val`, and the window scale value.
6. Apply `tcp.flags.syn == 1 and tcp.flags.ack == 1`. Confirm that its acknowledgement value is the client's sequence number plus one.
7. Apply `tcp.stream eq 0` and review the three handshake packets in order.
8. Run the TShark commands above and compare their field values with the GUI.

```mermaid
flowchart TD
    A["Local curl request"] --> B["Capture on loopback"]
    B --> C["Filter opening SYN"]
    C --> D["Read sequence number and options"]
    D --> E["Filter SYN ACK and compare acknowledgement"]
    E --> F["Verify with TShark field output"]
```

## Automation with Python

A script can locate handshakes and express them in plain language.

```python
"""Describe TCP handshakes found in a prepared capture."""
import json
import subprocess

command = [
    "tshark", "-r", "lab-handshake.pcapng",
    "-Y", "tcp.flags.syn == 1", "-T", "json",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

for packet in packets:
    layers = packet["_source"]["layers"]
    tcp = layers.get("tcp", {})
    ip = layers.get("ip", {})
    frame = layers.get("frame", {})
    syn = tcp.get("tcp.flags.syn")
    ack = tcp.get("tcp.flags.ack")
    kind = "SYN ACK" if ack == "1" else "SYN"
    print(
        f"frame {frame.get('frame.number')}: {kind} "
        f"{ip.get('ip.src')}:{tcp.get('tcp.srcport')} to "
        f"{ip.get('ip.dst')}:{tcp.get('tcp.dstport')}, "
        f"seq {tcp.get('tcp.seq')}, ack {tcp.get('tcp.ack')}"
    )
```

Because SYN-ACK packets also match `tcp.flags.syn == 1`, the script distinguishes them by checking the acknowledgement flag. This is the same logic as the display filter pair.

A second script queries TShark's field output as CSV and verifies the expected acknowledgement relationship.

```python
"""Check that SYN-ACKs acknowledge the client sequence plus one."""
import csv
import io
import subprocess

command = [
    "tshark", "-r", "lab-handshake.pcapng",
    "-Y", "tcp.flags.syn == 1",
    "-T", "fields", "-E", "header=y", "-E", "separator=,",
    "-e", "frame.number", "-e", "tcp.flags.syn", "-e", "tcp.flags.ack",
    "-e", "tcp.seq", "-e", "tcp.ack",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
rows = list(csv.DictReader(io.StringIO(result.stdout)))

client_syns = [row for row in rows if row["tcp.flags.ack"] == "0"]
for row in rows:
    if row["tcp.flags.ack"] == "1":
        print(f"SYN ACK in frame {row['frame.number']}: ack {row['tcp.ack']}")
print(f"opening SYNs found: {len(client_syns)}")
```

The script reports values rather than asserting a strict arithmetic relationship, because relative sequence numbers and multiple streams make a single global check unreliable. For a one-connection lab capture you can extend it to compare the SYN-ACK acknowledgement with the SYN sequence plus one.

## Security Analysis

The handshake is central to several lab demonstrations.

A TCP SYN scan sends a SYN to each target port and observes the reply. A SYN-ACK indicates an open port, a RST indicates a closed port, and no reply often indicates filtering. In a prepared capture, a single source generating many SYNs across ports is the evidence. The defence is firewall logging and rate limiting, along with monitoring for scanning behaviour.

A half-open connection is one where the handshake never completes. Captures from a scan show many SYNs without the final ACK. This is more efficient to detect with a monitoring tool than by hand, but Wireshark is ideal for teaching what the sensor sees.

Handshake options are a fingerprinting source. Differences in initial window size, option order, and supported options can suggest an operating system, but this is unreliable for attribution and should be treated as a weak signal only.

A SYN flood fills a server's connection table with half-open connections. In a lab capture, this appears as a burst of SYNs and SYN-ACKs without completing ACKs. Mitigation belongs to the host and network defences studied in the network security domain, such as SYN cookies and rate limiting.

> [!note]+ Detection and remediation
>
> Every offensive demonstration here is confined to prepared captures or a private lab. Detection means recognising the pattern in traffic you are authorized to monitor. Remediation means configuring firewalls, rate limits, and host hardening on systems you own.

## Common Errors

If the filter returns both SYN and SYN-ACK when you expected only one, remember that a SYN-ACK also has the SYN bit set. Add the acknowledgement condition.

If sequence numbers are large random values, relative numbering is disabled in the active profile. The raw values are correct; enable relative numbering for readability or use `tcp.seq_raw` deliberately.

If no handshake appears, the capture may start after the connection was established. Filters cannot recover packets that were never recorded.

If a SYN produces no reply in a lab capture, check whether a service was actually listening. A closed port on the loopback interface produces a RST quickly.

## Performance Notes

Handshake analysis is cheap. For a capture with many connections, use a capture filter such as `tcp[tcpflags] & tcp-syn != 0` when recording, or a display filter with `-T fields` when reading, to focus on connection attempts.

## Summary

The TCP handshake is a SYN, a SYN-ACK, and an ACK. In Wireshark, isolate it with flag filters and read sequence numbers, window size, and options. The same packets reveal scans and half-open connections in prepared lab captures. Verify GUI observations with TShark field output and keep all demonstrations inside an authorized lab.

## Worked Example: Reading the Options

The handshake carries options that determine how the rest of the connection behaves. Select the opening SYN of a prepared local exchange and expand the Options section of the TCP node.

The maximum segment size option reports the largest payload the sender is willing to receive. On Ethernet this is typically derived from a 1500-byte MTU minus the IP and TCP headers. A lower value in a lab may indicate a tunnel or a virtual interface with a smaller MTU.

The window scale option reports a shift count. If both sides send it, the effective receive window is the advertised value multiplied by two raised to that count. Without scaling, a receiver cannot advertise a window larger than the sixteen-bit field permits.

The timestamps option carries a timestamp value and an echo reply value. It supports round-trip measurement and protection against wrapped sequence numbers. Wireshark uses these values when computing analysis fields such as `tcp.analysis.ack_rtt`.

Selective acknowledgement permission allows the receiver to report exactly which blocks of data arrived, which makes recovery from multiple losses more efficient. Its presence is visible as a Boolean option.

Now compare the SYN-ACK. It offers its own values for these options. The negotiated behaviour is the intersection of what both sides offered. If only one side supports window scaling, scaling is disabled for that direction.

## Half-Open Connections and Scan Signatures

A half-open connection has a SYN and a SYN-ACK but no final ACK from the client. In a normal application this happens when the client abandons the attempt. In a scan it is deliberate: the scanner learns that the port is open from the SYN-ACK and then sends a RST instead of completing the handshake.

In a prepared capture, apply `tcp.flags.syn == 1 and tcp.flags.ack == 0` to list attempts and then check which ones have a SYN-ACK but no matching ACK. With two-pass analysis you can use `tcp.analysis.flags` and response references to help correlate, but manual comparison by address and port is often clearer.

A closed port produces a RST directly in response to the SYN. A filtered port often produces no reply at all. These three outcomes are the basis of TCP port scanning, which is covered in the reconnaissance tools domain. Keep every demonstration inside the lab.

## Common Mistakes

Counting SYN packets as connection attempts without checking direction is the first mistake. SYN-ACK packets also have the SYN bit set. Add `tcp.flags.ack == 0` to isolate client attempts.

Reading raw sequence numbers when relative ones are expected is the second. The default display is relative, which makes the plus-one acknowledgement relationship easy to see. Use `tcp.seq_raw` deliberately when you need on-wire values.

Assuming a missing SYN-ACK means a closed port is the third. Silence can mean filtering. Only a RST reliably indicates a refusal in most stacks.

Finally, drawing conclusions from one handshake in isolation is a mistake. Compare with the rest of the stream using [[TCP-Stream-Analysis]] and check whether data actually flowed.

## Further Practice

Use the prepared capture `lab-handshake.pcapng` for these exercises.

1. Count opening SYNs and SYN-ACK replies. For each SYN-ACK, check that the acknowledgement is one more than the SYN's sequence number when relative numbering is enabled.
2. Extract `tcp.options.mss_val` and `tcp.options.wscale.shift` from the first two packets of each handshake. Confirm that both sides offer values and note any connection where scaling is unavailable.
3. Compare the handshake of a connection that completed with one that ended in RST. Identify the first point at which the two diverge.

Record the stream number and the three handshake frame numbers together. That tuple lets a reviewer locate the exchange quickly.

## Version and Compatibility Notes

Relative sequence numbering is a preference stored per profile. If a tutorial shows small numbers and your tree shows large random ones, the profile differs. Change the preference deliberately or use `tcp.seq_raw`, as described in [[Profiles]].

Option field names are stable in the 4.x series, but value strings for flags may be presented differently. The numeric fields `tcp.flags.syn` and `tcp.flags.ack` are the safest filters for scripts.

Two-pass analysis improves `tcp.analysis.initial_rtt` and related fields. Use `-2` on a saved file when measuring handshake timing; it cannot be used on live traffic.

## References

- [Wireshark User's Guide, TCP Analysis](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [Display Filter Reference, TCP](https://www.wireshark.org/docs/dfref/t/tcp.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [RFC 9293, Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — IETF, 2022. Accessed 2026-11-25.
- [RFC 7323, TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323) — IETF, 2014. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
