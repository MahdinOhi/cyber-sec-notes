---
title: Traffic Baselines
aliases:
  - Network Baseline
  - Behavioural Baseline
tags:
  - network-security
  - monitoring
  - detection
  - analytics
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Traffic Baselines

> [!info]+ Key idea
>
> A traffic baseline is a documented description of what normal looks like on a network: typical volumes, protocols, talkers, destinations, and daily or weekly patterns. Anomaly detection compares current behaviour with this baseline. Without a trustworthy baseline, an alert threshold is a guess.

## 1. Why Baselines Matter

"Unusual" only has meaning relative to "usual". A server sending 5 Mbps might be normal for a backup server and a critical incident for a printer. A baseline turns that judgement into data. Baselines serve three purposes:

- Detection: deviations from normal trigger investigation ([[Network-Anomaly-Detection]]).
- Context: when an alert fires, the analyst can see how far behaviour moved from normal.
- Capacity planning: trends in the baseline show growth ([[Bandwidth-Monitoring]]).

> [!note]+ Baseline versus threshold
>
> A static threshold is a fixed number, such as "alert above 100 Mbps". A baseline is a distribution with context, such as "this link is normally 20–40 Mbps on weekdays at 09:00, so 100 Mbps at that time is strange". Baselines handle time-dependent patterns that static thresholds cannot.

## 2. What to Baseline

A useful baseline covers several dimensions:

- Volume: bps and pps per link, per host, and per application.
- Conversation patterns: normal peers for each host, typical flows/sec, and typical connection duration.
- Destinations: the set of external IPs and countries a host normally contacts; unique destination counts.
- Protocols and ports: the normal protocol mix, including rare protocols that deserve scrutiny.
- DNS behaviour: query rates, query types, and domain names; see [[DNS-Monitoring]].
- Timing: daily and weekly cycles, business-hours patterns, and maintenance windows.
- Failure rates: typical retransmission rate, DNS error rate, and TCP reset rate.

| Dimension | Example metric | Data source |
|---|---|---|
| Volume | Inbound bps at busy hour | SNMP or telemetry counters |
| Talkers | Top 20 hosts by bytes | NetFlow or IPFIX |
| Destinations | Unique external IPs per host | Flow logs, Zeek `conn.log` |
| DNS | Queries per second per client | Zeek `dns.log` |
| Reliability | TCP retransmission rate | PCAP statistics |
| Connections | New connections per second | Zeek `conn.log` |

## 3. Building a Baseline Step by Step

1. Define the scope: one link, one VLAN, or one host group. A baseline for "the whole network" is too coarse to detect anything.
2. Choose a learning period: at least two weeks to capture weekly cycles, and four weeks if monthly patterns matter. Exclude known anomalies such as a past incident or a migration.
3. Collect clean data: ensure sensors are healthy and clocks are correct. Garbage in produces a garbage baseline.
4. Segment by time: split by hour of day and day of week, because traffic at 03:00 on Sunday differs from 09:00 on Monday.
5. Compute statistics: minimum, maximum, mean, median, and percentiles (commonly p50, p95, p99). Percentiles resist outliers better than mean and standard deviation.
6. Document the result: record the values, the period, the data source, and known exceptions.
7. Deploy detection: set alerts where current behaviour falls outside an acceptable band, such as outside the historical p1–p99 range or beyond a percentage change.
8. Review and tune: investigate false positives and adjust. A baseline is maintained, not set once.

```mermaid
flowchart LR
    A["Collect 2-4 weeks of clean data"] --> B["Segment by hour and day of week"]
    B --> C["Compute percentiles and typical peers"]
    C --> D["Document baseline and known exceptions"]
    D --> E["Set deviation alerts"]
    E --> F["Investigate and tune"]
    F --> C
```

> [!important]+ Baselines can be poisoned
>
> If an attacker operates slowly inside the network during the learning period, the baseline learns malicious behaviour as normal. This is why baselines are built from known-clean periods and why threat hunting must not rely on baselines alone.

## 4. Practical Lab Baseline with Zeek and Python

The following illustrates building a simple baseline of connections per source IP from Zeek `conn.log`. Zeek 6.x writes tab-separated logs with a `#` header. Assume a lab log directory at `/tmp/zeeklogs`.

```bash
# Purpose: show the conn.log header to learn column positions.
head -5 /tmp/zeeklogs/conn.log | grep '^#fields'
# Example output (illustrative):
# #fields ts uid id.orig_h id.orig_p id.resp_h id.resp_p proto service duration orig_bytes resp_bytes conn_state ...

# Purpose: extract source addresses with tshark from a PCAP as an alternative source.
tshark -r /tmp/lab.pcap -T fields -e ip.src | sort | uniq -c | sort -rn | head
# Illustrative output:
#     842 192.168.56.10
#     310 192.168.56.20
```

A small Python script can count connections per source and flag hosts far above the median. The script is illustrative and complete; see [[Python-for-Network-Security]] for conventions and [[Log-Analysis-Automation]] for a larger version.

