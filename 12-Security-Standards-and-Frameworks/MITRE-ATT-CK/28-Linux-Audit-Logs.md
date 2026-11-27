---
title: "Linux Audit Logs"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - linux
  - auditd
  - telemetry
  - syslog
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Linux Audit Logs

> [!info]+ Key idea
>
> Linux audit records and system logs provide the process, file, and account evidence needed for many Enterprise analytics. Coverage depends on rules that capture the right fields, not merely on a running daemon.

## Introduction

The Linux audit framework records system events according to a rule set. The audit daemon, often called auditd, writes those records to disk. System logs from syslog or journald add service and application events.

ATT&CK analytics for Linux reference events such as process execution, account changes, and file access. An engineer must configure audit rules to produce those events and verify that the fields survive collection.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

Linux offers several logging systems. The audit framework is designed for security-relevant events and can record system calls. Syslog and journald record messages from services and the kernel. Shell history records commands in an interactive session but is easy to modify and is not a reliable security log.

Audit rules decide what is recorded. A rule can watch a path, a system call, or a user. A rule set that watches too little leaves blind spots. A rule set that watches everything can overwhelm storage and slow the host.

Common audit record types include process execution, a user changing identity, and a file being accessed. An analyst must understand the record fields, such as the process identifier, the executable path, and the user identifier, to build a behavior chain.

In v20.1, analytics reference data components and channels. A Linux analytic may name an audit event type and a specific field. The engineer maps that channel to a configured audit rule and tests it with a synthetic command.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Audit framework | The Linux subsystem that records system calls. |
| auditd | The daemon that writes audit records. |
| Audit rule | A configuration line that decides which events are recorded. |
| Syscall | A system call, the interface between a program and the kernel. |
| Record type | The category of an audit record. |
| Event identifier | A value that groups related audit records. |
| Syslog | A standard message logging system. |
| Journald | The systemd journal logging service. |
| Path watch | An audit rule that records access to a path. |
| Field validation | Checking that an event contains the value an analytic needs. |

A single action can produce several audit records with the same event identifier. An analyst must group records before interpreting them. Reading one line in isolation often hides the command that caused the access.
Path watches are useful for sensitive files and configuration directories. A watch on a credential file can reveal a read that would otherwise be invisible. The watch must be tested because audit systems can expand paths in unexpected ways.
Syslog and journald complement audit records. Service failures and configuration changes often appear there. A coverage review should include both log families rather than treating auditd as the only source.

## Architecture and Structure

Linux evidence flows from the kernel and services into a store where analytics can use it.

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
| Kernel audit subsystem | Generates records for configured system calls. |
| Audit rule file | Defines what to record. |
| Audit daemon | Writes and rotates audit records. |
| Syslog or journald | Collects service and application messages. |
| Shell history | Records interactive commands but is weak evidence. |
| Log forwarding | Sends events to a central store. |
| Event parser | Converts raw records into fields. |
| Analytic | Matches fields to technique behavior. |
| Field check | Verifies required values are present. |
| Health monitor | Confirms that logging continues. |

A Linux coverage review should ask which audit rules are loaded, which record types reach the store, and which fields the analytics expect. These three questions expose most gaps. A daemon that is running is not enough; the rules may record nothing useful.

## How It Works in Practice

Use this workflow for Linux telemetry coverage.

1. List loaded rules: Record the current audit rule set.
2. Choose priority techniques: Select techniques that matter for the host role.
3. Map required channels: Name the audit record types or log fields needed.
4. Add or adjust rules: Configure watches and system call rules in a lab.
5. Run synthetic commands: Perform benign actions that match the behavior.
6. Inspect raw records: Confirm the fields appear as expected.
7. Forward and retain: Send records to a central store with adequate retention.
8. Monitor health: Alert when audit logging stops or rules are removed.

### Synthetic incident example

A fictional company wants to detect credential file access on a Linux server. The relevant analytic requires a file read event and the process that performed it. The analyst lists the loaded audit rules and finds a path watch on `/etc/shadow` but no rule that captures the executable path for the reading process. She adds a rule in the lab, runs a benign read, and inspects the audit records. The executable field is present after the change. The team documents the rule and the record type in the analytic so the configuration can be reproduced on other servers.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Process execution records. Show the executable and arguments for commands run on the host. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use File access records. Show reads and writes of watched paths such as credential files. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Identity change records. Show use of `su`, `sudo`, and account changes. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Network connection records. Show outbound connections when collected by an endpoint agent or audit rules. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Service logs. Show daemon starts and stops from syslog or journald. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Audit health records. Show daemon start, stop, and rule changes. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

Linux detections work best when several record types are joined.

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

Approach 1 is Path watch alerts. Alert when a sensitive file is read by an unexpected process. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Command chain detection. Combine a shell command with a follow-on file or network event. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Privilege change correlation. Link identity change records to later administrative actions. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Rule removal alert. Treat changes to the audit rule set as a security event. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Service anomaly detection. Flag unexpected service starts or stops in syslog. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Documented rule set. Keep audit rules in version control. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Central forwarding. Move records off-host promptly. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Retention planning. Keep records long enough for investigations. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Tamper resistance. Restrict who can stop the audit daemon. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Field validation. Test that analytics fields exist in raw records. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Noise management. Tune rules to balance coverage and volume. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. List audit rules: Print the loaded rules on a lab host.
2. Watch a file: Add a benign path watch and read the file.
3. Group records: Find related audit records that share an event identifier.
4. Inspect a field: Confirm the executable path in a process record.
5. Detect rule removal: Remove a lab rule and verify the health alert.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Add a small audit rule in a lab, trigger it with a benign read, and display the resulting records. This verifies that a required file access field is actually captured.

