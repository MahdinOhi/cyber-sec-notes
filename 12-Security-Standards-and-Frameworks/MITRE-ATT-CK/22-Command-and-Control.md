---
title: "Command and Control"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - enterprise-tactics
  - command-and-control
  - TA0011
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Command and Control

> [!info]+ Key idea
>
> Command and control is the adversary's communication with compromised systems. Web protocols, DNS, proxies, and encrypted channels are common. Detection combines network metadata with process attribution and beacon analysis.

## Introduction

Command and control (TA0011) is the tactic in which the adversary communicates with compromised systems to control them. The channel carries instructions, results, and sometimes stolen data.

This tactic matters because it is the adversary's lifeline. Without communication, an implant cannot receive new tasks. A defender who detects and blocks the channel can interrupt the operation even if the initial foothold remains.

This vault organizes Enterprise tactics into fourteen study notes. ATT&CK v20.1 itself publishes fifteen Enterprise tactics. The official v20.1 matrix separates the older Defense Evasion area into two columns named Stealth (TA0005) and Defense Impairment (TA0112). The note at `17-Defense-Evasion.md` covers both columns so that the full official set is studied. Every technique identifier in this note was checked against the official v20.1 STIX release.

## Tactical Objective

The objective is reliable, hidden communication. The adversary wants a channel that blends into normal traffic and survives outages. Common approaches use web services, DNS, fallback channels, and proxies. Each leaves network evidence that can be correlated with an endpoint process.

A tactic answers the question why an adversary performs an action. It does not name a tool or a command. The same technique can support several tactics, so a single event can appear in more than one column of the matrix. Keep the objective in mind when you triage an alert: the objective explains what the adversary is trying to achieve next.

| Attribute | Description |
| --- | --- |
| Tactic identifier | TA0011, verified in the official v20.1 Enterprise tactics list. |
| Core evidence | Network flows, DNS queries, TLS metadata, and process attribution. |
| Key signal | Regular beaconing to a rare destination. |

## Techniques and Mechanisms

Command and control techniques differ by protocol and by how the channel is hidden. Application layer protocols blend into web traffic. Non-application protocols may be easier to spot. Proxy and multi-stage channels complicate attribution.

Representative techniques follow.

Technique 1 is Application Layer Protocol (T1071). The adversary uses HTTP, HTTPS, DNS, or similar protocols. Beacon timing, rare destinations, and unusual user agents are useful signals. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 2 is Proxy (T1090). The adversary routes traffic through an intermediate system. Multiple hops obscure the true destination. Flow records and proxy logs help reconstruct the path. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 3 is Web Service (T1102). The adversary uses a legitimate hosted service as a channel. Domain reputation may look benign, so behavior and account context matter. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 4 is Ingress Tool Transfer (T1105). The adversary downloads tools over the channel. File creation on the endpoint soon after outbound traffic is a strong chain. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 5 is Encrypted Channel (T1573). The adversary encrypts the channel. TLS metadata such as certificates and JA3-style fingerprints can still provide signals. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 6 is Dynamic Resolution (T1568). The adversary changes the destination using algorithms or fast flux DNS. DNS history and entropy analysis are useful. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

### Attack progression diagram

```mermaid
flowchart TD
A["Implant on a host"] --> B["Periodic beacon"]
B["Periodic beacon"] --> C["Rare destination or domain"]
C["Rare destination or domain"] --> D["Task received"]
D["Task received"] --> E["Follow-on execution or transfer"]
F["Flow and DNS telemetry"] --> G["Beacon analysis"]
G["Beacon analysis"] --> H["Process-attributed alert"]
```

The diagram shows the beacon cycle. The most useful detections combine network metadata with the endpoint process that initiated the connection. A malicious pattern from a browser may be benign; the same pattern from a scripting interpreter is much more suspicious.

### Synthetic incident walkthrough

A fictional company alerts on a host that contacts a newly registered domain every sixty seconds with nearly identical request sizes. The process responsible is a scripting interpreter, not a browser. The events map to application layer protocol (T1071) and dynamic resolution (T1568). The team blocks the domain, isolates the host, and searches other endpoints for the same beacon pattern. The detection was possible because flow data retained destination and timing metadata and the endpoint agent attributed the connection to a process.

## Telemetry

Detection of this tactic depends on several evidence sources. In v20.1, data sources are deprecated in favor of data components referenced by analytics. The names below describe the kind of evidence to collect, not a product.

Prioritize these evidence sources.

