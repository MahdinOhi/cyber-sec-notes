---
title: "ATT&CK Detection Engineering"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - detection-engineering
  - analytics
  - testing
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# ATT&CK Detection Engineering

> [!info]+ Key idea
>
> Detection engineering turns adversary behavior into tested analytics. ATT&CK supplies the behavior model and the data requirements; the engineer supplies local logic, tuning, and evidence that the rule works.

## Introduction

Detection engineering is the discipline of designing, implementing, testing, and maintaining analytics that identify suspicious behavior. When the discipline is anchored in ATT&CK, the starting point is a technique or tactic rather than a single indicator.

Indicator-based detection decays quickly. Behavior-based detection lasts longer because adversaries must still perform actions to reach a goal. ATT&CK gives the engineer a stable map of those actions and a current model of the evidence they require.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

Older security operations centered on indicators such as file hashes and IP addresses. Those indicators are useful but short-lived. A defender who only matches known indicators will miss a new tool that performs the same behavior.

ATT&CK shifted attention to behavior. A technique such as credential dumping (T1003) describes what the adversary needs to do, regardless of which tool is used. The detection strategy and analytics then describe the evidence and logic needed to observe that behavior.

In v20.1, detection guidance is organized into detection strategies and analytics. A strategy is a high-level approach. An analytic is platform-specific logic that lists log source references, channels, and mutable elements. A detection engineer adopts an analytic, tunes its mutable elements, and implements it in a rule language such as Sigma or a native query.

A mature program treats detection as software. Rules live in version control, changes require review, tests run automatically, and each rule has an owner. ATT&CK does not impose this process; it supplies the map that makes the process meaningful.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Detection engineering | The practice of building and maintaining detection logic. |
| Detection strategy | A high-level approach linked to a technique. |
| Analytic | Platform-specific logic that implements part of a strategy. |
| Mutable element | A local value that must be tuned, such as an allowlist. |
| Behavior chain | A sequence of events that is suspicious together. |
| True positive | A correct alert for real suspicious behavior. |
| False positive | An alert caused by benign behavior. |
| False negative | Suspicious behavior that produces no alert. |
| Unit test | A small synthetic check of a rule on one event set. |
| Detection-as-code | Managing detection rules with software engineering practices. |

A mutable element is not a weakness in the catalog. It is an acknowledgement that no central team knows every organization's approved software. The local engineer fills in the values. A rule that ships without tuning is unfinished.
Behavior chains reduce false positives. A single command may be normal administration. The same command followed by a sensitive file read and an unusual outbound connection is unlikely to be normal. Chain rules are harder to write but more durable.
Detection-as-code brings version control to rules. Each change has an author, a reason, and a test result. When a rule becomes noisy six months later, a reviewer can see what changed and why.

## Architecture and Structure

Detection engineering is a loop. The diagram shows the full workflow from technique selection to measured result.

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
| Threat model | Decides which techniques deserve attention. |
| Technique page | Describes behavior and required evidence. |
| Detection strategy | States the approach for a technique. |
| Analytic | Provides platform logic and mutable elements. |
| Rule implementation | The query in a SIEM, EDR, or Sigma. |
| Test harness | Synthetic events used to verify the rule. |
| Tuning record | The history of threshold and allowlist changes. |
| Alert triage | The analyst's decision on a real alert. |
| Metrics | True positives, false positives, and coverage. |
| Gap list | Techniques that cannot yet be detected. |

The loop never closes completely. A deployed rule generates alerts, and those alerts teach the engineer about benign behavior. The engineer tunes the rule and tests again. Meanwhile ATT&CK releases new versions. A program that runs this loop deliberately improves; a program that deploys rules once decays.

## How It Works in Practice

A practical engineering workflow follows.

1. Select a technique: Choose a verified identifier from a threat model or incident.
2. Read the strategy: Summarize the detection approach in one sentence.
3. Choose an analytic: Select one that matches an available platform.
4. Map data components: Replace abstract names with real fields in the log store.
5. Fill mutable elements: Use local allowlists and thresholds with documented sources.
6. Implement the rule: Write the query in the target rule language.
7. Test with synthetic data: Confirm malicious-shaped events fire and benign events do not.
8. Deploy and measure: Watch alert quality for two weeks and record the result.