### Prerequisites and dependencies

A Linux lab host with the audit daemon installed and administrative rights on that lab host. Use a harmless test file. Do not run this on a production system.

### Complete code

The following block is complete. Copy it into a file before you run it.

```bash
# Lab only: watch a harmless test file and read it once.
TEST_FILE="/tmp/attck_audit_sample.txt"
printf 'synthetic data\n' > "$TEST_FILE"

# Add a watch for read and write access.
sudo auditctl -w "$TEST_FILE" -p rw -k lab_sample_watch

# Trigger the rule.
cat "$TEST_FILE" > /dev/null

# Show recent records for the watch key.
sudo ausearch -k lab_sample_watch -ts recent | head -n 20

# Remove the lab rule after the check.
sudo auditctl -D -k lab_sample_watch
```

### How the code works

`auditctl -w` adds a watch on a path, `-p rw` selects read and write access, and `-k` assigns a key for easy search. `ausearch -k` retrieves records with that key. The final `auditctl -D -k` removes the lab rule. A real deployment stores rules in a configuration file and uses change control.

### Execution

Run the block line by line in a lab shell on a host where you have administrative rights. Confirm each step before continuing.

### Expected output format

A set of audit records showing the file path, the key, and the process that accessed it. The exact fields depend on the audit version; treat the output as illustrative until you run it.

### Error handling

`auditctl: command not found` means the package is missing. A permission error means the shell lacks administrative rights. No ausearch output means the watch did not match; check the path and the key.

### Security considerations

This is a deliberate audit configuration change on a lab host. Do not apply it to a production system. The test file contains synthetic data only.

### Limitations

The example watches one file and prints the first twenty lines. It does not validate a complete rule set, and it assumes `sudo` is configured. Audit output format varies across distributions.

### Testing method

Run the block twice and confirm that each run produces new records. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. Linux audit records and system logs provide the process, file, and account evidence needed for many Enterprise analytics. Coverage depends on rules that capture the right fields, not merely on a running daemon. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For process execution records, record the following: Show the executable and arguments for commands run on the host. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For file access records, record the following: Show reads and writes of watched paths such as credential files. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For identity change records, record the following: Show use of `su`, `sudo`, and account changes. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For network connection records, record the following: Show outbound connections when collected by an endpoint agent or audit rules. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For service logs, record the following: Show daemon starts and stops from syslog or journald. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For audit health records, record the following: Show daemon start, stop, and rule changes. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Path watch alerts: Alert when a sensitive file is read by an unexpected process. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Command chain detection: Combine a shell command with a follow-on file or network event. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Privilege change correlation: Link identity change records to later administrative actions. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Rule removal alert: Treat changes to the audit rule set as a security event. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Service anomaly detection: Flag unexpected service starts or stops in syslog. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Audit rules are a design compromise. Watching every file creates unmanageable volume. A threat-model-driven approach watches credential files, configuration directories, and executable paths. Document why each watch exists so that a future reviewer can remove obsolete rules safely.

Audit records are verbose. An analytic engineer often needs a parser that groups records by event identifier and extracts command lines. Without that step, rules become fragile string matches. Field-level parsing is worth the effort because it makes tests repeatable.

Containers change the picture. A container may share the host kernel, but namespace boundaries affect what audit rules can see. A mapping that assumes full host visibility into container processes may overstate coverage.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Documented rule set | A dated record showing: Keep audit rules in version control. |
| Central forwarding | A dated record showing: Move records off-host promptly. |
| Retention planning | A dated record showing: Keep records long enough for investigations. |
| Tamper resistance | A dated record showing: Restrict who can stop the audit daemon. |
| Field validation | A dated record showing: Test that analytics fields exist in raw records. |
| Noise management | A dated record showing: Tune rules to balance coverage and volume. |



Review point 1: watch for Rules decide visibility. A running daemon with no rules records little. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Shell history is weak evidence. It can be edited by the user. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Volume can be high. Broad rules affect performance and storage. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Formats vary by distribution. Parsers must be tested locally. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Containers complicate visibility. Namespaces affect audit scope. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Logs can be tampered with. Forward off-host for integrity. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: Rules decide visibility. A running daemon with no rules records little. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Shell history is weak evidence. It can be edited by the user. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Volume can be high. Broad rules affect performance and storage. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Formats vary by distribution. Parsers must be tested locally. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Containers complicate visibility. Namespaces affect audit scope. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: Logs can be tampered with. Forward off-host for integrity. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[05-Data-Sources-and-Data-Components]] [[14-Execution]] [[26-Endpoint-and-Process-Telemetry]] [[31-Detection-Coverage-and-Gaps]] [[30-Sigma-Detection-Rules]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Linux coverage depends on audit rules and field validation. Configure a focused rule set, test with benign actions, group related records, and forward logs off-host. Do not treat shell history as a security log.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data Components](https://attack.mitre.org/datasources/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Analytics](https://attack.mitre.org/analytics/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.