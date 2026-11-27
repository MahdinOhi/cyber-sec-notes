---
title: "Groups, Software, and Campaigns"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - threat-intelligence
  - groups
  - software
  - campaigns
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Groups, Software, and Campaigns

> [!info]+ Key idea
>
> Groups, software, and campaigns add context to techniques. They help analysts find relevant procedures, but a public attribution is a claim with uncertainty, not a conclusion about your own incident.

## Introduction

A group is a named set of adversaries. Software is a tool or malware family used by adversaries. A campaign is a related series of intrusions over time. In ATT&CK, these objects connect to techniques through observed procedures.

Technique pages describe behavior without saying who used it. Threat reports often name a group. Linking the two helps an analyst ask: which techniques has this group used, which tools does it prefer, and which of those are relevant to my environment?

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

ATT&CK added groups and software to make the catalog useful for threat intelligence. A group object carries aliases, a description, and references to public reporting. A software object is typed as a tool or as malware. A campaign object groups related activity and links to groups.

The relationship types matter. A group uses software. Software uses techniques. A group uses techniques. A campaign is attributed to a group. When you read a report, keep these relationships separate. A tool can be shared by several groups, and a group can change tools.

Identifiers are stable labels. Group identifiers start with G, software with S, and campaigns with C. Names can have aliases, so the identifier is the reliable key in automation. For example, a parser should join on the G-number, not on a spelling of a group name.

Attribution is uncertain by nature. Public reporting may disagree on aliases or on whether two clusters are the same group. ATT&CK records what sources report. It does not prove who sat at a keyboard. Treat a group mapping as a lead for selecting techniques, not as evidence in an incident.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Group | A named adversary set with reported activity. |
| Software | A tool or malware family used in operations. |
| Tool | Legitimate or dual-use software used by an adversary. |
| Malware | Software designed to perform harmful actions. |
| Campaign | A series of related intrusion activities. |
| Alias | An alternate name for a group or tool. |
| Attribution | The claim that activity is linked to a named actor. |
| Confidence | A statement of how strongly a claim is supported. |
| Procedure example | A reported use of a technique by a group or tool. |
| Relationship object | A STIX object that connects two objects. |

A tool is not always malicious. Administrative utilities, scripting interpreters, and remote access clients appear in ATT&CK as software when adversaries use them. This is useful for defenders because it highlights behavior that blends into normal operations.
Aliases cause practical problems. Two vendors may use different names for the same group. A mapping table that records all aliases and the source for each one prevents duplicate analysis. Always cite the source of an alias claim.
Confidence should be written next to an attribution. High confidence does not mean certainty. It means the available evidence supports the claim strongly. Low confidence means the claim is weak. Both are more useful than an unqualified name.

## Architecture and Structure

The CTI layer sits beside the behavior layer. The diagram shows the relationships.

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
| Group object | Holds a name, aliases, and descriptive references. |
| Software object | Describes a tool or malware family. |
| Campaign object | Groups related activity over time. |
| Uses relationship | Connects a group or software to a technique. |
| Attributed-to relationship | Connects activity to a group. |
| Technique object | The behavior being used. |
| Procedure example | A concrete observation from reporting. |
| Source reference | The report behind a claim. |
| Alias record | An alternate name for the same object. |
| Confidence note | The analyst's judgement about a claim. |

When you use CTI to plan detection, start from techniques, not names. A named group may be relevant to your sector, but the reason it matters is the set of behaviors it uses. Extract those techniques, then check which are plausible in your environment. This avoids building detections for behavior that cannot occur on your platforms.

## How It Works in Practice

A safe workflow for using group information follows.

1. Find a credible report: Use a vendor, government, or research source with citations.
2. Record the identifier: Store the group or software identifier with the report.
3. Extract techniques: List the technique identifiers the source associates with the actor.
4. Check platforms: Keep only techniques that apply to systems you operate.
5. Check confidence: Note where the source expresses uncertainty.
6. Compare with local telemetry: Ask which of the techniques you could observe.
7. Write a detection plan: Convert the highest-value techniques into analytics.
8. Avoid actor labels in alerts: Name behavior in alerts, not a group

