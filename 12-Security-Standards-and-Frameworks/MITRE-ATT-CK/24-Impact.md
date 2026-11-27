---
title: "Impact"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - enterprise-tactics
  - impact
  - TA0040
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Impact

> [!info]+ Key idea
>
> Impact is the adversary's manipulation, interruption, or destruction of systems and data. Ransomware, data destruction, service stopping, and resource hijacking are common forms. Detection focuses on mass file changes, recovery tampering, and abnormal service state.

## Introduction

Impact (TA0040) is the final Enterprise tactic in the v20.1 matrix. The adversary tries to manipulate, interrupt, or destroy systems and data. Impact includes encryption of files for ransom, wiping of disks, disabling of recovery, and denial of service.

This tactic matters because it causes direct operational harm. A defender may detect earlier tactics but still fail to stop the final action if response is slow. Impact detection must be fast and must trigger a pre-agreed response.

This vault organizes Enterprise tactics into fourteen study notes. ATT&CK v20.1 itself publishes fifteen Enterprise tactics. The official v20.1 matrix separates the older Defense Evasion area into two columns named Stealth (TA0005) and Defense Impairment (TA0112). The note at `17-Defense-Evasion.md` covers both columns so that the full official set is studied. Every technique identifier in this note was checked against the official v20.1 STIX release.

## Tactical Objective

The objective is disruption or coercion. The adversary may encrypt data to demand payment, delete backups to prevent recovery, stop services to interrupt operations, or consume resources for profit. Each action changes many objects at once, which creates a detectable pattern.

A tactic answers the question why an adversary performs an action. It does not name a tool or a command. The same technique can support several tactics, so a single event can appear in more than one column of the matrix. Keep the objective in mind when you triage an alert: the objective explains what the adversary is trying to achieve next.

| Attribute | Description |
| --- | --- |
| Tactic identifier | TA0040, verified in the official v20.1 Enterprise tactics list. |
| Core evidence | Mass file changes, backup tampering, service state, and resource use. |
| Response need | Pre-approved containment authority is essential. |

## Techniques and Mechanisms

Impact techniques differ by the type of harm. Some destroy or encrypt data. Some interrupt availability. Some remove access or manipulate resources. Detection should cover both the preparation, such as backup deletion, and the final action.

Representative techniques follow.

Technique 1 is Data Encrypted for Impact (T1486). The adversary encrypts files and demands payment. Mass file renames with a common extension and high write volume are strong signals. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 2 is Data Destruction (T1485). The adversary deletes or overwrites files. A sudden burst of deletions across many paths is visible in file telemetry. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 3 is Inhibit System Recovery (T1490). The adversary deletes shadow copies or backup catalogs. Command lines that disable recovery are high-value indicators. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 4 is Service Stop (T1489). The adversary stops services to interrupt operations or disable tools. Service state changes are the evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 5 is Disk Wipe (T1561). The adversary destroys disk contents or boot records. Low-level write activity and boot failures are signals. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 6 is Network Denial of Service (T1498). The adversary overwhelms network capacity. Flow volume and connection rates reveal the flood. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

### Attack progression diagram

```mermaid
flowchart TD
A["Access to many systems"] --> B["Disable recovery"]
B["Disable recovery"] --> C["Mass file modification"]
C["Mass file modification"] --> D["Ransom note or disruption"]
E["File and service telemetry"] --> F["High-priority alert"]
F["High-priority alert"] --> G["Pre-approved containment"]
```

The diagram shows a common ransomware chain. Recovery tampering comes before encryption because the adversary wants payment to be the only option. Detecting the preparation gives a responder a chance to act before files are changed.

### Synthetic incident walkthrough

A fictional company alerts when a workstation deletes volume shadow copies and then begins renaming files across a shared drive. The events map to inhibit system recovery (T1490) and data encrypted for impact (T1486). The responder has pre-approved authority to isolate the host and disable the account. The team preserves the ransom note and flow records before rebuilding. Their post-incident review adds a rule that treats recovery deletion as a critical alert rather than a routine administrative command.

## Telemetry

Detection of this tactic depends on several evidence sources. In v20.1, data sources are deprecated in favor of data components referenced by analytics. The names below describe the kind of evidence to collect, not a product.

Prioritize these evidence sources.

Source 1 is File modification telemetry. Shows mass renames, writes, and deletions. The primary source for encryption and destruction. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 2 is Backup and recovery logs. Show deletion of shadow copies, snapshots, and backup catalogs. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 3 is Service state records. Show services stopped or disabled across hosts. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 4 is Network flow volume. Shows denial of service floods and unusual outbound volume. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 5 is Process command lines. Show the commands used to disable recovery or stop services. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 6 is Asset criticality data. Identifies which systems matter most when an impact alert fires. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

## Detection

Detection approaches for this tactic include the following.

Approach 1 is Mass file change rate. Alert when a process renames or writes files at an abnormal rate. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 2 is Recovery tampering alert. Treat deletion of backups or shadow copies as a critical signal. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 3 is Service stop correlation. Correlate multiple service stops across hosts in a short window. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 4 is Flow flood detection. Detect abnormal connection rates and volumes at the network edge. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 5 is Impact chain. Require recovery tampering plus file changes for a high-priority alert. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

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

Measure 1 is Immutable backups. Keep at least one copy that cannot be modified by compromised accounts. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 2 is Recovery testing. Prove that backups can be restored under realistic conditions. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 3 is Least privilege. Limit accounts that can delete backups or stop security services. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 4 is Application control. Block unauthorized encryptors and tools. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 5 is Network capacity planning. Reduce the effect of denial of service floods. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 6 is Response authority. Pre-approve isolation steps so responders do not wait during an impact event. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

