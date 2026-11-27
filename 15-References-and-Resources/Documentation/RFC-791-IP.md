---
title: "RFC 791 — Internet Protocol (IPv4)"
module: References and Resources
category: Documentation
resource_type: rfc
difficulty: beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - rfc
  - ipv4
  - networking
  - internet-standard
  - packet-switching
url: https://www.rfc-editor.org/rfc/rfc791
related_modules:
  - 01-Networking-Fundamentals
  - 03-Network-Security
---

# RFC 791 — Internet Protocol (IPv4)

> [!info]+ Key idea
>
> RFC 791 defines IPv4, the connectionless packet delivery service that carries data across interconnected networks. It specifies addressing, fragmentation, and the 20-byte base header, but it deliberately does not provide reliability or flow control.

## Verified identification

Before using any RFC, record its identity from the RFC Editor. Metadata below was checked on the RFC Editor info page and the RFC text page on 2026-11-27.

| Field | Verified value |
|---|---|
| RFC number | 791 |
| Exact title | Internet Protocol |
| Publication date | September 1981 |
| Author | J. Postel |
| Standardization status | Internet Standard (STD 5) |
| Obsoletes or replaces | Replaces RFC 760 and IENs 128, 123, 111, 80, 54, 44, 41, 28, 26 |
| Updated by | RFC 1349, RFC 2474, RFC 6864 |
| Official text | https://www.rfc-editor.org/rfc/rfc791 |
| Official info page | https://www.rfc-editor.org/info/rfc791 |

> [!note]+ What Internet Standard means
>
> Internet Standard is the highest maturity level in the IETF standards process. A document reaches this level only after wide deployment and demonstrated interoperability. STD 5 is the designation of the Internet Protocol in the official Internet standards registry. The number STD 5 is not the RFC number; it is a separate permanent standard identifier.

## Why this document exists

In the late 1970s, researchers needed a common way to connect different packet-switched networks. The earlier ARPA Internet Protocol specification went through six editions before this September 1981 version. Jon Postel edited it as a DoD standard. The goal was a minimal, shared layer that could move blocks of data, called datagrams, between hosts attached to different networks.

The design choice that matters most is what the protocol does not do. RFC 791 explicitly states that the Internet Protocol has no mechanisms for end-to-end reliability, flow control, or sequencing. Those jobs belong to a host-to-host protocol above it, such as [[RFC-793-TCP]]. Keeping the lower layer simple made it possible to connect many different network technologies, from local Ethernet-style networks to the ARPANET.

The document is short enough to read in one sitting but dense with design decisions. It is the primary source whenever someone asks why IPv4 headers look the way they do, why fragments exist, or why a packet has a time limit.

## The datagram model

A datagram is an independent unit of data. RFC 791 treats every internet datagram as an entity unrelated to any other datagram. There are no connections and no logical circuits at this layer. Each datagram carries its own source address and destination address, so network devices can forward it without remembering previous packets.

This model has two consequences. First, packets may arrive out of order, be duplicated, or be lost, and IP does not notice. Second, any higher layer that needs order or reliability must add it. That split of responsibility is the foundation of the TCP/IP architecture described in `01-Networking-Fundamentals/`.

The protocol implements two basic functions only:

- Addressing: the internet module uses the destination address in the header to choose a path toward the destination. This choice is called routing.
- Fragmentation and reassembly: when a datagram is too large for the next network, a gateway splits it, and the destination host puts the pieces back together.

Four header mechanisms support the service: Type of Service, Time to Live, Options, and the Header Checksum.

## The IPv4 header

The base header is 20 bytes long. Options can extend it to a maximum of 60 bytes. The table below lists each field in wire order.

| Field | Size | Purpose |
|---|---|---|
| Version | 4 bits | Identifies the header format. The value 4 describes IPv4. |
| IHL | 4 bits | Internet Header Length in 32-bit words. Minimum correct value is 5, which equals 20 bytes. |
| Type of Service | 8 bits | Requests quality of service such as low delay or high reliability. Later RFCs redefined this field. |
| Total Length | 16 bits | Length of header plus data in octets. Maximum is 65,535 octets. |
| Identification | 16 bits | Helps the receiver group fragments from the same original datagram. |
| Flags | 3 bits | Includes the Don't Fragment and More Fragments bits. |
| Fragment Offset | 13 bits | Position of this fragment in the original datagram, measured in 8-octet blocks. |
| Time to Live | 8 bits | Upper bound on datagram lifetime. Each router decreases it. |
| Protocol | 8 bits | Identifies the next-level protocol in the payload, for example TCP or UDP. |
| Header Checksum | 16 bits | Detects corruption of the header only. Recomputed at each hop. |
| Source Address | 32 bits | Internet address of the sender. |
| Destination Address | 32 bits | Internet address of the recipient. |
| Options | Variable | Optional control functions such as source routing and timestamps. |
| Padding | Variable | Ensures the header ends on a 32-bit boundary. |

Two details often confuse beginners. First, the header checksum covers only the header, not the payload. A corrupted payload is detected by a higher layer such as TCP or UDP. Second, Total Length counts the header and the data together, while Fragment Offset counts only data in 8-byte units. Mixing those two units is a common source of errors when writing packet parsers.

RFC 791 requires every host to accept datagrams of at least 576 octets, whether whole or fragmented. This value allows a 512-octet data block plus a 64-octet header. Senders should not send larger datagrams unless they know the destination can accept them.

## Addressing in RFC 791

An address is a fixed length of four octets, or 32 bits. The address begins with a network number and continues with a local address, called the rest field. The original document defines three classes, distinguished by the leading bits:

