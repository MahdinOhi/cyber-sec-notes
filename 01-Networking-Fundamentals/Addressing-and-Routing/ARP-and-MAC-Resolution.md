---
title: ARP and MAC Resolution (Addressing View)
aliases:
  - Address Resolution from an Addressing Perspective
  - IP to MAC Mapping
  - ARP Cache Workflow
tags:
  - networking
  - addressing
  - ipv4
  - layer-2
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# ARP and MAC Resolution (Addressing View)

> [!info]+ Key idea
>
> Before a host can send an IPv4 packet on a local network, it must find the MAC address that corresponds to the next-hop IP address. ARP provides that mapping on demand and caches the answer, so the broadcast exchange happens once rather than for every packet.

> [!note]+ Where the full protocol explanation lives
>
> This note explains address resolution as part of the addressing workflow: which IP address is resolved, when ARP is used, and how the result affects frame delivery. The full ARP message structure, header fields, EtherType, gratuitous ARP, proxy ARP, Wireshark filters, and detailed attack mechanics are in [[ARP]] in the Protocols module. Read that note for protocol-level detail.

## The gap between IP and Ethernet

An application hands a destination IP address to the network stack. IP routing decides which next-hop address to use. But the local network technology, Ethernet or Wi-Fi, does not understand IP addresses; it moves frames using 48-bit MAC addresses. Something must translate the next-hop IP address into a MAC address before a frame can be built.

That translation is the job of the Address Resolution Protocol (ARP), defined in RFC 826. It works only on the local link. ARP requests are broadcast and are not forwarded by routers, so they never cross a network boundary.

The important question from an addressing point of view is: which IP address do we resolve? The answer depends on whether the destination is local or remote.

```mermaid
flowchart TD
    A[Destination IP is known] --> B[Compare destination network with own network using the mask]
    B -->|Local destination| C[ARP for the destination IP address]
    B -->|Remote destination| D[ARP for the default gateway IP address]
    C --> E[Frame destination MAC = target device MAC]
    D --> F[Frame destination MAC = gateway MAC]
    E --> G[Place the unchanged IP packet inside the frame]
    F --> G
    G --> H[Send the frame on the local link]
```

In both branches the IP packet keeps its original destination address. Only the frame's destination MAC changes. This is the mechanism that lets a packet travel many hops while each link uses its own physical addressing.

## The ARP cache

Repeating a broadcast exchange for every packet would be wasteful. Each device keeps a short-lived table called the ARP cache, which maps IPv4 addresses to MAC addresses learned on a particular interface. On Linux the table is called the neighbour table; on Windows it is the ARP cache.

```bash
# Linux: show resolved IPv4-to-MAC mappings
ip neigh show

# Windows Command Prompt: show the ARP cache
arp -a
```

Linux output looks like `192.168.1.20 dev eth0 lladdr aa:bb:cc:dd:ee:02 REACHABLE`, meaning the IP maps to that MAC on interface `eth0`. Windows prints a table with columns for Internet address, physical address, and type. Entries are dynamic and expire after a few minutes, so a replaced network card or reassigned address is eventually corrected. Static entries can be added manually and do not expire.

## Worked example: 192.168.1.10 wants 192.168.1.20

Assume two hosts on the same `192.168.1.0/24` network:

- Host A: IP `192.168.1.10`, MAC `AA:BB:CC:DD:EE:01`
- Host B: IP `192.168.1.20`, MAC `AA:BB:CC:DD:EE:02`
- Default gateway: `192.168.1.1`

