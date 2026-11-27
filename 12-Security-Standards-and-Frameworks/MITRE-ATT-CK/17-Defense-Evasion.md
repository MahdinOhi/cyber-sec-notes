---
title: "Defense Evasion (Stealth and Defense Impairment)"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - enterprise-tactics
  - defense-evasion
  - TA0005
  - TA0112
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Defense Evasion (Stealth and Defense Impairment)

> [!info]+ Key idea
>
> Defense evasion describes behavior that hides adversary actions or breaks defensive tooling. In ATT&CK v20.1 this area is represented by two official tactics: Stealth (TA0005) and Defense Impairment (TA0112). This note covers both so the full official set is studied.

## Introduction

Stealth (TA0005) is the adversary's attempt to hide and appear as normal behavior. Defense Impairment (TA0112) is the adversary's attempt to break security mechanisms, pipelines, and tooling so defenders cannot see or trust what is happening. Older material used the single phrase Defense Evasion for this area. The v20.1 matrix lists fifteen Enterprise tactics, including both of these columns.

This note matters because evasion changes the reliability of every other detection. An adversary who clears logs or disables an agent can render a coverage report meaningless. A team must monitor the integrity of its own telemetry as well as the behavior of the adversary.

This vault organizes Enterprise tactics into fourteen study notes. ATT&CK v20.1 itself publishes fifteen Enterprise tactics. The official v20.1 matrix separates the older Defense Evasion area into two columns named Stealth (TA0005) and Defense Impairment (TA0112). The note at `17-Defense-Evasion.md` covers both columns so that the full official set is studied. Every technique identifier in this note was checked against the official v20.1 STIX release.

## Tactical Objective

The objective is to avoid detection and to reduce the defender's ability to respond. Hiding methods include obfuscation, masquerading, indicator removal, and trusted utility abuse. Impairment methods include disabling tools, modifying firewalls, changing policy, and exploiting security software. Both are often performed after privilege escalation and before credential access or impact.

A tactic answers the question why an adversary performs an action. It does not name a tool or a command. The same technique can support several tactics, so a single event can appear in more than one column of the matrix. Keep the objective in mind when you triage an alert: the objective explains what the adversary is trying to achieve next.

| Attribute | Description |
| --- | --- |
| Official tactics | Stealth TA0005 and Defense Impairment TA0112 in v20.1. |
| Vault convention | One study note covers both official columns. |
| Core evidence | Tool status, log integrity, process lineage, and configuration changes. |

## Techniques and Mechanisms

The techniques below are split between hiding and impairing. Hiding techniques make malicious behavior look ordinary. Impairment techniques reduce or remove the defender's visibility. Both depend on trust: trust in a process name, trust in a tool, or trust in a log record.

Representative techniques follow.

Technique 1 is Indicator Removal (T1070). The adversary deletes files, clears logs, or removes artifacts. In Stealth, this hides earlier actions. Gaps in log sequences and file deletion events are the primary evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 2 is Obfuscated Files or Information (T1027). The adversary encodes or encrypts payloads and scripts. High entropy, unusual encoding, and decoding behavior are visible in command lines and file analysis. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 3 is Masquerading (T1036). The adversary names a file or process to look legitimate. Compare the on-disk name with executable metadata and the path from which it runs. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 4 is Hide Artifacts (T1564). The adversary uses hidden files, alternate streams, or unusual directories. File listings with attributes and hidden paths provide evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 5 is Disable or Modify Tools (T1685). The adversary disables or alters security tools. This is a Defense Impairment technique in v20.1. Tool status events and configuration changes are strong signals. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 6 is Disable or Modify System Firewall (T1686). The adversary changes firewall rules to allow traffic. Firewall configuration diffs and policy logs reveal the change. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 7 is Exploitation for Defense Impairment (T1687). The adversary exploits a flaw in a security product to impair it. Version records and unexpected process termination are useful evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 8 is Domain or Tenant Policy Modification (T1484). The adversary changes identity or domain policy to weaken controls. Directory and cloud audit logs record the change. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

### Attack progression diagram

