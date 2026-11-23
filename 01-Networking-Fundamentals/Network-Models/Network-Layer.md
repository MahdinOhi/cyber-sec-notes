---
title: Network Layer
aliases:
  - OSI Layer 3
  - Network Layer of the OSI Model
tags:
  - networking
  - network-models
  - osi
  - layer-3
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Network Layer

> [!info]+ Key idea
>
> The network layer moves data from one host to another across many linked networks. It supplies logical addresses that work everywhere, chooses the path each datagram takes, and fragments data when a link cannot carry it whole. IP is its defining protocol, and routers are its defining devices.

## The role of the layer

The data link layer can move a frame only to the next device on the same link. The network layer solves the larger problem: getting data from an original source to a final destination that may be dozens of links away, through networks owned by different organizations.

It does this with three core functions:

- Logical addressing: a scheme that identifies a host independent of which local network it happens to be attached to.
- Routing: choosing which next device (next hop) should receive a datagram so that it progresses toward its destination.
- Fragmentation and reassembly: dividing a datagram when the next network cannot carry it in one piece, then putting it back together at the destination.

The Internet Protocol (IP) is connectionless and best effort. RFC 791 states plainly that IP has no acknowledgements, no retransmissions, no flow control, and no guarantee that a datagram will arrive in order, undamaged, or at all. Reliability is added by protocols above it. This design keeps routers simple and lets the network survive failures by rerouting subsequent datagrams. See [[IP]].

## Logical addressing

A MAC address identifies a network interface on a local link and has no structure that helps a router choose a path. An IP address is hierarchical (it contains a network part and a host part) and globally administered, so a router can look at the destination and decide which direction leads toward that network.

IPv4 uses 32-bit addresses, usually written as four decimal numbers such as `192.168.1.10`. IPv6 uses 128-bit addresses, written in hexadecimal groups. The division into network and host portions is expressed by a subnet mask or CIDR prefix, which is why subnetting is a companion topic. See [[IPv4-Addressing]], [[IPv6-Addressing]], [[Subnet-Masks]], and [[CIDR-Notation]].

> [!note]+ Names, addresses, and routes
>
> RFC 791 makes a useful distinction: a name says what you seek, an address says where it is, and a route says how to get there. DNS converts names to addresses; the network layer uses addresses; routing determines the path. See [[DNS]].

## Routing and path determination

A router is a device with interfaces on multiple networks. When it receives a datagram, it removes the incoming data link frame, examines the destination IP address, consults its routing table, and then builds a new frame for the outgoing link. Three consequences follow directly:

- The IP source and destination addresses stay the same end to end (unless NAT is used).
- The data link addresses change at every hop, because each link has its own next device.
- The time-to-live field is decremented at each router, and the IP header checksum is recomputed.

A routing table entry normally contains a destination prefix, a next hop, and an outgoing interface. If several entries match, the router uses the longest prefix match (the most specific entry). Paths may be configured statically or learned dynamically through routing protocols such as OSPF, RIP, or BGP. Routers exchange reachability information, but each one forwards each datagram independently. See [[Routing-Fundamentals]], [[Routing-Tables]], [[Static-Routing]], [[Dynamic-Routing]], [[OSPF]], [[RIP]], [[BGP]], and [[Router]].

## Fragmentation and the MTU

Every link has a maximum transmission unit (MTU): the largest packet it can carry. Standard Ethernet has an MTU of 1500 bytes. If an IP datagram is larger than the MTU of the next link, IPv4 can split it into fragments. RFC 791 defines the identification field (which groups fragments of one datagram), flags (including "don't fragment"), and fragment offset (where this piece belongs). Reassembly happens at the destination host, not inside the network.

If the "don't fragment" bit is set and a router encounters a link with a smaller MTU, the router drops the datagram and should signal the source with an ICMP "destination unreachable, fragmentation needed" message. Path MTU Discovery uses this mechanism to find the largest datagram that can traverse a path without fragmentation.

IPv6 simplified this: routers do not fragment IPv6 packets. The source must determine the path MTU and send packets that fit, using ICMPv6 for the discovery process. See [[IPv6-Neighbor-Discovery]] and [[Data-Encapsulation-and-Decapsulation]].

For TCP, the analogous value is the maximum segment size (MSS): the largest chunk of application data in one TCP segment. On standard Ethernet with 20-byte IPv4 and TCP headers, it is typically 1460 bytes (1500 minus 40).

