---
title: ARP Packet
aliases:
  - Address Resolution Protocol Packet
  - ARP Structure
  - Gratuitous ARP
tags:
  - packet-analysis
  - arp
  - data-link
  - rfc-826
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ARP Packet

> [!info]+ Key idea
>
> ARP is the protocol that converts an IPv4 address into a MAC address on a local network. Its packet is small and simple, and it contains no authentication at all, which is why a forged ARP reply can silently redirect traffic through an attacker. Reading ARP packets carefully is one of the fastest ways to find the cause of a local network fault or an active man-in-the-middle attack.

## What ARP does and why it exists

An application that wants to send data to another host on the same local network knows the destination IPv4 address but not the destination MAC address. Ethernet hardware, however, needs the MAC address to build a frame. ARP, defined in RFC 826, solves this by asking the local network which MAC address owns a given IPv4 address. The answer is cached for a period so the question does not need to be asked for every packet.

The process is deliberately simple. A host broadcasts an ARP request containing the IP address it wants to reach. Every host on the local network receives the request, but only the host that owns that IP address replies with its MAC address. The requester stores the answer in its ARP cache. Later packets to that IP address are framed with the cached MAC address.

> [!note]+ ARP is local only
>
> ARP resolves addresses within one broadcast domain. When the destination is on a different network, the sender resolves the MAC address of its default gateway instead, and the gateway forwards the packet. ARP never crosses a router. This is why ARP traffic is a window into the local segment only. Background on the address resolution process is in `01-Networking-Fundamentals/`.

## Where the ARP packet sits

ARP has its own EtherType of 0x0806 and is carried directly inside an Ethernet frame, without an IP header. The request is sent to the broadcast MAC address and the reply is sent to the requester's unicast MAC address. The diagram below shows this relationship.

```mermaid
flowchart TD
    IP["Host knows destination IPv4 address"]
    REQ["Broadcast ARP request asking who owns that address"]
    OWNER["Owner recognizes its address and prepares a reply"]
    REPLY["Unicast ARP reply carrying the owner MAC address"]
    CACHE["Requester stores IP to MAC mapping in its ARP cache"]
    IP --> REQ
    REQ --> OWNER
    OWNER --> REPLY
    REPLY --> CACHE
```

## The ARP packet field table

The table below follows the packet layout defined in RFC 826. All multi-byte fields are transmitted in network byte order, which means the most significant byte first.

| Field | Size in bytes | Purpose and normal value |
|---|---:|---|
| Hardware type | 2 | Identifies the link-layer protocol; 1 means Ethernet |
| Protocol type | 2 | Identifies the higher-layer protocol being resolved; 0x0800 means IPv4 |
| Hardware address length | 1 | Length in bytes of a hardware address; 6 for Ethernet |
| Protocol address length | 1 | Length in bytes of a protocol address; 4 for IPv4 |
| Operation | 2 | 1 for a request, 2 for a reply |
| Sender hardware address | 6 | The MAC address of the sender |
| Sender protocol address | 4 | The IPv4 address of the sender |
| Target hardware address | 6 | The MAC address of the target; all zeros in a request |
| Target protocol address | 4 | The IPv4 address being resolved |

An ARP request has the operation field set to 1, the sender's real addresses filled in, the target hardware address set to zeros because it is unknown, and the target protocol address set to the address being sought. An ARP reply swaps perspective: operation 2, the responder's addresses in the sender fields, and the original requester's addresses in the target fields. This is why a reply tells the requester both the IP-to-MAC mapping and confirms that the requester's own address was correct.

> [!important]+ No authentication
>
> RFC 826 defines no authentication, no signature, and no validation that a reply corresponds to a request. Any host can send an unsolicited reply claiming any IP-to-MAC mapping, and receiving hosts generally believe it. This design decision, made when networks were small and trusted, is the root cause of ARP spoofing.

## Gratuitous ARP and other legitimate variants

Not every unusual ARP packet is malicious. A gratuitous ARP is a request or reply in which a host announces its own IP-to-MAC mapping, typically using its own IP address as both sender and target protocol address. It is sent to the broadcast address. Legitimate uses include the following.

- Duplicate address detection: a host checks whether another device already uses the address it wants.
- Announcement after an interface comes up, so neighbours update their caches quickly.
- Failover in high-availability clusters, where a virtual IP address moves from one host to another and the new owner announces the mapping.
- Cache refresh after a MAC address changes.

An analyst must therefore decide whether an unsolicited ARP packet is expected in the environment. In a cluster with a floating IP, gratuitous ARP is routine. On an ordinary access VLAN, frequent gratuitous ARP from an unexpected host is suspicious.

## Normal versus abnormal behaviour

Normal ARP traffic is a small fraction of total frames. A typical pattern is an occasional broadcast request followed immediately by a unicast reply, with long gaps in between because results are cached. The hardware and protocol length fields match the underlying network, and the addresses in the sender fields are consistent with the Ethernet source address in the outer frame.

