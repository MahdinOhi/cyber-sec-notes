---
title: Protocol Dissection
aliases:
  - Wireshark Protocol Dissection
  - Dissectors and the Protocol Tree
tags:
  - wireshark
  - tools
  - protocols
  - internals
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Protocol Dissection

> [!info]+ Key idea
>
> Dissection is the process of turning raw packet bytes into a nested tree of named protocols and typed fields. Wireshark does this by chaining small parsers called dissectors, each of which reads one layer and hands the rest of the bytes to the next dissector. Every field you can filter on originates in this tree.

## Introduction

A capture file contains bytes and timestamps. It does not contain the words "DNS query" or "TCP SYN". Those interpretations are produced by Wireshark at analysis time. Dissection is the heart of the tool, and understanding it explains why the Packet Details pane looks the way it does, why some packets are labelled malformed, and why display filters can reach deeply into a protocol.

The design has been stable since the Ethereal project. Each supported protocol has a dissector, a piece of code that knows the protocol's layout. When a packet arrives, Wireshark starts with a dissector chosen from the capture's link-layer type, then follows pointers to other dissectors based on values in the headers. This is called the dissector chain.

> [!warning]+ Authorized use only
>
> Dissect only captures you made in a lab or files prepared for the course. A crafted packet can trigger bugs in a dissector, so keep Wireshark updated and treat untrusted captures as potentially hostile input.

## The Dissector Chain

For a typical Ethernet frame carrying a DNS query over UDP and IPv4, the chain looks like this.

```mermaid
flowchart TD
    A["Ethernet dissector reads EtherType 0x0800"] --> B["IPv4 dissector reads protocol 17"]
    B --> C["UDP dissector reads destination port 53"]
    C --> D["DNS dissector decodes question and answer sections"]
    D --> E["Typed fields added to protocol tree"]
    A --> F["Other EtherTypes lead to ARP IPv6 or VLAN"]
    B --> G["Other protocol numbers lead to TCP ICMP or IGMP"]
```

Each step uses a value from the current header to select the next parser. The Ethernet dissector reads the two-byte EtherType field. The value `0x0800` means IPv4 and `0x86dd` means IPv6. The IPv4 dissector reads the one-byte protocol field; 6 means TCP, 17 means UDP, and 1 means ICMP. The UDP dissector reads the destination port; 53 is commonly DNS. These mappings are held in dissector tables.

## Dissector Tables and Decode As

A dissector table is a lookup from a selector value to a dissector. Common tables include `ethertype`, `ip.proto`, `tcp.port`, and `udp.port`. When a dissector finishes its own header, it calls the appropriate table with the selector value and the remaining bytes.

This mechanism is reliable but not perfect. Applications sometimes use non-standard ports, and protocols can be encapsulated in tunnels. For those cases Wireshark offers Decode As, a manual override that tells the tool to treat a given port or EtherType as a chosen protocol. The override is per capture file or per profile and does not change the packets.

```bash
# List registered dissectors and their abbreviations
tshark -G dissectors | head -n 25

# List dissector tables such as tcp.port and udp.port
tshark -G decodes | head -n 25

# Print full dissection of one packet from a prepared file
tshark -r lab-dns.pcapng -c 1 -V

# Print full details for DNS and IP only, with top-level lines for others
tshark -r lab-dns.pcapng -c 1 -O dns,ip -V
```

The `-G` options dump internal glossaries and are read-only. The `-V` option prints the complete protocol tree, which is the command-line equivalent of expanding every node in the GUI. `-O` limits the detail to chosen protocols using their filter abbreviations, which keeps output manageable for a specific analysis task.

In the GUI, open Analyze, then Decode As, add a field such as `tcp.port`, enter the value, and choose a protocol from the list. Use this only when you have a reason, because a wrong decode produces misleading fields.

## Heuristic Dissectors

Not every protocol has a dedicated port or EtherType. A heuristic dissector inspects the first bytes of a payload and decides whether it recognises the protocol. Wireshark tries enabled heuristics in order until one accepts the data.

Heuristics are useful for protocols that can run on arbitrary ports, but they can produce false positives. If a packet is decoded as the wrong protocol, check whether a heuristic is responsible by examining the top-level line in the protocol tree, then disable it in the Enabled Protocols dialog or correct the decode with Decode As.

## Buffers, Bounds and Malformed Packets

Dissectors do not read arbitrary memory. Packet data is held in a structure called a `tvbuff`, which tracks length and reports an exception if a dissector asks for bytes beyond the available data. When that happens, Wireshark marks the packet with a warning such as "Malformed Packet" or "Packet size limited during capture" and adds an expert entry.

The second message is common when the snapshot length was too small. The header fields are present but the payload was cut off. This is not a corrupt capture; it is a capture configuration issue described in [[Capture-Interfaces]]. The first message can indicate a genuinely broken packet or a dissector misunderstanding caused by a wrong decode.

> [!tip]+ Check the bytes before trusting the tree
>
> When a packet looks strange, open it and compare the Packet Details pane with the Packet Bytes pane described in [[Packet-Bytes]]. If the highlighted bytes do not match the field, suspect a wrong decode or a malformed packet rather than a Wireshark bug.