```mermaid
flowchart TD
A["Established foothold"] --> B["Hide with obfuscation or masquerading"]
A["Established foothold"] --> C["Impair tools or policy"]
B["Hide with obfuscation or masquerading"] --> D["Behavior looks normal"]
C["Impair tools or policy"] --> E["Telemetry stops or changes"]
F["Sensor health and config diff"] --> G["Detection strategy"]
G["Detection strategy"] --> H["Alert on missing or altered evidence"]
```

The diagram separates hiding from impairment. Hiding changes how behavior appears. Impairment changes the defender's instruments. The bottom path is essential: a sensor health check and a configuration diff can detect impairment even when the adversary successfully hides the underlying action.

### Synthetic incident walkthrough

A fictional company receives a sensor health alert showing that an endpoint agent stopped reporting on one server. An analyst finds that a security service was disabled shortly after a user-level process gained elevated privileges. The events map to tool impairment (T1685) and indicator removal (T1070). The team treats the host as untrusted, isolates it, and rebuilds from a known image. They add a rule that alerts whenever a security service stops outside a maintenance window. The important lesson is that the missing telemetry was itself the strongest indicator.

## Telemetry

Detection of this tactic depends on several evidence sources. In v20.1, data sources are deprecated in favor of data components referenced by analytics. The names below describe the kind of evidence to collect, not a product.

Prioritize these evidence sources.

Source 1 is Sensor health records. Show when an agent stops reporting or drops event types. Alert on absence as well as presence. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 2 is Security tool status. Records service state, driver load, and policy status for endpoint products. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 3 is Log integrity telemetry. Shows gaps, deletions, and clearing of event logs. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 4 is Configuration change records. Show firewall, domain, and tenant policy changes. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 5 is File and process metadata. Shows masquerading through name and metadata mismatches. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 6 is Command line and decoding telemetry. Shows obfuscation and deobfuscation behavior. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

## Detection

Detection approaches for this tactic include the following.

Approach 1 is Telemetry absence alert. Generate an alert when an expected data component stops arriving from a host. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 2 is Configuration diff review. Compare security policy and firewall rules with an approved baseline. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 3 is Metadata mismatch check. Compare file names with embedded metadata and expected paths. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 4 is Log sequence check. Detect gaps in event numbering or sudden truncation of a log. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 5 is Tool change correlation. Correlate a security tool change with a privilege change on the same host. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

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

Measure 1 is Protect telemetry. Store logs off-host and restrict who can modify them. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 2 is Tamper protection. Enable product features that prevent unauthorized tool changes. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 3 is Configuration baseline. Maintain approved firewall and policy settings. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 4 is Least privilege. Reduce the accounts that can alter security tools. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 5 is Application control. Limit which binaries can execute, including renamed utilities. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 6 is Health monitoring. Alert on sensor failure as a security event. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

## Related Techniques

This area connects to almost every other tactic. Indicator removal hides earlier execution and credential access. Impaired tools make lateral movement and exfiltration harder to detect. Masquerading supports persistence when a renamed binary is placed in an autostart location. Because evasion attacks the detection layer itself, a team should review these techniques whenever it evaluates coverage claims.

| Related tactic | Why the link matters |
| --- | --- |
| Privilege Escalation | Higher privilege is often needed to disable security tools. |
| Credential Access | Obfuscation hides credential dumping commands. |
| Impact | Log clearing and tool impairment often precede ransomware. |
| Detection Engineering | A coverage claim is invalid if the sensors can be disabled. |

## Defensive Exercises

1. Check sensor health: Disable an agent on a lab host and confirm the absence alert fires.
2. Find a masquerade: Compare file names with metadata in a lab sample set.
3. Review a config diff: Change a lab firewall rule and verify the baseline alert.
4. Detect log clearing: Clear a test log and identify the gap in the sequence.
5. Write an impairment playbook: List the steps to take when telemetry from a host disappears.

All exercises use a local lab and synthetic data. Record your observations in a table with columns for technique, data component, detection result, and tuning action.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

