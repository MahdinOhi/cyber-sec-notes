---
title: ICMP Packet
aliases:
  - Internet Control Message Protocol
  - ICMPv4 and ICMPv6
  - Ping Packet
tags:
  - packet-analysis
  - icmp
  - network-layer
  - rfc-792
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ICMP Packet

> [!info]+ Key idea
>
> ICMP is the network's messaging system for errors and diagnostics. It reports unreachable destinations, expired packets, and echo requests and replies, and in IPv6 it also carries neighbour discovery. Because ICMP can reveal network structure and can be abused for flooding or covert tunnels, an analyst must distinguish its legitimate diagnostic role from its use as an attack channel.

## Standards and purpose

ICMP for IPv4 is defined in RFC 792. ICMP for IPv6, called ICMPv6, is defined in RFC 4443 and is used together with additional ICMPv6 specifications for neighbour discovery. ICMP messages are carried inside IP packets. In IPv4 the protocol field is 1; in IPv6 the next header value is 58. Although ICMP uses the IP transport, it is considered part of the network layer because it provides feedback about IP delivery rather than carrying application data.

The two main roles of ICMP are error reporting and diagnostics. When a router cannot deliver a packet, it sends an ICMP error message back to the source. When a user runs `ping`, the host sends an ICMP echo request and expects an echo reply. Traceroute uses ICMP time-exceeded messages to map the path to a destination. These are legitimate, everyday uses.

> [!note]+ ICMP is not a transport for applications
>
> Unlike TCP or UDP, ICMP has no port numbers. An ICMP message is identified by its type and code fields. Applications generally do not send data over ICMP, which is why ICMP-based tunnels are suspicious: they repurpose a diagnostic protocol to carry user traffic, often to bypass firewalls that allow ping.

## The ICMP message field table

The table below follows RFC 792 for IPv4. ICMPv6 uses the same type, code, and checksum layout but defines different type values and is specified in RFC 4443.

| Field | Size in bytes | Purpose and normal value |
|---|---:|---|
| Type | 1 | Identifies the message category, such as 0 for echo reply, 3 for destination unreachable, 8 for echo request, and 11 for time exceeded |
| Code | 1 | Provides detail within a type, for example code 0 for network unreachable and code 3 for port unreachable under type 3 |
| Checksum | 2 | Checksum over the ICMP message, using the same algorithm as the IP header checksum |
| Rest of header | 4 | Meaning depends on type and code; echo messages use an identifier and sequence number |
| Data | Variable | For echo messages, the data sent by the requester and returned in the reply; for errors, part of the original packet |

> [!important]+ The payload of an error message
>
> An ICMP error message includes the IP header and the first eight bytes of the packet that caused the error. This is why a destination-unreachable message can reveal the original protocol and ports. Analysts can use it to learn which conversation failed, but attackers have used this behaviour for reconnaissance.

## Common ICMP types and codes

The following table lists frequently seen ICMPv4 type and code combinations from RFC 792 and later assignments. The values are stable and appear in every packet analyser.

| Type | Code | Meaning |
|---:|---:|---|
| 0 | 0 | Echo reply, the answer to a ping |
| 3 | 0 | Destination network unreachable |
| 3 | 1 | Destination host unreachable |
| 3 | 3 | Destination port unreachable |
| 3 | 4 | Fragmentation needed and do-not-fragment was set |
| 5 | 0 | Redirect for network |
| 5 | 1 | Redirect for host |
| 8 | 0 | Echo request, a ping |
| 11 | 0 | TTL exceeded in transit |
| 11 | 1 | Fragment reassembly time exceeded |
| 12 | 0 | Bad IP header or parameter problem |

ICMPv6 defines its own set, including type 128 for echo request, 129 for echo reply, 133 for router solicitation, 134 for router advertisement, 135 for neighbour solicitation, 136 for neighbour advertisement, and 137 for redirect. Neighbour discovery is the IPv6 equivalent of ARP, as described in [[ARP-Packet]] and [[IPv6-Packet]].

```mermaid
flowchart TD
    HOST["Host sends a packet with a limited TTL"]
    ROUTER["Router decrements TTL to zero and discards the packet"]
    ERROR["Router sends ICMP time exceeded back to the source"]
    TRACE["Traceroute records the router address and repeats with a higher TTL"]
    HOST --> ROUTER
    ROUTER --> ERROR
    ERROR --> TRACE
    TRACE --> HOST
```

The diagram shows how traceroute turns an error message into a path discovery tool. Each router that drops a probe reveals itself through an ICMP reply.

## Normal versus abnormal behaviour

Normal ICMP traffic is a small portion of total packets. A ping produces one echo request and one echo reply with matching identifier and sequence numbers. Path MTU discovery produces occasional destination-unreachable messages with code 4, which include the MTU of the constraining link. Routers send redirects when a host uses a suboptimal gateway, although many networks suppress them. Neighbor discovery messages in IPv6 are regular and expected on a local link.

Abnormal behaviour includes the following.

