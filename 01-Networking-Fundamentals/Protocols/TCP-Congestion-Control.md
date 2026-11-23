---
title: TCP Congestion Control
aliases:
  - Congestion Control
  - TCP cwnd
tags:
  - networking
  - transport-layer
  - tcp
  - performance
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# TCP Congestion Control

> [!info]+ Key idea
>
> TCP congestion control protects the network from being overloaded. Each sender keeps a congestion window (cwnd) that limits how much data it may have in flight, grows the window while the path seems healthy, and shrinks it sharply when loss signals that a router's queue is full.

## Introduction: why congestion happens

A network path has routers and switches with finite queues (buffers). When more data arrives at a router than can be forwarded on the outgoing link, the queue grows. If senders keep increasing their rates, the queue eventually fills and packets are dropped. This is congestion. It causes high delay, lost packets, and wasted bandwidth as retransmissions add even more traffic.

[[TCP-Flow-Control]] prevents a sender from overwhelming the receiver, but that is not enough: a fast sender and a fast receiver can still saturate the routers between them. Congestion control is the sender-side mechanism that prevents this. It is one of the reasons the Internet works at all; without it, the network suffers congestion collapse, a state where throughput collapses because most traffic is retransmissions.

The classic algorithm is described in RFC 5681 (TCP Congestion Control), with fast retransmit and fast recovery in RFC 6582 (NewReno), and modern algorithms such as CUBIC (RFC 8312) and BBR in widespread use.

## The congestion window

Each TCP sender maintains a congestion window, cwnd, in addition to the receiver's advertised window (rwnd) from [[TCP-Flow-Control]]. The amount of unacknowledged data the sender may have in flight is:

`flightsize <= min(rwnd, cwnd)`

cwnd is not transmitted in the header; it is a private variable in the sender. It changes according to feedback from the network:

- It grows when acknowledgments arrive, because ACKs prove the network is delivering data.
- It shrinks when loss is detected, because loss is treated as a sign of congestion.

The core principle is called additive increase, multiplicative decrease (AIMD): increase the window gradually, decrease it quickly on loss. This lets multiple flows converge on a fair share of the path capacity.

## Slow start, ssthresh, and congestion avoidance

Two variables drive the classic algorithm: cwnd and ssthresh (slow start threshold).

### Slow start

A new connection does not know how much capacity the path has, so it starts conservatively. cwnd begins at a small value (commonly 10 MSS on modern Linux, historically 1 MSS) and doubles roughly every round-trip time: for each ACK received, cwnd increases by 1 MSS. Because every acknowledged segment triggers an increase that enables more segments, growth is exponential.

The name is misleading: slow start is actually rapid growth compared with what follows, but it is slow compared with blasting data at full speed.

### Congestion avoidance

When cwnd reaches ssthresh, the sender switches from slow start to congestion avoidance. Now cwnd grows linearly: increase by roughly 1 MSS per round-trip time (implemented as adding MSS²/cwnd per ACK). This gentle probing reduces the chance of suddenly causing congestion.

### Reacting to loss

When loss is detected, TCP assumes congestion:

- ssthresh is set to roughly half of the current cwnd (or to flightsize/2).
- cwnd is reduced. With Reno-style recovery, cwnd is set to ssthresh and the sender enters fast recovery; with Tahoe-style behavior, cwnd resets to 1 MSS and slow start restarts.

This is the multiplicative decrease part.

```mermaid
graph LR
    A["Slow start<br/>cwnd doubles each RTT"] --> B{"cwnd >= ssthresh?"}
    B -- No --> A
    B -- Yes --> C["Congestion avoidance<br/>cwnd grows ~1 MSS per RTT"]
    C --> D{"Loss detected?"}
    D -- "Triple duplicate ACK" --> E["Fast retransmit + fast recovery<br/>ssthresh = cwnd/2"]
    D -- "RTO timeout" --> F["ssthresh = cwnd/2<br/>cwnd = 1 MSS"]
    E --> C
    F --> A
```

The diagram shows the cycle: exponential growth, linear growth, then a sharp cut on loss, after which growth resumes.

## cwnd growth chart

The chart below shows a typical cwnd evolution. The window climbs steeply in slow start, then more gently in congestion avoidance, drops sharply when loss occurs (at around RTT 8), and recovers.

```mermaid
graph LR
    R1["RTT 1<br/>10"] --> R2["RTT 2<br/>20"]
    R2 --> R3["RTT 3<br/>40"]
    R3 --> R4["RTT 4<br/>80"]
    R4 --> R5["RTT 5<br/>100"]
    R5 --> R6["RTT 6<br/>120"]
    R6 --> R7["RTT 7<br/>140"]
    R7 --> R8["RTT 8<br/>loss! cwnd to 70"]
    R8 --> R9["RTT 9<br/>90"]
    R9 --> R10["RTT 10<br/>110"]
    R10 --> R11["RTT 11<br/>130"]
```

Values are illustrative, measured in MSS (Maximum Segment Size, typically 1460 bytes on Ethernet). The shape is what matters: steep exponential growth, gentler linear growth, a sudden halving on loss, then a new linear climb.

## Fast retransmit and fast recovery

