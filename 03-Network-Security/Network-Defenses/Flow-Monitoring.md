---
title: Flow Monitoring
aliases:
  - Network Flow Analysis
  - Flow Export
tags:
  - network-security
  - monitoring
  - netflow
  - telemetry
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Flow Monitoring

> [!info]+ Key idea
>
> Flow monitoring records metadata about conversations rather than every packet. A device groups packets that share key fields into a flow, counts bytes and packets, and exports small records to a collector. The result is a compact, long-lived record of who talked to whom, which is ideal for bandwidth accounting, topology discovery, and finding unusual destinations.

## 1. What Is a Flow

A flow is a unidirectional stream of packets sharing a set of matching fields. The most common definition is the 5-tuple: source IP address, destination IP address, source port, destination port, and IP protocol number. Some systems add the ingress interface and IP type of service (ToS) byte, making a 7-tuple. A unidirectional flow has one initiator and one responder; a bidirectional flow combines the two directions into one conversation.

> [!note]+ Flow versus connection
>
> A TCP connection is a stateful, operating-system-level concept with sequence numbers and a handshake. A flow is a simpler, device-level summary. One TCP connection normally produces one unidirectional flow in each direction. A UDP "flow" may have no connection at all, just packets sharing a tuple within a timeout window.

A flow expires and is exported when the device decides it is finished. Common triggers are: a TCP FIN or RST is seen (the connection closed), an inactivity timer expires (often 15 seconds to a few minutes), or a long-lived flow hits an active timeout (often 30 minutes to an hour) and is exported in pieces. Part of good flow design is choosing timeouts that balance accuracy against memory use on the device.

## 2. The Flow Record and Its Fields

A flow record carries identity fields (which conversation), counters (how much), timing (when), and routing context (where it came from). The exact field names differ between NetFlow v9, IPFIX, and sFlow, but the concepts are the same.

| Field category | Common fields | What it answers |
|---|---|---|
| Endpoints | Source/destination IP, source/destination port, protocol | Who talked to whom and on which service |
| Counters | Packet count, byte count | How much traffic moved |
| Timing | First switched, last switched, duration | When and for how long |
| Routing | Input/output interface, next hop, source/destination AS | Which path it took |
| TCP state | TCP flags cumulative OR | How the connection behaved |
| Classification | DSCP/ToS, flow direction, application ID | How traffic was prioritised or labelled |

The cumulative TCP flags field is a clever compression: the exporter ORs together all flag bits seen in the flow. A value containing SYN and ACK but no FIN suggests a connection that opened and never closed cleanly. A value containing only SYN suggests a half-open connection, which is a classic scan or SYN-flood signature.

## 3. Pipeline and Sensor Placement

Flow export fits the four-stage pipeline from [[Network-Monitoring-Fundamentals]]. The sensor is usually a router or Layer 3 switch that already forwards the traffic, so no extra tap is needed. The collector receives UDP-exported records, and analysis turns them into reports and alerts.

```mermaid
flowchart LR
    LAN["LAN hosts"] --> R1["Distribution router: flow exporter"]
    DMZ["DMZ servers"] --> R2["Edge router: flow exporter"]
    R1 --> COL["Flow collector: receives and decodes templates"]
    R2 --> COL
    COL --> STORE["Time-series store"]
    STORE --> REP["Reports: top talkers, applications, destinations"]
    STORE --> ALERT["Alerts: new destination, scan, volume spike"]
```

Sensor placement determines coverage. A router at the network edge sees north-south traffic (in and out of the internet or WAN). A distribution switch sees traffic between VLANs. Traffic that stays inside one VLAN (east-west) never passes a routed interface and is invisible to flow export unless the switch itself supports hardware flow monitoring. This is one of the strongest arguments for [[Microsegmentation]] monitoring at the host level.

## 4. Comparison of the Three Flow Technologies

