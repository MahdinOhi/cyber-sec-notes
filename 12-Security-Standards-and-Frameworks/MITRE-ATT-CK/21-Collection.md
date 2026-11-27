---
title: "Collection"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Beginner
tags:
  - mitre-attack
  - enterprise-tactics
  - collection
  - TA0009
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Collection

> [!info]+ Key idea
>
> Collection is the adversary's effort to gather data of interest. Files, email, screenshots, and repositories are common targets. Detection looks for staging behavior: many reads, new archives, and unusual access to data stores.

## Introduction

Collection (TA0009) is the tactic in which the adversary gathers data that supports the goal of the operation. The data may be documents, email messages, databases, screenshots, or configuration repositories.

This tactic matters because it is the bridge between access and theft. An adversary may explore many systems before choosing what to take. Collection activity often produces a staging step where data is copied into one location, which is a useful detection opportunity.

This vault organizes Enterprise tactics into fourteen study notes. ATT&CK v20.1 itself publishes fifteen Enterprise tactics. The official v20.1 matrix separates the older Defense Evasion area into two columns named Stealth (TA0005) and Defense Impairment (TA0112). The note at `17-Defense-Evasion.md` covers both columns so that the full official set is studied. Every technique identifier in this note was checked against the official v20.1 STIX release.

## Tactical Objective

The objective is data. The adversary wants material that can be used for extortion, sale, intelligence, or further access. Collection can be manual, where an adversary browses files, or automated, where a script gathers many files quickly.

A tactic answers the question why an adversary performs an action. It does not name a tool or a command. The same technique can support several tactics, so a single event can appear in more than one column of the matrix. Keep the objective in mind when you triage an alert: the objective explains what the adversary is trying to achieve next.

| Attribute | Description |
| --- | --- |
| Tactic identifier | TA0009, verified in the official v20.1 Enterprise tactics list. |
| Core evidence | File access, archive creation, and repository reads. |
| Key signal | Staging of many files into one location. |

## Techniques and Mechanisms

Collection techniques differ by where data comes from. Local files, network shares, email, and cloud storage each have different log sources. The common pattern is access followed by consolidation.

Representative techniques follow.

Technique 1 is Data from Local System (T1005). The adversary reads files from the compromised host. File access events and unusual processes reading many documents are the main evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 2 is Data from Network Shared Drive (T1039). The adversary collects from shared folders. Share access logs and first-time access to a share are useful signals. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 3 is Screen Capture (T1113). The adversary takes screenshots to see sensitive information displayed on a screen. EDR telemetry and unusual use of capture APIs can reveal it. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 4 is Email Collection (T1114). The adversary reads mailboxes or exported mail stores. Mail audit logs show unusual access to another user's mailbox. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 5 is Automated Collection (T1119). The adversary runs a script that gathers many files quickly. Bursts of file reads by one process are a strong signal. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 6 is Archive Collected Data (T1560). The adversary compresses or encrypts collected files before staging. New archive files in temporary paths are useful evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

### Attack progression diagram

```mermaid
flowchart TD
A["Access to a system"] --> B["Locate interesting data"]
B["Locate interesting data"] --> C["Read many files"]
C["Read many files"] --> D["Stage in one directory"]
D["Stage in one directory"] --> E["Create archive"]
E["Create archive"] --> F["Ready for exfiltration"]
G["File and archive telemetry"] --> H["Behavior-chain alert"]
```

The diagram shows the collection pipeline. Each step leaves evidence. The most reliable detection uses the chain because a single file read is common. A burst of reads followed by archive creation in a temporary path is much less common.

### Synthetic incident walkthrough

A fictional company detects a process that reads hundreds of documents on a file server within two minutes and then writes a single archive file. The events map to automated collection (T1119) and archive collected data (T1560). The analyst checks the account and finds it is a service account that normally reads only one folder. The response isolates the host and reviews the archive contents from a preserved copy. The team adds a rule that requires both a read burst and archive creation from the same process.

## Telemetry

Detection of this tactic depends on several evidence sources. In v20.1, data sources are deprecated in favor of data components referenced by analytics. The names below describe the kind of evidence to collect, not a product.

Prioritize these evidence sources.

Source 1 is File access events. Show which process read which files and when. Essential for local and share collection. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 2 is File creation events. Show new archives and staged files, especially in temporary directories. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 3 is Share access logs. Show reads from network shares and first-time access by an account. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 4 is Mail audit logs. Show mailbox access, exports, and forwarding rules. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 5 is Endpoint capture telemetry. Shows use of screen capture and clipboard APIs. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 6 is Cloud storage audit. Shows object listing and download activity in hosted storage. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

## Detection

Detection approaches for this tactic include the following.

Approach 1 is Read burst detection. Alert when one process reads an unusually large number of files in a short window. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 2 is Archive-in-temporary-path. Flag archive creation in writable temporary directories. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 3 is Mailbox access review. Alert when an account opens another user's mailbox at scale. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 4 is First-time share access. Combine first access to a share with a high volume of reads. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 5 is Process correlation. Require the same process for reading and archiving to reduce false positives. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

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

Measure 1 is Data minimization. Keep less sensitive data in easily reachable locations. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 2 is Access control. Limit which accounts can read high-value repositories. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 3 is File integrity and access logging. Record reads and writes on important data stores. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 4 is Data loss prevention. Make large transfers and archives visible or blocked. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 5 is Mailbox access policy. Restrict and review delegated mailbox access. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 6 is Staging detection playbook. Define how to preserve and analyze a staged archive. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

