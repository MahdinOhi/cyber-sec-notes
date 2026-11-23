---
title: TCP vs UDP
aliases:
  - TCP vs UDP
  - TCP and UDP Comparison
tags:
  - networking
  - transport-layer
  - comparison
  - protocol
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# TCP vs UDP

> [!info]+ Key idea
>
> TCP trades speed for correctness: it guarantees ordered, lossless delivery with a connection, while UDP trades guarantees for speed and simplicity. Choosing between them depends on whether the application values reliability or low latency and broadcast/multicast more.

## Introduction: two tools for the transport layer

The transport layer (Layer 4) offers two main protocols, and almost every internet application uses one of them. [[TCP]] and [[UDP]] both sit on top of [[IP]] and both provide ports so that data reaches the right application. Beyond that, they are opposites in design philosophy.

TCP assumes the network is unreliable and repairs that fact for the application. UDP assumes the application knows what it needs and provides only the essential transport services. Neither is "better" in general; each is the right tool for a different job. The deeper mechanics of each are in [[TCP]] and [[UDP]].

The diagram below contrasts the two communication patterns. TCP builds a connection before sending and confirms each chunk of data. UDP simply sends independent datagrams and lets the application deal with any loss.

```mermaid
flowchart TD
    subgraph TCP["TCP: reliable stream"]
        T1["1. SYN, SYN-ACK, ACK handshake"] --> T2["2. Send data + receive ACKs"]
        T2 --> T3["3. FIN/ACK four-way close"]
    end
    subgraph UDP["UDP: independent datagrams"]
        U1["1. No handshake"] --> U2["2. Send datagram, maybe get a reply"]
        U2 --> U3["3. No close; no state to release"]
    end
```

## Comparison table

| Feature | TCP | UDP |
|---|---|---|
| RFC | RFC 793 (plus RFC 9293) | RFC 768 |
| Connection | Connection-oriented; three-way handshake before data | Connectionless; no setup |
| Header size | 20 bytes minimum, up to 60 with options | Fixed 8 bytes |
| Reliability | Guaranteed delivery, acknowledgments, retransmission | No guarantees; datagrams may be lost |
| Ordering | Bytes delivered in order | No ordering; datagrams may arrive out of order |
| Duplicates | Detected and discarded by sequence number | Not detected |
| Data model | Byte stream (no message boundaries) | Discrete datagrams (boundaries preserved) |
| Flow control | Yes, sliding advertised window ([[TCP-Flow-Control]]) | No |
| Congestion control | Yes, cwnd with slow start and AIMD ([[TCP-Congestion-Control]]) | No (though QUIC adds its own) |
| Speed and latency | Higher overhead and setup latency | Lower overhead and no setup delay |
| Communication | One-to-one only | One-to-one, one-to-many (broadcast), one-to-many (multicast) |
| State | Per-connection state in both endpoints | No connection state |
| Checksum | Mandatory | Optional in IPv4, mandatory in IPv6 |
| Typical ports/examples | 80 HTTP, 443 HTTPS, 22 SSH, 25 SMTP | 53 DNS, 67/68 DHCP, 123 NTP, 161/162 SNMP, 443 QUIC |

## Explanation of the main differences

### Reliability and ordering

TCP numbers every byte, acknowledges received data, retransmits missing data, reorders out-of-order segments, and discards duplicates ([[TCP-Retransmission]]). An application using TCP can assume the stream it reads is identical to the stream the peer wrote.

UDP simply sends datagrams. A UDP receiver might get them in a different order, get some twice, or not get some at all. The application must handle any of this that matters.

### Message boundaries

TCP is a byte stream. If the sender writes three separate chunks, the receiver cannot rely on reading three matching chunks; the data may be coalesced or split. Protocols using TCP define their own framing (for example, a length prefix or delimiter). UDP preserves datagram boundaries: one send usually corresponds to one receive, which simplifies request/response protocols.

### Overhead and speed

A TCP connection costs a three-way handshake (one full round-trip time) before data, a 20-byte header on every segment, acknowledgments, and state in memory. UDP has an 8-byte header and no handshake. For a tiny query like a DNS lookup, TCP overhead would be a large fraction of the whole exchange, which is why DNS mostly uses UDP.

### Flow and congestion control

TCP adapts to both the receiver (flow control) and the network (congestion control). This prevents overwhelming either and makes TCP well behaved when many flows share a link. UDP has neither, so a UDP application can send at any rate it chooses. That is useful for real-time media that cannot wait for retransmissions, but it also means UDP can be abusive if the application does not self-regulate.

