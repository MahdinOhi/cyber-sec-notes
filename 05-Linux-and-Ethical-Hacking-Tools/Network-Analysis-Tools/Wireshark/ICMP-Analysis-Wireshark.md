---
title: ICMP Analysis in Wireshark
aliases:
  - Wireshark ICMP Analysis
  - Analysing Ping and ICMP Errors
tags:
  - wireshark
  - tools
  - icmp
  - network
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ICMP Analysis in Wireshark

> [!info]+ Key idea
>
> Wireshark decodes ICMP into `icmp.type`, `icmp.code`, `icmp.ident`, and `icmp.seq`, and correlates echo requests with replies through generated reference fields. Those fields let you measure ping loss, read error messages such as destination unreachable and time exceeded, and recognise ICMP-based scanning in a prepared lab capture.

## Introduction

The Internet Control Message Protocol carries diagnostic and error messages alongside IP. For protocol theory, see `01-Networking-Fundamentals/Protocols/ICMP.md` in the networking fundamentals domain. This note explains how ICMP appears in Wireshark, which fields matter, and how to analyse it with filters and scripts.

ICMP is carried directly inside IP, with protocol number 1 for IPv4. For IPv6 the equivalent is ICMPv6, with next-header value 58, and Wireshark uses fields such as `icmpv6.type`. The examples here focus on IPv4 ICMP, with IPv6 noted where useful.

> [!warning]+ Authorized use only
>
> Generate ICMP traffic only toward hosts in your own lab or use prepared captures. Do not sweep or flood addresses on networks you do not own.

## ICMP Fields in Wireshark

| Field | Meaning |
|---|---|
| `icmp.type` | Message type, for example 8 echo request and 0 echo reply |
| `icmp.code` | Subtype that refines the meaning of the type |
| `icmp.checksum` | Checksum over the ICMP message |
| `icmp.ident` | Identifier used to match echo requests with replies |
| `icmp.seq` | Sequence number used to match echo requests with replies |
| `icmp.resp_in` | Frame number of the reply, generated in an echo request |
| `icmp.request_in` | Frame number of the request, generated in an echo reply |
| `data.len` | Length of the data carried in an echo message |

For error messages, the payload contains the first bytes of the IP packet that caused the error. Wireshark decodes that inner packet as a separate node in the protocol tree, which is how you identify the original destination.

Common types and codes include:

- Type 8, code 0: echo request, sent by `ping`.
- Type 0, code 0: echo reply.
- Type 3: destination unreachable. Code 0 means network unreachable, code 1 means host unreachable, code 3 means port unreachable, and code 4 means fragmentation needed.
- Type 5: redirect, telling a host to use a different gateway.
- Type 11: time exceeded. Code 0 means time to live expired in transit, which is what `traceroute` relies on.

```mermaid
flowchart TD
    A["Echo request type 8 with identifier and sequence"] --> B["Echo reply type 0 with matching values"]
    C["IP packet that cannot be delivered"] --> D["ICMP error with original header embedded"]
    D --> E["Wireshark decodes inner packet in the tree"]
    F["Time to live expires at a router"] --> G["Time exceeded message used by traceroute"]
```

## Filters That Answer Real Questions

`icmp` selects all IPv4 ICMP packets.

`icmp.type == 8` selects echo requests. These are the packets sent by `ping`.

`icmp.type == 0` selects echo replies.

`icmp.type == 3` selects destination unreachable messages. Add `icmp.code == 3` to find port-unreachable replies, which often result from a closed UDP port.

`icmp.type == 3 and icmp.code == 4` selects fragmentation-needed messages. These are central to path maximum transmission unit discovery.

`icmp.type == 11` selects time exceeded messages, including those generated during traceroute.

`icmp.ident == 0x1234` selects one ping session by identifier.

`icmp.seq >= 3` selects echo messages with a sequence number of three or higher.

`icmp` combined with `icmp.resp_in` selects requests that received a reply, which is a way to measure loss.

