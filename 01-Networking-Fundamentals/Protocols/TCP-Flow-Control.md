---
title: TCP Flow Control
aliases:
  - TCP Sliding Window
  - Receiver Window
tags:
  - networking
  - transport-layer
  - tcp
  - flow-control
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# TCP Flow Control

> [!info]+ Key idea
>
> TCP flow control protects the receiver: it lets the receiving application tell the sender how much data it can accept, using a sliding advertised window. It is a end-to-end, receiver-driven mechanism, and it is different from congestion control, which protects the network.

## Introduction: the fast sender and slow receiver problem

Imagine a powerful server sending a large file to a small phone. The server can transmit data far faster than the phone's application can read it from its receive buffer. Without a brake, the phone's buffer fills, the operating system must drop incoming segments, and the server wastes bandwidth retransmitting data that the phone had no room to store.

Flow control is the brake. It is a mechanism by which the receiver controls the rate of the sender so that the sender never overwhelms the receiver's buffer. TCP implements flow control with the advertised window (also called the receiver window, or rwnd) carried in every TCP segment. It is defined in RFC 793, with the important window scaling extension in RFC 7323.

> [!note]+ Flow control vs congestion control
>
> Flow control is about the receiver's capacity. Congestion control is about the network's capacity (routers and links). Both use windows, but they solve different problems. Congestion control is covered in [[TCP-Congestion-Control]].

## The advertised window and the sliding window

Every TCP header contains a 16-bit Window field (see [[TCP]]). This is the advertised window: the number of bytes of data the receiver is currently willing to accept, starting from the acknowledgment number in the same segment. It is a moving promise: as the application reads data from the buffer, free space grows and the receiver advertises a larger window in its next ACK.

The sender tracks a send window, which is the range of sequence numbers it is allowed to have outstanding (sent but not yet acknowledged). The window has three conceptual parts:

- Bytes already sent and acknowledged (outside the window, on the left).
- Bytes sent but not yet acknowledged (inside the window).
- Bytes not yet sent but allowed to be sent (inside the window).
- Bytes beyond the window that the sender must not send yet (on the right).

As acknowledgments arrive, the window slides forward to the right. This is why it is called a sliding window.

```mermaid
flowchart LR
    A["Sent and ACKed"] --> B["Sent, unACKed"]
    B --> C["Allowed to send now"]
    C --> D["Not allowed (beyond window)"]
    B -.->|ACK advances left edge| C
    C -.->|Window update advances right edge| D
```

The left edge of the window moves when the receiver acknowledges data. The right edge moves when the receiver advertises a larger window. The window size is the distance between them.

## Worked example

Suppose the receiver advertises a window of 3000 bytes and acknowledges up to sequence number 1000. The sender may send bytes 1000 through 3999. It sends 3000 bytes and then stops, even if it has more data, because the window is full. When the receiving application reads 2000 bytes, the receiver sends an ACK with an advertised window of 2000, allowing the sender to transmit bytes 4000 through 5999. If the application reads nothing, the advertised window stays at zero and the sender must stop.

This is the essential behavior: the sender can transmit at most the advertised window worth of unacknowledged data at any moment.

## Window scaling (RFC 7323)

The original Window field is 16 bits, so it can advertise at most 65,535 bytes. On a high-bandwidth, high-latency link, that is too small. The bandwidth-delay product (BDP) is the amount of data that can be in flight to keep the pipe full: BDP = bandwidth × round-trip time. On a 1 Gbps link with a 100 ms round trip, the BDP is about 12.5 MB, far more than 65,535 bytes. Without a bigger window, the sender would stop and wait for ACKs constantly, and throughput would be capped.

Window scaling solves this by agreeing, during the three-way handshake ([[TCP-Three-Way-Handshake]]), on a scale factor from 0 to 14. The real window is the 16-bit field value shifted left by the scale factor (multiplied by 2^scale). A factor of 14 allows windows up to roughly 1 GB. Both sides include the Window Scale option in their SYN segments; the option can only appear in a SYN, which is why it must be negotiated at setup.

> [!note]+ Why 14 and not bigger
>
> RFC 7323 limits the scale factor to 14 because sequence numbers are 32 bits and very large windows create ambiguity about which sequence number a segment belongs to. Timestamps (also from RFC 7323) provide additional protection against wrapped sequence numbers, called PAWS (Protection Against Wrapped Sequences).

## Zero window and the persist timer

