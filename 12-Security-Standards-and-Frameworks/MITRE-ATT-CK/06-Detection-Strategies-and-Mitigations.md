---
title: "Detection Strategies and Mitigations"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - detection
  - mitigations
  - analytics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Detection Strategies and Mitigations

> [!info]+ Key idea
>
> Detection strategies describe how to see a technique. Mitigations describe how to reduce it. Good defensive work uses both, because prevention fails and detection can be blind.

## Introduction

A detection strategy is a high-level approach for detecting a specific adversary technique. It groups multiple platform-specific analytics. A mitigation is a defensive measure that makes a technique harder, riskier, or less useful. ATT&CK links mitigations to techniques, but it does not rank them.

Separating detection from mitigation avoids two errors. The first error is assuming that a control prevents a technique completely. The second error is assuming that an alert helps if nobody can respond. A balanced program measures both sides.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

Earlier ATT&CK guidance listed generic detections on technique pages. Teams wanted more detail: which data to collect, which logic to use, and which values to tune. The detection strategy model answers that need. A strategy is container-like; the real logic lives in one or more analytics.

An analytic names a platform and describes observable behavior. It lists log source references with data components and channels. It also lists mutable elements, which are local values such as allowlists, thresholds, or reputation feeds. This makes an analytic a template rather than a finished rule.

Mitigations have a longer history in ATT&CK. They cover actions such as application control, privileged account management, and network segmentation. A mitigation can reduce several techniques, and a technique can have several mitigations. The relationship is many-to-many.

The v20.1 catalog publishes hundreds of detection strategies and thousands of analytics across domains. The exact numbers change between releases, so read the current official page rather than quoting a number from memory.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Detection strategy | A high-level approach linked to a technique. |
| Analytic | Platform-specific logic that implements part of a strategy. |
| Log source reference | The data component and channel used by an analytic. |
| Mutable element | A local value that must be tuned. |
| Mitigation | A defensive option linked to a technique. |
| False positive | An alert caused by benign activity. |
| False negative | A real behavior that produces no alert. |
| Tuning | Changing thresholds and allowlists to improve detection quality. |
| Prevention | Blocking a behavior before it completes. |
| Compensating control | A different control used when the preferred one is not possible. |

False positives and false negatives are the two failure modes of detection. Too many false positives exhaust analysts. Too many false negatives leave intrusions unseen. Tuning is the work of moving the balance toward useful alerts, and mutable elements are where that tuning happens.
A mitigation may be technical or administrative. Technical examples include application control and network segmentation. Administrative examples include policy, training, and response planning. ATT&CK lists both. An organization must decide which measures are feasible in its environment.
A compensating control is needed when the ideal mitigation cannot be deployed. An older machine may not support modern endpoint protection. In that case, network segmentation and tighter monitoring may reduce risk. Record the compensating control and its limits explicitly.

## Architecture and Structure

The two defensive tracks meet at the technique. The diagram shows the separation.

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
| Technique | The behavior under study. |
| Detection strategy | The approach for observing the behavior. |
| Analytic | The platform logic and tuning points. |
| Data component | The evidence the analytic needs. |
| Alert | The output that reaches an analyst. |
| Mitigation | The measure that reduces the behavior. |
| Control owner | The person responsible for a mitigation. |
| Detection engineer | The person responsible for an analytic. |
| Tuning record | The history of changes to thresholds and allowlists. |
| Measurement | Metrics that show whether the controls work. |

A defense review should ask four questions for each technique. Can we prevent it? Can we see it? Can we respond to it? Can we prove any of that with evidence? The first two questions map to mitigations and detection strategies. The last two require exercises and records.

## How It Works in Practice

A practical design workflow follows.

1. Choose a technique: Select a verified identifier and a platform.
2. Read the strategy: Summarize the detection approach in one sentence.
3. Select an analytic: Choose one that matches the platform and evidence sources.
4. Fill mutable elements: Set allowlists and thresholds from local data.
5. Test with synthetic events: Confirm the rule fires on malicious-shaped data and stays quiet on benign data.
6. Choose mitigations: Select two or three mitigations that are feasible.
7. Assign owners: Name an owner for each detection and each mitigation.
8. Measure: Record true positives, false positives, and gaps after a trial period.

