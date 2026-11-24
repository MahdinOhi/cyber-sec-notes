---
title: IPv4 Packet
aliases:
  - IPv4 Header
  - Internet Protocol Version 4 Packet
  - RFC 791
tags:
  - packet-analysis
  - ipv4
  - network-layer
  - rfc-791
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# IPv4 Packet

> [!info]+ Key idea
>
> The IPv4 packet is the central envelope of the internet. Its header carries the source and destination addresses, a time-to-live limit, fragment information, and a checksum that protects the header only. Because the header was designed for trust rather than authentication, source addresses can be forged and malformed fragments can be used to evade filters, making careful field-by-field reading essential for security analysis.

## Standards and purpose

IPv4 is defined in RFC 791, published in 1981. It provides a connectionless, best-effort service: each packet is handled independently, delivery is not guaranteed, and there is no built-in mechanism for retransmission or ordering. Those responsibilities belong to transport protocols such as TCP, described in [[TCP-Packet]]. IPv4's job is to move a packet from a source host to a destination host across a network of networks, using the addresses in its header and the routing decisions of intermediate devices.

A packet is the protocol data unit of the network layer. It is carried inside a data-link frame, most commonly Ethernet, and it carries a transport segment as its payload. The EtherType value 0x0800 tells the receiver that the Ethernet payload is IPv4. The encapsulation chain is shown below.

```mermaid
flowchart TD
    TCP["TCP segment or UDP datagram from transport layer"]
    IPV4["IPv4 header with addresses TTL and fragmentation fields"]
    ETH["Ethernet frame with destination and source MAC addresses"]
    TCP --> IPV4
    IPV4 --> ETH
```

## The IPv4 header field table

The table below follows the layout in RFC 791. A header without options is 20 bytes long. All multi-byte fields are in network byte order, most significant byte first.

| Field | Size in bits | Purpose and normal value |
|---|---:|---|
| Version | 4 | Set to 4 for IPv4 |
| Internet header length | 4 | Length of the header in 32-bit words; 5 for a header with no options, meaning 20 bytes |
| Differentiated services code point | 6 | Used for quality of service marking; commonly zero in ordinary traffic |
| Explicit congestion notification | 2 | Used by congestion control; commonly zero |
| Total length | 16 | Total size of header plus payload in bytes, maximum 65535 |
| Identification | 16 | A value assigned by the sender to help reassemble fragments |
| Flags | 3 | Bit 0 reserved and zero, bit 1 do-not-fragment, bit 2 more-fragments |
| Fragment offset | 13 | Position of this fragment in the original datagram, in units of 8 bytes |
| Time to live | 8 | Decremented by each router; packet is discarded when it reaches zero |
| Protocol | 8 | Identifies the payload protocol, for example 6 for TCP and 17 for UDP |
| Header checksum | 16 | Checksum over the header only, recomputed at each router because TTL changes |
| Source IP address | 32 | The IPv4 address of the sender |
| Destination IP address | 32 | The IPv4 address of the intended recipient |
| Options | Variable | Optional fields such as record route or timestamps; rare in modern traffic |
| Padding | Variable | Zero bits added so the header ends on a 32-bit boundary |

> [!note]+ The checksum covers only the header
>
> IPv4 does not protect the payload with a checksum. TCP and UDP have their own checksums that cover their headers and data, but a protocol without one, or a device that disables checksum validation, offers no integrity check at the IP layer. When reading a capture, a valid IP header checksum says nothing about whether the payload was altered.

## How fragmentation works

A link has a maximum transmission unit, abbreviated MTU, which is the largest packet it can carry. Ethernet commonly has an MTU of 1500 bytes. When an IPv4 packet is larger than the MTU of the next link and the do-not-fragment flag is not set, a router splits it into fragments. Each fragment carries its own IPv4 header with the same identification value. The fragment offset tells the receiver where the piece belongs, and the more-fragments flag indicates that more pieces follow. The receiver reassembles them using the identification, source, destination, and protocol fields.

Fragmentation is legitimate but troublesome. Firewalls that inspect only the first fragment may miss the payload in later fragments. Attackers have historically exploited overlapping fragments to evade intrusion detection systems or to crash systems that reassemble badly. Path MTU discovery uses the do-not-fragment flag and ICMP destination unreachable messages to find the largest packet that can travel without fragmentation, a process described in [[ICMP-Packet]].

> [!important]+ First fragment versus later fragments
>
> A firewall rule that checks TCP ports will see them in the first fragment, because the TCP header is at the start of the payload. Later fragments carry only data and an IP header with the same identification value. An analyser or filter that treats each fragment as a complete packet will misread later fragments as protocolless traffic. Reassembly is required for correct analysis.

## Time to live and its diagnostic value

The time-to-live field, abbreviated TTL, prevents packets from looping forever. Each router decreases it by one before forwarding. When it reaches zero, the router discards the packet and normally sends an ICMP time-exceeded message back to the source. The `traceroute` tool exploits this behaviour by sending packets with increasing TTL values and recording which router replies.

