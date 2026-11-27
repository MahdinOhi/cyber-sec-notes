---
title: "Sigma Detection Rules"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - sigma
  - detection-rules
  - automation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Sigma Detection Rules

> [!info]+ Key idea
>
> Sigma is an open rule format that describes detection logic in a vendor-neutral way. It does not detect anything by itself; it must be translated into a query for a specific SIEM or log platform.

## Introduction

Sigma is a community-driven, open standard for writing detection rules. A Sigma rule uses YAML and describes the log source, the detection condition, the fields to match, and metadata such as author, references, and technique tags.

ATT&CK describes behavior. Sigma provides a portable way to express detection logic for that behavior. A rule written in Sigma can be converted to several query languages, which reduces duplicated work.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

Security teams used to write detections separately for each platform. The same behavior needed a Splunk query, a Sentinel query, and an Elasticsearch query. Sigma was created to express the logic once and translate it.

A Sigma rule contains a title, an identifier, a status, a description, a log source, a detection section, and fields. The detection section uses selections and a condition that combines them. The rule may carry tags such as `attack.execution` and a technique reference.

SigmaHQ maintains a public rule repository. Teams can adopt rules from that repository, but they must still test them against local logs. Field names and event shapes differ between environments, so a rule that works upstream may not fire locally.

ATT&CK v20.1 does not publish Sigma rules as its detection format. It publishes detection strategies and analytics. Sigma is a separate community standard that can implement the behavior those analytics describe. Keep that distinction clear in documentation.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Sigma | An open vendor-neutral rule format. |
| Selection | A named set of field-value conditions. |
| Condition | The logic that combines selections. |
| Log source | The category and product the rule expects. |
| Modifier | An operator such as `contains` or `endswith`. |
| Tag | Metadata such as an ATT&CK technique reference. |
| Backend | A translator that converts Sigma to a native query. |
| False positive | An alert from benign activity. |
| Field mapping | The link between rule fields and local log fields. |
| Rule status | A maturity label such as experimental or stable. |

Selections make rules readable. A rule may define one selection for a suspicious process and another for a network event. The condition then states that both must occur within a time frame. This structure is easier to review than a single long query.
Modifiers change how a value is matched. A plain value is an exact match. A modifier can request a substring match or a case-insensitive comparison. Overly broad modifiers are a common cause of noisy rules.
A tag such as `attack.execution` links the rule to ATT&CK. The tag is metadata, not proof that the rule detects the technique. Validate the mapping during a review and confirm that the rule was tested.

## Architecture and Structure

Sigma sits between ATT&CK behavior and a native query. The diagram shows the translation chain.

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
| ATT&CK technique | The behavior to detect. |
| Detection strategy | The high-level approach. |
| Analytic | Platform-specific logic and mutable elements. |
| Sigma rule | Vendor-neutral expression of the logic. |
| Backend | Translator to a native query language. |
| SIEM or log platform | The system that runs the query. |
| Local field map | Maps rule fields to real fields. |
| Test harness | Checks expected matches. |
| Alert | The output for an analyst. |
| Rule repository | Version-controlled storage for rules. |

A rule is only as good as its field mapping. Before adoption, run the rule against a sample of local logs and compare the matches with the expected behavior. If fields differ, update the mapping or the rule. Do not disable the rule silently.

## How It Works in Practice

A safe adoption workflow follows.

1. Choose a technique: Select a verified ATT&CK identifier.
2. Read the strategy: State the behavior to detect.
3. Find or write a rule: Use an existing Sigma rule or write one.
4. Check the tags: Confirm that the ATT&CK tag matches the behavior.
5. Map fields: Replace generic field names with local ones.
6. Translate: Convert the rule with a backend.
7. Test: Run benign and synthetic malicious events.
8. Deploy and monitor: Enable the rule and review alert quality.

### Synthetic incident example

A fictional team adopts a Sigma rule tagged to scripting interpreter behavior. The rule expects a field named `CommandLine`, but the local agent stores it as `process.command_line`. The team updates the field map and runs the rule against a week of benign logs. It produces twelve alerts, all from an approved patching job. The team adds an allowlist for that job and re-tests. The synthetic malicious case still fires. The rule is deployed with a note that names the ATT&CK version and the test date.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Rule source. The public repository or internal author of a rule. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Field map. The translation from rule fields to local fields. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Sample logs. Benign events used to measure noise. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Synthetic events. Malicious-shaped events with expected outcomes. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Backend output. The native query produced by translation. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Alert records. The real alerts generated after deployment. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

Sigma rules follow a few common detection patterns.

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

Approach 1 is Single-event match. Match one event with specific fields, such as a process name and a command pattern. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Correlation rule. Combine several selections and require them in one condition. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Count-based rule. Aggregate events over time and alert above a threshold. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Baseline rule. Compare a field value with a learned list of normal values. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Versioned rule test. Re-run all rules after a backend or log schema change. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Version control. Store rules and field maps together. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Peer review. Check logic and ATT&CK tags before deployment. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Staged rollout. Run a rule in alert-off mode before enabling alerts. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Documented tuning. Record each allowlist and its reason. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Regular updates. Sync with the upstream repository on a schedule. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Owner assignment. Keep a responsible team for each rule. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Read a rule: Identify the title, log source, selections, and condition.
2. Check a tag: Verify that a rule's ATT&CK tag matches its behavior.
3. Map a field: Replace one rule field with a local field name.
4. Translate a rule: Convert a small rule with a backend in a lab.
5. Test a rule: Run a benign and synthetic event through the rule.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Show a small synthetic Sigma-style rule for suspicious script execution. The rule is a teaching example and must be mapped to local fields before use.