If the receiving application stops reading, the buffer fills and the receiver advertises a window of zero. The sender must stop sending data. The problem is that the receiver's window update (a segment saying "window is now open") could be lost. Because the sender has no data to send, it gets no ACKs, so it would never learn that the window reopened, and the connection would deadlock.

TCP solves this with the persist timer. When the sender is window-blocked, it starts a timer and periodically sends a zero-window probe: a one-byte segment (or an old sequence number) that forces the receiver to send an ACK containing its current window. When a nonzero window is advertised, data flows again.

In Wireshark these probes appear as "ZeroWindowProbe" and "ZeroWindowProbeAck" and can be filtered with `tcp.analysis.zero_window` and `tcp.analysis.zero_window_probe`.

## Silly window syndrome

Silly window syndrome (SWS) is a performance problem in which the receiver advertises many tiny window increments, or the sender transmits many tiny data segments, causing extremely inefficient use of the network (lots of headers, little data). A classic cause is a receiver that advertises a window of one byte each time its application reads one byte, or a sender that immediately sends each byte an application writes.

The standard fixes are:

- Receiver-side: do not advertise small increases. Wait until a meaningful amount of buffer space is free, typically one Maximum Segment Size (MSS) or half the receive buffer, before sending a window update. RFC 1122 recommends this rule.
- Sender-side: use Nagle's algorithm (RFC 896), which collects small outgoing writes and sends them together, releasing them when an acknowledgment arrives or a full segment is accumulated. Nagle's algorithm interacts with delayed ACKs, which is why some low-latency applications disable it with the TCP_NODELAY socket option.

## Flow control vs congestion control

| Aspect | Flow control | Congestion control |
|---|---|---|
| Protects | The receiving host's buffer | The network (routers and links) |
| Controlled by | The receiver, via the advertised window | The sender, via the congestion window (cwnd) |
| Signal | Window field in TCP headers | Packet loss and delay (or ECN) |
| Scope | End-to-end between two endpoints | Across the whole path |
| Key RFCs | RFC 793, RFC 7323 | RFC 5681, RFC 6582, RFC 8312 |
| Failure mode if absent | Receiver buffer overflow, dropped data | Router queue overflow, network collapse |

The sender's effective send window is the minimum of the receiver's advertised window (rwnd) and the sender's congestion window (cwnd): `send window = min(rwnd, cwnd)`. Flow control and congestion control work together but independently.

## Real-world use cases

- Streaming video: a player buffers data; when the buffer is full, the advertised window shrinks and the server slows down.
- File transfers over long-distance links: window scaling is essential to achieve high throughput, because the bandwidth-delay product is large.
- Embedded devices and phones: small buffers make careful flow control important.
- Tuning: administrators adjust socket buffer sizes on high-speed links so the receiver can advertise a window large enough to fill the pipe.

## Security and performance implications

- A malicious receiver can advertise a very small window to stall a connection, though this mostly hurts itself. More interesting is advertising a large window to encourage a sender to send quickly, then dropping data, which can be used to waste the sender's resources.
- Window manipulation can be used in TCP injection or spoofing attacks if an on-path attacker modifies the window field; encryption with [[TLS]] prevents modification but not the observation of TCP headers (an on-path observer can still read the window field).
- Zero-window and persist-timer behavior can be triggered by a busy or stalled application; recognizing these states in Wireshark helps distinguish a network fault from an application fault.
- Misconfigured scaling (a middlebox that strips the Window Scale option) is a known cause of poor throughput on long-distance links.

## Inspecting flow control in Wireshark

```text
tcp.window_size
tcp.window_size_value
tcp.options.wscale.shift
tcp.analysis.zero_window
tcp.analysis.zero_window_probe
tcp.analysis.retransmission
```

In the packet detail pane, expand "Transmission Control Protocol" to see the Window field value and, during the handshake, the Window scale option. Wireshark also displays a calculated "Calculated window size" that applies the scale factor. Use "Statistics > TCP Stream Graphs > Window Scaling" to visualize the advertised window over time, which makes a stalled receiver or a tiny-window problem obvious. See [[TCP-Retransmission]] for how loss is detected when a window is large.

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [RFC 7323: TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323)
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 896: Congestion Control in IP/TCP Internetworks (Nagle's algorithm)](https://www.rfc-editor.org/rfc/rfc896)
- [RFC 9293: Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
- [Wireshark: TCP display filters](https://www.wireshark.org/docs/dfref/t/tcp.html)
