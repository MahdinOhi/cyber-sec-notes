---
title: User Datagram Protocol
aliases:
  - UDP
  - UDP Protocol
tags:
  - networking
  - transport-layer
  - protocol
  - connectionless
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# User Datagram Protocol

> [!info]+ Key idea
>
> UDP is a minimal Layer 4 transport protocol defined in RFC 768. It adds only ports and a checksum to IP, so it sends independent datagrams with no connection setup, no acknowledgments, and no retransmission. Applications choose UDP when speed and low overhead matter more than guaranteed delivery.

## Introduction and purpose

[[TCP]] solves the problem of reliable delivery, but that reliability has a cost: a handshake before data, acknowledgments during data, and state kept in memory. Some applications do not want that cost. They either need the lowest possible delay, or they send small requests where a retry by the application is cheaper than a full TCP connection, or they need to reach many recipients at once.

The User Datagram Protocol (UDP) provides this alternative. It is defined in RFC 768 (1980), one of the oldest and shortest RFCs. UDP sits at the transport layer (Layer 4) directly on top of IP and adds just two things of real value: port numbers, so data reaches the right application, and a checksum, so corrupted data can be detected.

Everything else is left out. UDP does not establish a connection, does not number or order datagrams, does not acknowledge them, does not retransmit them, and does not control congestion. It is often described as a thin wrapper over IP that merely says "deliver this block of data to this port if you can."

> [!note]+ Datagram
>
> A datagram is a self-contained packet that carries enough information to be routed from source to destination independently of any other packet. Each UDP datagram is independent; there is no relationship between successive datagrams beyond what the application imposes.

## How UDP works

UDP is connectionless. The sender creates a datagram, fills in the source and destination ports, a length, and a checksum, and hands it to IP. The receiver checks the checksum and, if the destination port has an application listening, delivers the payload to that application. There is no setup phase and no teardown.

The data unit is called a UDP datagram (or sometimes a user datagram). Because there is no sequence numbering, datagrams can arrive out of order, be duplicated, or disappear entirely, and UDP will not notice or repair it.

### Communication flow

```mermaid
sequenceDiagram
    participant C as Client App
    participant S as Server App
    Note over C,S: No handshake — no connection state
    C->>S: UDP datagram (port 53 query)
    C->>S: UDP datagram (port 53 query 2)
    S->>C: UDP datagram (reply to query 2)
    Note over C,S: Reply may arrive before query 2's context; app handles order
    C->>S: UDP datagram (port 53 query 3 — lost, never retransmitted by UDP)
```

The diagram shows that the two requests are simply sent, one reply comes back, and a third datagram is lost without any automatic recovery. If reliability is required, the application (or a higher-level protocol such as QUIC) must add its own sequence numbers, acknowledgments, and retransmission.

## UDP datagram structure

The UDP header is only 8 bytes, fixed, with no options.

| Field | Size | Purpose |
|---|---|---|
| Source port | 16 bits | Identifies the sending application's port; optional in practice (set to zero if the sender does not expect a reply) |
| Destination port | 16 bits | Identifies the receiving application's port |
| Length | 16 bits | Total length of the UDP header plus data, in bytes (minimum 8) |
| Checksum | 16 bits | Detects corruption of the header and data; behavior differs between IPv4 and IPv6 (see below) |
| Data | Variable | The application payload |

The 8-byte header is much smaller than TCP's minimum 20 bytes, and there are no handshake packets, so UDP has far less per-datagram overhead.

> [!note]+ Maximum datagram size
>
> The Length field is 16 bits, so a UDP datagram can be at most 65,535 bytes including the header. In practice, applications keep UDP payloads small (often under 1,200 bytes) to avoid IP fragmentation, which increases the chance that a lost fragment discards the whole datagram.

### Checksum behavior in IPv4 vs IPv6

The UDP checksum covers the UDP header, the UDP data, and a pseudo-header containing the source IP, destination IP, a zero byte, the protocol number (17 for UDP), and the UDP length.

- In IPv4, the checksum is optional. If a sender computes it as zero, the receiver treats that as "no checksum." This historical loophole exists because some early implementations did not compute it.
- In IPv6, the checksum is mandatory. A zero checksum is invalid and the datagram must be dropped, because IPv6 removed its own header checksum and relies on upper-layer checksums.

This difference is a classic exam and interview point. In modern networks most IPv4 senders do compute the checksum anyway, but the protocol rule still differs.

## Ports and multiplexing

Like TCP, UDP uses 16-bit port numbers to distinguish applications. Well-known UDP ports include:

