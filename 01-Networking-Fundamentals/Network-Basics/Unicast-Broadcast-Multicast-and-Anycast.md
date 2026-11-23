---
title: Unicast Broadcast Multicast and Anycast
aliases:
  - Network Delivery Models
  - Unicast vs Multicast vs Anycast
tags:
  - networking
  - addressing
  - protocols
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Unicast, Broadcast, Multicast, and Anycast

> [!info]+ Key idea
>
> A delivery model describes who receives a packet: unicast sends to one host, broadcast to all hosts on a network, multicast to a group of interested hosts, and anycast to the nearest member of a group. Each model has characteristic addresses, uses, and security risks.

[[Network-Devices]] and [[Switch]] described how frames are forwarded. This note explains the four ways data can be addressed and delivered. The addressing details are developed in Module 04, and the supporting protocols such as ARP, IGMP, and DNS appear in Module 03.

## The four delivery models

Unicast is one-to-one delivery. A single sender addresses a single receiver. This is the normal mode of communication: a web request to one server, an email to one recipient, a file fetched from one host. Unicast uses the normal unicast address of the destination — a MAC address on a local link and an IP address across networks.

Broadcast is one-to-all delivery. A single sender addresses every host on a network segment. In IPv4, the limited broadcast address is `255.255.255.255`, and a directed broadcast targets all hosts on a specific network. At the data-link layer, broadcast frames use the MAC address `FF:FF:FF:FF:FF:FF`. Every device on the segment receives and processes a broadcast, which is why broadcasts are limited to a local network and not forwarded by routers by default.

Multicast is one-to-many delivery to a group. A sender addresses a multicast group, and only hosts that have joined that group receive the traffic. IPv4 multicast uses the address range `224.0.0.0` to `239.255.255.255` (a `/4` block); IPv6 multicast uses `ff00::/8`. At the data-link layer, IPv4 multicast maps to MAC addresses beginning `01:00:5e`. Hosts signal interest using IGMP (Internet Group Management Protocol) in IPv4 or MLD (Multicast Listener Discovery) in IPv6, and switches can use IGMP snooping to forward multicast only to ports with interested receivers.

Anycast is one-to-nearest delivery. The same address is assigned to multiple hosts, and the network routes each packet to the nearest one, usually by shortest path. From the sender's point of view it looks like unicast; the cleverness is in the routing. Anycast is defined mainly for IPv6, though it is widely used with IPv4 in practice through routing techniques.

```mermaid
flowchart TB
    subgraph U["Unicast: one to one"]
        US["Sender"] --> UR["One receiver"]
    end
    subgraph B["Broadcast: one to all"]
        BS["Sender"] --> B1["Host 1"]
        BS --> B2["Host 2"]
        BS --> B3["Host 3"]
    end
    subgraph M["Multicast: one to group"]
        MS["Sender"] --> M1["Group member"]
        MS --> M2["Group member"]
        MS --> X["Non-member: no traffic"]
    end
    subgraph A["Anycast: one to nearest"]
        AS["Sender"] --> AN["Nearest of several<br/>servers with same address"]
    end
```

The four boxes show the essential difference: how many receivers get the packet, and whether the network chooses among them.

## Where each model is used

Broadcast is essential for local discovery. ARP (Address Resolution Protocol) uses a broadcast to ask "which MAC address owns this IP address?" DHCP uses broadcast so a new device with no address can find a DHCP server. Because IPv4 has no broadcast in the modern IPv6 protocol, IPv6 replaces these functions with multicast and Neighbor Discovery. See [[ARP]], [[DHCP]], and [[IPv6-Neighbor-Discovery]].

Multicast is used when one source must reach many interested receivers efficiently. Examples include streaming video to many subscribers, IPTV, and routing-protocol hellos: OSPF sends to multicast addresses `224.0.0.5` (all OSPF routers) and `224.0.0.6` (designated routers). Sending each recipient a separate unicast stream would waste bandwidth; multicast sends one copy that the network duplicates only where paths diverge.

