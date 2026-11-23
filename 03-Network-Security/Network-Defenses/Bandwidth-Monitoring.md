---
title: Bandwidth Monitoring
aliases:
  - Utilisation Monitoring
  - Throughput Monitoring
tags:
  - network-security
  - monitoring
  - performance
  - capacity
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Bandwidth Monitoring

> [!info]+ Key idea
>
> Bandwidth monitoring measures how much data crosses links over time and compares it with link capacity. It is the foundation of capacity planning and a fast way to detect volumetric incidents such as DDoS or large data exfiltration. The core metrics are bits per second (bps), packets per second (pps), and interface utilisation percentage.

## 1. Core Concepts and Units

Bandwidth is the maximum rate a link can carry, expressed in bits per second (bps). Throughput is the rate actually achieved. Utilisation is throughput divided by capacity, usually shown as a percentage. A 1 Gbps link carrying 300 Mbps runs at 30 percent utilisation.

Be careful with units. Network engineers use decimal prefixes: 1 Mbps = 1,000,000 bps, 1 Gbps = 1,000,000,000 bps. Operating systems often display bytes with binary prefixes (1 KiB = 1024 bytes), which causes confusion when comparing tool output. Always state whether a number is bits or bytes: a byte is eight bits, and mixing them produces an eightfold error.

> [!note]+ pps matters as much as bps
>
> A router has a limit on packets per second as well as bits per second. A flood of small packets can exhaust pps capacity while bandwidth is still low. This is why both metrics are tracked; see [[Network-Anomaly-Detection]].

## 2. Where Bandwidth Data Comes From

- Interface counters from SNMP or streaming telemetry ([[Network-Telemetry]]). These are exact byte and packet counts on a device interface.
- Flow records from [[NetFlow]], [[IPFIX]], or [[sFlow]]. These attribute traffic to conversations and applications.
- Packet capture statistics from [[Packet-Capture]], useful for short, detailed studies.
- Netflow-based application reporting, which answers which service consumed capacity.

The counter method is simple: read ifInOctets and ifOutOctets at two times, take the difference, multiply by 8, divide by the interval. Counters are 32-bit or 64-bit; 32-bit counters wrap around roughly every 4 GB, which at high speed can be seconds, so high-speed interfaces require 64-bit counters (ifHCInOctets).

```mermaid
flowchart LR
    subgraph SENSE["Measurement"]
        SNMP["Interface counters via SNMPv3"]
        FLOW["Flow exporters"]
    end
    SNMP --> CALC["Rate calculation: delta bytes x 8 / interval"]
    FLOW --> AGG["Aggregation by application and destination"]
    CALC --> STORE["Time-series database"]
    AGG --> STORE
    STORE --> GRAPH["Graphs and capacity reports"]
    STORE --> THRESH["Threshold alerts: utilisation > 80%"]
```

## 3. Practical Lab Measurement

Assume Ubuntu 24.04 and a lab host at `192.168.56.1` with SNMPv3 configured as in [[Network-Telemetry]].

```bash
# Purpose: read the 64-bit input byte counter twice, 60 seconds apart.
# Syntax: snmpget -v3 ... <host> <OID>
snmpget -v3 -l authPriv -u labuser -a SHA -A 'Lab-Only-Password-123' \
  -x AES -X 'Lab-Only-Password-123' 192.168.56.1 1.3.6.1.2.1.31.1.1.1.6.2
sleep 60
snmpget -v3 -l authPriv -u labuser -a SHA -A 'Lab-Only-Password-123' \
  -x AES -X 'Lab-Only-Password-123' 192.168.56.1 1.3.6.1.2.1.31.1.1.1.6.2
# OID 1.3.6.1.2.1.31.1.1.1.6 = ifHCInOctets, the 64-bit counter.
# Example output (illustrative):
# IF-MIB::ifHCInOctets.2 = Counter64: 125000000
# IF-MIB::ifHCInOctets.2 = Counter64: 137500000
# Calculation: (137500000 - 125000000) * 8 / 60 = 1,666,666 bps ~= 1.67 Mbps.

# Purpose: inspect local interface counters for errors and drops.
ip -s link show enp0s8
# Example output (illustrative):
# RX: bytes packets errors dropped
#     125000000 850000 0 0

# Purpose: generate controlled lab traffic to verify monitoring works.
# Warning: only to a host you own on the internal lab network.
ping -c 20 192.168.56.20
```

Common errors: SNMP timeout means the agent or UDP/161 is blocked; a negative rate means the counter wrapped, so use 64-bit counters; zero traffic despite activity means the wrong interface index was polled. Verification: generate the `ping` traffic and confirm the counter increases. Security implications: SNMP read access exposes traffic volumes, which are sensitive business data. Cleanup: no persistent changes are made by reads.

## 4. Capacity Planning

Capacity planning uses historical utilisation to decide when to upgrade. A common rule is to keep busy-hour utilisation below 70 percent so that bursts and failures have headroom. To plan:

1. Collect at least several weeks of busy-hour utilisation per link.
2. Identify growth trends (for example 5 percent per month).
3. Project to the point where a link exceeds the threshold.
4. Schedule upgrade before that point, accounting for procurement lead time.

Overestimating wastes money; underestimating causes outages. Flow data improves planning by showing which applications drive growth.

## 5. Security Detection with Bandwidth Data

