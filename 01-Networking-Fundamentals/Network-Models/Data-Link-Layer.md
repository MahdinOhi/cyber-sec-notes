---
title: Data Link Layer
aliases:
  - OSI Layer 2
  - Data Link Layer of the OSI Model
tags:
  - networking
  - network-models
  - osi
  - layer-2
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Data Link Layer

> [!info]+ Key idea
>
> The data link layer delivers data across a single physical link. It wraps a network layer packet in a frame, identifies the next device with a MAC address, detects corrupted frames, and controls access to the medium. Switches make their forwarding decisions here, which is why many local-network attacks are Layer 2 attacks.

## Why this layer exists

The network layer wants to send a packet to a final destination that may be many links away. But no physical medium carries data "to a host on another continent"; each medium carries data only to the next device attached to it. The data link layer turns the abstract idea of a hop into a concrete frame that one network interface can hand to another on the same link.

Its responsibilities are:

- Framing: marking where a message begins and ends, so the receiver can distinguish one unit from the next.
- Physical addressing: using MAC addresses to identify the sender and the intended next receiver on the link.
- Error detection: checking whether the frame arrived intact.
- Media access: deciding when a device may transmit on a shared medium.
- Flow control at the link level: keeping a fast sender from overwhelming a slower receiver on the same link.

RFC 1122 calls this the link layer or media-access layer and places ARP (the protocol that finds a MAC address for an IP address) in its link layer chapter, even though ARP carries an IP address. That boundary-straddling is worth remembering.

## Framing

A frame is the data link layer's protocol data unit. It has three parts: a header, a payload, and a trailer. The header carries addressing and type information; the payload is the packet received from the network layer; the trailer carries the error-detection value. Framing lets the receiver know where the packet starts and stops, which the physical layer cannot do because it only sees a continuous stream of bits.

A typical Ethernet II frame looks like this:

```text
Ethernet II frame (no VLAN tag)
+---------------------------------------------------------------+
| Dest MAC (6) | Src MAC (6) | EtherType (2) | Payload   | FCS (4)|
+---------------------------------------------------------------+
               <---------- header ---------->  <data>   <trailer>

EtherType examples: 0x0800 = IPv4, 0x86DD = IPv6, 0x0806 = ARP
Payload: minimum 46 bytes, maximum 1500 bytes (the Ethernet MTU)
FCS: 4-byte frame check sequence, a CRC over the frame
```

The payload size has a lower limit because a valid Ethernet frame must be at least 64 bytes from destination MAC through FCS; short payloads are padded. The 1500-byte upper limit is the maximum transmission unit (MTU) of standard Ethernet. Frames larger than the link allows must be handled at the IP layer, a topic covered in [[Network-Layer]] and [[Data-Encapsulation-and-Decapsulation]].

## MAC addressing and the two sublayers

A MAC address (Media Access Control address) is a 48-bit hardware identifier, usually written as six hexadecimal pairs such as `00:1A:2B:3C:4D:5E`. The first three bytes are an Organizationally Unique Identifier (OUI) assigned to the manufacturer; the last three are assigned by that manufacturer. Addresses can be:

- Unicast: identifies one network interface. The least significant bit of the first byte is 0.
- Multicast: identifies a group of interfaces. The least significant bit of the first byte is 1.
- Broadcast: `FF:FF:FF:FF:FF:FF`, meaning every interface on the local link.

A MAC address has only local significance. It tells a device on the current link who should receive the frame; it does not identify a host on the internet. IP addresses do that job. The two addressing schemes are deliberately separate, and ARP connects them. See [[MAC-Addressing]], [[ARP]], [[ARP-and-MAC-Resolution]], and [[Unicast-Broadcast-Multicast-and-Anycast]].

IEEE splits this layer into two sublayers:

- MAC (Media Access Control): framing, addressing, and access to the shared medium. This is the sublayer that switches and NICs implement.
- LLC (Logical Link Control): the upper sublayer, defined in IEEE 802.2, which provides a common interface to the network layer and can offer flow and error control.

In modern Ethernet, the Ethernet II frame format dominates and the LLC sublayer is largely historical, but the distinction explains why some documentation says "802.3" and others say "Ethernet II." They use slightly different fields in the same position of the header.

## Error detection with FCS and CRC

The trailer of an Ethernet frame holds a frame check sequence (FCS), a value produced by a cyclic redundancy check (CRC) calculated over the frame's contents. The receiver recomputes the CRC and compares it with the received FCS. If they differ, the frame is assumed corrupted and is silently discarded. Ethernet does not retransmit it; reliability, when needed, is the transport layer's job.

A 32-bit CRC detects all burst errors of 32 bits or fewer and an extremely high proportion of longer ones, which makes it far stronger than a simple parity bit or checksum. It is an error-detection code, not an error-correction code: it can say "this frame is damaged," but it cannot reconstruct the original bits.

> [!note]+ Where to see it
>
> Wireshark marks frames with bad checksums and can show checksum offload effects on captured traffic. Observing this in a lab makes the abstract CRC idea concrete. See [[Understanding-Ethernet-Frames]] and the Wireshark User Guide in the references.

## Flow control and media access

Early Ethernet used a shared cable, so two devices transmitting at once could collide. The rule was CSMA/CD (Carrier Sense Multiple Access with Collision Detection): listen before sending, send if the medium is quiet, and if a collision is detected, stop, wait a random time, and try again. This made Ethernet half duplex and limited its practical distance.

