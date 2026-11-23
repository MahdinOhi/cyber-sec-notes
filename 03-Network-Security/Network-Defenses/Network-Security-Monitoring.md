---
title: Network Security Monitoring
aliases:
  - NSM
  - Security monitoring
  - Network monitoring for security
tags:
  - network-security
  - monitoring
  - detection
  - siem
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Security Monitoring

> [!info]+ Key idea
>
> Network security monitoring (NSM) is the practice of collecting and analysing network telemetry continuously so that attacks can be detected, investigated, and understood. It combines packet capture, flow records, IDS alerts, logs, and baselines into a single operational picture.

> [!important]+ Where this note sits
>
> This note connects the IDS notes in this section to the monitoring notes later in Module 3: [[Network-Monitoring-Fundamentals]], [[Packet-Capture]], [[Flow-Monitoring]], [[NetFlow]], [[Traffic-Baselines]], and [[Suspicious-Traffic-Detection]]. It focuses on the security purpose of monitoring rather than performance measurement.

---

## 1. What NSM Is For

Traditional network monitoring answers operational questions: is the link up, is it fast, is anything overloaded? Network security monitoring answers different questions: is anyone attacking us, is anyone inside who should not be, and what happened during an incident?

NSM is built on a simple premise: you cannot defend what you cannot see. Attacks leave traces in network data, in the form of unusual connections, unexpected DNS queries, strange TLS certificates, or large transfers. Collecting that data before you need it means that when an incident happens, the evidence already exists.

> [!note]+ NSM versus SIEM
>
> NSM is a practice focused on network-derived evidence. A SIEM (Security Information and Event Management system) is a tool category that centralizes logs and alerts from many sources, including but not limited to the network. Many NSM programmes feed a SIEM. [[Alert-Correlation]] explains what the central system does with the data.

---

## 2. The Telemetry Sources

A mature NSM programme collects several complementary types of data.

- Full packet capture. Complete copies of packets, stored for a period, allowing retrospective analysis. See [[Packet-Capture]]. This is the richest evidence but the most expensive to store.
- Flow records. Summaries of conversations, such as NetFlow or IPFIX, recording who talked to whom, when, for how long, and how much data. Much cheaper to store than full packets. See [[Flow-Monitoring]], [[NetFlow]], and [[IPFIX]].
- IDS alerts. Precise events from signature engines such as Suricata. See [[Network-Signature-Based-Detection]].
- Protocol logs. Structured records from Zeek covering connections, DNS, HTTP, TLS, and more. See [[Network-Based-IDS]].
- Host logs. Authentication, process, and file events from endpoints. See [[Host-Based-IDS-Network]].
- Baselines and statistics. Models of normal volume, timing, and destinations. See [[Traffic-Baselines]].

| Source | Detail | Storage cost | Retention | Best for |
|---|---|---|---|---|
| Full packets | Very high | Very high | Days | Deep forensics |
| Flow records | Medium | Low | Months | Long-term trends, lateral movement |
| IDS alerts | High | Low | Months | Known attacks |
| Zeek logs | High | Medium | Weeks to months | Context and hunting |
| Host logs | High | Medium to high | Weeks to months | Attribution |

No single source is sufficient. Packets are too expensive to keep for months; flows lack payload detail; alerts only cover known patterns. Layering them is the practical answer.

---

## 3. The NSM Architecture

A typical architecture has collection, transport, storage, and analysis layers.

```mermaid
flowchart TD
    subgraph Collection
        TAP["TAP / SPAN points"]
        SEN["Suricata and Zeek sensors"]
        FLOW["Flow exporters on routers"]
        HOST["Host log agents"]
    end
    TAP --> SEN
    SEN --> BUS["Log transport / message bus"]
    FLOW --> BUS
    HOST --> BUS
    BUS --> STORE["Central store<br/>SIEM or log platform"]
    STORE --> CORR["Correlation and<br/>analytics"]
    CORR --> DASH["Dashboards and<br/>incident queue"]
    STORE --> PCAP["Packet archive<br/>for retrospective review"]
```

Explanation of the layers:

1. Collection points (taps, SPAN ports, routers exporting flows, and host agents) produce the raw data.
2. Sensors such as Suricata and Zeek turn packets into alerts and structured logs.
3. A transport layer moves data reliably to the centre, buffering during outages.
4. A central store retains the data and supports search.
5. Correlation and analytics ([[Alert-Correlation]]) turn data into incidents.
6. Dashboards and an incident queue support analysts, while a packet archive allows deep retrospective investigation.

---

## 4. The Analyst Workflow

NSM operations follow a repeating cycle:

1. Collect. Ensure sensors are healthy and data is flowing.
2. Detect. Review alerts and anomaly outputs from the IDS and analytics layer.
3. Triage. Decide which events are worth investigating, using context from Zeek logs and flows.
4. Investigate. Pivot from an alert to related connections, DNS queries, TLS certificates, and host events. If needed, open the stored packet capture for deep inspection.
5. Escalate or close. Document the finding, either as an incident requiring response or as a benign event feeding back into tuning.
6. Tune and improve. Adjust rules ([[Detection-Rules]]), baselines ([[Traffic-Baselines]]), and coverage based on what was learned.

