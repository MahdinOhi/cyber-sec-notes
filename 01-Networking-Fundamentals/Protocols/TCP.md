---
title: Transmission Control Protocol
aliases:
  - TCP
  - TCP Protocol
tags:
  - networking
  - transport-layer
  - protocol
  - reliability
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Transmission Control Protocol

> [!info]+ Key idea
>
> TCP is a Layer 4 transport protocol that turns the unreliable, best-effort delivery of IP into a reliable, ordered, byte-stream connection between two applications. It is defined in RFC 793 and is the reason a web page, file download, or email arrives complete and in the right order.

## Introduction and purpose

The Internet Protocol (IP) that you read about in [[IP]] moves packets between hosts, but it makes no promises. A packet can be lost, duplicated, delayed, or delivered out of order, and IP does not even know about applications or ports. Most applications need something stronger: they need to be sure that every byte they send arrives, arrives once, and arrives in the original order.

The Transmission Control Protocol (TCP) provides exactly that. It sits at the transport layer (Layer 4 of the OSI model) between the application layer above and IP below. Its job is to give two programs the illusion of a perfect, dedicated pipe between them, even though the underlying network is messy.

TCP was designed by Vint Cerf and Bob Kahn and first specified in RFC 793 (1981). That document is still the foundation of the protocol, later refined by RFC 1122 and many extensions such as window scaling (RFC 7323) and selective acknowledgment (RFC 2018).

> [!note]+ Why "transport" layer
>
> The transport layer is the layer that hands data from one application to another across a network. It is the first layer that deals with ports (numeric identifiers for applications) rather than just addresses for machines. See [[Transport-Layer]] for the layer-level explanation.

## Where TCP fits and what "connection-oriented" means

TCP is connection-oriented. Before any real data is exchanged, the two endpoints perform a setup procedure called the three-way handshake (explained in detail in [[TCP-Three-Way-Handshake]]). They agree on initial sequence numbers and parameters, and each side keeps a small record of the connection in memory. This record is the connection state: sequence numbers, window sizes, timers, and buffers.

Because both endpoints remember the state, TCP can detect loss, retransmit, control the rate, and shut down cleanly. This is different from [[UDP]], which sends independent datagrams with no setup and no memory. The tradeoff is overhead: TCP needs more CPU, more memory, and a few extra packets before data flows.

The data unit TCP exchanges with IP is called a segment. The data unit IP carries is called a packet. When TCP hands a segment down to IP, IP wraps it in a packet with an IP header.

### Ports and sockets

A TCP connection is identified by four values: source IP, source port, destination IP, and destination port. A port is a 16-bit number (0 to 65535) that identifies a specific application or service on a host. Well-known ports include 80 for HTTP, 443 for HTTPS, 22 for SSH, and 25 for SMTP. A socket is the combination of an IP address and a port, so a TCP connection is a pair of sockets. See [[Ports-and-Port-Numbers]] and [[TCP-and-UDP-Sockets]].

## The byte-stream model

TCP does not preserve message boundaries. If an application writes 100 bytes, then 50 bytes, then 200 bytes, the receiver might read all 350 bytes in one operation or in ten separate reads. What TCP guarantees is that the bytes arrive in order and without gaps, exactly as written. The receiving application must impose its own record structure if it needs one (HTTP, for example, uses length fields and delimiters).

This is why a TCP connection behaves like a stream of bytes rather than a stream of discrete messages. It is also why applications using TCP must handle partial reads and framing carefully.

Sequence numbers make this work. Every byte of data is assigned a sequence number. The acknowledgment number in the reverse direction tells the sender which byte the receiver has successfully received (specifically, the next byte it expects). This mechanism is the basis of reliable delivery, covered in [[TCP-Retransmission]].

## TCP segment structure

A TCP segment begins with a header, normally 20 bytes long, followed by optional fields and then application data. The header fields are listed below.

