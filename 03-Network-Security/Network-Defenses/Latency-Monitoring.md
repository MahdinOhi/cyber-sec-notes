---
title: Latency Monitoring
aliases:
  - RTT Monitoring
  - Network Performance Monitoring
tags:
  - network-security
  - monitoring
  - performance
  - rtt
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Latency Monitoring

> [!info]+ Key idea
>
> Latency monitoring measures how long packets take to cross a network. The central metric is round-trip time (RTT), the delay for a packet to reach a destination and a reply to return. Rising latency, jitter, or packet loss often means congestion, a routing change, or a device under attack, and these symptoms directly affect users even when bandwidth looks fine.

## 1. The Four Network Performance Impairments

Networks degrade in four related ways:

- Latency (delay): the time for a packet to travel from source to destination. It comes from propagation (physical distance), serialisation (time to put bits on the wire), queuing (waiting in router buffers), and processing (device lookup time).
- Jitter: variation in latency. It matters for voice and video, which need steady delivery.
- Packet loss: packets that never arrive, caused by congestion, errors, or deliberate dropping.
- Out-of-order delivery: packets arriving in a different sequence, often from load balancing across paths.

> [!note]+ One-way versus round-trip
>
> RTT is easy to measure because one clock suffices: send a packet, record when the reply arrives, subtract. One-way latency requires synchronised clocks at both ends ([[NTP]] or PTP), which is why protocols such as OWAMP exist. Most practical monitoring uses RTT.

## 2. How RTT Is Measured

- ICMP echo (ping): sends an ICMP Echo Request and measures the time to Echo Reply. Simple and widely available, but many networks deprioritise or block ICMP, so results can be misleading.
- TCP handshake timing: measure the time between a SYN and its SYN-ACK in a capture. This reflects the path the application actually uses.
- Active probes with timestamps: protocols such as IP SLA (Cisco) or TWAMP (RFC 5357) send timestamped test packets.
- Passive observation: use [[Packet-Capture]] and compute RTT from request-reply pairs, such as DNS query and response or TCP data and acknowledgement.

```mermaid
sequenceDiagram
    participant Client as Lab client 192.168.56.10
    participant Server as Lab server 192.168.56.20
    Client->>Server: ICMP Echo Request (timestamp t1)
    Server-->>Client: ICMP Echo Reply (timestamp t2)
    Note over Client: RTT = t2 - t1
    Client->>Server: TCP SYN
    Server-->>Client: TCP SYN-ACK
    Note over Client: handshake RTT measured from capture
```

## 3. Packet-Level View of Latency

At the packet level, latency appears as gaps between related packets. In Wireshark, `frame.time_delta` shows the time since the previous displayed packet. To measure TCP handshake RTT, filter `tcp.flags.syn==1 || tcp.flags.syn==1 && tcp.flags.ack==1` and inspect timestamps. For DNS, filter `dns` and compare query and response times.

Retransmissions are the most visible sign of loss. Wireshark marks them with `tcp.analysis.retransmission`; see [[TCP-Retransmission]]. A rising retransmission rate (retransmitted segments divided by total segments) above roughly 1–2 percent usually indicates a real problem, though the exact threshold depends on the environment.

```bash
# Purpose: measure ICMP RTT to a lab host.
# Syntax: ping -c <count> <host>
ping -c 10 192.168.56.20
# Example output (illustrative):
# 10 packets transmitted, 10 received, 0% packet loss
# rtt min/avg/max/mdev = 0.312/0.458/0.901/0.155 ms

# Purpose: find the path and per-hop latency.
traceroute 192.168.56.20

# Purpose: measure RTT from a prepared capture using tshark field extraction.
tshark -r /tmp/lab.pcap -Y 'icmp.type==0' -T fields -e frame.time_relative -e ip.src
# -e frame.time_relative gives seconds since capture start for each reply.

# Purpose: find retransmissions in a capture.
tshark -r /tmp/lab.pcap -Y 'tcp.analysis.retransmission' | wc -l
```

Common errors: "Destination Host Unreachable" means no route; high RTT on the first hop suggests local congestion; `ping` blocked by a firewall does not prove the host is down. Verification: compare ICMP RTT with TCP handshake RTT from a capture. Security implications: active probes add traffic; keep them modest in the lab. Cleanup: no persistent changes.

## 4. Active and Passive Measurement Tools

- `ping` and `traceroute`: basic ICMP tools, present on most systems. `traceroute` uses increasing TTL values to discover each hop; see [[Traceroute-and-Packet-Forwarding]].
- Cisco IP SLA: configurable active probes with statistics such as jitter and MOS (mean opinion score) for voice.
- TWAMP (Two-Way Active Measurement Protocol, RFC 5357): a standardised two-way measurement protocol between compliant endpoints.
- Wireshark and `tshark`: passive analysis of existing traffic, which reflects real application paths.
- Synthetic monitoring: automated transactions that measure application-level latency, not just network delay.

## 5. Security Detection with Latency Data

- DDoS: a flood fills queues, raising RTT and loss across many flows at once. Combine with [[Bandwidth-Monitoring]].
- Link saturation or microbursts: RTT spikes at busy periods even when average bandwidth is moderate.
- Routing attack or change: an abrupt RTT increase can mean traffic is being diverted over a longer path, relevant to [[BGP-Security-Threats]].
- Malware command-and-control: a tunnel may add steady latency to a path; this is subtle and needs a baseline ([[Traffic-Baselines]]).
- Device compromise or overload: a router with a stressed CPU delays packets; correlate with telemetry CPU metrics ([[Network-Telemetry]]).

