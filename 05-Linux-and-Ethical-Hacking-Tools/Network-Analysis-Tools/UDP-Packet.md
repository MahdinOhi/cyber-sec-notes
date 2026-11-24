---
title: UDP Packet
aliases:
  - UDP Header
  - User Datagram Protocol Datagram
  - RFC 768
tags:
  - packet-analysis
  - udp
  - transport-layer
  - rfc-768
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# UDP Packet

> [!info]+ Key idea
>
> UDP is the simple alternative to TCP. It adds only ports, a length, and a checksum, with no handshake, no reliability, and no congestion control. That simplicity makes it fast for DNS, voice, video, and gaming, but it also makes it a favourite tool for attackers who want to flood a target or amplify a small request into a large response.

## Standards and purpose

UDP is defined in RFC 768, published in 1980. It is a connectionless, unreliable transport protocol. A host sends a datagram without establishing a connection, and the receiver has no built-in way to tell the sender that data arrived or was lost. Applications that need reliability must implement it themselves or use TCP.

The design is deliberately minimal. UDP gives an application a way to distinguish multiple conversations on one host through port numbers, and it provides a checksum so corrupted datagrams can be detected. Everything else, including ordering, retransmission, flow control, and congestion control, is left to the application or omitted. For many uses this is exactly right: a real-time voice stream would rather lose a packet than wait for a retransmission, and a DNS query is small enough that a retry is cheaper than a connection setup.

The datagram is the protocol data unit of UDP. It sits inside an IP packet; the IPv4 protocol field or IPv6 next header value is 17 for UDP. The encapsulation chain is shown below.

```mermaid
flowchart TD
    APP["Application data such as a DNS query"]
    UDP["UDP header with source port destination port length and checksum"]
    IP["IPv4 or IPv6 header with addresses"]
    ETH["Ethernet frame"]
    APP --> UDP
    UDP --> IP
    IP --> ETH
```

## The UDP header field table

The table follows RFC 768. The header is exactly eight bytes long and has no options.

| Field | Size in bits | Purpose and normal value |
|---|---:|---|
| Source port | 16 | Identifies the sending application; may be zero when the sender does not expect a reply |
| Destination port | 16 | Identifies the receiving service, for example 53 for DNS |
| Length | 16 | Length of the UDP header plus payload in bytes, minimum 8 |
| Checksum | 16 | Checksum over the UDP header, payload, and a pseudo-header from IP; zero means no checksum was computed |

> [!note]+ The checksum is optional in IPv4
>
> In IPv4 a UDP checksum of zero means the sender did not compute one, which is permitted by the standard. In IPv6 a zero checksum is generally not permitted because IPv6 removed its own header checksum, so UDP is the only remaining integrity check. An analyser will often report checksum validation as unavailable when offload is active, a topic covered in [[Packet-Capture-Linux]].

## How UDP differs from TCP

The contrast with TCP explains when an analyst should expect each protocol and what behaviours are normal.

| Property | UDP | TCP |
|---|---|---|
| Connection setup | None | Three-way handshake |
| Reliability | No acknowledgement or retransmission | Sequence numbers, acknowledgements and retransmission |
| Ordering | No guarantee | In-order delivery to the application |
| Flow and congestion control | None | Receive window and congestion control |
| Header size | 8 bytes | 20 bytes minimum |
| Typical uses | DNS, DHCP, NTP, voice, video, QUIC | Web, email, file transfer, SSH |

The absence of a handshake means an observer cannot tell whether a UDP service is open from a single packet the way a SYN scan can for TCP. ICMP port unreachable messages may reveal a closed port, but many networks filter them. This difference influences how enumeration is performed and how scans appear in captures.

## Normal versus abnormal behaviour

Normal UDP traffic is dominated by a small number of services. DNS queries are short requests to port 53 with short replies. DHCP uses ports 67 and 68 during address assignment, described in [[DHCP-Packet]]. NTP uses port 123. Voice and video streams use a range of high ports negotiated by a signalling protocol. Multicast and broadcast UDP are common for service discovery.

Abnormal behaviour includes the following.

- A length field smaller than 8 or larger than the captured IP payload, which indicates a malformed packet or truncation.
- A checksum of zero in IPv6 traffic, where a checksum is expected.
- A very high rate of UDP datagrams to a single destination port, which may indicate a flood.
- Large datagrams sent to many different destination addresses, which suggests amplification or scanning.
- Source addresses that do not belong to the sender, which suggests spoofing.
- UDP datagrams to unusual or unexpected ports, which may indicate a tunnelling protocol or a misconfigured application.
- A single request that produces a response many times larger, repeated many times, which is the signature of an amplification attack.

