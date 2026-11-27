---
title: "Endpoint and Process Telemetry"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - telemetry
  - endpoints
  - process-monitoring
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Endpoint and Process Telemetry

> [!info]+ Key idea
>
> Endpoint telemetry records what a host actually did. Process creation with command line, parent, and user context is the foundation for detecting execution, persistence, and credential techniques.

## Introduction

Endpoint telemetry is evidence collected from a host or endpoint device. Process telemetry is the part that describes programs starting, the commands they received, the files they touched, and the connections they opened.

Many ATT&CK techniques leave no network evidence. A credential dump or a persistence change happens entirely on a host. Without endpoint telemetry, a defender sees the aftermath but not the action.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

Host logging began with operating system audit records. These were often too coarse for security analysis. Endpoint detection and response products and tools such as Sysmon added detailed process, file, registry, and network events with stable identifiers.

ATT&CK reflects this shift through analytics that reference process and file data components. A detection for script interpreter abuse needs process creation with a command line. A detection for credential dumping may need a handle to a sensitive process.

Collecting events is not the same as making them useful. Fields must be present, timestamps must be synchronized, and the events must reach a searchable store. A coverage review should name each field, not just the product that produces it.

Endpoint telemetry also has limits. It can be disabled by an adversary with sufficient privilege, and it may contain sensitive data in command lines. Both issues must be addressed in the program design.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Endpoint | A host such as a workstation or server. |
| Process creation event | A record that a new process started. |
| Parent process | The process that started another process. |
| Process lineage | The chain of parent and child processes. |
| Command line | The arguments passed to a process. |
| Module load | A library loaded into a process. |
| Handle | A reference to an object such as a file or process. |
| Telemetry gap | A required field that is not collected. |
| Tamper protection | A feature that prevents unauthorized disabling of the agent. |
| Sensor health | Evidence that the collection agent is working. |

Process lineage is often more valuable than a single event. A scripting interpreter started by a mail client is suspicious. The same interpreter started by a patching tool at a scheduled time may be normal. The parent gives the context that changes the interpretation.
Handles are powerful evidence. An adversary who dumps credentials must open a handle to a sensitive process or memory region. An analytic that watches those handle events can detect behavior even when the tool name is unknown.
Sensor health should be treated as a security signal. If an agent stops reporting, the host has become a blind spot. An alert on missing telemetry is often the first sign of defense impairment.

## Architecture and Structure

Endpoint telemetry flows from the operating system to a store where analytics join it with other evidence.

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
| Operating system audit | Native events from Windows, Linux, or macOS. |
| Endpoint agent | Collects and forwards events with additional detail. |
| Process events | Creation, termination, and lineage. |
| File events | Creation, modification, and deletion. |
| Registry or configuration events | Changes to persistent settings. |
| Network events | Connections attributed to a process. |
| Identity context | The account associated with an action. |
| Log store | Central retention and search. |
| Analytics | Rules that match the events. |
| Health monitor | Checks that telemetry continues to arrive. |

A strong endpoint dataset supports behavior chains across several ATT&CK tactics. Execution appears as process creation. Persistence appears as a configuration change. Discovery appears as commands run by the new process. Credential access appears as a sensitive handle. Collection appears as file reads. One dataset can serve many techniques if the fields are complete.

## How It Works in Practice

Use this workflow to assess endpoint coverage.

1. Define the platform: Name the operating systems and versions in scope.
2. List required components: Read analytics for the priority techniques.
3. Inspect raw events: Confirm that each required field is present.
4. Check time synchronization: Verify that host clocks match the log store.
5. Test with synthetic actions: Run benign scripts that mimic technique behavior.
6. Enable tamper protection: Prevent local disabling of the agent.
7. Alert on absence: Create a health alert for missing telemetry.
8. Review retention: Confirm that events remain long enough for investigations.

### Synthetic incident example

A fictional company evaluates coverage for persistence on Linux. The analyst chooses a technique that uses a scheduled job. The relevant analytic requires file creation in a cron directory, process execution from that job, and the account context. The analyst opens one raw audit event and finds that the command line is missing because the agent was configured without argument capture. The gap is recorded precisely. A configuration change restores the field, and a synthetic cron job then produces the expected alert. The team did not need a new product; it needed a field-level check.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Process creation. Records executable path, command line, parent process, and user. The core evidence for execution behavior. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Process termination. Shows when a process ended and can reveal short-lived payloads. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use File events. Shows creation and modification of scripts, binaries, and staged data. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Registry and configuration events. Shows persistence and defense changes on Windows and service changes on Linux. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Module and library loads. Shows injected code, DLL search order abuse, and shared object loading. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Sensor health events. Shows agent start, stop, and failure to forward events. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

Endpoint detections are strongest when they combine several record types.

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

Approach 1 is Parent-child rules. Flag unusual parents for interpreters and administrative tools. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Sensitive handle monitoring. Alert when a process opens a handle to a protected process or credential store. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is New file then execution. Correlate a newly written binary with its execution within a short window. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Configuration change chaining. Link an autostart change to the process that made it. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Health absence alert. Detect a host that stops sending expected event types. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Agent coverage. Deploy telemetry to every in-scope host. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Tamper protection. Enable features that block unauthorized agent changes. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Field-level configuration. Capture command lines, parent processes, and user context. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Time synchronization. Use a reliable time source across hosts. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Off-host retention. Send events to a central store quickly. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Privacy rules. Define masking and retention for command lines that may contain sensitive data. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Inspect a process event: Open one raw event and mark each required field.
2. Build a lineage chain: Start a benign shell from a script and trace the tree.
3. Test a handle rule: Open a harmless handle to a test process and confirm the event.
4. Stop the agent: Disable a lab agent and confirm the health alert.
5. Check retention: Query an event from a defined number of days ago.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Check a JSON Lines file of synthetic process events for the fields that common endpoint analytics require. This supports a field-level coverage review.

