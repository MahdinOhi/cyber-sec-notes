---
title: TCP Retransmission
aliases:
  - TCP Retransmissions
  - TCP RTO
tags:
  - networking
  - transport-layer
  - tcp
  - reliability
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# TCP Retransmission

> [!info]+ Key idea
>
> TCP provides reliable delivery by retransmitting data that was lost. It detects loss through retransmission timeouts and duplicate acknowledgments, estimates the right timeout from measured round-trip times, and uses selective acknowledgment to recover efficiently when several segments are missing.

## Introduction: how loss is detected

[[IP]] makes no delivery guarantees, and [[TCP]] sits on top of it. Segments can be dropped by overloaded routers, corrupted in transit, or delayed. TCP's answer is retransmission: keep a copy of sent data until it is acknowledged, and send it again if the acknowledgment does not arrive in time.

Three situations trigger retransmission:

1. A data segment is lost in the network. The receiver never sees it, so it cannot acknowledge it.
2. An acknowledgment is lost on the return path. The receiver got the data, but the sender never learns this and retransmits. The receiver detects the duplicate by sequence number and discards it.
3. A timer expires because the round trip took longer than expected, even though the segment or ACK is merely delayed rather than lost. This is why timeout estimation matters.

TCP must also avoid retransmitting too eagerly (which wastes bandwidth and worsens congestion) or too slowly (which leaves applications waiting). The retransmission timeout (RTO) is the central tuning parameter.

## RTT estimation and the retransmission timeout

The sender measures the round-trip time (RTT) of segments: the time from sending a segment to receiving its acknowledgment. Because RTT varies, TCP does not use a single measurement. It maintains smoothed statistics:

- SRTT (smoothed round-trip time): a weighted average of past RTT samples.
- RTTVAR (round-trip time variation): a measure of how much samples vary, similar to a running mean deviation.

The retransmission timeout is then computed as:

`RTO = SRTT + 4 × RTTVAR`

with a minimum value (commonly around 200 ms to 1 s depending on the implementation) and exponential backoff on repeated timeouts. The details are specified in RFC 6298.

### Jacobson/Karn algorithm

The original TCP timing algorithm is associated with Van Jacobson and Phil Karn. Two key ideas come from their work:

- Jacobson's algorithm uses the SRTT and variance calculation above, making RTO adapt to actual network conditions instead of being a fixed guess.
- Karn's algorithm addresses a subtle problem: when a segment is retransmitted, an ACK that arrives afterward could be acknowledging either the original or the retransmission. The RTT is ambiguous. Karn's rule says: do not update RTT estimates from retransmitted segments. Only use samples from segments sent exactly once. (An exception, RFC 6298's "Karn's algorithm with timestamp", uses TCP timestamps to disambiguate.)

This is why a TCP implementation that measures RTT carefully will ignore certain ACKs after loss; doing otherwise can make the RTO collapse to too small a value and cause a retransmission storm.

## The two loss-detection paths

TCP has two ways to decide that data was lost: a timeout and duplicate ACKs.

### Retransmission timeout (RTO)

When the RTO expires for the oldest unacknowledged segment, the sender retransmits it. After a timeout, TCP assumes the network is congested, so it also cuts its congestion window drastically (see [[TCP-Congestion-Control]]). It then applies exponential backoff: each successive timeout doubles the RTO (capped at a maximum, often around 60 seconds). This prevents a sender from hammering a congested or broken path.

### Fast retransmit and duplicate ACKs

A timeout is slow and disruptive. TCP has a faster signal based on duplicate ACKs.

When a segment is lost but later segments arrive, the receiver cannot acknowledge the later data out of order in a single cumulative ACK. Instead, it repeatedly sends an ACK for the last in-order byte it received. Each of these is a duplicate ACK. When the sender receives three duplicate ACKs, it concludes that a specific segment is missing and retransmits it immediately, without waiting for the RTO. This is fast retransmit.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: Segment 1 (seq=1)
    S->>R: Segment 2 (seq=1001) — LOST
    S->>R: Segment 3 (seq=2001)
    R->>S: ACK 1001 (duplicate 1)
    S->>R: Segment 4 (seq=3001)
    R->>S: ACK 1001 (duplicate 2)
    S->>R: Segment 5 (seq=4001)
    R->>S: ACK 1001 (duplicate 3)
    Note over S: 3 duplicate ACKs → fast retransmit
    S->>R: Retransmit Segment 2 (seq=1001)
    R->>S: ACK 5001 (cumulative, all data received)
```

The diagram shows the receiver repeatedly acknowledging byte 1001 (the byte after the data it has in order), even though it is receiving segments 3, 4, and 5. The three duplicate ACKs trigger the fast retransmit of segment 2. Once that arrives, the receiver can acknowledge everything through byte 5001 in one cumulative ACK. See [[TCP-Congestion-Control]] for the fast recovery behavior that follows.

## Selective acknowledgment (SACK, RFC 2018)

Cumulative ACKs have a weakness: if two or more segments are lost in one window, the sender learns only about the first gap. After retransmitting it, the sender may have to wait another round trip to discover the second gap. On high-bandwidth links, this is expensive.

Selective Acknowledgment (SACK, RFC 2018) lets the receiver report all the blocks of data it has received out of order. The SACK option contains one or more blocks, each given as a start and end sequence number. The sender can then retransmit only the genuinely missing segments, in one round trip.

SACK is negotiated during the three-way handshake using the SACK-permitted option (see [[TCP-Three-Way-Handshake]]). Both sides must support it. Related extensions include D-SACK (RFC 2883), which reports duplicate segments and helps detect spurious retransmissions.

> [!note]+ SACK vs cumulative ACK
>
> A cumulative ACK means "I have everything up to byte N." A SACK block means "I also have the block from byte A to byte B." SACK does not replace cumulative ACKs; it adds extra information to them.

## Wireshark signs of retransmission

Wireshark analyzes TCP streams and labels packets with expert information. Useful display filters:

```text
tcp.analysis.retransmission
tcp.analysis.fast_retransmission
tcp.analysis.spurious_retransmission
tcp.analysis.duplicate_ack
tcp.analysis.duplicate_ack_num >= 3
tcp.analysis.ack_rtt
tcp.options.sack
```

What to look for:

- Retransmitted segments have the same sequence number and length as an earlier segment; Wireshark prints "TCP Retransmission" in the Info column.
- Fast retransmissions appear shortly after three duplicate ACKs.
- Duplicate ACKs appear as repeated ACKs with the same acknowledgment number.
- SACK blocks are visible under the TCP options in the packet detail pane.
- The RTT graph ("Statistics > TCP Stream Graphs > RTT") shows latency spikes around loss events.

Common causes in a real capture include a overloaded router (genuine congestion loss), a wireless link with bit errors, a misconfigured link with a speed or duplex mismatch, or a receiver advertising a window that is too small (see [[TCP-Flow-Control]]).

```bash
# Linux: inspect TCP retransmission-related counters (run on your own machine)
netstat -s | grep -i retrans
# or
nstat -az | grep -i retrans
```

These commands read kernel statistics and are safe on any machine you own or administer.

## Security implications

- Retransmission behavior leaks information about the network path. An observer can infer loss rates, RTT, and congestion state, which can be used for fingerprinting or to time attacks.
- An on-path attacker can cause spurious retransmissions by dropping packets, lowering throughput (a denial-of-service technique). Alternatively, injecting forged ACKs can trick a sender into retransmitting or into inflating its congestion window.
- RTO prediction and ACK spoofing were historically used in session hijacking and spoofing attacks; randomized initial sequence numbers and [[TLS]] are the main defenses (see [[TCP]]).
- In congestion-sensitive environments, a malicious receiver can manipulate ACKs and SACK blocks to make a sender transmit more or less than it should. TCP-AO (RFC 5925) can authenticate segments where this matters.

> [!warning]+ Lab boundary
>
> experimenting with packet loss or traffic manipulation should be done only in an isolated lab using tools that affect your own machines, such as a local network emulator. Do not interfere with traffic on networks you do not own.

## Advantages and limitations

Retransmission makes TCP reliable over an unreliable IP network, adapts to changing RTT, and recovers quickly with duplicate ACKs and SACK. Its limitations are that it cannot distinguish congestion loss from other loss perfectly, timeouts are slow relative to modern link speeds, and retransmission adds traffic during exactly the periods when the network is already stressed.

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [RFC 6298: Computing TCP's Retransmission Timer](https://www.rfc-editor.org/rfc/rfc6298)
- [RFC 2018: TCP Selective Acknowledgment Options](https://www.rfc-editor.org/rfc/rfc2018)
- [RFC 6582: The NewReno Modification to TCP's Fast Recovery Algorithm](https://www.rfc-editor.org/rfc/rfc6582)
- [RFC 2883: An Extension to the Selective Acknowledgement (SACK) Option for TCP](https://www.rfc-editor.org/rfc/rfc2883)
- [RFC 5925: The TCP Authentication Option](https://www.rfc-editor.org/rfc/rfc5925)
- [Wireshark: TCP display filters](https://www.wireshark.org/docs/dfref/t/tcp.html)