> [!tip]+ Look at the payload, not just the header
>
> Because the UDP header is so small, most of the analytical value comes from the application payload. Identifying whether a high-port datagram is DNS over UDP, a game protocol, or a covert tunnel requires decoding the next layer. Wireshark's dissectors do this automatically; a Python script must be told what to expect.

## How attackers abuse UDP

UDP flooding is straightforward. The attacker sends a high volume of datagrams to a target, consuming bandwidth or CPU. Because UDP has no handshake and no congestion control, the sender can generate traffic as fast as its connection allows. Many reflection and amplification attacks rely on UDP because a small spoofed request can produce a large response directed at the victim.

Amplification works as follows. The attacker sends a request to a public UDP server with the source address forged to be the victim. The server replies to the victim, and if the response is larger than the request, the attacker gets a bandwidth multiplier. Well-known amplifiers include open DNS resolvers, NTP servers that answer the monlist query, and SSDP devices that respond to discovery requests. Defences include disabling open resolvers and recursion on authoritative servers, rate limiting responses, and ingress filtering that blocks spoofed source addresses from leaving a network. These are network-security responsibilities discussed in `03-Network-Security/`.

UDP spoofing is used not only for amplification but also to bypass controls that track only TCP connections. Some applications trust UDP packets based on source address alone, which can be exploited if the attacker can forge packets. Session initiation protocols and older remote procedure call services have histories of such issues.

Tunnelling over UDP is another concern. Protocols such as QUIC, WireGuard, and various covert channels carry traffic inside UDP datagrams. A firewall that allows UDP broadly without inspection may permit an attacker to exfiltrate data or establish a command channel. Detection relies on payload inspection, flow analysis, and traffic baselines rather than port numbers alone.

> [!warning]+ Authorized lab only
>
> Generate UDP floods and amplification tests only in an isolated lab with owned servers and clients, using private ranges such as 10.0.0.0/24. Never query public open resolvers or NTP servers as part of an amplification test and never send spoofed traffic to real systems. Use prepared captures where possible. Verify that rate limits and anti-spoofing rules work, and remove all test configuration during cleanup.

## Detection and remediation

Defence starts at the network edge. Unicast reverse path forwarding and ingress filtering prevent spoofed packets from leaving. Rate limiting and response size limits reduce amplification. Firewalls should allow only the UDP services that are actually needed, and intrusion detection systems should alert on high datagram rates and on known amplification query patterns.

The following tshark commands inspect UDP traffic in a prepared capture.

```bash
# Rank UDP endpoints by number of datagrams
tshark -r lab.pcap -q -z endpoints,udp

# List UDP packets with source and destination ports and length
tshark -r lab.pcap -Y udp -T fields -e frame.number -e ip.src -e udp.srcport -e udp.dstport -e udp.length

# Find UDP datagrams with a length field below the eight byte minimum
tshark -r lab.pcap -Y "udp.length < 8" -T fields -e frame.number -e udp.length
```

The first command prints an endpoint table that reveals a host sending or receiving far more UDP than its peers. The second prints per-datagram fields for manual inspection. The third finds malformed length values. Field names come from the Wireshark display filter reference; syntax is explained in [[Packet-Filtering-Fundamentals]].

```python
from scapy.all import PcapReader, IP, UDP
from collections import Counter

per_port = Counter()
with PcapReader("lab.pcap") as reader:
    for pkt in reader:
        if IP in pkt and UDP in pkt:
            per_port[int(pkt[UDP].dport)] += 1

for port, count in per_port.most_common(10):
    print(f"destination port {port}: {count} datagrams")
```

This Scapy script counts datagrams by destination port. A normal lab capture is usually dominated by DNS on port 53 and DHCP on ports 67 and 68. A flood or amplification capture shows a different distribution. The script streams the file and prints the ten busiest ports. Extending it to compute bytes per port and ratios between request and response sizes is part of [[Packet-Analysis-Automation]].

## Practical lab workflow

1. Generate a DNS query between two lab hosts and capture it, identifying the UDP header fields in Wireshark.
2. Compare the datagram with a TCP segment from [[TCP-Packet]] and note which fields are missing and what that implies.
3. Observe a DHCP exchange and identify the ports and broadcast behaviour, linking to [[DHCP-Packet]].
4. In the lab only, generate a controlled high-rate UDP stream to a lab VM and capture it.
5. Use the endpoint statistics and the Scapy script above to identify the source and destination of the flood.
6. Apply a rate limit on the lab router or host firewall and verify that the effect is reduced.
7. Stop the generator and remove the rule during cleanup.

## Advanced considerations

QUIC is a modern transport built on UDP that provides reliability, congestion control, and encryption in user space. It uses a handshake that is integrated with TLS 1.3, described in [[TLS-Packet]]. An analyst who sees UDP on port 443 should think QUIC rather than assuming a custom protocol. QUIC packets are encrypted after the initial handshake, so analysis is largely limited to metadata unless keys are available.