List active Enterprise techniques for the Defense Impairment (TA0112) tactic from a local ATT&CK v20.1 STIX bundle. This supports a tactic-scoped coverage review.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack-20.1.json` file in the same folder. No third-party package is needed. Use a lab folder and a normal user account.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

PHASE = "defense-impairment"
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



Write one sentence that names the behavior and the reason it matters. Defense evasion describes behavior that hides adversary actions or breaks defensive tooling. In ATT&CK v20.1 this area is represented by two official tactics: Stealth (TA0005) and Defense Impairment (TA0112). This note covers both so the full official set is studied. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For sensor health records, record the following: Show when an agent stops reporting or drops event types. Alert on absence as well as presence. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For security tool status, record the following: Records service state, driver load, and policy status for endpoint products. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For log integrity telemetry, record the following: Shows gaps, deletions, and clearing of event logs. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For configuration change records, record the following: Show firewall, domain, and tenant policy changes. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For file and process metadata, record the following: Shows masquerading through name and metadata mismatches. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For command line and decoding telemetry, record the following: Shows obfuscation and deobfuscation behavior. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Telemetry absence alert: Generate an alert when an expected data component stops arriving from a host. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Configuration diff review: Compare security policy and firewall rules with an approved baseline. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Metadata mismatch check: Compare file names with embedded metadata and expected paths. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Log sequence check: Detect gaps in event numbering or sudden truncation of a log. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Tool change correlation: Correlate a security tool change with a privilege change on the same host. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

The v20.1 split into Stealth and Defense Impairment is useful operationally. Stealth asks whether behavior looks normal. Defense Impairment asks whether the defender's tools still work. A detection program can assign these questions to different teams: analytics engineering for stealth, and platform engineering for tool integrity.

Log deletion is not always malicious. Log rotation and retention jobs remove old events by design. A detection must distinguish expected rotation from a sudden clearing of recent events. Maintain a record of legitimate maintenance windows and correlate with those records.

A coverage report that ignores tool integrity is fragile. An analytic may be perfectly written and still never fire because the agent was disabled. Include sensor health and administrative change records in every coverage review.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Protect telemetry | A dated record showing: Store logs off-host and restrict who can modify them. |
| Tamper protection | A dated record showing: Enable product features that prevent unauthorized tool changes. |
| Configuration baseline | A dated record showing: Maintain approved firewall and policy settings. |
| Least privilege | A dated record showing: Reduce the accounts that can alter security tools. |
| Application control | A dated record showing: Limit which binaries can execute, including renamed utilities. |
| Health monitoring | A dated record showing: Alert on sensor failure as a security event. |



Review point 1: watch for The labels changed between releases. Older notes use Defense Evasion; v20.1 uses two tactics. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Missing logs can be routine. Rotation and retention can mimic clearing. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Masquerading is often legitimate. Renamed tools and custom binaries are common. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Impairment may be partial. Only one event type or one host may be affected. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Signed tools can be abused. A valid signature does not prove benign intent. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Absence of an alert is weak evidence. The rule may have been disabled. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Common mistakes follow.

Limit 1: The labels changed between releases. Older notes use Defense Evasion; v20.1 uses two tactics. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 2: Missing logs can be routine. Rotation and retention can mimic clearing. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 3: Masquerading is often legitimate. Renamed tools and custom binaries are common. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 4: Impairment may be partial. Only one event type or one host may be affected. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 5: Signed tools can be abused. A valid signature does not prove benign intent. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 6: Absence of an alert is weak evidence. The rule may have been disabled. State the limit in the detection documentation so that a future reader does not over-claim.

> [!warning]+ Coverage is not security
>
> A mapped tactic does not mean the environment is safe. ATT&CK describes behavior, not risk, and it is not a complete framework. A coverage report proves only that a technique was considered. Validate controls, test telemetry, and review incidents before you claim protection.

## Relationship to Other Notes

Related notes in this domain: [[14-Execution]] [[16-Privilege-Escalation]] [[18-Credential-Access]] [[25-ATT-CK-Detection-Engineering]] [[36-ATT-CK-Limitations]].

External domains are referenced by path text, for example `05-Linux-and-Ethical-Hacking-Tools/` for command examples and `10-Malware-Analysis/` for sample behavior. Do not duplicate those explanations here.

## Summary

Defense evasion covers hiding and impairing. In v20.1 these are Stealth and Defense Impairment. Monitor the health and configuration of your own telemetry, because an adversary who breaks the sensors invalidates every coverage claim.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Mitigations](https://attack.mitre.org/mitigations/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.