Source 1 is Network flow records. Show destination, port, timing, and volume. Sufficient for many beaconing detections. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 2 is DNS query logs. Show resolved names and frequency. Useful for dynamic resolution and domain generation patterns. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 3 is Proxy and web gateway logs. Show URLs, user agents, and response sizes for web-based channels. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 4 is TLS metadata. Shows certificate details and fingerprints without decrypting content. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 5 is Endpoint process attribution. Links an outbound connection to the process that initiated it. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 6 is File creation telemetry. Shows tools downloaded over the channel. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

## Detection

Detection approaches for this tactic include the following.

Approach 1 is Beacon interval analysis. Look for regular timing with small jitter. Tune against legitimate monitoring agents. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 2 is Rare destination detection. Flag destinations that no other host contacts. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 3 is Process context correlation. Require a suspicious process for a network alert. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 4 is DNS entropy analysis. Identify high-entropy names and frequent NXDOMAIN responses. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 5 is Ingress chain. Correlate outbound traffic with a new executable file on the host. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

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

Use the workflow after every change to a sensor or a log pipeline. A detection that worked last quarter may fail after an operating system upgrade or a new cloud account.

## Mitigations

Defensive measures for this tactic follow.

Measure 1 is Egress filtering. Limit outbound destinations and protocols to what the business needs. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 2 is DNS controls. Use filtering and logging for suspicious domains. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 3 is TLS inspection where lawful. Inspect metadata and, where policy allows, content. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 4 is Proxy enforcement. Route web traffic through a logging proxy. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 5 is Endpoint attribution. Deploy agents that record process-to-connection mapping. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 6 is Threat intelligence. Use current intelligence on domains and infrastructure. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

## Related Techniques

Command and control connects an implant to the adversary. It enables execution of new tasks, supports lateral movement, and carries exfiltration traffic (T1041). It overlaps with resource development because the infrastructure was prepared earlier. A detection program should treat network metadata and endpoint process data as one dataset for this tactic.

| Related tactic | Why the link matters |
| --- | --- |
| Resource Development | Infrastructure is acquired before it is used as a channel. |
| Execution | Received tasks run on the compromised host. |
| Exfiltration | Stolen data may travel over the same channel. |
| Defense Evasion | Encryption and legitimate services hide the traffic. |

## Defensive Exercises

1. Find a beacon: Analyze a lab flow set for regular intervals.
2. Check process attribution: Identify which process opened a suspicious connection.
3. Inspect DNS entropy: Calculate entropy for a set of benign and synthetic domains.
4. Review a web service channel: Decide how to detect a legitimate service used for C2.
5. Write an ingress rule: Combine outbound traffic with new file creation.

All exercises use a local lab and synthetic data. Record your observations in a table with columns for technique, data component, detection result, and tuning action.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

List active Enterprise techniques for the Command and Control (TA0011) tactic from a local ATT&CK v20.1 STIX bundle. This supports a tactic-scoped coverage review.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack-20.1.json` file in the same folder. No third-party package is needed. Use a lab folder and a normal user account.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

PHASE = "command-and-control"
bundle = json.loads(Path("enterprise-attack-20.1.json").read_text(encoding="utf-8"))
rows = []
for obj in bundle["objects"]:
    if obj.get("type") != "attack-pattern":
        continue
    if obj.get("revoked") or obj.get("x_mitre_deprecated"):
        continue
    phases = [p.get("phase_name") for p in obj.get("kill_chain_phases", [])
              if p.get("kill_chain_name") == "mitre-attack"]
    if PHASE not in phases:
        continue
    tid = next((r.get("external_id") for r in obj.get("external_references", [])
                if r.get("source_name") == "mitre-attack"), None)
    if tid:
        rows.append((tid, obj["name"]))

for tid, name in sorted(rows)[:12]:
    print(f"{tid}\t{name}")
print(f"shown: {min(len(rows), 12)} of {len(rows)}")
```

### How the code works

The script filters the bundle for active technique objects, then keeps only those whose kill chain phases include the chosen short name. The public identifier comes from the MITRE external reference. Sorting makes the output stable. The final line shows how many techniques the tactic contains in that file; quote it only with the version named.

### Execution

Save the code as `list_''' + short.replace('-','_') + '''.py`, place the official JSON file beside it, and run `python list_''' + short.replace('-','_') + '''.py`.

### Expected output format

Tab-separated technique identifiers and names, followed by a count line. The exact rows depend on the release file you used.

### Error handling

