---
title: "Lateral Movement"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - enterprise-tactics
  - lateral-movement
  - TA0008
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Lateral Movement

> [!info]+ Key idea
>
> Lateral movement is the adversary's effort to move from one system to another. Remote services, stolen credentials, and exploitation of remote flaws are common paths. Detection correlates authentication events with endpoint activity on the destination.

## Introduction

Lateral movement (TA0008) is the tactic in which the adversary moves through the environment. The adversary uses one compromised system as a stepping stone to reach another. Movement may use legitimate remote access, stolen authentication material, or a vulnerable service.

This tactic matters because it is how a small foothold becomes a broad compromise. A single workstation may not hold valuable data, but a path to a file server, domain controller, or cloud management host does. Each movement step creates evidence on both the source and destination systems.

This vault organizes Enterprise tactics into fourteen study notes. ATT&CK v20.1 itself publishes fifteen Enterprise tactics. The official v20.1 matrix separates the older Defense Evasion area into two columns named Stealth (TA0005) and Defense Impairment (TA0112). The note at `17-Defense-Evasion.md` covers both columns so that the full official set is studied. Every technique identifier in this note was checked against the official v20.1 STIX release.

## Tactical Objective

The objective is reach. The adversary wants access to additional systems that support credential access, collection, or impact. Defenders should ask two questions at each step: which account was used, and what happened on the destination immediately after the connection.

A tactic answers the question why an adversary performs an action. It does not name a tool or a command. The same technique can support several tactics, so a single event can appear in more than one column of the matrix. Keep the objective in mind when you triage an alert: the objective explains what the adversary is trying to achieve next.

| Attribute | Description |
| --- | --- |
| Tactic identifier | TA0008, verified in the official v20.1 Enterprise tactics list. |
| Core evidence | Remote authentication, session creation, and destination process activity. |
| Key correlation | Source identity plus destination behavior. |

## Techniques and Mechanisms

Lateral movement techniques divide into legitimate remote services, alternate authentication material, and exploitation. Legitimate services are hard to block because administrators need them. Exploitation is less common but more severe when it succeeds.

Representative techniques follow.

Technique 1 is Remote Services (T1021). The adversary uses protocols such as SMB, RDP, SSH, or WinRM to reach another host. Authentication logs and destination process creation are the primary evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 2 is Exploitation of Remote Services (T1210). The adversary exploits a vulnerable service on another host. Patch status, service crashes, and unusual child processes on the destination are signals. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 3 is Use Alternate Authentication Material (T1550). The adversary uses a ticket, token, or hash instead of a password. Identity logs and token use from unexpected hosts are the main evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 4 is Remote Service Session Hijacking (T1563). The adversary takes over an existing session. Session identifiers, connection records, and unusual input patterns can indicate hijacking. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 5 is Lateral Tool Transfer (T1570). The adversary copies tools to the next host. File creation events near the time of a remote login are useful evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 6 is Internal Spearphishing (T1534). The adversary sends messages from a compromised internal account to other staff. Mail logs and user reports provide evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

### Attack progression diagram

```mermaid
flowchart TD
A["Compromised source host"] --> B["Remote authentication"]
B["Remote authentication"] --> C["Destination session established"]
C["Destination session established"] --> D["Tool transferred or process started"]
D["Tool transferred or process started"] --> E["Further objective on destination"]
F["Auth and endpoint logs"] --> G["Correlation rule"]
G["Correlation rule"] --> H["First-time pair alert"]
```

The diagram shows why correlation matters. A remote login by itself may be normal. A tool arriving on the destination soon after the login is much more suspicious. The detection path at the bottom compares the source-destination pair with a baseline.

### Synthetic incident walkthrough

A fictional company detects a first-time SSH connection from a developer workstation to a production server. Within two minutes, a new file appears in a temporary directory on the server and a shell process starts. The events map to remote services (T1021) and lateral tool transfer (T1570). The team isolates the workstation and the server, then checks whether the same account connected to other hosts. The detection succeeded because it combined identity, network, and endpoint data instead of treating the SSH login as routine.

## Telemetry

Detection of this tactic depends on several evidence sources. In v20.1, data sources are deprecated in favor of data components referenced by analytics. The names below describe the kind of evidence to collect, not a product.

Prioritize these evidence sources.

Source 1 is Authentication logs. Show which account connected from which source to which destination. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 2 is Remote session records. Show RDP, SSH, or WinRM session creation and duration. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 3 is Destination process telemetry. Shows what ran on the target after the connection. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 4 is File creation on destination. Shows tool transfer and staging. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 5 is Network flow records. Show internal connection patterns and first-time pairs. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 6 is Identity and ticket logs. Show use of alternate authentication material. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

## Detection

Detection approaches for this tactic include the following.

Approach 1 is First-time pair alert. Flag a source account connecting to a destination it has never used. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 2 is Login-to-process chain. Require a suspicious destination process within a short window after login. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 3 is Tool transfer detection. Alert on new executable files created shortly after a remote session starts. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 4 is Admin account review. Review remote use of privileged accounts outside approved hosts. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 5 is Cross-host artifact search. Search for a tool hash found on one host across the estate. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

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

Measure 1 is Network segmentation. Limit which hosts can reach administrative services. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 2 is Privileged account separation. Use distinct accounts for administrative access. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 3 is Host firewall rules. Restrict remote access to approved management hosts. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 4 is Patch management. Close vulnerabilities in remote services. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 5 is Credential protection. Reduce reuse of local administrator passwords. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 6 is Session monitoring. Record and review privileged remote sessions. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