```bash
# All ICMP traffic in a prepared capture
tshark -r lab-icmp.pcapng -Y "icmp"

# Echo requests and replies with identifiers and sequence numbers
tshark -r lab-icmp.pcapng -Y "icmp.type == 8 or icmp.type == 0" \
  -T fields -E header=y -E separator=, \
  -e frame.number -e icmp.type -e icmp.ident -e icmp.seq -e data.len

# Errors only
tshark -r lab-icmp.pcapng -Y "icmp.type == 3 or icmp.type == 11" \
  -T fields -e frame.number -e icmp.type -e icmp.code

# One ping session
tshark -r lab-icmp.pcapng -Y "icmp.ident == 0x1234"
```

## Echo Requests and Replies

A ping session uses an identifier that is often derived from the process ID and a sequence number that increments for each probe. The reply copies both values. Wireshark uses them to add `icmp.resp_in` in the request and `icmp.request_in` in the reply. Two-pass analysis with `-2` improves these references.

To measure loss in a capture, count requests and replies with the same identifier. A request whose `icmp.resp_in` field is absent may have been unanswered, or its reply may have been filtered out of the capture. Always confirm capture completeness before reporting loss.

The data field is a pattern chosen by the ping implementation. It is not meaningful application data, but its length can be used to study fragmentation and maximum transmission unit behaviour.

## Error Messages and the Embedded IP Header

When a router or host cannot deliver a packet, it sends an ICMP error containing the first bytes of the original IP header plus at least eight bytes of payload. Wireshark decodes this embedded packet inside the ICMP node. Read it to learn which destination failed and which protocol was involved.

Fragmentation needed messages include a field indicating the maximum transmission unit of the constraining link. Path maximum transmission unit discovery depends on these messages. If a firewall drops them, connections can stall because the sender never learns the smaller limit. In a lab you can observe the messages by sending a large payload with the don't-fragment flag set.

Redirect messages are generated when a router learns that a better next hop exists. A host should update its routing table. Unexpected redirects in a prepared capture are worth investigating because they can be used to influence a host's routing decisions.

## Traceroute in Wireshark

A traceroute tool sends packets with increasing time-to-live values. Routers that decrement the value to zero reply with ICMP time exceeded. The final target typically replies with destination unreachable for a closed UDP port or an echo reply if ICMP echo is used.

In Wireshark the result is a series of time exceeded messages from different source addresses. The embedded IP header in each one reveals the original destination. The `ip.src` field of the error identifies the router that responded.

## Prepared PCAP Exercise

1. In a lab, ping a second VM with `ping -c 4 192.168.56.10` while capturing with `tshark -i enp0s8 -f "icmp" -a duration:15 -w lab-icmp.pcapng`.
2. Run `traceroute 192.168.56.10` if the lab topology has at least one router, or use a prepared capture that contains a traceroute.
3. Open the file and apply `icmp.type == 8`. Confirm four requests with increasing sequence numbers.
4. Apply `icmp.type == 0` and confirm the replies carry matching identifiers and sequence numbers.
5. Select a reply and find `icmp.request_in` in the tree. Confirm the referenced frame is the matching request.
6. Apply `icmp.type == 11` and read the embedded IP header to identify the original destination.
7. Run the TShark commands above and compare with the GUI.

```mermaid
flowchart TD
    A["Ping generates echo requests"] --> B["Replies carry matching identifier and sequence"]
    B --> C["Wireshark adds request and response references"]
    D["Traceroute generates time exceeded errors"] --> E["Embedded header reveals original destination"]
    C --> F["Verify with TShark field output"]
    E --> F
```

## Automation with Python

A script can count requests and replies per identifier to estimate loss in a prepared capture.

