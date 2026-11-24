---
title: IPv6 Packet
aliases:
  - IPv6 Header
  - Internet Protocol Version 6 Packet
  - RFC 8200
tags:
  - packet-analysis
  - ipv6
  - network-layer
  - rfc-8200
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# IPv6 Packet

> [!info]+ Key idea
>
> IPv6 replaces IPv4 with a larger address space and a simpler fixed base header. Optional information moves into a chain of extension headers, which changes how firewalls and analysers must decode a packet. For an analyst, the key differences are the 128-bit addresses, the absence of a header checksum, the hop limit, and the extension header chain that can be used to hide or evade inspection.

## Standards and design goals

IPv6 is defined in RFC 8200, which obsoleted the earlier RFC 2460. The main motivation was the exhaustion of IPv4 addresses, but the redesign also simplified packet processing and improved support for autoconfiguration and mobility. The address is 128 bits instead of 32 bits, written as eight groups of four hexadecimal digits separated by colons. Leading zeros in a group may be omitted, and one consecutive run of zero groups may be replaced with a double colon.

The base header is a fixed 40 bytes. Fields that were optional in IPv4, such as fragmentation and routing information, are moved into separate extension headers placed between the base header and the transport header. This makes the common case faster to process but creates a chain that a decoder must follow. The EtherType 0x86DD identifies an IPv6 frame at the data-link layer. The relationship to Ethernet and to the transport layer is shown below.

```mermaid
flowchart TD
    TCP["TCP segment or UDP datagram"]
    EXT["Zero or more extension headers such as routing or fragment"]
    IPV6["IPv6 base header with 128-bit addresses and hop limit"]
    ETH["Ethernet frame with EtherType 0x86DD"]
    TCP --> EXT
    EXT --> IPV6
    IPV6 --> ETH
```

## The IPv6 base header field table

The table below follows the layout in RFC 8200. The header is 40 bytes and contains eight fields.

| Field | Size in bits | Purpose and normal value |
|---|---:|---|
| Version | 4 | Set to 6 for IPv6 |
| Traffic class | 8 | Used for differentiated services, equivalent in role to the IPv4 DSCP and ECN fields |
| Flow label | 20 | Intended to identify a flow of packets that require similar handling; commonly zero in basic traffic |
| Payload length | 16 | Length of everything after the base header, including extension headers, in bytes |
| Next header | 8 | Identifies the first extension header or, if none, the transport protocol such as TCP or UDP |
| Hop limit | 8 | Decremented by each router, equivalent to IPv4 TTL; packet discarded at zero |
| Source address | 128 | The IPv6 address of the sender |
| Destination address | 128 | The IPv6 address of the intended recipient |

> [!important]+ No header checksum
>
> IPv6 removes the header checksum entirely. The designers reasoned that link-layer and transport-layer checksums are sufficient and that recomputing a header checksum at every router was wasteful. The practical consequence is that a corrupted IPv6 header is not detected by IP itself; error detection relies on lower and upper layers. An analyst must not expect an `ip.checksum` field in IPv6.

## Extension headers and the next-header chain

Extension headers are placed after the base header and linked by the next header field. Each extension header contains its own next header value, forming a chain that ends at the transport protocol. The common extension headers are the following.

- Hop-by-hop options, next header value 0, used for information that every router on the path must examine.
- Routing header, value 43, used to specify a route; the Mobile IPv6 form has been the subject of security concerns.
- Fragment header, value 44, used when a packet is fragmented. Unlike IPv4, only the source fragments in IPv6.
- Destination options, value 60, used for information examined by the destination.
- Authentication header, value 51, and Encapsulating Security Payload, value 50, used by IPsec.
- No next header, value 59, which terminates the chain.

The order of extension headers is recommended by RFC 8200. An analyst should follow the chain rather than assume that the byte after the base header is TCP. A packet with many extension headers, unusual ordering, or a chain that ends unexpectedly deserves attention, because it may be an attempt to exhaust a firewall's parser or to hide the transport header from inspection.

```bash
# List IPv6 packets and their next header and hop limit values
tshark -r lab.pcap -Y ipv6 -T fields -e frame.number -e ipv6.src -e ipv6.dst -e ipv6.nxt -e ipv6.hlim

# Show packets that contain a fragment extension header
tshark -r lab.pcap -Y "ipv6.nxt == 44 || ipv6.fragments" -T fields -e frame.number -e ipv6.src -e ipv6.dst -e ipv6.nxt
```

The first command prints the base header fields that matter most. `ipv6.nxt` is the next header value and `ipv6.hlim` is the hop limit. The second attempts to locate fragment headers; the exact display filter field names depend on the Wireshark version, so verify them against the display filter reference in your installation. This is a real limitation: dissector field names can change between releases, and an unverified filter should be tested on a known capture before it is trusted.

## Address types and their meaning