## Related Techniques

Lateral movement follows discovery and enables collection, exfiltration, and impact. It often relies on credentials obtained through credential access. Each movement step may also create persistence on the destination. A responder who finds lateral movement must determine the full set of destinations, not only the one that alerted.

| Related tactic | Why the link matters |
| --- | --- |
| Discovery | Enumerated hosts become movement targets. |
| Credential Access | Stolen credentials and tickets enable movement. |
| Collection | Reached systems hold data to collect. |
| Persistence | A moved-to host may receive a new persistence mechanism. |

## Defensive Exercises

1. Trace a connection: In a lab, connect from one host to another and identify both log records.
2. Build a pair baseline: List source-destination pairs seen in a week of logs.
3. Detect a tool copy: Copy a benign script to a lab host and verify the file event.
4. Test alternate material: Use a synthetic ticket in a lab and check identity logs.
5. Scope an incident: Given three alerts, list all destination hosts to investigate.

All exercises use a local lab and synthetic data. Record your observations in a table with columns for technique, data component, detection result, and tuning action.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

List active Enterprise techniques for the Lateral Movement (TA0008) tactic from a local ATT&CK v20.1 STIX bundle. This supports a tactic-scoped coverage review.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack-20.1.json` file in the same folder. No third-party package is needed. Use a lab folder and a normal user account.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

PHASE = "lateral-movement"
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



Write one sentence that names the behavior and the reason it matters. Lateral movement is the adversary's effort to move from one system to another. Remote services, stolen credentials, and exploitation of remote flaws are common paths. Detection correlates authentication events with endpoint activity on the destination. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For authentication logs, record the following: Show which account connected from which source to which destination. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For remote session records, record the following: Show RDP, SSH, or WinRM session creation and duration. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For destination process telemetry, record the following: Shows what ran on the target after the connection. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For file creation on destination, record the following: Shows tool transfer and staging. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For network flow records, record the following: Show internal connection patterns and first-time pairs. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For identity and ticket logs, record the following: Show use of alternate authentication material. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. First-time pair alert: Flag a source account connecting to a destination it has never used. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Login-to-process chain: Require a suspicious destination process within a short window after login. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Tool transfer detection: Alert on new executable files created shortly after a remote session starts. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Admin account review: Review remote use of privileged accounts outside approved hosts. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Cross-host artifact search: Search for a tool hash found on one host across the estate. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Source and destination telemetry must be joined. A log store that contains only authentication events can show that a connection happened but not what occurred afterward. A store that contains only endpoint events may miss the identity context. A reliable detection joins both views on account, host, and time.

Legitimate administration produces the same remote connections as an adversary. The difference lies in the account, the source host, the timing, and the follow-on actions. Local baselines make those differences measurable. A global rule that blocks all remote access will fail in most organizations.

Cloud environments have their own movement paths. Assuming a role, using a service account, or accessing a management API can move an adversary between resources. Identity and control plane logs must be included in the lateral movement model.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Network segmentation | A dated record showing: Limit which hosts can reach administrative services. |
| Privileged account separation | A dated record showing: Use distinct accounts for administrative access. |
| Host firewall rules | A dated record showing: Restrict remote access to approved management hosts. |
| Patch management | A dated record showing: Close vulnerabilities in remote services. |
| Credential protection | A dated record showing: Reduce reuse of local administrator passwords. |
| Session monitoring | A dated record showing: Record and review privileged remote sessions. |



Review point 1: watch for Remote access is normal. Baselines are required to avoid false positives. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for A destination may lack telemetry. Some hosts do not run an endpoint agent. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Credentials can be reused. One stolen account may reach many hosts. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Encrypted traffic hides content. Flow metadata may be all that is available. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Cloud movement differs. Identity logs replace host logs in many cases. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for An alert shows one hop. The full path requires additional investigation. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Common mistakes follow.

Limit 1: Remote access is normal. Baselines are required to avoid false positives. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 2: A destination may lack telemetry. Some hosts do not run an endpoint agent. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 3: Credentials can be reused. One stolen account may reach many hosts. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 4: Encrypted traffic hides content. Flow metadata may be all that is available. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 5: Cloud movement differs. Identity logs replace host logs in many cases. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 6: An alert shows one hop. The full path requires additional investigation. State the limit in the detection documentation so that a future reader does not over-claim.

> [!warning]+ Coverage is not security
>
> A mapped tactic does not mean the environment is safe. ATT&CK describes behavior, not risk, and it is not a complete framework. A coverage report proves only that a technique was considered. Validate controls, test telemetry, and review incidents before you claim protection.

## Relationship to Other Notes

Related notes in this domain: [[16-Privilege-Escalation]] [[18-Credential-Access]] [[19-Discovery]] [[21-Collection]] [[29-Network-and-DNS-Telemetry]].

External domains are referenced by path text, for example `05-Linux-and-Ethical-Hacking-Tools/` for command examples and `10-Malware-Analysis/` for sample behavior. Do not duplicate those explanations here.

## Summary

Lateral movement is how a foothold expands. Correlate remote authentication with destination behavior, baseline normal source-destination pairs, and include cloud identity paths. Scope every alert to all hosts the account reached.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Mitigations](https://attack.mitre.org/mitigations/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.