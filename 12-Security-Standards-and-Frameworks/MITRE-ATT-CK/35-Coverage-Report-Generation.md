---
title: "Coverage Report Generation"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Advanced
tags:
  - mitre-attack
  - coverage
  - reporting
  - python
  - automation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Coverage Report Generation

> [!info]+ Key idea
>
> A coverage report turns rule metadata and test results into a readable view of mapped, implemented, tested, and actionable techniques. It must state its version, scope, and evidence rules or it will be misread.

## Introduction

A coverage report is a structured summary of which ATT&CK techniques an environment can detect. It may be a table, a Navigator layer, a dashboard, or a document. Its value comes from the evidence behind each entry.

Reports support decisions: where to add sensors, which rules need testing, and which gaps matter most. A report without evidence supports only optimism.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

Early coverage reports were colored matrices produced by hand. They were easy to read but hard to reproduce. A change in a single rule did not update the report. Modern programs generate reports from rule metadata and test results on a schedule.

A good report separates levels. Mapped means a rule carries a technique tag. Implemented means the rule runs in a platform. Tested means a synthetic event produced the expected alert. Actionable means an analyst has a playbook and has exercised it.

Reports should be scoped. A report for Windows endpoints says nothing about cloud control planes. A report that covers a subset of techniques must name that subset. Otherwise a reader assumes the whole catalog was assessed.

ATT&CK v20.1 supplies stable identifiers and detection metadata, but it does not define a coverage metric. Any percentage is an organizational choice. The report must explain how it was calculated.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Coverage report | A structured summary of detection state. |
| Scope | The platforms and techniques included. |
| Evidence rule | The condition for marking a technique covered. |
| Mapped | A rule carries a technique tag. |
| Implemented | A rule runs on a platform. |
| Tested | A synthetic test passed. |
| Actionable | A response playbook exists and was exercised. |
| Gap entry | A record of a missing element. |
| Generated report | Output produced from data by a script. |
| Version stamp | The ATT&CK version used in the report. |

An evidence rule is a policy decision. A team may require a passing synthetic test before a cell is green. Another team may also require a production alert review. Both are valid if the rule is stated in the report.
Scope should be written at the top. Name the catalog version, domain, platforms, and time window. A report that omits these fields cannot be compared with a later report.
Gap entries should be actionable. Instead of saying that a technique is uncovered, state that a required field is missing and name the sensor change. A reader can then assign work.

## Architecture and Structure

Report generation is a pipeline. The diagram shows the stages.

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
| ATT&CK bundle | Provides technique identifiers and names. |
| Rule inventory | Provides tags, platforms, and owners. |
| Test results | Provide pass and fail outcomes. |
| Sensor inventory | Provides telemetry availability. |
| Join logic | Matches rules to techniques. |
| Status rules | Decide the state of each technique. |
| Report writer | Produces a table or layer. |
| Gap register | Records missing elements. |
| Review step | Human validation of the result. |
| Distribution | Sharing with stakeholders. |

The join step is where most errors occur. A rule may be tagged to a technique that is revoked. A test result may refer to an older rule version. A sensor may be listed as available but not actually collected. The pipeline should log every mismatch rather than silently dropping it.

## How It Works in Practice

A report generation workflow follows.

1. Freeze the inputs: Record the bundle version and the inventory date.
2. Validate identifiers: Reject unknown or revoked tags.
3. Join records: Match rules and tests to techniques.
4. Apply status rules: Compute mapped, implemented, and tested states.
5. Create gap entries: Record missing evidence with an owner.
6. Generate outputs: Write a table and a Navigator layer.
7. Human review: Check a sample of cells against raw evidence.
8. Publish: Share with version, scope, and caveats.

### Synthetic incident example

A fictional company generates a monthly report for a set of Windows and Linux techniques. The script reads rule metadata and test results, then writes a CSV with one row per technique and a Navigator layer with matching colors. The report header states version 20.1, the platforms, and the evidence rule: green requires a passing synthetic test. A spot check finds one green cell whose test used an older rule version. The team changes the status to untested and adds a rule that future test results must include a rule hash. The report is published with the corrected number.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Rule metadata file. Holds technique tags, platform, owner, and version. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Test result file. Holds pass or fail outcomes with dates. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Official bundle. Validates identifiers and supplies names. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Sensor inventory. Supports telemetry gap entries. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Generated CSV. The tabular report. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Generated layer. The Navigator view. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

The report pipeline needs quality controls.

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

Approach 1 is Unknown tag alert. Report any tag that is not in the pinned catalog. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Stale test alert. Flag tests older than the policy window. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Rule hash check. Require the test to name the rule version it exercised. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Scope check. Reject a report with missing version or platform fields. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Sample audit. Manually verify a random set of green cells. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Automated generation. Produce reports from data, not by hand. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Version control. Store inputs, code, and outputs together. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Documented metric. Explain how each level is calculated. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Human review. Check a sample against raw evidence. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Caveat statement. State that coverage does not prove security. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Scheduled runs. Generate on a fixed cadence and after major releases. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Build a status table: Create a CSV with four coverage columns.
2. Validate tags: Check rule tags against the official bundle.
3. Add a gap: Write a gap entry with a missing data component.
4. Generate a layer: Produce a Navigator layer from the table.
5. Audit a cell: Verify one green cell against a test record.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Generate a simple CSV coverage report from a synthetic rule list and test results. The example shows why separate coverage levels are more informative than one percentage.