Fragmentation of UDP datagrams is possible at the IP layer, and the same caution applies as in [[IPv4-Packet]]: later fragments do not carry the UDP header, so a filter that inspects only the first fragment may miss traffic. Reassembly is required for correct analysis.

Multicast UDP introduces another dimension. A single datagram can reach many receivers, so endpoint counts and conversation statistics behave differently from unicast. IGMP snooping on switches controls where multicast is delivered, and unusual multicast groups may indicate a discovery protocol or an attack. This is explored further in [[Network-Traffic-Baselines]].

## Worked example: a DNS query over UDP

Consider a host at 192.168.56.10 asking the resolver at 192.168.56.1 to resolve a name. The values below are illustrative and use a lab range.

The UDP header is eight bytes. The source port is a high ephemeral number chosen by the client, perhaps 51234. The destination port is 53, the well-known port for DNS. The length field is the size of the UDP header plus the DNS message; if the DNS message is 40 bytes, the UDP length is 48. The checksum covers the header, the DNS payload, and a pseudo-header derived from the IP addresses, which binds the datagram to the correct endpoints.

The DNS message inside the datagram has its own structure, described in [[DNS-Packet]]. The client sets the recursion-desired bit and places a random identification value in the header. The server's reply copies the same identification value and the same ports in reverse: source 53, destination 51234. An analyst can pair the two packets using the addresses and ports plus the identification field.

There is no handshake. The client sends one datagram and waits. If no reply arrives within its timeout, it retries or tries another resolver. This is why a capture of a failed lookup often shows two or three identical queries separated by a second or two, which is a normal retry pattern rather than an attack.

The length field is a useful sanity check. It must be at least eight, and it should match the IP payload length minus the IP header length. A mismatch indicates a malformed packet or a truncated capture. In IPv6 a zero checksum is not acceptable because there is no IPv6 header checksum, whereas in IPv4 it is permitted, a distinction covered in the field table above.

## Common mistakes and misconceptions

New analysts often assume that UDP traffic is inherently suspicious because it lacks a handshake. It is not. DNS, DHCP, NTP, and many legitimate services use UDP by design. The question is whether the traffic fits the baseline for the network.

A second mistake is trusting port numbers as protocol identifiers. A service can run on any port, and an attacker can use port 53 for a covert channel. Wireshark's dissectors usually decide by port, so a non-standard port may be shown only as raw data. The Decode As feature can tell the analyser how to interpret it, and the underlying bytes should be checked when a finding matters.

A third mistake is expecting retransmissions or acknowledgements. UDP provides neither at the transport layer, so an application that needs reliability implements it itself. A missing reply is normal and may be handled by an application timeout. Analysts who look for TCP-style recovery in a UDP capture will misread the traffic.

A fourth mistake is ignoring fragmentation. A large UDP datagram may be split across IP fragments, and only the first fragment carries the UDP header, as described in [[IPv4-Packet]]. A filter on a UDP port will miss later fragments. Reassemble before drawing conclusions about volume or payload.

Finally, do not assume that a high packet rate means a flood. A video conference or a backup protocol can generate sustained UDP traffic legitimately. Compare with [[Network-Traffic-Baselines]] and look at the destination and payload before calling an incident.

A final point about diagnostics: because UDP has no connection state, `ss -u` and `netstat -u` show sockets rather than conversations, and an established-looking entry in those listings reflects a bound application, not a confirmed peer. Analysts who expect the connection-oriented view provided for TCP may misread these tables. This is another reason to rely on the capture and on application-layer evidence when deciding whether a UDP service is in use.

## Where to go next

Read [[TCP-Packet]] for the reliable alternative, [[DNS-Packet]] and [[DHCP-Packet]] for the most common UDP applications, [[ICMP-Packet]] for the error messages that UDP relies on, and [[TLS-Packet]] for QUIC. Network-layer context is in `01-Networking-Fundamentals/` and defensive controls in `03-Network-Security/`.

## References

- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768) — IETF, 1980. Accessed 2026-11-25.
- [RFC 2460 note on UDP checksum in IPv6: see RFC 8200 section 8.1](https://www.rfc-editor.org/rfc/rfc8200) — IETF, 2017. Accessed 2026-11-25.
- [RFC 3833: A Threat Analysis of the Domain Name System](https://www.rfc-editor.org/rfc/rfc3833) — IETF, 2004. Accessed 2026-11-25.
- [RFC 9000: QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000) — IETF, 2021. Accessed 2026-11-25.
- [Wireshark: UDP Dissector](https://www.wireshark.org/docs/dfref/u/udp.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Network Denial of Service](https://attack.mitre.org/techniques/T1498/) — MITRE, current. Accessed 2026-11-25.