### Prerequisites and dependencies

Python 3.9 or later and a file named `process_events.jsonl` in the lab folder. No external package is required. Use synthetic events only.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

REQUIRED = ["timestamp", "host", "user", "process", "command_line", "parent_process"]
missing = {}
total = 0
for line in Path("process_events.jsonl").read_text(encoding="utf-8").splitlines():
    if not line.strip():
        continue
    event = json.loads(line)
    total += 1
    for field in REQUIRED:
        if field not in event or event[field] in (None, ""):
            missing[field] = missing.get(field, 0) + 1

print(f"events checked: {total}")
for field in REQUIRED:
    count = missing.get(field, 0)
    print(f"{field}: {count} missing")
```

### How the code works

The script reads each line as a JSON object and counts events where a required field is absent or empty. An empty count means the field is present in every synthetic event. The result is a field-level checklist, not a statement about production coverage.

### Execution

Create a small `process_events.jsonl` file with three synthetic events and run `python check_endpoint_fields.py` in the lab folder.

### Expected output format

A line with the event count followed by one line per required field and a missing count.

### Error handling

JSONDecodeError means one line is not valid JSON. FileNotFoundError means the sample file is missing. A blank line is skipped by design.

### Security considerations

The script reads local synthetic data and writes nothing. Do not point it at a production log export that contains real user data without approval.

### Limitations

The script checks presence, not correctness. A field can exist with a wrong value. It also assumes JSON Lines format and a fixed field list.

### Testing method

Remove one field from one synthetic event and confirm the count increases by one. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. Endpoint telemetry records what a host actually did. Process creation with command line, parent, and user context is the foundation for detecting execution, persistence, and credential techniques. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For process creation, record the following: Records executable path, command line, parent process, and user. The core evidence for execution behavior. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For process termination, record the following: Shows when a process ended and can reveal short-lived payloads. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For file events, record the following: Shows creation and modification of scripts, binaries, and staged data. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For registry and configuration events, record the following: Shows persistence and defense changes on Windows and service changes on Linux. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For module and library loads, record the following: Shows injected code, DLL search order abuse, and shared object loading. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For sensor health events, record the following: Shows agent start, stop, and failure to forward events. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Parent-child rules: Flag unusual parents for interpreters and administrative tools. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Sensitive handle monitoring: Alert when a process opens a handle to a protected process or credential store. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. New file then execution: Correlate a newly written binary with its execution within a short window. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Configuration change chaining: Link an autostart change to the process that made it. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Health absence alert: Detect a host that stops sending expected event types. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Endpoint telemetry volume is large. A program that forwards every event may overwhelm storage and budgets. The answer is not to disable important fields but to define a collection profile aligned with the priority techniques. A field-level mapping makes that decision defensible.

Command lines can contain secrets passed as arguments. A strict logging policy may mask them, but masking can also hide the evidence that a detection needs. Decide which patterns are masked and document the effect on analytics. This is a trade-off between privacy and detection.

Adversaries with administrative rights can stop collection. Tamper protection, off-host forwarding, and health alerting are the three defenses. None is perfect. A coverage report should include a row for telemetry integrity, not only for event presence.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Agent coverage | A dated record showing: Deploy telemetry to every in-scope host. |
| Tamper protection | A dated record showing: Enable features that block unauthorized agent changes. |
| Field-level configuration | A dated record showing: Capture command lines, parent processes, and user context. |
| Time synchronization | A dated record showing: Use a reliable time source across hosts. |
| Off-host retention | A dated record showing: Send events to a central store quickly. |
| Privacy rules | A dated record showing: Define masking and retention for command lines that may contain sensitive data. |



Review point 1: watch for Agents can be disabled. Health monitoring is required. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Fields may be missing. Presence checks must be field-level. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Command lines may contain secrets. Masking policy affects detection. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Host clocks can drift. Correlation depends on time synchronization. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Some behavior occurs in memory. File telemetry alone is insufficient. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Endpoint data does not cover cloud control plane. Separate logs are needed. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: Agents can be disabled. Health monitoring is required. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Fields may be missing. Presence checks must be field-level. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Command lines may contain secrets. Masking policy affects detection. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Host clocks can drift. Correlation depends on time synchronization. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Some behavior occurs in memory. File telemetry alone is insufficient. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: Endpoint data does not cover cloud control plane. Separate logs are needed. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[05-Data-Sources-and-Data-Components]] [[14-Execution]] [[27-Windows-Event-Logs-and-Sysmon]] [[28-Linux-Audit-Logs]] [[31-Detection-Coverage-and-Gaps]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Endpoint telemetry is the foundation for many ATT&CK detections. Verify fields, not just tools. Capture process lineage and command lines, protect the sensor, and alert when telemetry disappears.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data Components](https://attack.mitre.org/datasources/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Analytics](https://attack.mitre.org/analytics/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.