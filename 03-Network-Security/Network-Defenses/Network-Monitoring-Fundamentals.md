---
title: Network Monitoring Fundamentals
aliases:
  - Network Monitoring
  - Monitoring Pipeline
tags:
  - network-security
  - monitoring
  - detection
  - telemetry
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Monitoring Fundamentals

> [!info]+ Key idea
>
> Network monitoring is the continuous collection, correlation, and interpretation of evidence about what a network is doing so that faults, performance problems, and security incidents are found quickly. Every monitoring system, whether it captures full packets, exports flows, or reads logs, follows the same four-stage pipeline: sensors produce data, a collector stores it, analysis turns it into meaning, and alerting notifies people or systems.

## 1. Why Monitoring Exists

A network can be designed well and still fail in production. Cabling breaks, interfaces saturate, routing changes, devices misconfigure, and attackers misuse legitimate protocols. Without visibility, the first sign of a problem is a phone call from an angry user or, worse, a data-breach notification. Monitoring is the detective layer of the defence model: it does not block traffic, but it shortens the time between something going wrong and someone understanding it.

The objectives of network monitoring fall into three groups that overlap with the [[Confidentiality-Integrity-and-Availability| CIA triad]]:

- Availability: is the network up, reachable, and fast enough? Interface errors, latency, packet loss, and device reachability answer this.
- Integrity and confidentiality: is traffic following expected paths and policies? Unexpected destinations, unusual protocols, and policy violations answer this.
- Accountability: can we reconstruct what happened? Logs, flows, and captures provide the evidence for incident response and forensics.

> [!tip]+ Terminology used throughout this section
>
> A sensor is a device or process that observes traffic (a SPAN port, a TAP, a router exporting flows, a host agent). A collector receives and stores sensor data. Analysis applies statistics, rules, or models to find meaning. Alerting turns a finding into a notification. A metric is a number sampled over time (for example packets per second). An event is something that happened at a point in time (a TCP connection, a DNS query).

## 2. The Four-Stage Monitoring Pipeline

Almost every monitoring system is a variation of the same architecture. Understanding this pipeline once makes the later notes on [[Packet-Capture]], [[Flow-Monitoring]], and [[Network-Telemetry]] much easier, because each is simply a different kind of sensor feeding the same collector-analysis-alert chain.

```mermaid
flowchart LR
    subgraph SENSORS["Stage 1 - Sensors"]
        TAP["Network TAP or SPAN port"]
        ROUTER["Router or switch exporting flows"]
        HOST["Host agent and system logs"]
        DNS["DNS and DHCP server logs"]
    end
    subgraph COLLECT["Stage 2 - Collector and storage"]
        COL["Collector: receives, timestamps, normalizes"]
        DB["Time-series DB and log index"]
    end
    subgraph ANALYZE["Stage 3 - Analysis"]
        RULES["Rules and signatures"]
        STATS["Statistics and baselines"]
        ML["Anomaly models"]
    end
    subgraph ALERT["Stage 4 - Alerting and response"]
        AL["Alert: ticket, email, webhook"]
        DASH["Dashboards and reports"]
        IR["Incident response"]
    end
    TAP --> COL
    ROUTER --> COL
    HOST --> COL
    DNS --> COL
    COL --> DB
    DB --> RULES
    DB --> STATS
    DB --> ML
    RULES --> AL
    STATS --> AL
    ML --> AL
    AL --> DASH
    AL --> IR
```

In a small lab the four stages can run on one Ubuntu virtual machine: `tcpdump` or `dumpcap` as the sensor, a directory of PCAP files as storage, `tshark` plus a Python script as analysis, and an email or console message as alerting. In an enterprise the stages are separate tiers that scale independently: dozens of sensors feed a clustered collector, data is sharded by time, and analysis runs as both real-time rules and nightly batch jobs.

