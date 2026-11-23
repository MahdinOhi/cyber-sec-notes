---
title: Bandwidth Throughput Latency and Jitter
aliases:
  - Network Performance Metrics
  - Bandwidth vs Throughput
tags:
  - networking
  - performance
  - measurement
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Bandwidth, Throughput, Latency, and Jitter

> [!info]+ Key idea
>
> Bandwidth is a link's maximum capacity, throughput is the data rate actually achieved, latency is the delay for data to cross the network, and jitter is the variation in that delay. Confusing them leads to incorrect troubleshooting and wrong conclusions about a network's health.

[[Network-Characteristics-and-Components]] introduced bandwidth and latency as network characteristics. This note separates all four terms precisely, gives units and formulas, explains their causes, shows how to measure them, and connects them to applications and attacks.

## The four terms defined

Bandwidth is the maximum rate a link can carry under ideal conditions, measured in bits per second (bit/s). Common values are 100 Mbit/s (Fast Ethernet), 1 Gbit/s, and 10 Gbit/s. It is a capacity, like the posted speed limit on a road.

Throughput is the rate actually achieved, measured in the same units. It is always less than or equal to bandwidth. If a 1 Gbit/s link delivers 940 Mbit/s in a test, 940 Mbit/s is the throughput. Real throughput is reduced by protocol overhead, congestion, errors, and slow endpoints.

Latency is the time for a bit or packet to travel from source to destination, measured in milliseconds (ms) or microseconds. It is the delay, not the rate. A fast link can still have high latency if the path is long or congested.

Jitter is the variation in latency between packets. If packets arrive with delays of 20 ms, 21 ms, 20 ms, and 55 ms, the network has high jitter. Jitter matters most for real-time traffic such as voice and video, where consistent timing is more important than average delay.

> [!important]+ Capacity is not speed
>
> A common mistake is to say "a 1 Gbit/s connection downloads at 1 Gbit/s." That number is the bandwidth ceiling. The actual download (throughput) is lower, and the time to first response (latency) is a separate question entirely.

## Units and conversions

Network speeds use bits, while file sizes use bytes. One byte equals eight bits, so a 100 Mbit/s connection has a theoretical maximum of 12.5 megabytes per second before overhead. Confusing bits and bytes is a frequent source of "why is my download eight times slower than advertised?"

| Unit | Meaning | Approximate value |
|---|---|---|
| kbit/s | kilobits per second | 1000 bit/s |
| Mbit/s | megabits per second | 1,000,000 bit/s |
| Gbit/s | gigabits per second | 1,000,000,000 bit/s |
| kbyte/s | kilobytes per second | 1000 bytes/s = 8000 bit/s |

## Formulas and worked examples

Throughput from transfer size and time:

```text
throughput (bit/s) = amount of data (bits) / time (seconds)
```

If a 1,000,000,000-byte file transfers in 12 seconds, the amount is 8,000,000,000 bits, so throughput is 8,000,000,000 / 12 = about 667 Mbit/s.

Latency components:

```text
total latency = transmission delay + propagation delay + processing delay + queuing delay
```

Transmission delay is the time to push all the packet's bits onto the link: packet size / bandwidth. A 1,500-byte (12,000-bit) packet on a 10 Mbit/s link takes 12,000 / 10,000,000 = 1.2 ms just to transmit. On a 1 Gbit/s link it takes 0.012 ms — one reason faster links reduce delay for large packets.

Propagation delay is the time a signal takes to travel the physical medium, roughly distance divided by the speed of light in the medium (about 200,000 km/s in fibre). This sets a lower bound that no equipment can beat.

Queuing delay is the time a packet waits in a buffer while the link is busy. It is the main source of variable latency and jitter, and it grows sharply when a link is congested.

Jitter is the difference between consecutive one-way delays. If one packet takes 20 ms and the next takes 35 ms, the jitter for that pair is 15 ms.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: Packet 1 arrives after 20 ms
    S->>R: Packet 2 arrives after 22 ms
    S->>R: Packet 3 arrives after 55 ms
    Note over S,R: Delay varies, so jitter is high