### Synthetic incident example

A fictional retail company reads a report about a group that targets payment systems. The report names a tool and lists several techniques, including valid accounts (T1078) and remote services (T1021). The analyst records the group identifier and the report date. She drops a technique that targets a platform the company does not run. For the remaining two techniques, she checks local authentication logs and remote access records. She writes two detection strategies and explicitly states that no attribution is claimed for her own environment. This keeps intelligence useful without overreach.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Threat intelligence reports. Provide the source text and date for an attribution claim. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Group and software identifiers. Provide stable keys for automation. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Technique tags in reports. Point to the behavior to investigate. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Local platform inventory. Determines which reported techniques are plausible. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Authentication telemetry. Often required for reported valid account behavior. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Remote access logs. Often required for reported lateral movement behavior. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

CTI informs detection priorities. It does not replace detection engineering.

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

Approach 1 is Technique extraction. Read a report and list every technique identifier with a source quote. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Actor-agnostic rules. Write detections around behavior so they remain useful when tools change. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Confidence tagging. Store confidence with each intelligence-derived hypothesis. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Report freshness check. Prefer recent reports and note when a claim is old. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Bias review. Check whether a detection targets a specific actor name instead of behavior. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Threat intelligence program. Define how reports are collected, scored, and shared. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Source validation. Prefer primary sources and record access dates. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Least privilege. Reduce the value of the valid accounts frequently reported by groups. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Remote access control. Restrict and log remote services used for lateral movement. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Detection ownership. Assign each intelligence-derived technique to an engineer. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Review cadence. Revisit intelligence mappings when new reports appear. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Identifier lookup: Find the official page for one group and one software identifier.
2. Alias table: Build a small table with two aliases and a source for each.
3. Technique extraction: List the techniques named in a public report with quotes.
4. Platform filter: Remove techniques that do not apply to a lab environment.
5. Attribution language: Rewrite an alert description so it names behavior instead of a group.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Count how many active techniques each group uses in a local Enterprise STIX bundle. This helps prioritize intelligence-driven detection work.

### Prerequisites and dependencies

Python 3.9 or later and the official Enterprise STIX JSON file. No external package is required.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from collections import Counter
from pathlib import Path

bundle = json.loads(Path("enterprise-attack.json").read_text(encoding="utf-8"))
active_tech = set()
tech_name = {}
for obj in bundle["objects"]:
    if obj.get("type") != "attack-pattern" or obj.get("revoked"):
        continue
    for ref in obj.get("external_references", []):
        if ref.get("source_name") == "mitre-attack":
            active_tech.add(obj["id"])
            tech_name[obj["id"]] = ref["external_id"]

groups = {o["id"]: o["name"] for o in bundle["objects"]
          if o.get("type") == "intrusion-set" and not o.get("revoked")}
counts = Counter()
for rel in bundle["objects"]:
    if rel.get("type") != "relationship" or rel.get("relationship_type") != "uses":
        continue
    if rel.get("source_ref") in groups and rel.get("target_ref") in active_tech:
        counts[rel["source_ref"]] += 1

for sid, n in counts.most_common(5):
    print(f"{sid}\t{groups[sid]}\t{n}")