> [!important]+ Coverage is a design decision, not an accident
>
> A sensor only sees traffic that physically passes it. A SPAN port on one switch does not show traffic on another switch. A NetFlow-enabled router sees routed traffic but not same-VLAN (east-west) traffic that never crosses it. [[Network-Segmentation]] therefore changes what you must monitor: every trust boundary needs an observation point.

## 3. The Three Primary Evidence Sources

### 3.1 Full packet capture

Full packet capture records every frame observed, including headers and payloads. It offers the highest fidelity: an analyst can replay a session, extract a file, or inspect a malformed field. The trade-off is volume and privacy. A busy 10 Gbps link can produce terabytes per day, and payloads may contain personal data or credentials. Full capture is usually deployed at selected choke points and retained for a short window, while metadata is kept longer. See [[Packet-Capture]].

### 3.2 Flow records

A flow is a unidirectional sequence of packets sharing key fields such as source IP, destination IP, source port, destination port, and protocol (the "5-tuple"). Devices summarise flows into small records and export them with NetFlow, IPFIX, or sFlow. Flow data is compact, privacy-friendlier, and ideal for "who talked to whom, when, and how much" questions, but it cannot show payload or individual packet timing. See [[Flow-Monitoring]], [[NetFlow]], [[IPFIX]], and [[sFlow]].

### 3.3 Logs and telemetry

Devices generate events: firewall permits and denies, DHCP leases, DNS queries, authentication results, and Zeek connection summaries. Streaming telemetry pushes structured data from devices continuously rather than waiting to be polled. Logs are the richest source for "what did the service decide" questions. See [[Network-Log-Analysis]] and [[Network-Telemetry]].

| Source | Sees payload? | Volume | Best question it answers | Retention typical |
|---|---|---|---|---|
| Full packet capture | Yes | Very high | What exactly was in this session? | Hours to days |
| Flow records | No | Low to medium | Who talked to whom and how much? | Weeks to months |
| Logs and telemetry | No (usually) | Medium | What did the device decide or observe? | Months to years |

## 4. Key Metrics and What They Mean

Monitoring turns raw observations into numbers. The following metrics appear repeatedly in this section and in [[Bandwidth-Monitoring]], [[Latency-Monitoring]], and [[Traffic-Baselines]].

- pps (packets per second): the rate of packets. High pps with small packets signals scanning or a flood; a router forwards a fixed number of packets per second, so pps exhaustion can occur before bandwidth is full.
- bps (bits per second): the rate of bits, also called bandwidth or throughput. Interface utilisation is bps divided by link capacity.
- flows/sec: the number of new flow records created per second. A sudden spike can indicate a scan or a worm spreading; a drop can mean a sensor or exporter has failed.
- RTT (round-trip time): how long a packet takes to reach a destination and return. Growing RTT suggests congestion or a longer path.
- Retransmission rate: the fraction of TCP segments sent again because an acknowledgement was missing. A rising rate indicates loss. See [[TCP-Retransmission]].
- DNS query rate: queries per second per client or per server. Abnormally high or regular rates suggest DGA (domain generation algorithm) activity or tunneling. See [[DNS-Monitoring]].
- Unique destinations: the count of distinct remote addresses contacted by a host in a window. A large jump is a strong scan or exfiltration indicator.
- Entropy: a measure of randomness in a distribution (here, usually the destinations, ports, or domain names a host contacts). Low entropy means repeated contacts to few targets (beaconing); high entropy means many random targets (scanning or DGA). Shannon entropy is computed as H = -sum(p_i * log2(p_i)), where p_i is the probability of value i.

Entropy is popular because it compresses a distribution into one number that can be tracked over time. For example, if a host normally contacts 5 destinations with most traffic to one of them, its destination entropy is low. If it suddenly contacts 500 distinct destinations almost evenly, entropy rises sharply and an alert is justified.

## 5. Detection, Limitations, and Failure Modes

Monitoring has an attack surface of its own. An attacker who knows where sensors sit can avoid them, flood them to cause blind spots, or tamper with the collected data.