### Prerequisites and dependencies

A text editor and a YAML parser. The rule uses synthetic values. The technique identifier T1059 is verified in the official v20.1 Enterprise catalog.

### Complete code

The following block is complete. Copy it into a file before you run it.

```yaml
title: "Lab: Script Interpreter from Mail Client"
id: "6f1a2b3c-4d5e-4f60-8a7b-9c0d1e2f3a4b"
status: experimental
description: "Detects a scripting interpreter started by a mail client in lab telemetry"
logsource:
  product: windows
  service: sysmon
detection:
  interpreter:
    EventID: 1
    Image|endswith:
      - '\\powershell.exe'
      - '\\cmd.exe'
  parent:
    ParentImage|endswith: '\\outlook.exe'
  condition: interpreter and parent
fields:
  - CommandLine
  - ProcessGuid
tags:
  - attack.execution
  - attack.t1059
falsepositives:
  - "Approved internal tools that start scripts from a mail client"
```

### How the code works

The rule defines two selections. `interpreter` matches process creation events for two scripting programs. `parent` matches a mail client parent. The condition requires both. The fields list names the values an analyst should see in the alert. Tags link the rule to the execution tactic and technique. The false positives section records a known limitation.

### Execution

Save as `lab_script_rule.yml` in a lab folder. Validate the YAML with a parser. Translation to a native query requires a Sigma backend installed in a lab environment.

### Expected output format

YAML validation produces a parsed dictionary. Backend output is a native query whose syntax depends on the chosen platform. Do not claim execution until you have run both steps.

### Error handling

A YAML indentation error breaks parsing. A mismatched backslash in `Image|endswith` can prevent matches. A backend may reject unsupported modifiers; check the backend documentation.

### Security considerations

The rule uses synthetic values and no secrets. Do not test it against production users without approval and a staged rollout.

### Limitations

The rule is simplified for teaching. It does not include time-based correlation, a full field map, or the complete metadata that a production Sigma rule requires.

### Testing method

Create a synthetic event with both selections and confirm the condition matches. Create an event with only the interpreter and confirm it does not match. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. Sigma is an open rule format that describes detection logic in a vendor-neutral way. It does not detect anything by itself; it must be translated into a query for a specific SIEM or log platform. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For rule source, record the following: The public repository or internal author of a rule. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For field map, record the following: The translation from rule fields to local fields. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For sample logs, record the following: Benign events used to measure noise. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For synthetic events, record the following: Malicious-shaped events with expected outcomes. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For backend output, record the following: The native query produced by translation. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For alert records, record the following: The real alerts generated after deployment. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Single-event match: Match one event with specific fields, such as a process name and a command pattern. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Correlation rule: Combine several selections and require them in one condition. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Count-based rule: Aggregate events over time and alert above a threshold. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Baseline rule: Compare a field value with a learned list of normal values. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Versioned rule test: Re-run all rules after a backend or log schema change. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Sigma reduces translation work but not tuning work. A rule from a public repository reflects the author's environment. Local field names, agent configurations, and approved software differ. The adoption process is where most of the effort lies.

Tags are metadata that can drift. A rule may be tagged to a technique that was renamed or revoked in a later ATT&CK release. Validate tags with a script against the pinned version, as described in the note on technique identifiers.

Correlation rules are powerful but harder to test. A single-event rule can be checked with one event. A correlation rule needs an ordered set with timestamps. A small test harness that replays sequences is worth building if a team relies on chains.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Version control | A dated record showing: Store rules and field maps together. |
| Peer review | A dated record showing: Check logic and ATT&CK tags before deployment. |
| Staged rollout | A dated record showing: Run a rule in alert-off mode before enabling alerts. |
| Documented tuning | A dated record showing: Record each allowlist and its reason. |
| Regular updates | A dated record showing: Sync with the upstream repository on a schedule. |
| Owner assignment | A dated record showing: Keep a responsible team for each rule. |



Review point 1: watch for Sigma does not execute queries. A backend and a log platform are required. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Field names differ. A field map is always needed. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Public rules need testing. They reflect another environment. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Tags can drift. Validate against the pinned ATT&CK version. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Modifiers can create noise. Broad matches raise false positives. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for A rule is not coverage. Test results determine whether it works. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: Sigma does not execute queries. A backend and a log platform are required. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Field names differ. A field map is always needed. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Public rules need testing. They reflect another environment. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Tags can drift. Validate against the pinned ATT&CK version. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Modifiers can create noise. Broad matches raise false positives. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: A rule is not coverage. Test results determine whether it works. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[06-Detection-Strategies-and-Mitigations]] [[25-ATT-CK-Detection-Engineering]] [[31-Detection-Coverage-and-Gaps]] [[33-Technique-Mapping-Workflow]] [[35-Coverage-Report-Generation]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Sigma expresses detection logic in a portable format, while ATT&CK describes the behavior. Adopt rules deliberately: validate tags, map fields, translate with a backend, test with synthetic events, and tune with local knowledge.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [SigmaHQ Sigma Repository](https://github.com/SigmaHQ/sigma) — MITRE or project documentation. Accessed 2026-11-27.
- [SigmaHQ Documentation](https://sigmahq.io/docs/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — MITRE or project documentation. Accessed 2026-11-27.