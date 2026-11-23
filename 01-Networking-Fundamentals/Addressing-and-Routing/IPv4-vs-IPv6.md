---
title: IPv4 vs IPv6
aliases:
  - IPv4 Compared to IPv6
  - IPv6 Differences
  - IPv4 and IPv6 Transition
tags:
  - networking
  - addressing
  - ipv4
  - ipv6
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# IPv4 vs IPv6

> [!info]+ Key idea
>
> IPv6 is not a simple patch of IPv4: it is a separate protocol with a much larger address space, a fixed header, different address notation, and different configuration defaults. Both protocols are in use today, and transition mechanisms let them coexist.

## Side-by-side comparison

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Total addresses | 2³² = 4,294,967,296 | 2¹²⁸ ≈ 3.4 × 10³⁸ |
| Notation | Four decimal octets, e.g. `192.168.1.10` | Eight hex groups, e.g. `2001:db8::1` |
| Prefix notation | `192.168.1.0/24` | `2001:db8:1::/64` |
| Typical LAN prefix | `/24` | `/64` |
| Header | 20 bytes minimum, variable options | 40 bytes fixed, optional extension headers |
| Header checksum | Present | Absent; upper layers check integrity |
| Router fragmentation | Routers may fragment | Routers do not fragment; source uses path MTU discovery |
| Address configuration | DHCP or manual | SLAAC, DHCPv6, manual, plus automatic link-local |
| Local link resolution | ARP broadcast | ICMPv6 Neighbor Discovery multicast |
| Broadcast | Exists (`255.255.255.255`) | Does not exist; multicast replaces it |
| NAT | Commonly required | Not needed for most global connectivity |
| Loopback | `127.0.0.1` | `::1` |
| Private-style range | RFC 1918 `10/8`, `172.16/12`, `192.168/16` | Unique local `fc00::/7` |

## Address size and notation

The most obvious difference is size. IPv4's roughly 4.3 billion addresses seemed generous in 1981 but were exhausted as the internet grew. IPv6's 2¹²⁸ addresses remove that limit and allow a large block to be assigned to nearly every device.

The notation follows from the size. IPv4 writes four 8-bit octets in decimal. IPv6 writes eight 16-bit groups in hexadecimal, with rules for suppressing leading zeros and compressing a run of zero groups. [[IPv4-Addressing]] and [[IPv6-Addressing]] teach the two notations from scratch.

A practical consequence is that IPv6 addresses are harder to type, read aloud, and remember. In practice people rely on DNS, configuration files, and copy-and-paste rather than manual transcription. [[CIDR-Notation]] applies equally to both protocols: the prefix length counts the leading network bits.

## Header differences

RFC 791 defines the IPv4 header. It is 20 bytes long when options are absent and can grow to 60 bytes with options. It includes a header checksum, identification fields used for fragmentation, and a time-to-live field.

RFC 2460 defines the IPv6 header. It is exactly 40 bytes and cannot grow. Features that would have been options in IPv4 are moved into separate extension headers placed between the IPv6 header and the payload. The IPv6 header drops the header checksum because link layers and transport protocols already perform error detection. It adds a flow label that can mark packets belonging to a particular traffic flow.

Routers may fragment IPv4 packets when needed. IPv6 routers never fragment; the sending device must discover the smallest maximum transmission unit along the path and size packets accordingly. Getting this wrong produces mysterious failures where small packets work and large ones do not, so path MTU discovery matters in IPv6 troubleshooting.

## Configuration and addressing behavior

IPv4 hosts normally obtain an address from DHCP, and a host has essentially one global IPv4 address per interface. If DHCP is unavailable, IPv4 link-local addressing may provide a `169.254.x.x` address with limited local connectivity.

IPv6 hosts are more self-sufficient. Every interface creates a link-local `fe80::` address automatically, and a router advertisement can supply a prefix for SLAAC. A single interface commonly holds several IPv6 addresses at once: a link-local address, a stable global address, and temporary privacy addresses. DHCPv6 exists for organizations that want centralized control. These methods are compared in [[Static-and-Dynamic-IP-Addressing]].

Address resolution also differs. IPv4 uses ARP, which broadcasts on the local link. IPv6 uses ICMPv6 Neighbor Discovery with multicast, described in [[IPv6-Neighbor-Discovery]].

## NAT and the end-to-end model

IPv4 private addresses from RFC 1918 are not routable on the internet, so almost every home and business network uses Network Address Translation to share one public address. [[NAT]] and [[PAT]] cover the mechanics. NAT breaks the original end-to-end model: outside devices cannot initiate a connection to an inside device without explicit port forwarding.

IPv6 was designed so every device can have a globally unique address, removing the need for NAT in normal deployments. NAT66 exists but is unusual. When an IPv6-only network must reach IPv4-only services, translation is done with NAT64 (RFC 6146) together with DNS64 (RFC 6147), which synthesizes IPv6 DNS records for IPv4 destinations. This is a transition tool, not the intended permanent architecture.