## Reassembly

Some protocols split one logical message across several packets. IP fragmentation divides a large datagram into fragments identified by an IP identifier, flags, and fragment offset. TCP segmentation divides a byte stream into segments with sequence numbers. Wireshark reassembles these pieces so that a dissector sees the complete message.

Reassembly has consequences. A DNS response that spans two UDP datagrams appears as one logical response, and a HTTP request split across several TCP segments is shown as one request. The packet details may contain a reassembled tab in the byte view, and expert entries can report "Unreassembled Fragmented Packet" when a piece is missing.

Two-pass analysis, enabled with `-2` in TShark, lets Wireshark fill in fields that depend on later packets, such as "response in frame". It requires a seekable input file and cannot be used on a live capture or a pipe.

## Fields Added by Analysis

Not every field in the tree comes straight from the wire. Some are calculated by the analysis engine. TCP analysis fields such as `tcp.analysis.retransmission` and `tcp.analysis.ack_rtt` are added after comparing segments in the conversation. Expert information fields are added when warnings occur. These fields are still available to display filters because they live in the same typed field database.

This distinction matters when you ask why a filter matched. A field like `dns.qry.name` is decoded from bytes. A field like `tcp.analysis.retransmission` is inferred by Wireshark from sequence numbers and timing. Both are valid, but they have different reliability depending on capture completeness.

## Important Fields by Layer

The following table lists the fields most often inspected at each layer of a normal lab packet. Protocol-specific notes in this directory explain their meaning in much greater depth.

| Layer | Field abbreviation | What it carries |
|---|---|---|
| Frame | `frame.number`, `frame.len`, `frame.time` | Capture metadata assigned by Wireshark |
| Ethernet | `eth.src`, `eth.dst`, `eth.type` | MAC addresses and EtherType |
| IPv4 | `ip.src`, `ip.dst`, `ip.proto`, `ip.ttl`, `ip.id`, `ip.flags` | Addressing, next protocol, lifetime, fragmentation |
| IPv6 | `ipv6.src`, `ipv6.dst`, `ipv6.nxt` | Addressing and next header |
| TCP | `tcp.srcport`, `tcp.dstport`, `tcp.seq`, `tcp.ack`, `tcp.flags`, `tcp.window_size` | Connection identity, reliability and flow control |
| UDP | `udp.srcport`, `udp.dstport`, `udp.length`, `udp.checksum` | Connectionless transport |
| ICMP | `icmp.type`, `icmp.code`, `icmp.ident`, `icmp.seq` | Diagnostic message type and identifiers |

Always start reading a packet from the top of the tree downward. The outer layers tell you which inner layers to expect, and the field abbreviations you need for filters are visible at every node.

## Controlling Dissection

Wireshark provides several ways to influence what is dissected.

The Enabled Protocols dialog lists every dissector with a checkbox. Disabling one prevents it from being used, which can help when a heuristic keeps misclassifying traffic. Re-enabling it restores normal behaviour.

Preferences for individual protocols let you change details such as which ports are considered HTTP. These settings are stored in the active configuration profile, covered in [[Profiles]], so a change can follow you into every capture or be isolated to one task.

TShark can temporarily override preferences with `-o`, for example to change a port list for a single run. Because TShark does not save preferences, this is safe for scripts.

## Prepared PCAP Exercise

Use a prepared capture containing a DNS query, a TCP handshake, and a local HTTP request. Generate it in the lab as follows.

1. Start a local HTTP server on `127.0.0.1:8000`.
2. Start `tshark -i lo -a duration:15 -w lab-dissect.pcapng`.
3. Run `curl http://127.0.0.1:8000/` and a DNS lookup for a name ending in `.lab.internal` if a lab resolver is available.
4. Open the file in Wireshark and select a DNS packet. Expand Ethernet, IPv4, UDP, and DNS in turn.
5. Right-click `dns.qry.name` and choose Prepare as Filter, then Selected. Observe the generated expression.
6. Repeat for a TCP SYN packet and identify `tcp.flags.syn` in the tree.
7. From the command line, run `tshark -r lab-dissect.pcapng -c 1 -V` and compare the output with the GUI tree.
8. Run `tshark -r lab-dissect.pcapng -Y "dns" -T json` and locate the `dns` key inside `_source.layers`.

```mermaid
flowchart TD
    A["Open prepared capture"] --> B["Select a DNS packet"]
    B --> C["Expand each protocol layer"]
    C --> D["Right click a field to build a filter"]
    D --> E["Verify the same field in TShark JSON"]
```

The exercise reinforces that the GUI tree, display filters, and TShark output are three views of the same dissection result.

## Automation with Python

A script can use TShark's JSON output to walk the layers of each packet and report which protocols were recognised. This is a practical way to verify dissection across a whole file.

```python
"""Report the protocol chain for each packet using TShark JSON output."""
import json
import subprocess

command = [
    "tshark", "-r", "lab-dissect.pcapng", "-c", "10", "-T", "json"
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

for packet in packets:
    layers = packet["_source"]["layers"]
    chain = [name for name in layers if not name.startswith("_")]
    number = layers.get("frame", {}).get("frame.number", "unknown")
    print(f"frame {number}: " + " -> ".join(chain))
```

