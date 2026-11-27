---
title: "Persistence"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Beginner
tags:
  - mitre-attack
  - enterprise-tactics
  - persistence
  - TA0003
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Persistence

> [!info]+ Key idea
>
> Persistence is the adversary's effort to survive restarts and continue access. Common mechanisms include autostart entries, scheduled tasks, accounts, and service configuration. Detection compares current configuration with a trusted baseline.

## Introduction

Persistence (TA0003) is the tactic in which the adversary tries to maintain a foothold across reboots, credential changes, and ordinary administrative activity. A one-time foothold is fragile. A persistent mechanism gives the adversary a way back.

This tactic matters because it changes incident scope. If persistence is found, a simple session revocation is not enough. The responder must find every mechanism and remove it, then verify that it does not return. A missed persistence point can undo an otherwise successful response.

This vault organizes Enterprise tactics into fourteen study notes. ATT&CK v20.1 itself publishes fifteen Enterprise tactics. The official v20.1 matrix separates the older Defense Evasion area into two columns named Stealth (TA0005) and Defense Impairment (TA0112). The note at `17-Defense-Evasion.md` covers both columns so that the full official set is studied. Every technique identifier in this note was checked against the official v20.1 STIX release.

## Tactical Objective

The objective is durability. The adversary wants code to run again without a new phish or a new login. Mechanisms include registry run keys, startup folders, cron entries, scheduled tasks, services, new accounts, and modifications to trusted software components. Each mechanism changes configuration, which makes configuration monitoring a strong detection strategy.

A tactic answers the question why an adversary performs an action. It does not name a tool or a command. The same technique can support several tactics, so a single event can appear in more than one column of the matrix. Keep the objective in mind when you triage an alert: the objective explains what the adversary is trying to achieve next.

| Attribute | Description |
| --- | --- |
| Tactic identifier | TA0003, verified in the official v20.1 Enterprise tactics list. |
| Core evidence | Autostart configuration, task definitions, service changes, and account creation. |
| Response impact | Presence of persistence expands containment scope. |

## Techniques and Mechanisms

Persistence techniques are tied to operating system mechanisms. Windows uses registry and service structures. Linux uses startup scripts, cron, and systemd. Cloud environments use roles, functions, and access policies. The behavior is the same: arrange for code or access to reappear.

Representative techniques follow.

Technique 1 is Boot or Logon Autostart Execution (T1547). The adversary adds an entry that runs at login or boot. Windows registry run keys and startup folders are common examples. Monitor changes to these locations and connect them to the binary that will execute. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 2 is Scheduled Task/Job (T1053). The adversary creates a scheduled task or cron entry. Task creation logs and file changes in task directories provide evidence. Compare task definitions with a baseline. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 3 is Create Account (T1136). The adversary adds a local or domain account. Account creation events followed by login activity are a strong chain. Review new accounts against the provisioning process. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 4 is Account Manipulation (T1098). The adversary changes an existing account, for example by adding a credential or changing group membership. Directory audit logs are the primary evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 5 is Server Software Component (T1505). The adversary modifies a web server or other service component to run code on request. File integrity monitoring on service directories is useful. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 6 is Create or Modify System Process (T1543). The adversary creates or changes a service or daemon. Service installation events and configuration diffs reveal the change. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

### Attack progression diagram

```mermaid
flowchart TD
A["Existing foothold"] --> B["Modify autostart location"]
B["Modify autostart location"] --> C["Trigger at reboot or logon"]
C["Trigger at reboot or logon"] --> D["Adversary code runs again"]
E["Configuration baseline"] --> F["Diff engine"]
F["Diff engine"] --> G["Alert on new persistence entry"]
G["Alert on new persistence entry"] --> H["Remove and verify"]
```

The diagram shows why configuration monitoring works. A persistence mechanism changes a place that is normally stable. A baseline diff can find the change even if the payload is new. The final step matters: removal without verification often leaves a second mechanism behind.

