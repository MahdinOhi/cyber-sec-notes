---
title: "Technique Mapping Workflow"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - mapping
  - analysis
  - workflow
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Technique Mapping Workflow

> [!info]+ Key idea
>
> Technique mapping converts observations into ATT&CK identifiers. A disciplined workflow records evidence, considers alternatives, and states confidence so that a map can be reviewed and revised.

## Introduction

Technique mapping is the analytical process of deciding which ATT&CK technique best describes an observed behavior. It is an interpretation, not a fact published by MITRE.

Good mapping supports detection, reporting, and threat intelligence. Poor mapping produces misleading coverage numbers and alerts that do not describe what happened.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

Mapping is often done quickly during an incident or while reading a report. Speed is useful, but undocumented guesses become hard to correct. A short structured workflow improves quality without slowing analysis much.

The core difficulty is ambiguity. One command can serve several techniques. The same technique can serve several tactics. A report may omit the evidence needed to choose. A mapping must therefore include the reason for the choice and the alternative that was rejected.

ATT&CK v20.1 provides more than technique names. Detection strategies, analytics, groups, and software can all inform a mapping. An analyst can use an analytic's behavior description to decide whether an observation matches a technique.

A mapping should be versioned. If a technique is renamed or revoked in a later release, the original mapping remains readable when the version is recorded. Migration work then has a clear starting point.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Observation | A fact recorded by a log or report. |
| Interpretation | The analyst's explanation of the observation. |
| Primary technique | The best single match. |
| Alternative technique | A plausible match that was rejected. |
| Confidence | A statement of certainty with a reason. |
| Evidence link | The log line or quote that supports the map. |
| Version stamp | The ATT&CK version used for the mapping. |
| Review | A second analyst checking the decision. |
| Revision | A change after new evidence appears. |
| Mapping register | The stored set of mapping decisions. |

Separate observation from interpretation. The observation is that a process read a file. The interpretation is that the action supports credential access. Mixing the two makes a review difficult because the reviewer cannot tell what the log actually showed.
A rejected alternative is useful information. If a behavior could be either discovery or collection, writing down why one was chosen helps a future reader who has additional evidence. It also shows that the analyst considered ambiguity.
Confidence should be short and justified. High confidence means the evidence directly supports the behavior. Low confidence means the map is a hypothesis. Both are acceptable if the reason is stated.

## Architecture and Structure

Mapping is a workflow with feedback. The diagram shows the stages.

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
| Source material | A log, report, or incident note. |
| Observation record | The fact with a source reference. |
| Candidate search | Possible techniques from the matrix. |
| Evidence comparison | Which technique matches the behavior. |
| Decision | Primary technique and alternatives. |
| Confidence statement | Certainty with a reason. |
| Review | Peer check of the decision. |
| Register entry | The stored result. |
| Revision trigger | New evidence or a version change. |
| Coverage feed | Mappings that feed a coverage report. |

A mapping register is more valuable than scattered notes. It records the source, the observation, the technique, the confidence, the reviewer, and the version. A coverage report can then count only reviewed entries, and an incident reviewer can trace a conclusion back to evidence.

## How It Works in Practice

Use this workflow for each observation.

1. Record the observation: Write what the log or report says with a source reference.
2. Name the goal: Choose the tactic that the behavior supports.
3. Search candidates: Find two or three techniques that might match.
4. Compare behavior: Check which technique description fits the evidence.
5. Choose the primary: Select the best match and reject the others with reasons.
6. Assign confidence: State high, medium, or low with a justification.
7. Peer review: Ask another analyst to challenge the choice.
8. Version and store: Record the catalog version and save the entry.

### Synthetic incident example

A fictional analyst maps a log line showing a command that lists local administrators. The observation is recorded with the event identifier. Candidate techniques are account discovery and permission groups discovery. The analyst chooses permission groups discovery because the command enumerates group membership, not account names. The alternative is rejected with that reason. Confidence is high because the command output is present. A peer agrees. The entry is stored with version 20.1 and a link to the log record.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Original log line. The primary evidence for an observation. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Source report. Provides context and a citation for external mapping. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Technique description. The official behavior description used for comparison. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Analytic description. Platform logic that can clarify the behavior. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Peer review comment. Records the challenge and the response. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Mapping register. Stores the decision and its version. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

Mapping quality affects detection quality.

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

Approach 1 is Unmapped alert review. Flag alerts that have a technique tag but no supporting observation. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Confidence check. Require a reason with every confidence value. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Version validation. Check that all register entries use the pinned version. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Ambiguity report. List entries with two plausible techniques for review. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Revision tracking. Record when an entry changes and why. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Structured template. Use the same fields for every mapping entry. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Peer review. Require a second analyst for high-impact entries. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Version pinning. Record the catalog version in the register. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Evidence links. Store a pointer to the original log or report. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Revision policy. Define when a mapping must be revisited. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Training. Practice with ambiguous examples. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Map one line: Take a log line and produce a complete register entry.
2. Find an alternative: Identify a second technique that could fit and reject it.
3. Set confidence: Justify a low-confidence mapping with missing evidence.
4. Peer review: Review a colleague's entry and ask one challenge question.
5. Revise a mapping: Add new evidence and record the change.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Store a mapping entry with observation, candidates, decision, confidence, and version. This structure makes an analytical judgement reviewable.

