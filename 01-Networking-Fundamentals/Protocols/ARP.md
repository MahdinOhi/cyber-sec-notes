---
title: Address Resolution Protocol (ARP)
aliases:
  - ARP
  - Address Resolution Protocol
  - ARP Resolution
tags:
  - networking
  - protocols
  - layer-2
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Address Resolution Protocol (ARP)

> [!info]+ Key idea
>
> ARP answers one question: given an IPv4 address on the local network, what MAC address (the hardware address burned into a network card) should I send the Ethernet frame to? It is a link-layer protocol defined in RFC 826 and it does not use TCP or UDP ports.

## Introduction: why ARP is needed

Imagine two computers, A and B, sitting on the same office network. Computer A knows B's IPv4 address (for example `192.168.1.20`) because an application or a DNS lookup gave it that number. But Ethernet, the technology that actually moves bits across the cable or Wi-Fi radio, does not understand IPv4 addresses. Ethernet delivers frames using 48-bit MAC addresses (physical hardware addresses such as `00:1A:2B:3C:4D:5E`).

So A has a destination IPv4 address but needs a destination MAC address before it can build an Ethernet frame. ARP is the protocol that bridges this gap. It lets a device discover which MAC address belongs to a given IPv4 address on the same local network (also called a link or a broadcast domain).

Without ARP, every device would need a manually maintained list mapping every IPv4 address to every MAC address. ARP automates this so the mapping is learned dynamically, only when it is needed. This saves configuration effort and lets devices join or leave the network without anyone updating a table by hand.

> [!note]+ ARP is for IPv4 only
>
> IPv4 uses ARP. IPv6 does not. IPv6 replaces ARP with the Neighbor Discovery Protocol (NDP), which is described in [[IPv6-Neighbor-Discovery]].

## Where ARP operates (the link layer, not TCP or UDP)

ARP sits at the boundary between the network layer (Layer 3, where IP lives) and the data link layer (Layer 2, where Ethernet lives). For this reason people sometimes call it a "Layer 2.5" protocol. It is bounded by the local network: an ARP request never crosses a router, because routers separate broadcast domains.

This point is important and often misunderstood by beginners:

> [!important]+ ARP does not use ports
>
> ARP is not carried inside TCP or UDP, so it has no port numbers. Ports are an invention of the transport layer (TCP and UDP). ARP messages are placed directly inside an Ethernet frame. The Ethernet header's EtherType field is set to `0x0806` to say "this frame carries ARP." When Wireshark decodes such a frame, it shows the Ethernet header, then the ARP message, and no IP header at all.

ARP is formally specified in RFC 826 (1982), titled "An Ethernet Address Resolution Protocol." The RFC was written for 10 Mbit Ethernet but was designed to work with other link-layer technologies too. RFC 5227 later clarified address conflict handling and the behavior of gratuitous ARP.

## The ARP cache

Repeating the discovery exchange for every single packet would be wasteful. Instead, each device keeps a short-lived table called the ARP cache (also called the ARP table). Each entry records an IPv4 address, the matching MAC address, and the interface they were learned on.

On Linux and macOS you can view the cache with `ip neigh` (or the older `arp -a`). On Windows you can use `arp -a` in Command Prompt.

```bash
# Linux: show the neighbour/ARP cache
ip neigh

# Windows (Command Prompt): show the ARP cache
arp -a
```

The `ip neigh` command prints lines such as `192.168.1.20 dev eth0 lladdr 00:1a:2b:3c:4d:5e REACHABLE`, which means the IPv4 address `192.168.1.20` maps to that MAC address on interface `eth0`. The Windows `arp -a` command prints a similar table with columns for Internet address, physical address, and type (dynamic or static).

Entries are dynamic by default and expire after a timeout (commonly a few minutes, depending on the operating system). This aging handles cases where a network card is replaced or an address is reassigned. An administrator can also add a permanent static entry, which is a common defense against ARP spoofing discussed later.

## How ARP works, step by step

When computer A wants to send an IPv4 packet to computer B on the same local network, the following happens:

1. A checks its ARP cache for B's IPv4 address. If a fresh entry exists, A uses the MAC address from the cache and skips the rest of these steps.
2. If no entry exists, A builds an ARP request. The request says, in effect, "Who has IPv4 address `192.168.1.20`? Tell me at MAC address `AA:BB:CC:DD:EE:FF`." The target MAC address field is left empty (all zeros) because that is exactly what A is asking for.
3. A places the ARP request inside an Ethernet frame with a broadcast destination MAC address of `FF:FF:FF:FF:FF:FF`. A broadcast forces every device on the local network to receive and inspect the frame.
4. Every device receives the request, but only B recognizes its own IPv4 address in the target protocol address field. B (and only B) prepares an ARP reply.
5. B fills in its own MAC address as the sender hardware address and sends the ARP reply directly back to A's MAC address. This reply is a unicast (a frame addressed to one specific device), not a broadcast.
6. A receives the reply, learns B's MAC address, and adds the mapping to its ARP cache. A can now build the original IPv4 packet inside an Ethernet frame addressed to B.