### Synthetic incident walkthrough

A fictional company finds a suspicious scheduled task on a Linux server during a routine review. The task runs a script from `/tmp` every hour. The analyst maps it to scheduled task persistence (T1053). The incident responder does not delete the task immediately. First, she captures the task definition, the script contents, and the file timestamps. Then she searches other servers for the same task name. Two more hosts are found. The response removes all three and adds a detection that alerts whenever a scheduled job references a temporary path.

## Telemetry

Detection of this tactic depends on several evidence sources. In v20.1, data sources are deprecated in favor of data components referenced by analytics. The names below describe the kind of evidence to collect, not a product.

Prioritize these evidence sources.

Source 1 is Autostart configuration. Registry run keys, startup folders, systemd units, and launch agents. Compare with a known-good snapshot. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 2 is Scheduled job records. Task creation and modification events, plus the command executed by the job. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 3 is Service and daemon configuration. Service installation events and changes to service binaries or parameters. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 4 is Account and group changes. Directory audit events for creation, group membership, and credential changes. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 5 is File integrity monitoring. Hashes of binaries and scripts in sensitive directories over time. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 6 is Process execution after reboot. A new process that starts consistently after boot may reveal a hidden mechanism. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

## Detection

Detection approaches for this tactic include the following.

Approach 1 is Configuration diffing. Compare autostart locations with a signed baseline and alert on new entries. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 2 is Temporary path checks. Flag scheduled jobs or services that reference writable temporary directories. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 3 is Account lifecycle correlation. Require a change ticket for new accounts and alert when none exists. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 4 is Restart simulation. Reboot a lab host and observe which new processes appear. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 5 is Cross-host search. Search the estate for the same persistence artifact found on one host. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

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

Measure 1 is Baseline and monitor. Maintain a signed record of approved autostart entries and services. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 2 is Restrict write access. Limit who can change service definitions and startup folders. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 3 is Privileged account control. Reduce the number of accounts able to create services or accounts. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 4 is Application control. Block execution from user-writable paths. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 5 is Regular review. Schedule a recurring review of accounts and scheduled jobs. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 6 is Response playbook. Define how to capture, remove, and verify persistence during an incident. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

## Related Techniques

Persistence follows initial access and execution and often supports privilege escalation. A scheduled task created for persistence also provides execution (T1053). A new account may later be used for valid account access (T1078). A web shell placed for persistence may support command and control (T1102). Finding persistence should trigger a search for the techniques that created it and for the access it enables.

| Related tactic | Why the link matters |
| --- | --- |
| Privilege Escalation | A service or task may run with higher privileges than the original foothold. |
| Defense Evasion | Persistence in trusted components can blend into normal startup behavior. |
| Lateral Movement | Accounts created for persistence may be used on other systems. |
| Incident Response | Persistence determines whether containment is complete. |

## Defensive Exercises

1. Snapshot a baseline: Record autostart entries on a lab host and compare after a benign change.
2. Create a test task: Add a benign scheduled task and confirm the detection fires.
3. Audit new accounts: List accounts created in a test window and verify each against a ticket.
4. Find a temporary path job: Locate a job referencing a writable path and decide whether to alert.
5. Verify removal: Remove a test persistence item and confirm it does not return after reboot.

All exercises use a local lab and synthetic data. Record your observations in a table with columns for technique, data component, detection result, and tuning action.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