| Property | NetFlow v9 | IPFIX | sFlow |
|---|---|---|---|
| Defining document | RFC 3954 | RFC 7011 | RFC 3176 |
| Sampling | Usually all flows (device dependent) | Usually all flows (device dependent) | Statistical packet sampling by design |
| Record model | Template-based | Template-based, extensible Information Elements | Fixed sample records |
| Transport | UDP, commonly port 2055/9995/9996 | UDP, commonly port 4739 | UDP, commonly port 6343 |
| Strength | Mature, widely supported on routers | Standardised, extensible, vendor-neutral | Very low overhead at high speed, switch-native |
| Weakness | Cisco-originated, limited extension | Newer, varied implementation support | Sampling can miss small or short flows |

The choice is a trade-off. NetFlow and IPFIX give accurate per-flow byte counts at moderate speeds. sFlow gives a statistical picture at very high speeds with almost no device cost. For security detection, sampled data can still reveal volume anomalies and scans, but it may miss a single low-volume beacon. See the dedicated notes [[NetFlow]], [[IPFIX]], and [[sFlow]] for header-level detail.

## 5. Security Value of Flow Data

Flow records are not just for billing. They answer several security questions well:

- New or rare destinations. A workstation contacting an IP in a country it has never touched is a strong indicator of command-and-control traffic.
- Scanning. One source contacting many destinations or many ports within a short window, especially with tiny byte counts, suggests [[Port-Scanning]].
- Beaconing. Repeated small connections to the same destination at regular intervals suggest malware check-in.
- Data exfiltration. A host sending far more bytes out than it receives, particularly to an unusual destination, suggests [[Data-Exfiltration]].
- Lateral movement. A host suddenly communicating with many internal hosts it never contacted before suggests [[Lateral-Movement]].
- Sensor or exporter failure. A sudden drop in flows/sec usually means a device stopped exporting, not that traffic stopped.

Detecting these requires baselines ([[Traffic-Baselines]]) and statistics such as unique destination count and entropy ([[Network-Anomaly-Detection]]).

## 6. Metrics Derived from Flows

- bps from flows: sum of byte counts in an interval multiplied by 8 and divided by the interval length.
- pps from flows: sum of packet counts divided by the interval.
- flows/sec: count of new records per second, useful as a health metric and a scan indicator.
- Unique destinations: count of distinct destination IPs per source. A sharp rise is a scan or DGA signal.
- Entropy: randomness of the destination distribution, defined in [[Network-Monitoring-Fundamentals]].

> [!important]+ Sampling changes the math
>
> If an exporter samples one packet in N, byte and packet counts must be multiplied by N to estimate real traffic. Shannon entropy computed from sampled data is biased toward undercounting rare destinations. Treat numbers from sampled flows as estimates, not exact measurements.

## 7. Practical Lab Example with nfdump

`nfdump` is a common open-source tool suite (with `nfcapd` as collector) for NetFlow and IPFIX. Assume version 1.6.x on Ubuntu 24.04. All commands are illustrative and use lab ranges only.

```bash
# Purpose: start a collector listening for NetFlow on UDP/2055, writing daily files.
# Syntax: nfcapd -p <port> -w <dir> -D
# Privileges: normal user for unprivileged ports; root for port < 1024.
nfcapd -p 2055 -w /tmp/nfdata -D

# Purpose: read the newest flow file and list top talkers by bytes.
# Syntax: nfdump -R <dir> -s srcip/bytes
nfdump -R /tmp/nfdata -s srcip/bytes
# Example output (illustrative):
# Src IP Address        Flows  Bytes
# 192.168.56.10            42  8.4 M
# 192.168.56.20            11  1.2 M

# Purpose: find flows from one lab host to more than 20 distinct destinations.
nfdump -R /tmp/nfdata 'src ip 192.168.56.10' -s dstip/packets | head -25

# Verification: check the collector is receiving data.
ls -l /tmp/nfdata
```

Common errors: no files appear means the exporter is not configured or the port/address is wrong; "unknown record type" usually indicates a template decoding problem. Security implications: flow files reveal internal topology and should be access-controlled. Cleanup: stop `nfcapd` with `kill` using its PID file and remove lab data.

## 8. Limitations and Failure Scenarios

Flow data has blind spots you must state explicitly in any report:

- Payload is absent, so content-based detection is impossible.
- Same-VLAN traffic is invisible without switch-level support.
- Sampling misses short flows and can distort entropy.
- Exporter CPU or memory pressure can cause dropped records, which look like a traffic drop.
- Clock skew between exporters corrupts time-based correlation; NTP is mandatory.