| Field | Size | Purpose |
|---|---|---|
| Source port | 16 bits | Identifies the sending application's port |
| Destination port | 16 bits | Identifies the receiving application's port |
| Sequence number | 32 bits | Position of the first data byte in this segment's stream; during handshake, the initial sequence number (ISN) |
| Acknowledgment number | 32 bits | Next sequence number the sender expects to receive; valid only when the ACK flag is set |
| Data offset (header length) | 4 bits | Length of the TCP header in 32-bit words; tells where data begins; 5 means 20 bytes |
| Reserved | 4 bits | Reserved for future use, normally zero |
| Flags (control bits) | 8 bits (modern) | SYN, ACK, FIN, RST, PSH, URG, ECE, CWR, NS; signal connection setup, teardown, and control |
| Window | 16 bits | Receiver's advertised window: how many bytes the sender may send before needing an acknowledgment; the basis of flow control |
| Checksum | 16 bits | Error-detection value computed over the header, data, and a pseudo-header from IP; detects corrupted segments |
| Urgent pointer | 16 bits | Points to urgent data when the URG flag is set (rarely used today) |
| Options | Variable (multiple of 4 bytes) | Optional features such as Maximum Segment Size (MSS), window scaling, timestamps, and SACK permission |
| Padding | Variable | Zeros that make the header end on a 32-bit boundary |
| Data | Variable | The application payload |

> [!note]+ The six original flags
>
> RFC 793 defined six flags: URG (urgent), ACK (acknowledgment), PSH (push), RST (reset), SYN (synchronize), and FIN (finish). Later RFCs added ECE and CWR for Explicit Congestion Notification (RFC 3168) and NS for ECN nonce (RFC 3540). The three-way handshake uses SYN and ACK; normal close uses FIN and ACK; an abrupt close uses RST.

The checksum uses a pseudo-header that includes the source and destination IP addresses, a zero byte, the protocol number (6 for TCP), and the TCP length. This binds the segment to its IP endpoints so a misdelivered segment is detected.

### Options worth knowing

- Maximum Segment Size (MSS): the largest chunk of data the sender is willing to receive, announced during the handshake to avoid IP fragmentation.
- Window scaling (RFC 7323): multiplies the 16-bit window by a power of two, allowing very large windows on high-speed links. See [[TCP-Flow-Control]].
- Timestamps (RFC 7323): used for accurate round-trip time measurement and protection against wrapped sequence numbers (PAWS).
- Selective Acknowledgment permitted (SACK permitted, RFC 2018): allows the receiver to report exactly which blocks of data arrived. See [[TCP-Retransmission]].

## How reliability is achieved

TCP combines several mechanisms, each covered in a dedicated note:

- Connection establishment with synchronized sequence numbers: [[TCP-Three-Way-Handshake]].
- Retransmission of lost data using acknowledgments and timers: [[TCP-Retransmission]].
- Flow control so a fast sender cannot overwhelm a slow receiver: [[TCP-Flow-Control]].
- Congestion control so a sender does not overwhelm the network: [[TCP-Congestion-Control]].
- Ordered, in-sequence delivery using sequence numbers at the receiver.
- Clean shutdown so both sides agree the stream is finished: [[TCP-Connection-Termination]].

The receiving TCP buffer reorders segments that arrive out of order and fills gaps until missing bytes arrive. Duplicates are detected by sequence number and discarded.

## Communication flow

The diagram below shows the full life of a typical TCP connection: handshake, data exchange, and close.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN (seq=x)
    S->>C: SYN-ACK (seq=y, ack=x+1)
    C->>S: ACK (ack=y+1)
    Note over C,S: Connection ESTABLISHED
    C->>S: DATA (seq=x+1)
    S->>C: ACK (ack=x+1+len)
    S->>C: DATA (seq=y+1)
    C->>S: ACK (ack=y+1+len)
    C->>S: FIN (seq=...)
    S->>C: ACK
    S->>C: FIN (seq=...)
    C->>S: ACK
    Note over C,S: Connection CLOSED