Abnormal behaviour includes the following patterns.

- ARP replies arriving when no matching request was sent, especially repeatedly. This is the core indicator of ARP poisoning.
- The same IPv4 address claimed by two different MAC addresses within a short period.
- One MAC address claiming many IPv4 addresses, or many MAC addresses claiming one IPv4 address.
- A sender hardware address in the ARP payload that differs from the source MAC address in the Ethernet header. This mismatch is a strong sign of forgery, because a legitimate host uses the same value in both places.
- ARP traffic making up a large share of frames on the segment, which may indicate a scanning tool or a poisoning loop.
- Requests for addresses outside the local subnet, which suggest a misconfigured host or a proxy ARP setup that should be reviewed.

> [!tip]+ A quick consistency check
>
> Compare `eth.src` with `arp.src.hw_mac` for every ARP packet. A mismatch is one of the cheapest and most reliable detection rules for forged ARP. It works because attacker tools often rewrite the ARP payload but forget to align the outer Ethernet header, or the reverse.

## How attackers abuse ARP

ARP spoofing, also called ARP poisoning, is the primary abuse. An attacker sends forged ARP replies to make other hosts associate a victim's IP address with the attacker's MAC address, and may also poison the default gateway's cache in the opposite direction. Traffic from the victim to the gateway then flows through the attacker, who can read or modify it before forwarding it onward. This creates a man-in-the-middle position without touching the victim's machine. Tools that automate this exist, but the concept and detection are what matter here.

Once in the middle, an attacker can capture credentials sent in clear text, inject content into web pages, or redirect DNS lookups. Encrypted traffic is harder to read, but the attacker can still disrupt it or attempt downgrade attacks. ARP spoofing is also a common first step toward credential theft in a lab exercise, which is why detection must be taught alongside it.

A related abuse is ARP flooding, where a large number of forged replies fill the ARP caches of local hosts and switches with false mappings. The goal may be denial of service or to exhaust the binding table used by dynamic ARP inspection. Denial of service can also be achieved by mapping a critical IP address to a nonexistent MAC address, causing traffic to disappear.

> [!warning]+ Authorized lab only
>
> Demonstrate ARP spoofing only on an isolated lab network using owned virtual machines, for example on 192.168.56.0/24. Never redirect traffic of real users, never capture real credentials, and never run these tools on a production segment. Always restore correct ARP cache entries and remove any forwarding rules during cleanup. The defensive controls below must be implemented and verified in the same lab.

## Detection and remediation

Effective defence combines switch features, host settings, and capture analysis.

Dynamic ARP inspection, abbreviated DAI, is a switch feature that validates ARP packets against a trusted binding table built by DHCP snooping. On an untrusted port, an ARP reply whose IP-to-MAC pair does not match the binding is dropped and logged. This is the strongest common control and is described together with DHCP snooping in [[DHCP-Packet]].

Other measures include the following.

- Static ARP entries for critical devices such as gateways, where manageable. These cannot be overwritten by forged replies, but they do not scale.
- DHCP snooping to prevent a rogue DHCP server from supplying false gateway information.
- Switch port security to limit MAC address changes, discussed in [[MAC-Addresses]].
- Encryption with TLS so that even a successful man-in-the-middle cannot read application data. Certificate validation is essential, because an attacker with a position in the path may attempt to present a false certificate.
- Monitoring for the mismatch between Ethernet source and ARP sender hardware address, and for high rates of unsolicited replies.

The following tshark commands illustrate capture-side checks on a prepared lab capture.

```bash
# List all ARP packets with key fields
tshark -r lab.pcap -Y arp -T fields -e frame.number -e arp.opcode -e arp.src.proto_ipv4 -e arp.src.hw_mac -e arp.dst.proto_ipv4

# Find ARP where the payload sender MAC does not match the Ethernet source MAC
tshark -r lab.pcap -Y "arp && arp.src.hw_mac != eth.src" -T fields -e frame.number -e eth.src -e arp.src.hw_mac

# Count ARP packets by sender protocol address
tshark -r lab.pcap -q -z endpoints,ip
```

The first command prints the operation code and the addresses in each ARP packet, which is enough to spot a host claiming many addresses. The second applies a display filter that compares two fields in the same packet; this is the mismatch check described above. The third prints an IP endpoint table, which for a pure ARP capture will reflect the protocol addresses used. Display filter field names are documented by Wireshark, and filter syntax is explained in [[Packet-Filtering-Fundamentals]].

```python
from scapy.all import PcapReader, ARP, Ether
from collections import defaultdict

claims = defaultdict(set)
with PcapReader("lab.pcap") as reader:
    for pkt in reader:
        if ARP in pkt and pkt[ARP].op == 2:
            claims[pkt[ARP].psrc].add(pkt[ARP].hwsrc)

for ip, macs in claims.items():
    if len(macs) > 1:
        print(f"IP {ip} claimed by {len(macs)} MAC addresses: {sorted(macs)}")
```

