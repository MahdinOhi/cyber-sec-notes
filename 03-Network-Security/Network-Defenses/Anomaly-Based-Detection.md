---
title: Anomaly-Based Detection
aliases:
  - Anomaly detection
  - Statistical detection
  - Baseline deviation detection
tags:
  - network-security
  - detection
  - anomaly
  - ids
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Anomaly-Based Detection

> [!info]+ Key idea
>
> Anomaly-based detection builds a model of what normal looks like, then flags activity that deviates from that model. Instead of asking "does this match a known attack?" it asks "is this unusual for this environment?" That lets it catch attacks nobody has written a signature for, at the cost of more false positives.

> [!important]+ Where this note sits
>
> [[Network-Signature-Based-Detection]] detects the known; this note addresses the unknown. [[Network-Behavior-Based-Detection]] goes a step further by modelling relationships and sequences across entities, while [[Traffic-Baselines]] explains how the baseline itself is constructed.

---

## 1. The Core Idea

A signature is a description of something bad. An anomaly model is a description of something normal. Anything far enough from normal is treated as suspicious.

The classic formulation comes from Dorothy Denning's 1987 intrusion-detection model, which proposed that a system could maintain statistical profiles of subjects such as users or hosts, and report deviations. The intuition is that attacks are rare and therefore look different from everyday activity.

A simple example: on a small office network, a workstation normally sends a few megabytes per day and talks to a handful of internal addresses. If that workstation suddenly transfers several gigabytes to an unknown external address at 3 a.m., a signature might have nothing to say (no known malicious string is present), but an anomaly detector immediately flags the behaviour as unusual.

> [!note]+ Anomaly versus behaviour
>
> The terms overlap and vendors use them loosely. This vault distinguishes them as follows. Anomaly detection (this note) focuses on statistical deviation of measurable features from a learned baseline. Behaviour-based detection ([[Network-Behavior-Based-Detection]]) focuses on sequences, relationships, and intent across entities, often using rules or machine learning over graph-like data.

---

## 2. What Can Be Measured

An anomaly detector needs features (measurable properties) to model. Common network features include:

- Volume: bytes or packets per connection, per host, or per time period.
- Timing: request rates, inter-arrival times, and activity by hour of day.
- Destinations: the set of addresses or ports a host normally contacts.
- Protocol distribution: the usual mix of HTTP, DNS, and other protocols.
- Flow duration and connection success rate.
- DNS properties: query name length, label entropy (a measure of randomness), and the number of distinct names queried.
- TLS metadata: certificate validity, cipher suites, and handshake patterns.

A feature vector is the list of these values for one observation. The detector compares new vectors to the learned model.

---

## 3. Building a Baseline

The model, also called a profile or baseline, is created during a training phase. There are several approaches.

- Statistical thresholds. Compute a mean and standard deviation for each feature; alert when a value falls outside a chosen number of standard deviations. This is simple and explainable.
- Historical windows. Compare current behaviour to the same host's behaviour over the previous days or weeks.
- Peer grouping. Compare a host to similar hosts, such as all machines in the same department, so that a busy server is not judged by the standards of a quiet workstation.
- Unsupervised clustering. Group similar observations together and treat observations that fit no cluster as anomalies.
- Supervised learning. Train a classifier on labelled normal and attack examples. This is powerful but needs good labelled data, which is scarce in security.

```mermaid
flowchart LR
    T["Training period<br/>clean traffic"] --> M["Build baseline model<br/>means, thresholds, clusters"]
    M --> O["Observe new traffic"]
    O --> S["Score deviation from model"]
    S --> Q{"Deviation above<br/>threshold?"}
    Q -->|Yes| A["Anomaly alert"]
    Q -->|No| N["Record as normal"]
    N --> M
```

The feedback arrow matters: many systems adapt the baseline over time. This is useful because networks change, but it is also dangerous, because a slow, persistent attack can slowly "train" the model to accept it. This is called model poisoning or concept drift abuse, and it is a genuine limitation discussed below.

---

## 4. Scoring and Thresholds

The detector converts deviation into a score. A z-score is the simplest example:

```text
z = (observed_value - mean) / standard_deviation
```

If a host normally transfers 5 MB per hour with a standard deviation of 2 MB, a 25 MB hour has a z-score of 10, which is far outside normal. A threshold such as `|z| > 3` would flag it.

More sophisticated systems use a combination of features and output an anomaly score, often in a range such as 0 to 100. The threshold controls the trade-off:

- A low threshold produces more alerts, catching subtle anomalies but increasing false positives ([[IDS-False-Positives]]).
- A high threshold produces fewer alerts and may miss real attacks ([[IDS-False-Negatives]]).

Choosing the threshold is an operational decision, not a purely technical one. It depends on how many alerts the team can investigate and how costly a missed attack would be.

