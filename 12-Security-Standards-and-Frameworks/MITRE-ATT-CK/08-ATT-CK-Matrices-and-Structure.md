---
title: "ATT&CK Matrices and Structure"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - matrix
  - architecture
  - navigation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# ATT&CK Matrices and Structure

> [!info]+ Key idea
>
> A matrix arranges tactics as columns and techniques as cells. It is a navigation aid for behavior, not a scorecard and not a complete model of an environment.

## Introduction

An ATT&CK matrix is a grid. Each column is a tactic. Each cell contains techniques that can achieve that tactic. ATT&CK publishes matrices for Enterprise, Mobile, and ICS, plus views for specific platforms.

The matrix makes a large catalog browsable. It also exposes relationships: a technique appearing in two columns can serve two goals, and a column with many techniques suggests many ways to reach a goal.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

The first matrix was built for Enterprise systems. It used columns for tactics and rows for techniques. Later, sub-techniques were added and the display became expandable rather than a simple flat list.

Each domain has its own matrix. The Enterprise matrix in v20.1 has fifteen tactic columns: Reconnaissance, Resource Development, Initial Access, Execution, Persistence, Privilege Escalation, Stealth, Defense Impairment, Credential Access, Discovery, Lateral Movement, Collection, Command and Control, Exfiltration, and Impact. This vault studies these through fourteen notes and covers Stealth and Defense Impairment together in the Defense Evasion note.

The order of columns loosely follows an intrusion, but it is not a strict timeline. Adversaries skip columns, repeat them, and operate in parallel. A matrix is a taxonomy. Treating it as a step-by-step attack path is a common mistake.

Navigator layers sit on top of the matrix. A layer can color cells to show coverage, confidence, severity, or the techniques used by a group. Layers are views of the same data; they do not change the catalog.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Matrix | A grid of tactics and techniques. |
| Column | A tactic in the matrix. |
| Cell | A technique placed under a tactic. |
| Sub-technique row | An expandable variant under a technique. |
| Domain matrix | A matrix for Enterprise, Mobile, or ICS. |
| Platform view | A filtered matrix for one platform. |
| Navigator layer | A JSON overlay that colors or annotates cells. |
| Tactic short name | The machine-readable name used in STIX kill chain phases. |
| Coverage layer | A Navigator layer that shows detected techniques. |
| Gap layer | A layer that shows techniques without detection. |

A tactic short name matters in automation. In STIX data, a technique links to a tactic through a kill chain phase whose name is the short form, such as `initial-access` or `credential-access`. A parser that groups by short name will reproduce the matrix.
A platform view reduces noise. A team that only manages Linux endpoints can hide Windows-specific techniques. This is useful for training and for planning, but the hidden techniques must be recorded as out of scope rather than forgotten.
A gap layer is more valuable than a coverage layer in many reviews. A coverage layer shows success, which can be overstated. A gap layer forces a conversation about what is missing and why.

## Architecture and Structure

The matrix is one view of a deeper object graph. The diagram shows the full ATT&CK architecture required by this module.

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
| Matrix object | Defines the ordered list of tactics for a domain. |
| Tactic object | Holds a name, short name, and identifier. |
| Technique object | Holds behavior, platforms, and kill chain phases. |
| Sub-technique object | Holds a variant and a parent relationship. |
| Relationship object | Links techniques to tactics, groups, software, and mitigations. |
| Detection strategy object | Groups analytics for a technique. |
| Analytic object | Holds platform-specific logic. |
| Mitigation object | Describes a defensive option. |
| CTI object | Describes groups, software, and campaigns. |
| Layer object | A user-created overlay for visualization. |

The matrix object in STIX data lists tactic references in order. A tool can read that list and place techniques into columns by matching kill chain phases. This is exactly what Navigator does. Understanding this mechanism helps you debug a layer that displays a technique in an unexpected place.

## How It Works in Practice

Use this method to build a matrix view for a review.

1. Choose a domain: Load Enterprise, Mobile, or ICS data.
2. Choose a platform filter: Keep only systems you operate.
3. List the tactic columns: Read them from the matrix object, not from memory.
4. Place techniques: Group techniques by kill chain phase.
5. Expand sub-techniques: Show detail only for techniques under discussion.
6. Apply a layer: Overlay coverage or gaps from your own records.
7. Annotate exclusions: Explain any empty or hidden cells.
8. Export the view: Save the layer as JSON for review and version control.

### Synthetic incident example

A fictional team prepares a matrix review for Linux servers. They load the Enterprise matrix and filter to Linux. They place each technique by its kill chain phase. They apply a layer colored green where a tested analytic exists and red where telemetry is missing. The red cells cluster in credential access and collection. The team then asks why: the servers do not collect audit events for sensitive file reads. The matrix becomes a planning tool rather than a poster.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use STIX matrix object. The authoritative ordered list of tactic columns. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Kill chain phases. The links that place a technique in a column. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Platform attributes. The metadata used to filter a view. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Sub-technique relationships. The parent-child links that expand rows. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Layer files. The JSON overlays that carry your annotations. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Rule tags. The technique identifiers that feed a coverage layer. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

A matrix view helps detection teams find blind spots, but color alone is not evidence.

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

