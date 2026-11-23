---
title: TCP Three-Way Handshake
aliases:
  - Three-Way Handshake
  - TCP SYN SYN-ACK ACK
tags:
  - networking
  - transport-layer
  - tcp
  - connection-establishment
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# TCP Three-Way Handshake

> [!info]+ Key idea
>
> The three-way handshake is the three-packet exchange (SYN, SYN-ACK, ACK) that a TCP client and server use to open a connection. It lets both sides agree on initial sequence numbers and parameters before any application data flows, and it is the foundation of TCP reliability.

## Introduction: why a handshake is needed

[[TCP]] is connection-oriented, which means both endpoints keep state about the conversation. Before data can flow, each side must be sure the other is reachable and must learn the other side's initial sequence number (ISN), the starting value used to number the bytes of the stream. Sequence numbers are what make retransmission, ordering, and duplicate detection possible (see [[TCP-Retransmission]]).

A one-packet "hello" is not enough. The client needs to know the server received its request, and the server needs to know the client received its reply. A two-packet exchange still leaves the server unsure whether the client got its ISN. Three packets are the minimum in which both sides confirm that the other has heard them and agreed to the connection. This is the classic "two generals problem" reduced to a practical protocol.

The handshake is defined in RFC 793 and refined by RFC 1122.

## The three messages

Assume a client wants to connect to a server on port 80 (see [[HTTP]]). In the description below, `seq` is the sequence number field and `ack` is the acknowledgment number field of the TCP header (see [[TCP]] for the full header table).

1. SYN: The client sends a segment with the SYN (synchronize) flag set and a randomly chosen initial sequence number, `seq = x`. It does not yet carry application data. The client enters the SYN-SENT state.
2. SYN-ACK: The server receives the SYN, allocates connection state, and replies with both SYN and ACK flags set. It chooses its own initial sequence number `seq = y` and sets `ack = x + 1`, meaning "I received your SYN and expect byte x+1 next." The server enters the SYN-RECEIVED state.
3. ACK: The client receives the SYN-ACK and sends a final segment with the ACK flag set, `seq = x + 1` and `ack = y + 1`, confirming it received the server's SYN. The client enters ESTABLISHED. When the server receives this ACK, it also enters ESTABLISHED.

The `+1` appears because a SYN occupies one sequence number even though it carries no data. Acknowledging `x + 1` means "I have consumed your SYN, send me the first real byte."

Only after step 3 can either side send application data. Some implementations allow data in the third packet (a feature called TCP Fast Open, RFC 7413), but the standard exchange is data-free until the handshake completes.

## Sequence diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C: CLOSED → SYN-SENT
    C->>S: 1. SYN (seq=x, ISN client)
    Note over S: SYN-RECEIVED (state allocated)
    S->>C: 2. SYN-ACK (seq=y, ack=x+1)
    Note over C: ESTABLISHED
    C->>S: 3. ACK (seq=x+1, ack=y+1)
    Note over S: ESTABLISHED
    Note over C,S: Data can now flow in both directions
```

The arrows correspond exactly to the numbered steps above. The notes show the TCP state transitions that happen at each point. Notice that the client considers the connection established after sending packet 3, while the server does so only after receiving it.

## What else is negotiated

The handshake is also when TCP options are exchanged, because options can only be sent in a SYN or SYN-ACK:

- Maximum Segment Size (MSS): each side announces the largest data chunk it is willing to receive, usually the interface MTU minus the IP and TCP headers (for Ethernet, 1460 bytes). A smaller MSS avoids IP fragmentation.
- Window scaling (RFC 7323): a scale factor that multiplies the 16-bit window field, allowing large receive windows on high-bandwidth links. See [[TCP-Flow-Control]].
- Selective Acknowledgment permitted (RFC 2018): permission to use SACK for reporting received blocks. See [[TCP-Retransmission]].
- Timestamps (RFC 7323): used for precise round-trip time measurement and sequence-number wrap protection.
- TCP Fast Open cookie (RFC 7413): allows data in the handshake on subsequent connections.

This is why the handshake cannot simply be removed: it is the only chance to agree on these parameters.

## State transitions

TCP defines a small state machine for connection setup. The relevant states are shown below (the full machine, including close states, is in [[TCP-Connection-Termination]]).

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> SYN_SENT: application calls connect() / send SYN
    SYN_SENT --> ESTABLISHED: receive SYN-ACK / send ACK
    SYN_SENT --> CLOSED: receive RST or timeout
    CLOSED --> LISTEN: application calls listen() (server)
    LISTEN --> SYN_RECEIVED: receive SYN / send SYN-ACK
    SYN_RECEIVED --> ESTABLISHED: receive ACK
    SYN_RECEIVED --> CLOSED: receive RST or timeout
```