```

The timeline shows three packets sent at even intervals but arriving unevenly. That variation, not the average, is what disrupts a voice call.

## Causes of each problem

Low throughput can come from a slow link, a bottleneck device, congestion, errors and retransmissions, protocol overhead, disk or CPU limits on endpoints, or TCP behaviour such as a small congestion window.

High latency can come from long physical distance, many hops, slow serialization on low-bandwidth links, overloaded routers, or queuing. Satellite links illustrate the physical limit: their great distance creates latency of hundreds of milliseconds even with abundant bandwidth.

Jitter comes mainly from variable queuing delays, competing traffic, and route changes. Wireless links add jitter because of retransmissions and contention for the air.

## Measurement tools

iperf3 measures throughput between two hosts. You run a server on one machine and a client on another. It is a synthetic test, so it shows what the path can carry under controlled conditions. The commands below are from the official iperf3 manual and are safe to run on your own lab machines.

On the server (lab machine you control):

```bash
iperf3 -s
```

- `-s` starts server mode. By default it listens on TCP port 5201.
- Expected output: a message that the server is listening on port 5201.

On the client:

```bash
iperf3 -c 192.168.1.10 -t 10 -P 4
```

- `-c` specifies the server address; replace the example IP with your lab server's address.
- `-t 10` runs the test for 10 seconds (the default is 10).
- `-P 4` uses four parallel streams, which can reveal higher aggregate throughput where a single stream is CPU-limited.
- Expected output: per-interval lines showing transfer amount and bitrate, followed by a summary for sender and receiver.

For UDP testing (useful for observing jitter and loss):

```bash
iperf3 -c 192.168.1.10 -u -b 50M
```

- `-u` selects UDP instead of TCP.
- `-b 50M` targets 50 Mbit/s (UDP defaults to only 1 Mbit/s without this flag).
- Expected output includes jitter and packet-loss columns.

ping measures round-trip latency and loss using ICMP echo requests:

```bash
ping -c 5 192.168.1.10
```

- `-c 5` sends five packets (Linux and macOS; on Windows PowerShell use `ping -n 5`).
- Expected output shows each reply's round-trip time in milliseconds and a summary with minimum, average, maximum, and packet loss. The spread between minimum and maximum hints at jitter.

traceroute (or `tracert` on Windows) shows the path and per-hop latency:

```bash
traceroute 8.8.8.8
```

- Each line is a router hop with three time measurements. Rising times identify where delay accumulates; asterisks indicate no reply. Module 06 covers the tool in detail in [[Traceroute-and-Packet-Forwarding]].

Wireshark, described in [[Network-Devices]] and used throughout Module 06, reveals retransmissions and delays at the packet level.

## Why these metrics matter

Applications. Voice over IP and video calls need low latency and especially low jitter; they tolerate some loss better than delay variation. Online gaming is latency-sensitive. File downloads care most about throughput. Web browsing feels responsive when latency is low even if bandwidth is modest.

Attacks and defence. Denial-of-service attacks aim to exhaust bandwidth or cause queuing that destroys latency and jitter — a low-volume attack that fills a link can be as damaging as a flood. Malware that scans or exfiltrates data consumes bandwidth and creates detectable traffic patterns. Interference or jamming against wireless raises loss and jitter. Defenders use these same measurements to establish a baseline and spot anomalies: a sudden jump in latency or loss can indicate congestion, an attack, or a failing link. Quality of Service (QoS) mechanisms prioritize latency-sensitive traffic, but they must be designed carefully.

> [!tip]+ Practical rule
>
> Measure with the right tool: iperf3 for capacity, ping for delay, traceroute for path, and Wireshark for what is actually happening on the wire. Then compare results to a normal baseline, not to advertised numbers.

## Where this leads

Return to [[Network-Characteristics-and-Components]] for the broader view of network qualities, and to [[Full-Duplex-Half-Duplex-and-Simplex]] for the companion concepts of duplex and collisions that affect achievable throughput.

## References

- [ESnet: Invoking iperf3 — iperf3 3.x documentation](https://software.es.net/iperf/invoking.html)
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
- [RFC 2681: A Round-trip Delay Metric for IPPM](https://www.rfc-editor.org/rfc/rfc2681)
- [RFC 3393: IP Packet Delay Variation Metric for IPPM](https://www.rfc-editor.org/rfc/rfc3393)
- [Linux `ping` manual page](https://man7.org/linux/man-pages/man8/ping.8.html)