### Synthetic incident example

A fictional team builds a detection for command and scripting interpreter abuse. They choose an analytic for Windows that requires process creation with command line and a parent process. They fill the mutable element with a list of approved administration tools. Their test set contains a benign patching job and a synthetic encoded command from a mail client. The first version fires on both. The team adds a condition on the parent process and re-tests. The benign job no longer alerts and the synthetic malicious case still does. They record the decision, the date, and the catalog version in the rule file.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Raw event store. Holds the original events so that a rule can be re-tested against history. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Process and command line events. Provide the parent, child, and arguments needed for behavior chains. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Identity events. Provide the account context that distinguishes normal from unusual use. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Network events. Provide destination and timing for follow-on correlation. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Synthetic event generator. Produces controlled test data with known expected outcomes. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Rule metadata. Stores the technique tag, version, owner, and test date. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

A detection engineer combines the approaches below rather than relying on one.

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

Approach 1 is Strategy adoption. Start from the official approach and adapt it. Do not begin with a query and attach a technique tag afterward. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Chain construction. Combine two or more events across time. Define the window and explain why it is short enough to be meaningful. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Allowlist design. Derive allowlists from observed data and review them on a schedule. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Negation tests. Add synthetic events that should not alert. A rule that fires on everything is not a detection. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Regression testing. Re-run all rule tests after a change to the log pipeline or the ATT&CK version. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Version control. Store rules, tests, and metadata together. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Peer review. Require a second analyst to approve a rule change. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Owner assignment. Every rule has a person responsible for its quality. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Scheduled tuning. Review allowlists and thresholds at a fixed cadence. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Documentation. Explain the behavior, the data, and the tuning in the rule file. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Gap tracking. Record techniques that cannot be detected and the reason. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Adopt an analytic: Translate one official analytic into a local rule outline.
2. Tune a value: Choose an allowlist value and justify it with a log sample.
3. Write a negative test: Create a benign event that must not alert.
4. Build a chain: Combine two events into one rule and set a time window.
5. Run a regression: Replay all tests after changing a field name.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Define a small detection engineering record in YAML. It links a technique, an analytic, data components, mutable elements, and test cases so that the rule can be reviewed and tested.

### Prerequisites and dependencies

A text editor and a YAML parser. Use synthetic host names and accounts. The technique identifier T1059 is verified in the official v20.1 Enterprise catalog.

### Complete code

The following block is complete. Copy it into a file before you run it.

```yaml
rule_id: "LAB-DET-0007"
catalog_version: "20.1"
technique_id: "T1059"
platform: "Windows"
strategy_summary: "Detect unusual scripting interpreter usage through parent-child correlation"
data_components:
  - name: "Process Creation"
    channel: "Sysmon Event ID 1 CommandLine"
  - name: "Network Traffic"
    channel: "Sysmon Event ID 3 ProcessGuid"
mutable_elements:
  approved_parents: ["lab-patch-tool.exe"]
  correlation_window_seconds: 120
tests:
  - name: "benign patch job"
    expect_alert: false
  - name: "encoded command from mail client"
    expect_alert: true
owner: "lab-detection-team"
```

### How the code works

The record separates the behavior description from the local tuning values. Each data component names a channel that a query can use. The tests declare expected outcomes so a harness can check the rule automatically. The owner field prevents orphaned detections.

### Execution

Save as `detection_record.yaml`. Validate with `python -c "import yaml,pathlib; print(yaml.safe_load(pathlib.Path('detection_record.yaml').read_text()))"` in a lab environment with PyYAML installed.

### Expected output format

A Python dictionary printed on one line when the YAML is valid. Indentation errors produce a parser message with a line number.

### Error handling

Tabs are invalid indentation in YAML. A duplicate key is silently accepted by some parsers, so use a linter in real work. A missing test section is a process error, not a syntax error.