This Scapy script iterates over ARP replies, whose operation code is 2, and groups the sender hardware addresses by sender protocol address. An IP address claimed by more than one MAC address is a strong indicator of poisoning. `PcapReader` streams the file so memory use stays low. A production detection system would add a time window and exclude known cluster addresses; those refinements are part of [[Anomaly-Detection-Packets]] and [[Packet-Analysis-Automation]].

## Practical lab workflow

1. On two lab virtual machines, view the ARP cache before and after a normal communication. On Linux, `ip neigh show` displays the neighbour cache, and `arp -a` is available on many systems.
2. Capture with tcpdump using the filter `arp`, which is a capture filter, and generate a ping between the hosts.
3. Inspect the request and reply fields in the capture and confirm the operation codes and addresses.
4. In the lab only, generate a forged reply with a tool such as Scapy, observe the change in the victim's cache, and capture the forged packet.
5. Run the mismatch and multiple-claim checks above and confirm they identify the forged packet.
6. Enable dynamic ARP inspection and DHCP snooping on the lab switch, then repeat and confirm the forged reply is blocked.
7. Clear caches and remove configuration during cleanup.

Record each observation with packet numbers from the capture. Reports should state that the attack was performed only in the lab and that detection and remediation were verified.

## Advanced considerations

Proxy ARP is a legitimate technique in which a router answers ARP requests for addresses on another segment. It can be used to join broadcast domains transparently, but it also creates an opportunity for abuse and can confuse an analyst who assumes every ARP reply comes from the address owner. Identifying proxy ARP requires knowledge of the network topology, not just the packet.

ARP behaviour differs slightly across operating systems. Cache timeout values, gratuitous ARP handling, and duplicate address detection vary. Some systems ignore unsolicited replies, while others accept them readily, so the success of a spoofing attempt depends on the victim. This variability is another reason to rely on network-side controls rather than host behaviour alone.

In IPv6, ARP is replaced by the Neighbor Discovery Protocol, which uses ICMPv6 and adds optional security through SEcure Neighbor Discovery. The packet-level differences are covered in [[IPv6-Packet]] and [[ICMP-Packet]]. A modern network may carry both protocols, so analysts must be comfortable with both.

## Worked example: an ARP request and reply

Consider a lab host with IPv4 address 192.168.56.10 and MAC address 00:0c:29:aa:bb:cc that wants to reach its gateway at 192.168.56.1. The values below are illustrative and use a private lab range.

The request has operation 1. Its sender hardware address is the host's own MAC, and its sender protocol address is 192.168.56.10. The target hardware address is all zeros because the host does not yet know it, and the target protocol address is 192.168.56.1. The outer Ethernet header uses the broadcast destination, so every station on the segment receives the frame. The hardware type is 1, the protocol type is 0x0800, and the two length fields are 6 and 4, matching Ethernet and IPv4.

The reply has operation 2. The gateway fills the sender hardware field with its own MAC and the sender protocol field with 192.168.56.1. It copies the requester's values into the target fields. The outer Ethernet header now uses the requester's unicast MAC as its destination. The requester stores the mapping in its neighbour cache and can build the next frame for the gateway.

An analyst can verify four things from this pair. The transaction is internally consistent: the target protocol address of the request equals the sender protocol address of the reply. The outer Ethernet source matches the sender hardware address in each packet. The reply is unicast, not broadcast. And the operation codes change from 1 to 2. A forged reply typically breaks at least one of these expectations, which is why the consistency check described earlier is so effective.

Gratuitous ARP breaks the pattern deliberately. A host may send an announcement with its own address in both sender and target protocol fields, without any preceding request. This is legitimate when an interface comes up or when a cluster moves a virtual address. The analyst's job is to know whether such announcements are expected in this environment, not to treat every unsolicited reply as an attack.

## Where to go next

Read [[Ethernet-Frames]] for the frame that carries ARP, [[MAC-Addresses]] for the address structure, [[DHCP-Packet]] for the binding table used by dynamic ARP inspection, and [[IPv6-Packet]] for the IPv6 replacement. Defensive network architecture is in `03-Network-Security/`.

## References

- [RFC 826: An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — IETF, 1982. Accessed 2026-11-25.
- [RFC 5227: IPv4 Address Conflict Detection](https://www.rfc-editor.org/rfc/rfc5227) — IETF, 2008. Accessed 2026-11-25.
- [Wireshark: ARP Dissector](https://www.wireshark.org/docs/dfref/a/arp.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
- [Cisco: Dynamic ARP Inspection Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/dynamic_arp_inspection.html) — Cisco Systems, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Adversary-in-the-Middle](https://attack.mitre.org/techniques/T1557/) — MITRE, current. Accessed 2026-11-25.
- [ip-neighbour(8) — Linux manual page](https://man7.org/linux/man-pages/man8/ip-neighbour.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