- DDoS: a sudden, large rise in inbound bps and pps, often from many sources. Confirm with [[DDoS-Detection]] concepts and [[Flow-Monitoring]].
- Exfiltration: sustained outbound bps far above baseline, especially to a rare destination. See [[Data-Exfiltration]].
- Scanning or flooding from inside: high outbound pps with small packets.
- Link failure or route change: traffic suddenly disappears from one link and appears on another.
- Sensor failure: bandwidth graph flatlines while users complain, indicating a monitoring problem rather than a quiet network.

> [!warning]+ Illustrative output discipline
>
> All numbers shown in this note are illustrative. Never copy them into a real report. Actual values depend on your hardware, traffic mix, and sampling configuration.

## 6. Metrics to Track

| Metric | Unit | Why it matters |
|---|---|---|
| bps in and out | bits per second | Utilisation and capacity |
| pps in and out | packets per second | Device forwarding limit, flood detection |
| Utilisation | percent | Threshold alerting |
| Error and discard rate | percentage of packets | Physical or congestion problems |
| flows/sec | flows per second | Sensor health and scan detection |
| Unique destinations | count | Exfiltration and scan detection |

## 7. Limitations and Failure Scenarios

- Counter polls miss microbursts (very short spikes) between samples; streaming telemetry at 1-second intervals helps.
- Flow-based bps is an estimate when sampling is enabled.
- Interface counters count all traffic, including that dropped later, so they do not equal delivered traffic.
- A flat graph may mean a dead collector, not a quiet link; always check sensor health.
- Encryption does not hide volume, so bandwidth monitoring remains effective when content is invisible.

## 7. Microbursts and Why Averages Hide Problems

An average over five minutes can look perfectly healthy while the link experiences severe short congestion. A microburst is a very short spike, often milliseconds long, caused by synchronized traffic such as many TCP flows starting together or a backup job beginning on the hour. Routers absorb microbursts in buffers, but when buffers overflow, packets are dropped and latency spikes.

This is why a link can show 30 percent average utilisation while users report intermittent loss. Detecting microbursts requires either high-resolution telemetry ([[Network-Telemetry]]) with sub-second counters, or packet capture with timestamp analysis. Streaming telemetry at one-second intervals is usually enough to reveal repeated bursts; microsecond-level analysis requires hardware support.

A practical sign of buffer pressure is the pair of output drops and rising queue delay on the same interface. Queue delay appears as RTT variation; see [[Latency-Monitoring]]. If you see rising RTT together with occasional drops but modest average bandwidth, suspect microbursts rather than a sustained overload.

## 8. Worked Capacity Calculation

Capacity planning becomes concrete with numbers. Suppose a 1 Gbps uplink shows a busy-hour average of 300 Mbps, growing about 8 percent per month, and the policy is to upgrade when utilisation reaches 70 percent.

1. Current busy-hour utilisation: 300 / 1000 = 30 percent.
2. Headroom until the threshold: 70 percent minus 30 percent = 40 percent, which is 400 Mbps.
3. Growth in absolute terms: 8 percent of 1000 Mbps = 80 Mbps per month.
4. Months until threshold: 400 / 80 = 5 months.
5. Procurement and change lead time might be two months, so the upgrade should start when roughly three months remain.

These are illustrative figures. Real planning should use p95 or p99 busy-hour values rather than the mean, because averages hide peaks. It should also account for link aggregation, failover capacity, and expected changes such as a new application rollout.

> [!important]+ Plan for failure, not just for average load
>
> If two uplinks normally share traffic, the loss of one must not overload the survivor. Capacity planning should include a single-failure scenario. This is a network design topic connected to [[Network-Defense-in-Depth]].

## 9. Common Mistakes and Misconceptions

- Comparing bits and bytes without converting. SNMP counters are bytes; most graphing tools display bits per second.
- Using 32-bit counters on high-speed links. They wrap quickly and produce negative rates.
- Treating interface counters as delivered traffic. They count what crossed the interface, including packets later dropped.
- Assuming a flat graph means quiet. It often means a dead collector; check sensor health first.
- Ignoring direction. Inbound and outbound can be very different; exfiltration shows up outbound and DDoS inbound.
- Relying on a single poll interval. Short events vanish between samples.

## 10. Security and Privacy Considerations

Traffic volumes are sensitive. A graph of a company's outbound traffic can reveal business activity, and per-host byte counts can reveal individual behaviour. Access to bandwidth reports should follow the same least-privilege principle as other monitoring data. When reports are shared with external parties, aggregate them so individual hosts are not identifiable.

Retention also has a privacy dimension. Long-term per-host volume data may be considered personal data in some jurisdictions. Define a retention policy with legal input, and keep only the resolution needed for the purpose: high-resolution data for operations, rolled-up data for trends.

## References

- [RFC 2863: The Interfaces Group MIB](https://www.rfc-editor.org/rfc/rfc2863) — IETF, 2000. Accessed 2026-11-23.
- [RFC 3611: RTP Control Protocol Extended Reports (for loss metrics context)](https://www.rfc-editor.org/rfc/rfc3611) — IETF, 2003. Accessed 2026-11-23.
- [Net-SNMP Documentation](http://www.net-snmp.org/docs/) — Net-SNMP project, current. Accessed 2026-11-23.
- [Wireshark User Guide: IO Statistics](https://www.wireshark.org/docs/wsug_html_chunked/ChStatIOGraphs.html) — Wireshark, current. Accessed 2026-11-23.
- [RFC 3954: NetFlow v9](https://www.rfc-editor.org/rfc/rfc3954) — IETF, 2004. Accessed 2026-11-23.
