---
title: "Detection Coverage and Gaps"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Advanced
tags:
  - mitre-attack
  - coverage
  - gaps
  - measurement
  - detection
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Detection Coverage and Gaps

> [!info]+ Key idea
>
> Coverage measures which techniques have detection logic; gaps record where telemetry or rules are missing. Neither proves security. A useful report shows test status and evidence, not just colored cells.

## Introduction

Detection coverage is the extent to which an environment can observe and alert on ATT&CK techniques. A gap is a technique, data component, or platform for which detection is absent or unverified.

Coverage analysis finds blind spots before an adversary does. It also forces precision about what a detection program can claim. A high percentage without test evidence is a misleading number.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

Teams often express coverage as a percentage of techniques with at least one rule. That number is easy to produce and easy to misread. It counts the existence of logic, not its quality, tuning, or operation.

A more useful model separates layers. A technique may be mapped, may have a detection strategy, may have an implemented rule, may have passed a synthetic test, and may have produced useful alerts in production. Each layer is a different claim.

Gaps also have types. A telemetry gap means required evidence is not collected. A logic gap means no rule exists. A tuning gap means a rule exists but produces unusable noise. A response gap means an alert fires but nobody acts. Each type needs a different owner.

In v20.1, analytics reference data components and mutable elements. This makes gap analysis more precise: a team can name the missing field or the untuned value rather than saying that a technique is uncovered.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Coverage | The extent of detection across techniques. |
| Gap | A missing or unverified element of detection. |
| Telemetry gap | Required evidence is not collected. |
| Logic gap | No rule implements the approach. |
| Tuning gap | A rule exists but is too noisy or too quiet. |
| Response gap | Alerts are not acted upon. |
| Test status | Whether a synthetic test passed. |
| Evidence | A dated record that supports a coverage claim. |
| False coverage | A rule that exists but cannot fire. |
| Coverage percentage | A ratio that must be interpreted carefully. |

A telemetry gap is the most fundamental type. No amount of rule writing can detect behavior that leaves no recorded evidence. A gap review should identify the missing data component and the sensor change needed to collect it.
False coverage is common in reports. A rule may be tagged to a technique but depend on a field that the log store drops. It may be disabled. It may never have been tested. A colored cell that hides this is worse than an honest gap.
Response gaps belong in the same review. An alert that no one investigates has no security value. A coverage report should include a column for playbook existence and last response exercise.

## Architecture and Structure

Coverage has several layers. The diagram shows how a technique moves from a tag to a measured result.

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
| Technique inventory | The list of techniques in scope. |
| Telemetry check | Verifies required data components. |
| Strategy link | Associates an analytic with the technique. |
| Rule implementation | The working query. |
| Synthetic test | Shows that the rule fires as expected. |
| Production measurement | Tracks alert quality. |
| Playbook | Defines the response to the alert. |
| Gap register | Records missing elements. |
| Navigator layer | Visualizes the result. |
| Review cycle | Repeats after changes. |

A coverage review should produce two artifacts: a layer that shows the current state and a register that describes each gap. A layer without a register is a picture. A register without a layer is hard to prioritize. Together they support decisions.

## How It Works in Practice

A practical gap review follows these steps.

1. Define scope: List platforms, domains, and priority techniques.
2. Collect rule metadata: Gather tags, owners, and test dates.
3. Check telemetry: Verify each required data component and field.
4. Check logic: Confirm a rule exists for the technique.
5. Check testing: Confirm a synthetic test passed recently.
6. Check response: Confirm a playbook exists and was exercised.
7. Classify gaps: Assign each missing item a gap type.
8. Prioritize: Rank gaps by threat relevance and effort.

### Synthetic incident example

A fictional company reports eighty percent coverage for a set of priority techniques. A review finds that twenty of those techniques have rules that were never tested. Five depend on a field that the log store drops. Three have alerts but no playbook. The revised report shows four numbers: mapped, implemented, tested, and actionable. The percentage drops, but the result is honest and the team now has a prioritized list of sensor changes and playbook work.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Rule metadata. Shows tags, owners, versions, and test dates. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Sensor inventory. Shows which data components are collected per platform. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Field-level samples. Show that required fields survive collection. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Test results. Show whether synthetic events produced the expected alerts. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Alert history. Shows real alert volume and outcomes. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Playbook records. Show whether response steps exist and were exercised. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

Coverage analysis is itself a set of checks.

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

Approach 1 is Tag validation. Compare rule tags with the pinned ATT&CK version. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Field validation. Check that each rule field exists in a sample event. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Test freshness. Flag rules whose last test is older than a defined period. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Alert outcome review. Measure how many alerts were triaged and why. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Gap regression. Re-check closed gaps after sensor or platform changes. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Layered reporting. Show mapped, implemented, tested, and actionable separately. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Gap owner assignment. Assign a person to each gap. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Evidence requirement. Do not mark a cell green without a dated test. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Regular review. Repeat the analysis after major releases and platform changes. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Transparent caveats. State that coverage does not prove security. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Prioritization. Rank gaps by threat relevance, not by ease of closing. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Classify gaps: Take ten uncovered techniques and label the gap type.
2. Validate a tag: Check a rule tag against the official bundle.
3. Check a field: Open a sample event and verify a rule field.
4. Measure test freshness: List rules that have not been tested recently.
5. Write a gap entry: Create a register entry with owner and next step.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Combine a small rule inventory with test results to count coverage at three levels: mapped, implemented, and tested. This illustrates why a single percentage is misleading.