The client path is CLOSED → SYN-SENT → ESTABLISHED. The server path is CLOSED → LISTEN → SYN-RECEIVED → ESTABLISHED. If a step fails (no reply, or a RST), the connection returns to CLOSED.

## Security: SYN flood and SYN cookies

### SYN flood

The handshake allocates state on the server at the moment it receives the SYN, before the connection is confirmed. An attacker can exploit this. In a SYN flood (a denial-of-service attack), the attacker sends a flood of SYN packets, often with forged source addresses, and never sends the final ACK. The server fills its half-open connection queue with entries in SYN-RECEIVED, waiting for ACKs that will never come. Legitimate connection requests are then dropped.

Defenses include:

- SYN cookies (RFC 4987): when the queue is full, the server does not allocate state. Instead it encodes the connection information (including a secret and the client's sequence number) into the initial sequence number of its SYN-ACK. When the final ACK arrives, the server can reconstruct the state from the acknowledgment number and establish the connection. No memory is consumed by half-open entries.
- Increasing the backlog queue and reducing the SYN-RECEIVED timeout, which buys time but does not solve the problem.
- SYN proxying (a firewall completes the handshake on behalf of the server and only passes validated connections through).
- Rate limiting incoming SYNs and filtering spoofed source addresses (ingress filtering, BCP 38).

> [!warning]+ Lab boundary
>
> A SYN flood is an attack. Only generate one in an isolated lab against machines you own, and keep the rate low enough not to damage your own equipment. Never send spoofed traffic over a network you do not control.

### Initial sequence number predictability

If an attacker can predict the ISN, they can forge the final ACK and spoof a connection, or inject data into an existing one. Early implementations used time-based ISNs that were easy to guess. Modern systems use randomized ISNs (RFC 6528), which makes blind spoofing infeasible. [[TLS]] adds protection against on-path injection.

## Inspecting the handshake in Wireshark

Wireshark identifies the flags clearly in the Info column. Useful display filters:

```text
tcp.flags.syn == 1
tcp.flags.syn == 1 && tcp.flags.ack == 0
tcp.flags.syn == 1 && tcp.flags.ack == 1
tcp.flags.ack == 1 && tcp.len == 0
tcp.flags.reset == 1
tcp.connection.syn
tcp.connection.synack
```

The first filter shows all SYNs; adding `ack == 0` isolates the client's first packet and `ack == 1` isolates the server's SYN-ACK. To follow a single handshake, right-click a SYN and choose "Follow > TCP Stream", or use the "Statistics > Flow Graph" view.

A healthy capture shows exactly three packets before data: SYN, SYN-ACK, ACK. If you see repeated SYNs with no reply, the server may be down or filtering. If you see SYN-ACKs followed by RSTs, the client may have received a response to a connection it never opened (a sign of scanning or spoofing). Many SYNs from many sources with no completions can indicate a SYN flood. See [[TCP-Retransmission]] for handshake retransmission behavior and the lab [[Analyzing-TCP-Three-Way-Handshake]].

## Advantages and limitations

The handshake gives both sides synchronized sequence numbers, parameter negotiation, and mutual confirmation of reachability. Its costs are one full round-trip time of latency before data can be sent, three extra packets, and the server state allocation that enables SYN flooding. TCP Fast Open and QUIC's 1-RTT/0-RTT handshakes address the latency issue; SYN cookies and SYN proxies address the state issue.

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 7323: TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323)
- [RFC 4987: TCP SYN Flooding Attacks and Common Mitigations](https://www.rfc-editor.org/rfc/rfc4987)
- [RFC 6528: Defending against Sequence Number Attacks](https://www.rfc-editor.org/rfc/rfc6528)
- [Wireshark: TCP display filters](https://www.wireshark.org/docs/dfref/t/tcp.html)
