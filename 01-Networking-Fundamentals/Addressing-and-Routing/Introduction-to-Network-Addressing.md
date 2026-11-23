---
title: Introduction to Network Addressing
aliases:
  - Network Addressing Overview
  - Why Addressing Exists
  - Addressing Model
tags:
  - networking
  - addressing
  - fundamentals
  - ipv4
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Introduction to Network Addressing

> [!info]+ Key idea
>
> Network addressing is the system of names and numbers that lets one device identify another across a network. IP addresses identify endpoints from end to end, while MAC addresses identify the next physical device on each hop, and ports identify the specific application inside a device.

## Why addresses are needed

Imagine a city with no street names and no house numbers. You could still describe a destination in words, but delivery would be slow and error-prone as the city grew. A network has the same problem. Millions of devices need a way to say "this packet is for that machine, not this one," and they need to say it in a form that switches and routers can process millions of times per second.

An address is a structured identifier that a network device can read mechanically. Structure matters: just as a postal address contains a street, a city, and a country, a network address contains a part that identifies the network and a part that identifies the device inside it. That structure is what allows a router to make a decision using only a small portion of the address, instead of keeping a list of every device in the world.

Addresses solve three distinct problems, and beginners often mix them together:

1. Which network is the destination on? This is answered by the network portion of an IP address.
2. Which device on that network is the destination? This is answered by the host portion of an IP address, and on the local link by a MAC address.
3. Which program on that device should receive the data? This is answered by a port number.

## Names versus addresses

A human-friendly name and a machine-friendly address are different things. When you type `www.example.com` into a browser, the browser must convert that name into an IPv4 or IPv6 address before it can send any data. The conversion is done by the Domain Name System (DNS), a distributed directory service described in [[DNS]].

The table below separates the four identifiers you will meet most often.

| Identifier | Example | Where it lives | What it identifies | Typical length |
|---|---|---|---|---|
| DNS name | `www.example.com` | Application layer, human-facing | A name that DNS translates into an address | Variable text |
| IP address | `192.168.1.10` or `2001:db8::1` | Network layer (Layer 3) | A device interface on an IP network, end to end | 32 bits (IPv4) or 128 bits (IPv6) |
| MAC address | `00:1A:2B:3C:4D:5E` | Data link layer (Layer 2) | A network interface on the local physical link | 48 bits |
| Port number | `443` | Transport layer (TCP or UDP) | A specific application or service inside a device | 16 bits |

> [!important]+ An IP address belongs to an interface, not permanently to a machine
>
> A device with two network cards has two IP addresses, one per interface, and usually two MAC addresses as well. A laptop that moves from Wi-Fi to a cable gets a different IP address on the new interface. This detail matters when you read routing tables and firewall logs.

A useful mental picture is that these identifiers are stacked. The DNS name is the label a human remembers. The IP address is the logical destination that stays the same from source to destination. The MAC address is the physical destination that changes at every router hop. The port is the final delivery point inside the destination machine. Ports are covered in detail in [[Ports-and-Port-Numbers]].

## The two-layer addressing idea

This is the single most important idea in the addressing module. IP addresses and MAC addresses are not competing systems; they do different jobs at different layers.

The IP address is an end-to-end, logical address. When your computer sends a packet to a server on another continent, the destination IP address in that packet remains the server's address the whole way. Routers read it, but they do not replace it.

The MAC address is a hop-by-hop, physical address. Ethernet and Wi-Fi move frames between devices on the same local network using MAC addresses. When a packet reaches a router, the router removes the old Ethernet frame, builds a new one, and writes the next router's MAC address into it. The IP packet inside stays the same.

```mermaid
flowchart LR
    A[Host A: IP 192.168.1.10] -->|"Frame to MAC of R1, packet to IP 203.0.113.5"| R1[Router R1]
    R1 -->|"Frame to MAC of R2, same packet to IP 203.0.113.5"| R2[Router R2]
    R2 -->|"Frame to MAC of server, same packet to IP 203.0.113.5"| S[Server: IP 203.0.113.5]
```