## 9. Worked Example: Detecting a Scan from Flow Records

A concrete example shows why flow fields matter. Imagine a lab workstation at `192.168.56.10` and a collection of lab servers in the same subnet. Over one minute, the collector receives records with these properties:

| src IP | dst IP | dst port | protocol | packets | bytes | TCP flags |
|---|---|---|---|---|---|---|
| 192.168.56.10 | 192.168.56.21 | 22 | TCP | 1 | 60 | SYN |
| 192.168.56.10 | 192.168.56.21 | 80 | TCP | 1 | 60 | SYN |
| 192.168.56.10 | 192.168.56.22 | 22 | TCP | 1 | 60 | SYN |
| 192.168.56.10 | 192.168.56.23 | 443 | TCP | 1 | 60 | SYN |

Each record individually is uninteresting. Aggregated, the pattern is clear: one source, many destinations and ports, one small packet each, SYN only, no response. This is the signature of a TCP SYN scan ([[Port-Scanning]]). A detection rule built on flow data only needs three features: distinct destination count, distinct port count, and an average packet count near one.

Contrast that with a different pattern: one source, one destination, one port, every five minutes, with 200 bytes each time. That is beaconing, not scanning. The distinguishing feature is not volume but regularity and concentration. A rule that alerts on "many destinations" misses it; a rule on inter-arrival variance catches it. This is why [[Network-Anomaly-Detection]] uses multiple features rather than one threshold.

> [!important]+ Flow records need the flags field
>
> A flow template that exports only addresses, ports, bytes, and packets cannot distinguish a completed connection from a half-open one. When designing an exporter for security use, include the cumulative TCP flags Information Element. Without it, scan detection becomes much weaker.

## 10. Flow Retention, Storage, and Rollups

Flow data is small enough to keep for a long time, but not infinite. A router with 5,000 flows per second producing roughly 100 bytes per record generates about 43 GB per day before compression. Most collectors compress aggressively, but planning is still required.

A common approach is tiered retention:

- Raw records for 7 to 30 days, searchable in full detail.
- Hourly rollups for 90 days, grouped by source, destination, port, and protocol.
- Daily rollups for one year, grouped by application or interface.

Rollups trade detail for longevity. An hourly rollup can answer "did traffic from this host spike?" but not "which exact port was scanned?". Keep the raw tier long enough to cover your incident investigation window, which is typically at least as long as the time between compromise and discovery.

Storage sizing should be calculated, not guessed: records per second multiplied by average record size multiplied by seconds per day. Then add a factor for compression and a safety margin for growth. Monitoring the collector's disk is part of [[Network-Monitoring-Fundamentals]], because a full disk means silent data loss exactly when an incident is in progress.

## 11. Where Flow Fits Among Other Sources

| Question | Best source | Reason |
|---|---|---|
| What was in this session? | PCAP | Payload available |
| Which host talked to the most peers? | Flow or Zeek | Aggregated conversation data |
| Was the connection closed cleanly? | Zeek conn.log | Session state and history |
| Is a link saturated? | Interface counters | Exact byte counts |
| Which domain was queried? | Zeek dns.log | Name-level detail |

The practical conclusion is that flow monitoring is the wide-angle lens of network observation. It covers a lot of ground for a low cost and keeps history, but it cannot replace the microscope of packet capture or the session semantics of Zeek. Build detections that exploit what flows are good at, and route deeper questions to the other sources.

## References

- [RFC 3954: Cisco Systems NetFlow Services Export Version 9](https://www.rfc-editor.org/rfc/rfc3954) — IETF, 2004. Accessed 2026-11-23.
- [RFC 7011: Specification of the IP Flow Information Export (IPFIX) Protocol](https://www.rfc-editor.org/rfc/rfc7011) — IETF, 2013. Accessed 2026-11-23.
- [RFC 3176: InMon Corporation's sFlow: A Method for Monitoring Traffic in Switched and Routed Networks](https://www.rfc-editor.org/rfc/rfc3176) — IETF, 2001. Accessed 2026-11-23.
- [nfdump Documentation](https://github.com/phaag/nfdump) — nfdump project, current. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
