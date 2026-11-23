---
title: sFlow
aliases:
  - Sampled Flow
  - RFC 3176
tags:
  - network-security
  - monitoring
  - sflow
  - sampling
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# sFlow

> [!info]+ Key idea
>
> sFlow is a packet-sampling technology, standardised in RFC 3176, that sends small, statistical snapshots of traffic from switches and routers to a collector. Instead of tracking every flow in a cache, an sFlow agent samples one packet out of N and reports its headers plus interface counters. This makes it cheap enough to run at multi-gigabit speeds on almost every switch port.

## 1. Why Sampling Exists

Maintaining a per-flow cache on a high-speed device consumes memory and CPU. As link speeds grew, exact flow tracking became expensive. sFlow takes a different approach: sample packets statistically and infer overall traffic from the sample. If the sampling rate is 1 in 1000 and 50 sampled packets from a conversation are seen, the real conversation is estimated to contain about 50,000 packets. This is an estimate with statistical error, but it is good enough for capacity planning and for spotting large anomalies.

> [!note]+ Sampling factor
>
> The sampling rate (sometimes called the sampling interval) is the number N in "one packet in N". A rate of 1 in 100 means every hundredth packet is sampled. A lower sampling rate (1 in 10) gives finer detail but more CPU load; a higher rate (1 in 10,000) is cheaper but misses short flows.

## 2. sFlow Agent Architecture

An sFlow agent has three parts:

- A sampler attached to an interface that selects packets according to a configurable rule (for example, one in N, or based on a hash).
- A sample cache/processor that builds sample records from the selected packet headers.
- An exporter that sends datagrams to the collector by UDP, typically on port 6343.

Counters are also sampled: the agent periodically sends interface counters (bytes, packets, errors, discards). Counter samples tell you total traffic and health; flow samples tell you what the traffic was.

```mermaid
flowchart LR
    PKT["Packets arriving on interfaces"] --> SAMPLER["Sampler: 1 in N selection"]
    SAMPLER --> FS["Flow sample records: headers of sampled packets"]
    CNT["Interface counters"] --> CS["Counter sample records"]
    FS --> EXP["sFlow agent exporter: UDP 6343"]
    CS --> EXP
    EXP --> COL["Collector: decode samples and estimate totals"]
```

Because sampling happens in hardware on many switches, the CPU cost is minimal. This is why sFlow is often available on low-cost switches where full NetFlow is not.

## 3. sFlow Datagram Format

An sFlow datagram has a fixed header followed by one or more sample records.

| Field | Bytes | Meaning |
|---|---|---|
| sFlow version | 4 | 5 for sFlow v5 (2 for the original v4) |
| Agent address type | 4 | 1 = IPv4, 2 = IPv6 |
| Agent address | 4 or 16 | IP address of the agent |
| Sub-agent ID | 4 | Identifies the physical interface or slot |
| Sequence number | 4 | Increments per datagram; gaps indicate loss |
| Uptime | 4 | Milliseconds since agent started |
| Samples count | 4 | Number of sample records in this datagram |

Each sample record begins with a 4-byte enterprise/format pair: a 3-byte enterprise ID and a 1-byte sample format. For the sFlow enterprise (0), format 1 is a Flow Sample, format 2 is an Expanded Flow Sample (v5), format 3 is a Counters Sample, and format 4 is an Expanded Counters Sample.

A Flow Sample contains the sampling direction, input/output interface indices, sample rate, sample pool, number of records, and then flow records. Each flow record starts with a 4-byte enterprise/format field where format 1 means an IPv4 record and format 2 means IPv6. The IPv4 record carries source and destination addresses, next hop, input and output SNMP interfaces, source and destination AS numbers, VLAN, IP ToS, protocol, source and destination ports, and TCP flags.

> [!important]+ Header-only by default
>
> A standard sFlow flow record contains packet headers, not full payloads. Some agents support extended headers or payload segments, but the default is metadata. This makes sFlow friendlier for privacy than full capture but less useful for content inspection.

## 4. Collector Configuration in the Lab

