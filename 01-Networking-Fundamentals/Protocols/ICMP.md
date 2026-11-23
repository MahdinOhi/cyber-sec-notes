---
title: Internet Control Message Protocol (ICMP)
aliases:
  - ICMP
  - Internet Control Message Protocol
  - ICMPv4
tags:
  - networking
  - protocols
  - layer-3
  - diagnostics
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Internet Control Message Protocol (ICMP)

> [!info]+ Key idea
>
> ICMP is the network-layer "messenger" protocol. It carries diagnostics and error reports between devices about how IP packets are being handled. It is part of IP itself (IP protocol number 1 for IPv4), sits at Layer 3, and does not use TCP or UDP ports.

## Introduction: why ICMP exists

The Internet Protocol (IP) is deliberately simple and unreliable: it sends packets on a best-effort basis and offers no guarantee of delivery. That simplicity is a strength, but it creates a problem. If a packet cannot be delivered, how does the sender find out why? If a router does not know where to send a packet, how can it tell the source host?

ICMP was created to answer these questions. It is defined in RFC 792 (1981) for IPv4, and later in RFC 4443 for ICMPv6. RFC 792 states that ICMP is "an integral part of IP" and must be implemented by every IP module. Its purpose is not to make IP reliable, but to provide feedback about problems in the communication environment.

Typical situations where ICMP is used include:

- A packet cannot reach its destination (for example, no route exists or a port is closed).
- A router does not have enough buffer space to forward a packet.
- A packet's time-to-live (TTL) expires, meaning it has been through too many routers.
- A router wants to tell a host that a shorter path exists (a redirect).
- A host wants to test whether another host is reachable (the echo request/reply used by `ping`).

Crucially, ICMP messages do not fix the problem. They only report it. Higher-layer protocols such as TCP must implement their own reliability if reliable delivery is required.

> [!important]+ ICMP does not use ports
>
> ICMP messages are carried directly inside IP packets. In the IPv4 header, the Protocol field is set to `1` to indicate ICMP. There is no TCP or UDP header, and therefore no source or destination port. Ports belong only to the transport layer. In Wireshark, an ICMP packet shows an IP header followed directly by an ICMP section.

## ICMP message structure

Every ICMP message begins with the same four fields. RFC 792 describes them as the Type, Code, Checksum, and then a variable "rest of header" area, followed by data.

```text
ICMP message (carried inside an IP packet with Protocol = 1)
+--------+--------+-------------------+
| Type   | Code   | Checksum (16 bit) |   <- first 4 bytes, always present
+--------+--------+-------------------+
| Rest of header (meaning depends on Type/Code)  |
+------------------------------------------------+
| Data (for errors: IP header + first 64 bits of |
|       the original packet that caused it)      |
+------------------------------------------------+
```

- Type (8 bits): the broad category or purpose of the message, such as `8` for an echo request or `3` for destination unreachable.
- Code (8 bits): a more specific reason within that type. For example, within Type `3`, Code `3` means "port unreachable" while Code `4` means "fragmentation needed and DF set."
- Checksum (16 bits): an error-detection value computed over the ICMP message. The receiver recalculates it to check that the message was not corrupted in transit.
- Rest of header: its contents depend on the Type. Echo messages use it for an Identifier and a Sequence Number; error messages may leave it unused (zero).
- Data: for error messages, the original IP header plus the first 64 bits (8 bytes) of the packet that triggered the error. Including the original packet lets the sender match the error to the right application. For echo messages, the data is whatever payload the sender chose to include, and it must be returned unchanged in the reply.

The Type plus Code pair is what you read when diagnosing an ICMP message, so it is worth knowing the common ones by heart.

## Common Type and Code pairs

| Type | Code | Meaning | Typical source |
|---|---|---|---|
| 0 | 0 | Echo reply | Host answering a ping |
| 3 | 0 | Destination network unreachable | Router |
| 3 | 1 | Destination host unreachable | Router |
| 3 | 3 | Destination port unreachable | Destination host (no service listening on that port) |
| 3 | 4 | Fragmentation needed and DF set | Router doing Path MTU Discovery |
| 5 | 0-3 | Redirect (for network, host, type of service variants) | Router |
| 8 | 0 | Echo request | Host starting a ping |
| 11 | 0 | Time exceeded in transit (TTL reached zero) | Router |
| 11 | 1 | Time exceeded during fragment reassembly | Destination host |
| 12 | 0 | Parameter problem (bad field in the IP header) | Router or host |

