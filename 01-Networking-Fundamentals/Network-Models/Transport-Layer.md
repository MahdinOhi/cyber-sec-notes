---
title: Transport Layer
aliases:
  - OSI Layer 4
  - Transport Layer of the OSI Model
tags:
  - networking
  - network-models
  - osi
  - layer-4
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Transport Layer

> [!info]+ Key idea
>
> The transport layer delivers data between processes running on two hosts, not merely between the hosts themselves. It uses port numbers to choose the destination application, splits data into segments, and may add reliability, ordering, flow control, and congestion control. TCP and UDP are the two dominant choices.

## End-to-end delivery for processes

IP can deliver a datagram to a host, but a host runs many programs at once. A web browser, a mail client, and a DNS resolver may all be active, and IP has no field that says which one should receive an incoming packet. The transport layer adds that missing piece.

This is why transport is described as process-to-process communication, while the network layer is host-to-host. The transport layer on the sending machine receives data from an application, adds a header containing a source port and a destination port, and passes the result to IP. The transport layer on the receiving machine reads the destination port and hands the payload to the matching application through a socket (an endpoint identified by an IP address and a port number together). See [[TCP-and-UDP-Sockets]].

A port is a 16-bit number, so the range is 0 to 65535. According to the IANA registry described in RFC 6335:

| Range | Official name | Common meaning |
|---|---|---|
| 0-1023 | System Ports | Well-known services such as HTTP, DNS, and SMTP |
| 1024-49151 | User Ports | Registered services used by applications |
| 49152-65535 | Dynamic and/or Private Ports | Ephemeral ports chosen temporarily by clients |

Familiar examples are TCP port 80 for HTTP, TCP port 443 for HTTPS, UDP port 53 for DNS, TCP port 25 for SMTP, and TCP port 21 for FTP control. The registry is authoritative; the numbers are conventions, not guarantees that a particular service is running. See [[Ports-and-Port-Numbers]], [[Well-Known-Registered-and-Dynamic-Ports]], and the IANA link in the references.

> [!note]+ Ports are not protocols
>
> A port number is a transport layer address for an application. It does not define the protocol, and not every protocol uses a port. ARP, ICMP, and IGMP operate below or beside TCP and UDP and have no port numbers.

## TCP and UDP at a high level

| Property | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented, established with a handshake | Connectionless, no setup |
| Delivery guarantee | Reliable: acknowledgements and retransmission | Best effort: no guarantee |
| Ordering | Data delivered in order | No ordering guarantee |
| Overhead | Larger header, connection state, flow and congestion control | Small 8-byte header, no state |
| Speed and latency | More overhead, predictable delivery | Lower overhead, lower latency |
| Typical uses | Web browsing, file transfer, mail, SSH | DNS queries, voice/video, streaming, discovery |
| PDU name | Segment | Datagram |

TCP is the right choice when every byte matters. UDP is chosen when timeliness matters more than perfect delivery, or when the application implements its own reliability. See [[TCP]], [[UDP]], and [[TCP-vs-UDP]].

## Segmentation and reassembly

Applications often produce data larger than one network layer datagram can carry. The transport layer divides the stream into manageable pieces, called TCP segments, and numbers them with sequence numbers. The receiver uses those numbers to place each piece correctly and to detect gaps. The largest amount of application data in one TCP segment is the maximum segment size (MSS), normally derived from the path MTU. On standard Ethernet it is about 1460 bytes, as described in [[Network-Layer]].

A simplified TCP header shows where the important control information lives:

```text
Simplified TCP header (RFC 793)
  Source Port (16 bits)         | Destination Port (16 bits)
  Sequence Number (32 bits)
  Acknowledgment Number (32 bits)
  Data Offset (4) | Reserved (6) | Flags (6) | Window (16)
  Checksum (16)                 | Urgent Pointer (16)
  Options (variable)            | Data
```

