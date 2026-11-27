---
title: "Privilege Escalation"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - enterprise-tactics
  - privilege-escalation
  - TA0004
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Privilege Escalation

> [!info]+ Key idea
>
> Privilege escalation is the adversary's move from lower to higher permission. Techniques exploit flaws, manipulate tokens, or abuse elevation mechanisms. Detection focuses on privilege changes, unusual parent processes, and sensitive object access.

## Introduction

Privilege escalation (TA0004) is the tactic in which the adversary gains higher-level permissions. A user-level foothold may be enough to read documents, but administrative rights are needed to disable tools, dump credentials, or move widely.

This tactic matters because it marks a step change in an incident. After escalation, the adversary can change the security controls that would have detected them. An alert that shows privilege escalation should raise the priority of the incident and trigger a review of what the elevated account did.

This vault organizes Enterprise tactics into fourteen study notes. ATT&CK v20.1 itself publishes fifteen Enterprise tactics. The official v20.1 matrix separates the older Defense Evasion area into two columns named Stealth (TA0005) and Defense Impairment (TA0112). The note at `17-Defense-Evasion.md` covers both columns so that the full official set is studied. Every technique identifier in this note was checked against the official v20.1 STIX release.

## Tactical Objective

The objective is authority. The adversary may exploit a vulnerable driver or service, steal an access token, abuse a scheduling mechanism that runs as SYSTEM, or add an account to a privileged group. Each path produces evidence: a process with an unexpected integrity level, a token manipulation event, or a membership change in a sensitive group.

A tactic answers the question why an adversary performs an action. It does not name a tool or a command. The same technique can support several tactics, so a single event can appear in more than one column of the matrix. Keep the objective in mind when you triage an alert: the objective explains what the adversary is trying to achieve next.

| Attribute | Description |
| --- | --- |
| Tactic identifier | TA0004, verified in the official v20.1 Enterprise tactics list. |
| Core evidence | Privilege changes, token events, process integrity level, and group membership. |
| Risk change | Control tampering becomes possible after escalation. |

## Techniques and Mechanisms

Privilege escalation techniques fall into three groups. Some exploit a software flaw. Some reuse credentials or tokens that already have higher privilege. Some abuse legitimate elevation mechanisms. The detection approach differs for each group.

Representative techniques follow.

Technique 1 is Exploitation for Privilege Escalation (T1068). The adversary exploits a flaw in a local component to increase privileges. A crash or an unusual child process from a privileged parent may be visible. Patch status is a key preventive control. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 2 is Access Token Manipulation (T1134). The adversary changes or impersonates an access token on Windows. Security logs that record token events and process integrity changes are important evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 3 is Abuse Elevation Control Mechanism (T1548). The adversary bypasses a control such as User Account Control or sudo. Command line patterns and changes to elevation configuration are useful signals. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 4 is Escape to Host (T1611). In a container, the adversary breaks out to the host. Container audit events, privileged container creation, and host process changes are evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 5 is Process Injection (T1055). The adversary injects code into a process with higher privilege. Module load and memory telemetry are required to see this reliably. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 6 is Account Manipulation (T1098). The adversary adds a credential or group membership to an account. Directory audit logs show the change and should be correlated with the account's later use. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

### Attack progression diagram

```mermaid
flowchart TD
A["User-level foothold"] --> B["Exploit or token technique"]
B["Exploit or token technique"] --> C["Higher integrity process"]
C["Higher integrity process"] --> D["Sensitive action becomes possible"]
E["Privilege change telemetry"] --> F["Detection strategy"]
F["Detection strategy"] --> G["Elevated-process alert"]
G["Elevated-process alert"] --> H["Incident priority raised"]
```

The diagram shows the transition from limited access to elevated capability. Detection relies on events that describe the transition rather than on the later harmful action. Catching the transition early gives a responder a chance to contain before security tools are disabled.

### Synthetic incident walkthrough

A fictional company alerts when a user-level process starts a command shell with SYSTEM integrity on a Windows server. The process tree shows a printing subsystem as the parent. The analyst maps the event to exploitation for privilege escalation (T1068) and checks the patch level of the printer component. The host is isolated before further action. The team then adds a detection for privileged child processes from service contexts and verifies the patch across the same server group.

## Telemetry

Detection of this tactic depends on several evidence sources. In v20.1, data sources are deprecated in favor of data components referenced by analytics. The names below describe the kind of evidence to collect, not a product.

Prioritize these evidence sources.