### Prerequisites and dependencies

Python 3.9 or later and a CSV file named `rules.csv` with columns `technique_id`,`implemented`,`test_passed`. Use synthetic data only.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import csv
from collections import defaultdict

states = defaultdict(lambda: {"mapped": 0, "implemented": 0, "tested": 0})
with open("rules.csv", newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        state = states[row["technique_id"]]
        state["mapped"] += 1
        if row["implemented"].strip().lower() == "yes":
            state["implemented"] += 1
        if row["test_passed"].strip().lower() == "yes":
            state["tested"] += 1

total = len(states)
for level in ("mapped", "implemented", "tested"):
    count = sum(1 for s in states.values() if s[level] > 0)
    print(f"{level}: {count}/{total} ({count / total:.0%})" if total else f"{level}: 0/0")
```

### How the code works

The script groups rules by technique and counts how many techniques have at least one mapped rule, one implemented rule, and one passing test. The three numbers answer different questions. A technique with an implemented rule but no passing test is a tuning or test gap.

### Execution

Create a synthetic `rules.csv` with a few techniques and run `python coverage_levels.py` in a lab folder.

### Expected output format

Three lines with counts and percentages. The values depend entirely on the synthetic input.

### Error handling

KeyError means a column is missing. Division by zero is guarded. Invalid values are treated as not implemented or not tested, which is conservative.

### Security considerations

The script reads a local synthetic CSV and writes nothing. Do not place real employee or customer data in the inventory.

### Limitations

The script is a teaching model. It does not validate technique identifiers, distinguish platforms, or measure alert quality. A real report needs those dimensions.

### Testing method

Create a file where every rule has `test_passed=yes` and confirm the three percentages are equal. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. Coverage measures which techniques have detection logic; gaps record where telemetry or rules are missing. Neither proves security. A useful report shows test status and evidence, not just colored cells. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For rule metadata, record the following: Shows tags, owners, versions, and test dates. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For sensor inventory, record the following: Shows which data components are collected per platform. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For field-level samples, record the following: Show that required fields survive collection. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For test results, record the following: Show whether synthetic events produced the expected alerts. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For alert history, record the following: Shows real alert volume and outcomes. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For playbook records, record the following: Show whether response steps exist and were exercised. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Tag validation: Compare rule tags with the pinned ATT&CK version. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Field validation: Check that each rule field exists in a sample event. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Test freshness: Flag rules whose last test is older than a defined period. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Alert outcome review: Measure how many alerts were triaged and why. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Gap regression: Re-check closed gaps after sensor or platform changes. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Coverage should be reported per platform. A technique covered on Windows may be uncovered on Linux. A single global percentage hides this. Use a table with platforms as columns and coverage layers as rows, then link each cell to a gap entry.

Gap prioritization is a risk decision. A technique used by a relevant threat actor may matter more than five techniques that are easy to cover. ATT&CK does not assign risk. The organization must bring its own threat model and asset values.

A coverage claim decays. Sensors change, rules are disabled, and software updates alter log fields. A report has a date and a version for the same reason a test result has a date. Without them, the number cannot be trusted.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Layered reporting | A dated record showing: Show mapped, implemented, tested, and actionable separately. |
| Gap owner assignment | A dated record showing: Assign a person to each gap. |
| Evidence requirement | A dated record showing: Do not mark a cell green without a dated test. |
| Regular review | A dated record showing: Repeat the analysis after major releases and platform changes. |
| Transparent caveats | A dated record showing: State that coverage does not prove security. |
| Prioritization | A dated record showing: Rank gaps by threat relevance, not by ease of closing. |



Review point 1: watch for A percentage is a summary. It hides platform and quality differences. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Green cells can be false. A rule may never have fired. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Gaps require owners. An unassigned gap stays open. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Threat relevance is local. ATT&CK does not prioritize. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Coverage does not prove security. Unknown techniques still exist. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Reports age. Re-run after releases and changes. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: A percentage is a summary. It hides platform and quality differences. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Green cells can be false. A rule may never have fired. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Gaps require owners. An unassigned gap stays open. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Threat relevance is local. ATT&CK does not prioritize. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Coverage does not prove security. Unknown techniques still exist. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: Reports age. Re-run after releases and changes. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[25-ATT-CK-Detection-Engineering]] [[30-Sigma-Detection-Rules]] [[32-ATT-CK-Navigator-Usage]] [[35-Coverage-Report-Generation]] [[36-ATT-CK-Limitations]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Report coverage in layers: mapped, implemented, tested, and actionable. Record each gap with a type and an owner. A colored matrix is a communication tool, not evidence that the environment is secure.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Navigator Repository](https://github.com/mitre-attack/attack-navigator) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Analytics](https://attack.mitre.org/analytics/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — MITRE or project documentation. Accessed 2026-11-27.