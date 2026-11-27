---
title: "Data Sources and Data Components"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - telemetry
  - data-components
  - detection
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Data Sources and Data Components

> [!info]+ Key idea
>
> A data source names a kind of evidence. A data component names the specific property needed to detect a technique. In v20.1, data sources are deprecated and analytics reference data components directly.

## Introduction

ATT&CK historically described data sources such as Process, File, and Network Traffic. Each data source contained data components, for example process creation or file creation. In v18, MITRE deprecated the data source list and moved detection guidance into detection strategies and analytics that reference data components and channels.

The shift matters because detection engineering needs precision. Knowing that you collect Process events is not enough. You need to know whether the command line, parent process, and user context are present. Data components express that detail.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

Early ATT&CK technique pages listed recommended data sources. Teams used those lists to plan log collection. The lists were useful but coarse. Two sensors could both claim to collect Process data while recording very different fields.

The detection strategy model was introduced to close that gap. A strategy states a high-level approach. An analytic states platform-specific logic and lists log source references. Each reference names a data component and a channel, such as a specific event or log field. Mutable elements describe values an operator must tune, such as an allowlist or a reputation feed.

For example, analytic AN0110 under detection strategy DET0103 describes a behavioral approach for network share connection removal. Its log source references include audit and syslog components with specific channels. The analytic also lists mutable elements for reputation feeds and process allowlists. This is far more actionable than the older phrase Network Traffic.

Do not delete old data source notes from your library. Keep them for historical context, but write new detection work in the current model. A migration note should map each old data source phrase to the specific data component and channel your sensor actually provides.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Data source | A historical category of evidence, now deprecated. |
| Data component | A specific property or event that a sensor can record. |
| Channel | The particular event, field, or log line used by an analytic. |
| Detection strategy | A container that groups analytics for one technique. |
| Analytic | Platform-specific detection logic with log source references. |
| Mutable element | A value an operator tunes, such as an allowlist. |
| Collection layer | The vantage point such as host, network, or cloud control plane. |
| Sensor health | Evidence that the collection pipeline is working. |
| Retention | How long evidence remains queryable. |
| Telemetry gap | A required data component that is not collected. |

A channel is the bridge between a general data component and a real query. The same data component can have many channels across platforms. An analyst who records the channel can reproduce the detection later without guessing which event ID or field was used.
Mutable elements deserve special attention. An analytic is not a finished rule. It contains placeholders that the operator must fill with local knowledge. If a team deploys an analytic without tuning its mutable elements, the result is usually either noise or blind spots.
Sensor health is a data component in its own right. If the endpoint agent stops reporting, behavior on that host becomes invisible. A mature program alerts on the absence of expected telemetry as well as on malicious patterns.

## Architecture and Structure

The current chain runs from technique to strategy to analytic to data component to channel. The diagram shows the direction.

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
| Technique | The behavior to be detected. |
| Detection strategy | The high-level approach for one technique. |
| Analytic | The platform-specific logic and description. |
| Log source reference | A link from an analytic to a data component. |
| Data component | The property or event required. |
| Channel | The precise event or field used. |
| Mutable element | The local value that must be tuned. |
| Sensor | The tool that produces evidence. |
| Log store | The system that retains and indexes evidence. |
| Coverage record | The note that links all of the above to a platform. |

Begin a coverage review with the data component, not with the tool. Ask what evidence the technique leaves behind. Then ask whether the tools collect it. This order avoids the common error of declaring coverage because an agent is installed, when the agent does not record the needed field.

## How It Works in Practice

Use the following process to plan telemetry for a technique.

1. Pick a technique: Start with a verified technique identifier.
2. Open its detection strategy: Read the approach and the list of analytics.
3. Select an analytic: Choose one that matches a platform you operate.
4. List data components: Copy each referenced data component into a checklist.
5. Name the channels: Write the exact event or field your sensor provides.
6. Tune mutable elements: Fill allowlists and reputation sources with local values.
7. Verify collection: Search a synthetic event in the log store.
8. Record gaps: Mark any component that is missing or delayed.