```

### How the code works

The script builds a set of active technique object identifiers, then counts `uses` relationships whose source is a group and whose target is an active technique. It prints the five busiest groups. The count is a property of the local bundle and a narrow relationship type; it is not a measure of danger.

### Execution

Run `python group_technique_counts.py` next to the official JSON file. Use a lab folder and a normal user account.

### Expected output format

Tab-separated group identifier, group name, and count for five groups. Results depend on the release.

### Error handling

An empty result means the bundle lacks relationship objects or the relationship type changed. Verify the file. A KeyError on a name means a group object is missing from the map; the script assumes every referenced group is present.

### Security considerations

The script reads public local data and prints public metadata. It does not access external services or store personal information.

### Limitations

The script ignores software-to-technique relationships and confidence. It also counts techniques, not procedures. Use it as a starting point for research, not as a ranking of threat actors.

### Testing method

Run against a handcrafted bundle with one group and two techniques and confirm the count is two. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. Groups, software, and campaigns add context to techniques. They help analysts find relevant procedures, but a public attribution is a claim with uncertainty, not a conclusion about your own incident. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For threat intelligence reports, record the following: Provide the source text and date for an attribution claim. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For group and software identifiers, record the following: Provide stable keys for automation. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For technique tags in reports, record the following: Point to the behavior to investigate. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For local platform inventory, record the following: Determines which reported techniques are plausible. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For authentication telemetry, record the following: Often required for reported valid account behavior. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For remote access logs, record the following: Often required for reported lateral movement behavior. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Technique extraction: Read a report and list every technique identifier with a source quote. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Actor-agnostic rules: Write detections around behavior so they remain useful when tools change. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Confidence tagging: Store confidence with each intelligence-derived hypothesis. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Report freshness check: Prefer recent reports and note when a claim is old. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Bias review: Check whether a detection targets a specific actor name instead of behavior. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Public reporting is uneven. Some groups have extensive documentation and others have almost none. A detection program that prioritizes only well-documented actors will overfit to the reporting bias. Use sector, platform, and asset value as additional inputs to prioritization.

Software reused across groups is valuable for detection. If several actors use the same legitimate utility, behavior-based detection of that utility's misuse gives broader coverage than an indicator tied to one campaign. This is one reason ATT&CK separates software from groups.

Attribution claims can change. A report may split one cluster into two groups or merge two names. A stable identifier helps, but even identifiers can be revoked. Keep a migration record for CTI objects as well as for techniques.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Threat intelligence program | A dated record showing: Define how reports are collected, scored, and shared. |
| Source validation | A dated record showing: Prefer primary sources and record access dates. |
| Least privilege | A dated record showing: Reduce the value of the valid accounts frequently reported by groups. |
| Remote access control | A dated record showing: Restrict and log remote services used for lateral movement. |
| Detection ownership | A dated record showing: Assign each intelligence-derived technique to an engineer. |
| Review cadence | A dated record showing: Revisit intelligence mappings when new reports appear. |



Review point 1: watch for Public groups are partial. They represent reported activity, not all activity. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Aliases create duplicates. The same actor may have several names. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Attribution is not proof. A group name in a report does not identify your intruder. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Tools are shared. One utility can be used by many unrelated actors. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Reporting is biased. Well-studied groups appear more often in catalogs. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Campaign links are uncertain. Related intrusions may be linked on weak evidence. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: Public groups are partial. They represent reported activity, not all activity. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Aliases create duplicates. The same actor may have several names. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Attribution is not proof. A group name in a report does not identify your intruder. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Tools are shared. One utility can be used by many unrelated actors. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Reporting is biased. Well-studied groups appear more often in catalogs. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: Campaign links are uncertain. Related intrusions may be linked on weak evidence. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[03-Tactics-Techniques-and-Procedures]] [[09-Technique-Identifiers-and-Relationships]] [[10-STIX-and-TAXII]] [[33-Technique-Mapping-Workflow]] [[36-ATT-CK-Limitations]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Groups, software, and campaigns explain who used a technique and where it was reported. Extract techniques from intelligence, filter them to your platforms, and write behavior-focused detections without claiming attribution for your own incidents.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Groups](https://attack.mitre.org/groups/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Software](https://attack.mitre.org/software/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Campaigns](https://attack.mitre.org/campaigns/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK STIX Data Repository](https://github.com/mitre-attack/attack-stix-data) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.