Typical initial TTL values are operating-system specific, commonly 64 for Linux and many UNIX systems, 128 for Windows, and 255 for some network equipment. By observing the TTL of an arriving packet and comparing it with the expected initial value, an analyst can estimate how many routers it crossed and sometimes infer the sender's operating system. This technique is imperfect because intermediate devices may change TTL behaviour and attackers can set it deliberately.

## Normal versus abnormal behaviour

Normal IPv4 traffic has consistent fields. The version is 4, the header length is at least 5 words, total length is at least 20 and at most 65535, a valid checksum is present, TTL is a plausible value that decreases along the path, and source addresses belong to the expected networks. Fragmentation is relatively uncommon on ordinary local traffic and more common across links with a small MTU.

Abnormal behaviour includes the following.

- Invalid header checksum, which usually indicates corruption or a crafted packet. Note that some network interface cards offload checksum calculation and may produce incorrect values that are an artefact of capture, a topic discussed in [[Packet-Capture-Linux]].
- Header length below 5 words or a total length inconsistent with the captured frame size. This may indicate a malformed packet or a truncated capture.
- TTL of zero or one arriving on a local link, or a TTL that is implausibly high for the claimed source distance.
- Overlapping fragment offsets, which are a classic evasion technique.
- The do-not-fragment flag combined with a packet larger than the path MTU, which leads to ICMP errors and possible denial of service.
- Reserved flag bit set, which should be zero.
- Source addresses that do not belong to the local network when the packet arrives from an external interface, which suggests spoofing.
- Protocol numbers that are unknown or unexpected for the environment.

> [!tip]+ Checksum offload artefact
>
> When a capture is taken on the host that generated a packet, checksum fields may appear wrong because the network card fills them in after the capture point. This is called checksum offload and is a well-known source of false alarms. Validate suspicious checksums by capturing on a separate monitoring host or on the wire.

## How attackers abuse IPv4

IP spoofing means placing a false source address in the header. Because IPv4 provides no authentication, any host with raw socket privileges can send a packet claiming to be from another address. Spoofing is used in denial-of-service attacks to hide the source, in reflection and amplification attacks to direct responses at a victim, and in certain session hijacking techniques. Defenders use ingress filtering, also called unicast reverse path forwarding, to drop packets whose source address could not have arrived on that interface. This is a router configuration topic in `01-Networking-Fundamentals/` and `03-Network-Security/`.

Fragmentation attacks have a long history. Overlapping fragments can confuse reassembly logic in a firewall or host, allowing a malicious payload to pass inspection and be reassembled differently at the destination. The Teardrop attack of the 1990s sent fragments with inconsistent offsets that crashed some operating systems. Modern systems are largely patched against these specific attacks, but fragment-based evasion remains a technique worth testing in a lab and checking for in an intrusion detection system.

TTL manipulation can be used to hide the origin of a packet or to attempt to bypass filters that assume a certain hop count. Some scanning tools set unusual TTL values as a side effect, which creates a detectable fingerprint. IP options such as record route or source routing have historically been used for reconnaissance and to influence path selection; source routing is disabled by default on most modern systems because it enables traffic interception.

Denial of service can also be achieved with malformed packets, with floods of packets with invalid checksums, or by exhausting the reassembly buffer with incomplete fragment sets. A related technique is the ping of death, where a fragmented ICMP payload would exceed the maximum packet size on reassembly; this is historical but illustrates the principle.

> [!warning]+ Authorized lab only
>
> Generate spoofed and malformed packets only in an isolated lab with owned hosts, using ranges such as 10.0.0.0/24. Never send traffic with forged source addresses to real systems and never target a public service. Use prepared captures or a controlled generator, and verify that defensive filtering blocks the traffic. Apply cleanup by removing any generator processes and restoring firewall settings.

## Detection and remediation

Detection starts with validating the fields that should be predictable. Ingress filtering at the network edge is the primary control against spoofing. On hosts, a firewall can drop incoming packets whose source address is one of the local reserved ranges. Intrusion detection systems reassemble fragments before inspection and alert on overlapping or excessively small fragments. Rate limiting and SYN cookies, described in [[TCP-Packet]], protect against flood variants.

The following commands inspect IPv4 fields in a prepared capture and on a live interface.

```bash
# List IP source and destination addresses with TTL and total length
tshark -r lab.pcap -Y ip -T fields -e frame.number -e ip.src -e ip.dst -e ip.ttl -e ip.len

# Show fragmented packets only
tshark -r lab.pcap -Y "ip.flags.mf == 1 || ip.frag_offset > 0" -T fields -e frame.number -e ip.id -e ip.frag_offset -e ip.flags.mf

# Show packets with a suspiciously low TTL
tshark -r lab.pcap -Y "ip.ttl <= 2" -T fields -e frame.number -e ip.src -e ip.ttl
```

The first command prints the core IPv4 fields for every IP packet. The second uses the more-fragments flag and a nonzero offset to find fragments, then prints the identification value used for reassembly. The third looks for very low TTL values, which on a local capture may indicate a packet that travelled too many hops or a deliberately set value. Field names follow Wireshark's display filter reference; syntax is explained in [[Packet-Filtering-Fundamentals]].