- 53 for DNS ([[DNS]]), which uses UDP for most queries.
- 67 and 68 for DHCP ([[DHCP]]).
- 69 for TFTP.
- 123 for NTP ([[NTP]]).
- 161 for SNMP agent requests and 162 for SNMP traps ([[SNMP]]).
- 500 for IPsec IKE.
- 443 for QUIC-based HTTP/3 ([[HTTP]]), which runs over UDP.

A UDP socket (see [[TCP-and-UDP-Sockets]]) is identified by an IP address and a port. Because UDP is connectionless, a single socket can receive datagrams from many different sources.

## Real-world use cases

UDP is chosen in four main situations:

1. Request/response protocols where a single round trip is enough and the application can retry if needed. DNS is the classic example: a query and reply fit in one datagram, so a simple timeout and resend is cheaper than a TCP connection.
2. Real-time media such as voice over IP (VoIP) and video streaming. Here late data is worse than lost data: retransmitting a voice packet that arrived too late is useless, so applications tolerate some loss.
3. Broadcast and multicast, where one datagram reaches many receivers. TCP only supports one-to-one connections. DHCP discovery and many discovery protocols use UDP broadcast or multicast.
4. Modern protocols that build their own reliability on top, such as QUIC (RFC 9000), used by HTTP/3. QUIC keeps UDP's low-overhead, connectionless packet format but adds encryption, retransmission, and congestion control in userspace.

## Reliability: who provides it?

UDP itself provides none. The transport-layer comparison in [[TCP-vs-UDP]] explains the tradeoff in detail. If an application needs reliability over UDP, it must implement:

- Sequence numbers to detect loss and reordering.
- Acknowledgments or a similar feedback signal.
- Retransmission timers.
- Duplicate detection.
- Flow and congestion control, so it does not overwhelm the network.

This is exactly what QUIC does, and it is why QUIC is sometimes described as "TCP features rebuilt on UDP."

## Security implications

UDP's simplicity creates several distinctive security problems.

### Spoofing

Because there is no handshake and no connection state, an attacker can easily forge the source address of a UDP datagram. Any service that trusts source addresses is at risk. defenses include ingress filtering (a network drops packets with source addresses that could not legitimately come from that interface, described in RFC 2827/BCP 38), cryptographic authentication, and avoiding source-based trust.

### Amplification and reflection attacks

An amplification attack is a denial-of-service technique in which an attacker sends a small request to a server with the victim's source address forged (spoofed). The server replies to the victim with a response much larger than the request. Because UDP needs no handshake, the attacker can reflect traffic off many servers at once.

Protocols with large responses to small requests are especially abused, including DNS ([[DNS]]), NTP ([[NTP]]), SNMP ([[SNMP]]), and SSDP. Defenses include disabling open resolvers and open NTP/SNMP services, response rate limiting, ingress filtering, and disabling recursion where it is not needed.

### Flooding and congestion

UDP has no congestion control, so a UDP flood can saturate a link and starve TCP flows (which back off when they detect loss). This is a denial-of-service concern. Defenses include rate limiting, traffic shaping, and firewalls.

### No built-in integrity or confidentiality

The UDP checksum detects accidental corruption, not malicious tampering; an attacker who modifies a datagram can recompute the checksum. Security-sensitive applications must add cryptography, for example [[DTLS]] (Datagram TLS, RFC 9147) or QUIC with [[TLS]].

> [!warning]+ Lab boundary
>
> Spoofing and amplification require forging source addresses and generating traffic toward a victim. Study them only in an isolated lab with your own machines, never against third-party systems.

## Inspecting UDP in Wireshark

```text
udp
udp.port == 53
udp.port == 123
udp.length < 50
udp.checksum == 0x0000
```

The Info column shows source and destination ports and the datagram length. Wireshark will flag bad checksums if checksum validation is enabled in the protocol preferences. When inspecting DNS or DHCP, remember that Wireshark applies a higher-level dissector, so the UDP header is visible in the packet detail pane below the DNS or DHCP section. Use "Statistics > Conversations" and the UDP tab to see which hosts exchange the most datagrams. See the lab [[Analyzing-UDP-Traffic]] for a guided exercise.

## Advantages and limitations

Advantages: very low overhead, no connection setup delay, supports broadcast and multicast, simple to implement, gives the application full control over reliability.

Limitations: no guaranteed delivery, no ordering, no duplicate suppression, no congestion control by default, no connection state, and easier to spoof. Applications that need reliability must build it themselves or use [[TCP]] or a modern protocol such as QUIC.

## References

- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 2460: Internet Protocol, Version 6 (IPv6) Specification](https://www.rfc-editor.org/rfc/rfc2460)
- [RFC 9000: QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000)
- [RFC 2827: Network Ingress Filtering (BCP 38)](https://www.rfc-editor.org/rfc/rfc2827)
- [Wireshark: UDP display filters](https://www.wireshark.org/docs/dfref/u/udp.html)
- [IANA: Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