List active Enterprise techniques for the Persistence (TA0003) tactic from a local ATT&CK v20.1 STIX bundle. This supports a tactic-scoped coverage review.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack-20.1.json` file in the same folder. No third-party package is needed. Use a lab folder and a normal user account.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

PHASE = "persistence"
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



Write one sentence that names the behavior and the reason it matters. Persistence is the adversary's effort to survive restarts and continue access. Common mechanisms include autostart entries, scheduled tasks, accounts, and service configuration. Detection compares current configuration with a trusted baseline. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For autostart configuration, record the following: Registry run keys, startup folders, systemd units, and launch agents. Compare with a known-good snapshot. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For scheduled job records, record the following: Task creation and modification events, plus the command executed by the job. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For service and daemon configuration, record the following: Service installation events and changes to service binaries or parameters. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For account and group changes, record the following: Directory audit events for creation, group membership, and credential changes. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For file integrity monitoring, record the following: Hashes of binaries and scripts in sensitive directories over time. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For process execution after reboot, record the following: A new process that starts consistently after boot may reveal a hidden mechanism. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Configuration diffing: Compare autostart locations with a signed baseline and alert on new entries. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Temporary path checks: Flag scheduled jobs or services that reference writable temporary directories. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Account lifecycle correlation: Require a change ticket for new accounts and alert when none exists. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Restart simulation: Reboot a lab host and observe which new processes appear. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Cross-host search: Search the estate for the same persistence artifact found on one host. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Persistence detection is a configuration management problem as much as a threat detection problem. Organizations that already track configuration drift have a head start. The security team can reuse the same diff data and add context about which changes are expected. This reduces the need for a separate and duplicate monitoring system.

Adversaries often create more than one persistence mechanism. Removal that finds only the first leaves the intrusion intact. A response playbook should require a sweep across all relevant mechanisms on the host and across the estate before the host is declared clean.

Cloud persistence differs from host persistence. Roles, access policies, and serverless functions can provide durable access without an autostart entry. A mapping that covers only operating systems will miss these cases.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Baseline and monitor | A dated record showing: Maintain a signed record of approved autostart entries and services. |
| Restrict write access | A dated record showing: Limit who can change service definitions and startup folders. |
| Privileged account control | A dated record showing: Reduce the number of accounts able to create services or accounts. |
| Application control | A dated record showing: Block execution from user-writable paths. |
| Regular review | A dated record showing: Schedule a recurring review of accounts and scheduled jobs. |
| Response playbook | A dated record showing: Define how to capture, remove, and verify persistence during an incident. |



Review point 1: watch for Legitimate software changes configuration. Baselines must be updated through change management. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Some persistence is fileless. Registry-less mechanisms may need memory or API telemetry. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Cloud mechanisms differ. Identity and control plane records are required. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Containers are ephemeral. Persistence may be baked into an image instead. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for A missed item returns. Verification after removal is essential. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Baseline drift can hide attacks. An outdated baseline makes malicious changes look normal. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Common mistakes follow.

Limit 1: Legitimate software changes configuration. Baselines must be updated through change management. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 2: Some persistence is fileless. Registry-less mechanisms may need memory or API telemetry. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 3: Cloud mechanisms differ. Identity and control plane records are required. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 4: Containers are ephemeral. Persistence may be baked into an image instead. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 5: A missed item returns. Verification after removal is essential. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 6: Baseline drift can hide attacks. An outdated baseline makes malicious changes look normal. State the limit in the detection documentation so that a future reader does not over-claim.

> [!warning]+ Coverage is not security
>
> A mapped tactic does not mean the environment is safe. ATT&CK describes behavior, not risk, and it is not a complete framework. A coverage report proves only that a technique was considered. Validate controls, test telemetry, and review incidents before you claim protection.

## Relationship to Other Notes

Related notes in this domain: [[13-Initial-Access]] [[14-Execution]] [[16-Privilege-Escalation]] [[26-Endpoint-and-Process-Telemetry]] [[31-Detection-Coverage-and-Gaps]].

External domains are referenced by path text, for example `05-Linux-and-Ethical-Hacking-Tools/` for command examples and `10-Malware-Analysis/` for sample behavior. Do not duplicate those explanations here.

## Summary

Persistence makes a foothold durable. Monitor stable configuration locations, correlate changes with approved work, and verify removal across the estate. A missed mechanism can reopen an incident after containment.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Mitigations](https://attack.mitre.org/mitigations/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.