---
title: TCP Connection Termination
aliases:
  - TCP Four-Way Close
  - TCP FIN Handshake
tags:
  - networking
  - transport-layer
  - tcp
  - connection-teardown
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# TCP Connection Termination

> [!info]+ Key idea
>
> A TCP connection closes with a four-packet FIN/ACK exchange because each direction of the byte stream must be shut down independently. A RST closes a connection abruptly instead, and the TIME_WAIT state keeps a socket around briefly after a normal close to protect the network from stale packets.

## Introduction: why closing is not the reverse of opening

Opening a TCP connection takes three packets ([[TCP-Three-Way-Handshake]]). Closing normally takes four. The reason is that a TCP connection is two independent streams of bytes, one in each direction. Either side can stop sending at any time while it is still willing to receive. This is called a half-close.

Because each direction must be closed separately, a FIN (finish) from one side only says "I have no more data to send." It does not say "our connection is over." The other side may still have data to send back. The full close completes only when both sides have sent a FIN and both FINs have been acknowledged.

## The four-way close step by step

Assume the client initiates the close (the server can do so equally well).

1. The client sends a segment with the FIN flag set. Its sequence number is `seq = p`, one past the last byte of data it sent. The client enters FIN-WAIT-1.
2. The server receives the FIN, sends an ACK with `ack = p + 1`, and enters CLOSE-WAIT. The client, on receiving that ACK, enters FIN-WAIT-2.
3. When the server has finished sending its own remaining data, it sends its own FIN with `seq = q`. The server enters LAST-ACK.
4. The client receives the server's FIN and sends a final ACK with `ack = q + 1`. The client enters TIME-WAIT and waits a timeout before fully closing. The server, on receiving the ACK, moves directly to CLOSED.

The `+1` rule is the same as in the handshake: a FIN consumes one sequence number even though it carries no data.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: ESTABLISHED
    C->>S: 1. FIN (seq=p)
    Note over C: FIN-WAIT-1
    S->>C: 2. ACK (ack=p+1)
    Note over S: CLOSE-WAIT
    Note over C: FIN-WAIT-2
    S->>C: 3. FIN (seq=q)
    Note over S: LAST-ACK
    C->>S: 4. ACK (ack=q+1)
    Note over C: TIME-WAIT (wait 2MSL)
    Note over S: CLOSED
    Note over C: CLOSED after timeout
```

Notice the small gap between step 2 and step 3. During that gap, the server can still send data and the client must still receive it. That gap is the half-close.

## Half-close and one-way close

A half-close occurs when one side sends a FIN and the other acknowledges it but continues sending data. In programming terms, an application calls `shutdown()` with the "write" direction to signal "I am done sending, but I am still listening." This is useful in protocols where a client finishes a request and waits for a large reply, or in a remote terminal session where one side ends input but still wants output.

A one-way close is the same situation viewed from the other end: the side that received the FIN still treats its own sending direction as open. Only after it sends its own FIN does the close become complete.

> [!note]+ FIN vs the close() call
>
> Calling `close()` on a socket normally closes both directions, which the operating system implements by sending a FIN and discarding further incoming data (or sending a RST if unread data remains). Calling `shutdown(fd, SHUT_WR)` sends a FIN while keeping the read side open. This is the mechanism behind a deliberate half-close.

## RST: abrupt termination

Not every connection ends gracefully. The RST (reset) flag tells the receiver to discard the connection immediately:

- No four-packet exchange; the connection is torn down at once.
- Any buffered data is discarded, and the application is told the connection was reset.
- No TIME_WAIT is entered by the side sending the RST.

RST is generated in several situations: an application closes a socket with unread data outstanding, data arrives for a connection that does not exist (for example, a late packet after a close), a connection request targets a closed port, or a host restarts and forgets a connection. It is also the basis of RST injection attacks, discussed in [[TCP]].

A RST is not an acknowledgment of the data exchanged; it simply aborts. This is why applications treat a reset as an error rather than a normal end of data.

## TIME_WAIT and the 2MSL rule

After sending the final ACK in step 4, the client does not close immediately. It enters TIME-WAIT and waits for a duration of 2 times MSL (Maximum Segment Lifetime). MSL is the maximum time a segment is allowed to remain in the network before routers discard it; common values are 30, 60, or 120 seconds, so TIME-WAIT often lasts 60 to 240 seconds.

TIME_WAIT exists for two reasons:

1. Reliable delivery of the final ACK. If the client's final ACK is lost, the server will retransmit its FIN (step 3). Staying in TIME-WAIT lets the client answer that retransmitted FIN with a fresh ACK. If the client closed immediately, the retransmitted FIN would be answered with a RST and the server would think the connection failed.
2. Expiring old duplicate segments. During 2MSL, any delayed segments from the old connection have time to die in the network. This prevents them from being mistaken for segments of a new connection that reuses the same four-tuple (source IP, source port, destination IP, destination port).

The cost is that the socket pair cannot be reused during TIME-WAIT, which can matter on busy servers handling many short connections. The 2MSL wait is a deliberate correctness tradeoff, not a bug.

## Complete connection state diagram

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> LISTEN: listen() (server)
    CLOSED --> SYN_SENT: connect() / send SYN
    SYN_SENT --> ESTABLISHED: receive SYN-ACK
    LISTEN --> SYN_RECEIVED: receive SYN
    SYN_RECEIVED --> ESTABLISHED: receive ACK
    ESTABLISHED --> FIN_WAIT_1: send FIN (active close)
    ESTABLISHED --> CLOSE_WAIT: receive FIN (passive close)
    FIN_WAIT_1 --> FIN_WAIT_2: receive ACK of FIN
    FIN_WAIT_1 --> CLOSING: receive FIN before ACK
    FIN_WAIT_2 --> TIME_WAIT: receive FIN
    CLOSE_WAIT --> LAST_ACK: send FIN
    LAST_ACK --> CLOSED: receive ACK of FIN
    CLOSING --> TIME_WAIT: receive ACK of FIN
    TIME_WAIT --> CLOSED: 2MSL timeout
    ESTABLISHED --> CLOSED: receive RST or abort
```