### Synthetic incident example

A fictional team studies command and scripting interpreter abuse. The detection strategy describes correlation of unusual parent processes with script execution and follow-on network activity. The team selects an analytic for Windows and tunes the process allowlist to include approved administration tools. For mitigation, the team chooses application control for servers and restricted PowerShell logging on workstations. Application control is not feasible on one legacy server, so the team documents a compensating control: network isolation and enhanced logging. The result is a short defensive plan with both detection and prevention, each with an owner.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Process and command line. Shows which interpreter ran and with what arguments. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Script block logging. Shows the content executed by a scripting engine. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Module and library load. Shows injected or side-loaded code. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Authentication and privilege events. Shows elevation that may accompany a mitigation bypass. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Network connection records. Shows follow-on communication from a script. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Policy and configuration state. Shows whether a mitigation such as application control is actually enabled. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

A strategy becomes useful only after an analytic is tuned and tested. The following approaches illustrate the work.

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

Approach 1 is Analytic adoption. Copy the logic into the local rule platform, then map each data component to a real field. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Mutable tuning. Replace template values with local allowlists and thresholds. Record who approved each value. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Benign replay. Run a week of benign activity through the rule and count false positives before enabling alerts. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Malformed event handling. Verify that missing fields do not cause the rule to crash or silently pass. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Detection-as-code review. Store rules in version control and require review for changes to tuning values. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Application control. Allow only approved executables and scripts on high-value systems. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Privileged account separation. Use distinct accounts for administration and daily work. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Network segmentation. Limit movement between trust zones and make crossing points visible. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Patch management. Remove known exploitation paths quickly. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Credential protection. Reduce reusable credentials and protect stored secrets. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Response playbooks. Prepare steps for containment when a detection fires. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Strategy summary: Read one official detection strategy and write its approach in two sentences.
2. Tune a mutable element: Choose an allowlist value and explain the evidence for it.
3. False positive drill: Run a benign log set through a rule and classify each alert.
4. Mitigation mapping: List three mitigations for one technique and note which are preventive.
5. Compensating control note: Describe a mitigation you cannot deploy and the alternative you will use.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Represent a simplified detection strategy and analytic in YAML for a lab rule repository. The record links a technique, data components, and mutable elements.

### Prerequisites and dependencies

A text editor and a YAML validator. Use only synthetic identifiers and values. Check the technique identifier against the official catalog before reuse.

### Complete code

The following block is complete. Copy it into a file before you run it.

```yaml
name: "Lab detection strategy for script interpreter abuse"
catalog_version: "20.1"
technique_id: "T1059"
strategy_summary: "Correlate unusual parent process with script execution and follow-on network activity"
analytics:
  - platform: "Windows"
    data_components:
      - name: "Process Creation"
        channel: "Sysmon Event ID 1 with CommandLine"
      - name: "Network Traffic"
        channel: "Sysmon Event ID 3 with ProcessGuid"
    mutable_elements:
      field: "ApprovedParentProcesses"
      value: ["lab-admin-tool.exe"]
    false_positive_note: "Approved patching jobs run on Sunday at 02:00"
```

### How the code works

The YAML separates the strategy summary from the analytic details. Each data component names a channel that a real query can use. The mutable element records a local allowlist. The false positive note preserves operational knowledge that would otherwise be lost when an analyst leaves the team.

### Execution

Save the content as `script_detection.yaml` and run `python -c "import yaml,pathlib; print(yaml.safe_load(pathlib.Path('script_detection.yaml').read_text()))"` after installing PyYAML in a lab virtual environment.

### Expected output format

A Python dictionary printed on one line when the YAML parses. A parser error with a line number when indentation is wrong.

### Error handling

A duplicate key or bad indentation breaks parsing. A tab character is not valid YAML indentation. Use spaces only.

