---
title: "Exfiltration"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - enterprise-tactics
  - exfiltration
  - TA0010
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Exfiltration

> [!info]+ Key idea
>
> Exfiltration is the adversary's transfer of data out of the environment. Common paths include command and control channels, alternative protocols, and cloud services. Detection combines data volume analysis with collection staging evidence.

## Introduction

Exfiltration (TA0010) is the tactic in which the adversary steals data. The data may be sent over the command and control channel, through a different protocol, or by physical means.

This tactic matters because it is often the point of the intrusion. A defender who detects collection early can prevent the loss. A defender who sees only the outbound transfer may already be too late. The best detection joins collection staging to the transfer.

This vault organizes Enterprise tactics into fourteen study notes. ATT&CK v20.1 itself publishes fifteen Enterprise tactics. The official v20.1 matrix separates the older Defense Evasion area into two columns named Stealth (TA0005) and Defense Impairment (TA0112). The note at `17-Defense-Evasion.md` covers both columns so that the full official set is studied. Every technique identifier in this note was checked against the official v20.1 STIX release.

## Tactical Objective

The objective is data movement across a boundary. The adversary wants to avoid detection and to keep the transfer reliable. Techniques differ by channel and by how the data is shaped, for example by limiting transfer size or scheduling the transfer outside business hours.

A tactic answers the question why an adversary performs an action. It does not name a tool or a command. The same technique can support several tactics, so a single event can appear in more than one column of the matrix. Keep the objective in mind when you triage an alert: the objective explains what the adversary is trying to achieve next.

| Attribute | Description |
| --- | --- |
| Tactic identifier | TA0010, verified in the official v20.1 Enterprise tactics list. |
| Core evidence | Outbound volume, destination rarity, and staged data disappearance. |
| Key chain | Collection staging followed by transfer. |

## Techniques and Mechanisms

Exfiltration techniques fall into channel-based and shaping-based groups. Channel-based techniques choose a route. Shaping-based techniques change size or timing to avoid thresholds. Both need network and endpoint evidence.

Representative techniques follow.

Technique 1 is Exfiltration Over C2 Channel (T1041). The adversary sends collected data through the existing command and control channel. The same beaconing signals apply, with larger outbound volumes. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 2 is Exfiltration Over Alternative Protocol (T1048). The adversary uses a protocol other than the main channel, such as FTP or DNS. Flow records and protocol metadata reveal unusual transfers. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 3 is Exfiltration Over Web Service (T1567). The adversary uploads data to a legitimate hosted service. Account context and upload volume are more useful than domain reputation. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 4 is Automated Exfiltration (T1020). The adversary transfers data on a schedule. Regular timing and consistent volumes are signals. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 5 is Data Transfer Size Limits (T1030). The adversary splits data into small pieces to avoid thresholds. Many small transfers to one destination are the pattern to detect. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 6 is Transfer Data to Cloud Account (T1537). The adversary moves data into a cloud account under its control. Cloud audit logs and identity context are required. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

### Attack progression diagram

```mermaid
flowchart TD
A["Staged archive on a host"] --> B["Transfer starts"]
B["Transfer starts"] --> C["Rare destination or upload"]
C["Rare destination or upload"] --> D["Data leaves the environment"]
E["File and flow telemetry"] --> F["Correlation rule"]
F["Correlation rule"] --> G["Staging plus outbound alert"]
G["Staging plus outbound alert"] --> H["Contain and preserve"]
```

The diagram shows the value of joining staging to transfer. A large upload may be a backup. A large upload shortly after archive creation on the same host is much more suspicious. The response step emphasizes preservation, because blocking without evidence loses the case.

### Synthetic incident walkthrough

A fictional company sees a staged archive disappear from a temporary directory. Minutes later, a host sends many small HTTPS uploads to a rare destination. The events map to data transfer size limits (T1030) and exfiltration over a web service (T1567). The analyst preserves flow records and the remaining endpoint artifacts before blocking the destination. The team then adds a rule that correlates archive deletion with unusual outbound volume from the same host.

## Telemetry

Detection of this tactic depends on several evidence sources. In v20.1, data sources are deprecated in favor of data components referenced by analytics. The names below describe the kind of evidence to collect, not a product.

Prioritize these evidence sources.

Source 1 is Network flow records. Show outbound volume, destination, and timing. Essential for transfer detection. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 2 is Proxy and web logs. Show upload destinations, user agents, and request sizes. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 3 is DNS logs. Show resolution of exfiltration destinations and tunneling patterns. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 4 is File creation and deletion. Shows staging and removal of archives. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 5 is Cloud audit logs. Show uploads to storage and new sharing settings. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 6 is Data classification records. Identify which data would be valuable and where it is stored. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

## Detection

Detection approaches for this tactic include the following.

Approach 1 is Volume anomaly detection. Baseline outbound volume per host and alert on sustained increases. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 2 is Small-transfer aggregation. Sum many small transfers to the same destination over a window. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 3 is Staging-to-transfer chain. Require archive creation followed by outbound traffic from the same host. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 4 is Rare destination alert. Flag uploads to destinations never seen in the environment. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 5 is Cloud upload review. Monitor new external sharing and large object writes. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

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

Measure 1 is Data loss prevention. Make large or sensitive transfers visible and controllable. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 2 is Egress control. Restrict outbound destinations and protocols. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 3 is Cloud access policy. Limit who can create external shares. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 4 is Collection detection. Catch data staging before the transfer. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 5 is Encryption of stored data. Reduce the value of stolen files. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 6 is Incident preservation. Capture logs and artifacts before blocking the channel. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

