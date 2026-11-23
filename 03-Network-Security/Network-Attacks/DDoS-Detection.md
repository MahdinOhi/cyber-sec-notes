---
title: DDoS Detection
aliases:
  - DDoS Detection Engineering
  - DDoS Signal Analysis
  - Denial of Service Detection
tags:
  - network-security
  - denial-of-service
  - detection
  - monitoring
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# DDoS Detection

> [!info]+ Key idea
>
> DDoS detection compares live traffic and resource metrics against a learned baseline, then combines several independent signals — volume, packet rate, flow behaviour, protocol balance, and application metrics — before declaring an incident. Good detection engineering values early, trustworthy signals over a single clever threshold.

## 1. What detection must achieve

A detection system must answer three questions quickly: is something abnormal happening, what kind of attack is it, and where should mitigation be applied. It must do this without drowning operators in false alarms and without missing slow, low-rate attacks that stay below naive thresholds.

The classic model is: collect telemetry, build a baseline, compute deviation, correlate signals, and raise an alert that triggers a response. [[DoS-Fundamentals]] describes the attack classes; this note describes how to recognise them. [[DDoS-Mitigation]] describes what happens after detection.

> [!warning+] Defensive scope
>
> This note is about observing and analysing traffic, including in a lab. Wireshark display filters and IDS rules here are defensive analysis tools. Do not use them to target public systems.

## 2. Telemetry sources

| Source | What it provides | Strength | Limitation |
|---|---|---|---|
| Link counters (SNMP) | bps and pps per interface | Cheap, always available | No per-flow detail |
| NetFlow / IPFIX | Flow records with addresses, ports, protocol, bytes, packets | Good for traffic composition and top talkers | Sampled in high-speed networks |
| sFlow | Sampled packet headers | Scales to very high speeds | Sampling loses small flows |
| Packet capture / IDS | Full headers and payloads, signatures | Deep visibility | Expensive at high volume |
| DNS and web logs | Queries, URIs, status codes, latency | Best for application-layer attacks | Requires application cooperation |
| Host and device metrics | CPU, memory, table occupancy | Detects the actual impact | Appears late, after resources are stressed |

NetFlow was developed by Cisco; IPFIX is the IETF standard (RFC 7011) derived from it. sFlow is specified in RFC 3176. Using more than one source is essential because each attack class is most visible in a different source.

## 3. Detection pipeline

```mermaid
flowchart TB
    T["Telemetry: SNMP, IPFIX, sFlow, logs"] --> C["Collectors and message bus"]
    C --> B["Baseline model: normal bps, pps, flows/s, URI mix"]
    C --> A["Streaming analytics: rate and distribution checks"]
    B -->|"expected range"| A
    A --> S["Scoring and correlation engine"]
    S -->|"score above threshold"| AL["Alert with attack class and scope"]
    AL --> P["Response: filter, divert, rate-limit"]
    S -->|"below threshold"| LOG["Store for trend analysis"]
```

The collectors normalise data from different devices. The baseline model holds what "normal" looks like for a specific time of day and day of week. Streaming analytics computes rates and distributions. The correlation engine combines signals so that a single odd metric does not create an alert. The output is an actionable alert that names the likely attack class, which determines the mitigation choice.

## 4. Signals by attack class

### 4.1 Volumetric signals

- Interface bps and pps above the expected range for the time of day.
- A high ratio of incoming to outgoing traffic, or unsolicited responses from servers the victim never contacted.
- Concentration on one destination address or prefix.
- Traffic from many new source prefixes, or from a small number of very active sources.

### 4.2 Protocol signals

- SYN-only segments far above baseline, or a high SYN-to-ACK ratio.
- Many tiny packets, raising pps faster than bps.
- Unusual protocol mix, for example UDP dominating a web-only service.
- Fragmentation rates above baseline ([[Fragmentation-Based-Attacks]]).

### 4.3 Application-layer signals

- Requests per second per URI and per source above baseline.
- Falling cache-hit ratio and a rise in unique query strings.
- Latency percentiles rising while request rate is only moderately elevated.
- Repeated user-agent strings or header combinations across many sources.

## 5. Baselines and thresholds: illustrative calculations

All numbers are invented lab examples.

### 5.1 Static threshold

```text
Normal link use: 800 Mbps with a standard deviation of 50 Mbps
Static alert threshold: 1200 Mbps sustained for 2 minutes
Attack traffic of 1500 Mbps triggers in well under a minute.
Problem: a quiet day at 300 Mbps can hide a 400 Mbps attack (doubling),
and a busy legitimate event at 1300 Mbps causes a false alarm.
```

### 5.2 Statistical (z-score) threshold

