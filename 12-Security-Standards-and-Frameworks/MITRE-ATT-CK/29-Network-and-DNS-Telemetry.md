---
title: "Network and DNS Telemetry"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - network
  - dns
  - telemetry
  - c2
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Network and DNS Telemetry

> [!info]+ Key idea
>
> Network and DNS telemetry reveals communication patterns even when payloads are encrypted. Flow records, DNS logs, and proxy events support detection of command and control, lateral movement, and exfiltration.

## Introduction

Network telemetry describes traffic between systems. Flow records summarize connections, DNS logs record name resolution, and proxy or web gateway logs describe web requests. Packet capture provides full content where policy and law permit it.

Many ATT&CK techniques require communication. Command and control, lateral movement, and exfiltration all cross a network boundary. Network evidence can reveal those actions even when the endpoint agent is absent or the payload is encrypted.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

Flow records such as NetFlow summarize connections with source, destination, ports, timing, and byte counts. They are compact and can be retained for long periods. They do not show content, but they are enough for many beaconing and scan detections.

DNS logs show which names systems resolve and how often. They are valuable for dynamic resolution, domain generation, and tunneling patterns. DNS over encrypted transports can reduce visibility, so an organization must plan for that limitation.

Proxy and web gateway logs add URLs, user agents, and response sizes. They support detection of web service abuse and large uploads. TLS inspection may add content visibility where policy allows, but metadata is often sufficient.

 ATT&CK analytics for network techniques reference data components such as network traffic and domain name. The engineer maps those names to the records actually collected and documents the fields used.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Flow record | A summary of a network connection. |
| DNS log | A record of name resolution requests and responses. |
| Proxy log | A record of a web request through an intermediary. |
| Beacon | A periodic connection from an implant to its controller. |
| Jitter | Random variation in beacon timing. |
| Entropy | A measure of randomness, useful for spotting generated domain names. |
| NXDOMAIN | A response indicating that a name does not exist. |
| Tunneling | Carrying other traffic inside a protocol such as DNS. |
| Metadata | Data about a connection rather than its content. |
| Process attribution | Linking a connection to the process that opened it. |

Flow records are small enough to keep for months. That long history is valuable when an incident is discovered late. An analyst can ask whether a destination was contacted before the first alert and which hosts else reached it.
DNS entropy helps find generated names. Human-chosen domains often contain readable words. Generated names tend to look random. Entropy is a clue, not proof; legitimate services also use random-looking names.
Process attribution closes the gap between network and endpoint evidence. A flow record can show a suspicious connection. An endpoint event can show which process opened it. Joined together, they make a much stronger detection.

## Architecture and Structure

Network evidence comes from several vantage points. The diagram shows how they combine.

```mermaid
flowchart TD
A["Adversary behavior in the real world"] --> B["Tactics answer why"]
B["Tactics answer why"] --> C["Techniques answer what"]
C["Techniques answer what"] --> D["Sub-techniques answer how"]
D["Sub-techniques answer how"] --> E["Procedures answer who did it and when"]
E["Procedures answer who did it and when"] --> F["Data components record observable evidence"]
F["Data components record observable evidence"] --> G["Detection strategies describe an approach"]
G["Detection strategies describe an approach"] --> H["Analytics hold platform-specific logic"]
H["Analytics hold platform-specific logic"] --> I["Detections and alerts in the SOC"]
A["Adversary behavior in the real world"] --> J["Groups, software and campaigns add context"]
J["Groups, software and campaigns add context"] --> I["Detections and alerts in the SOC"]
K["Mitigations describe defensive options"] --> C["Techniques answer what"]
```

The diagram reads from top to bottom. Adversary behavior is the raw material. Tactics, techniques, sub-techniques, and procedures organize that behavior at increasing levels of detail. Data components and detection strategies describe what a defender can observe and how to look for it. Groups, software, and campaigns supply attribution context. Mitigations connect the same techniques to defensive options. No single box is complete on its own; each box answers a different question.

| Component | Responsibility |
| --- | --- |
| Network sensors | Observe traffic at boundaries and internal segments. |
| Flow collector | Stores connection summaries. |
| DNS resolver logs | Record name resolution. |
| Web proxy | Records web requests and responses. |
| Endpoint agent | Attributes connections to processes. |
| Threat intelligence | Provides context for destinations. |
| Beacon analyzer | Looks for periodic patterns. |
| Correlation engine | Joins network and endpoint events. |
| Alert | Reaches an analyst with supporting context. |
| Gap record | Names traffic that is not observed. |

A coverage review for network techniques should name each vantage point and the traffic it can see. Internal east-west traffic often escapes perimeter sensors. Encrypted DNS may bypass resolver logs. Cloud traffic may not pass through a corporate proxy. These are gaps that a matrix view alone will not reveal.