- Sensor evasion: an attacker uses encryption or moves east-west traffic away from the monitored choke point. Mitigation is distributed sensing and metadata that survives encryption (sizes, timing, destinations).
- Collector overload: a DDoS can fill the collector's disk or CPU exactly when evidence is most needed. Mitigation is rate limiting, sampling, separated storage, and alerting on collector health.
- Time skew: if sensors disagree on the clock, correlation fails. Network Time Protocol (NTP) synchronisation is a prerequisite; see [[NTP]]. Every serious investigation starts by checking timestamps.
- Insider tampering: logs stored on the same device an attacker controls can be deleted. Mitigation is forwarding logs to a write-once or separately administered collector.
- False confidence: monitoring shows what it observes, not everything that exists. Unknown assets and unmonitored VLANs are the classic blind spot, which is why [[Automated-Network-Inventory]] matters.

> [!warning]+ Monitoring during incident response
>
> Never assume a quiet dashboard means a quiet network. During an incident, validate that sensors are still exporting by checking sequence numbers and last-seen timestamps before concluding that an attack has stopped.

## 6. Practical First Steps in a Lab

A first monitoring lab on Ubuntu 24.04 with a single internal network (`192.168.56.0/24`) can be built with a few commands. All examples below are illustrative and were not executed against a live network.

```bash
# Purpose: confirm which interface sees lab traffic before capturing.
# Syntax: ip -br link
# Privileges: normal user.
ip -br link
# Example output (illustrative):
# lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK>
# enp0s8           UP             08:00:27:aa:bb:cc <BROADCAST,MULTICAST,UP>

# Purpose: capture lab traffic to a file for later analysis.
# Syntax: sudo tcpdump -i <interface> -w <file> -c <count> <filter>
# Privileges: root or CAP_NET_RAW (capture requires raw sockets).
sudo tcpdump -i enp0s8 -w /tmp/lab.pcap -c 500 'net 192.168.56.0/24'
# Expected output: "listening on enp0s8, link-type EN10MB" then a packet count on exit.
# Verification: tcpdump -r /tmp/lab.pcap -nn | head confirms readable packets.
```

Common errors: "No suitable device found" means the interface name is wrong; "permission denied" means root capabilities are missing; an empty capture means the interface is not on the path of the traffic (check SPAN or use the correct virtual adapter).

Security implications: capture sees payloads. Keep PCAP files inside the lab, restrict file permissions with `chmod 600`, and never capture third-party traffic. Cleanup: stop the capture with Ctrl+C and delete files with `shred -u` if they contain sensitive test data.

## 7. Where This Section Goes Next

The remaining notes in this section expand each source: [[Packet-Capture]] covers full-fidelity capture and Wireshark filtering, [[Flow-Monitoring]] and its three protocol notes cover metadata export, [[Network-Telemetry]] covers streaming, [[Bandwidth-Monitoring]] and [[Latency-Monitoring]] cover performance, [[Traffic-Baselines]] and [[Network-Anomaly-Detection]] cover detection, and [[Network-Log-Analysis]], [[DNS-Monitoring]], [[Connection-Monitoring]], and [[Suspicious-Traffic-Detection]] cover investigation. Section F then automates these tasks with Python.

## 8. Applied Design: Monitoring a Small Office

A concrete design makes the pipeline tangible. Consider a small office with one internet router, a distribution switch, three VLANs (staff, servers, guest), and about forty hosts. The goal is to detect outages, bandwidth abuse, and basic security incidents without a large budget.

The first decision is where to place sensors. Each trust boundary identified in the threat model needs an observation point. A practical placement plan looks like this:

| Observation point | Sensor type | Data produced | Primary question |
|---|---|---|---|
| Router WAN interface | NetFlow or IPFIX export | Flow records | What enters and leaves the office? |
| Distribution switch uplink | SPAN to a Zeek sensor | Connection and DNS logs | What do internal hosts talk to? |
| Server VLAN | sFlow on the switch | Sampled packets and counters | Is a server under load or flooding? |
| DNS server | Query logging | DNS event log | Which names are being resolved? |
| Core devices | SNMPv3 or streaming telemetry | Counters and state | Are links and devices healthy? |