Anycast is the backbone of important internet infrastructure. DNS root servers and many public recursive resolvers (such as the well-known `8.8.8.8`) are anycast: the same address is announced from many locations, and users reach a nearby instance. This reduces latency and improves resilience. Content delivery networks use anycast to direct users to a nearby edge location.

Unicast dominates ordinary application traffic: web, email, file transfer, and remote access are normally one-to-one conversations.

## Comparison table

| Model | Receives it | Typical address | Example uses | Router behaviour |
|---|---|---|---|---|
| Unicast | One specific host | Host IP and MAC | Web, email, file transfer | Forwarded across networks |
| Broadcast | All hosts on the local segment | `255.255.255.255`, MAC `FF:FF:FF:FF:FF:FF` | ARP, DHCP | Not forwarded by default |
| Multicast | Hosts in a joined group | `224.0.0.0/4`, `ff00::/8` | Streaming, OSPF hellos, IGMP | Forwarded by multicast-aware routers |
| Anycast | Nearest one of several hosts | Shared unicast-style address | DNS root servers, CDN edges | Routed to nearest instance |

## Security implications

Broadcast storms. Because a broadcast reaches every device on a segment, a malfunctioning device or a malicious actor can generate a flood of broadcasts that consumes bandwidth and CPU on every host — a broadcast storm. Layer-2 loops make storms dramatically worse because frames circulate and multiply; STP is the defense (see [[Switch]] and [[Network-Topologies]]). Routers limiting broadcasts to the local segment contain the damage.

Amplification attacks. Some protocols respond to a small request with a much larger reply, and broadcast or spoofing lets an attacker multiply that effect. The historical Smurf attack sent ICMP echo requests with a spoofed source address to a network's broadcast address, causing many hosts to reply to the victim. Modern DNS amplification attacks send small queries with a spoofed victim source to open DNS resolvers, which return large responses to the victim. Anycast can help absorb such traffic by spreading it across many locations, but it can also be abused if an attacker uses the anycast infrastructure itself. Defenses include disabling directed broadcast, rate limiting, ingress filtering (BCP 38) to block spoofed source addresses, and closing open resolvers.

Multicast abuse and eavesdropping. An attacker can join a multicast group to receive traffic intended for that group, so group membership must be controlled where the data is sensitive. Multicast also complicates firewall and monitoring design because one packet can reach many hosts. IGMP snooping prevents multicast from being flooded to every switch port.

ARP and DHCP risks. Because ARP and DHCP rely on broadcast and have weak built-in authentication, attackers can forge ARP replies or offer rogue DHCP leases to redirect traffic. Defenses such as dynamic ARP inspection and DHCP snooping validate these messages at the switch.

> [!note]+ IPv6 removes broadcast
>
> IPv6 has no broadcast address. Functions that IPv4 performs with broadcast are handled by multicast, for example the `ff02::1` all-nodes multicast group and the `ff02::2` all-routers group. Neighbor Discovery replaces ARP using multicast and ICMPv6. This is a genuine protocol difference worth remembering.

## Where this leads

Continue with [[Full-Duplex-Half-Duplex-and-Simplex]] to finish the module. For deeper protocol treatment, see [[ARP]], [[IGMP]], and [[DNS]] in Module 03, and [[IPv6-Address-Types]] in Module 04.

## References

- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 1112: Host Extensions for IP Multicasting](https://www.rfc-editor.org/rfc/rfc1112)
- [RFC 4861: Neighbor Discovery for IP version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc4861)
- [RFC 2827 / BCP 38: Network Ingress Filtering](https://www.rfc-editor.org/rfc/rfc2827)
- [IANA IPv4 Multicast Address Space Registry](https://www.iana.org/assignments/multicast-addresses/multicast-addresses.xhtml)