## How It Works in Practice

A network telemetry review follows these steps.

1. Map vantage points: List where sensors sit relative to traffic.
2. Inventory records: Name the flow, DNS, and proxy sources available.
3. Choose techniques: Select network-dependent techniques from the threat model.
4. Map fields: Name the fields each analytic requires.
5. Build baselines: Measure normal destinations and timing.
6. Test with synthetic traffic: Generate benign beacon-like patterns in a lab.
7. Join endpoint data: Verify process attribution for key connections.
8. Record blind spots: Write down traffic that no sensor can see.

### Synthetic incident example

A fictional company analyzes a lab dataset with a synthetic implant that beacons every sixty seconds. Flow records show regular connections to a rare destination with nearly identical byte counts. DNS logs show the name was resolved only by that host. Endpoint telemetry attributes the connections to a scripting interpreter. The three sources together produce a high-confidence alert. The analyst records that flow data alone would have produced only a medium-confidence signal because update agents also beacon regularly.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use NetFlow or IPFIX. Summarizes connections with addresses, ports, timing, and bytes. Good for beacons, scans, and exfiltration volume. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use DNS resolver logs. Records queried names, response codes, and timing. Good for dynamic resolution and tunneling. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Proxy and gateway logs. Records URLs, user agents, and response sizes. Good for web service abuse and uploads. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use TLS metadata. Records certificate and handshake details without content decryption. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Packet capture. Provides full content where lawful and practical; expensive to retain. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Endpoint network events. Attributes a connection to a process and user. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

Network detections combine patterns with baselines.

```mermaid
flowchart TD
A["Choose a technique or tactic"] --> B["List required data components"]
B["List required data components"] --> C["Check sensor coverage per platform"]
C["Check sensor coverage per platform"] --> D["Write a detection strategy"]
D["Write a detection strategy"] --> E["Implement platform analytics"]
E["Implement platform analytics"] --> F["Test with synthetic events"]
F["Test with synthetic events"] --> G["Tune mutable elements and thresholds"]
G["Tune mutable elements and thresholds"] --> H["Deploy and measure true positives"]
H["Deploy and measure true positives"] --> I["Record gaps in a Navigator layer"]
I["Record gaps in a Navigator layer"] --> A["Choose a technique or tactic"]
```

The loop starts with a technique and ends with a gap list. The loop repeats because sensors, adversaries, and business systems all change. Record every assumption in the analytics so that a later analyst can tune it.

Common detection approaches for this topic follow.

Approach 1 is Beacon analysis. Look for regular intervals with small jitter and consistent sizes. Compare with host role baselines. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Rare destination detection. Flag destinations contacted by a single host or a very small group. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is DNS entropy and NXDOMAIN. Identify generated names and repeated failed resolutions. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Upload volume analysis. Baseline outbound bytes per host and alert on sustained increases. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Cross-source correlation. Join a suspicious connection with an endpoint process and a file event. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Egress filtering. Allow only required outbound destinations and protocols. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is DNS filtering. Block or sinkhole known bad domains and suspicious patterns. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Proxy enforcement. Route web traffic through a logging point. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Network segmentation. Limit east-west reach and make internal scans visible. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Long retention for flows. Keep compact records for retrospective analysis. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Policy for inspection. Define where content inspection is lawful and acceptable. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Find a beacon: Analyze a lab flow file for regular timing.
2. Calculate DNS entropy: Compare a generated name with a human-readable name.
3. Check a proxy log: Identify a large upload from a synthetic dataset.
4. Join with endpoint: Link a connection to a process using a shared identifier.
5. Map a blind spot: Identify one traffic path no sensor observes.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Analyze a synthetic CSV file of flow records to find hosts with regular connection intervals to a rare destination. This is a small beaconing detector for lab use.

### Prerequisites and dependencies

Python 3.9 or later and a file named `flows.csv` with columns `src`,`dst`,`ts`. Use synthetic data only. No external package is required.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import csv
from collections import defaultdict, Counter
from datetime import datetime

rows = []
with open("flows.csv", newline="", encoding="utf-8") as handle:
    for item in csv.DictReader(handle):
        rows.append((item["src"], item["dst"],
                     datetime.fromisoformat(item["ts"])))

by_pair = defaultdict(list)
for src, dst, ts in rows:
    by_pair[(src, dst)].append(ts)

destination_counts = Counter(dst for _, dst, _ in rows)
for (src, dst), times in sorted(by_pair.items()):
    if len(times) < 5 or destination_counts[dst] > 2:
        continue
    ordered = sorted(times)
    gaps = [(b - a).total_seconds() for a, b in zip(ordered, ordered[1:])]
    if not gaps:
        continue
    average = sum(gaps) / len(gaps)
    spread = max(gaps) - min(gaps)
    if average > 0 and spread <= max(2.0, average * 0.2):
        print(f"{src} -> {dst}: {len(times)} connections avg {average:.1f}s")
