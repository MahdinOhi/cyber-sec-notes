---
title: "ATT&CK Navigator Usage"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - navigator
  - layers
  - visualization
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# ATT&CK Navigator Usage

> [!info]+ Key idea
>
> ATT&CK Navigator is an official web tool for viewing and annotating matrices. A layer is a JSON document that colors or comments on techniques. It is a view of your analysis, not a security result.

## Introduction

ATT&CK Navigator is a MITRE web application that displays ATT&CK matrices and lets users create layers. A layer can color techniques, add comments, show metadata, and filter the view by platform or tactic.

Navigator makes coverage reviews readable. A team can show which techniques have detections, which have gaps, and which are relevant to a threat actor. The same layer can be shared with managers and engineers.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

Navigator reads ATT&CK data from official STIX files. It supports several matrix versions and domains. A user can select a version so that the layer matches the catalog release used in a report.

A layer file is JSON. It contains a name, a version reference, a set of technique entries with colors and comments, and optional gradient or metadata. Because it is a file, it can be stored in version control and reviewed like code.

Layers can be generated from data. A script can read rule tags and test results and emit a layer that colors techniques accordingly. This is more reliable than manual coloring and makes a review reproducible.

The tool is an official MITRE project with public source code. Organizations can use the hosted version or run their own instance. A self-hosted instance is useful when an organization needs to combine Navigator with internal data.

A layer does not change ATT&CK. It is an annotation. A green cell means what the author decided it means. Define the color scheme in the layer description so that a reader can interpret it.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Navigator | MITRE's matrix visualization tool. |
| Layer | A JSON overlay that annotates techniques. |
| Technique entry | An object in a layer that sets color or comments. |
| Gradient | A color scale that maps numeric values. |
| Metadata | Extra values attached to techniques. |
| Filter | A view restriction such as platform. |
| Version reference | The ATT&CK version used by a layer. |
| Layer file | The JSON document that stores a layer. |
| Hosted instance | The publicly available Navigator website. |
| Self-hosted instance | A local deployment of the Navigator code. |

A gradient layer is useful for numeric values such as alert counts. A color layer is better for categories such as covered, partial, and gap. Choose the representation that matches the question; a gradient can imply precision that the data does not have.
Comments matter more than colors. A cell colored red tells a reader that something is missing. A comment that names the missing data component tells the reader what to do. Always include the reason in a layer entry.
Because a layer is JSON, it can be generated automatically. A coverage script should emit the same layer format that Navigator expects, so that a reviewer can open it without conversion.

## Architecture and Structure

Navigator sits on top of the STIX data. The diagram shows how a layer is produced and consumed.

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
| STIX bundle | The source catalog data. |
| Navigator application | Reads and displays matrices. |
| Rule inventory | Local detection metadata. |
| Test results | Local evidence of working rules. |
| Layer generator | Script that builds layer JSON. |
| Layer file | The stored annotation. |
| Color scheme | The meaning assigned to colors. |
| Comment | The explanation for each cell. |
| Review meeting | The human interpretation step. |
| Version control | Storage and history for layer files. |

A reproducible workflow generates a layer from a rule inventory and test results on a schedule. The layer is committed to version control with the catalog version in its name. A reviewer opens it in Navigator and discusses the gaps. The human discussion is where analysis happens; the layer is the input.

## How It Works in Practice

Use this process to build a useful layer.

1. Choose a version: Select ATT&CK v20.1 for this module.
2. Define color meanings: Write down what each color represents.
3. Collect rule data: Gather tags, platforms, and test results.
4. Generate the layer: Write JSON with one entry per technique.
5. Add comments: State the evidence or the gap reason.
6. Open in Navigator: Verify that entries appear in the expected cells.
7. Review with owners: Discuss gaps and assign actions.
8. Store the layer: Commit the file with a date and version.

### Synthetic incident example

A fictional team generates a Navigator layer for a set of Windows techniques. Green means a rule passed a synthetic test, yellow means a rule exists but has not been tested, and red means no rule or missing telemetry. A red cell for credential dumping carries a comment naming the missing handle telemetry. In the review meeting, the platform team opens a ticket to enable the field. The layer is stored with the file name `coverage-20.1-2026-11-27.json` so that a later review can compare it with the next version.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Layer JSON. The authoritative record of colors and comments. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Rule inventory. Provides the technique identifiers and test status. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Sensor inventory. Provides the reason for telemetry gaps. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Catalog version. Ensures that identifiers map to the right cells. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Review notes. Record decisions made from the layer. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Change history. Shows how coverage changed over time. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

Navigator supports analysis; it does not perform detection.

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

Approach 1 is Layer validation. Check that every technique identifier in a layer exists in the pinned catalog. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Color audit. Verify that each colored cell has a comment with evidence. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Version check. Confirm that the layer names the same version as the report. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Gap tracking. Link each red cell to a ticket. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Change comparison. Diff two layers to see what improved or regressed. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Documented scheme. Define colors in the layer description. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Generated layers. Produce layers from data rather than manually. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Version control. Store layers with dates and catalog versions. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Review discipline. Discuss gaps with owners, not only with tools. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Export discipline. Keep a read-only copy of each reviewed layer. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Training. Teach readers that layer colors are claims. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Open a layer: Load a sample layer in Navigator and find a commented cell.
2. Generate a layer: Write a small JSON layer from a rule list.
3. Validate identifiers: Check every layer technique against the official bundle.
4. Diff two layers: Compare two synthetic layers and list changes.
5. Write color rules: Define a color scheme for mapped, tested, and gap.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Show a minimal Navigator layer file that colors two techniques and records comments. The example is synthetic and uses verified identifiers.