`hsflowd` is a common host sFlow agent, and `sflowtool` or `ntopng` can act as collectors. The following is illustrative for Ubuntu 24.04 with lab ranges.

```bash
# Purpose: install the sFlow agent and collector tools.
# Syntax: sudo apt install <packages>
sudo apt update && sudo apt install hsflowd sflowtool

# Purpose: configure the agent to sample enp0s8 and export to the lab collector.
# Edit /etc/sflow/sflowd.conf with the following settings (text):
#   agent=eth0? no: use the lab interface
#  Sampling=1:100
#   Collector { ip=192.168.56.30 udpport=6343 }
sudo systemctl restart hsflowd

# Purpose: view decoded sFlow samples arriving at the collector.
# Syntax: sflowtool -p <port>
sudo sflowtool -p 6343
# Example output (illustrative):
# startDatagram ...
# datagramSourceIP 192.168.56.1
# flow 192.168.56.10 -> 192.168.56.20, proto TCP, srcPort 40000 dstPort 443
# sampledPacketSize 128, sampleRate 100

# Verification: confirm agent is running and sequence numbers increase.
systemctl status hsflowd
```

Common errors: no datagrams at collector means UDP is blocked or the collector IP is wrong; `sflowtool` printing "unknown sample type" means the collector is too old for the agent's format; very high sample rates can load the CPU. Security implications: UDP export is unauthenticated by default, so restrict who can send to the collector with a firewall rule. Cleanup: stop and disable `hsflowd`, remove config, and uninstall tools.

## 5. Estimating Traffic from Samples

The fundamental estimate is: real packets = sampled packets multiplied by the sampling rate N. For bytes, multiply sampled bytes by N. Because sampling is random, the estimate has variance; the standard error falls roughly with the square root of the sample count. A few sampled packets give a poor estimate; thousands give a good one.

For security detection this has a major consequence. A high-volume event (a DDoS, a large transfer) appears clearly even at 1 in 10,000. A low-volume event (a single beacon, a slow scan) may never be sampled. Therefore sFlow is excellent for volumetric anomalies and poor for low-and-slow detection. Combine it with [[DNS-Monitoring]] and [[Connection-Monitoring]] for coverage.

## 6. Security Use Cases and Detection Engineering

- Volumetric anomaly detection: counter samples show interface bps and pps; a spike signals a flood. See [[Bandwidth-Monitoring]].
- Scan detection: many flow samples with small packet sizes and distinct destinations, even after sampling, indicate a scan.
- Topology discovery: next hop, AS, and VLAN fields reveal paths and peering.
- DDoS confirmation: sFlow from multiple points can localise where traffic enters the network.
- Exporter health: the sequence number field detects dropped datagrams; a gap during an incident can hide evidence.

> [!warning]+ Do not treat samples as exact counts
>
> A report based on sFlow must state the sampling rate and describe numbers as estimates. Entropy calculations from sampled data are biased, because rare destinations are less likely to be sampled. Use sampled entropy for trends, not absolute thresholds.

## 7. sFlow Versus NetFlow and IPFIX

| Aspect | sFlow | NetFlow v9 / IPFIX |
|---|---|---|
| Method | Statistical packet sampling | Per-flow cache with counters |
| Device cost | Very low, often hardware | Higher, memory and CPU for cache |
| Accuracy | Estimated | Exact (unless device also samples) |
| Short flows | Frequently missed | Captured |
| Visibility | Every interface, including access switches | Usually routed interfaces only |
| Standard | RFC 3176 | RFC 3954 / RFC 7011 |

The technologies complement each other. A common enterprise design enables sFlow on all access switches and IPFIX on the core routers, then correlates both in the collector.

## 8. Limitations and Failure Scenarios

- Sampling misses low-volume events by design.
- Agent or collector version mismatches can break decoding.
- UDP export can be dropped; sequence numbers reveal this but cannot recover data.
- Counter polls at long intervals smooth out short bursts.
- Some switches sample only ingress, leaving egress blind.

## 7. Sampler Algorithms and Sampling Bias