```python
"""Count ICMP echo requests and replies by identifier."""
import json
import subprocess

command = ["tshark", "-r", "lab-icmp.pcapng", "-Y", "icmp", "-T", "json"]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

counts = {}
for packet in packets:
    icmp = packet["_source"]["layers"].get("icmp", {})
    identifier = icmp.get("icmp.ident")
    kind = icmp.get("icmp.type")
    if identifier is None:
        continue
    entry = counts.setdefault(identifier, {"request": 0, "reply": 0})
    if kind == "8":
        entry["request"] += 1
    elif kind == "0":
        entry["reply"] += 1

for identifier, entry in counts.items():
    print(
        f"identifier {identifier}: "
        f"{entry['request']} requests, {entry['reply']} replies"
    )
```

The script ignores error messages that lack an identifier. Equal counts suggest no loss in the captured traffic; unequal counts require checking whether replies were filtered or generated elsewhere.

A second script extracts error messages and the embedded destination.

```python
"""List ICMP errors with type code and source address."""
import csv
import io
import subprocess

command = [
    "tshark", "-r", "lab-icmp.pcapng",
    "-Y", "icmp.type == 3 or icmp.type == 11",
    "-T", "fields", "-E", "header=y", "-E", "separator=,",
    "-e", "frame.number", "-e", "ip.src", "-e", "icmp.type",
    "-e", "icmp.code",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
for row in csv.DictReader(io.StringIO(result.stdout)):
    print(
        f"frame {row['frame.number']}: "
        f"from {row['ip.src']} type {row['icmp.type']} "
        f"code {row['icmp.code']}"
    )
```

For the embedded destination, add `-e ip.dst` with a layer selector if your version supports it, or read the JSON tree directly.

## Security Analysis

ICMP appears in several lab security exercises.

Ping sweeping sends echo requests to many addresses to discover live hosts. In a prepared capture, one source generating requests across a subnet in a short time is the pattern. Detection is rate and fan-out analysis; mitigation includes rate limiting and filtering ICMP at the perimeter where appropriate.

ICMP tunnelling hides data in the data field of echo requests and replies. Indicators include unusually large payloads, regular intervals, and payload content that does not match the standard ping pattern. A display filter on `data.len` combined with visual inspection of [[Packet-Bytes]] can surface the anomaly. Deeper analysis belongs to detection engineering.

Smurf-style amplification sends echo requests to a broadcast address with a spoofed source. In a prepared capture you would see many replies directed at one victim address. The remediation is to disable directed broadcast forwarding and filter spoofed sources.

Path maximum transmission unit manipulation uses forged fragmentation-needed messages to shrink a victim's effective packet size. Look for error messages with unexpected source addresses. Defences include validating that the embedded packet matches an outstanding connection.

> [!note]+ Detection and remediation
>
> All demonstrations use prepared captures or lab hosts. Detection means recognising patterns in traffic you are authorized to observe. Remediation means configuring your own firewalls, routers, and hosts.

## Common Errors

If ICMP traffic does not appear, check the capture filter. A filter such as `icmp` works on IPv4 only; for IPv6 use `icmpv6`.

If a reply seems to have no request, the capture may start after the request was sent. Correlation fields require both packets.

If error messages show an unexpected inner protocol, read the embedded header carefully. The outer IP destination is the router or host that generated the error, not the original target.

If all checksums appear bad, suspect checksum offloading rather than corrupt packets. The User's Guide explains this in its checksum section.

## Performance Notes

ICMP analysis is inexpensive. On a large capture, apply `icmp` before grouping by identifier in Python. Use two-pass analysis only when you need the generated reference fields.

## Summary

Wireshark decodes ICMP types, codes, identifiers, sequence numbers, and embedded error packets. Use `icmp.type` to separate echo traffic from errors, correlate pings with identifiers and sequence numbers, and treat unusual payload sizes or error patterns as leads in a prepared lab investigation. Automate with TShark JSON or field output.

## Worked Example: Analysing a Ping and a Failure

Open a prepared capture with four echo requests and replies. Apply `icmp.type == 8 or icmp.type == 0`. Each request has an identifier and a sequence number; the reply copies both. Wireshark adds `icmp.resp_in` to the request and `icmp.request_in` to the reply. Verify with `tshark -2` that these fields are populated.