Notice a useful detail from RFC 826: even though only B answers the request, every device on the network can read the sender's IPv4 and MAC addresses from the request. RFC 826 deliberately has all devices record this mapping (a "merge" step) before checking whether they are the target. This is based on the assumption that communication is usually two-way, so everyone may soon need to reply to the sender.

## ARP message structure

An ARP message is carried in the data portion of an Ethernet frame. RFC 826 defines the following fields. For a standard IPv4-over-Ethernet ARP message, the hardware address length is 6 bytes and the protocol address length is 4 bytes, making the ARP message 28 bytes long.

```text
Ethernet frame (ARP uses EtherType 0x0806, no IP header)
+--------------+--------------+------------------+
| Dest MAC (6) | Src MAC (6)  | EtherType 0x0806 |   <- Ethernet header
+--------------+--------------+------------------+
| Hardware type (2)      | Protocol type (2)      |
| Hw len (1) | Proto len (1) | Opcode (2)          |
| Sender hardware address (sender MAC)      ...    |
| Sender protocol address (sender IPv4)     ...    |
| Target hardware address (target MAC)      ...    |
| Target protocol address (target IPv4)     ...    |
+--------------------------------------------------+
```

The individual ARP fields are:

| Field | Size | Meaning |
|---|---|---|
| Hardware type | 16 bits | The type of hardware address being used. Ethernet is value `1`. |
| Protocol type | 16 bits | The type of protocol address being resolved. For IPv4 this is `0x0800`, the same value as the IPv4 EtherType. |
| Hardware length | 8 bits | Length of a hardware address in bytes. It is `6` for Ethernet MAC addresses. |
| Protocol length | 8 bits | Length of a protocol address in bytes. It is `4` for IPv4 addresses. |
| Operation (opcode) | 16 bits | `1` means a request, `2` means a reply. |
| Sender hardware address (SHA) | variable (6 for Ethernet) | The MAC address of the sender. |
| Sender protocol address (SPA) | variable (4 for IPv4) | The IPv4 address of the sender. |
| Target hardware address (THA) | variable (6 for Ethernet) | The MAC address of the target. It is all zeros in a request because it is unknown. |
| Target protocol address (TPA) | variable (4 for IPv4) | The IPv4 address being looked up. |

The length fields make ARP flexible enough to resolve address types other than IPv4 over hardware other than Ethernet, even though in practice IPv4 over Ethernet is by far the most common use.

## Request and reply flow

The diagram below shows the two-message exchange. A broadcasts the request; B unicasts the reply.

```mermaid
sequenceDiagram
    participant A as Host A
    participant SW as Switch / local LAN
    participant B as Host B
    Note over A: Host A is 192.168.1.10 and has no ARP cache entry for 192.168.1.20
    A->>SW: ARP request (broadcast FF:FF:FF:FF:FF:FF)<br/>Who has 192.168.1.20? Tell 192.168.1.10
    SW->>B: Flood frame out all ports in the VLAN
    Note over B: Target protocol address matches my IPv4
    B->>A: ARP reply (unicast to A's MAC)<br/>192.168.1.20 is at MAC 00:1A:2B:3C:4D:5E
    Note over A: Adds 192.168.1.20 -> 00:1A:2B:3C:4D:5E to ARP cache
```

The switch in the middle does not need an IP address to move these frames. It floods the broadcast request out every port in the same VLAN (a virtual LAN, a logical grouping of ports), and it learns which physical port A and B are on from the source MAC addresses of the frames it sees.

## Gratuitous ARP

A gratuitous ARP is an ARP request (or sometimes an unsolicited reply) sent for a device's own IPv4 address, with no reply expected. The sender protocol address and target protocol address are the same. It serves several purposes:

- Duplicate address detection: a newly configured device asks "who has my own address?" If someone answers, the address is already in use and there is a conflict.
- Announcing a change: when a device changes its MAC address, or when a failover cluster moves an IP address to a new machine, a gratuitous ARP tells all other devices to update their caches immediately instead of waiting for old entries to expire.
- Updating switch tables: it refreshes the switch's MAC address table so traffic is forwarded to the correct port.

RFC 5227 documents modern duplicate address detection behavior and recommends how hosts should defend an address when they see a conflict.

## Proxy ARP

Proxy ARP is a technique where a router answers ARP requests on behalf of a device that is not actually on the local network. The router pretends (by replying with its own MAC address) that the target IPv4 address is on-link, then forwards the traffic toward the real destination.

Historically this let two subnets share one physical network segment without hosts needing a correct default gateway or subnet mask. Today it is mostly considered a legacy technique. It can hide misconfigured subnet masks and create confusing traffic patterns, so most modern networks avoid it in favor of proper routing and subnetting.

## Historical context: RARP and InARP

It helps to know a few related protocols that existed because ARP solved only one direction of the mapping problem:

- Reverse ARP (RARP), defined in RFC 903, did the opposite of ARP: a device that knew its own MAC address but not its IPv4 address asked a server on the local network to assign it one. RARP has been obsolete for a long time. It was replaced first by BOOTP and then by DHCP, which is the protocol that assigns IP addresses to most devices today. See [[DHCP]] for the modern mechanism.
- Inverse ARP (InARP), defined in RFC 1293, mapped a known link-layer address to an X.25 or Frame Relay protocol address. It was used on those older wide-area network technologies and is now of historical interest only.