> [!tip]+ The value of retrospective analysis
>
> Because you keep logs and packets, an incident discovered today can often be reconstructed weeks later. When a new indicator of compromise is published, analysts can search historical data to see whether the network was previously affected. This is only possible if retention is long enough and data is searchable.

---

## 5. Practical Data Access

The following commands illustrate how an analyst queries NSM data in a lab. They assume Suricata and Zeek are running on an Ubuntu 24.04 lab sensor.

Check that Suricata is producing alerts by signature:

```bash
jq -r 'select(.event_type=="alert") | [.timestamp, .src_ip, .dest_ip, .alert.signature] | @tsv' \
    /var/log/suricata/eve.json | tail -20
```

Explanation: `jq` filters alert events and formats selected fields as tab-separated values; `tail` shows the twenty most recent. This is a quick health check that alerts are being generated.

Inspect Zeek DNS logs for queries from one lab host:

```bash
awk -F '\t' '$1 !~ /^#/ && $3=="192.168.56.10" {print $9}' dns.log | sort | uniq -c | sort -rn
```

Explanation: `awk` skips comment lines (`$1` starting with `#`), selects rows where the originating host field (`$3`) is the lab host, and prints the query field (`$9`); the pipeline counts and sorts by frequency. Verify field numbers against your log header because Zeek's schema can change between versions.

List connections to a suspicious external address from a capture:

```bash
zeek -r /lab/captures/lab-traffic.pcap
awk -F '\t' '$1 !~ /^#/ && $5=="203.0.113.50" {print $3, $4, $5, $6}' conn.log
```

Explanation: `zeek -r` processes a prepared capture and writes logs; the `awk` filter finds connections whose responder address (`$5`) is a documentation-range address (203.0.113.0/24 is reserved for examples, so it is safe in documentation). Only analyse captures from your own lab.

> [!note]+ Illustrative output
>
> A `conn.log` row might show `192.168.56.10 49154 203.0.113.50 443`, meaning the lab host connected from ephemeral port 49154 to the external host on HTTPS port 443. This is fabricated for explanation.

---

## 6. Visibility Challenges

Modern networks create monitoring blind spots that NSM must address.

- Encryption. HTTPS and encrypted DNS hide payloads. Responses include using TLS metadata (certificate subjects, JA3-style fingerprints), host sensors, and inspection at controlled decryption points.
- Cloud and virtualization. Traffic between virtual machines may never cross a physical tap. Responses include virtual taps and cloud traffic-mirroring services.
- Remote work. Traffic from home users does not pass through the corporate network. Responses include endpoint agents and cloud-delivered security.
- High speed. A 100 Gbps link can overwhelm a sensor. Responses include sampling, flow records, and carefully sized capture hardware.
- Short-lived connections. Many connections are too brief for a signature to fire. Responses include fast, in-memory analysis and flow-level detection.

These challenges reinforce the need for layered collection and for the placement decisions in [[IDS-IPS-Deployment]].

---

## 7. Metrics for a Monitoring Programme

A useful set of measures includes:

- Coverage: percentage of network segments and hosts with telemetry.
- Data completeness: packet loss on sensors, gaps in logs, and time-sync health.
- Mean time to detect: how long an attack takes to be noticed.
- Mean time to investigate: how long triage takes.
- Alert precision: the fraction of alerts that are true incidents ([[IDS-False-Positives]]).
- Retention: how long each data type is kept versus what investigations need.
- Cost per unit: storage and compute relative to the value of visibility.

> [!warning]+ Authorized collection only
>
> Capture and monitor only networks you own or are explicitly authorized to monitor. Do not capture third-party traffic. The addresses used here are lab or documentation ranges. Follow organizational policy and applicable law regarding user monitoring and data retention.

---

## References

- Bejtlich, R. *The Practice of Network Security Monitoring*. No Starch Press, 2013. Accessed 2026-11-23.
- Scarfone, K. and Mell, P. *NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)*. NIST, February 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- Suricata Documentation Team. *Suricata Eve JSON Output*. Open Information Security Foundation, current. https://docs.suricata.io/en/latest/output/eve/eve-json-output.html. Accessed 2026-11-23.
- Zeek Project. *Zeek Documentation and Log File Reference*. Zeek, current. https://docs.zeek.org/en/master/logs/index.html. Accessed 2026-11-23.
- Security Onion Solutions. *Security Onion Documentation*. Security Onion, current. https://docs.securityonion.net/. Accessed 2026-11-23.
- Cisco Systems. *NetFlow Configuration and Analysis Documentation*. Cisco, current. https://www.cisco.com/c/en/us/products/netflow/index.html. Accessed 2026-11-23.