```

The first three messages are the three-way handshake, the middle four show a request and response with acknowledgments, and the last four are the four-way close. Each mechanism has its own note linked above.

## Real-world use cases

TCP is the default choice whenever correctness matters more than raw speed:

- Web browsing and APIs over HTTP/1.1 and HTTP/2 ([[HTTP]], [[HTTPS]]).
- Email delivery and retrieval: SMTP, POP3, IMAP ([[SMTP]], [[POP3]], [[IMAP]]).
- Remote login and file transfer: SSH and SFTP ([[SSH]], [[SFTP]]).
- File transfer with FTP ([[FTP]]), which uses a separate TCP control connection.
- Most database connections and remote procedure calls.

Applications that prefer speed and can tolerate loss use [[UDP]] instead.

## Security implications

TCP was designed in an era with little concern for adversaries, so several of its behaviors are security-relevant.

### SYN flood

A SYN flood is a denial-of-service attack (an attack that makes a service unavailable) in which an attacker sends a huge number of SYN packets, often with spoofed source addresses, and never completes the handshake. Each half-open connection consumes space in the server's connection table. When the table fills, legitimate users cannot connect. Defenses include SYN cookies (the server encodes state in the initial sequence number instead of storing it), SYN flood rate limiting, and increasing backlog queues. See [[TCP-Three-Way-Handshake]].

### Session hijacking

If an attacker can guess or observe a connection's sequence numbers, they can inject packets into an established TCP session. Classic sequence-number prediction attacks (such as the one against early implementations described in CVE-1999-0077) showed that predictable initial sequence numbers allow spoofing. Modern operating systems use randomized initial sequence numbers, which makes blind hijacking impractical, but an attacker who can sniff traffic (on a shared network or through a compromised host) can still inject packets. Encryption with [[TLS]] (see [[HTTPS]]) defeats this because injected ciphertext will not decrypt correctly.

### RST injection

A RST (reset) flag tells the receiver to tear down the connection immediately. If an attacker can guess the correct ports and sequence number, they can send a forged RST and terminate someone else's connection, causing a denial of service or forcing a downgrade. Protection again comes from encryption, sequence number randomness, and network protections such as TCP Authentication Option (TCP-AO, RFC 5925) in specialized environments.

### Other concerns

- Port scanning relies on how TCP responds to SYN, FIN, and other probes to map open services (see [[Ports-and-Port-Numbers]]).
- TCP reflection/amplification is less severe than with UDP, but SYN-ACK reflection can still be used with spoofed sources.
- Checksums detect corruption, not malice; they are not a security feature.

> [!warning]+ Lab boundary
>
> SYN floods, RST injection, and session hijacking must only be studied in an isolated lab (personal virtual machines or a local network you own). Running them against systems you do not own is illegal in most jurisdictions.

## Inspecting TCP in Wireshark

Wireshark is a packet analyzer that captures and displays network traffic. The display filter `tcp` shows all TCP segments. Useful filters include:

```text
tcp
tcp.flags.syn == 1 && tcp.flags.ack == 0
tcp.flags.syn == 1 && tcp.flags.ack == 1
tcp.flags.reset == 1
tcp.flags.fin == 1
tcp.port == 443
tcp.analysis.retransmission
tcp.analysis.duplicate_ack
tcp.analysis.zero_window
```

Right-click a packet and choose "Follow > TCP Stream" to reassemble the byte stream of one connection into readable form. The Info column shows flags and sequence/acknowledgment numbers, which lets you identify the handshake, data flow, and close. The Statistics menu includes "Conversations" and a "Flow Graph" that visualizes the exchange.

> [!tip]+ What to look for
>
> In a healthy capture, every data segment is acknowledged, retransmissions are rare, and the handshake completes in three packets. Many SYNs without SYN-ACKs suggest a SYN flood or an unreachable server. Repeated RSTs or zero-window packets can indicate an application or receiver problem. See [[TCP-Three-Way-Handshake]] for the handshake filters and [[TCP-Retransmission]] for retransmission signs.

## Advantages and limitations

Advantages: reliable, ordered delivery; automatic recovery from loss; flow and congestion control; mature and universally supported.

Limitations: higher latency due to setup and acknowledgments; head-of-line blocking (a lost segment delays all later data on that connection); connection state consumes memory; overhead makes it a poor fit for small, latency-sensitive, or loss-tolerant traffic, which is why QUIC and [[UDP]] exist.

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 7323: TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323)
- [RFC 2018: TCP Selective Acknowledgment Options](https://www.rfc-editor.org/rfc/rfc2018)
- [RFC 5925: The TCP Authentication Option](https://www.rfc-editor.org/rfc/rfc5925)
- [Wireshark: TCP display filters](https://www.wireshark.org/docs/dfref/t/tcp.html)
- [IANA: Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
