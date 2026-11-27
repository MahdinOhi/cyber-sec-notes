---
title: "RFC 768 — User Datagram Protocol (UDP)"
module: References and Resources
category: Documentation
resource_type: rfc
difficulty: beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - rfc
  - udp
  - transport-layer
  - internet-standard
  - datagram
url: https://www.rfc-editor.org/rfc/rfc768
related_modules:
  - 01-Networking-Fundamentals
  - 03-Network-Security
---

# RFC 768 — User Datagram Protocol (UDP)

> [!info]+ Key idea
>
> RFC 768 defines UDP, a transaction-oriented transport that adds ports and an optional checksum to IP datagrams. It provides a minimum of protocol mechanism and does not guarantee delivery or protection against duplicates.

## Verified identification

All fields below were checked against the RFC Editor info page and the RFC text on 2026-11-27.

| Field | Verified value |
|---|---|
| RFC number | 768 |
| Exact title | User Datagram Protocol |
| Publication date | 28 August 1980 |
| Author | J. Postel |
| Standardization status | Internet Standard (STD 6) |
| Obsoletes | No obsoleted RFC is listed |
| Updated by | RFC 9868 |
| Official text | https://www.rfc-editor.org/rfc/rfc768 |
| Official info page | https://www.rfc-editor.org/info/rfc768 |

> [!note]+ Reading the update relationship
>
> The RFC Editor lists RFC 9868 as updating RFC 768. When a modern claim about UDP checksum behavior appears in study material, check RFC 9868 before attributing it to RFC 768. The original document remains STD 6 and still defines the base header and the user interface.

## Why UDP exists

The introduction of RFC 768 states the purpose directly. UDP makes a datagram mode of packet-switched communication available in an environment of interconnected computer networks. It assumes [[RFC-791-IP]] underneath. It gives application programs a way to send messages to other programs with a minimum of protocol mechanism.

That last phrase is the key to the design. [[RFC-793-TCP]] adds reliability, ordering, flow control, and connection state. UDP adds almost nothing. It supplies port numbers so multiple applications on one host can receive datagrams, and it supplies a checksum so misrouted or corrupted datagrams can be detected. Everything else is left to the application or to a higher protocol.

The document names two original applications: the Internet Name Server, which later evolved into DNS, and Trivial File Transfer. Both favor simple request and response exchanges over long-lived streams. Modern examples include DNS queries, DHCP, SNMP, NTP, and real-time media. A real-time application often prefers a late packet to be dropped rather than retransmitted, because retransmission would arrive too late to be useful.

UDP is protocol number 17 in IP. That number appears in the IP Protocol field and is how an IP module knows to hand the payload to UDP.

## The UDP header

The header has exactly four fields and occupies 8 bytes. This is why the minimum Length value is eight.

| Field | Size | Purpose |
|---|---|---|
| Source Port | 16 bits | Optional. When meaningful, identifies the sending process and the port for a reply. Zero if unused. |
| Destination Port | 16 bits | Meaningful within the context of a particular destination IP address. |
| Length | 16 bits | Length in octets of the whole user datagram, header and data included. Minimum value is 8. |
| Checksum | 16 bits | One's complement checksum of a pseudo-header, the UDP header, and the data. |

The text is explicit that Source Port is optional. A zero value means the field is not used. In practice, most implementations fill it because replies need a return address at the transport layer.

Length counts header plus data. This differs from the IPv4 Total Length field, which counts the IP header plus the entire IP payload. When parsing a packet, subtract 8 from UDP Length to find the number of data octets. A UDP Length that is smaller than 8 or larger than the IP payload is malformed.

## The pseudo-header and checksum

The checksum is the 16-bit one's complement of the one's complement sum of three things: a pseudo-header taken from the IP header, the UDP header, and the data. The data is padded with zero octets at the end if necessary to make a multiple of two octets.

The pseudo-header contains four elements:

- Source address, 32 bits.
- Destination address, 32 bits.
- Zero, 8 bits.
- Protocol, 8 bits, which is 17 for UDP.
- UDP length, 16 bits, the same value as the Length field.

The pseudo-header is not transmitted. It exists so the checksum covers the addresses and protocol, which gives protection against misrouted datagrams. RFC 768 says the procedure is the same as the one used in TCP, so the idea carries over directly from [[RFC-793-TCP]].

Two special cases matter. If the computed checksum is zero, it is transmitted as all ones, because zero is reserved in one's complement arithmetic. An all-zero transmitted checksum means the sender generated no checksum. That convention exists for debugging and for higher-level protocols that do not care about corruption.

> [!warning]+ Operational consequence
>
> A zero UDP checksum means no integrity protection at this layer. For many years some implementations omitted UDP checksums for performance. Modern environments generally require them, especially for IPv6. Treat any note about checksum offloading and verification as a separate topic that may be governed by RFC 9868.

## User interface and IP interface

RFC 768 also specifies the services a UDP implementation should offer to applications. It lists three operations:

1. Create new receive ports.
2. Receive operations on those ports that return the data octets plus an indication of source port and source address.
3. Send a datagram, specifying the data, source and destination ports, and source and destination addresses.

This is a very small interface compared with the OPEN, SEND, RECEIVE, and CLOSE calls of TCP. There is no connection setup, no state machine, and no teardown. An application can send one datagram and be done.

On the IP side, the UDP module must be able to determine the source and destination internet addresses and the protocol field from the IP header. The document describes one possible interface that returns the whole IP datagram, including the IP header, on receive. The IP module then verifies field consistency and computes the IP header checksum. This is a design suggestion, not a mandatory implementation.