### Synthetic incident example

A fictional team wants to detect OS credential dumping with a local account focus. The detection strategy describes correlation of sensitive memory and registry access. The team selects an analytic for Windows and lists three required components: process creation with command line, access to the Security Account Manager registry hive, and a handle to a sensitive process. The team checks its Sysmon configuration and finds that command line capture is enabled, but registry hive access is not. They label the technique as partially covered and open a configuration change. The important result is the specific missing field, not a vague statement that logging is insufficient.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Process creation. Records the executable, command line, parent process, and user. Required for many execution and credential techniques. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use File creation and access. Records new files and reads of sensitive paths. Required for staging and credential file access. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Registry events. Records changes and reads of Windows registry keys. Required for persistence and credential access. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Authentication events. Records logon and logoff activity, failures, and account changes. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Network connection records. Records source, destination, port, and process attribution when available. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Cloud and SaaS audit. Records API calls, identity changes, and resource access in hosted services. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 7, use Sensor health events. Records agent status and collection failures so that blind spots are visible. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

Data components do not become alerts by themselves. They become alerts when an analytic describes a pattern and an operator tunes it.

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

Approach 1 is Component presence check. For each analytic, verify that every referenced component is present in the lab before deployment. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Field-level validation. Confirm that the channel contains the field the analytic expects, not just a similar event. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Missing telemetry alert. Generate an alert when an expected data component stops arriving. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Latency measurement. Measure how long an event takes to become searchable; slow telemetry can make a detection useless during an incident. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Synthetic replay. Inject a benign event with the expected shape and confirm it reaches the log store. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Telemetry standard. Define a minimum data component set for each platform. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Agent configuration management. Version the agent configuration so that fields are not lost during updates. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Centralized collection. Move logs off the host to reduce tampering. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Retention policy. Keep evidence long enough for incident review and compliance needs. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Access control on logs. Limit who can change or delete telemetry. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Regular health review. Check sensor status as part of daily operations. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Component checklist: Pick a technique and list all data components named by one analytic.
2. Field inspection: Open one raw event and mark which required fields are present.
3. Build a synthetic event: Create a benign log line that matches the expected channel.
4. Break and restore: Disable one collector in a lab, observe the gap alert, then restore it.
5. Write a migration note: Convert an old data source phrase into component and channel language.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Read an analytic from a local STIX bundle and print its log source references and mutable elements. This makes the data component requirements visible.

### Prerequisites and dependencies

Python 3.9 or later and the official Enterprise STIX JSON file. No external package is required. Analytic objects use the type `x-mitre-analytic`.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

bundle = json.loads(Path("enterprise-attack.json").read_text(encoding="utf-8"))
count = 0
for obj in bundle["objects"]:
    if obj.get("type") != "x-mitre-analytic":
        continue
    if count >= 3:
        break
    print("ANALYTIC", obj["name"])
    for ref in obj.get("x_mitre_log_source_references", []):
        print("  component:", ref.get("name"))
        print("  channel:", ref.get("channel"))
    for mut in obj.get("x_mitre_mutable_elements", []):
        print("  mutable:", mut.get("field"), "-", mut.get("description"))
    count += 1