## Security differences

Several security facts are often overstated, so it is worth separating what the protocols actually do from what people assume.

- Early IPv6 specifications required IPsec support, but RFC 6434 changed that requirement to a recommendation. IPv6 is not automatically encrypted or authenticated.
- IPv6's large address space makes blind internet-wide scanning much harder, because a `/64` contains an enormous number of possible addresses. It does not make scanning impossible: attackers use DNS records, logs, and local neighbour discovery instead.
- IPv6 relies heavily on ICMPv6. Blocking all ICMPv6 breaks Neighbor Discovery and path MTU discovery, so firewalls need selective rules rather than a blanket deny.
- Both protocols can suffer from spoofing. IPv4 has ARP spoofing; IPv6 has rogue router advertisements and neighbour spoofing.
- NAT is not a security mechanism in either protocol. A firewall provides access control; NAT merely hides internal addresses. [[Public-and-Private-IP-Addresses]] covers the address ranges involved.

## Transition mechanisms

Because the two protocols are not directly compatible, networks use three broad strategies.

```mermaid
flowchart TD
    A[IPv4-only network] -->|"Tunnel IPv6 packets inside IPv4"| B[Dual-stack network]
    B -->|"Native IPv6 communication"| C[IPv6-only network]
    C -->|"NAT64 with DNS64 translates to IPv4"| A
    B -->|"Native IPv4 communication"| A
```

1. Dual stack (RFC 4213): a device runs both protocols and chooses one based on the destination. This is the most common approach during transition and is what most modern operating systems and home routers do.
2. Tunneling (for example 6to4, RFC 3056, or Teredo, RFC 4380): IPv6 packets are encapsulated inside IPv4 packets to cross an IPv4-only region. Tunneling preserves the IPv6 end-to-end model but adds overhead and depends on relay infrastructure.
3. Translation (NAT64 with DNS64): IPv6-only devices communicate with IPv4-only servers through a translating gateway. This is widely used by mobile networks but has protocol limitations.

The diagram shows possible paths, not a single required sequence. Which mechanism applies depends on what each side of the communication supports.

## Adoption status: facts and predictions

The following are verifiable facts at the time of writing:

- Both IPv4 and IPv6 are in active use. IPv4 has not been switched off.
- Modern operating systems, browsers, and most network equipment support IPv6.
- Many internet service providers and large content providers offer IPv6 connectivity.
- Measurement projects run by large content providers report that IPv6 carries a substantial and growing share of their traffic, but the exact percentage varies by region, provider, and time. Check a current measurement source rather than relying on a fixed number.

The following are predictions rather than established facts:

- IPv6 will eventually become the dominant internet protocol. This is widely expected but not guaranteed on a specific date.
- IPv4 will be completely retired. This may take many years, and some IPv4-only systems will persist behind translation gateways.

> [!note]+ Why this distinction matters
>
> Security and design decisions should be based on what is deployed and measurable today, not on when someone predicts IPv4 will disappear. A network that assumes IPv6 will "just replace IPv4" without planning transition mechanisms will have connectivity gaps.

## Summary

IPv6 offers a vastly larger address space, a fixed 40-byte header, prefix-based configuration through SLAAC, and no need for NAT in most cases. IPv4 remains widely deployed and relies on DHCP, ARP, and NAT. Dual stack, tunneling, and translation allow the two to coexist. Both protocols are facts of current networks; predictions about IPv4's eventual retirement should be treated as forecasts, not plans.

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — the IPv4 protocol and 20-byte header specification.
- [RFC 2460: Internet Protocol, Version 6 (IPv6) Specification](https://www.rfc-editor.org/rfc/rfc2460) — the 40-byte IPv6 header, extension headers, and fragmentation rules.
- [RFC 4213: Basic Transition Mechanisms for IPv6 Hosts and Routers](https://www.rfc-editor.org/rfc/rfc4213) — dual-stack and tunneling approaches.
- [RFC 3056: Connection of IPv6 Domains via IPv4 Clouds](https://www.rfc-editor.org/rfc/rfc3056) — the 6to4 tunneling mechanism.
- [RFC 6146: Stateful NAT64: Network Address and Protocol Translation from IPv6 Clients to IPv4 Servers](https://www.rfc-editor.org/rfc/rfc6146) — IPv6-to-IPv4 translation.
- [RFC 6147: DNS64: DNS Extensions for Network Address Translation from IPv6 Clients to IPv4 Servers](https://www.rfc-editor.org/rfc/rfc6147) — DNS support for NAT64.
- [RFC 6434: IPv6 Node Requirements](https://www.rfc-editor.org/rfc/rfc6434) — changes the IPsec support requirement from mandatory to recommended.