IPv6 addresses are grouped by prefix. The globally unicast range uses the prefix 2000::/3. The link-local prefix fe80::/10 is used for communication on a single link and is not routable. The multicast prefix ff00::/8 replaces IPv4 broadcast; there is no broadcast address in IPv6. The address ::1 is the loopback address, and :: is the unspecified address. Unique local addresses use fc00::/7 and are roughly analogous to private IPv4 ranges. The full address architecture is in RFC 4291 and is taught from first principles in `01-Networking-Fundamentals/`.

Link-local addresses are especially important in packet analysis because Neighbor Discovery, the replacement for ARP, operates through them. An analyst who sees fe80:: addresses in a capture is usually looking at local control-plane traffic rather than end-to-end user traffic.

## Normal versus abnormal behaviour

Normal IPv6 traffic has version 6, a plausible payload length that matches the frame, a hop limit that is typically 64 or 255 at origin, and next header values that lead to a recognised transport protocol. Extension headers, when present, follow the recommended order and have sensible lengths. Neighbor Discovery traffic uses link-local addresses and well-defined ICMPv6 types.

Abnormal behaviour includes the following.

- A hop limit of zero or one arriving from a remote source, or a value inconsistent with the claimed source distance.
- A payload length that does not match the actual captured data, indicating truncation or a crafted packet.
- Unknown next header values that lead to a dead end in the chain.
- An unusually long chain of extension headers, which can be used to evade firewalls that only inspect the first few headers.
- Fragment headers with an offset of zero but no complete upper-layer header, a known evasion pattern.
- Source addresses that are link-local or unspecified appearing on traffic that should be globally routable.
- Traffic to or from the IPv4-mapped range without a corresponding dual-stack reason.
- Extension headers appearing in an order that violates the recommendations in RFC 8200.

> [!tip]+ Baseline first
>
> Some networks legitimately use extension headers for Mobile IPv6 or for IPsec. Establish what is normal in your environment before flagging them. A rule that alerts on every routing header will be noisy on a network that uses mobility, and silent on a network that does not.

## How attackers abuse IPv6

Extension header evasion is the most commonly discussed abuse. A firewall that looks only at the first next header value may see a hop-by-hop or destination options header and fail to find the TCP header hidden further down the chain. Attackers can also use a fragment header so that the first fragment contains only part of the transport header, defeating naive filters. Correct behaviour is to parse the entire chain and to reassemble fragments before making a decision.

Reconnaissance and scanning over IPv6 are more difficult than over IPv4 because the address space is enormous, but attackers use multicast Neighbor Discovery, DNS records, and logs to find live hosts. Once found, a host can be targeted with the usual transport-layer attacks. An attacker may also abuse the larger address space to spread activity across many source addresses and evade simple rate-based rules.

Neighbor Discovery has its own attack surface. Because it is the IPv6 equivalent of ARP, it can be abused for spoofing and man-in-the-middle attacks through forged neighbor advertisements and router advertisements. A rogue router advertisement can change the default gateway for an entire segment. Defences include SEcure Neighbor Discovery, which uses IPsec, and switch features such as DHCPv6 guard and RA guard on controlled ports. See [[ICMP-Packet]] and [[ARP-Packet]] for the comparable concepts.

Tunnelling and transition mechanisms such as 6to4, Teredo, and IPv4-mapped addresses can be used to carry IPv6 traffic across an IPv4 network, bypassing controls that only inspect IPv4. This is a legitimate transition technique but also a channel that must be monitored. Firewalls should explicitly allow or deny these mechanisms rather than leaving them implicit.

> [!warning]+ Authorized lab only
>
> Generate IPv6 test traffic and crafted extension headers only in an isolated lab with owned hosts, such as a 2001:db8:: documentation range or a private lab prefix. The prefix 2001:db8::/32 is reserved for documentation and is safe for examples. Never send crafted traffic to real networks, never announce rogue router advertisements outside the lab, and always verify that defensive controls block the test traffic. Clean up any tunnel interfaces and filter rules afterwards.

## Detection and remediation

Remediation begins with configuration. Disable IPv6 only if it is genuinely unused and the organisation understands the consequences; disabling it blindly can break applications and is discouraged. Prefer explicit firewall rules that cover both address families. Enable RA guard and DHCPv6 guard on access ports, use SEcure Neighbor Discovery where supported, and configure intrusion detection systems to parse the full extension header chain.

Capture-side detection checks the fields that should be stable. The following Scapy script lists packets with extension headers so an analyst can inspect unusual chains.

```python
from scapy.all import PcapReader, IPv6

with PcapReader("lab.pcap") as reader:
    for pkt in reader:
        if IPv6 in pkt:
            layers = [layer.__name__ for layer in pkt.layers()]
            extras = [name for name in layers if "Ext" in name or name in ("IPv6ExtHdrRouting", "IPv6ExtHdrFragment")]
            if extras:
                print(pkt[IPv6].src, pkt[IPv6].dst, extras)
```

`PcapReader` streams the capture. `pkt.layers()` returns the decoded protocol layers of each packet, and the filter selects extension-header layer names. Scapy names these layers with an `IPv6ExtHdr` prefix, so the check looks for names containing `Ext`. Running this on a baseline capture first teaches what normal looks like; running it on an incident capture highlights unusual chains. The exact layer names depend on the Scapy version, so verify them with a test packet before relying on the filter.