### Security considerations

The file contains synthetic values. Do not store real host names, accounts, or secrets in a rule repository that is shared broadly.

### Limitations

This schema is a teaching example, not an official ATT&CK format and not a Sigma rule. It does not enforce field names against a real log store.

### Testing method

Add a second analytic and confirm that the validator still parses the file. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. Detection strategies describe how to see a technique. Mitigations describe how to reduce it. Good defensive work uses both, because prevention fails and detection can be blind. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For process and command line, record the following: Shows which interpreter ran and with what arguments. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For script block logging, record the following: Shows the content executed by a scripting engine. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For module and library load, record the following: Shows injected or side-loaded code. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For authentication and privilege events, record the following: Shows elevation that may accompany a mitigation bypass. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For network connection records, record the following: Shows follow-on communication from a script. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For policy and configuration state, record the following: Shows whether a mitigation such as application control is actually enabled. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Analytic adoption: Copy the logic into the local rule platform, then map each data component to a real field. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Mutable tuning: Replace template values with local allowlists and thresholds. Record who approved each value. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Benign replay: Run a week of benign activity through the rule and count false positives before enabling alerts. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Malformed event handling: Verify that missing fields do not cause the rule to crash or silently pass. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Detection-as-code review: Store rules in version control and require review for changes to tuning values. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Detection quality is local. An analytic that is precise in one environment can be noisy in another because the software mix differs. This is why mutable elements exist. A program that copies analytics without tuning them will measure the wrong things and lose analyst trust.

Mitigations also need measurement. A policy that says application control is enabled is weaker than a test that attempts to run an unapproved binary and fails. Record the test result and the date. An auditor or a new analyst can then see evidence rather than assertion.

Prevention and detection interact. Strong prevention changes the adversary's behavior and may produce new techniques in the same chain. If application control blocks a common execution path, an adversary may move to a trusted utility. The detection team must revisit its analytics after a mitigation change rather than assuming the environment is now safe.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Application control | A dated record showing: Allow only approved executables and scripts on high-value systems. |
| Privileged account separation | A dated record showing: Use distinct accounts for administration and daily work. |
| Network segmentation | A dated record showing: Limit movement between trust zones and make crossing points visible. |
| Patch management | A dated record showing: Remove known exploitation paths quickly. |
| Credential protection | A dated record showing: Reduce reusable credentials and protect stored secrets. |
| Response playbooks | A dated record showing: Prepare steps for containment when a detection fires. |



Review point 1: watch for Strategies are not rules. An analytic still needs platform translation and tuning. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Mitigations are not guarantees. A control can be misconfigured, bypassed, or absent on one host. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Coverage counts are shallow. An analytic that exists in a repository does not prove a working alert. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Tuning decays. Allowlists become stale as software changes. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Detection can be evaded. Adversaries can avoid behaviors that are known to be monitored. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for ATT&CK does not prioritize. The catalog does not say which technique to address first. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: Strategies are not rules. An analytic still needs platform translation and tuning. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Mitigations are not guarantees. A control can be misconfigured, bypassed, or absent on one host. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Coverage counts are shallow. An analytic that exists in a repository does not prove a working alert. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Tuning decays. Allowlists become stale as software changes. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Detection can be evaded. Adversaries can avoid behaviors that are known to be monitored. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: ATT&CK does not prioritize. The catalog does not say which technique to address first. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[05-Data-Sources-and-Data-Components]] [[25-ATT-CK-Detection-Engineering]] [[30-Sigma-Detection-Rules]] [[31-Detection-Coverage-and-Gaps]] [[36-ATT-CK-Limitations]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Pair every high-value technique with a detection strategy and a mitigation. Tune analytics with local values, test them with synthetic events, and record evidence that the mitigation actually works.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Analytics](https://attack.mitre.org/analytics/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Mitigations](https://attack.mitre.org/mitigations/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data Components](https://attack.mitre.org/datasources/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — MITRE or project documentation. Accessed 2026-11-27.