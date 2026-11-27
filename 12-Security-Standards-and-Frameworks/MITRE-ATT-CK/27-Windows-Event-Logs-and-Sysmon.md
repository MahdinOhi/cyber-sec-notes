---
title: "Windows Event Logs and Sysmon"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - windows
  - sysmon
  - event-logs
  - telemetry
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Windows Event Logs and Sysmon

> [!info]+ Key idea
>
> Windows Event Logs record operating system activity. Sysmon adds detailed process, file, registry, and network events. Together they provide much of the telemetry that Enterprise analytics expect.

## Introduction

Windows Event Logs are the native logging system of Microsoft Windows. System Monitor, commonly called Sysmon, is a Microsoft Sysinternals tool that writes additional high-detail events to the Windows event log.

ATT&CK analytics for Windows often name specific event channels. An engineer who knows which events map to which technique can configure collection precisely and avoid gathering irrelevant noise.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

Windows has several event log channels. Security records logons and account changes when audit policy is enabled. System records service and driver activity. Application records program events. PowerShell records script blocks when logging is enabled.

Sysmon was created to fill gaps in native logging. It records process creation with a command line and a globally unique process identifier. It also records network connections, file creation, registry changes, and process access with a configuration file that an organization can tune.

A Sysmon configuration is a policy. It decides which events are recorded and which are ignored. A good configuration balances detail with volume. A poor configuration can either miss crucial fields or flood the log store.

In v20.1, analytics reference data components and channels rather than deprecated data sources. A Windows analytic may name a channel such as a Sysmon process creation event. The engineer must map that channel to the deployed configuration and verify the fields.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Event channel | A named log such as Security or Microsoft-Windows-Sysmon/Operational. |
| Event ID | A number that identifies the type of event. |
| Audit policy | Settings that decide which Security events are generated. |
| Sysmon | System Monitor, a Windows event collector from Microsoft Sysinternals. |
| GUID | Globally Unique Identifier, used by Sysmon to track processes. |
| Process GUID | A Sysmon identifier that links events for one process. |
| Script block logging | A PowerShell feature that records script content. |
| Event forwarding | Sending events to a central collector. |
| Channel mapping | The link between an analytic's channel name and a real log source. |
| Noise | Benign events that create false alerts. |

The Process GUID is more reliable than a process identifier for correlation. Windows process identifiers can be reused after a process exits. A GUID remains unique, so a chain of events can be joined across a long window.
Audit policy must be enabled before Security events appear. A tool that assumes those events exist will silently fail. A coverage review should verify the policy state, not only the presence of a log file.
Script block logging can capture deobfuscated PowerShell content. This is valuable for detection but can also capture sensitive data. The policy decision must be documented.

## Architecture and Structure

Windows telemetry reaches analytics through several channels. The diagram shows the collection chain.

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
| Windows audit policy | Decides which Security events are produced. |
| Security channel | Records logon, account, and policy events. |
| System channel | Records service and driver events. |
| PowerShell channel | Records script blocks when enabled. |
| Sysmon driver | Produces detailed process, file, and network events. |
| Sysmon configuration | Filters which events are recorded. |
| Event forwarding | Sends events off the host. |
| Log store | Indexes events for search. |
| Analytics | Matches events to technique behavior. |
| Health check | Confirms channels still deliver events. |

A Windows coverage exercise should start with a channel inventory. List the enabled channels, the event IDs collected, and the fields retained. Then compare that inventory with the channels required by the analytics for priority techniques. The differences are the gaps.

## How It Works in Practice

A Windows telemetry review follows these steps.

1. Verify audit policy: Check which Security categories are enabled.
2. Install Sysmon in a lab: Use a tested configuration on a lab host.
3. Check Event IDs: Confirm that process creation and network events appear.
4. Inspect fields: Verify command line, user, and Process GUID.
5. Enable script block logging: Confirm that PowerShell content is captured.
6. Forward events: Send a copy to a central store.
7. Run synthetic actions: Execute benign commands that mimic techniques.
8. Review noise: Identify benign events that would trigger analytics.

### Synthetic incident example

A fictional company configures Sysmon on a lab host to collect process creation and network connection events. An analyst runs a benign script from a document and checks the events. Process creation is present with a command line, but the parent process field is missing because the configuration excluded it. The analyst updates the configuration and re-tests. With the parent present, a rule that looks for a document application starting a scripting interpreter fires correctly. The team records the event ID and field names in the analytic documentation so that a future engineer can reproduce the test.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Security logon events. Record successful and failed logons, logon type, and account. Essential for valid account and lateral movement techniques. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Sysmon process creation. Records executable, command line, parent, user, and Process GUID. The most used Windows event for execution analytics. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Sysmon network connection. Records source and destination with Process GUID for attribution. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Sysmon file creation. Records new files and their creator process for staging and persistence detection. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Registry events. Records changes to autostart locations and policy settings. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use PowerShell script block. Records the content of executed scripts for obfuscation and execution analytics. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

Windows detections rely on event IDs and field combinations.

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

Approach 1 is Process anomaly rules. Look for interpreters started by unusual parents or from user-writable paths. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Logon correlation. Combine a logon event with a process event on the destination host. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Registry-to-execution chain. Link an autostart registry change to the binary that later runs. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Script content review. Inspect script blocks for encoded or suspicious patterns. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Channel health check. Alert when a required channel stops delivering events. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Tested Sysmon configuration. Use a reviewed configuration rather than an untested template. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Audit policy baseline. Document which Security categories are enabled. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Off-host forwarding. Move events to a central store quickly. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Tamper protection. Prevent local changes to logging configuration. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Field documentation. Record the event IDs and fields each analytic expects. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Privacy review. Document how script content and command lines are handled. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Check audit policy: List the enabled Security audit categories on a lab host.
2. Inspect a Sysmon event: Open one process creation event and identify its fields.
3. Find the Process GUID: Trace three events from one process using the GUID.
4. Test a rule: Run a benign interpreter command and verify the analytic fires.
5. Break the channel: Stop event forwarding in a lab and confirm the health alert.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Show a small set of Windows events from a chosen log channel so that an analyst can verify event presence and fields. This is a field-level check, not a detection rule.