### Prerequisites and dependencies

A text editor and a JSON validator. Use synthetic log identifiers. The technique identifier T1069 is verified in the official v20.1 Enterprise catalog.

### Complete code

The following block is complete. Copy it into a file before you run it.

```json
{
  "entry_id": "MAP-SYNTH-0009",
  "catalog_version": "20.1",
  "observation": "command listed membership of a local administrators group",
  "evidence": "synthetic event EVT-4412 on host LAB-WIN-01",
  "tactic": "discovery",
  "candidates": ["T1069", "T1087"],
  "primary_technique": "T1069",
  "rejection_reason": "T1087 describes account discovery; the observed command enumerated a group, not a user list",
  "confidence": "high",
  "confidence_reason": "command output was preserved in the log record",
  "reviewer": "peer-review-lab",
  "review_date": "2026-11-27"
}
```

### How the code works

Every field serves a review purpose. The evidence field points to the raw record. The candidates field shows that alternatives were considered. The rejection reason prevents a later reader from repeating the same debate. The version field makes the entry comparable after a catalog update.

### Execution

Save as `mapping_entry.json` and validate with `python -m json.tool mapping_entry.json` in a lab folder.

### Expected output format

A formatted copy of the JSON when valid. A parse error with a line number when invalid.

### Error handling

A trailing comma breaks parsing. A missing field is valid JSON but fails a stricter schema check. Add schema validation in a real register.

### Security considerations

The entry uses synthetic host names and event identifiers. Do not place real user names or customer data in a shared mapping register.

### Limitations

This schema is a teaching example, not an official ATT&CK format. It does not include incident identifiers or legal hold information.

### Testing method

Add a second candidate and confirm the validator still accepts the file. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. Technique mapping converts observations into ATT&CK identifiers. A disciplined workflow records evidence, considers alternatives, and states confidence so that a map can be reviewed and revised. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For original log line, record the following: The primary evidence for an observation. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For source report, record the following: Provides context and a citation for external mapping. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For technique description, record the following: The official behavior description used for comparison. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For analytic description, record the following: Platform logic that can clarify the behavior. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For peer review comment, record the following: Records the challenge and the response. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For mapping register, record the following: Stores the decision and its version. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Unmapped alert review: Flag alerts that have a technique tag but no supporting observation. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Confidence check: Require a reason with every confidence value. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Version validation: Check that all register entries use the pinned version. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Ambiguity report: List entries with two plausible techniques for review. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Revision tracking: Record when an entry changes and why. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Mapping at scale requires consistency. Two analysts may map the same behavior differently. A calibration exercise where both map the same five observations and compare results is a practical way to improve agreement. The goal is not uniformity at any cost; it is shared reasoning.

Reports often omit evidence. A mapping derived from a summary may have low confidence by default. Record that limitation rather than presenting the actor's technique list as verified fact. A low-confidence entry is useful when it drives a hypothesis test.

Mappings feed analytics, coverage reports, and incident metrics. A small error at the observation stage propagates through all of them. This is why the evidence link is the most important field in the register.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Structured template | A dated record showing: Use the same fields for every mapping entry. |
| Peer review | A dated record showing: Require a second analyst for high-impact entries. |
| Version pinning | A dated record showing: Record the catalog version in the register. |
| Evidence links | A dated record showing: Store a pointer to the original log or report. |
| Revision policy | A dated record showing: Define when a mapping must be revisited. |
| Training | A dated record showing: Practice with ambiguous examples. |



Review point 1: watch for Mapping is interpretation. ATT&CK does not decide your incident. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Reports may lack evidence. Confidence must reflect that. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for One action can fit several techniques. Record alternatives. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Peer review is not certainty. It reduces error, not uncertainty. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Versions change. Entries need migration after releases. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for A register can become stale. Set a revision policy. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: Mapping is interpretation. ATT&CK does not decide your incident. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Reports may lack evidence. Confidence must reflect that. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: One action can fit several techniques. Record alternatives. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Peer review is not certainty. It reduces error, not uncertainty. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Versions change. Entries need migration after releases. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: A register can become stale. Set a revision policy. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[03-Tactics-Techniques-and-Procedures]] [[09-Technique-Identifiers-and-Relationships]] [[31-Detection-Coverage-and-Gaps]] [[35-Coverage-Report-Generation]] [[Incident-ATT-CK-Mapping-Lab]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Map observations with a structured workflow. Record evidence, candidates, the rejected alternative, and confidence. Store the catalog version and require peer review so that a map can be revised when new evidence appears.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Learn](https://attack.mitre.org/resources/learn/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — MITRE or project documentation. Accessed 2026-11-27.