---
title: "RFC 793 — Transmission Control Protocol (TCP)"
module: References and Resources
category: Documentation
resource_type: rfc
difficulty: beginner
status: OUTDATED
last_verified: 2026-11-27
tags:
  - rfc
  - tcp
  - transport-layer
  - internet-standard
  - obsolete
url: https://www.rfc-editor.org/rfc/rfc793
related_modules:
  - 01-Networking-Fundamentals
  - 03-Network-Security
---

# RFC 793 — Transmission Control Protocol (TCP)

> [!info]+ Key idea
>
> RFC 793 defines TCP, the connection-oriented transport that turns an unreliable datagram service into a reliable byte stream. It is an Internet Standard that has been obsoleted by RFC 9293, so read it as the historical foundation of TCP behavior.

## Verified identification

The metadata below was verified from the RFC Editor info page and the RFC text on 2026-11-27.

| Field | Verified value |
|---|---|
| RFC number | 793 |
| Exact title | Transmission Control Protocol |
| Publication date | September 1981 |
| Author | J. Postel |
| Standardization status | Internet Standard |
| Obsoleted by | RFC 9293 |
| Updated by | RFC 1122, RFC 3168, RFC 6093, RFC 6528 |
| Obsoletes or replaces | Replaces RFC 761 and IENs 129, 124, 112, 81, 55, 44, 40, 27, 21, 5 |
| Official text | https://www.rfc-editor.org/rfc/rfc793 |
| Official info page | https://www.rfc-editor.org/info/rfc793 |

> [!warning]+ Status matters
>
> The RFC Editor marks RFC 793 as obsolete and points to RFC 9293 as its replacement. It remains an Internet Standard in historical terms, and its mechanisms are still taught, but new implementations should consult RFC 9293 together with the updating RFCs listed above. Never cite RFC 793 alone as the current TCP specification.

## Why TCP was written

TCP assumes it can obtain a simple, potentially unreliable datagram service from the layer below. That layer is [[RFC-791-IP]]. On top of it, TCP must recover from data that is damaged, lost, duplicated, or delivered out of order. It does this by assigning a sequence number to each octet, requiring a positive acknowledgment, retransmitting after a timeout, and using a checksum.

The document is explicit about its goals. It is meant to be a highly reliable host-to-host protocol for packet-switched networks and for interconnected systems of such networks. It was designed during a period when communication links could be unstable, so robustness appears throughout the text, including the famous robustness principle: be conservative in what you send and liberal in what you accept.

Two design ideas shaped later networking. First, TCP is a stream protocol, not a message protocol. It delivers a continuous stream of octets in each direction. Second, it uses ports to let many processes on one host communicate at the same time. A socket combines an internet address and a port, and a pair of sockets identifies a connection uniquely.

## The service TCP provides

The document groups TCP functions into six areas:

- Basic data transfer: data is packaged into segments, and a push function tells TCP to send all unsent data promptly.
- Reliability: sequence numbers, acknowledgments, retransmission timers, and checksums recover from errors.
- Flow control: the receiver returns a window that states how many octets it is willing to accept.
- Multiplexing: ports allow many processes to share one host's network connection.
- Connections: state is initialized before data transfer and released afterward.
- Precedence and security: TCP can mark segments using IP type of service and security options.

An acknowledgment does not guarantee delivery to the end user. It only means the receiving TCP has taken responsibility for the data. That distinction is important when reasoning about application-level delivery guarantees.

## The TCP header

A TCP segment is carried inside an IP datagram. The base header is 20 bytes, extendable by options.

| Field | Size | Purpose |
|---|---|---|
| Source Port | 16 bits | Identifies the sending process. |
| Destination Port | 16 bits | Identifies the receiving process. |
| Sequence Number | 32 bits | Sequence number of the first data octet. With SYN set, it is the initial sequence number. |
| Acknowledgment Number | 32 bits | Next sequence number expected in the reverse direction, when ACK is set. |
| Data Offset | 4 bits | Header length in 32-bit words. Shows where data begins. |
| Reserved | 6 bits | Must be zero. |
| Control bits | 6 bits | URG, ACK, PSH, RST, SYN, FIN. |
| Window | 16 bits | Number of octets the sender is willing to accept after the acknowledgment number. |
| Checksum | 16 bits | Covers header, data, and a conceptual pseudo-header. |
| Urgent Pointer | 16 bits | Offset from the sequence number to the octet after urgent data. |
| Options | Variable | Includes End of Option List, No Operation, and Maximum Segment Size. |
| Padding | Variable | Aligns the header to a 32-bit boundary. |