JSON keys that begin with an underscore are internal metadata, so the script filters them out. The remaining keys are protocol abbreviations in the order they appear in the tree.

A second script checks for malformed packets by looking for a specific expert field.

```python
"""Find packets carrying the malformed-packet expert field."""
import json
import subprocess

command = [
    "tshark", "-r", "lab-dissect.pcapng", "-T", "json",
    "-Y", "_ws.malformed",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)
print(f"Malformed packets found: {len(packets)}")

for packet in packets[:5]:
    layers = packet["_source"]["layers"]
    number = layers.get("frame", {}).get("frame.number", "unknown")
    print(f"inspect frame {number} in the Packet Bytes pane")
```

The field `_ws.malformed` is generated by the analysis engine when a dissector cannot parse the data. Capping the printed list at five keeps the output readable.

## Troubleshooting Dissection Problems

If a packet shows only "Data" as its top protocol, no dissector recognised the payload. Check the port or EtherType and try Decode As. If a field you expect is missing, confirm the protocol is enabled and that the packet is complete. If a field has a name different from a tutorial, check the version with `tshark --version` and search the Display Filter Reference.

If TShark output differs from the GUI, confirm both use the same configuration profile. A profile with custom decode settings can change results. Use `-C` to select a named profile explicitly in scripts.

## Performance Considerations

Dissection is CPU-intensive because every field is decoded whether or not you look at it. For large captures, narrow the packet set with a display filter before opening detail views, use `-O` in TShark to limit detail to the protocols you care about, and avoid enabling unnecessary heuristics. Two-pass analysis doubles work and should be used only when fields such as response references are required.

## Summary

Dissection turns bytes into a typed protocol tree by chaining dissectors through lookup tables and heuristics. Every filter field comes from that tree, and some fields are added by analysis rather than read from the wire. Learn to follow the chain from Ethernet inward, verify surprising results against the raw bytes, and use Decode As only with a clear reason.

## Worked Example: Following One Packet Through the Chain

Select a DNS query in a prepared capture and read the tree from the top down. The Frame node reports a length and timestamp assigned by the capture process. The Ethernet node shows a destination MAC, a source MAC, and an EtherType of `0x0800`. That EtherType is the selector that chose IPv4 from the ethertype table.

The IPv4 node shows a protocol field of 17. That value selects UDP from the IP protocol table. The UDP node shows a destination port of 53, which selects DNS from the UDP port table. The DNS node then decodes the transaction identifier, flags, and question section into fields such as `dns.qry.name`.

Now change one value mentally. If the EtherType had been `0x86dd`, the next node would be IPv6 and the field names would change to `ipv6.src` and `ipv6.nxt`. If the IP protocol had been 6, the next node would be TCP and you would see sequence numbers and flags. If the destination port had been 8000, the DNS dissector would not run at all unless Decode As forced it.

This exercise makes a practical rule clear: the outer layers decide which inner layers are possible. When a packet decodes unexpectedly, start at the top of the tree and find the first selector that differs from your expectation.

## Dissection and Reassembly in Depth

Reassembly changes the shape of the tree. When an application message spans several TCP segments, Wireshark presents a single logical packet whose top-level application node represents the whole message. A reassembled tab in the byte view shows the combined data, as described in [[Packet-Bytes]]. Display filters are evaluated against fields from the reassembled message, not from one segment.

This has an important consequence for capture filters. A kernel filter sees individual frames and knows nothing about reassembly. A capture filter can select a port, but it cannot select a message whose decoded content spans packets. That is why a broad capture filter followed by a precise display filter is the standard workflow.

Two-pass analysis improves generated fields such as response references and reassembly dependencies. It requires a seekable file. When reading from a pipe or capturing live, those fields may be absent even though the packets are present.

Dissectors can also add expert messages when they encounter unexpected data. Those messages are covered in [[Expert-Information]]. A malformed packet warning is a statement about parsing, not necessarily about the network.

## Common Mistakes

Expecting a dissector to guess every protocol is the first mistake. Unknown ports produce a Data node. Use Decode As with a clear reason and remove it when the task changes.

Assuming a field name from a tutorial is current is the second. Names change across releases. Confirm with `tshark -G fields` or by right-clicking a field in the GUI, as described in [[Packet-Details]].

Disabling too many protocols can hide traffic you later need. Record what you disabled and keep a neutral profile for verification, as explained in [[Profiles]].

Finally, trusting a decoded field without checking the bytes is a mistake when the result is surprising. The byte view in [[Packet-Bytes]] is the ground truth.

## References

- [Wireshark Developer's Guide](https://www.wireshark.org/docs/wsdg_html_chunked/) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark User's Guide, Advanced Topics and Packet Reassembly](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation, current. Accessed 2026-11-25.
- [wireshark-filter(4) manual page](https://www.wireshark.org/docs/man-pages/wireshark-filter.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark source repository](https://gitlab.com/wireshark/wireshark) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark official website](https://www.wireshark.org/) — Wireshark Foundation, current. Accessed 2026-11-25.
