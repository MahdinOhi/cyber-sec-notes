---
title: Internet Protocol (IP)
aliases:
  - IP
  - IPv4
  - Internet Protocol
tags:
  - networking
  - protocols
  - layer-3
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Internet Protocol (IP)

> [!info]+ Key idea
>
> IP is the core network-layer protocol that moves packets across networks on a best-effort basis. It defines addressing, packet structure, fragmentation, and a time limit for packets. It is connectionless, offers no delivery guarantees, and does not use ports, which belong to TCP and UDP.

## Introduction: the job of IP

The Internet Protocol is the foundation of the TCP/IP suite. Its job is simple to state but powerful in effect: take a packet from a source host and move it across one or more networks to a destination host, using only the destination IP address. IP is specified for IPv4 in RFC 791 (1981).

IP provides a connectionless, best-effort service:

- Connectionless means no connection is set up before data is sent. Each packet is handled independently, and packets in the same flow may take different paths.
- Best-effort means IP tries to deliver the packet but promises nothing. It does not guarantee delivery, ordering, or that a packet is delivered only once. Packets may be lost, duplicated, delayed, or delivered out of order.

This design is intentional. By keeping IP simple and not requiring reliability at the network layer, the internet can scale to billions of devices. Reliability, when it is needed, is added by transport protocols such as TCP, which sits above IP and is described in [[TCP]]. Applications that prefer speed over reliability use [[UDP]] instead.

> [!important]+ IP does not use ports
>
> Ports are an invention of the transport layer. IP itself has a Protocol field that identifies the next protocol up (TCP, UDP, ICMP, and so on), but it has no port numbers. An IP packet contains a source address, a destination address, and a payload. If you see ports in a Wireshark capture, you are looking at the TCP or UDP header inside the IP packet, not at IP itself.

## Where IP operates

IP is a Layer 3 (network layer) protocol. It is the protocol that routers examine when making forwarding decisions. When a host wants to send data to an address outside its local network, it hands the data to IP, which adds a header and passes the packet to the link layer for delivery to the next hop (the next router on the path). Each router along the way examines the destination address, decrements a timer field called TTL, and forwards the packet toward its destination. This end-to-end journey is described in [[Traceroute-and-Packet-Forwarding]].

On the local network, IP relies on other protocols to figure out hardware addresses: IPv4 uses ARP (see [[ARP]]) and IPv6 uses Neighbor Discovery (see [[IPv6-Neighbor-Discovery]]). IP also relies on ICMP for error reporting (see [[ICMP]]).

## The IPv4 header, field by field

An IPv4 packet begins with a header that is normally 20 bytes long, growing to a maximum of 60 bytes if options are present. The header contains everything a router needs to forward the packet.

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Version|  IHL  |   DSCP/ECN (TOS)     |         Total Length        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Identification              |Flags|   Fragment Offset    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Time to Live |    Protocol         |       Header Checksum       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Source Address (32 bits)                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                 Destination Address (32 bits)                    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|             Options (if any)          |        Padding           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         Payload (TCP/UDP/ICMP...)                |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

Each field has a specific role:

- Version (4 bits): the IP version. It is `4` for IPv4, which tells devices how to interpret the rest of the header.
- IHL, Internet Header Length (4 bits): the length of the header measured in 32-bit words. The minimum value is `5`, meaning 20 bytes. A larger value indicates options are present.
- DSCP/ECN (8 bits): the Differentiated Services Code Point (6 bits) and Explicit Congestion Notification (2 bits). Originally called the Type of Service field, these bits let networks mark packets for priority handling (DSCP) and signal congestion without dropping packets (ECN). Quality-of-service configurations use these bits.
- Total Length (16 bits): the total size of the packet in bytes, including the header and the data. With 16 bits, the maximum is 65,535 bytes.
- Identification (16 bits): a value assigned by the sender that helps group fragments of the same original packet together during reassembly.
- Flags (3 bits): control bits for fragmentation. The first bit is reserved and must be zero. The DF (Don't Fragment) bit forbids routers from fragmenting the packet. The MF (More Fragments) bit is set on all fragments except the last one.
- Fragment Offset (13 bits): where this fragment belongs in the original packet, measured in units of 8 bytes. The destination uses this to reassemble the fragments in order.
- Time to Live, TTL (8 bits): a counter that prevents packets from circulating forever. Each router that forwards the packet decreases it by one. When it reaches zero, the packet is discarded and an ICMP time exceeded message is usually sent back to the source.
- Protocol (8 bits): identifies the protocol in the payload, such as `1` for ICMP, `6` for TCP, or `17` for UDP. This is the field that tells the receiver which higher-layer module should process the packet.
- Header Checksum (16 bits): an error-detection value computed over the header only. It is recalculated at every router because TTL decreases. It does not cover the data; higher-layer protocols check the data themselves.
- Source Address (32 bits): the IPv4 address of the sender.
- Destination Address (32 bits): the IPv4 address of the intended recipient.
- Options (variable, 0 to 40 bytes): optional fields for features such as source routing, record route, and timestamps. They are rarely used in modern networks because they can create security risks and slow down routers. Padding bytes are added so the header ends on a 32-bit boundary.

## IP protocol numbers

The 8-bit Protocol field can express 256 values, each registered by IANA. These are not TCP or UDP port numbers; they identify which protocol is directly encapsulated inside the IP packet.

| Number | Protocol | Notes |
|---|---|---|
| 1 | ICMP | Diagnostics and error reporting for IPv4, described in [[ICMP]]. |
| 2 | IGMP | IPv4 multicast group management, described in [[IGMP]]. |
| 6 | TCP | Reliable, connection-oriented transport. |
| 17 | UDP | Unreliable, connectionless transport. |
| 58 | ICMPv6 | Diagnostics for IPv6, including Neighbor Discovery. |

## Fragmentation and reassembly

Different networks support different maximum packet sizes, called maximum transmission units (MTUs). Ethernet commonly has an MTU of 1500 bytes. If a packet is larger than the MTU of a link it must cross, IP can divide it into smaller pieces called fragments.

Fragmentation works like this:

1. The sender (or a router) splits the payload into pieces that fit the MTU. Each piece becomes its own IP packet with the same Identification value.
2. Every fragment carries the original packet's Identification number and a Fragment Offset showing its position in 8-byte units. The MF flag is set on all but the last fragment.
3. The receiver collects fragments with the same Identification value and reassembles them into the original packet using the offsets. Reassembly happens only at the final destination, never at intermediate routers.
4. Once all fragments arrive, the original payload is passed up to the protocol named in the Protocol field (for example, TCP).

If even one fragment is missing, the whole original packet must be discarded. Because IP has no retransmission of its own, the transport layer must detect the loss and resend. Heavy fragmentation increases overhead and the chance that losing one fragment wastes all the others, which is why modern networks prefer to avoid it using Path MTU Discovery (see [[ICMP]]).

## TTL and routing loops

The TTL field exists to contain the damage from routing loops. A routing loop occurs when routers disagree about where a destination is and pass a packet back and forth. Without a limit, such a packet would circle forever, consuming bandwidth and router CPU.

Each router that forwards a packet subtracts one from TTL. When TTL reaches zero, the router drops the packet and normally returns an ICMP time exceeded message (Type `11`, Code `0`) to the source. The size of the TTL also limits how many routers a packet can cross, which is why the `traceroute` tool can map a path by sending packets with TTL `1`, `2`, `3`, and so on.

## Packet lifetime and lack of guarantees

An IP packet has several practical limits on its lifetime. The TTL limits the number of router hops. The Total Length field limits packet size. Fragment reassembly uses its own timer at the destination; if all fragments do not arrive within that time, the packet is discarded.

Within those limits, IP guarantees very little. It does not acknowledge packets, retransmit lost ones, ensure ordering, or detect duplicates. This is why applications that need reliability use TCP on top of IP. Applications that cannot afford the delay of retransmission, such as real-time voice or video, use UDP and accept some loss. The choice is a deliberate tradeoff between reliability and speed.

## Security considerations

- IP spoofing: the source address in an IP header is not authenticated, so an attacker can forge it. Spoofing is used in denial-of-service attacks to hide the attacker and in techniques such as the historical smurf attack. Defenses include ingress filtering (a router dropping packets whose source address could not have come from that network), which is described in RFC 2827 / BCP 38.
- Fragmentation attacks: because reassembly is complex, attackers have used malformed fragments to exploit bugs or evade detection. Teardrop attacks send overlapping or impossible fragment offsets. Tiny fragments push part of a protocol header into a second fragment so a simple firewall cannot see the ports. Overlapping fragments can make a firewall and its protected host reassemble different packets. Modern systems have largely fixed these issues, but fragmented traffic still deserves scrutiny.
- TTL expiry abuse: low-TTL packets can be used to probe network topology (traceroute), and specially crafted TTL values can sometimes trick a device into processing a packet it should have forwarded. Firewalls often inspect TTL to detect spoofed or artificially crafted packets.
- IP ID tracking: the 16-bit Identification field can be used as a side channel. If a host increments IP IDs predictably, an attacker can count how many packets a host sends, infer how many machines are behind a NAT device, fingerprint the operating system, or confirm that a spoofed packet reached a target. Modern operating systems often randomize IP IDs to reduce this leakage.

> [!warning]+ Authorized use only
>
> Spoofing and fragment-crafting experiments should be performed only in an isolated lab with virtual machines you control. Never send packets with forged source addresses across networks you do not own.

## Relationship to TCP, UDP, and ICMP

IP is the carrier; TCP, UDP, and ICMP are passengers. When an application sends data with TCP, TCP first creates a segment with ports and sequence numbers, then IP wraps that segment in an IP header to create a packet. The IP header's Protocol field is set to `6` to say "the payload is TCP." For UDP the value is `17`, and for ICMP it is `1`.

This layering is why a capture shows nested headers: Ethernet on the outside, then IP, then TCP or UDP or ICMP, then application data. Each layer adds its own header and solves its own problem. IP handles addressing and forwarding; TCP handles reliability; applications handle meaning.

## IPv6 briefly

IPv6 is the successor to IPv4, specified in RFC 8200. It keeps the same basic idea of connectionless, best-effort packet delivery but uses 128-bit addresses to solve IPv4 address exhaustion. The IPv6 header is simpler and fixed at 40 bytes, with extension headers used instead of IPv4 options. The Protocol field is renamed "Next Header," and extension headers chain together. ICMPv6 (protocol number `58`) takes on a larger role, including Neighbor Discovery. IPv6 addressing is covered in [[IPv6-Addressing]] and the address categories in [[IPv6-Address-Types]]. The Neighbor Discovery replacement for ARP is described in [[IPv6-Neighbor-Discovery]].

## Observing IP in Wireshark

Use the display filter:

```text
ip
```

That filter simply shows all IPv4 packets. More useful refinements include:

```text
ip.src == 192.168.1.10          # packets from one source
ip.dst == 8.8.8.8               # packets to one destination
ip.flags.df == 1                # packets with Don't Fragment set
ip.ttl < 10                     # packets with a low TTL (often traceroute)
```

Expected observations:

- The IP header shows Version `4`, an IHL of `5` for a normal 20-byte header, a TTL such as `64` or `128`, and a Protocol value identifying TCP, UDP, or ICMP.
- The Header Checksum is recomputed at each hop, so it changes between captures taken at different points along a path.
- ICMP, IGMP, and fragments show Protocol values `1`, `2`, and MF/offset fields respectively, with no TCP or UDP ports present.
- Many packets with the same Identification value and MF flags set indicate fragmentation.
- An unusually low TTL arriving from an external source, or packets whose source address does not belong to the network they arrived from, may be signs of crafted or spoofed traffic.

## Summary

IP is the connective tissue of the internet. It provides simple, connectionless, best-effort delivery using a header that carries addressing, fragmentation, a hop limit, and a protocol identifier. It deliberately leaves reliability to higher layers. Understanding the header fields, fragmentation, TTL, and the fact that IP has no ports is essential for reading packet captures and for recognizing common attacks such as spoofing and fragmentation abuse. The IPv4 addressing details live in [[IPv4-Addressing]], and the IPv6 successor is introduced in [[IPv6-Addressing]].

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — J. Postel, September 1981 (the IPv4 specification).
- [RFC 8200: Internet Protocol, Version 6 (IPv6) Specification](https://www.rfc-editor.org/rfc/rfc8200) — the current IPv6 specification.
- [IANA: Protocol Numbers](https://www.iana.org/assignments/protocol-numbers/protocol-numbers.xhtml) — authoritative registry of IP protocol numbers (1, 2, 6, 17, 58, and others).
- [RFC 2827 / BCP 38: Network Ingress Filtering](https://www.rfc-editor.org/rfc/rfc2827) — defense against IP source address spoofing.
- [RFC 1191: Path MTU Discovery](https://www.rfc-editor.org/rfc/rfc1191) — how the DF flag and ICMP messages interact.
- [Wireshark Wiki: Internet Protocol](https://wiki.wireshark.org/IP) — display filters and packet structure examples.