Compare the data length of request and reply. They should match. If a reply is shorter, the network or a device trimmed the payload, which is unusual and worth investigating.

Now apply `icmp.type == 3 and icmp.code == 3`. A port-unreachable reply appears when a host receives a UDP datagram for a port with no listener. Expand the ICMP node and find the embedded IP header. It shows the original destination address and protocol, which tells you which connection failed. This is a common outcome when a lab client queries a service on the wrong port.

Apply `icmp.type == 3 and icmp.code == 4` next. Fragmentation-needed messages contain a value describing the maximum transmission unit of the constraining link. A client that ignores them may keep sending packets that are too large, producing repeated failures.

Finally, use `tshark -n -r lab-icmp.pcapng -Y "icmp" -T json` and confirm that the type and code values match what you read in the tree.

## ICMPv6 and Differences

IPv6 uses ICMPv6, with its own type and code values. Echo requests are type 128 and replies are type 129. Wireshark uses fields such as `icmpv6.type` and `icmpv6.code`, so the IPv4 filters in this note do not apply.

ICMPv6 also carries neighbour discovery and router advertisement messages that have no direct IPv4 ARP counterpart. These appear in ordinary lab captures even when no one is running ping. A filter on `icmpv6` shows them. Do not treat them as suspicious without understanding their role.

Error messages in ICMPv6 also embed the original packet. The same principle applies: read the inner header to identify the original destination.

## Time Exceeded and Traceroute

Traceroute relies on routers decrementing the time-to-live field and replying with type 11 when it reaches zero. Each response reveals a router address. In Wireshark, the time exceeded messages appear in order with increasing source addresses. The embedded IP header shows the original target.

Some implementations use UDP probes to high ports and expect a port-unreachable reply from the final destination; others use echo requests. The capture will look different depending on the tool. Check the embedded protocol field rather than assuming.

## Common Mistakes

Applying an IPv4 ICMP filter to IPv6 traffic is the first mistake. Use `icmpv6` and the correct type values.

Assuming a missing reply means a host is down is the second. Firewalls commonly filter ICMP. Check whether other protocols from the same host appear in the capture.

Confusing the outer and inner addresses in an error message is the third. The outer IP source is the device reporting the error; the inner header identifies the packet that caused it.

Finally, treating large echo payloads as malicious without evidence is a mistake. Some ping implementations use large defaults. Compare with the expected lab baseline and inspect the payload pattern.

## Further Practice

Use the prepared capture `lab-icmp.pcapng` for these exercises.

1. Count echo requests and replies per identifier and per sequence number. Confirm that each reply matches a request by both values, and report any mismatch.
2. Apply `icmp.type == 11` and list the source addresses of the responding routers in order. Explain how this relates to a traceroute performed in the lab.
3. Apply `icmp.type == 3 and icmp.code == 3` and read the embedded IP header. Identify the original destination and protocol that caused the error.

Record the filter and the time window for each count. A capture that ends before replies arrive will produce a misleading loss figure.

## Version and Compatibility Notes

ICMPv6 uses different field names and type values from ICMPv4. Confirm which protocol family a capture contains before applying filters. The display filters `icmp` and `icmpv6` are distinct.

The generated reference fields `icmp.request_in` and `icmp.resp_in` benefit from two-pass analysis. Use `-2` on a saved file when correlating packets; two-pass mode cannot be used on live traffic or pipes.

Error message formatting in the tree can vary between releases, especially for the embedded original packet. The numeric `icmp.type` and `icmp.code` fields are stable and should be used in scripts.

## References

- [Wireshark User's Guide, ICMP Dissection and Expert Information](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [Display Filter Reference, ICMP](https://www.wireshark.org/docs/dfref/i/icmp.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [RFC 792, Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-25.
- [RFC 4443, Internet Control Message Protocol for IPv6](https://www.rfc-editor.org/rfc/rfc4443) — IETF, 2006. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
