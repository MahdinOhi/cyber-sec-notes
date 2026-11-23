---
title: Network Anomaly Detection
aliases:
  - Anomaly-Based Network Detection
  - Statistical Detection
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

# Network Anomaly Detection

> [!info]+ Key idea
>
> Network anomaly detection finds traffic that deviates from expected behaviour. Unlike signature-based detection, which matches known patterns, anomaly detection looks for statistical outliers: unusual volumes, destinations, timings, or distributions. It can reveal unknown threats, but it needs a good baseline and careful tuning to keep false positives manageable.

## 1. Anomaly Detection Versus Signature Detection

Signature detection ([[Network-Signature-Based-Detection]]) matches traffic against known patterns, such as a specific exploit byte sequence. It is precise for known threats but blind to new ones. Anomaly detection builds a model of normal and flags deviations. It can find zero-day or bespoke behaviour but is prone to false positives when normal changes.

> [!note]+ Complementary methods
>
> A mature detection stack uses both. Signatures catch known malware quickly; anomaly detection catches the unknown and provides hypotheses for hunting. Behaviour-based detection ([[Network-Behavior-Based-Detection]]) is a related approach that models entities such as hosts and users over longer periods.

## 2. Categories of Anomalies

- Point anomalies: a single value far from normal, such as one host sending 10 GB in a minute.
- Contextual anomalies: a value that is normal in one context but not another, such as a printer contacting an external IP at 03:00.
- Collective anomalies: a group of values that is unusual together, such as many hosts scanning the same subnet.

Detection methods:

- Threshold rules: alert when a metric crosses a fixed limit. Simple but brittle.
- Statistical models: compare with mean and standard deviation, or better, percentiles from a baseline ([[Traffic-Baselines]]).
- Time-series models: compare with the same hour on previous days to handle daily cycles.
- Entropy-based detection: track randomness of destinations or ports.
- Clustering and machine learning: group similar traffic and flag outliers. Powerful but harder to explain and operate.

## 3. Entropy as a Detection Signal

Shannon entropy measures how spread out a distribution is. For a set of values with probabilities p_i, entropy H = -sum(p_i * log2(p_i)). Applied to network traffic:

- Destination entropy: high values indicate many distinct destinations, which suggests scanning or DGA. Low values with regular timing suggest beaconing.
- Port entropy: high values suggest a port scan; low values suggest normal service use.
- Domain-name entropy: high character-level entropy in queried domains suggests algorithmically generated domains (DGA); see [[DNS-Monitoring]].

> [!important]+ Entropy is a trend, not an absolute truth
>
> A web server naturally contacts many destinations and has high entropy. Always compare a host with its own history and with peers in the same role. A single global threshold produces endless false positives.

## 4. Detection Engineering Workflow

1. Define the question: for example, "is this host scanning?"
2. Choose features: unique destination count, entropy, byte volume, TCP flag mix.
3. Build a baseline from a known-clean period ([[Traffic-Baselines]]).
4. Set a detection rule with a threshold and a time window.
5. Test the rule against both normal data and a lab-generated anomaly.
6. Estimate the false-positive rate and tune.
7. Document: logic, data source, threshold, rationale, and response steps.
8. Monitor rule health: a rule that never fires may be broken.

```mermaid
flowchart TD
    D["Data: flows, Zeek logs, telemetry"] --> F["Feature engineering: counts, rates, entropy"]
    B["Baseline from clean period"] --> T["Threshold or model"]
    F --> T
    T --> A["Alert candidate"]
    A --> V["Analyst verification and tuning"]
    V -->|"false positive"| T
    V -->|"true positive"| IR["Incident response"]
```

## 5. Practical Detection Examples

### 5.1 Horizontal scan from flow data

Condition: one source contacts more than 50 distinct destination IPs on the same port within 60 seconds, each with fewer than 100 bytes. This is characteristic of a scan. It can be expressed with `nfdump` or a Python script over Zeek logs.

### 5.2 Beaconing from Zeek conn.log

Condition: repeated connections from one source to one destination, with inter-arrival times having low variance and similar byte counts. A simple Python calculation of the coefficient of variation (standard deviation divided by mean) of inter-arrival times catches regular beacons.

```bash
# Purpose: extract connection times and destinations from Zeek conn.log.
# Syntax: awk -F '\t' '$1 !~ /^#/ {print $1, $3, $5}' <log>
awk -F '\t' '$1 !~ /^#/ {print $1, $3, $5}' /tmp/zeeklogs/conn.log | head
# Fields: ts, id.orig_h, id.resp_h. Illustrative output:
# 1700000000.123456 192.168.56.10 192.168.56.20
```

### 5.3 High DNS query rate

Condition: a single client exceeds a baseline of queries per second, or has a high ratio of NXDOMAIN responses. See [[DNS-Monitoring]] for the Zeek `dns.log` fields and filters.

### 5.4 Exfiltration indicator

Condition: outbound bytes from an internal host exceed inbound bytes by a large factor and go to a destination never seen in the baseline. Combine with [[Connection-Monitoring]] and [[Data-Exfiltration]] concepts.

## 6. False Positives and Tuning

Anomaly detection lives or dies by its false-positive rate. Common sources:

- Legitimate bulk operations such as backups, software updates, or vulnerability scans.
- New applications or servers not yet in the baseline.
- NAT, which merges many users into one IP and distorts per-host statistics.
- Sensor restarts, which change flows/sec and look like anomalies.

Tuning steps: add allow-lists for known maintenance, restrict detection to relevant host groups, require two independent signals before alerting, and use severity levels so analysts triage the strongest signals first.

> [!warning]+ Never auto-block on a single anomaly signal
>
> An anomaly is a hypothesis, not proof. Automatic blocking based on one statistic can disrupt legitimate business. Use anomaly alerts to trigger investigation, or require correlation with a signature or threat intelligence before taking action.

## 7. Metrics Reference

| Metric | Anomaly it suggests | Source |
|---|---|---|
| bps / pps | DDoS, exfiltration | Counters, sFlow |
| flows/sec | Scan, worm, sensor failure | Flow records |
| Unique destinations | Scan, DGA, lateral movement | Zeek conn.log, flows |
| Destination entropy | Scan (high), beaconing (low) | Flow or connection logs |
| Retransmission rate | Congestion, loss, flood | PCAP |
| DNS query rate | DGA, tunneling | Zeek dns.log |
| RTT | Route change, congestion | Active probes, PCAP |

## 8. Limitations and Failure Scenarios

- Slow, low-volume attacks may stay inside the baseline.
- Adversaries can intentionally poison the training period.
- Models drift as the network changes.
- Machine-learning models can be opaque, making analyst trust hard.
- Encrypted traffic limits features to metadata, which reduces precision but does not eliminate detection.

## 8. Statistical Detection Methods in Detail

Statistical detection turns a baseline into a decision. Several methods are common, each with different assumptions.

A fixed-threshold rule is the simplest: alert when a metric exceeds a number. It is easy to explain but fails when traffic has daily cycles.

A z-score measures how many standard deviations a value is from the mean: z = (x - mean) / standard deviation. It works reasonably for symmetric distributions but is distorted by the very outliers you seek, because those outliers inflate the standard deviation.

A robust alternative uses median and median absolute deviation (MAD): score = 0.6745 times (x - median) / MAD. The constant makes the score comparable to a z-score for normal data. Because median and MAD resist outliers, this method detects anomalies that a z-score misses.

Percentile-based detection compares with historical percentiles, as described in [[Traffic-Baselines]]. It is intuitive and handles time-of-day patterns well.

Change-point detection looks for a sustained shift in a time series rather than one extreme value. It is useful for detecting a host that changes behaviour permanently after compromise.

> [!tip]+ Combine methods
>
> A robust score plus a persistence requirement, such as "score above 3 for five consecutive minutes", reduces false positives from single spikes. Requiring a second independent feature, such as both high destination count and low byte volume, is even stronger.

## 9. Worked Example: Beaconing Detection with Coefficient of Variation

Beaconing is repeated communication at a regular interval. A simple detector uses the coefficient of variation (CV), defined as standard deviation divided by mean, of the inter-arrival times between connections from one source to one destination.

1. From Zeek `conn.log`, group connection timestamps by (source, destination) pair.
2. Sort timestamps and compute differences between consecutive connections.
3. Require at least ten connections, otherwise the CV is unreliable.
4. Compute mean and standard deviation of the differences, then CV = standard deviation / mean.
5. A very low CV, such as below 0.2, indicates highly regular timing. Flag it.
6. Add a second condition such as similar byte counts across connections, which reduces false positives from legitimate polling.

Illustrative Python calculation:

```python
import statistics
intervals = [60.1, 59.9, 60.0, 60.2, 59.8, 60.1]
cv = statistics.pstdev(intervals) / statistics.mean(intervals)
print(f"CV = {cv:.3f}")
# Illustrative output: CV = 0.002 (highly regular, possible beacon)
```

A monitoring system that polls a device every 60 seconds will also have a low CV, which is why allow-lists for known monitoring hosts are essential. This detector should be scoped to hosts that should not be polling, such as workstations.

## 10. Detection Engineering Deliverable

A production anomaly detection rule should be documented with:

- Name and purpose, stated as a question.
- Data source and required fields.
- Feature definitions and the exact formula.
- Threshold and time window, with the baseline period used to derive them.
- Known false positives and allow-list criteria.
- Severity and the recommended response.
- Test evidence: one normal case that does not alert and one lab-generated anomaly that does.

This format makes rules reviewable and prevents the common failure where nobody understands why a rule fires. It connects directly to [[Detection-Rules]] and [[Detection-Engineering]].

## 11. Common Mistakes

- Using one global threshold for heterogeneous hosts.
- Treating a statistical deviation as proof of malice.
- Ignoring the cost of false positives on analyst time.
- Failing to retest after a baseline is updated.
- Forgetting that an attacker who knows your detector can stay just below the threshold.

## References

- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
- [RFC 3954: NetFlow v9](https://www.rfc-editor.org/rfc/rfc3954) — IETF, 2004. Accessed 2026-11-23.
- [Python Documentation: statistics module](https://docs.python.org/3/library/statistics.html) — Python Software Foundation, current. Accessed 2026-11-23.