## Related Techniques

Impact is often the end of a chain that includes initial access, lateral movement, and defense evasion. Recovery tampering may follow privilege escalation. Data may be collected and exfiltrated before encryption. Because impact moves quickly, earlier detections are more valuable than a perfect detection at the final step.

| Related tactic | Why the link matters |
| --- | --- |
| Defense Evasion | Security tools may be disabled before impact. |
| Privilege Escalation | Backup deletion usually requires elevated rights. |
| Collection | Data may be stolen before encryption. |
| Exfiltration | Stolen data may be used for extortion. |

## Defensive Exercises

1. Simulate mass rename: Rename benign files in a lab folder and verify the rate alert.
2. Test backup protection: Attempt to delete a protected backup with a limited account.
3. Stop a lab service: Stop a test service and confirm the state change alert.
4. Review response authority: Write down who may isolate a host without approval.
5. Restore a backup: Perform a test restore and document the time required.

All exercises use a local lab and synthetic data. Record your observations in a table with columns for technique, data component, detection result, and tuning action.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

List active Enterprise techniques for the Impact (TA0040) tactic from a local ATT&CK v20.1 STIX bundle. This supports a tactic-scoped coverage review.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack-20.1.json` file in the same folder. No third-party package is needed. Use a lab folder and a normal user account.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

PHASE = "impact"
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



Write one sentence that names the behavior and the reason it matters. Impact is the adversary's manipulation, interruption, or destruction of systems and data. Ransomware, data destruction, service stopping, and resource hijacking are common forms. Detection focuses on mass file changes, recovery tampering, and abnormal service state. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For file modification telemetry, record the following: Shows mass renames, writes, and deletions. The primary source for encryption and destruction. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For backup and recovery logs, record the following: Show deletion of shadow copies, snapshots, and backup catalogs. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For service state records, record the following: Show services stopped or disabled across hosts. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For network flow volume, record the following: Shows denial of service floods and unusual outbound volume. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For process command lines, record the following: Show the commands used to disable recovery or stop services. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For asset criticality data, record the following: Identifies which systems matter most when an impact alert fires. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Mass file change rate: Alert when a process renames or writes files at an abnormal rate. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Recovery tampering alert: Treat deletion of backups or shadow copies as a critical signal. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Service stop correlation: Correlate multiple service stops across hosts in a short window. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Flow flood detection: Detect abnormal connection rates and volumes at the network edge. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Impact chain: Require recovery tampering plus file changes for a high-priority alert. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Impact detection is measured in minutes. A rule that fires after encryption is complete may still help with recovery but not with prevention. This is why recovery tampering is a critical early signal. A team should treat it with the same urgency as the encryption itself.

Ransomware operations vary. Some groups encrypt quickly, some exfiltrate first, and some only disrupt services. A detection program should cover several paths rather than assuming one playbook. Immutable backups are valuable in all cases because they restore options.

Denial of service and resource hijacking do not involve file encryption. They still cause real harm. Network telemetry and resource monitoring must be part of the impact coverage review, not an afterthought.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Immutable backups | A dated record showing: Keep at least one copy that cannot be modified by compromised accounts. |
| Recovery testing | A dated record showing: Prove that backups can be restored under realistic conditions. |
| Least privilege | A dated record showing: Limit accounts that can delete backups or stop security services. |
| Application control | A dated record showing: Block unauthorized encryptors and tools. |
| Network capacity planning | A dated record showing: Reduce the effect of denial of service floods. |
| Response authority | A dated record showing: Pre-approve isolation steps so responders do not wait during an impact event. |



Review point 1: watch for Impact can be fast. Late detection may not prevent loss. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Backups can be reachable. Immutable copies are required. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Not all impact encrypts files. Service and network attacks differ. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Mass changes can be legitimate. Bulk administration must be baselined. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Response delay is a control failure. Authority must be pre-approved. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Recovery is not detection. A restored system may still be compromised. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Common mistakes follow.

Limit 1: Impact can be fast. Late detection may not prevent loss. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 2: Backups can be reachable. Immutable copies are required. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 3: Not all impact encrypts files. Service and network attacks differ. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 4: Mass changes can be legitimate. Bulk administration must be baselined. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 5: Response delay is a control failure. Authority must be pre-approved. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 6: Recovery is not detection. A restored system may still be compromised. State the limit in the detection documentation so that a future reader does not over-claim.

> [!warning]+ Coverage is not security
>
> A mapped tactic does not mean the environment is safe. ATT&CK describes behavior, not risk, and it is not a complete framework. A coverage report proves only that a technique was considered. Validate controls, test telemetry, and review incidents before you claim protection.

## Relationship to Other Notes

Related notes in this domain: [[16-Privilege-Escalation]] [[17-Defense-Evasion]] [[21-Collection]] [[23-Exfiltration]] [[31-Detection-Coverage-and-Gaps]].

External domains are referenced by path text, for example `05-Linux-and-Ethical-Hacking-Tools/` for command examples and `10-Malware-Analysis/` for sample behavior. Do not duplicate those explanations here.

## Summary

Impact causes direct harm. Prioritize early signals such as recovery tampering and mass file change rates. Maintain immutable backups, pre-approve containment, and cover service and network disruption as well as encryption.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Mitigations](https://attack.mitre.org/mitigations/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.