### Communication patterns

TCP is strictly one-to-one: a connection is between two sockets. UDP supports unicast (one recipient), broadcast (all hosts on a local network), and multicast (a subscribed group), because a single datagram can be addressed to a group. DHCP discovery ([[DHCP]]) is a classic broadcast use.

## When to choose each

Choose TCP when:

- Every byte matters: file transfer, web pages, email, databases, remote login ([[HTTP]], [[HTTPS]], [[SMTP]], [[IMAP]], [[SSH]], [[SFTP]], [[FTP]]).
- The application benefits from a simple, reliable stream abstraction.
- Data is large and can tolerate the extra round trips.

Choose UDP when:

- Low latency matters more than perfect delivery: voice over IP, live video, online gaming state updates.
- The exchange is a single request and a single response, and the application can retry on timeout: DNS ([[DNS]]), NTP ([[NTP]]).
- Broadcast or multicast is required: DHCP ([[DHCP]]), service discovery.
- You are building a transport on top and want control: QUIC, DTLS, custom reliable-UDP protocols.

> [!note]+ A middle path: QUIC
>
> QUIC (RFC 9000) runs over UDP but provides many TCP-like features: reliable, ordered streams, congestion control, and built-in TLS 1.3 encryption. It also reduces connection setup latency (1-RTT, and 0-RTT for repeat connections) and avoids TCP's head-of-line blocking across streams. HTTP/3 uses QUIC. QUIC is not "TCP over UDP" exactly, but it is a modern middle ground that shows the transport layer is still evolving. See [[HTTP]] and [[HTTPS]].

## Security tradeoffs

| Concern | TCP | UDP |
|---|---|---|
| Spoofing | Harder: handshake and sequence numbers must be guessed; modern ISNs are random | Easy: no handshake, source address can be forged |
| Amplification | Limited; three-way handshake prevents most reflection | High risk; small forged request can trigger large response to victim |
| Session hijacking | Possible if sequence numbers are predictable or observable; mitigated by TLS | No session to hijack, but injection and spoofing are simpler |
| Scanning | SYN, FIN, and other scans reveal open ports | Fewer states; scanners rely on ICMP errors and responses |
| Denial of service | SYN floods exhaust connection state; SYN cookies mitigate | Floods and amplification can saturate bandwidth; no built-in congestion control |
| Confidentiality/integrity | None by itself; use [[TLS]] | None by itself; use [[DTLS]] or QUIC |

Both protocols need cryptography for confidentiality and integrity. TCP's connection state gives it some natural resistance to blind spoofing that UDP lacks. UDP's lack of congestion control makes it a common tool for volumetric denial-of-service attacks, especially through amplification using DNS, NTP, or SNMP ([[DNS]], [[NTP]], [[SNMP]]).

> [!warning]+ Lab boundary
>
> Spoofing and amplification tests belong in an isolated lab with your own systems. Both protocols are safe to study in a normal capture; only generation of attack traffic needs containment.

## Real-world examples side by side

- Loading a web page: HTTP/1.1 and HTTP/2 use TCP; HTTP/3 uses QUIC over UDP. The content must arrive complete, so a reliable transport is required.
- Resolving a domain name: DNS uses UDP for small queries because one datagram each way is efficient, and falls back to TCP for large responses or when a truncated reply is received.
- Getting an IP address: DHCP uses UDP broadcast because the client has no IP address yet and no connection can be established.
- A video call: usually UDP (often via WebRTC and [[DTLS]]/SRTP), because a late packet is worthless and retransmission would increase delay.
- Sending email: SMTP uses TCP because the entire message must arrive intact.

## Inspecting the difference in Wireshark

```text
tcp
udp
ip.proto == 6
ip.proto == 17
```

Filtering `tcp` shows segments with flags and sequence numbers; filtering `udp` shows simple datagrams with length and checksum. The IP header's Protocol field is 6 for TCP and 17 for UDP, which is what the filters above use. Comparing a DNS capture (mostly UDP) with a web capture (TCP) makes the difference in packet structure and handshake behavior obvious. See [[Analyzing-UDP-Traffic]] and [[Analyzing-TCP-Three-Way-Handshake]] for exercises.

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 9000: QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000)
- [RFC 9293: Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
- [Wireshark: TCP display filters](https://www.wireshark.org/docs/dfref/t/tcp.html)
- [Wireshark: UDP display filters](https://www.wireshark.org/docs/dfref/u/udp.html)