- Class A: leading bit 0, then 7 bits of network and 24 bits of host.
- Class B: leading bits 10, then 14 bits of network and 16 bits of host.
- Class C: leading bits 110, then 21 bits of network and 8 bits of host.
- The leading bits 111 are an escape to an extended addressing mode that the document leaves undefined.

Classful addressing was later replaced by classless addressing and CIDR. When reading RFC 791, treat the class discussion as historical background. The modern interpretation of the address field comes from later standards, not from this section. This is a good example of the rule in `15-References-and-Resources/LEARNING-PLAN.md`: never assume an old RFC is current.

The text also distinguishes names, addresses, and routes. A name says what we seek, an address says where it is, and a route says how to get there. IP primarily handles addresses. Higher layers map names to addresses, and lower layers map addresses to routes. That sentence explains why DNS ([[RFC-1035-DNS]]) and IP are separate systems.

## Fragmentation and reassembly

Fragmentation happens when a datagram must cross a network whose maximum packet size is smaller than the datagram. A gateway creates two or more new datagrams, copies the header fields, and divides the data on an 8-octet boundary. It sets More Fragments on all but the last piece and computes each Fragment Offset.

The receiver reassembles fragments that share the same values for identification, source, destination, and protocol. It places each piece at the position given by its offset. The first fragment has offset zero, and the last has More Fragments cleared.

If the Don't Fragment bit is set, the gateway must not fragment the datagram. Instead it discards the datagram. Modern Path MTU Discovery depends on this behavior together with ICMP error messages.

> [!warning]+ Security relevance of fragmentation
>
> Fragmentation has been used in evasion techniques because a reassembled packet can differ from what a simple filter inspects. Overlapping fragments and tiny fragments are classic examples. When studying these attacks in `03-Network-Security/`, use an isolated lab and synthetic traffic only.

## Forwarding walkthrough

The following diagram shows the path of one datagram from an application on host A to an application on host B through one gateway. Both IP modules and both local network interfaces play a part.

```mermaid
flowchart TD
  A["Application on host A prepares data"] --> B["IP module builds datagram header"]
  B --> C["Local network interface adds local header"]
  C --> D["Gateway strips local header"]
  D --> E["Gateway reads destination address and chooses next network"]
  E --> F["Gateway adds header for second network"]
  F --> G["Host B local interface strips local header"]
  G --> H["Host B IP module delivers data to application"]
```

Read the diagram as a layering exercise. The IP header stays with the datagram end to end, while local network headers change at every hop. That distinction explains why an IP address is stable across a route but a hardware address is not.

## Practical observation

RFC 791 is best studied with real packet captures in a lab. The commands below assume a Linux host on a network you control.

```bash
# Capture one IPv4 packet and show the full header
sudo tcpdump -i eth0 -c 1 -vv ip

# Show only packets with the Don't Fragment bit set
sudo tcpdump -i eth0 'ip[6:2] & 0x4000 != 0'

# Display the current interface MTU
ip link show eth0
```

The first command prints version, header length, total length, identification, flags, TTL, protocol, and checksum. Compare that output with the field table above. The second command uses a byte offset filter to test the DF bit. The third command reports the Maximum Transmission Unit, which is the practical reason fragmentation exists.

In Wireshark, the display filter `ip.version == 4` isolates IPv4 packets. A filter such as `ip.flags.mf == 1` shows fragments with the More Fragments bit set. Both filters appear in `15-References-and-Resources/Cheat-Sheets/Wireshark-Filters-Cheat-Sheet.md`.

## Security considerations

IPv4 was designed for an environment of mutually trusting research networks. Several properties matter for security work:

- The source address is not authenticated. Spoofing is possible unless other controls are in place.
- The header checksum is not a cryptographic integrity check. It detects accidental corruption only.
- Options such as source routing can influence paths. Many networks block them for that reason.
- Broadcast and fragmentation behavior can be abused for amplification and evasion.

None of these are bugs in the specification as written; they are consequences of a minimal design. Defenses such as ingress filtering, unicast reverse path forwarding, and fragment inspection were developed later and belong in `03-Network-Security/`.

## Relationship to other RFCs

RFC 791 replaced RFC 760. Three later RFCs update it: RFC 1349, RFC 2474, and RFC 6864. RFC 2474 redefined the Type of Service field as Differentiated Services. RFC 6864 updated the Identification field behavior to reduce ambiguity in fragmentation. When a note in this vault discusses DSCP or modern fragmentation, the citation should go to the updating RFC, not to RFC 791 alone.

For the transport layer that uses IP, read [[RFC-793-TCP]] and [[RFC-768-UDP]]. For the overall library, see [[RFC-Index]] and [[IETF-RFC-Documentation]]. The automation guide [[Parse-RFC-Metadata]] explains how to fetch this kind of metadata automatically.

## Limitations and common misconceptions

- The document describes version 4 only. IPv6 is a separate specification, not an extension of this text.
- The classful address scheme is obsolete. Do not use it to plan modern networks.
- IP does not guarantee delivery. Saying "IP is reliable" is incorrect.
- The Time to Live field is measured in seconds in the original text, but every processing hop must decrease it by at least one. In practice it behaves as a hop limit.

## Related vault notes

- `01-Networking-Fundamentals/`: datagram model, addressing, and subnetting background.
- `03-Network-Security/`: spoofing defenses, filtering, and fragmentation attacks.
- `15-References-and-Resources/Cheat-Sheets/TCP-IP-Cheat-Sheet.md`: command reference for IP inspection.

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — RFC Editor, September 1981. Accessed 2026-11-27.
- [RFC 791 info page](https://www.rfc-editor.org/info/rfc791) — RFC Editor, status and update relationships. Accessed 2026-11-27.
- [RFC Editor home](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