> [!note]+ ICMPv4 versus ICMPv6
>
> The types above are for ICMPv4 (RFC 792). ICMPv6 (RFC 4443) reuses some of them but defines new numeric values and many new message types. For example, ICMPv6 echo request is Type `128` and echo reply is Type `129`. IPv6 also relies on ICMPv6 for Neighbor Discovery, which is covered in [[IPv6-Neighbor-Discovery]]. Some old ICMPv4 messages, such as Source Quench (Type `4`), have been formally deprecated because they caused problems and were not effective.

## How ping uses ICMP

The `ping` tool is the most familiar use of ICMP. It sends an echo request (Type `8`, Code `0`) to a target and waits for an echo reply (Type `0`, Code `0`). The ICMP Identifier and Sequence Number fields let the sender match each reply to the request that caused it, and the time between them gives a round-trip time (RTT).

```bash
# Send four echo requests to a target (Linux/macOS/Windows all support -c or -n variants)
ping -c 4 192.168.1.1        # Linux/macOS: -c sets the count
ping -n 4 192.168.1.1        # Windows: -n sets the count
```

The `-c` / `-n` flag limits how many echo requests are sent. Expected output lists each reply with its sequence number, time in milliseconds, and the TTL of the reply. A final summary shows packets transmitted, received, and the percentage lost. A `ping` that succeeds proves that the target is reachable and responding, but a `ping` that fails does not prove it is down, because many systems and firewalls deliberately block ICMP echo requests.

```mermaid
sequenceDiagram
    participant H as Host
    participant R as Router / network
    participant T as Target
    Note over H: Host 192.168.1.10 pings target 192.168.1.1
    H->>T: ICMP echo request (Type 8, Code 0)<br/>Identifier=1234, Seq=1, data="hello"
    Note over R: Forwards the IP packet (Protocol = 1)
    T->>H: ICMP echo reply (Type 0, Code 0)<br/>Same Identifier, Seq, and data returned
    Note over H: Measures round-trip time from the reply
```

The diagram shows that the target simply reverses the source and destination IP addresses from the request, changes the Type from `8` to `0`, recomputes the checksum, and returns the identical Identifier, Sequence Number, and data.

## How traceroute uses ICMP

The `traceroute` tool (called `tracert` on Windows) maps the path a packet takes to a destination by exploiting the TTL field of the IP header. It sends packets with TTL set to 1, then 2, then 3, and so on.

1. The first router to receive a packet with TTL `1` decrements the TTL to `0`, discards the packet, and sends back an ICMP time exceeded message (Type `11`, Code `0`). This reveals the router's address.
2. The next packet has TTL `2`, so it reaches the second router before expiring, revealing that router.
3. This continues until a packet reaches the destination. The destination replies with an ICMP destination unreachable (port unreachable) message, or an echo reply, telling traceroute it has arrived.

Many implementations use UDP packets with deliberately high, unused port numbers, so the final destination replies with "port unreachable" (Type `3`, Code `3`). This is a legitimate use of what sounds like an error message.

## Path MTU Discovery and "fragmentation needed"

IP packets can be split into smaller pieces (fragments) if they are too large for a link. Each network has a maximum transmission unit (MTU), the largest packet size it can carry. Routers normally fragment oversized packets, but the "Don't Fragment" (DF) flag in the IP header can forbid this.

Path MTU Discovery (PMTUD) is a technique where a host sends packets with the DF flag set and gradually lowers the packet size until they fit along the whole path. When a router receives a packet larger than the next link's MTU and the DF flag is set, it must drop the packet and returns an ICMP destination unreachable message with Code `4`: "fragmentation needed and DF set." Modern versions of this message (defined in RFC 1191 and RFC 4884) also include the MTU of the constraining link. The sender then reduces its packet size accordingly.

> [!warning]+ Blocking ICMP can break PMTUD
>
> If a firewall blocks all ICMP, these "fragmentation needed" messages never arrive. The sender keeps retransmitting oversized packets that can never get through, a condition known as an MTU black hole. This is a classic reason why blanket ICMP blocking causes mysterious connectivity problems, especially with VPNs and tunnels that add encapsulation overhead.

## Rate limiting