```python
from scapy.all import PcapReader, IP
from collections import Counter

ttls = Counter()
with PcapReader("lab.pcap") as reader:
    for pkt in reader:
        if IP in pkt:
            ttls[pkt[IP].ttl] += 1

for ttl, count in sorted(ttls.items()):
    print(f"TTL {ttl}: {count} packets")
```

This Scapy script counts packets by TTL. A normal local capture usually shows one or a few dominant initial TTL values with small decreases. A wide spread may indicate traffic from many operating systems, deliberate manipulation, or traffic that crossed different path lengths. The script uses streaming input and is a small example of the patterns in [[Packet-Analysis-Automation]]. A dpkt equivalent would read `dpkt.ip.IP` from the buffer and access the same fields, as shown in [[PCAP-Analysis]].

## Practical lab workflow

1. Generate ordinary traffic between two lab hosts with `ping` and a TCP connection, and capture it as described in [[Packet-Capture-Linux]].
2. In Wireshark or tshark, expand the IPv4 header of a single packet and compare every field with the table above.
3. Use `ping -s` with a payload larger than the MTU on a lab path to observe fragmentation, and confirm the identification and offset fields in the capture.
4. Use `traceroute` to a lab destination and observe the ICMP time-exceeded messages and the TTL values in the probe packets.
5. In the lab only, generate a packet with a forged source address and verify that your edge filter or host firewall drops it.
6. Check the capture for offload artefacts by comparing with a capture taken from a third monitoring host.
7. Restore firewall and generator settings during cleanup.

## Advanced considerations

IPv4 and IPv6 will coexist for the foreseeable future, and dual-stack hosts run both. An analyst must not assume that an IPv4 header is present in every frame; the EtherType will be 0x86DD for IPv6. Tunnelling technologies such as GRE, IP-in-IP, and Teredo carry one IP version inside another, producing nested headers. A capture at a tunnel endpoint shows both the outer and inner addresses, and only the outer ones are visible to intermediaries. The IPv6 packet structure is described in [[IPv6-Packet]].

Differentiated services code point values are used by quality-of-service policies. An attacker may mark traffic with a high-priority value to obtain preferential treatment, so some networks remark or reset these bits at the edge. Monitoring for unexpected DSCP values is a small but useful check.

Large captures can be summarised by IP address using statistics windows in Wireshark, which is faster than reading packets one by one. The interpretation of those summaries belongs to [[Network-Traffic-Baselines]], where normal distributions are established before anomalies are hunted.

## Common mistakes when reading IPv4 headers

The first mistake is treating the header length and total length as the same thing. The header length is in 32-bit words and counts only the header; the total length is in bytes and counts header plus payload. A header value of 5 means 20 bytes, not 5 bytes. Confusing the two leads to reading the TCP header from the wrong offset, which produces nonsense.

A related mistake is assuming the header is always 20 bytes. Options can extend it up to 60 bytes, so the data offset must always be derived from the header length field. In practice options are uncommon on ordinary traffic, which is why the mistake often goes unnoticed until an unusual packet appears.

The second mistake is trusting a checksum reported by a capture taken on the sending host. Because checksum offload fills in the value after the capture point, a packet can appear corrupt in the file while being correct on the wire. This artefact is described in [[Packet-Capture-Linux]] and is a frequent source of false findings. Confirm with a capture from a monitoring host before reporting a checksum error.

The third mistake is treating TTL as a precise measure of distance. Initial values differ by operating system, some devices decrement differently, and attackers set TTL deliberately. A TTL of 64 at the destination could mean a Linux host on the local network or a host many hops away that started with a higher value. Use TTL as a clue and a baseline metric, not as proof of topology.

The fourth mistake is forgetting that fragmentation changes what a later packet contains. A fragment after the first does not carry the TCP or UDP header, so a display filter for a port will not match it. Analysts who filter by port and then conclude that no fragmented traffic exists have made a category error. Filter on the IP identification value or reassemble the datagram first, as discussed in [[Packet-Filtering-Fundamentals]].

Finally, do not assume that a valid header means a trustworthy source. Every field in an IPv4 header is written by the sender, except those changed by routers. Spoofing is trivial with raw sockets, so a source address is a claim. Anti-spoofing controls and correlation with switch-port information are what turn that claim into evidence.

## Where to go next

Read [[IPv6-Packet]] for the modern replacement, [[TCP-Packet]] and [[UDP-Packet]] for the protocols carried inside IPv4, and [[ICMP-Packet]] for the error messages that support it. Authoritative background on IP addressing and subnetting is in `01-Networking-Fundamentals/`.

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, 1981. Accessed 2026-11-25.
- [RFC 1191: Path MTU Discovery](https://www.rfc-editor.org/rfc/rfc1191) — IETF, 1990. Accessed 2026-11-25.
- [RFC 2827: Network Ingress Filtering](https://www.rfc-editor.org/rfc/rfc2827) — IETF, 2000. Accessed 2026-11-25.
- [Wireshark: IP Dissector](https://www.wireshark.org/docs/dfref/i/ip.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Network Denial of Service](https://attack.mitre.org/techniques/T1498/) — MITRE, current. Accessed 2026-11-25.