> [!important]+ ICMP is not the application
>
> A low ping RTT does not guarantee a fast web application. Server processing, DNS lookups, and TLS handshakes add delay beyond the network. Measure at the layer that matches the user complaint.

## 6. Metrics and Thresholds

| Metric | Typical lab baseline | Alert idea |
|---|---|---|
| RTT (ICMP) | Sub-millisecond to a few ms | Sustained increase above baseline by 3x |
| Jitter | Low single-digit ms | Sustained increase affects voice/video |
| Packet loss | 0 percent | Any sustained loss above 1 percent |
| TCP retransmission rate | Near 0 | Above 2 percent of segments |
| TCP handshake RTT | Similar to ICMP RTT | Divergence suggests path change |

Thresholds must be derived from your own baseline, not copied from a textbook. A satellite link and a lab LAN have completely different normal values.

## 7. Limitations and Failure Scenarios

- Clock skew invalidates one-way measurements; NTP must be healthy.
- ICMP may be rate-limited, producing false loss.
- Passive RTT requires seeing both directions of traffic, which may not happen with a single SPAN point.
- NAT and load balancing can change the path between probes, so RTT varies for legitimate reasons.
- Short bursts between polls are invisible to active probes but visible in passive captures.

## 7. Where Delay Comes From

To troubleshoot latency you must know its components. Total one-way delay is the sum of four parts:

- Propagation delay: the time a signal takes to travel the medium. Light in fibre travels roughly 200,000 kilometres per second, so every 100 kilometres adds about 0.5 milliseconds one way. This cannot be engineered away.
- Serialisation delay: the time to push bits onto the link. A 1500-byte frame on a 10 Mbps link takes about 1.2 milliseconds; on a 10 Gbps link it takes about 1.2 microseconds. Slow links matter.
- Queuing delay: time spent waiting in a router's output buffer when the link is busy. This is the component that grows under congestion and produces jitter.
- Processing delay: lookup and forwarding work in the device, usually small but measurable under CPU stress.

RTT doubles the one-way path and adds the responder's processing time. When RTT rises, identifying which component changed is the diagnostic task. A route change that adds distance raises propagation delay. Congestion raises queuing delay. A struggling router raises processing delay.

> [!note]+ Bufferbloat
>
> Excessive buffer size can keep queuing delay high while preventing packet loss. The link looks healthy by loss metrics but feels slow. This phenomenon is called bufferbloat and is one reason latency monitoring complements bandwidth monitoring.

## 8. Worked Example: Diagnosing a Slow Application

Scenario: users report that a lab web application is slow, while bandwidth graphs show low utilisation and no packet loss.

1. Measure ICMP RTT to the server from the client. If it is low, the network path to the host is probably fine.
2. Measure TCP handshake RTT from a capture with `tshark -r lab.pcap -Y 'tcp.flags.syn==1 && tcp.flags.ack==1' -T fields -e frame.time_relative`. Compare with ICMP RTT.
3. If handshake RTT is much higher, check whether the client's traffic takes a different path, for example through a proxy or a tunnel.
4. Inspect DNS resolution time with Zeek logs or `dig` timing output, because DNS delays often dominate perceived slowness.
5. Inspect HTTP response timing with Wireshark's `http.time` field to separate server processing from network delay.
6. If all network components are low, the bottleneck is the application or the server, not the network.

This structured elimination prevents the common mistake of blaming the network for every slow application.

```mermaid
flowchart TD
    A["User reports slowness"] --> B["ICMP RTT to server"]
    B -->|"high"| C["Investigate path and congestion"]
    B -->|"low"| D["TCP handshake RTT"]
    D -->|"high"| E["Check proxy, tunnel, asymmetric path"]
    D -->|"low"| F["DNS resolution time"]
    F -->|"high"| G["Investigate DNS"]
    F -->|"low"| H["HTTP response time: server side"]
```

## 9. Common Mistakes

- Treating ping as a complete measure of application performance.
- Ignoring one-way measurement limits; without synchronised clocks, you cannot say which direction is slow.
- Alerting on a single RTT sample rather than a sustained trend.
- Forgetting that NAT and load balancing can change paths between probes.
- Using default timeout values, which hide intermittent high-latency events.

## 10. Practical Exercise

In the lab, generate background traffic between two VMs while running continuous pings. Observe how RTT rises as the link approaches saturation, then add a rate limit on the sender and watch RTT stabilise. Record the RTT and loss at several load levels and plot them. This simple experiment builds intuition for the relationship between utilisation, queuing, and delay that no definition can replace.

## References

- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-23.
- [RFC 5357: A Two-Way Active Measurement Protocol (TWAMP)](https://www.rfc-editor.org/rfc/rfc5357) — IETF, 2008. Accessed 2026-11-23.
- [Wireshark User Guide: TCP Analysis](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvTCPAnalysis.html) — Wireshark, current. Accessed 2026-11-23.
- [Cisco IP SLA Configuration Guide](https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-ip-sla/116152-configure-and-troubleshoot-ip-sla.html) — Cisco, current. Accessed 2026-11-23.
- [RFC 6293: Traceroute Extensions](https://www.rfc-editor.org/rfc/rfc6293) — IETF, 2011. Accessed 2026-11-23.