Modern switched Ethernet is full duplex: each switch port connects to one device, so there is no shared medium to contend with and no collision domain to share. CSMA/CD is effectively obsolete in wired LANs, though its ideas survive in shared wireless media, where Wi-Fi uses CSMA/CA (collision avoidance) instead. See [[Full-Duplex-Half-Duplex-and-Simplex]].

Flow control prevents a fast sender from flooding a slower receiver. Common mechanisms include:

- Stop-and-wait: send one unit, wait for an acknowledgement, then send the next. Simple but slow.
- Sliding window: allow several outstanding units before requiring an acknowledgement, which keeps the link busy. The core idea reappears in TCP flow control.
- IEEE 802.3x PAUSE frames: in full-duplex Ethernet, a congested device can send a pause frame asking the sender to stop temporarily. This operates at the link level and is a blunt instrument compared with end-to-end transport control.

## Switches and bridges

A bridge connects two LAN segments and forwards frames between them based on MAC addresses. A switch is essentially a multiport bridge with hardware-optimized forwarding. Both learn from traffic rather than needing to be configured with a table.

The learning process works like this:

1. A frame arrives on a port. The switch records the source MAC address and the port it arrived on in its MAC address table (also called a CAM table, after the content-addressable memory used to search it quickly).
2. The switch looks up the destination MAC address.
3. If the destination is known and lies on a different port, the switch forwards the frame only out that port. If it lies on the same port, the switch filters (drops) the frame because it does not need to cross the switch.
4. If the destination is unknown, or the frame is a broadcast or multicast, the switch floods it out every other port.

Each switch port is its own collision domain, but all ports are in the same broadcast domain unless virtual LANs (VLANs) are configured. That distinction is central to network design. See [[Switch]], [[Bridge]], [[Hub]], and [[VLAN-Fundamentals]].

Because switches flood unknown destinations, loops are dangerous: a frame can circulate forever and multiply. The Spanning Tree Protocol (STP) blocks redundant paths until they are needed. STP manipulation is also an attack vector, discussed below.

## Ethernet as the dominant example

Ethernet (IEEE 802.3) is by far the most common wired LAN technology. It defines the physical signaling and the MAC sublayer, and it has evolved from 10 Mbit/s to speeds of hundreds of Gbit/s while keeping the same frame structure and MAC addressing for compatibility. The official working group maintains the current standards, listed in the references.

Ethernet's longevity comes from its simplicity and adaptability: the same basic frame can travel over copper or fiber at very different speeds, and switches can connect them. Its weakness is that the basic LAN is a flat broadcast domain, which is why VLANs and Layer 3 boundaries are needed in larger networks.

## Attacks at Layer 2

Layer 2 attacks matter because a device that controls local forwarding can often redirect, observe, or block traffic without touching higher-layer security.

> [!warning]+ Authorized environments only
>
> These techniques are described so you can recognize and defend against them. Practice only in a personal virtual machine, a Packet Tracer file, or a lab network you control. Do not test them on a shared or production network.

- MAC flooding (CAM table exhaustion): an attacker sends frames from many forged source MAC addresses until the switch's address table fills. The switch can no longer learn real locations and begins flooding unknown unicast frames, allowing the attacker to capture traffic that was not meant for them. Defenses include port security that limits the number of MAC addresses per port.
- ARP spoofing (ARP poisoning): ARP maps an IP address to a MAC address and has no built-in authentication. An attacker sends forged ARP replies claiming that their MAC address belongs to another host, usually the default gateway. Nearby devices then send traffic to the attacker, who can forward it to maintain the illusion while reading or modifying it. ARP is a genuine Layer 2 concern even though it resolves a Layer 3 address. Defenses include DHCP snooping, dynamic ARP inspection, static ARP entries for critical hosts, and 802.1X port authentication. See [[ARP]] and [[ARP-and-MAC-Resolution]].
- VLAN hopping: an attacker exploits trunk negotiation or double-tagged frames to reach a VLAN they are not assigned to. Defenses include disabling dynamic trunking, setting unused ports to access mode, and choosing a dedicated native VLAN.
- STP manipulation: by claiming to be the root bridge, an attacker can influence the path traffic takes and potentially draw it through their device. Defenses include root guard, BPDU guard, and disabling STP on ports where it is not needed.
- Rogue DHCP server: an unauthorised server hands out wrong addresses and a malicious default gateway, redirecting traffic. DHCP snooping and trusted ports mitigate this. See [[DHCP]].

## Defensive summary

| Concern | Typical control |
|---|---|
| Unauthorised devices on ports | 802.1X, port security, MAC address limits |
| ARP redirection | DHCP snooping, dynamic ARP inspection, static mappings |
| Traffic isolation | VLANs, private VLANs, proper trunk configuration |
| Loops and STP abuse | Root guard, BPDU guard, loop guard |
| Frame corruption and errors | Monitor interface error counters and CRC statistics |
| Eavesdropping on a shared segment | Switched (not hubbed) infrastructure, encryption |

## References

- [IEEE 802.3 Ethernet Working Group](https://www.ieee802.org/3/), official source for Ethernet MAC and physical layer standards
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122), Section 2 on the link layer and ARP
- [ITU-T Recommendation X.200 (07/1994): OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200/en), definition of the data link layer and its MAC/LLC sublayers
- [Cisco Learning Network: OSI Model Reference Chart](https://learningnetwork.cisco.com/s/article/osi-model-reference-chart)
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/), for frame structure and checksum validation in captures