## Related Techniques

Exfiltration follows collection and often uses command and control infrastructure. It can also be a goal of impact operations, where data is stolen before encryption. Discovery and lateral movement bring the adversary to the data. A robust detection program monitors the entire chain rather than the final transfer alone.

| Related tactic | Why the link matters |
| --- | --- |
| Collection | Staged data is the source of the transfer. |
| Command and Control | The channel may carry the stolen data. |
| Impact | Data theft may precede encryption or extortion. |
| Defense Evasion | Obfuscation and size limits hide the transfer. |

## Defensive Exercises

1. Baseline outbound volume: Measure normal upload volume per host for a week.
2. Aggregate small transfers: Sum a synthetic set of many small uploads.
3. Correlate staging: Link an archive file event to a flow record in a lab.
4. Review cloud sharing: Identify a new external share in a synthetic audit log.
5. Preserve before blocking: Write the order of operations for an exfiltration alert.

All exercises use a local lab and synthetic data. Record your observations in a table with columns for technique, data component, detection result, and tuning action.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

List active Enterprise techniques for the Exfiltration (TA0010) tactic from a local ATT&CK v20.1 STIX bundle. This supports a tactic-scoped coverage review.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack-20.1.json` file in the same folder. No third-party package is needed. Use a lab folder and a normal user account.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

PHASE = "exfiltration"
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



Write one sentence that names the behavior and the reason it matters. Exfiltration is the adversary's transfer of data out of the environment. Common paths include command and control channels, alternative protocols, and cloud services. Detection combines data volume analysis with collection staging evidence. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For network flow records, record the following: Show outbound volume, destination, and timing. Essential for transfer detection. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For proxy and web logs, record the following: Show upload destinations, user agents, and request sizes. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For dns logs, record the following: Show resolution of exfiltration destinations and tunneling patterns. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For file creation and deletion, record the following: Shows staging and removal of archives. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For cloud audit logs, record the following: Show uploads to storage and new sharing settings. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For data classification records, record the following: Identify which data would be valuable and where it is stored. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Volume anomaly detection: Baseline outbound volume per host and alert on sustained increases. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Small-transfer aggregation: Sum many small transfers to the same destination over a window. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Staging-to-transfer chain: Require archive creation followed by outbound traffic from the same host. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Rare destination alert: Flag uploads to destinations never seen in the environment. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Cloud upload review: Monitor new external sharing and large object writes. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Exfiltration detection is a baseline problem. Every organization has legitimate uploads, backups, and synchronization traffic. A rule that alerts on volume alone will fail. Combine volume with destination rarity, host role, and evidence of collection staging.

Splitting data into small transfers defeats simple thresholds. Aggregation over time and destination is necessary. A detection should sum many small events to the same destination and compare the total with a baseline.

Blocking an exfiltration channel without preserving evidence can damage an investigation. Flow records, proxy logs, and endpoint artifacts should be captured first. The response playbook must state this order clearly.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Data loss prevention | A dated record showing: Make large or sensitive transfers visible and controllable. |
| Egress control | A dated record showing: Restrict outbound destinations and protocols. |
| Cloud access policy | A dated record showing: Limit who can create external shares. |
| Collection detection | A dated record showing: Catch data staging before the transfer. |
| Encryption of stored data | A dated record showing: Reduce the value of stolen files. |
| Incident preservation | A dated record showing: Capture logs and artifacts before blocking the channel. |



Review point 1: watch for Legitimate uploads are common. Baselines and exclusions are required. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Small transfers evade thresholds. Aggregate over time and destination. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Encrypted traffic hides content. Metadata and context carry the signal. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Cloud sharing is hard to distinguish. Identity context matters. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Physical transfer leaves no network record. Other controls are needed. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Detection may come after loss. Early collection detection is more valuable. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Common mistakes follow.

Limit 1: Legitimate uploads are common. Baselines and exclusions are required. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 2: Small transfers evade thresholds. Aggregate over time and destination. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 3: Encrypted traffic hides content. Metadata and context carry the signal. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 4: Cloud sharing is hard to distinguish. Identity context matters. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 5: Physical transfer leaves no network record. Other controls are needed. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 6: Detection may come after loss. Early collection detection is more valuable. State the limit in the detection documentation so that a future reader does not over-claim.

> [!warning]+ Coverage is not security
>
> A mapped tactic does not mean the environment is safe. ATT&CK describes behavior, not risk, and it is not a complete framework. A coverage report proves only that a technique was considered. Validate controls, test telemetry, and review incidents before you claim protection.

## Relationship to Other Notes

Related notes in this domain: [[21-Collection]] [[22-Command-and-Control]] [[17-Defense-Evasion]] [[29-Network-and-DNS-Telemetry]] [[31-Detection-Coverage-and-Gaps]].

External domains are referenced by path text, for example `05-Linux-and-Ethical-Hacking-Tools/` for command examples and `10-Malware-Analysis/` for sample behavior. Do not duplicate those explanations here.

## Summary

Exfiltration is the data leaving the environment. Join file staging evidence to outbound network and cloud activity. Baseline per host, aggregate small transfers, and preserve evidence before you block the channel.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Mitigations](https://attack.mitre.org/mitigations/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.