Notice that no single point sees everything. Guest-to-guest traffic inside one VLAN is invisible to a router exporting flows, which is why the switch-level sFlow sensor matters. The Zeek sensor on the uplink sees traffic between VLANs because that traffic is routed. This directly reflects the east-west and north-south distinction described in [[East-West-Traffic]] and [[North-South-Traffic]].

The second decision is retention. Full packet capture is expensive, so a common pattern is a short, high-fidelity window and a long metadata window:

- PCAP on the Zeek sensor: 24 to 72 hours, or until the disk fills, with older files deleted first.
- Zeek logs: 30 to 90 days, compressed daily.
- Flow records: 6 to 12 months in rollups, with detailed records for 30 days.
- Telemetry counters: 13 months at 5-minute resolution for year-over-year capacity comparison.

These numbers are illustrative starting points, not universal rules. Retention is a budget decision driven by disk cost and legal requirements. The key principle is that the highest-fidelity data has the shortest life, because it is the most expensive and the most privacy-sensitive.

The third decision is what to alert on immediately versus what to review periodically. Immediate alerts should be high-confidence and actionable: a link down, a BGP neighbour lost, a host contacting a known malicious destination, or a sudden tenfold traffic increase. Periodic review suits trends: weekly top-talker changes, new open ports, and rising error rates. Mixing the two causes alert fatigue, a failure mode explored in [[Security-Alert-Automation]].

```mermaid
flowchart TD
    A["Threat model and trust boundaries"] --> B["Choose observation points"]
    B --> C["Choose sensor type per point"]
    C --> D["Set retention per data type"]
    D --> E["Define immediate alerts"]
    D --> F["Define periodic reviews"]
    E --> G["Document and test"]
    F --> G
```

## 9. Measuring Whether Monitoring Works

A monitoring system that is never tested is an assumption. Three practical measures help.

Mean time to detect (MTTD) is the average time between an event occurring and an alert being raised. Measure it in the lab by generating a known anomaly at a recorded time and noting when the alert appears. A shrinking MTTD means the design is improving.

Coverage is the fraction of assets and trust boundaries actually observed. Compute it from the inventory ([[Automated-Network-Inventory]]): if forty hosts exist but flows are only exported from one router, coverage of same-VLAN traffic may be zero. Coverage matters more than the sophistication of any single sensor.

Sensor health is the simplest and most neglected measure. Track last-seen timestamps, sequence-number gaps in flow exports, disk free space on collectors, and process uptime. Alert on monitoring failure itself. A quiet dashboard is ambiguous until you know the sensors are alive.

> [!important]+ Test the pipeline end to end
>
> Once a month, generate a harmless lab event that should trigger each major alert path: a link-down simulation in a test VLAN, a scan from a lab VM, a high DNS query rate. Confirm that the sensor sees it, the collector stores it, the rule fires, and the notification arrives. A break at any stage makes the other stages irrelevant.

## 10. Common Mistakes and Misconceptions

- Assuming more data means better detection. Unindexed, unreviewed data is a cost, not a capability. Start with questions and collect only what answers them.
- Treating a single source as truth. Every source has blind spots; correlation is the defense.
- Ignoring clocks. Without NTP, event ordering across sensors is unreliable and investigations stall.
- Forgetting privacy. Payload capture and DNS logs can contain personal data. Define access controls and retention before collecting, not after.
- Building for the largest network you can imagine. Start with the lab, prove the pipeline, then scale each stage that becomes a bottleneck.

## References

- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST, 2024. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
- [RFC 3954: Cisco Systems NetFlow Services Export Version 9](https://www.rfc-editor.org/rfc/rfc3954) — IETF, 2004. Accessed 2026-11-23.
- [RFC 7011: Specification of the IP Flow Information Export (IPFIX) Protocol](https://www.rfc-editor.org/rfc/rfc7011) — IETF, 2013. Accessed 2026-11-23.
