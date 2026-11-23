---
title: Types of Networks
aliases:
  - Network Classification
  - PAN LAN MAN WAN
tags:
  - networking
  - fundamentals
  - classification
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Types of Networks

> [!info]+ Key idea
>
> Networks are commonly classified by geographic range, ownership, and the technology used. The familiar ladder is PAN, LAN, WLAN, MAN, and WAN, with CAN, SAN, and VPN as related terms you will also meet.

[[What-Is-a-Computer-Network]] defined a network in general. This note sorts networks into practical categories. The range labels are useful mental shorthand, but they are not rigid standards — the same technology can appear at more than one scale.

## Why classification helps

Classifying a network tells you what to expect about its size, who controls it, which technologies are likely in use, and what security model applies. A network in your pocket has very different trust assumptions from one that spans a continent. When you read a security report that says "an attacker moved laterally from the LAN into the WAN," the categories tell you the attacker crossed a boundary between a local, trusted group of devices and a wider, less trusted network.

## The main types

### PAN — Personal Area Network

A personal area network connects devices around one person, typically within a few meters. It is usually centered on a phone or laptop and uses short-range wireless technologies such as Bluetooth, or wired connections such as USB. A phone connected to wireless earbuds and a smartwatch forms a PAN. Ownership is personal, range is tiny, and security depends on pairing and device trust.

### LAN — Local Area Network

A local area network connects devices in a limited area such as a home, a single office, or one building. Ethernet switches and Wi-Fi access points are the typical technologies. A LAN is usually owned and managed by one person or organization, which makes it a natural trust boundary. Devices in a LAN often share resources such as printers and file servers. High bandwidth and low latency are normal because distances are short and the owner controls the equipment.

### WLAN — Wireless Local Area Network

A wireless local area network is a LAN that uses radio waves instead of cables for at least part of the connection. The access point bridges wireless clients onto the wired LAN. Wi-Fi (based on the IEEE 802.11 standards) is the dominant technology. A WLAN overlaps a LAN in range and purpose, but it introduces concerns that a wired LAN does not: signals extend beyond walls, channels must be chosen, and encryption such as WPA2 or WPA3 is essential. You will study this in [[Access-Point]].

### MAN — Metropolitan Area Network

A metropolitan area network covers a city or a large campus, linking several LANs across tens of kilometers. It may be owned by a city government, a university, or a service provider. Technologies include fiber-optic links and metropolitan Ethernet. A MAN is larger than a single building LAN but smaller than a national or global network.

### WAN — Wide Area Network

A wide area network spans a large geographic area — countries, continents, or the entire globe — and connects many LANs and MANs. The internet is the largest WAN. Organizations build private WANs using leased lines, MPLS (Multiprotocol Label Switching, a provider technology that labels traffic for efficient forwarding), or site-to-site VPNs over the public internet. WAN links are typically slower and higher-latency than LAN links, and they cross networks owned by other parties, so encryption and careful routing are important. Routers are the key devices here (see [[Router]]).

## Related terms worth knowing

CAN — Campus Area Network. A network that spans a group of buildings in a contained area such as a university or corporate campus. It is essentially a larger LAN or a small MAN and is a common example in hierarchical design ([[Network-Architectures]]).

SAN — Storage Area Network. A dedicated high-speed network that connects servers to storage devices such as disk arrays. It is defined by its purpose (storage traffic) rather than by geographic range.

VPN — Virtual Private Network. A technology that creates an encrypted logical connection over a public network, usually the internet, so traffic behaves as if it travelled on a private link. A VPN is defined by how it transports traffic, not by its size. It can connect one remote worker to an office LAN (remote-access VPN) or join two offices (site-to-site VPN). VPNs are covered as a service in Module 05.

> [!note]+ Classification is not always clean
>
> These labels describe tendencies, not strict boundaries. A Wi-Fi network at a coffee shop could be called a WLAN, a LAN, or part of a MAN depending on your viewpoint. What matters is understanding the underlying properties — range, ownership, technology, and trust — so you can reason about any network you encounter.

## Comparison table

| Type | Typical range | Typical owner | Common technology | Example |
|---|---|---|---|---|
| PAN | A few meters | One person | Bluetooth, USB | Phone, earbuds, smartwatch |
| LAN | One room, home, or building | An individual or organization | Ethernet, Wi-Fi | Office network with switches |
| WLAN | One home or building (radio reach) | An individual or organization | Wi-Fi (IEEE 802.11) | Home or cafe Wi-Fi |
| CAN | Group of buildings | A university or company | Fiber, Ethernet | University campus network |
| MAN | A city | City, university, or provider | Fiber, metropolitan Ethernet | City-wide public network |
| WAN | Countries or globe | Providers and large organizations | Leased lines, MPLS, VPN, internet | A company's global network |
| CAN/SAN context | A campus or a data center | Organization | Ethernet, Fibre Channel | Storage network for servers |
| VPN context | Any range | Organization or individual | Encryption over the internet | Remote worker connecting to office |

## Security implications of the categories

Security follows the boundaries between categories. A LAN is often treated as more trusted than a WAN, which is why firewalls sit at the edge where a LAN meets a WAN. But that trust assumption can be dangerous: an attacker who joins the WLAN has reached the LAN, and a compromised device inside a LAN can often move sideways to other hosts. Modern practice reduces reliance on a single trusted perimeter by segmenting networks into smaller zones, a topic developed in [[Network-Architectures]].

Wide area links deserve special attention because the traffic passes through infrastructure you do not control. Encryption such as TLS (Transport Layer Security) or a VPN protects data in transit across a WAN. Personal area networks bring their own risks through pairing and device authentication weaknesses.

## Where this leads

You now know how networks are sized and labelled. [[Network-Topologies]] examines the shapes in which devices are arranged, and [[Network-Devices]] introduces the hardware that makes each of these network types work.

## References

- [IEEE 802.11-2020: IEEE Standard for Information Technology — Telecommunications and Computer Interworking — Wireless LAN Medium Access Control and Physical Layer Specifications](https://standards.ieee.org/standard/802_11-2020.html)
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4301: Security Architecture for the Internet Protocol (IPsec)](https://www.rfc-editor.org/rfc/rfc4301)