In this diagram, notice two things. The IP destination `203.0.113.5` never changes from the first arrow to the last. The MAC destination changes at every arrow. That is exactly why both address types are necessary: IP gives the network a stable destination to route toward, and MAC lets each physical link decide which device should receive the frame next.

The bridge between these two worlds on IPv4 networks is the Address Resolution Protocol (ARP), which maps an IPv4 address to a MAC address on the local link. The addressing view of that process is in [[ARP-and-MAC-Resolution]], while the protocol header details live in [[ARP]]. IPv6 uses a different mechanism described in [[IPv6-Neighbor-Discovery]].

## How a router uses address structure

A router does not store every device. It stores ranges of addresses, called routes. A route says, in effect, "for all addresses that start with these bits, send the packet out this interface toward this next router." The longest matching prefix wins, a rule called longest-prefix matching and explained in [[Routing-Tables]].

This is why the division between network bits and host bits is so useful. If a router can identify a network using only the first 16, 20, or 24 bits of an address, one short entry can cover thousands of devices. Without that structure, the global routing table would be impossibly large.

## Map of the addressing module

The notes in this module build on each other in the order below.

1. [[IPv4-Addressing]] teaches binary arithmetic and the structure of a 32-bit address from scratch. This is the foundation for everything else.
2. [[IPv4-Address-Classes]] explains the historical class system and why it was retired.
3. [[Public-and-Private-IP-Addresses]] separates addresses that can be used on the internet from those reserved for local networks.
4. [[Static-and-Dynamic-IP-Addressing]] shows how devices actually receive their addresses.
5. [[Subnet-Masks]], [[Subnetting-Fundamentals]], [[CIDR-Notation]], [[VLSM]], and [[Network-Address-and-Broadcast-Address]] form the calculation core of the module.
6. [[Default-Gateway]], [[MAC-Addressing]], and [[ARP-and-MAC-Resolution]] connect logical addresses to physical delivery on the local link.
7. [[IPv6-Addressing]], [[IPv6-Address-Types]], and [[IPv4-vs-IPv6]] extend the model to the next-generation protocol.
8. The routing notes, starting with [[Routing-Fundamentals]], explain how packets are forwarded between networks.

> [!tip]+ Read in order if subnetting is new to you
>
> Binary conversion in [[IPv4-Addressing]] is a prerequisite for [[Subnet-Masks]] and [[Subnetting-Fundamentals]]. Trying to subnet before you can convert a byte to binary is the most common reason beginners get stuck.

## Why addressing matters in cybersecurity

Nearly every network defense is written in terms of addresses. Firewall rules allow or deny traffic between IP ranges. Intrusion detection systems alert on traffic to or from suspicious addresses. DHCP logs tie a device to an address at a point in time. ARP tables reveal which physical device claimed an address on the local network.

Attackers use the same information. Network scanning probes address ranges to find live hosts. ARP spoofing abuses the gap between logical and physical addressing to redirect traffic. IP spoofing forges a source address to hide a sender's identity or to bypass a rule based on trusted addresses. You cannot read a packet capture, investigate an alert, or define a test scope without understanding which address is which.

Security work also depends on knowing which addresses are legitimate in a given place. [[Public-and-Private-IP-Addresses]] covers the reserved ranges that should never appear on the public internet, and that knowledge is the basis of ingress and egress filtering.

## Summary

Addressing is a layered system, not a single number. DNS names serve people, IP addresses serve routing across networks, MAC addresses serve delivery across a single link, and ports serve applications inside a device. The IP address stays constant end to end while MAC addresses change at each hop. Every later note in this module expands one part of this picture.

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — the original specification of the 32-bit IPv4 address and its network and host fields.
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122) — host requirements covering addressing, broadcast, and the link and network layer boundary.
- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — defines how IPv4 addresses are mapped to physical link addresses.
- [RFC 4291: IP Version 6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291) — the formal model for IPv6 addresses and the three address types.