The equivalent dpkt approach parses the next-header value directly:

```python
import dpkt

with open("lab.pcap", "rb") as fh:
    for ts, buf in dpkt.pcap.Reader(fh):
        eth = dpkt.ethernet.Ethernet(buf)
        if isinstance(eth.data, dpkt.ip6.IP6):
            ip6 = eth.data
            if ip6.nxt not in (6, 17, 58):
                print(ip6.src.hex(), ip6.dst.hex(), ip6.nxt)
```

`dpkt.ip6.IP6` is the IPv6 parser and `nxt` is the next header value. Values 6, 17, and 58 correspond to TCP, UDP, and ICMPv6; anything else is an extension header or an unusual protocol. This is a deliberately simple check and does not follow the whole chain; a production parser would iterate through each extension header, which is left as an advanced exercise in [[Packet-Analysis-Automation]].

## Practical lab workflow

1. Bring up two lab hosts with IPv6 enabled and confirm addresses with `ip -6 addr show`.
2. Capture traffic with `ping -6` to a lab destination and inspect the base header fields in Wireshark.
3. Compare the capture with an IPv4 capture from [[IPv4-Packet]] and note which fields disappeared and which changed name.
4. Observe Neighbor Discovery messages and identify the ICMPv6 types involved, linking to [[ICMP-Packet]].
5. Generate a packet with a fragment extension header in the lab and confirm that your filter script detects it.
6. Enable RA guard on the lab switch and verify that a test router advertisement is blocked.
7. Remove test addresses, tunnels, and filter rules during cleanup.

## Advanced considerations

IPv6 fragmentation is done only by the source, not by routers, which simplifies the network but places more responsibility on endpoints. The fragment header carries an identification value, and reassembly is performed at the destination. Overlapping fragments are still possible and must be handled carefully by security devices.

IPsec is mandatory in the original IPv6 design, although in practice its use varies. The Authentication Header and Encapsulating Security Payload appear as extension headers and change what an analyser can see. A capture taken after encryption will show only the encrypted payload and the outer headers, which limits analysis to metadata such as addresses, timing, and packet sizes. This is an important limitation to state in reports.

Flow labels were designed to help routers identify flows without deep packet inspection, but they are rarely used in ordinary traffic. Traffic class values can be used for quality of service and may be remarked at network boundaries. Both fields are worth including in a baseline so that changes become visible.

## Common mistakes and misconceptions

The most common mistake is assuming that IPv6 is simply IPv4 with longer addresses. The header fields are different, there is no header checksum, and optional information has moved into extension headers. An analyst who looks for a checksum field will not find one, and one who assumes the byte after the base header is TCP will misdecode any packet that carries an extension header.

A second mistake is treating link-local addresses as unusable or suspicious. Addresses in fe80::/10 are required for neighbour discovery and are expected on every interface that participates in a local network. A capture containing them is normal. What matters is whether they appear in the right context, such as local control traffic rather than end-to-end user traffic.

A third mistake is assuming that every IPv6 host derives its address from its MAC address. Privacy extensions generate random interface identifiers, and modern operating systems use them by default. An address cannot be assumed to reveal hardware identity, which changes how the MAC-address material in [[MAC-Addresses]] applies to IPv6.

A fourth mistake is blocking all ICMPv6 to prevent reconnaissance. ICMPv6 carries neighbour discovery, path MTU signalling, and router advertisements. Blocking it wholesale breaks basic connectivity. A firewall policy must permit the types required for operation while controlling the rest, as explained in [[ICMP-Packet]].

Finally, an analyst should not assume that an extension header is malicious. IPsec and mobility use them legitimately, and their presence is a reason to inspect the chain, not to alert immediately. Baselines from [[Network-Traffic-Baselines]] tell you what is expected on a given network, so compare before concluding.

## Where to go next

Read [[IPv4-Packet]] for the comparison, [[ICMP-Packet]] for Neighbor Discovery and error messages, [[TCP-Packet]] for the transport protocols carried inside IPv6, and [[Packet-Capture-Linux]] for capture considerations. The address architecture is taught in `01-Networking-Fundamentals/` and defensive design in `03-Network-Security/`.

## References

- [RFC 8200: Internet Protocol, Version 6 (IPv6) Specification](https://www.rfc-editor.org/rfc/rfc8200) — IETF, 2017. Accessed 2026-11-25.
- [RFC 4291: IP Version 6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291) — IETF, 2006. Accessed 2026-11-25.
- [RFC 4443: Internet Control Message Protocol (ICMPv6)](https://www.rfc-editor.org/rfc/rfc4443) — IETF, 2006. Accessed 2026-11-25.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — IETF, 2007. Accessed 2026-11-25.
- [Wireshark: IPv6 Dissector](https://www.wireshark.org/docs/dfref/i/ipv6.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
- [dpkt documentation](https://dpkt.readthedocs.io/en/latest/) — dpkt contributors, current. Accessed 2026-11-25.