> [!tip]+ Thresholds need context
>
> A threshold that works on a quiet office network will flood a busy data centre. Group hosts by role and set per-group baselines. A database server replicating gigabytes at night is normal for its group and anomalous for a receptionist's PC.

---

## 5. A Practical DNS Anomaly Example

DNS is a favourite target for anomaly detection because it is ubiquitous and often unencrypted at the resolver. Consider detecting possible DNS tunneling (encoding data in DNS queries, linked from [[DNS-Monitoring]]).

Useful features per source address over a five-minute window:

- Number of unique query names.
- Mean query name length.
- Mean label entropy (randomness of the characters).
- Ratio of queries to responses.
- Fraction of queries for unusual top-level domains.

A rule of thumb might be: alert if a host queries more than 200 distinct names in five minutes and the average name length exceeds 40 characters. Zeek can produce the underlying data through its `dns.log`; a script or a SIEM rule computes the aggregates.

```bash
zeek -r /lab/captures/dns-lab.pcap
awk -F '\t' '$1 !~ /^#/ {print $9}' dns.log | sort -u | wc -l
```

Explanation:

- `zeek -r` reads the prepared capture and writes `dns.log`.
- `awk -F '\t'` splits each tab-separated line; `$1 !~ /^#/` skips comment header lines; `print $9` selects the query-name field (field numbers depend on the Zeek version and log configuration, so verify with the header).
- `sort -u` removes duplicates and `wc -l` counts unique names.

A high count for a single host is a candidate anomaly worth investigating, not proof of an attack. Legitimate software such as security products and content delivery networks can also generate many DNS queries.

> [!note]+ Illustrative output
>
> On a lab capture containing one benign host and one simulated tunnelling client, the above might yield counts such as 18 for the benign host and 900 for the tunnelling host. These numbers are fabricated for explanation; real results depend entirely on the traffic.

---

## 6. Strengths and Limitations

Strengths:

- Can detect previously unknown attacks and zero-day exploits without a signature.
- Adapts to environment-specific behaviour when properly tuned.
- Works on metadata, so it retains some visibility when payloads are encrypted.

Limitations:

- False positives are the central problem. Legitimate changes in behaviour look like anomalies.
- Training requires a clean period; if attacks are present during training, they become part of "normal".
- Slow, low-and-slow attacks may stay within normal variation and evade detection.
- Adaptive attackers can poison the baseline gradually.
- Explainability can be poor with machine-learning models, making it hard for an analyst to understand why an alert fired.

Because of these limits, anomaly detection is rarely used alone. It is combined with signatures for precision and with behaviour-based correlation for context.

---

## 7. Deployment and Tuning Practice

1. Start with a defined observation window, typically one to two weeks of known-clean traffic.
2. Group assets by role so baselines are meaningful.
3. Begin in alert-only mode and measure how many anomalies are real incidents.
4. Suppress or re-scope noisy features rather than lowering the overall sensitivity blindly.
5. Retrain on a schedule, but review model changes so an attacker cannot gradually shift the baseline.
6. Combine with threat intelligence: an anomaly to a known-bad destination is more serious than an anomaly to a normal one.
7. Document the baseline assumptions so future analysts understand what "normal" meant.

All training and testing should use lab traffic or prepared captures, never live third-party data. Sensor placement and capacity are covered in [[IDS-IPS-Deployment]].

---

## 8. Relationship to Other Detection Methods

| Method | Detects unknown attacks | False-positive tendency | Needs baseline |
|---|---|---|---|
| Signature ([[Network-Signature-Based-Detection]]) | No | Low | No |
| Anomaly (this note) | Yes | High | Yes |
| Stateful analysis ([[Stateful-Protocol-Analysis]]) | Partially | Low to medium | No |
| Behaviour ([[Network-Behavior-Based-Detection]]) | Yes | Medium | Often |

The industry pattern is layered: signatures for fast, precise blocking of the known; anomaly and behaviour analytics for hunting the unknown; and correlation ([[Alert-Correlation]]) to turn individual signals into incidents.

---

## References

- Denning, D. E. *An Intrusion-Detection Model*. IEEE Transactions on Software Engineering, 13(2), 1987. https://doi.org/10.1109/TSE.1987.232894. Accessed 2026-11-23.
- Scarfone, K. and Mell, P. *NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)*. NIST, February 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- Zeek Project. *Zeek Documentation and Log File Reference*. Zeek, current. https://docs.zeek.org/en/master/logs/index.html. Accessed 2026-11-23.
- Cisco Systems. *Cisco Stealthwatch and Network Visibility Documentation*. Cisco, current. https://www.cisco.com/c/en/us/products/security/network-visibility-and-control/index.html. Accessed 2026-11-23.
- Microsoft. *Microsoft Defender for Identity documentation*. Microsoft Learn, current. https://learn.microsoft.com/en-us/defender-for-identity/. Accessed 2026-11-23.