1. A compares `192.168.1.20` with its own `192.168.1.10` using mask `255.255.255.0`. Both AND to `192.168.1.0`, so the destination is local. The calculation is the same one used in [[Default-Gateway]].
2. A checks its ARP cache. There is no entry for `192.168.1.20`, so resolution is needed.
3. A broadcasts an ARP request: "Who has `192.168.1.20`? Tell `192.168.1.10`." The request carries A's IP and MAC as the sender, B's IP as the target, and an unknown target MAC of all zeros. The Ethernet frame's destination is the broadcast MAC `FF:FF:FF:FF:FF:FF`.
4. The switch floods the frame out every port in the same virtual LAN. Every device receives it. Each device can record A's IP-to-MAC pair from the sender fields, but only B matches the target IP address.
5. B sends an ARP reply directly to A's MAC address `AA:BB:CC:DD:EE:01`. The reply says "`192.168.1.20` is at `AA:BB:CC:DD:EE:02`." This is a unicast frame, not a broadcast.
6. A adds `192.168.1.20 → AA:BB:CC:DD:EE:02` to its ARP cache and builds the original IP packet inside an Ethernet frame addressed to B's MAC.
7. Subsequent packets to B use the cached entry, so no further broadcast is required until the entry expires.

Notice that the destination IP address never changed during this exchange. What ARP supplied was the MAC address needed for the final step of building a frame. ARP answers a Layer 2 question using a Layer 3 address as the lookup key.

## Remote destinations and the gateway

Now suppose host A wants to reach a web server at `203.0.113.5`. ANDing that address with A's `/24` mask gives `203.0.113.0`, which does not match A's local `192.168.1.0`. The destination is remote.

A does not ARP for `203.0.113.5`. That address is not on the local link, so no device here would answer. Instead A looks up its default gateway `192.168.1.1`. If the gateway's MAC is not cached, A broadcasts an ARP request for `192.168.1.1`, receives a reply containing the router interface's MAC, and sends the frame to that MAC.

The IP packet inside still has `203.0.113.5` as its destination. The router receives the frame, consults [[Routing-Tables]], and forwards the packet toward the next hop after rebuilding the frame with a new MAC address. At every later router the same pattern repeats: the IP destination is stable, and the MAC destination describes only the current link.

> [!important]+ ARP answers only for the local link
>
> If you see ARP requests for addresses outside your local subnet in a packet capture, something is wrong. Common causes are a mismatched subnet mask, a missing default gateway, or a misconfigured proxy ARP setup.

## Security implications from the addressing perspective

ARP has no authentication. Any device on the local link can send an ARP reply claiming that an IP address belongs to any MAC address it chooses. Several consequences follow directly from the addressing model:

- ARP spoofing: a forged reply maps the gateway's IP to an attacker's MAC. Victims then send frames intended for the router to the attacker, who can forward them while reading or modifying the traffic.
- Denial of service: mapping the gateway IP to a nonexistent MAC black-holes a victim's traffic.
- Cache poisoning: because hosts accept unsolicited replies and may record sender information from requests, false mappings can spread into caches.
- Flooding effects: a flood of ARP traffic also forces switches to flood frames and can exhaust cache memory.

Defenses include Dynamic ARP Inspection with DHCP snooping, static ARP entries for critical addresses, port security, and network segmentation to shrink each broadcast domain. Encryption protects the data even when the underlying path is redirected. The protocol details and attack mechanics are in [[ARP]].

> [!warning]+ Authorized use only
>
> Reproduce ARP attacks only in an isolated lab, such as virtual machines on an internal-only virtual network. Never send forged ARP replies on a network you do not own or administer.

## IPv6 does not use ARP

IPv6 replaces ARP with the Neighbor Discovery Protocol, which runs over ICMPv6 and uses multicast instead of broadcast. The addressing goal is the same: find the link-layer address for a next-hop IPv6 address. The mechanism and message types are different and are covered in [[IPv6-Neighbor-Discovery]].

## Summary

ARP resolves an IPv4 next-hop address into a MAC address on the local link. If the destination is local, the host resolves the destination IP; if it is remote, the host resolves the default gateway IP. The answer is cached temporarily. The IP packet's destination stays unchanged while MAC addresses change at every hop. Because ARP trusts unauthenticated replies, it is a classic local-network security weakness.

## References

- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — the original ARP specification.
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122) — host requirements for the local versus remote decision and ARP behavior.
- [RFC 5227: IPv4 Address Conflict Detection](https://www.rfc-editor.org/rfc/rfc5227) — clarifies ARP cache behavior, gratuitous ARP, and address conflict handling.
- [RFC 4861: Neighbor Discovery for IP version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc4861) — the IPv6 mechanism that replaces ARP.