- A high rate of echo requests from one source, especially with large payloads, which suggests a ping flood.
- Echo requests sent to the broadcast address, historically used in the Smurf attack.
- Echo replies without any matching request, which may indicate a reflection attack or a crafted packet.
- ICMP error messages that report errors in traffic that was never sent, which suggests spoofing.
- ICMP messages with an invalid checksum, except where capture offload creates an artefact.
- ICMP error messages whose embedded original packet is truncated or inconsistent, which may be used for reconnaissance or evasion.
- Echo requests carrying unusually large or structured payloads, which may be a covert tunnel.
- Redirect messages from a host that is not a legitimate router, which may be an attempt to reroute traffic.

> [!tip]+ Matching requests and replies
>
> A useful check is to pair echo requests with replies by identifier and sequence number. A flood of replies with no corresponding requests indicates that your host is being used as a reflection target. Wireshark can do this with conversation statistics, and a Python script can do it with a dictionary keyed on the pair.

## How attackers abuse ICMP

ICMP flooding and Smurf attacks are the traditional abuses. A ping flood sends echo requests faster than the target can answer, consuming bandwidth and CPU. The Smurf attack sent echo requests to a network broadcast address with the source forged to the victim, causing every host on that network to reply to the victim. Modern routers disable directed broadcast forwarding by default, which largely mitigates Smurf, but the principle lives on in reflection attacks.

ICMP tunnelling is a more subtle abuse. Tools can encapsulate TCP or other traffic inside the data field of echo request and reply packets, creating a covert channel that passes through firewalls which allow ping. Detection looks at the size, entropy, and regularity of ICMP payloads, and at the presence of data that does not resemble ordinary ping patterns. An echo request carrying hundreds of bytes of high-entropy data is suspicious. Remote access tools and data exfiltration campaigns have used this technique.

ICMP can also be used for reconnaissance. Ping sweeps identify live hosts, and the embedded original packet in error messages can reveal internal addresses and ports. Traceroute maps network topology. These activities are modest on their own but often precede an attack.

 redirects and router advertisements can be abused to change a host's routing behaviour. A forged ICMP redirect from an attacker can cause a victim to send traffic through the attacker. In IPv6, forged router advertisements have an even larger effect because they can change the default gateway for a segment; this is why RA guard is recommended, as noted in [[IPv6-Packet]].

> [!warning]+ Authorized lab only
>
> Generate ICMP floods, tunnels, and forged redirects only in an isolated lab with owned hosts and private ranges such as 192.168.56.0/24. Never send traffic to broadcast addresses on a real network, never tunnel traffic through systems you do not own, and never spoof a router. Capture each test, verify your detection rule fires, apply rate limiting or filtering, and clean up all generated traffic and configuration.

## Detection and remediation

Defensive measures include the following.

- Rate limiting ICMP at the network edge reduces the effect of floods without breaking diagnostics entirely.
- Blocking ICMP echo requests at the perimeter is common but not sufficient, because some attacks use error messages or IPv6 neighbour discovery instead, and blocking all ICMP breaks path MTU discovery.
- Disabling directed broadcast forwarding prevents Smurf-style reflection.
- Ingress filtering prevents spoofed sources.
- Deep inspection of ICMP payload size and entropy detects tunnelling, and anomaly detection identifies unusual volumes.
- RA guard and SEcure Neighbor Discovery protect IPv6 local traffic.

The following commands inspect ICMP in a prepared capture.

```bash
# List ICMP echo requests and replies with identifier and sequence
tshark -r lab.pcap -Y "icmp.type == 8 || icmp.type == 0" -T fields -e frame.number -e ip.src -e ip.dst -e icmp.ident -e icmp.seq -e frame.len

# Find ICMP packets with a large frame that may indicate tunnelling
tshark -r lab.pcap -Y "icmp && frame.len > 150" -T fields -e frame.number -e ip.src -e ip.dst -e frame.len

# Show ICMPv6 neighbour discovery messages
tshark -r lab.pcap -Y "icmpv6.type >= 133 && icmpv6.type <= 136" -T fields -e frame.number -e icmpv6.type -e ipv6.src
```

The first command prints echo requests and replies with their identifier and sequence, which allows manual matching. The second looks for large ICMP frames, a simple tunnelling heuristic. Because frame length includes headers, tune the threshold against your own baseline before relying on it. The third selects ICMPv6 neighbour discovery types. Filter field names follow the Wireshark display filter reference; syntax is discussed in [[Packet-Filtering-Fundamentals]].

```python
from scapy.all import PcapReader, IP, ICMP
from collections import Counter

types = Counter()
with PcapReader("lab.pcap") as reader:
    for pkt in reader:
        if IP in pkt and ICMP in pkt:
            types[int(pkt[ICMP].type)] += 1

for icmp_type, count in sorted(types.items()):
    print(f"ICMP type {icmp_type}: {count} messages")
```