If a router generated an ICMP error for every problematic packet, an attacker could trigger a storm of replies that consumes bandwidth and CPU. For this reason, operating systems and routers rate-limit ICMP error generation. RFC 1122 and RFC 4443 recommend limits; many systems implement token-bucket schemes that send only a small number of errors per second.

This has a practical side effect: in a large ping sweep or traceroute, some expected ICMP replies may be missing simply because the device throttled them, not because a packet was lost. It also explains why diagnostic tools sometimes need to wait between probes.

## Security considerations

- ICMP tunneling: because ICMP echo request/reply packets carry arbitrary data and often pass through firewalls, attackers can hide a covert communication channel inside them. Tools exist that encapsulate TCP-like traffic in the data field of echo requests, allowing data exfiltration or remote access that looks like ordinary pings. Defenses include inspecting ICMP payload sizes and contents and restricting outbound ICMP.
- Ping sweeps: an attacker sends echo requests to many addresses to discover which hosts are alive. This is a common first step in network reconnaissance. It is low volume and often overlooked, which is why monitoring for sequences of ICMP requests from a single source matters.
- Smurf attack (historical): an attacker sent a spoofed echo request to a network's broadcast address with the source address forged to be the victim. Every host on that network replied to the victim, flooding it. Modern systems default to not responding to ICMP requests sent to broadcast addresses, and ingress filtering (blocking packets with forged source addresses) has largely eliminated this attack. It remains a useful teaching example of amplification and IP spoofing.
- ICMP flood denial of service: an attacker sends a huge volume of ICMP echo requests to exhaust a target's bandwidth or CPU. This is a volumetric attack rather than a clever exploit; rate limiting and upstream filtering are the usual responses.
- Firewall filtering tradeoffs: blocking all ICMP improves resistance to reconnaissance and tunneling but breaks useful diagnostics and PMTUD (see the warning above). A balanced approach permits essential types such as fragmentation-needed and selected echo traffic while rate-limiting the rest.

> [!warning]+ Authorized use only
>
> Ping sweeps and ICMP flooding should only be performed against systems you own or have explicit written permission to test, such as a lab virtual machine. Capturing and observing ICMP on your own network is always safe.

## Observing ICMP in Wireshark

Use the display filter:

```text
icmp
```

For ICMPv6 the filter is `icmpv6`. To focus on a single message type:

```text
icmp.type == 8    # echo requests only
icmp.type == 0    # echo replies only
icmp.type == 11   # time exceeded messages (traceroute hops)
```

Expected observations:

- A `ping` capture shows alternating echo request and echo reply frames, each with the same Identifier and Sequence Number, and an identical data payload in both directions.
- The IP header's Protocol field reads `1` (ICMP), confirming there is no TCP or UDP layer and no port numbers.
- A `traceroute` capture shows a rising series of "time exceeded" messages from different router addresses.
- An error message contains the original IP header and the first eight bytes of the offending packet, which Wireshark displays as an embedded packet.
- Very large or unusual ICMP payloads, or echo requests to many different addresses in quick succession, may indicate tunneling or reconnaissance.

## Summary

ICMP is the feedback channel of IP. It reports delivery problems, supports the diagnostic tools `ping` and `traceroute`, and enables Path MTU Discovery. Because it has no ports and uses IP protocol number `1`, it is easy to overlook, but its messages are essential to a healthy network. Its flexibility also makes it a target for abuse, so defenders must balance filtering against the diagnostic and PMTUD functions that networks depend on. The IPv6 successor, including Neighbor Discovery, is described in [[IPv6-Neighbor-Discovery]], and the carrier protocol itself is described in [[IP]].

## References

- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — J. Postel, September 1981 (the original ICMPv4 specification).
- [RFC 4443: Internet Control Message Protocol (ICMPv6) for the Internet Protocol Version 6](https://www.rfc-editor.org/rfc/rfc4443) — the ICMPv6 specification.
- [RFC 1191: Path MTU Discovery](https://www.rfc-editor.org/rfc/rfc1191) — defines how "fragmentation needed" messages drive PMTUD.
- [RFC 4884: Extended ICMP to Support Multi-Part Messages](https://www.rfc-editor.org/rfc/rfc4884) — extends ICMP error messages to carry more of the original packet.
- [IANA: ICMP Parameters](https://www.iana.org/assignments/icmp-parameters/icmp-parameters.xhtml) — authoritative registry of ICMP type and code values.
- [Wireshark Wiki: ICMP](https://wiki.wireshark.org/ICMP) — display filters and example captures.