Approach 1 is Layer generation. Build a layer from rule tags and label each cell with the rule count. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Evidence-backed colors. Only color a cell green when a test has passed, not when a rule exists. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Gap comments. Add a comment to each red cell naming the missing data component. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Version stamping. Store the ATT&CK version in the layer metadata. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Review export. Save the layer with the review date and the reviewer's name. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Scoped views. Hide out-of-scope platforms but keep a written exclusion list. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Layer governance. Store layers in version control with review requirements. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Evidence rules. Define what qualifies as a green cell. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Regular review. Rebuild layers after a major release. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Shared vocabulary. Use tactic short names consistently in tickets. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Training. Teach readers that the matrix is a taxonomy, not a timeline. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Read a matrix object: Print the ordered tactic short names from a STIX bundle.
2. Group techniques: Group active techniques by kill chain phase.
3. Build a layer: Create a small JSON layer with two colored techniques.
4. Explain a dual-column technique: Find one technique in two columns and explain it.
5. Critique a layer: Find a green cell and ask what evidence supports it.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Build a simple matrix index from a local STIX bundle by grouping active techniques under their kill chain phases.

### Prerequisites and dependencies

Python 3.9 or later and the official Enterprise STIX JSON file. No external package is required.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from collections import defaultdict
from pathlib import Path

bundle = json.loads(Path("enterprise-attack.json").read_text(encoding="utf-8"))
columns = [o for o in bundle["objects"] if o.get("type") == "x-mitre-matrix"]
phases = [o.get("x_mitre_shortname") for o in columns[0].get("tactic_refs", [])]
tactic_names = {o["id"]: o.get("x_mitre_shortname")
                for o in bundle["objects"] if o.get("type") == "x-mitre-tactic"}
index = defaultdict(list)
for obj in bundle["objects"]:
    if obj.get("type") != "attack-pattern" or obj.get("revoked"):
        continue
    for phase in obj.get("kill_chain_phases", []):
        if phase.get("kill_chain_name") == "mitre-attack":
            index[phase.get("phase_name")].append(obj["name"])

for phase in phases:
    print(f"{phase}: {len(index.get(phase, []))} techniques")
```

### How the code works

The script reads the tactic order from the matrix object instead of hardcoding it. It maps tactic object identifiers to short names, then groups active techniques by kill chain phase. Printing counts per column gives a quick structural check. It does not build a full Navigator layer.

### Execution

Run `python matrix_index.py` beside the official JSON file. Use a lab folder.

### Expected output format

One line per tactic column with a count. The ordered list should match the official matrix page for that release.

### Error handling

IndexError means no matrix object was found. Confirm that the file is the Enterprise collection. A column with zero techniques suggests the file is incomplete.

### Security considerations

The script reads local public data and prints public metadata only.

### Limitations

The script counts top-level techniques and sub-techniques together. It ignores platforms and it does not verify that a technique appears in the correct column beyond the STIX phase data.

### Testing method

Compare the printed phase order with the official matrix page for the same release. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. A matrix arranges tactics as columns and techniques as cells. It is a navigation aid for behavior, not a scorecard and not a complete model of an environment. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For stix matrix object, record the following: The authoritative ordered list of tactic columns. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For kill chain phases, record the following: The links that place a technique in a column. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For platform attributes, record the following: The metadata used to filter a view. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For sub-technique relationships, record the following: The parent-child links that expand rows. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For layer files, record the following: The JSON overlays that carry your annotations. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For rule tags, record the following: The technique identifiers that feed a coverage layer. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Layer generation: Build a layer from rule tags and label each cell with the rule count. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Evidence-backed colors: Only color a cell green when a test has passed, not when a rule exists. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Gap comments: Add a comment to each red cell naming the missing data component. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Version stamping: Store the ATT&CK version in the layer metadata. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Review export: Save the layer with the review date and the reviewer's name. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Matrix views shape how people think. A colorful layer can make a technical audience feel that security is measured. It is not. A layer records a mapping decision. The quality of that decision depends on sensor coverage, rule tuning, and response practice, none of which appear as color in the grid.

A dual-column technique is a useful discussion prompt. Valid Accounts (T1078) appears in several tactics. A green cell in one column and a red cell in another is not a contradiction; it may mean that one behavior is detected and another is not. Record the behavior variant to make the distinction clear.

Automation should treat the matrix object as the source of column order. Hardcoded lists break when MITRE adds or renames a tactic. This is a small design choice that prevents a large maintenance problem after each major release.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Scoped views | A dated record showing: Hide out-of-scope platforms but keep a written exclusion list. |
| Layer governance | A dated record showing: Store layers in version control with review requirements. |
| Evidence rules | A dated record showing: Define what qualifies as a green cell. |
| Regular review | A dated record showing: Rebuild layers after a major release. |
| Shared vocabulary | A dated record showing: Use tactic short names consistently in tickets. |
| Training | A dated record showing: Teach readers that the matrix is a taxonomy, not a timeline. |



Review point 1: watch for The matrix is not a timeline. Adversaries do not follow the column order. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Color is not evidence. A cell shows a claim, not a tested control. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Hidden platforms can hide risk. Filtering is useful only with an exclusion list. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Counts are not importance. A crowded column is not automatically the priority. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Layers are user-created. They are not official MITRE products. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Structure changes. A major release can add, split, or rename columns. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: The matrix is not a timeline. Adversaries do not follow the column order. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Color is not evidence. A cell shows a claim, not a tested control. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Hidden platforms can hide risk. Filtering is useful only with an exclusion list. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Counts are not importance. A crowded column is not automatically the priority. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Layers are user-created. They are not official MITRE products. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: Structure changes. A major release can add, split, or rename columns. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[01-Introduction-to-ATT-CK]] [[09-Technique-Identifiers-and-Relationships]] [[32-ATT-CK-Navigator-Usage]] [[33-Technique-Mapping-Workflow]] [[35-Coverage-Report-Generation]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

A matrix is a way to navigate the catalog. Build layers from the STIX matrix object and kill chain phases, keep exclusions visible, and never read color as proof of security.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Navigator Repository](https://github.com/mitre-attack/attack-navigator) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK STIX Data Repository](https://github.com/mitre-attack/attack-stix-data) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.