Source 1 is Security and audit logs. Windows security events and Linux audit records show account and privilege changes. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 2 is Process integrity and token data. Shows a process running with higher privilege than its parent or user context. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 3 is Group membership events. Shows additions to administrative groups and role changes in cloud identity. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 4 is Module and memory telemetry. Shows injection into a higher-privileged process. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 5 is Patch and vulnerability records. Show whether a known escalation flaw was present on the host. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 6 is Container audit records. Show creation of privileged pods or unexpected host mounts. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

## Detection

Detection approaches for this tactic include the following.

Approach 1 is Unexpected privileged child. Alert when a privileged service starts an interactive shell or scripting interpreter. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 2 is Integrity level change. Compare the integrity level of a process with its parent and user session. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 3 is Sensitive group correlation. Alert when a group change is followed by use of the newly granted privilege. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 4 is Exploit-related crash. Correlate application crashes with a subsequent privilege change on the same host. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 5 is Container privilege checks. Flag containers created with host mounts or elevated settings outside approved patterns. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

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

Use the workflow after every change to a sensor or a log pipeline. A detection that worked last quarter may fail after an operating system upgrade or a new cloud account.

## Mitigations

Defensive measures for this tactic follow.

Measure 1 is Patch management. Close known local escalation flaws quickly. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 2 is Least privilege. Reduce the number of accounts and services with elevated rights. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 3 is User Account Control and sudo policy. Configure elevation controls and log their use. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 4 is Driver and extension control. Restrict which drivers and kernel modules may load. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 5 is Container isolation. Avoid privileged containers and restrict host mounts. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 6 is Privileged session monitoring. Record and review sessions that use elevated credentials. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

## Related Techniques

Privilege escalation usually follows execution and precedes defense evasion or credential access. An elevated process can disable tools (T1685), dump credentials (T1003), or move laterally (T1021). It can also create persistence (T1543) that survives a reboot. An incident that includes escalation should be treated as a broader compromise until the elevated activity is explained.

| Related tactic | Why the link matters |
| --- | --- |
| Defense Evasion | Higher privilege allows security tools to be disabled. |
| Credential Access | Many credential techniques require elevated memory access. |
| Persistence | Elevated rights allow services and accounts to be created. |
| Lateral Movement | Administrative credentials are often the ticket to other hosts. |

## Defensive Exercises

1. Inspect a process tree: Find a privileged process with an unusual parent in a lab log set.
2. Review group changes: List administrative group additions in a week and verify each.
3. Check patch state: Confirm whether a known local escalation flaw is present on a test host.
4. Test container settings: Create a benign container with a host mount and confirm the alert.
5. Write a chain rule: Combine a privilege change with a sensitive follow-on action.

All exercises use a local lab and synthetic data. Record your observations in a table with columns for technique, data component, detection result, and tuning action.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

List active Enterprise techniques for the Privilege Escalation (TA0004) tactic from a local ATT&CK v20.1 STIX bundle. This supports a tactic-scoped coverage review.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack-20.1.json` file in the same folder. No third-party package is needed. Use a lab folder and a normal user account.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

PHASE = "privilege-escalation"
bundle = json.loads(Path("enterprise-attack-20.1.json").read_text(encoding="utf-8"))
rows = []
for obj in bundle["objects"]:
    if obj.get("type") != "attack-pattern":
        continue
    if obj.get("revoked") or obj.get("x_mitre_deprecated"):
        continue
    phases = [p.get("phase_name") for p in obj.get("kill_chain_phases", [])
              if p.get("kill_chain_name") == "mitre-attack"]
    if PHASE not in phases:
        continue
    tid = next((r.get("external_id") for r in obj.get("external_references", [])
                if r.get("source_name") == "mitre-attack"), None)
    if tid:
        rows.append((tid, obj["name"]))

for tid, name in sorted(rows)[:12]:
    print(f"{tid}\t{name}")
print(f"shown: {min(len(rows), 12)} of {len(rows)}")
```

### How the code works

The script filters the bundle for active technique objects, then keeps only those whose kill chain phases include the chosen short name. The public identifier comes from the MITRE external reference. Sorting makes the output stable. The final line shows how many techniques the tactic contains in that file; quote it only with the version named.

### Execution

Save the code as `list_''' + short.replace('-','_') + '''.py`, place the official JSON file beside it, and run `python list_''' + short.replace('-','_') + '''.py`.

### Expected output format

Tab-separated technique identifiers and names, followed by a count line. The exact rows depend on the release file you used.

### Error handling

FileNotFoundError means the bundle is not in the working folder. JSONDecodeError means the download is incomplete. An empty list means the phase name does not match any technique; check the spelling against the official tactic page.