The left branch (FIN-WAIT-1 → FIN-WAIT-2 → TIME-WAIT) is the side that closes first, called the active closer. The right branch (CLOSE-WAIT → LAST-ACK) is the passive closer. The CLOSING state handles the rare case where both sides send FINs at nearly the same time.

## Real-world use cases

- Web servers and browsers close connections after a response when keep-alive is not used, or after an idle timeout. Understanding FIN and TIME_WAIT helps diagnose "too many open files" or port exhaustion on busy servers.
- Databases and API clients use half-close when finishing a request.
- A RST appears when an application crashes, when a firewall rejects traffic, or when a port scan probes a closed port.
- Network address translation ([[NAT]]) devices rely on FIN/RST and timeouts to decide when to remove translation entries; abrupt closes can leave stale entries.

## Security implications

- RST injection: an attacker who can guess the four-tuple and a valid sequence number can send a forged RST to terminate a victim's connection, causing denial of service or forcing a protocol downgrade (see [[TCP]]). Encryption via [[TLS]] makes injected packets fail authentication.
- FIN scanning: an attacker sends a FIN to a port. A closed port replies with RST; an open port usually ignores it. This is a stealthier scan than SYN scanning because it may not be logged as a connection attempt.
- TIME_WAIT exhaustion and connection table exhaustion can be abused for denial of service. SYN cookies help with the setup side; rate limiting and socket tuning help on the established side.
- Firewalls and intrusion detection systems use RST packets to block unwanted connections, so an unexpected RST in a capture can be a policy decision rather than an attack.

## Inspecting termination in Wireshark

```text
tcp.flags.fin == 1
tcp.flags.reset == 1
tcp.flags.fin == 1 && tcp.flags.ack == 1
tcp.connection.fin
tcp.connection.rst
tcp.state
```

The Info column shows "FIN, ACK" and "RST" clearly. Follow a TCP stream and look at the last four packets to see the close. A normal close shows FIN, ACK, FIN, ACK. A single RST at the end indicates an abort.

To see TIME_WAIT from the operating system, use a socket inspection command in a lab:

```bash
# Linux: list TCP sockets and their states (lab or your own machine)
ss -tan state time-wait
# or, on older systems
netstat -tan | grep TIME_WAIT
```

These commands only read local socket state; they are safe to run on your own machine. A large number of TIME_WAIT sockets on a client that opens many short connections is normal, but it can consume ephemeral ports.

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 9293: Transmission Control Protocol (TCP) — obsoletes RFC 793](https://www.rfc-editor.org/rfc/rfc9293)
- [Wireshark: TCP display filters](https://www.wireshark.org/docs/dfref/t/tcp.html)
- [Linux man page: ss(8)](https://man7.org/linux/man-pages/man8/ss.8.html)
