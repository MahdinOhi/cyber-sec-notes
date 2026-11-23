---
title: Public and Private IP Addresses
aliases:
  - Public vs Private IP
  - RFC 1918 Private Ranges
  - Special-Use IPv4 Addresses
tags:
  - networking
  - addressing
  - ipv4
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Public and Private IP Addresses

> [!info]+ Key idea
>
> Public IP addresses are globally unique and registered so they can be reached across the internet. Private IP addresses from RFC 1918 can be reused freely inside separate organizations and must be translated or tunneled to reach the public internet.

## Two kinds of IPv4 address

Not all IPv4 addresses are usable on the public internet. The address space is divided by agreement into blocks with different purposes.

A public address is globally unique. It is assigned through a registration hierarchy and can be reached by any other device on the internet, subject to firewall rules. A web server that the whole world can visit needs a public address.

A private address is only meaningful inside an organization. The same address can be used by thousands of different companies at the same time, because those addresses are never forwarded between organizations. RFC 1918, published in 1996, reserved three blocks for this purpose.

```mermaid
flowchart LR
    HA[Laptop 192.168.1.10] --> SW[Home switch or access point]
    SW --> RT[Router with public address 203.0.113.5]
    RT -->|"NAT translates private source to public source"| IN[Public internet]
    IN --> SR[Public server 198.51.100.20]
```

In this diagram the laptop's private address never appears on the public internet. The router performs Network Address Translation ([[NAT]]), replacing the private source address with its own public one for outbound traffic.

## How public addresses are allocated

Public addresses are a finite global resource, so they are allocated through a hierarchy:

1. The Internet Assigned Numbers Authority (IANA) manages the global pool and allocates large blocks to Regional Internet Registries (RIRs).
2. The five RIRs allocate smaller blocks to internet service providers and organizations in their regions: ARIN (North America), RIPE NCC (Europe and nearby regions), APNIC (Asia-Pacific), LACNIC (Latin America), and AFRINIC (Africa).
3. Internet service providers assign addresses from their blocks to customers, and organizations subnet the blocks they receive.

This hierarchy is what makes aggregation possible. Because a provider's customers all use addresses from one block, the provider can advertise a single route for them. [[CIDR-Notation]] explains how that aggregation works in binary.

An organization that needs public addresses must justify its request and cannot simply pick numbers it likes. Using arbitrary public addresses that belong to someone else causes routing conflicts and is a well-known historical problem that RFC 1918 was written to avoid.

## The RFC 1918 private ranges

RFC 1918 reserves exactly three IPv4 blocks for private use.