The method used to select packets matters as much as the rate. A deterministic sampler that takes every Nth packet is simple, but it can synchronise with periodic traffic and systematically miss certain flows. If a beacon sends exactly 100 packets and the sampling interval is also 100, the sampler might always select the same position in the sequence, over- or under-representing that beacon.

Random sampling avoids this synchronisation. Many agents use a hash of packet fields, such as addresses, ports, and a random seed, to decide whether to sample. This gives each packet an independent probability of selection and makes estimates statistically sound. A stable hash also lets two collectors near different parts of the network select the same packets, which helps correlate observations.

> [!important]+ Sampling bias is unavoidable
>
> Traffic sampling is not the same as a uniform random sample of all packets if short flows are affected differently from long ones. A flow consisting of three packets has a much lower chance of appearing in a 1-in-1000 sample than a flow of 10,000 packets. Any detection logic must account for this bias rather than assuming completeness.

The practical consequence is that sFlow is excellent at answering "which links are busy and which conversations are large" and poor at answering "did this specific host contact that specific address once?". For the latter, use [[DNS-Monitoring]] or [[Connection-Monitoring]].

## 8. Expanded Records and Counter Samples

sFlow v5 introduced expanded flow and counter records. An Expanded Flow Sample adds a larger interface index field and supports more flexible record layouts, which matters on chassis switches with hundreds of interfaces. An Expanded Counter Sample can include 64-bit counters, avoiding the wrap problems of 32-bit counters on high-speed links.

Counter samples deserve special attention because they are exact, not sampled. They report bytes, packets, unicast versus multicast counts, errors, discards, and queue statistics for each monitored interface. This makes them a reliable source for [[Bandwidth-Monitoring]] and for detecting physical problems, while the flow samples explain what the traffic was.

A useful detection combines both record types: counter samples show that an interface's outbound utilisation jumped to 90 percent, and flow samples show which destinations received the traffic. Neither record alone tells the whole story.

## 9. Worked Example: Confirming an Outbound Surge

Scenario: a lab collector receives sFlow from a switch and wants to confirm that a host is sending unusually large amounts of data.

1. Inspect counter samples for the host's interface and compute bps from successive byte counters.
2. Compare with a baseline from the same interface at the same hour on previous days ([[Traffic-Baselines]]).
3. Inspect flow samples for the same interval and group by source address and destination address.
4. Look for a destination that appears repeatedly in samples with large sampled packet sizes.
5. Multiply sampled byte counts by the sampling rate to estimate real volume, and state the estimate with its uncertainty.
6. Confirm with NetFlow or IPFIX from the router if available, because those provide exact counts for routed traffic.

Interpretation must be careful: if the sampling rate is 1 in 1000 and only five samples were seen, the estimate has enormous error. Require a minimum sample count before drawing conclusions, and report the sampling rate in every finding.

## 10. Common Mistakes

- Treating sampled counts as exact measurements.
- Ignoring the sampling rate exported in options or configuration.
- Assuming every switch supports egress sampling; some only sample ingress.
- Forgetting to restrict UDP/6343 at the collector, which allows spoofed records.
- Comparing sFlow estimates with NetFlow exact counts and assuming one is broken; they measure differently.

## References

- [RFC 3176: InMon Corporation's sFlow: A Method for Monitoring Traffic in Switched and Routed Networks](https://www.rfc-editor.org/rfc/rfc3176) — IETF, 2001. Accessed 2026-11-23.
- [sFlow.org Technical Specification v5](https://sflow.org/sflow_version_5.txt) — sFlow.org, 2004. Accessed 2026-11-23.
- [sflowtool Documentation](https://github.com/sflow/sflowtool) — sFlow project, current. Accessed 2026-11-23.
- [Host sFlow Project](https://github.com/sflow/host-sflow) — sFlow project, current. Accessed 2026-11-23.
- [RFC 7011: IPFIX Protocol](https://www.rfc-editor.org/rfc/rfc7011) — IETF, 2013. Accessed 2026-11-23.
