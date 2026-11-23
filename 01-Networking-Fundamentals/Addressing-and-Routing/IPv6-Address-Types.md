---
title: IPv6 Address Types
aliases:
  - IPv6 Unicast Multicast Anycast
  - IPv6 Address Scopes
  - Solicited-Node Multicast
tags:
  - networking
  - addressing
  - ipv6
  - protocols
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# IPv6 Address Types

> [!info]+ Key idea
>
> IPv6 has three address types: unicast for one interface, multicast for a group, and anycast for the nearest member of a group. There is no broadcast address; IPv6 uses multicast instead. The leading bits of the address reveal its type.

## The three address types

RFC 4291 defines three kinds of IPv6 address:

- Unicast identifies one interface. A packet sent to a unicast address is delivered to that interface.
- Multicast identifies a group of interfaces. A packet is delivered to every member of the group.
- Anycast identifies a set of interfaces, usually on different devices. A packet is delivered to the nearest one according to the routing protocol's distance measure.

IPv6 has no broadcast. Tasks that IPv4 performs with broadcast are handled by multicast, typically the all-nodes multicast address. The same RFC states that broadcast addresses do not exist in IPv6 and their function is superseded by multicast.

## Address type summary

| Address type or range | Prefix | Delivery scope | Purpose |
|---|---|---|---|
| Unspecified address | `::/128` | None | Means "no address"; used as a source during duplicate address detection |
| Loopback | `::1/128` | Local host only | A node sends a packet to itself |
| Global unicast | `2000::/3` | Global | Publicly routable addresses assigned by registries and providers |
| Link-local unicast | `fe80::/10` | One link only | Automatic addressing, neighbour discovery, no router needed |
| Unique local | `fc00::/7` | A site or organization | Private-style addresses, not routable on the global internet |
| Site-local, deprecated | `fec0::/10` | A site | Retired in 2004; new implementations treat it as ordinary unicast |
| Multicast | `ff00::/8` | Defined by scope bits | One-to-many delivery to group members |
| Anycast | Taken from unicast space | Defined by where it is configured | Delivered to the nearest member of a set |
| IPv4-mapped | `::ffff:0:0/96` | Global | Represents an IPv4 address inside an IPv6 address |
| IPv4-compatible, deprecated | `::/96` | Global | Former transition format, no longer used |

## Unicast addresses

### Global unicast

Global unicast addresses are the IPv6 equivalent of public IPv4 addresses. RFC 4291 identifies them by the leading bits `001`, which correspond to the range `2000::/3`. That covers all addresses from `2000::` through `3fff::`, leaving ample room for future allocation.

A global unicast address normally has a 64-bit routing prefix plus a 64-bit interface ID. The prefix may be divided into a global routing prefix and a subnet ID, as described in [[IPv6-Addressing]]. Examples in documentation use `2001:db8::/32`, which is reserved by RFC 3849 and is never assigned to a real host.

### Link-local unicast

Link-local addresses use the prefix `fe80::/10`. Every IPv6-enabled interface creates one automatically, even without a router or DHCP server. Routers never forward packets whose source or destination is link-local, so these addresses are useful only on the directly connected link.

Neighbour discovery and automatic address configuration depend on link-local addresses. Because they can repeat on different interfaces, a scope identifier is often needed; see [[IPv6-Addressing]].

### Unique local

Unique local addresses use `fc00::/7`, which spans `fc00::/8` and `fd00::/8`. They were defined in RFC 4193 as a private-style range for sites that need addresses valid across multiple links but not on the global internet. The `fd00::/8` half is intended for locally generated prefixes with a randomly chosen 40-bit global ID, which reduces the chance of overlap when organizations merge.

Unique local addresses replaced the older site-local range `fec0::/10`. RFC 3879 deprecated site-local addresses in 2004 because their scope was ambiguous, and RFC 4291 states that new implementations must treat that prefix as ordinary global unicast. If you see `fec0:` in an old document, treat it as historical.

### Loopback and unspecified

The address `::1` is the loopback address. A node uses it to send a packet to itself; routers must never forward it. It is the IPv6 equivalent of IPv4's `127.0.0.1`.

The unspecified address is all zeros, written `::`. It means the absence of an address rather than a destination. A host that has not yet chosen an address may use it as a source address during duplicate address detection, but it must never be used as a destination.

## Multicast addresses

IPv6 multicast addresses start with eight 1 bits, giving the prefix `ff00::/8`. The next four bits are flags, followed by four scope bits and a 112-bit group ID:

```text
| 8 bits | 4 flags | 4 scope |        112 bits         |
+--------+---------+---------+-------------------------+
|11111111| 0RPT    |  scope  |       group ID          |
+--------+---------+---------+-------------------------+
```

The scope field limits how far the packet travels. Common values from RFC 4291 are 1 for interface-local, 2 for link-local, 5 for site-local, 8 for organization-local, and E for global. For example:

- `ff02::1` is the all-nodes multicast address with link-local scope. Every IPv6 interface on the link listens to it.
- `ff02::2` is the all-routers multicast address with link-local scope.
- `ff05::2` is the all-routers address with site-local scope.

Multicast addresses are never used as source addresses. Routers forward them only within the scope named in the address.

## Solicited-node multicast

A solicited-node multicast address is derived from a unicast or anycast address. It uses the prefix `ff02:0:0:0:0:1:ff00::/104` and copies the low-order 24 bits of the unicast address into the final 24 bits. RFC 4291 gives the structure `FF02:0:0:0:0:1:FFXX:XXXX`.

Worked example using the EUI-64 address from [[IPv6-Addressing]]:

```text
Unicast address:       2001:db8:1:0:021a:2bff:fe3c:4d5e
Low 24 bits:                                      3c:4d:5e
Solicited-node:        ff02:0:0:0:0:1:ff3c:4d5e
Compressed:            ff02::1:ff3c:4d5e
```

Every device joins the solicited-node multicast group for each of its unicast addresses. A neighbour that needs to resolve that address sends its query to this group instead of to a broadcast address. Only devices sharing those low 24 bits need to inspect the query, which is far less disruptive than IPv4 broadcast ARP. This mechanism is central to [[IPv6-Neighbor-Discovery]].

## Anycast addresses

An anycast address is assigned to more than one interface, typically on different devices. Packets sent to it go to the nearest member according to the routing protocol's distance. Anycast addresses are drawn from the unicast address space and are not syntactically distinguishable from unicast addresses; devices must be explicitly configured to know that an address is anycast.

A predefined example is the subnet-router anycast address. It is formed from a subnet prefix with all interface ID bits set to zero. For the prefix `2001:db8:1::/64`, the subnet-router anycast address is `2001:db8:1::`. A packet sent there reaches one router on that subnet. All routers are required to support it.

Anycast is useful for services that should be reached at a nearby instance, such as a DNS resolver or a content service. The trade-off is that a widely dispersed anycast set needs many specific routing entries, which limits how large a global anycast service can be.

## IPv4 addresses inside IPv6

Two formats carry an IPv4 address in the low 32 bits of an IPv6 address.

- IPv4-mapped address: `::ffff:0:0/96`, written for example as `::ffff:192.0.2.128`. It represents an IPv4-only node in an IPv6 address and is used by dual-stack software APIs. RFC 4291 still defines it.
- IPv4-compatible address: `::/96`, written for example as `::192.0.2.128`. RFC 4291 deprecates this format because modern transition mechanisms no longer use it.

These are address representations, not a method for making IPv4 and IPv6 networks talk directly. Translation between the protocols uses mechanisms such as NAT64, described in [[IPv4-vs-IPv6]].

## Why there is no broadcast

IPv4 broadcast forces every device on a link to process a frame. On a busy network this interrupts devices that have no interest in the message. IPv6 replaces broadcast with specifically defined multicast groups: all-nodes for messages everyone needs, all-routers for router messages, and solicited-node for address resolution. A device only processes traffic for groups it joined. This is one reason IPv6 neighbour discovery is more efficient than IPv4 ARP.

## Summary

IPv6 defines unicast, multicast, and anycast addresses and no broadcast. Global unicast uses `2000::/3`, link-local uses `fe80::/10`, unique local uses `fc00::/7`, and multicast uses `ff00::/8`. Solicited-node multicast replaces broadcast for address resolution, which is why [[IPv6-Neighbor-Discovery]] depends on it. Loopback is `::1` and the unspecified address is `::`.

## References

- [RFC 4291: IP Version 6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291) — defines all address types, multicast format, solicited-node addresses, and the absence of broadcast.
- [RFC 4193: Unique Local IPv6 Unicast Addresses](https://www.rfc-editor.org/rfc/rfc4193) — defines the `fc00::/7` range.
- [RFC 3879: Deprecating Site Local Addresses](https://www.rfc-editor.org/rfc/rfc3879) — explains why `fec0::/10` was retired.
- [RFC 4861: Neighbor Discovery for IP version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc4861) — uses solicited-node multicast and the all-nodes address.
- [RFC 3849: IPv6 Address Prefix Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc3849) — reserves `2001:db8::/32` for examples.