### Prerequisites and dependencies

A text editor and a JSON validator. The identifiers T1059 and T1003 are verified in the official v20.1 Enterprise catalog. The file can be opened in ATT&CK Navigator.

### Complete code

The following block is complete. Copy it into a file before you run it.

```json
{
  "name": "Lab coverage layer 2026-11-27",
  "versions": {
    "attack": "20",
    "navigator": "5.1.0",
    "layer": "4.5"
  },
  "domain": "enterprise-attack",
  "description": "Green means synthetic test passed; red means telemetry gap. Verified identifiers only.",
  "gradient": {
    "colors": ["#ff6666", "#ffe766", "#8ec843"],
    "minValue": 0,
    "maxValue": 1
  },
  "defaultColor": "#ff6666",
  "techniques": [
    {
      "techniqueID": "T1059",
      "color": "#8ec843",
      "comment": "Rule LAB-DET-0007 passed a synthetic test on 2026-11-27"
    },
    {
      "techniqueID": "T1003",
      "color": "#ff6666",
      "comment": "Gap: sensitive process handle telemetry not collected"
    }
  ]
}
```

### How the code works

The layer names the ATT&CK major version and the domain. `defaultColor` covers techniques without an entry. Each technique entry sets a color and a comment. The comment is the important field because it carries the evidence or the gap reason. Navigator version values in the file are illustrative; check the current Navigator documentation before using a generated layer in production.

### Execution

Save the content as `lab_layer.json`, validate it with `python -m json.tool lab_layer.json`, then import it into Navigator in a lab browser session.

### Expected output format

A formatted JSON file from the validator. In Navigator, two techniques appear with the specified colors and comments.

### Error handling

A trailing comma breaks JSON parsing. An unknown technique identifier appears as an unmatched entry. A wrong domain value may hide the matrix.

### Security considerations

The layer contains synthetic comments only. Do not put customer names, account names, or internal secrets into a layer that will be shared.

### Limitations

The layer is a teaching example. It does not encode platform filtering, metadata values, or a full gradient scale. The Navigator version fields must be checked against the deployed tool.

### Testing method

Change one comment and confirm Navigator displays the new text after import. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. ATT&CK Navigator is an official web tool for viewing and annotating matrices. A layer is a JSON document that colors or comments on techniques. It is a view of your analysis, not a security result. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For layer json, record the following: The authoritative record of colors and comments. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For rule inventory, record the following: Provides the technique identifiers and test status. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For sensor inventory, record the following: Provides the reason for telemetry gaps. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For catalog version, record the following: Ensures that identifiers map to the right cells. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For review notes, record the following: Record decisions made from the layer. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For change history, record the following: Shows how coverage changed over time. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Layer validation: Check that every technique identifier in a layer exists in the pinned catalog. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Color audit: Verify that each colored cell has a comment with evidence. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Version check: Confirm that the layer names the same version as the report. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Gap tracking: Link each red cell to a ticket. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Change comparison: Diff two layers to see what improved or regressed. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Generated layers scale better than manual ones. A script can create a layer for every platform and every week, making change visible over time. A sudden regression, such as many cells turning red after an agent update, is more useful than a static annual report.

Navigator supports multiple layers and layer inheritance in workflows. A team can maintain a base layer for organizational coverage and overlay a layer for a specific incident. The combined view shows both the standing program and the immediate concern.

Color schemes carry implicit claims. Green suggests safety, which can mislead a manager. Define colors in plain language such as tested, untested, and missing telemetry. Even then, explain that a tested rule is not a guarantee.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Documented scheme | A dated record showing: Define colors in the layer description. |
| Generated layers | A dated record showing: Produce layers from data rather than manually. |
| Version control | A dated record showing: Store layers with dates and catalog versions. |
| Review discipline | A dated record showing: Discuss gaps with owners, not only with tools. |
| Export discipline | A dated record showing: Keep a read-only copy of each reviewed layer. |
| Training | A dated record showing: Teach readers that layer colors are claims. |



Review point 1: watch for A layer is an annotation. It does not change the catalog. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Colors are claims. They depend on the author's evidence. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Version mismatch hides cells. Match the layer to the catalog version. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Comments can become stale. Review them on a schedule. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Navigator is a view. It performs no detection. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Self-hosting adds maintenance. A hosted tool may be simpler. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: A layer is an annotation. It does not change the catalog. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Colors are claims. They depend on the author's evidence. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Version mismatch hides cells. Match the layer to the catalog version. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Comments can become stale. Review them on a schedule. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Navigator is a view. It performs no detection. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: Self-hosting adds maintenance. A hosted tool may be simpler. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[08-ATT-CK-Matrices-and-Structure]] [[10-STIX-and-TAXII]] [[31-Detection-Coverage-and-Gaps]] [[35-Coverage-Report-Generation]] [[Navigator-Layer-Lab]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Navigator turns coverage data into a readable matrix. Generate layers from rule metadata, write comments that carry evidence, match the catalog version, and store layers in version control. A layer shows claims, not security.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Navigator Repository](https://github.com/mitre-attack/attack-navigator) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK STIX Data Repository](https://github.com/mitre-attack/attack-stix-data) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.