Waiting for a retransmission timeout (RTO) is slow, because the timeout must be longer than the expected round-trip time. TCP has a faster path based on duplicate ACKs (see [[TCP-Retransmission]] for the full mechanism).

When a segment is lost, the receiver keeps acknowledging the last byte it received in order, so the sender gets a series of duplicate ACKs. Three duplicate ACKs (four identical ACKs in total) strongly suggest that one segment was lost while later segments arrived. TCP responds by retransmitting the missing segment immediately, without waiting for the RTO. This is fast retransmit.

Fast recovery (RFC 6582 / NewReno) then avoids dropping all the way back to slow start: the sender inflates cwnd temporarily to account for the "ACKs leaving the network," continues with a reduced window, and deflates it as the missing data is acknowledged. NewReno improves on the original Reno by handling the case where multiple segments are lost in one window. Selective acknowledgment (SACK, RFC 2018) improves this further by telling the sender exactly which blocks arrived.

## Modern algorithms: Reno, CUBIC, BBR

| Algorithm | Key idea | Notes |
|---|---|---|
| Reno / NewReno | AIMD with fast retransmit and fast recovery | Classic, specified in RFC 5681 and RFC 6582; loses throughput on high-bandwidth, high-latency links |
| CUBIC | Uses a cubic function to grow cwnd, recovering faster after loss while remaining fair | Default in Linux; standardized in RFC 8312 |
| BBR | Bottleneck Bandwidth and Round-trip propagation time; builds a model of the path and paces sending at the estimated bottleneck rate | Developed by Google; does not use loss as its primary signal; can reduce queueing delay but has known fairness and behavior debates |
| Tahoe | Historical predecessor that resets to slow start on any loss | Largely superseded |

CUBIC and BBR illustrate an important trend: loss is an imperfect congestion signal, especially on modern high-speed networks with deep buffers, so newer algorithms also consider delay and bandwidth estimates.

## AQM and ECN context

A router that simply drops packets when its queue is full uses tail drop, which causes synchronized losses and high delay. Active Queue Management (AQM) algorithms such as RED (Random Early Detection) drop or mark packets before the queue is completely full, signaling senders to slow down earlier.

Explicit Congestion Notification (ECN, RFC 3168) is an IP/TCP feature that lets routers mark packets instead of dropping them when queues build up. TCP communicates ECN capability during the three-way handshake using the ECE and CWR flags (see [[TCP]]). When a sender receives an ECN-marked packet, it reacts as if a packet were lost, reducing cwnd without actual loss. This lowers delay and avoids retransmissions. AQM and ECN are complementary: AQM decides when to mark, ECN carries the signal.

## Security and performance implications

- Congestion control is generally cooperative. A "TCP-friendly" flow reduces its rate on loss; an application that ignores this (or uses raw [[UDP]]) can grab unfair bandwidth and starve other flows. This is a fairness and denial-of-service concern.
- Congestion-control response can be abused: an on-path attacker that injects false loss signals (or drops packets) can force a victim's throughput down. Encryption protects payload but not the fact of packet loss.
- Performance tuning matters: the initial congestion window, slow-start threshold, and choice of algorithm affect web page load time, especially on high-latency mobile links. CUBIC and BBR were developed largely to improve this.
- Middleboxes that clear ECN bits or strip options can silently degrade performance, so Wireshark inspection of ECN negotiation is useful when diagnosing slow transfers.

## Inspecting congestion behavior in Wireshark

```text
tcp.analysis.flags
tcp.analysis.retransmission
tcp.analysis.fast_retransmission
tcp.analysis.duplicate_ack
tcp.flags.cwr == 1
tcp.flags.ece == 1
ip.dsfield.ecn
```

Wireshark cannot see cwnd directly because it is a sender-private variable, but it can show its effects: retransmissions, duplicate ACKs, and the round-trip time graph. Use "Statistics > TCP Stream Graphs > RTT" and "Throughput" to correlate throughput drops with loss events. ECE and CWR flags in the TCP header and the ECN bits in the IP header show whether ECN is negotiated and used. See [[TCP-Retransmission]] for the detailed loss-signals discussion.

## Advantages and limitations

Congestion control lets many flows share a network fairly and prevents collapse, adapts automatically to path conditions, and needs no router support in its basic form. Its limitations are slow adaptation on very high-speed or high-latency paths with classic Reno, sensitivity to non-congestion loss (for example, wireless errors), and the fact that it relies on cooperation, which UDP-based applications can bypass.

## References

- [RFC 5681: TCP Congestion Control](https://www.rfc-editor.org/rfc/rfc5681)
- [RFC 6582: The NewReno Modification to TCP's Fast Recovery Algorithm](https://www.rfc-editor.org/rfc/rfc6582)
- [RFC 8312: CUBIC for Fast Long-Distance Networks](https://www.rfc-editor.org/rfc/rfc8312)
- [RFC 3168: The Addition of Explicit Congestion Notification (ECN) to IP](https://www.rfc-editor.org/rfc/rfc3168)
- [RFC 7323: TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323)
- [Wireshark: TCP display filters](https://www.wireshark.org/docs/dfref/t/tcp.html)