| RFC 1918 block | CIDR prefix | Address range | Total addresses | Often called |
|---|---|---|---|---|
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` | 16,777,216 addresses | 2²⁴ | The 24-bit block |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` | 1,048,576 addresses | 2²⁰ | The 20-bit block |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` | 65,536 addresses | 2¹⁶ | The 16-bit block |

Notice that `172.16.0.0/12` is often misread as `172.16.0.0/16`. The `/12` means the range runs from `172.16.0.0` through `172.31.255.255`, which is 16 consecutive `/16` blocks. The binary reason is shown in [[CIDR-Notation]].

RFC 1918 requires that routers do not propagate routes to these ranges between organizations, and that packets with private source or destination addresses are not forwarded across organization boundaries. Internet service providers are expected to filter them.

> [!important]+ Private does not mean secret
>
> A private address is not encrypted or hidden. It is simply not globally routable. Inside a network, anyone with access can see and scan private addresses. Security still depends on firewalls, segmentation, authentication, and encryption.

## Other special-use IPv4 ranges

Several other blocks are reserved for specific purposes. Knowing them helps you recognize whether an address in a log is normal or suspicious.

| Address block | Purpose | Defined in |
|---|---|---|
| `127.0.0.0/8` | Loopback: traffic stays inside the local device. `127.0.0.1` is the most commonly used address. | RFC 1122 |
| `169.254.0.0/16` | IPv4 link-local, used automatically when no address is configured and no DHCP server answers. | RFC 3927 |
| `100.64.0.0/10` | Shared address space for Carrier-Grade NAT (CGNAT), used by service providers between their equipment and customer routers. | RFC 6598 |
| `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` | Documentation and examples (TEST-NET-1, TEST-NET-2, TEST-NET-3). They should never appear on the public internet. | RFC 5737 |
| `224.0.0.0/4` | IPv4 multicast. | RFC 1112 |
| `240.0.0.0/4` | Reserved, formerly Class E experimental space. | RFC 791 |

The CGNAT range deserves extra explanation. When a service provider runs out of public IPv4 addresses, it can place many customers behind one shared public address. The addresses on the provider side of the customer router come from `100.64.0.0/10`, which is deliberately separate from RFC 1918 space so it does not clash with the customer's own private network. RFC 6598 requires providers to filter these addresses at their boundaries and not advertise them globally. This creates challenges for logging and for applications that expect an incoming connection, because multiple customers share one public identity.

The documentation ranges solve a different problem. If every textbook used `192.168.1.1` in examples, those addresses would overlap with real home networks. RFC 5737 gives writers blocks that are guaranteed never to be assigned to a real host. The IPv6 equivalent is `2001:db8::/32`, defined in RFC 3849. This textbook uses documentation ranges in most examples for exactly that reason.

## Overlapping private ranges

Because private addresses are reused, two networks that merge may both use `192.168.1.0/24`. Their devices cannot communicate directly until one side is renumbered. The same problem appears when a corporate laptop connects to a VPN and both the home network and the corporate network use `192.168.0.0/24`.

RFC 1918 acknowledges this drawback and recommends choosing sub-blocks carefully, and it notes that DHCP can reduce the cost of renumbering. In a large network, using the `10.0.0.0/8` block with a deliberate subnet plan gives far more room than relying on `192.168.0.0/24`. [[VLSM]] and [[Subnetting-Fundamentals]] show how to build such a plan.

## Security implications

Address ranges appear directly in defensive controls:

- Border filtering: packets entering an organization from the internet should not have a private source address. Packets leaving should not have a private destination address. This is part of ingress and egress filtering recommended by RFC 3704 and related best practices.
- Firewall rules: rules are written around address ranges. A rule that trusts `10.0.0.0/8` trusts every device in that range, so a clear addressing plan is essential.
- Logging and attribution: with NAT, a single public address represents many internal devices. Logs must record port mappings or internal addresses to identify an individual host.
- Loopback spoofing: packets with a source address in `127.0.0.0/8` should never arrive from a network cable. Seeing one suggests spoofing or a misconfigured application.
- Link-local risks: `169.254.0.0/16` addresses appear when DHCP fails. A device with a link-local address often has no default gateway, so it can talk only to directly connected neighbors. Attackers on the same link can still reach it.
- Rogue services: a device that falsely claims to be the network's router or address server can disrupt addressing. DHCP and router advertisement protections are discussed in [[Static-and-Dynamic-IP-Addressing]].

> [!warning]+ Lab safety
>
> Filtering rules and address changes affect real connectivity. Practice them in a personal virtual machine, a local lab, or Cisco Packet Tracer. Do not change the addressing or filtering of a network you do not own or administer.

## Summary

Public addresses are registered and globally unique; private RFC 1918 addresses are reusable and confined to an organization. Loopback, link-local, CGNAT shared space, and documentation ranges each have a specific role and should be recognized on sight. Filtering these ranges at network boundaries is a standard defensive measure.

## References

- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — defines the three private address blocks and the rules for routing them.
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122) — specifies loopback address behavior.
- [RFC 3927: Dynamic Configuration of IPv4 Link-Local Addresses](https://www.rfc-editor.org/rfc/rfc3927) — defines the `169.254.0.0/16` link-local range.
- [RFC 6598: IANA-Reserved IPv4 Prefix for Shared Address Space](https://www.rfc-editor.org/rfc/rfc6598) — defines `100.64.0.0/10` for Carrier-Grade NAT.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — defines TEST-NET-1, TEST-NET-2, and TEST-NET-3.
- [RFC 3849: IPv6 Address Prefix Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc3849) — defines `2001:db8::/32`.
- [RFC 3704: Ingress Filtering for Multihomed Networks](https://www.rfc-editor.org/rfc/rfc3704) — best practice for filtering invalid source addresses at network borders.