FileNotFoundError means the bundle is not in the working folder. JSONDecodeError means the download is incomplete. An empty list means the phase name does not match any technique; check the spelling against the official tactic page.

### Security considerations

The script reads a public local file and prints public metadata. It performs no network operations and stores no credentials.

### Limitations

The script includes sub-techniques in the count and shows only the first twelve rows. It does not filter by platform or associate techniques with detection strategies.

### Testing method

Change PHASE to a nonsense value and confirm the script prints zero rows. Then restore the real value and confirm rows appear. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. Command and control is the adversary's communication with compromised systems. Web protocols, DNS, proxies, and encrypted channels are common. Detection combines network metadata with process attribution and beacon analysis. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For network flow records, record the following: Show destination, port, timing, and volume. Sufficient for many beaconing detections. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For dns query logs, record the following: Show resolved names and frequency. Useful for dynamic resolution and domain generation patterns. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For proxy and web gateway logs, record the following: Show URLs, user agents, and response sizes for web-based channels. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For tls metadata, record the following: Shows certificate details and fingerprints without decrypting content. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For endpoint process attribution, record the following: Links an outbound connection to the process that initiated it. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For file creation telemetry, record the following: Shows tools downloaded over the channel. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Beacon interval analysis: Look for regular timing with small jitter. Tune against legitimate monitoring agents. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Rare destination detection: Flag destinations that no other host contacts. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Process context correlation: Require a suspicious process for a network alert. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. DNS entropy analysis: Identify high-entropy names and frequent NXDOMAIN responses. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Ingress chain: Correlate outbound traffic with a new executable file on the host. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Encryption limits content inspection, but metadata remains valuable. Timing, destination rarity, byte counts, and process context can identify a channel without decrypting it. A program that waits for full payload visibility will miss most modern command and control.

Legitimate services create a hard problem. An adversary can use a trusted platform, so blocking the whole service is disruptive. Detection must focus on account behavior, unusual endpoints, and correlation with endpoint activity rather than on domain reputation alone.

Beaconing detection is sensitive to environment. Monitoring tools, update agents, and health checks all beacon. A baseline per host role is essential. Without it, an alert on regularity alone will produce too many false positives to be useful.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Egress filtering | A dated record showing: Limit outbound destinations and protocols to what the business needs. |
| DNS controls | A dated record showing: Use filtering and logging for suspicious domains. |
| TLS inspection where lawful | A dated record showing: Inspect metadata and, where policy allows, content. |
| Proxy enforcement | A dated record showing: Route web traffic through a logging proxy. |
| Endpoint attribution | A dated record showing: Deploy agents that record process-to-connection mapping. |
| Threat intelligence | A dated record showing: Use current intelligence on domains and infrastructure. |



Review point 1: watch for Encrypted payloads limit visibility. Metadata must carry the detection. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Beacons can jitter. Regular timing is not guaranteed. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Legitimate services are abused. Blocking by reputation is weak. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Proxy chains hide origin. Multiple hops complicate attribution. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Cloud traffic changes. Control plane and API calls may replace classic connections. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for A blocked channel may have fallbacks. Adversaries use alternate routes. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Common mistakes follow.

Limit 1: Encrypted payloads limit visibility. Metadata must carry the detection. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 2: Beacons can jitter. Regular timing is not guaranteed. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 3: Legitimate services are abused. Blocking by reputation is weak. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 4: Proxy chains hide origin. Multiple hops complicate attribution. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 5: Cloud traffic changes. Control plane and API calls may replace classic connections. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 6: A blocked channel may have fallbacks. Adversaries use alternate routes. State the limit in the detection documentation so that a future reader does not over-claim.

> [!warning]+ Coverage is not security
>
> A mapped tactic does not mean the environment is safe. ATT&CK describes behavior, not risk, and it is not a complete framework. A coverage report proves only that a technique was considered. Validate controls, test telemetry, and review incidents before you claim protection.

## Relationship to Other Notes

Related notes in this domain: [[12-Resource-Development]] [[14-Execution]] [[23-Exfiltration]] [[29-Network-and-DNS-Telemetry]] [[31-Detection-Coverage-and-Gaps]].

External domains are referenced by path text, for example `05-Linux-and-Ethical-Hacking-Tools/` for command examples and `10-Malware-Analysis/` for sample behavior. Do not duplicate those explanations here.

## Summary

Command and control is the adversary's remote lifeline. Detect it with network metadata joined to endpoint process context. Baseline beaconing per host role, and expect fallbacks when one channel is blocked.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Mitigations](https://attack.mitre.org/mitigations/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.