## The IPv4 datagram at a glance

A simplified IPv4 header, following RFC 791, contains these fields:

```text
IPv4 header - 20 bytes without options (RFC 791)
  Version (4 bits)        : 4 for IPv4
  IHL (4 bits)            : header length in 32-bit words, minimum 5
  Type of Service (8)     : quality-of-service indication
  Total Length (16)       : header plus data, up to 65535 bytes
  Identification (16)     : groups fragments of one datagram
  Flags (3)               : includes DF (don't fragment) and MF (more fragments)
  Fragment Offset (13)    : position in the original datagram
  Time to Live (8)        : decremented at each router; zero means discard
  Protocol (8)            : 1 = ICMP, 6 = TCP, 17 = UDP
  Header Checksum (16)    : covers the header only, recomputed at each router
  Source Address (32)     : originating host
  Destination Address (32): final host
```

Notice what the header does not contain: a port number. Ports belong to the transport layer, and the Protocol field tells the receiver which transport protocol to hand the payload to. This is a common source of confusion when reading captures.

## ICMP and IGMP context

Two supporting protocols live beside IP at this layer, and RFC 1122 treats ICMP as an integral part of IP even though it is carried inside IP datagrams.

- ICMP (Internet Control Message Protocol) reports errors and provides diagnostic functions. Examples include destination unreachable, time exceeded (used by traceroute), and echo request/reply (used by ping). ICMP does not carry application data and, like IP, does not use ports. See [[ICMP]] and [[Traceroute-and-Packet-Forwarding]].
- IGMP (Internet Group Management Protocol) lets hosts tell routers which multicast groups they want to join. It supports IP multicast delivery rather than ordinary one-to-one traffic. There are version differences: IGMPv1, v2, and v3 add progressively more membership and source-filtering features. See [[IGMP]].

Both are genuine parts of the network layer picture even though they do not use TCP or UDP ports.

## Security at the network layer

- IP spoofing: an attacker forges the source address in an IP header. Because IP has no built-in source authentication, this is easy to do and is used in DoS floods and to bypass address-based access controls. Defenses include ingress filtering (discarding packets with impossible source addresses), unicast reverse-path forwarding checks, and cryptographic protections such as IPsec.
- Route manipulation: an attacker may inject false routing information, exploit source routing options, or hijack a BGP prefix to draw traffic through their systems. Defenses include routing protocol authentication, route filtering, prefix limits, and RPKI for BGP origin validation. See [[BGP]].
- Denial of service: high-volume floods can exhaust bandwidth, router CPU, or connection tables. Reflection and amplification attacks abuse protocols that generate large replies to small requests. Defenses include rate limiting, filtering, anycast distribution, and upstream scrubbing.
- Fragmentation abuse: overlapping or malformed fragments can evade filters or exhaust reassembly resources. Modern systems discard many such patterns, and firewalls commonly normalize or drop fragments.
- Reconnaissance: TTL manipulation and ICMP responses let an attacker map topology with tools such as traceroute. Limiting ICMP responses and filtering unnecessary protocols reduces exposure, though it does not make a host invisible.

> [!warning]+ Authorized environments only
>
> Spoofing, flooding, and route manipulation experiments belong in an isolated lab or an authorized engagement. Observing TTL and ICMP behavior with `ping` and `traceroute` on your own network is a safe way to learn the underlying mechanics. See [[ICMP]] for safe lab examples.

## Common misconceptions

- "IP guarantees delivery." It does not. It provides addressing and forwarding, with no acknowledgement or retransmission of its own.
- "A packet and a datagram are the same thing always." In strict RFC 1122 terminology, a datagram is the end-to-end IP unit and a packet is what is handed to the link layer, which may be a fragment. The names are used loosely in practice; see [[PDUs-Protocol-Data-Units]].
- "ARP is a network layer protocol." ARP resolves an IP address to a MAC address and is usually placed at the link layer boundary. RFC 1122 discusses it in its link layer section.

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791), the authoritative definition of IPv4, addressing, fragmentation, TTL, and the IP header
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122), Sections 2 and 3 on link and internet layer behavior, ICMP, and IGMP
- [ITU-T Recommendation X.200 (07/1994): OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200/en), definition of the network layer
- [Cisco Learning Network: OSI Model Reference Chart](https://learningnetwork.cisco.com/s/article/osi-model-reference-chart)
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/), for inspecting IP headers, fragments, and ICMP messages