```

### How the code works

The script groups connection times by source and destination pair. It ignores destinations seen from many sources, which reduces noise. For the remaining pairs it calculates the average interval and the spread. A small spread relative to the average suggests regular beaconing. The thresholds are illustrative and must be tuned to the environment.

### Execution

Create a small `flows.csv` with synthetic rows and run `python find_beacons.py` in the lab folder.

### Expected output format

Lines describing source, destination, connection count, and average interval. No output means no pair met the criteria, which can be correct.

### Error handling

ValueError from `fromisoformat` means a timestamp is not in ISO format. KeyError means a column name is missing. Fix the input file rather than weakening the parser.

### Security considerations

The script reads a local synthetic CSV and prints metadata. It does not access the network or store credentials.

### Limitations

The detector assumes complete flow data and a simple beacon pattern. It does not handle jitter well, it ignores payload size, and it cannot see traffic that bypasses sensors.

### Testing method

Add a synthetic pair with a constant sixty-second interval and confirm it prints. Add noise destinations and confirm they are skipped. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. Network and DNS telemetry reveals communication patterns even when payloads are encrypted. Flow records, DNS logs, and proxy events support detection of command and control, lateral movement, and exfiltration. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For netflow or ipfix, record the following: Summarizes connections with addresses, ports, timing, and bytes. Good for beacons, scans, and exfiltration volume. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For dns resolver logs, record the following: Records queried names, response codes, and timing. Good for dynamic resolution and tunneling. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For proxy and gateway logs, record the following: Records URLs, user agents, and response sizes. Good for web service abuse and uploads. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For tls metadata, record the following: Records certificate and handshake details without content decryption. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For packet capture, record the following: Provides full content where lawful and practical; expensive to retain. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For endpoint network events, record the following: Attributes a connection to a process and user. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Beacon analysis: Look for regular intervals with small jitter and consistent sizes. Compare with host role baselines. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Rare destination detection: Flag destinations contacted by a single host or a very small group. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. DNS entropy and NXDOMAIN: Identify generated names and repeated failed resolutions. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Upload volume analysis: Baseline outbound bytes per host and alert on sustained increases. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Cross-source correlation: Join a suspicious connection with an endpoint process and a file event. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Network visibility is uneven. Perimeter sensors see traffic leaving the organization, but internal movement may stay on a switch. Cloud workloads may communicate through a provider network that no corporate sensor observes. A coverage report should draw the vantage points, not just list techniques.

Encryption changes the value of different fields. When payloads are encrypted, timing, size, and destination become more important. A detection program that relies on content inspection will fail when encryption is mandatory or lawful access is limited.

Retention is a strategic choice. Flow records are cheap to keep and support retrospective hunting. Packet capture is expensive and often short-lived. An incident discovered months later may be analyzable only through flows and DNS logs.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Egress filtering | A dated record showing: Allow only required outbound destinations and protocols. |
| DNS filtering | A dated record showing: Block or sinkhole known bad domains and suspicious patterns. |
| Proxy enforcement | A dated record showing: Route web traffic through a logging point. |
| Network segmentation | A dated record showing: Limit east-west reach and make internal scans visible. |
| Long retention for flows | A dated record showing: Keep compact records for retrospective analysis. |
| Policy for inspection | A dated record showing: Define where content inspection is lawful and acceptable. |



Review point 1: watch for Encrypted DNS reduces visibility. Resolver logs may be incomplete. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Internal traffic may bypass sensors. East-west coverage needs internal vantage points. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Cloud traffic differs. Provider logs may be required. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Beacons can jitter. Regular timing is not guaranteed. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Metadata can be ambiguous. Update agents also beacon. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Packet capture has limits. Cost and privacy restrict retention. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: Encrypted DNS reduces visibility. Resolver logs may be incomplete. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Internal traffic may bypass sensors. East-west coverage needs internal vantage points. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Cloud traffic differs. Provider logs may be required. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Beacons can jitter. Regular timing is not guaranteed. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Metadata can be ambiguous. Update agents also beacon. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: Packet capture has limits. Cost and privacy restrict retention. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[12-Resource-Development]] [[20-Lateral-Movement]] [[22-Command-and-Control]] [[23-Exfiltration]] [[31-Detection-Coverage-and-Gaps]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Network and DNS telemetry reveals communication patterns even when content is encrypted. Map vantage points, baseline normal behavior, join with endpoint process data, and document traffic you cannot see.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data Components](https://attack.mitre.org/datasources/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Analytics](https://attack.mitre.org/analytics/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.