```python
#!/usr/bin/env python3
"""Illustrative baseline: count Zeek connections per source IP."""
import csv
from collections import Counter
from statistics import median

LOG = "/tmp/zeeklogs/conn.log"

def read_sources(path):
    """Yield the id.orig_h field from each non-comment log line."""
    with open(path, encoding="utf-8") as handle:
        lines = [line for line in handle if not line.startswith("#")]
    reader = csv.reader(lines, delimiter="\t")
    for row in reader:
        if len(row) > 2:  # column 2 is id.orig_h in Zeek 6.x conn.log
            yield row[2]

counts = Counter(read_sources(LOG))
values = list(counts.values())
baseline = median(values) if values else 0
print(f"Observed {len(counts)} source IPs; median connections = {baseline:.0f}")
for ip, count in counts.most_common(10):
    ratio = count / baseline if baseline else 0
    print(f"{ip}: {count} connections ({ratio:.1f}x median)")
# Expected output: a ranked list; a host far above the median is a candidate anomaly.
```

Dependencies: Python 3.11+ standard library only. Privileges: read access to the log. Errors: a missing file raises `FileNotFoundError`; a wrong column index produces nonsense, so verify with the `#fields` header. Verification: compare counts with `wc -l` on the log. Security implications: logs contain internal addresses; keep outputs in the lab. Cleanup: remove generated output files.

## 5. Entropy and Baselines

Shannon entropy is a compact way to baseline diversity. For a host, compute the distribution of destination IPs it contacts and calculate H = -sum(p_i * log2(p_i)). Track H over time. A low, stable value means the host talks to a few regular peers; a sudden rise suggests scanning or DGA, and a sudden drop suggests beaconing to a single destination. See [[Network-Anomaly-Detection]] for detection logic.

> [!tip]+ Combine metrics
>
> Entropy alone is ambiguous. Pair it with unique destination count and byte volume. Many new destinations with low bytes suggests a scan; few destinations with high outbound bytes suggests exfiltration.

## 6. Maintenance and Failure Scenarios

- Legitimate changes (new servers, migrations) shift the baseline; record them so they are not treated as attacks.
- Seasonality (holidays, academic terms) changes patterns; maintain separate baselines if needed.
- Sensor changes can appear as anomalies; confirm sensor health first.
- Stale baselines cause false negatives after gradual change; review monthly.
- A baseline built on sampled flow data has different statistics from one built on exact counters; do not mix them.

## 6. Statistical Foundations for Baselines

Choosing the right statistic matters because network traffic is rarely normally distributed. Busy-hour byte counts have long tails: a few very high values from backups or releases. A mean and standard deviation assume a bell curve, so a single large event can inflate the standard deviation so much that genuine anomalies no longer look unusual. Percentiles are more robust.

For each metric and time segment, store at least:

- Minimum and maximum, which show the observed range.
- Median (p50), which is the typical value.
- p95 and p99, which describe the upper tail where incidents often appear.
- Interquartile range, the difference between p75 and p25, which describes spread without being distorted by outliers.

An alert can then be defined as "current value exceeds the historical p99 for this hour and day type". This naturally handles daily cycles: a value that is normal at noon is abnormal at 03:00 because the comparison uses the historical distribution for 03:00.

For count data such as connections per minute, a simple Poisson-based control limit is also useful. If the historical mean is λ, values far above λ are unlikely by chance. A common rough rule is to alert above λ + 3 times the square root of λ. This is a heuristic, not a rigorous model, but it is easy to explain and often effective as a starting point.

> [!note+] Why not machine learning immediately
>
> Statistical baselines are transparent, cheap, and easy to validate. Machine-learning models can capture complex patterns but require more data, more expertise, and more effort to explain to an analyst. Start with percentiles; add complexity only when a documented gap demands it.

## 7. Worked Example: Building a Baseline for One Host

Scenario: a lab server at `192.168.56.20` should be baselined for normal outbound connections.

1. Collect Zeek `conn.log` for four weeks, excluding a known maintenance day recorded in the change log.
2. For each hour of the day, compute the median and p99 of outbound connection count from that host.
3. Record the list of destination IP addresses seen at least three times; these are normal peers.
4. Compute destination entropy per hour from the distribution of destinations.
5. Store the resulting table with the collection window and data source in its header.
6. Deploy an alert when a new hour's connection count exceeds the stored p99 or when a destination not on the peer list appears with significant bytes.
7. Test by connecting from the server to a new lab host and confirming the alert.

The output is not just a number but a documented profile: what is typical, what is at the edge of typical, and what is considered normal behaviour. This profile becomes the evidence used to justify an alert during an investigation.

## 8. Maintenance and Governance

A baseline is a living artefact. Assign an owner, review it monthly, and require a documented reason for changes. When a new application is deployed, update the baseline and record the change date so that later analysis can distinguish a legitimate shift from gradual attacker activity.

Version the baseline alongside the detection rules so you can reproduce past decisions. If an alert fired six months ago, you should be able to retrieve the baseline that was in force at that time. Without this, post-incident review becomes speculation.

## 9. Common Mistakes

- Building a baseline during an incident or a migration.
- Using a single global threshold for hosts with different roles.
- Comparing data from different sources, for example sampled sFlow and exact counters, without noting the difference.
- Never reviewing, so drift slowly becomes invisible.
- Failing to document known exceptions, which makes every recurring event look like a new anomaly.

## References

- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [Zeek Documentation: conn.log](https://docs.zeek.org/en/master/logs/conn.html) — Zeek, current. Accessed 2026-11-23.
- [Python Documentation: statistics module](https://docs.python.org/3/library/statistics.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [RFC 3954: NetFlow v9](https://www.rfc-editor.org/rfc/rfc3954) — IETF, 2004. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-23.