## How a UDP exchange works

The diagram below shows a single request and response. Each arrow is one independent datagram.

```mermaid
sequenceDiagram
  participant C as Client application
  participant U1 as Client UDP
  participant N as IP network
  participant U2 as Server UDP
  participant S as Server application
  C->>U1: Send message with destination port
  U1->>N: Build UDP header, pass to IP
  N->>U2: Deliver datagram by destination port
  U2->>S: Return data with source port and address
  S->>U2: Send reply to source port
  U2->>N: Build new UDP datagram
  N->>U1: Deliver reply
  U1->>C: Return data with source port and address
```

Notice that nothing in the diagram records a connection. The server can reply because the request carried a Source Port. If the client had set that field to zero, the reply path would depend on information from a higher layer.

## Practical observation

The commands below are for an authorized local lab. They show the header fields described in the RFC.

```bash
# Capture a single UDP datagram with full detail
sudo tcpdump -i eth0 -c 1 -vv udp

# Show DNS queries, which normally use UDP
sudo tcpdump -i eth0 -nn 'udp port 53'

# Send one synthetic UDP datagram to a local listener
printf 'test' | nc -u -w 1 127.0.0.1 9001
```

The `-vv` flag makes tcpdecode ports, length, and checksum. The second filter isolates DNS traffic and shows why request and response pattern fits UDP. The third command sends one datagram to a listener you start yourself with `nc -ul 9001`.

Useful Wireshark filters include `udp.length < 8` for malformed lengths and `udp.checksum == 0x0000` for datagrams without a checksum. These are listed in `15-References-and-Resources/Cheat-Sheets/Wireshark-Filters-Cheat-Sheet.md`.

## Design tradeoffs and historical context

RFC 768 was published in August 1980, one month before the TCP specification in [[RFC-793-TCP]]. The two documents were written by the same editor, Jon Postel, and they represent two answers to the same question: how should a transport layer sit above IP? TCP chose to add a full set of services. UDP chose to add almost none.

That choice was not an accident of timing. Some applications want a request and response exchange where the cost of setting up a connection is larger than the data itself. A name lookup fits that pattern. So does a simple network management query. If the request is lost, the application can simply try again, and it may decide that retrying is better than paying for connection state.

The document refers to earlier work by name. It cites an Internet Name Server memo and a Trivial File Transfer protocol memo, both from 1979 and 1980. Those references show that UDP was created for concrete applications, not as an abstract exercise. The protocol number 17 and the eight-byte header have remained stable for decades, which is a strong sign that the minimal design was well chosen.

One tradeoff is worth stating plainly. Because UDP has no connection state, it cannot tell whether a datagram is part of an ongoing conversation. All correlation must be done by the application using ports, identifiers, or sequence numbers inside the payload. That is why protocols built on UDP, such as DNS and QUIC, define their own transaction identifiers.

## Checksum offload and verification

Modern network interfaces often perform checksum calculation in hardware. When a capture tool shows an incorrect or zero UDP checksum on a local host, the cause may be offloading rather than a real defect. The packet on the wire is correct, but the copy captured in software has not yet had the checksum filled in.

This matters when validating lab results. If a captured datagram appears to have a bad checksum, compare captures taken on a different host or disable offload temporarily in the test environment. Do not conclude that RFC 768 is violated based on a single local capture. This topic is a practical extension of the checksum rules in this note, not a change to the RFC itself.

## Security considerations

UDP's simplicity has direct security consequences:

- There is no handshake, so an attacker can send datagrams without establishing state.
- There is no built-in acknowledgment, so spoofing a source address is straightforward.
- Amplification attacks exploit protocols where a small request produces a large response.
- Without a checksum, corruption or misrouting may go unnoticed by this layer.

Because of these properties, many UDP-based protocols add their own security. DNSSEC protects DNS data, DTLS protects datagram streams, and QUIC builds confidentiality and integrity into a UDP-based transport. Study these in `03-Network-Security/` and `07-Web-Security/` using only isolated labs.

## Relationship to other RFCs

RFC 768 is updated by RFC 9868. It relies on [[RFC-791-IP]] underneath, and it shares the pseudo-header checksum idea with [[RFC-793-TCP]]. DNS, named in the original text as the Internet Name Server, is specified in [[RFC-1035-DNS]]. HTTP/3 in [[RFC-9114-HTTP-3]] runs over QUIC, which is a modern UDP-based transport.

For metadata lookup and relationship checks, see [[Parse-RFC-Metadata]]. For the library index, see [[RFC-Index]] and [[IETF-RFC-Documentation]].

## Limitations and common misconceptions

- UDP does not guarantee delivery, and it does not detect duplicates. The text says so explicitly.
- UDP is not "unreliable TCP." It is a different service with different design goals.
- A zero checksum is a legal encoding that means no checksum was generated.
- The four-field header has no room for options. Extensions must be handled by higher layers.

## Related vault notes

- `01-Networking-Fundamentals/`: ports, datagram services, and the transport layer overview.
- `03-Network-Security/`: amplification, spoofing, and UDP-based protocol defenses.
- `15-References-and-Resources/Cheat-Sheets/TCP-IP-Cheat-Sheet.md`: capture and inspection commands.

## References

- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768) — RFC Editor, 28 August 1980. Accessed 2026-11-27.
- [RFC 768 info page](https://www.rfc-editor.org/info/rfc768) — RFC Editor, status and update information. Accessed 2026-11-27.
- [RFC Editor home](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