This Scapy script counts ICMP messages by type. A baseline from [[Network-Traffic-Baselines]] tells you which types are expected on a given network; a sudden increase in type 8 or type 3 is a useful alert. The script streams the capture and is a small example of the techniques in [[Packet-Analysis-Automation]].

## Practical lab workflow

1. Run `ping` between two lab hosts and capture the exchange, identifying the type, code, identifier, and sequence fields.
2. Run `traceroute` to a lab destination and observe the time-exceeded messages, explaining the embedded original packet.
3. Force a path MTU discovery exchange by sending a large packet with the do-not-fragment flag, and observe the destination-unreachable message with code 4.
4. In the lab only, generate a high-rate ping stream, capture it, and confirm that a rate limit on the lab router reduces it.
5. Construct an ICMP packet with a large data field in the lab and verify that the tunnelling heuristic flags it.
6. Observe ICMPv6 neighbour discovery and compare it with ARP from [[ARP-Packet]].
7. Remove filters and stop generators during cleanup.

## Advanced considerations

ICMP error messages are rate limited by most operating systems to prevent a host from being overwhelmed by a flood of errors. This means an analyser may see fewer errors than the underlying events. It also means attackers can sometimes suppress useful errors by generating noise.

The distinction between ICMP and ICMPv6 matters in firewalls. A rule that allows ICMPv4 echo but blocks all ICMPv6 can break neighbour discovery and cause serious connectivity problems, because ICMPv6 carries essential control functions. Security policy should treat the two protocols separately and should permit the ICMPv6 types required for basic operation.

Path MTU discovery relies on ICMP type 3 code 4 messages. Many administrators block ICMP broadly and inadvertently break it, causing connections to stall when a large packet cannot traverse a link. This is a common real-world troubleshooting case that packet analysis resolves quickly by looking for the missing error messages.

## Worked example: ping, traceroute, and an error message

A lab host at 192.168.56.10 pings another at 192.168.56.20. The first packet is an echo request: type 8, code 0, with an identifier that distinguishes this ping from others and a sequence number starting at one. The data field contains a pattern of bytes chosen by the sender. The reply has type 0 and code 0, copies the same identifier and sequence, and returns the same data. Matching these two fields is how an analyst pairs requests with replies, even when other pings are in flight.

Traceroute uses a different mechanism. The tool sends packets with a TTL that starts at one and increases. The first router reduces the TTL to zero, discards the packet, and sends back a type 11 code 0 time-exceeded message. That message contains the router's address as its source and includes the original packet, which lets the tool match the reply to the probe. The process repeats until the destination is reached. The diagram above illustrates the exchange.

The third useful pattern is the destination-unreachable message. If a packet cannot be delivered because a port is closed, the receiving host sends type 3 code 3. If fragmentation is required but the do-not-fragment flag is set, a router sends type 3 code 4 with the constraining MTU. This second case is the mechanism of path MTU discovery described in [[IPv4-Packet]], and its absence is a common cause of connections that stall when large packets are sent.

An analyst reading these messages should focus on the embedded original packet. It tells you which conversation failed, not just that an error occurred. Wireshark decodes the embedded header, so expanding that section often reveals the protocol and ports of the packet that triggered the error.

## Common mistakes and misconceptions

The first is treating all ICMP as ping. Most ICMP traffic in a healthy network consists of error messages and, in IPv6, neighbour discovery. A rule that blocks all ICMP can break path MTU discovery and IPv6 operation, a point reinforced in [[IPv6-Packet]].

A second mistake is assuming that a large echo payload proves tunnelling. Some legitimate monitoring tools send large pings to test MTU and latency. Look at the payload content, the destination, and the regularity of the traffic before concluding that a covert channel exists.

A third mistake is ignoring the difference between ICMP and ICMPv6. They use different protocol numbers, different type values, and different semantics. A filter written for ICMPv4 will not match ICMPv6, and a firewall rule must account for both.

## Where to go next

Read [[IPv4-Packet]] and [[IPv6-Packet]] for the packets that carry ICMP, [[ARP-Packet]] for the IPv4 equivalent of neighbour discovery, and [[Anomaly-Detection-Packets]] for detection engineering. Protocol background is in `01-Networking-Fundamentals/` and defensive policy in `03-Network-Security/`.

## References

- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-25.
- [RFC 4443: Internet Control Message Protocol (ICMPv6) for the Internet Protocol Version 6](https://www.rfc-editor.org/rfc/rfc4443) — IETF, 2006. Accessed 2026-11-25.
- [RFC 4861: Neighbor Discovery for IP version 6](https://www.rfc-editor.org/rfc/rfc4861) — IETF, 2007. Accessed 2026-11-25.
- [RFC 1191: Path MTU Discovery](https://www.rfc-editor.org/rfc/rfc1191) — IETF, 1990. Accessed 2026-11-25.
- [Wireshark: ICMP Dissector](https://www.wireshark.org/docs/dfref/i/icmp.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Ingress Tool Transfer](https://attack.mitre.org/techniques/T1105/) — MITRE, current. Accessed 2026-11-25.