```text
z = (observed - mean) / standard deviation
Observed = 1000 Mbps, mean = 800 Mbps, sigma = 50 Mbps -> z = 4
Alert when z > 3 for more than 60 seconds.

If a legitimate event raises the mean to 950 Mbps and sigma to 80 Mbps,
the same 1000 Mbps gives z = 0.625 -> no alert.
```

A baseline that adapts to time of day and day of week reduces both missed attacks and false alarms. The cost is complexity and the need to avoid "learning" an attack into the baseline — models should freeze or raise thresholds during a known incident.

### 5.3 Rate and ratio thresholds

```text
SYN rate per source: alert above 100 SYNs/s (detects a single flooder)
SYN-to-ACK ratio: alert when SYNs exceed ACKs by 5:1 over 10 s
DNS responses to requests at the victim: alert when ratio > 3:1
Cache-hit ratio: alert when it drops from 90% to below 60% in 5 minutes
```

Ratios are powerful because they capture the structure of an attack rather than absolute volume. A reflection attack produces many responses for few requests; a SYN flood produces many SYNs for few ACKs.

### 5.4 Entropy as a signal

Entropy measures how spread out values are. Source-address entropy is high when traffic comes from many different addresses and low when one address dominates. A sudden change in entropy — either direction — can indicate a botnet arriving or a single host flooding. It should be a secondary signal because address translation and legitimate events also change entropy.

## 6. Detection engineering practice

1. Define the asset and the attack classes that matter to it. A DNS server needs different rules from a web application.
2. Inventory available telemetry and confirm that each class is observable.
3. Collect at least a representative baseline window, including busy periods.
4. Start with simple thresholds, measure false positives, then add statistical or ratio-based checks.
5. Write rules with clear names, severity, and a runbook link.
6. Tune with prepared PCAPs and lab-generated traffic, never with production attacks.
7. Review alerts monthly; remove rules that never fire or always fire.

An alert is useful only if it carries context: affected destination, bps/pps, top sources, protocol breakdown, and a suggested first action. [[Network-Security-Monitoring]] and [[Anomaly-Based-Detection]] in Module 3 develop these ideas further.

## 7. Rule concepts

Suricata rule for a high SYN rate from one source:

```text
alert tcp any any -> $HOME_NET any (msg:"LAB Possible SYN flood"; flags:S; threshold: type both, track by_src, count 100, seconds 1; sid:900001; rev:1;)
```

Suricata rule for a UDP amplification response arriving at the lab network:

```text
alert udp any any -> $HOME_NET any (msg:"LAB Possible amplification response large UDP"; dsize:>1000; threshold: type limit, track by_dst, count 5, seconds 10; sid:900041; rev:1;)
```

`dsize:>1000` selects large UDP payloads typical of DNS or NTP amplification replies; `threshold ... track by_dst, count 5, seconds 10` limits alerts so one flood does not produce thousands of events. Privileges for both: read access to the monitored interface and appropriate rule loading. Expected output: alerts in EVE JSON with source and destination addresses. Common errors: encrypted traffic hides HTTP and DNS details, and sampled NetFlow may miss short flows. Verify by replaying prepared PCAPs and confirming that known events alert while normal lab traffic does not.

## 8. Limitations and failure modes

- Sampling can miss the early stage of an attack or small application-layer attacks.
- Encrypted traffic limits payload inspection; metadata and volume become more important.
- Adaptive baselines can be poisoned if an attack is allowed to continue long enough.
- Over-sensitive rules create alert fatigue, causing operators to ignore real incidents.
- A detection system itself can be exhausted; it needs capacity planning like any other service.

## 9. Related notes

- [[DoS-Fundamentals]] — attack classes and capacity maths.
- [[DDoS-Mitigation]] — the response side.
- [[SYN-Flood]], [[DNS-Amplification]], [[HTTP-Flood]] — the attacks these signals detect.
- [[Network-Signature-Based-Detection]], [[Anomaly-Based-Detection]] — planned Module 3 detail.
- [[Flow-Monitoring]], [[NetFlow]] — telemetry foundations in Module 3.
- [[IDS-Fundamentals]] — IDS concepts and alert pipelines.

## References

- [RFC 7011: Specification of the IP Flow Information Export (IPFIX) Protocol for the Exchange of Flow Information](https://www.rfc-editor.org/rfc/rfc7011) — IETF, 2013. Accessed 2026-11-23.
- [RFC 3176: InMon Corporation's sFlow: A Method for Monitoring Traffic in Switched and Routed Networks](https://www.rfc-editor.org/rfc/rfc3176) — IETF, 2001. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/suricata-7.0.0/) — Open Information Security Foundation, 7.x. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/) — Zeek Project, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Network Denial of Service, T1498](https://attack.mitre.org/techniques/T1498/) — MITRE, current. Accessed 2026-11-23.
