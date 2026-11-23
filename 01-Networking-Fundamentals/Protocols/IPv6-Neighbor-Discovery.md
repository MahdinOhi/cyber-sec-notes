---
title: IPv6 Neighbor Discovery Protocol (NDP)
aliases:
  - NDP
  - Neighbor Discovery Protocol
  - IPv6 Neighbor Discovery
tags:
  - networking
  - protocols
  - layer-3
  - ipv6
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# IPv6 Neighbor Discovery Protocol (NDP)

> [!info]+ Key idea
>
> Neighbor Discovery (NDP) is the IPv6 protocol that replaces ARP and adds much more: it finds neighbors, discovers routers and prefixes, detects duplicate addresses, and tracks whether neighbors are still reachable. It is defined in RFC 4861, is built from ICMPv6 messages at Layer 3, and uses no TCP or UDP ports.

## Introduction: why IPv6 replaced ARP

In IPv4, two separate jobs are handled by different protocols. ARP resolves an IPv4 address to a MAC address (see [[ARP]]), while router discovery and other local functions rely on additional mechanisms. IPv6 takes a different approach. It folds all of these local-link jobs into one protocol: the Neighbor Discovery Protocol, defined in RFC 4861.

RFC 4861 explicitly says that IPv6 Neighbor Discovery corresponds to a combination of ARP, ICMP Router Discovery, and ICMP Redirect from the IPv4 world. By combining them into one protocol built on ICMPv6, IPv6 gains several advantages:

- Router discovery is built in, so hosts do not need to sniff routing protocols to find their router.
- Router Advertisements carry link-layer addresses, so no extra resolution exchange is needed for the router.
- Router Advertisements carry the network prefix, removing the need for a separate subnet mask mechanism.
- Address resolution multicasts are spread across about 16 million solicited-node multicast addresses, so unrelated hosts are rarely interrupted, unlike ARP's broadcast to everyone.
- Built-in reachability tracking lets a host detect a failed neighbor or router and switch to an alternate, which ARP does not do.

> [!important]+ NDP uses ICMPv6, not ports
>
> NDP messages are ICMPv6 messages. In the IPv6 header, the Next Header field is set to `58`, the protocol number for ICMPv6. There is no TCP or UDP header and no port number anywhere in an NDP message. When you read a capture, you see an IPv6 header, then ICMPv6, then the NDP message fields. This is the same design principle as [[ICMP]] and [[IGMP]] at Layer 3, and it contrasts with ARP, which sits at the link layer and is encapsulated directly in Ethernet.

## The five NDP message types

RFC 4861 defines five ICMPv6 message types for Neighbor Discovery. The numbers are the ICMPv6 Type values assigned by IANA:

| ICMPv6 Type | Message | Purpose |
|---|---|---|
| 133 | Router Solicitation (RS) | A host asks routers to send a Router Advertisement immediately instead of waiting for the next scheduled one. |
| 134 | Router Advertisement (RA) | A router announces its presence and provides prefixes, flags, hop limit, and MTU information. Sent periodically or in response to an RS. |
| 135 | Neighbor Solicitation (NS) | A node asks for a neighbor's link-layer address, checks reachability, or performs Duplicate Address Detection. |
| 136 | Neighbor Advertisement (NA) | A node responds to an NS, or announces a change in its link-layer address. |
| 137 | Redirect | A router tells a host that a better first-hop router or destination exists for a particular target. |

Every NDP message has an ICMPv6 header with Type, Code (usually `0`), and Checksum, plus message-specific fields. NDP messages also use the Hop Limit value of `255` in the IPv6 header. This is a deliberate security feature: any message with a hop limit below `255` was forwarded by a router and cannot have originated on the local link, so the receiver discards it. This blocks off-link attackers from injecting NDP messages.

NDP messages carry options (called TLVs, type-length-value fields) such as the Source Link-Layer Address, Target Link-Layer Address, Prefix Information, MTU, and Redirected Header options. These options carry the MAC addresses and network parameters the protocol exchanges.

## Address resolution: how NDP finds a neighbor

The most direct replacement for ARP is NDP address resolution. Suppose host A wants to send a packet to host B on the same link and knows B's IPv6 address but not B's MAC address.

Instead of broadcasting to everyone as ARP does, A sends a Neighbor Solicitation to a special multicast address called the solicited-node multicast address of B. This address is formed by taking a fixed prefix, `FF02::1:FF00:0/104`, and appending the last 24 bits of B's IPv6 address. Because the address is derived from the target, only nodes whose addresses share those last 24 bits will be listening. In practice this is usually just B, so other hosts are not disturbed. B then replies with a unicast Neighbor Advertisement containing its MAC address.

A also uses two other well-known multicast groups:

- `FF02::1` is the all-nodes multicast group, equivalent to IPv4's `224.0.0.1`. Router Advertisements and unsolicited Neighbor Advertisements are sent here.
- `FF02::2` is the all-routers multicast group, equivalent to IPv4's `224.0.0.2`. Router Solicitations are sent here.

```mermaid
sequenceDiagram
    participant A as Host A
    participant SN as Solicited-node group FF02::1:FF00:20
    participant B as Host B
    Note over A: Neighbor cache has no entry for 2001:db8::20
    A->>SN: Neighbor Solicitation (type 135)<br/>Target=2001:db8::20<br/>includes A's MAC address
    SN->>B: Delivered because B listens to that group
    Note over B: Target address matches mine
    B->>A: Neighbor Advertisement (type 136, unicast)<br/>Target=2001:db8::20<br/>includes B's MAC address
    Note over A: Creates/updates neighbor cache entry<br/>MAC(B) is now known
```

The diagram highlights two efficiencies compared with ARP. First, the request is multicast to a narrowly targeted group rather than a full broadcast. Second, A includes its own link-layer address in the solicitation, so B learns A's MAC address from the same exchange. One request/reply pair resolves the mapping in both directions.

## Duplicate Address Detection (DAD)

Before a node starts using a new unicast address, it must check that no other node on the link is already using it. This process is Duplicate Address Detection, specified in RFC 4862 and using NDP Neighbor Solicitations.

The node assigns the address a tentative status and sends a Neighbor Solicitation for that tentative address. Crucially, the source address of this solicitation is the unspecified address (`::`), because the node does not yet consider the address valid. The solicitation is sent to the solicited-node multicast address of the tentative address.

- If no Neighbor Advertisement comes back, the node assumes the address is unique and marks it preferred, so it can begin using it.
- If a Neighbor Advertisement arrives, another node is already using the address. The tentative address must not be used, and the node must choose another one or stop autoconfiguration.

DAD is a major improvement over IPv4, where duplicate addresses often go unnoticed until they cause strange intermittent failures, and where gratuitous ARP is the informal detection mechanism.

## Router discovery and SLAAC context

NDP also lets hosts find routers and automatically configure themselves, a feature called Stateless Address Autoconfiguration (SLAAC), specified in RFC 4862.

1. When a host's interface starts, it sends a Router Solicitation to `FF02::2` (all routers), asking for an immediate reply.
2. Routers respond with Router Advertisements to `FF02::1` (all nodes). Routers also send unsolicited RAs periodically.
3. A Router Advertisement contains the network prefix and prefix length, a suggested hop limit, an optional MTU, and important flags: the M flag (Managed address configuration) tells hosts to use DHCPv6 for addresses, and the O flag (Other configuration) tells them to get other information such as DNS from DHCPv6.
4. If DHCPv6 is not required, the host builds its own global address by combining the advertised prefix with an interface identifier derived from its MAC address or a randomly generated value. It then runs DAD on that address before using it.
5. The advertising router's link-local address becomes the host's default gateway. Hosts keep a default router list and use NDP reachability tracking to detect a failed router and switch to another.

This is a major difference from IPv4, where a host normally needs DHCP (see [[DHCP]]) or manual configuration to learn its address, subnet mask, and default gateway. In IPv6, routers advertise all of this.

## The Neighbor Discovery cache

Each node maintains a neighbor cache, which is the IPv6 equivalent of the ARP cache. It maps an on-link IPv6 address to a link-layer (MAC) address and records the state of that entry. RFC 4861 defines several states:

- INCOMPLETE: resolution is in progress; a Neighbor Solicitation has been sent but no advertisement has arrived yet.
- REACHABLE: a recent confirmation shows the path to the neighbor is working.
- STALE: the entry is still valid but the time since the last confirmation has passed.
- DELAY: a packet was sent to a stale neighbor and the node is waiting for a reachability hint before probing.
- PROBE: the node is actively sending Neighbor Solicitations to confirm reachability.

This state machine, called Neighbor Unreachability Detection, is what lets IPv6 react quickly when a neighbor's MAC address changes or a router fails. ARP has no equivalent; its cache entries simply expire on a timer.

As with [[ARP]], you can inspect neighbor state from the command line:

```bash
# Linux: show the IPv6 neighbour cache (same command shows ARP too)
ip -6 neigh show

# Windows: display the neighbour cache (includes IPv6 entries)
netsh interface ipv6 show neighbors
```

## Security: threats and defenses

NDP has no built-in authentication in its basic form, so it inherits many of the same trust problems as ARP, and adds a few of its own.

> [!warning]+ Authorized use only
>
> The attacks described here belong in an isolated lab with virtual machines or a dedicated test network. Never inject NDP messages or rogue advertisements on a network you do not own or administer.

Threats:

- Neighbor spoofing / neighbor cache poisoning: an attacker sends forged Neighbor Advertisements claiming that a victim's IPv6 address maps to the attacker's MAC address. This enables man-in-the-middle and denial-of-service attacks, much like ARP spoofing in [[ARP]].
- Rogue Router Advertisement: an attacker sends a fake RA claiming to be a default router. Hosts may add the attacker as their gateway and send traffic through it, allowing interception, or the fake prefix and flags can break addressing entirely. Because RAs are normally multicast to all nodes, a single forged RA can affect every host on the link.
- NDP spoofing during DAD: an attacker can answer a victim's DAD solicitations to prevent a legitimate host from configuring an address, or claim addresses to disrupt others.
- Denial of service: floods of forged NDP messages can exhaust a node's neighbor cache or force repeated resolution and state changes. Redirect misuse can mislead hosts about better paths.

Defenses:

- RA Guard: a switch feature (standardized in RFC 6105) that drops Router Advertisements arriving on ports where routers are not expected, such as access ports connected to end hosts. This is the most important practical defense against rogue RAs.
- SEND with CGA: Secure Neighbor Discovery (RFC 3971) uses Cryptographically Generated Addresses (CGA, RFC 3972) and signatures to prove ownership of an address and authenticate NDP messages. It addresses the root cause, the lack of authentication, but requires support on both hosts and routers and is not widely deployed.
- DHCPv6 shield: on networks that use DHCPv6, switches can block unauthorized DHCPv6 server messages, preventing attackers from handing out malicious configuration alongside or instead of RAs.
- Switch port security and binding tables: limiting allowed MAC addresses per port and using DHCP snooping style bindings limits an attacker's ability to inject frames from spoofed MAC addresses.
- Hop limit validation: receivers already discard NDP messages with a hop limit other than 255, which protects against off-link injection. This is part of the protocol itself rather than an added defense.

## Observing NDP in Wireshark

Wireshark can show NDP messages with several display filters:

```text
icmpv6                  # all ICMPv6 traffic, including NDP and ping
ndp                     # Neighbor Discovery messages specifically
ipv6.nd                 # alternative field-based filter for NDP
```

You can narrow to individual message types:

```text
icmpv6.type == 133      # Router Solicitations
icmpv6.type == 134      # Router Advertisements
icmpv6.type == 135      # Neighbor Solicitations
icmpv6.type == 136      # Neighbor Advertisements
ipv6.nd.ns.target_address == 2001:db8::20
```

Expected observations:

- Router Solicitations go to `FF02::2`, and Router Advertisements go to `FF02::1`; both show an IPv6 hop limit of `255`.
- Neighbor Solicitations for address resolution are sent to a solicited-node multicast address beginning `FF02::1:FF`, while the replies are unicast back to the requester.
- DAD solicitations have the unspecified address `::` as the source and the tentative address as the target.
- Router Advertisements contain Prefix Information options and the M and O flags that tell hosts whether to use DHCPv6.
- In the IPv6 header the Next Header value is `58` (ICMPv6). There are no TCP or UDP ports anywhere in these packets.
- Unexpected RAs from a host-looking MAC address, or many unsolicited Neighbor Advertisements claiming different addresses, are warning signs of rogue NDP activity.

## Summary

IPv6 Neighbor Discovery folds ARP-style address resolution, router discovery, prefix discovery, duplicate address detection, and reachability tracking into one ICMPv6-based protocol at Layer 3. It uses targeted solicited-node multicast instead of broadcast, includes a neighbor cache with real reachability states, and supports automatic address configuration through Router Advertisements. Its lack of built-in authentication creates security risks that mirror ARP spoofing, so defenses such as RA Guard, SEND, and switch port security matter. For the IPv4 approach, see [[ARP]]; for the address background, see [[IPv6-Addressing]] and [[IPv6-Address-Types]].

## References

- [RFC 4861: Neighbor Discovery for IP version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc4861) — T. Narten et al., September 2007 (the core NDP specification).
- [RFC 4862: IPv6 Stateless Address Autoconfiguration](https://www.rfc-editor.org/rfc/rfc4862) — defines SLAAC and Duplicate Address Detection behavior.
- [RFC 4443: Internet Control Message Protocol (ICMPv6) for IPv6](https://www.rfc-editor.org/rfc/rfc4443) — the ICMPv6 message format that NDP uses.
- [RFC 3971: SEcure Neighbor Discovery (SEND)](https://www.rfc-editor.org/rfc/rfc3971) and [RFC 3972: Cryptographically Generated Addresses (CGA)](https://www.rfc-editor.org/rfc/rfc3972) — the authentication approach for NDP.
- [RFC 6105: IPv6 Router Advertisement Guard](https://www.rfc-editor.org/rfc/rfc6105) — the standard RA Guard defense against rogue advertisements.
- [Wireshark Wiki: ICMPv6](https://wiki.wireshark.org/ICMPv6) — display filters and example captures for NDP and ICMPv6.