### Prerequisites and dependencies

Windows with PowerShell, a lab machine, and permission to read the event log. Use a local lab host. No credentials are stored in the script.

### Complete code

The following block is complete. Copy it into a file before you run it.

```powershell
# Read the three most recent Sysmon process creation events.
# Event ID 1 is process creation in the Sysmon operational channel.
$events = Get-WinEvent -FilterHashtable @{
    LogName   = 'Microsoft-Windows-Sysmon/Operational'
    Id        = 1
} -MaxEvents 3 -ErrorAction SilentlyContinue

if (-not $events) {
    Write-Output 'No Sysmon process creation events were found.'
} else {
    foreach ($event in $events) {
        Write-Output ("Time: {0}" -f $event.TimeCreated)
        Write-Output ("Message: {0}" -f $event.Message.Substring(0, [Math]::Min(300, $event.Message.Length)))
    }
}
```

### How the code works

The script uses `Get-WinEvent` with a filter hash table to read the newest events from the Sysmon operational channel. `MaxEvents` limits output. The error action prevents a hard failure when the channel is absent. The message is truncated so the output stays readable; a real investigation should read the full event XML.

### Execution

Open PowerShell on a lab Windows host and run `.\show_sysmon_events.ps1`. If execution policy blocks the script, use an approved lab policy rather than disabling protections broadly.

### Expected output format

A time and a short message for each event, or a message stating that no events were found. Output depends on the host; treat it as illustrative until you run it.

### Error handling

No events can mean Sysmon is not installed, the channel is different, or no process creation events were recorded. Check the service and the configuration before changing the script.

### Security considerations

The command reads local event logs. It does not modify configuration or collect credentials. Run it with a normal account that has log read permission.

### Limitations

The script shows only the newest three events and truncates the message. It does not parse fields into columns and it does not validate a full analytics channel list.

### Testing method

Run the script on a host with no Sysmon installed and confirm the friendly message. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. Windows Event Logs record operating system activity. Sysmon adds detailed process, file, registry, and network events. Together they provide much of the telemetry that Enterprise analytics expect. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For security logon events, record the following: Record successful and failed logons, logon type, and account. Essential for valid account and lateral movement techniques. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For sysmon process creation, record the following: Records executable, command line, parent, user, and Process GUID. The most used Windows event for execution analytics. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For sysmon network connection, record the following: Records source and destination with Process GUID for attribution. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For sysmon file creation, record the following: Records new files and their creator process for staging and persistence detection. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For registry events, record the following: Records changes to autostart locations and policy settings. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For powershell script block, record the following: Records the content of executed scripts for obfuscation and execution analytics. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Process anomaly rules: Look for interpreters started by unusual parents or from user-writable paths. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Logon correlation: Combine a logon event with a process event on the destination host. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Registry-to-execution chain: Link an autostart registry change to the binary that later runs. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Script content review: Inspect script blocks for encoded or suspicious patterns. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Channel health check: Alert when a required channel stops delivering events. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

A Sysmon configuration is a living artifact. An update that removes a field can break several detections at once. Store the configuration in version control and run field checks after every change. Treat it as part of the detection code base.

Native Windows events and Sysmon overlap. An engineer should choose one primary source for each field to avoid duplicate alerts. For example, process creation may be taken from Sysmon, while account changes come from the Security channel. Document the choice.

Event volume affects retention. A broad Sysmon configuration can fill a log store quickly and shorten the window available for investigations. Tune the configuration to the threat model and measure the event rate before deployment.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Tested Sysmon configuration | A dated record showing: Use a reviewed configuration rather than an untested template. |
| Audit policy baseline | A dated record showing: Document which Security categories are enabled. |
| Off-host forwarding | A dated record showing: Move events to a central store quickly. |
| Tamper protection | A dated record showing: Prevent local changes to logging configuration. |
| Field documentation | A dated record showing: Record the event IDs and fields each analytic expects. |
| Privacy review | A dated record showing: Document how script content and command lines are handled. |



Review point 1: watch for Sysmon is not native by default. It must be installed and configured. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Audit policy must be enabled. Some Security events are absent otherwise. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Configuration changes can break rules. Field-level checks are required. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Local logs can be cleared. Forward events off-host. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Script logging may capture secrets. A privacy policy is needed. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Event IDs vary by source. Always name the channel as well as the ID. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: Sysmon is not native by default. It must be installed and configured. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Audit policy must be enabled. Some Security events are absent otherwise. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Configuration changes can break rules. Field-level checks are required. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Local logs can be cleared. Forward events off-host. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Script logging may capture secrets. A privacy policy is needed. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: Event IDs vary by source. Always name the channel as well as the ID. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[05-Data-Sources-and-Data-Components]] [[14-Execution]] [[26-Endpoint-and-Process-Telemetry]] [[31-Detection-Coverage-and-Gaps]] [[30-Sigma-Detection-Rules]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Windows telemetry combines native event channels with Sysmon detail. Inventory channels and fields, map them to analytics, and verify with synthetic events. Protect and forward the logs so that impairment does not erase evidence.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data Components](https://attack.mitre.org/datasources/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Analytics](https://attack.mitre.org/analytics/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.