```

### How the code works

The script filters the bundle for analytic objects. For each analytic, it prints the referenced log sources, the channels, and the mutable elements. The first three records are shown to keep the output readable. This is a local inspection aid, not an official report.

### Execution

Run `python show_analytics.py` next to the official JSON file in a lab folder.

### Expected output format

Repeated blocks with an analytic name, component and channel lines, and mutable element lines. Some analytics have no mutable elements and will print fewer lines.

### Error handling

An empty result means the bundle does not include analytic objects; verify the file and version. A KeyError on `x_mitre_log_source_references` is unlikely because `.get` is used; if it appears, the object shape has changed and the script should be updated.

### Security considerations

The script reads a public local bundle and prints public metadata. It does not connect to a network service or use credentials.

### Limitations

The script shows only three analytics and does not resolve the STIX identifier of each data component to its name. It also does not map analytics to techniques; that requires the detection strategy relationship objects.

### Testing method

Run the script against a small handcrafted bundle with one analytic and confirm the printed fields. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. A data source names a kind of evidence. A data component names the specific property needed to detect a technique. In v20.1, data sources are deprecated and analytics reference data components directly. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For process creation, record the following: Records the executable, command line, parent process, and user. Required for many execution and credential techniques. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For file creation and access, record the following: Records new files and reads of sensitive paths. Required for staging and credential file access. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For registry events, record the following: Records changes and reads of Windows registry keys. Required for persistence and credential access. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For authentication events, record the following: Records logon and logoff activity, failures, and account changes. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For network connection records, record the following: Records source, destination, port, and process attribution when available. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For cloud and saas audit, record the following: Records API calls, identity changes, and resource access in hosted services. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

7. For sensor health events, record the following: Records agent status and collection failures so that blind spots are visible. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Component presence check: For each analytic, verify that every referenced component is present in the lab before deployment. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Field-level validation: Confirm that the channel contains the field the analytic expects, not just a similar event. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Missing telemetry alert: Generate an alert when an expected data component stops arriving. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Latency measurement: Measure how long an event takes to become searchable; slow telemetry can make a detection useless during an incident. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Synthetic replay: Inject a benign event with the expected shape and confirm it reaches the log store. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

A telemetry program should be measured in fields, not in tools. A single endpoint agent can produce hundreds of event types. If the detection engineer cannot name the fields, coverage is guesswork. A field-level checklist also makes vendor changes visible: an upgrade that silently drops a command line field is a security change, not only an IT change.

Latency matters as much as presence. An event that arrives six hours later cannot support a real-time alert. It can still support hunting and forensic review. Record both properties for each data component: availability and timeliness. A coverage report that ignores latency will overstate operational detection.

Privacy and retention interact with detection. Shorter retention reduces storage cost but limits the ability to find slow intrusions. A team should choose retention from the threat model and legal rules, then document the consequence for detection. ATT&CK does not set retention periods.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Telemetry standard | A dated record showing: Define a minimum data component set for each platform. |
| Agent configuration management | A dated record showing: Version the agent configuration so that fields are not lost during updates. |
| Centralized collection | A dated record showing: Move logs off the host to reduce tampering. |
| Retention policy | A dated record showing: Keep evidence long enough for incident review and compliance needs. |
| Access control on logs | A dated record showing: Limit who can change or delete telemetry. |
| Regular health review | A dated record showing: Check sensor status as part of daily operations. |



Review point 1: watch for Data sources are deprecated. New work should reference data components and analytics instead. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for A component is not a field. You must still verify the exact channel and value. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Collection is not visibility. An event can be collected but not indexed or searchable. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Analytics contain placeholders. Mutable elements must be tuned before use. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Telemetry can be tampered with. Local logs are weaker than off-host copies. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for The catalog does not define retention. That decision belongs to the organization. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: Data sources are deprecated. New work should reference data components and analytics instead. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: A component is not a field. You must still verify the exact channel and value. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Collection is not visibility. An event can be collected but not indexed or searchable. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Analytics contain placeholders. Mutable elements must be tuned before use. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Telemetry can be tampered with. Local logs are weaker than off-host copies. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: The catalog does not define retention. That decision belongs to the organization. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[06-Detection-Strategies-and-Mitigations]] [[25-ATT-CK-Detection-Engineering]] [[26-Endpoint-and-Process-Telemetry]] [[31-Detection-Coverage-and-Gaps]] [[34-STIX-Parsing-with-Python]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Detection needs specific evidence. Use data components, channels, and mutable elements to describe that evidence. Verify collection at field level, and record missing or delayed telemetry as a gap.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data Components](https://attack.mitre.org/datasources/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Analytics](https://attack.mitre.org/analytics/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK STIX Data Repository](https://github.com/mitre-attack/attack-stix-data) — MITRE or project documentation. Accessed 2026-11-27.