## Related Techniques

Collection follows discovery and lateral movement, and it precedes exfiltration. Discovered shares become collection targets. Collected data may be staged and then sent out through a command and control channel (T1041) or a web service (T1567). A collection alert should trigger a review of outbound activity from the same host and account.

| Related tactic | Why the link matters |
| --- | --- |
| Discovery | Enumerated shares and repositories become targets. |
| Lateral Movement | Movement brings the adversary to new data stores. |
| Exfiltration | Staged data is the input to exfiltration. |
| Impact | Collected data may be used for extortion. |

## Defensive Exercises

1. Count file reads: Measure normal read volumes for a lab process.
2. Create a test archive: Archive a benign folder and verify the file event.
3. Check mailbox logs: Identify a delegated mailbox access in a synthetic log set.
4. Build a chain rule: Require read burst plus archive creation in one analytic.
5. Preserve evidence: Copy a staged archive to a safe location for review.

All exercises use a local lab and synthetic data. Record your observations in a table with columns for technique, data component, detection result, and tuning action.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

List active Enterprise techniques for the Collection (TA0009) tactic from a local ATT&CK v20.1 STIX bundle. This supports a tactic-scoped coverage review.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack-20.1.json` file in the same folder. No third-party package is needed. Use a lab folder and a normal user account.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

PHASE = "collection"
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



Write one sentence that names the behavior and the reason it matters. Collection is the adversary's effort to gather data of interest. Files, email, screenshots, and repositories are common targets. Detection looks for staging behavior: many reads, new archives, and unusual access to data stores. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For file access events, record the following: Show which process read which files and when. Essential for local and share collection. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For file creation events, record the following: Show new archives and staged files, especially in temporary directories. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For share access logs, record the following: Show reads from network shares and first-time access by an account. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For mail audit logs, record the following: Show mailbox access, exports, and forwarding rules. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For endpoint capture telemetry, record the following: Shows use of screen capture and clipboard APIs. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For cloud storage audit, record the following: Shows object listing and download activity in hosted storage. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Read burst detection: Alert when one process reads an unusually large number of files in a short window. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Archive-in-temporary-path: Flag archive creation in writable temporary directories. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Mailbox access review: Alert when an account opens another user's mailbox at scale. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. First-time share access: Combine first access to a share with a high volume of reads. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Process correlation: Require the same process for reading and archiving to reduce false positives. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Collection is often slow and selective. An adversary may browse quietly for hours before choosing files. A detection based only on high-volume reads will miss careful collection. Combine volume rules with first-time access to sensitive directories and with unusual process contexts.

Staging is a useful pivot point. If a team finds a staged archive, it can work backward to the reads that created it and forward to the transfer that removed it. Preserve the archive before deletion, because it contains the best evidence of what the adversary wanted.

Cloud collection uses API calls rather than file reads. Listing buckets and downloading objects creates control plane events. A mapping that focuses only on endpoints will miss cloud data collection entirely.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Data minimization | A dated record showing: Keep less sensitive data in easily reachable locations. |
| Access control | A dated record showing: Limit which accounts can read high-value repositories. |
| File integrity and access logging | A dated record showing: Record reads and writes on important data stores. |
| Data loss prevention | A dated record showing: Make large transfers and archives visible or blocked. |
| Mailbox access policy | A dated record showing: Restrict and review delegated mailbox access. |
| Staging detection playbook | A dated record showing: Define how to preserve and analyze a staged archive. |



Review point 1: watch for Normal backups also read many files. Baselines must include approved jobs. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Archive creation is common. Combine with unusual source paths. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Encrypted archives hide contents. Metadata and process context remain useful. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Cloud APIs differ from file reads. Separate telemetry is required. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Screenshots leave little evidence. Endpoint capture telemetry is needed. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Collection does not prove exfiltration. The data may never leave the environment. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Common mistakes follow.

Limit 1: Normal backups also read many files. Baselines must include approved jobs. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 2: Archive creation is common. Combine with unusual source paths. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 3: Encrypted archives hide contents. Metadata and process context remain useful. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 4: Cloud APIs differ from file reads. Separate telemetry is required. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 5: Screenshots leave little evidence. Endpoint capture telemetry is needed. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 6: Collection does not prove exfiltration. The data may never leave the environment. State the limit in the detection documentation so that a future reader does not over-claim.

> [!warning]+ Coverage is not security
>
> A mapped tactic does not mean the environment is safe. ATT&CK describes behavior, not risk, and it is not a complete framework. A coverage report proves only that a technique was considered. Validate controls, test telemetry, and review incidents before you claim protection.

## Relationship to Other Notes

Related notes in this domain: [[19-Discovery]] [[20-Lateral-Movement]] [[22-Command-and-Control]] [[23-Exfiltration]] [[26-Endpoint-and-Process-Telemetry]].

External domains are referenced by path text, for example `05-Linux-and-Ethical-Hacking-Tools/` for command examples and `10-Malware-Analysis/` for sample behavior. Do not duplicate those explanations here.

## Summary

Collection gathers data before it leaves. Look for read bursts, first-time access to data stores, and archive creation in staging paths. Preserve staged material and correlate the activity with later outbound transfers.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Analytics](https://attack.mitre.org/analytics/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.