### Prerequisites and dependencies

Python 3.9 or later and two CSV files in the lab folder: `rules.csv` with columns `technique_id`,`platform`,`implemented`, and `tests.csv` with columns `technique_id`,`passed`. Use synthetic data only.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import csv
from pathlib import Path

def read(path):
    with open(path, newline="", encoding="utf-8") as handle:
        return list(csv.DictReader(handle))

rules = read("rules.csv")
tests = read("tests.csv")
implemented = {r["technique_id"] for r in rules if r["implemented"].strip().lower() == "yes"}
passed = {t["technique_id"] for t in tests if t["passed"].strip().lower() == "yes"}
techniques = sorted({r["technique_id"] for r in rules} | passed)

with open("coverage.csv", "w", newline="", encoding="utf-8") as out:
    writer = csv.writer(out)
    writer.writerow(["technique_id", "mapped", "implemented", "tested", "gap"])
    for tid in techniques:
        mapped = any(r["technique_id"] == tid for r in rules)
        impl = tid in implemented
        test = tid in passed
        writer.writerow([tid, mapped, impl, test, not test])

print(f"wrote coverage.csv with {len(techniques)} techniques")
```

### How the code works

The script reads two inventories, derives sets for implemented and passed states, and writes one row per technique. The gap column marks any technique without a passing test. In a real program the missing field would be named in the gap, not left as a Boolean.

### Execution

Create the two synthetic CSV files and run `python make_coverage.py` in a lab folder. Open `coverage.csv` to inspect the result.

### Expected output format

A status line and a CSV file with one row per technique and five columns.

### Error handling

KeyError means a column name is wrong. PermissionError means the output path is not writable. Fix the input or output location.

### Security considerations

The script reads and writes local synthetic data. Do not include real user or customer identifiers in report inputs.

### Limitations

The script does not validate identifiers against the official catalog, does not include platforms in the status decision, and does not generate a Navigator layer. Those are separate stages in a complete pipeline.

### Testing method

Create a rule that is implemented with no passing test and confirm the gap column is true. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. A coverage report turns rule metadata and test results into a readable view of mapped, implemented, tested, and actionable techniques. It must state its version, scope, and evidence rules or it will be misread. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For rule metadata file, record the following: Holds technique tags, platform, owner, and version. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For test result file, record the following: Holds pass or fail outcomes with dates. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For official bundle, record the following: Validates identifiers and supplies names. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For sensor inventory, record the following: Supports telemetry gap entries. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For generated csv, record the following: The tabular report. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For generated layer, record the following: The Navigator view. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Unknown tag alert: Report any tag that is not in the pinned catalog. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Stale test alert: Flag tests older than the policy window. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Rule hash check: Require the test to name the rule version it exercised. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Scope check: Reject a report with missing version or platform fields. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Sample audit: Manually verify a random set of green cells. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

A report should be reproducible from its inputs. Store the bundle version, inventory snapshots, and script version with each output. A reader who questions a number can rerun the pipeline and compare results. This is the same discipline used for software builds.

Different audiences need different views. Engineers need gap detail and field names. Managers need a small set of trend lines. A single report that tries to serve both will be too detailed for one and too vague for the other. Generate two views from the same data.

Coverage trends can mislead. An increasing percentage may reflect easier techniques being added rather than risk reduction. Show the absolute number of critical gaps and their owners alongside the percentage.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Automated generation | A dated record showing: Produce reports from data, not by hand. |
| Version control | A dated record showing: Store inputs, code, and outputs together. |
| Documented metric | A dated record showing: Explain how each level is calculated. |
| Human review | A dated record showing: Check a sample against raw evidence. |
| Caveat statement | A dated record showing: State that coverage does not prove security. |
| Scheduled runs | A dated record showing: Generate on a fixed cadence and after major releases. |



Review point 1: watch for A metric is a choice. The calculation must be documented. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Inputs can be stale. Record dates with every run. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Tags can be invalid. Validate against the pinned version. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Green cells can be wrong. Audit a sample against evidence. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Coverage does not prove security. Unknown techniques remain. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for One report cannot cover every audience. Generate tailored views. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: A metric is a choice. The calculation must be documented. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Inputs can be stale. Record dates with every run. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Tags can be invalid. Validate against the pinned version. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Green cells can be wrong. Audit a sample against evidence. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Coverage does not prove security. Unknown techniques remain. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: One report cannot cover every audience. Generate tailored views. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[25-ATT-CK-Detection-Engineering]] [[31-Detection-Coverage-and-Gaps]] [[32-ATT-CK-Navigator-Usage]] [[34-STIX-Parsing-with-Python]] [[36-ATT-CK-Limitations]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Generate coverage reports from rule metadata and test results. Separate mapped, implemented, tested, and actionable states. State scope, version, and evidence rules, and never present a percentage as proof of security.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Navigator Repository](https://github.com/mitre-attack/attack-navigator) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Analytics](https://attack.mitre.org/analytics/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK STIX Data Repository](https://github.com/mitre-attack/attack-stix-data) — MITRE or project documentation. Accessed 2026-11-27.