### Security considerations

The record contains synthetic values only. Do not place real credentials or personal data in rule metadata that is shared across teams.

### Limitations

This schema is a teaching example, not an official MITRE or Sigma format. It does not execute a rule; a separate harness must read the tests and run them against events.

### Testing method

Add a third test with `expect_alert: true`, then confirm a validator still parses the file. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. Detection engineering turns adversary behavior into tested analytics. ATT&CK supplies the behavior model and the data requirements; the engineer supplies local logic, tuning, and evidence that the rule works. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For raw event store, record the following: Holds the original events so that a rule can be re-tested against history. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For process and command line events, record the following: Provide the parent, child, and arguments needed for behavior chains. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For identity events, record the following: Provide the account context that distinguishes normal from unusual use. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For network events, record the following: Provide destination and timing for follow-on correlation. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For synthetic event generator, record the following: Produces controlled test data with known expected outcomes. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For rule metadata, record the following: Stores the technique tag, version, owner, and test date. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Strategy adoption: Start from the official approach and adapt it. Do not begin with a query and attach a technique tag afterward. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Chain construction: Combine two or more events across time. Define the window and explain why it is short enough to be meaningful. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Allowlist design: Derive allowlists from observed data and review them on a schedule. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Negation tests: Add synthetic events that should not alert. A rule that fires on everything is not a detection. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Regression testing: Re-run all rule tests after a change to the log pipeline or the ATT&CK version. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Detection engineering is a measurement discipline. A rule without a measured false positive rate is an unverified claim. A rule with a high true positive rate but no response playbook still produces little security value. Metrics must include the human step: did an analyst act on the alert, and what was the outcome?

ATT&CK coverage and detection quality are different axes. A rule can map to a technique and still be broken. A technique can lack a rule and still be mitigated by segmentation. A coverage report should show both the mapping and the test status so that a reader can distinguish design from operation.

Adversaries adapt to detections. When a behavior becomes monitored, they may switch to another technique that reaches the same goal. A threat model that includes several techniques per tactic is more resilient than one that assumes a single path.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Version control | A dated record showing: Store rules, tests, and metadata together. |
| Peer review | A dated record showing: Require a second analyst to approve a rule change. |
| Owner assignment | A dated record showing: Every rule has a person responsible for its quality. |
| Scheduled tuning | A dated record showing: Review allowlists and thresholds at a fixed cadence. |
| Documentation | A dated record showing: Explain the behavior, the data, and the tuning in the rule file. |
| Gap tracking | A dated record showing: Record techniques that cannot be detected and the reason. |



Review point 1: watch for A rule is not a guarantee. It may be disabled, noisy, or blind to a variant. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Testing uses synthetic data. Real adversaries behave differently. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Tuning requires local knowledge. A central analytic cannot know your approved tools. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for ATT&CK does not provide queries. It provides behavior and references. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Metrics can be gamed. A high true positive count may reflect a narrow rule. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Coverage does not prove security. A complete matrix can coexist with a breach. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: A rule is not a guarantee. It may be disabled, noisy, or blind to a variant. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Testing uses synthetic data. Real adversaries behave differently. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Tuning requires local knowledge. A central analytic cannot know your approved tools. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: ATT&CK does not provide queries. It provides behavior and references. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Metrics can be gamed. A high true positive count may reflect a narrow rule. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: Coverage does not prove security. A complete matrix can coexist with a breach. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[05-Data-Sources-and-Data-Components]] [[06-Detection-Strategies-and-Mitigations]] [[30-Sigma-Detection-Rules]] [[31-Detection-Coverage-and-Gaps]] [[35-Coverage-Report-Generation]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Detection engineering turns behavior into tested rules. Start from a technique, adopt a strategy, tune an analytic, test with synthetic events, and measure the result. Treat rules as software with owners and version control.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Analytics](https://attack.mitre.org/analytics/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data Components](https://attack.mitre.org/datasources/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — MITRE or project documentation. Accessed 2026-11-27.