Both are worth recognizing by name because older documentation and exam material still mention them, but neither is used in a typical modern Ethernet network.

## Security: ARP spoofing and cache poisoning

ARP has no built-in authentication. Any device on the local network can send an ARP reply claiming that an IPv4 address belongs to any MAC address it chooses. Worse, most operating systems accept unsolicited ARP replies (replies to requests they never sent) and overwrite existing cache entries with the new information. This design weakness is the root cause of ARP-based attacks.

> [!warning]+ ARP spoofing is an active local-network attack
>
> The techniques below should only be reproduced in an isolated lab (for example, personal virtual machines on an internal-only virtual network). Never perform them on a network you do not own or administer.

- ARP spoofing (also called ARP poisoning or ARP cache poisoning): an attacker sends forged ARP replies to make a victim associate a legitimate IP address (such as the default gateway's address) with the attacker's MAC address.
- Man-in-the-middle (MITM): once the victim's traffic is redirected to the attacker, the attacker can forward it to the real gateway while quietly reading or modifying it. Because ARP operates at the link layer, the victim often notices nothing unusual at the application level.
- Denial of service: forged entries can map the gateway to a nonexistent MAC address, black-holing a victim's traffic and cutting off its connectivity.
- ARP flooding: a flood of forged replies can overwhelm cache memory or fill a switch's MAC table, forcing the switch to flood frames and making sniffing easier.

## Defenses against ARP attacks

- Dynamic ARP Inspection (DAI): a switch feature that validates ARP packets against a trusted database of IP-to-MAC bindings (often built from DHCP snooping). Invalid ARP replies are dropped before they reach other hosts. This is the most effective common defense in a managed switched network.
- Static ARP entries: manually configuring permanent ARP entries for critical addresses such as the default gateway. This prevents those specific entries from being overwritten, but it does not scale to large networks and is labor intensive.
- Segmentation: using VLANs and routers to shrink each broadcast domain. ARP only works within a single local network, so smaller broadcast domains limit which devices can spoof each other and reduce the blast radius of an attack.
- Port security: limiting which MAC addresses are allowed on a switch port, and how many, reduces the chance an attacker can inject frames from a spoofed MAC address.
- Encryption: protocols such as HTTPS, SSH, and VPNs protect the application data even if an attacker redirects the underlying traffic. This does not stop the ARP attack itself, but it limits what the attacker can read or change.

## Observing ARP in Wireshark

Wireshark can capture ARP traffic without any special privileges beyond the normal ability to capture on your interface. Use the display filter:

```text
arp
```

To see only requests or only replies, refine the filter:

```text
arp.opcode == 1    # requests
arp.opcode == 2    # replies
```

Expected observations when you filter on `arp`:

- You see pairs of frames: a request sent to the broadcast MAC address `FF:FF:FF:FF:FF:FF`, followed by a reply sent to a specific unicast MAC address.
- The Ethernet header shows EtherType `0x0806` (ARP). There is no IP header in these frames, which confirms ARP is not encapsulated in IP, TCP, or UDP.
- In the request, the target MAC address (Sender/Target hardware fields in Wireshark's ARP section) is zero/unknown and the target IPv4 address is the address being asked about.
- In the reply, the sender hardware address field contains the answer: the MAC address of the device that owns that IPv4 address.
- Gratuitous ARP appears as a request where the sender and target protocol addresses are identical.
- A sudden flood of unsolicited ARP replies, or many replies claiming the gateway's IP address with different MAC addresses, is a strong sign of ARP spoofing.

> [!tip]+ Safe lab exercise
>
> On your own machine, open a terminal, clear the ARP cache (`arp -d *` on Windows as administrator, or `sudo ip neigh flush all` on Linux), then ping a device on your local network while capturing with the `arp` filter in Wireshark. You should see the request/reply pair followed by the ping (ICMP) traffic.

## Summary

ARP is a simple, efficient, but trusting protocol. It solves the essential local problem of turning an IPv4 address into a MAC address using a broadcast request and a unicast reply, and it caches the answer for later use. Its lack of authentication is why ARP spoofing remains a classic local-network attack, and why defenses such as Dynamic ARP Inspection matter. In IPv6 this role is taken over by the richer, ICMPv6-based [[IPv6-Neighbor-Discovery]].

## References

- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — David C. Plummer, November 1982 (the original ARP specification).
- [RFC 5227: IPv4 Address Conflict Detection](https://www.rfc-editor.org/rfc/rfc5227) — clarifies gratuitous ARP and duplicate address detection behavior.
- [RFC 903: A Reverse Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc903) — the historical RARP specification.
- [RFC 1293: Inverse Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc1293) — the historical InARP specification.
- [Wireshark Wiki: ARP](https://wiki.wireshark.org/ARP) — display filters and example captures for ARP.
- [Cisco: Dynamic ARP Inspection](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst4500/12-2/20ew/configuration/guide/config/dai.html) — vendor documentation for a common ARP spoofing defense.