### Security considerations

The script reads a public local file and prints public metadata. It performs no network operations and stores no credentials.

### Limitations

The script includes sub-techniques in the count and shows only the first twelve rows. It does not filter by platform or associate techniques with detection strategies.

### Testing method

Change PHASE to a nonsense value and confirm the script prints zero rows. Then restore the real value and confirm rows appear. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. Privilege escalation is the adversary's move from lower to higher permission. Techniques exploit flaws, manipulate tokens, or abuse elevation mechanisms. Detection focuses on privilege changes, unusual parent processes, and sensitive object access. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For security and audit logs, record the following: Windows security events and Linux audit records show account and privilege changes. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For process integrity and token data, record the following: Shows a process running with higher privilege than its parent or user context. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For group membership events, record the following: Shows additions to administrative groups and role changes in cloud identity. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For module and memory telemetry, record the following: Shows injection into a higher-privileged process. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For patch and vulnerability records, record the following: Show whether a known escalation flaw was present on the host. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For container audit records, record the following: Show creation of privileged pods or unexpected host mounts. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Unexpected privileged child: Alert when a privileged service starts an interactive shell or scripting interpreter. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Integrity level change: Compare the integrity level of a process with its parent and user session. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Sensitive group correlation: Alert when a group change is followed by use of the newly granted privilege. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Exploit-related crash: Correlate application crashes with a subsequent privilege change on the same host. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Container privilege checks: Flag containers created with host mounts or elevated settings outside approved patterns. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Escalation is often quiet. No malware file may appear. The evidence is a changed privilege context. A program that only detects malicious files will miss it. Endpoint products that expose token and integrity data are needed for strong coverage.

Some escalation is ordinary administration. An operator may legitimately use sudo or an elevated shell. The detection problem is to distinguish approved elevation from unusual elevation. Context such as the parent process, the user, the host role, and the change ticket provides that distinction.

Cloud escalation does not always involve a process on a host. Changing a role binding or adding a principal to a privileged group can increase authority. Identity logs are as important as endpoint logs for this tactic.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Patch management | A dated record showing: Close known local escalation flaws quickly. |
| Least privilege | A dated record showing: Reduce the number of accounts and services with elevated rights. |
| User Account Control and sudo policy | A dated record showing: Configure elevation controls and log their use. |
| Driver and extension control | A dated record showing: Restrict which drivers and kernel modules may load. |
| Container isolation | A dated record showing: Avoid privileged containers and restrict host mounts. |
| Privileged session monitoring | A dated record showing: Record and review sessions that use elevated credentials. |



Review point 1: watch for Not every privilege change is malicious. Approved administration must be excluded explicitly. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Some exploits leave little telemetry. Kernel-level activity may be hard to observe. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Tokens are short-lived. Delayed logging can lose the evidence. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Cloud and host paths differ. One detection cannot cover both. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Local admin is not domain admin. Scope the impact of each escalation carefully. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Escalation may happen after evasion. Earlier control tampering can hide the event. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Common mistakes follow.

Limit 1: Not every privilege change is malicious. Approved administration must be excluded explicitly. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 2: Some exploits leave little telemetry. Kernel-level activity may be hard to observe. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 3: Tokens are short-lived. Delayed logging can lose the evidence. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 4: Cloud and host paths differ. One detection cannot cover both. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 5: Local admin is not domain admin. Scope the impact of each escalation carefully. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 6: Escalation may happen after evasion. Earlier control tampering can hide the event. State the limit in the detection documentation so that a future reader does not over-claim.

> [!warning]+ Coverage is not security
>
> A mapped tactic does not mean the environment is safe. ATT&CK describes behavior, not risk, and it is not a complete framework. A coverage report proves only that a technique was considered. Validate controls, test telemetry, and review incidents before you claim protection.

## Relationship to Other Notes

Related notes in this domain: [[14-Execution]] [[15-Persistence]] [[17-Defense-Evasion]] [[18-Credential-Access]] [[27-Windows-Event-Logs-and-Sysmon]].

External domains are referenced by path text, for example `05-Linux-and-Ethical-Hacking-Tools/` for command examples and `10-Malware-Analysis/` for sample behavior. Do not duplicate those explanations here.

## Summary

Privilege escalation changes the risk of an incident. Monitor transitions in privilege context, correlate them with follow-on actions, and raise response priority when a transition is unexplained. Combine endpoint and identity telemetry for complete coverage.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Analytics](https://attack.mitre.org/analytics/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.