The pseudo-header is a conceptual structure that is not transmitted. It contains the source address, destination address, protocol number, and TCP length. Including it in the checksum protects against misrouted segments. The same idea appears in [[RFC-768-UDP]].

## Connection establishment

RFC 793 describes the three-way handshake. Two TCPs exchange SYN and ACK control flags to synchronize sequence numbers in both directions. The connection becomes established only when sequence numbers have been synchronized in both directions.

```mermaid
sequenceDiagram
  participant C as Client TCP
  participant S as Server TCP
  C->>S: SYN with ISN = x
  S->>C: SYN with ISN = y, ACK = x+1
  C->>S: ACK = y+1
  Note over C,S: Both sides now have synchronized sequence numbers
```

The diagram uses sequence numbers x and y as placeholders for the initial sequence numbers. The acknowledgment number is always one greater than the last sequence number received, because SYN consumes one sequence number. A common beginner error is to acknowledge the SYN value itself rather than SYN plus one.

The document also allows two processes to issue active OPENs at the same time. This simultaneous open is handled correctly by the state machine. It is rarely seen in modern applications but demonstrates that the protocol was designed for distributed systems with no central coordinator.

## Connection state machine

A connection moves through a set of named states. The main path is:

- LISTEN: waiting for a connection request.
- SYN-SENT: waiting for a matching request after sending one.
- SYN-RECEIVED: waiting for confirmation after sending and receiving a request.
- ESTABLISHED: the normal data transfer state.
- FIN-WAIT-1, FIN-WAIT-2, CLOSE-WAIT, CLOSING, LAST-ACK: termination states.
- TIME-WAIT: waiting long enough to be sure the peer received the final acknowledgment.
- CLOSED: no connection state at all, sometimes called a fictional state.

Each state is stored in a Transmission Control Block, abbreviated TCB. The TCB holds sockets, sequence variables, window sizes, pointers to buffers, and the retransmission queue. The appendix of RFC 793 lists the send and receive sequence variables such as SND.UNA, SND.NXT, RCV.NXT, and RCV.WND.

> [!note]+ Why TIME-WAIT exists
>
> TIME-WAIT lets the side that closed first wait for any delayed packets from the peer to expire. It also guarantees that the final ACK has time to arrive. Students often treat TIME-WAIT as a bug because many sockets can accumulate in that state, but it is a required part of reliable closure.

## Reliability and flow control

Reliability comes from three mechanisms working together. Sequence numbers let the receiver order segments and discard duplicates. Acknowledgments tell the sender what arrived. A retransmission timer resends unacknowledged data.

Flow control is a separate job. The receiver advertises a window in every segment. The sender may transmit only the number of octets allowed by that window. This prevents a fast sender from overwhelming a slow receiver. Congestion control, which protects the network rather than the receiver, is not in RFC 793. It was added later in RFC 1122 and other documents.

## Practical observation

The commands below assume an authorized lab host. They show how to generate and inspect TCP behavior described in the RFC.

```bash
# Capture the three-way handshake on port 443
sudo tcpdump -i eth0 -nn 'tcp port 443 and tcp[tcpflags] & tcp-syn != 0'

# Show TCP state transitions for a local socket
ss -tan state established

# Test a local listener without contacting an external system
nc -lvnp 9001
```

The first filter selects packets with the SYN flag set. The second command lists sockets in the ESTABLISHED state, using the same vocabulary as RFC 793. The third starts a listener on a high local port for a controlled experiment.

In Wireshark, useful display filters include `tcp.flags.syn == 1`, `tcp.flags.reset == 1`, and `tcp.analysis.retransmission`. These appear in `15-References-and-Resources/Cheat-Sheets/Wireshark-Filters-Cheat-Sheet.md`.