The flags include SYN (synchronise, used to start a connection), ACK (acknowledge), FIN (finish, used to close), and RST (reset, used to abort). The window field carries the receiver's flow control advertisement.

## Reliability in TCP

TCP's reliability is built from several cooperating mechanisms:

- The three-way handshake (SYN, SYN-ACK, ACK) establishes a connection and lets both sides announce an initial sequence number. See [[TCP-Three-Way-Handshake]].
- Each segment carries a sequence number; the receiver acknowledges the next byte it expects.
- If an acknowledgement is not received before a timer expires, the segment is retransmitted. See [[TCP-Retransmission]].
- Out-of-order segments are buffered and reordered before delivery to the application.
- Duplicate segments are detected and discarded.
- A four-way exchange closes the connection cleanly. See [[TCP-Connection-Termination]].

These mechanisms make a reliable byte stream out of an unreliable network, but they cannot guarantee security, timeliness, or delivery if the path is permanently broken.

## Flow control and congestion control

These two mechanisms solve different problems and are often confused.

Flow control protects the receiver. The receiver advertises a receive window, which tells the sender how much unacknowledged data it is willing to buffer. If the receiver is slow, the window shrinks and the sender must slow down or stop. This is a sliding window mechanism. See [[TCP-Flow-Control]].

Congestion control protects the network. The sender maintains a congestion window based on signs of congestion such as lost segments or increasing delay. It grows the window cautiously with slow start and congestion avoidance, and reduces it when loss is detected. See [[TCP-Congestion-Control]].

Neither mechanism is present in plain UDP, which is one reason an aggressive UDP application can overwhelm a link or a receiver.

## Security at the transport layer

> [!warning]+ Authorized environments only
>
> Scanning, spoofing, and flooding techniques are described for recognition and defense. Use them only in an isolated lab or an engagement with written permission.

- Port scanning: an attacker probes ports to learn which services are listening. A TCP SYN scan sends the first handshake step and interprets the reply without completing a connection; other variants use FIN, NULL, or XMAS flags. UDP scanning relies on different response patterns and is less reliable. Defenses include filtering unused ports, stateful firewall rules, rate limiting, and monitoring for scanning patterns. See [[Ports-and-Port-Numbers]].
- Session hijacking: an attacker who learns or guesses a valid TCP sequence number can inject packets into an established connection and impersonate one side. Modern systems use randomised initial sequence numbers, which makes blind guessing impractical; stealing a session credential or token is now more common. Defenses include encryption with authentication (such as TLS), strong session management, and token expiry. See [[HTTPS]].
- SYN flood (a denial-of-service attack): an attacker sends many SYN packets with forged source addresses and never completes the handshake. The server accumulates half-open connections until its backlog is full, so legitimate users cannot connect. SYN cookies let a server avoid allocating state until the handshake completes; firewalls can also rate-limit or validate SYNs.
- Reflection and amplification: forged source addresses can make a service send replies to a victim. Transport-level filtering and ingress source validation reduce the effectiveness of this technique.

## Common misconceptions

- "A well-known port means the expected service is present." It only means that a service is commonly assigned there. Applications can use any port, and attackers can run services on well-known ports.
- "TCP is secure." TCP provides reliability, not confidentiality or authentication. Encryption comes from TLS or a VPN above or beside it.
- "UDP never checks anything." UDP has a checksum, but it is optional in IPv4 and IPv6 handling differs; it provides no retransmission or ordering.

## Where to go next

The deep protocol mechanics are in [[TCP]] and [[UDP]]. To see where ports sit in the full journey of a request, read [[Data-Encapsulation-and-Decapsulation]].

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793), the authoritative specification of TCP headers, sequence numbers, and connection behavior
- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768), the authoritative specification of UDP
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122), Section 4 on host transport requirements
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml), official port assignments and ranges
- [ITU-T Recommendation X.200 (07/1994): OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200/en), definition of the transport layer