## Segments, push, and urgent data

Applications hand bytes to TCP, not discrete messages. TCP collects those bytes and sends them in segments at its own convenience. The push function is the one mechanism an application can use to require that all data submitted so far is transmitted promptly. When the receiving TCP sees the PSH control bit, it must pass buffered data to the receiving process without waiting for more data. The push function does not create record boundaries, and there is no guaranteed relationship between push calls and segment boundaries. A single segment may contain data from several SEND calls, or only part of one call.

Urgent data is another frequently misunderstood feature. The URG control bit makes the Urgent Pointer significant. That pointer is a positive offset from the sequence number in the segment and points to the octet following the urgent data. RFC 793 deliberately does not define what the receiving application does with the notification. Most modern applications avoid the feature, and later security guidance recommends filtering it at network boundaries because it can be used to evade inspection.

The Maximum Segment Size option is sent only in the initial connection request, that is, in segments with SYN set. It states the maximum receive segment size of the sender, not the maximum segment size the sender will transmit. Confusing the two directions is a common error when reading packet captures.

## Reading the state machine as a learner

The event processing section of RFC 793 is long because it defines what a TCP must do for every combination of state and event. A beginner does not need to memorize it. Instead, follow three exercises:

1. Trace an active open from CLOSED through SYN-SENT to ESTABLISHED, naming the control bits in each segment.
2. Trace a clean close from ESTABLISHED through FIN-WAIT-1 and FIN-WAIT-2 to TIME-WAIT and CLOSED.
3. Find the entries where an incoming RST deletes the TCB, and note how that differs from a graceful FIN exchange.

These exercises build the mental model needed for `01-Networking-Fundamentals/` and for interpreting connection resets during incident response. The RFC warns that its state diagram is a summary and must not be treated as the complete specification. The prose in section 3.9 is the authoritative part for event handling.

## Security considerations

RFC 793 predates widespread adversarial network traffic. Several behaviors became security topics later:

- Predictable initial sequence numbers allowed spoofing and session hijacking. Later RFCs changed the requirements.
- RST spoofing could tear down connections when no authentication existed.
- SYN flooding exploits the resources allocated during the SYN-RECEIVED state.
- The robustness principle, while useful for interoperability, can make implementations tolerant of malformed traffic.

Defenses belong in `03-Network-Security/` and must be practiced only in isolated labs. When reading modern material on TCP security, check which RFC it cites. A claim attributed only to RFC 793 may describe behavior that later documents changed.

## Relationship to other RFCs

RFC 793 replaces RFC 761. It is obsoleted by RFC 9293. RFC 1122, RFC 3168, RFC 6093, and RFC 6528 update it. RFC 3168 adds Explicit Congestion Notification. RFC 6528 updates initial sequence number generation, which directly addresses the spoofing concern above.

Within this vault, compare [[RFC-791-IP]] for the layer below and [[RFC-768-UDP]] for the alternative transport. The metadata workflow in [[Parse-RFC-Metadata]] shows how the obsoleted-by relationship was discovered from the RFC Editor. The general index is [[RFC-Index]].

## Limitations and common misconceptions

- RFC 793 does not define congestion control. Do not attribute TCP congestion avoidance to this document.
- It describes a stream, so application message boundaries are not preserved.
- It is obsolete. RFC 9293 is the consolidated modern specification.
- Maximum Segment Size appears as an option, but Path MTU Discovery comes from later work.

## Related vault notes

- `01-Networking-Fundamentals/`: three-way handshake, sliding windows, and port concepts.
- `03-Network-Security/`: SYN flooding, spoofing, and TCP state abuse.
- `15-References-and-Resources/Cheat-Sheets/TCP-IP-Cheat-Sheet.md`: command and flag reference.

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — RFC Editor, September 1981. Accessed 2026-11-27.
- [RFC 793 info page](https://www.rfc-editor.org/info/rfc793) — RFC Editor, status and obsoleted-by information. Accessed 2026-11-27.
- [RFC 9293 info page](https://www.rfc-editor.org/info/rfc9293) — RFC Editor, current TCP specification. Accessed 2026-11-27.
