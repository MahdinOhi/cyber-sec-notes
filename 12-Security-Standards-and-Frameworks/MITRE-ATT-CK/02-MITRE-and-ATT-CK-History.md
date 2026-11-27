---
title: "MITRE and the History of ATT&CK"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Beginner
tags:
  - mitre-attack
  - history
  - versioning
  - governance
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# MITRE and the History of ATT&CK

> [!info]+ Key idea
>
> ATT&CK grew from internal research into a public catalog of adversary behavior. Knowing the history explains why the model uses tactics, why it is free, and why version control matters in detection work.

## Introduction

This note describes the organization behind ATT&CK and the major steps in the catalog's development. MITRE is a nonprofit systems engineering organization. ATT&CK is one of its public resources. The name is a registered trademark, and MITRE publishes usage rules.

History is useful because it prevents common mistakes. Readers who know that ATT&CK began as a description of post-compromise behavior understand why early material emphasizes lateral movement. Readers who know that data sources were deprecated in v18 understand why older detection articles look different from v20.1 guidance.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

MITRE was founded in the twentieth century as a federally funded research and development center. Its work spans aviation, defense, and cybersecurity. In security, MITRE is also known for the Common Vulnerabilities and Exposures program and for adversarial emulation work.

ATT&CK began as a response to a practical problem. Defenders needed a way to describe what an intruder did after getting access. Signature lists and vulnerability lists did not describe behavior. The first public matrix focused on Enterprise systems and on the actions an adversary took inside a network.

Major releases added new domains and new object types. Mobile and Industrial Control System matrices were introduced. Groups, software, and campaigns were added to give context. Later releases added mitigations. More recent releases added detection strategies, analytics, and new assets. In v20.1 the Enterprise matrix contains fifteen tactics after the older Defense Evasion area was reorganized.

The catalog uses a major.minor scheme. A major release is published roughly twice a year and adds substantive content. A minor release corrects data. Version history pages archive the website for each major release, and a STIX repository publishes machine-readable files for every release.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| MITRE | The nonprofit organization that maintains ATT&CK. |
| Major release | A version such as v20 that adds new content. |
| Minor release | A version such as v20.1 that corrects data without major new content. |
| Deprecation | A state where an object is retained for reference but no longer recommended for new work. |
| Revocation | A state where an object is replaced by another object. |
| Domain | A collection such as Enterprise, Mobile, or ICS. |
| Release notes | The official description of changes in a version. |
| Permalink | A stable web address for a specific archived version. |
| STIX bundle | A JSON file that carries structured threat information objects. |
| Trademark rule | A rule that governs how the ATT&CK name may be used publicly. |

Deprecation and revocation are different. A deprecated object remains visible so that old maps still make sense, but new work should not use it. A revoked object has been replaced. In v20.1, data sources are deprecated and some older technique identifiers are revoked in favor of new identifiers. A migration must check both states.
A release note is not a tutorial. It lists what changed. Read it after you understand the model, and use it to plan updates to detection content. A gap report built on last year's release can silently point at identifiers that no longer exist.
Domains are separate collections. Enterprise covers servers, endpoints, cloud, and network devices. Mobile covers phones. ICS covers industrial control systems. A technique identifier belongs to one or more domains. Do not copy a mapping from one domain into another without checking.

## Architecture and Structure

The history is visible in the current object set. Older objects describe behavior. Newer objects describe detection and attribution. The diagram shows how the layers accumulated.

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
| Early matrix | Placed post-compromise techniques under goals. |
| Tactic layer | Formalized the why of an action. |
| Technique layer | Described methods and later sub-techniques. |
| CTI layer | Added groups, software, and campaigns. |
| Defense layer | Added mitigations and later detection strategies. |
| Detection strategies | Organize platform analytics into an approach. |
| Analytics | Hold platform-specific logic and mutable elements. |
| Assets | Describe things adversaries target or use. |
| STIX data | Makes the catalog machine-readable. |
| Version archive | Preserves each major release for reference. |

When you read an old blog post, check the date and the version. A technique name in that post may have been renamed. A data source list may be deprecated. A detection example may refer to a rule format that is no longer current. Convert the ideas into the current vocabulary before adding them to a note.

## How It Works in Practice

Use this process when a document refers to an older ATT&CK release.

1. Identify the version: Look for a release number or a publication date.
2. Open the version archive: Use the permalink for that release when available.
3. Check each identifier: Confirm that each T-number still exists and is not revoked.
4. Check renamed objects: Record old and new names in a migration table.
5. Review detections: Replace deprecated data source language with data component language.
6. Update tests: Change lab fixtures to use the current identifiers.
7. Record the decision: Write the version and the migration result in the note.
8. Schedule a review: Repeat the check after each major release.

### Synthetic incident example

A fictional analyst inherits a detection spreadsheet from 2023. It cites an older defense evasion technique identifier that is now revoked. Instead of deleting the row, the analyst marks it as deprecated, finds the replacement identifiers in the official STIX data, and writes a note explaining the change. The detection logic is unchanged, but the mapping now points to current objects. A second row refers to a data source that is deprecated in v20.1. The analyst rewrites that row as a data component requirement inside a detection strategy.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Version metadata. The release number in a report or rule repository tells you which catalog to compare against. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Object status flags. STIX objects carry `revoked` and `x_mitre_deprecated` flags that signal migration needs. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use External references. The MITRE external reference holds the public identifier for an object. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Change history. Release notes and update pages describe added, renamed, and removed content. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Rule metadata. Detection rules often store technique tags; these must be validated after each release. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Test fixtures. Lab data with technique tags reveals whether a parser handles current identifiers. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

Version management is a detection problem. If a rule has a stale tag, a coverage report will count the wrong technique.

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

Approach 1 is Identifier validation. Parse every T-number in a rule set and compare it with the current STIX bundle. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Deprecation scan. Flag rules that reference deprecated or revoked objects for review. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Tag drift alert. Alert when a rule's technique tag changes without a matching code change. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Release regression test. Run the rule test suite after each ATT&CK major release. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Documentation check. Confirm that every detection strategy names the version it was written against. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Version pinning. Pin the ATT&CK version used by automation and record it in configuration. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Migration register. Keep a table of old identifiers and their replacements. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Change control. Require review for any change to a technique tag. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Automated checks. Use a script to validate identifiers before a rule set is deployed. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Training. Teach analysts the difference between a name, an identifier, and a version. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Archive access. Keep copies of old STIX bundles so that historical reports remain readable. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Compare two releases: Download two STIX bundles and list identifiers present in one but not the other.
2. Find a revocation: Locate one revoked technique and identify its replacement.
3. Audit a rule set: Extract all technique tags from local Sigma rules and validate them.
4. Write a migration note: Describe how a deprecated data source becomes a data component requirement.
5. Date your maps: Add a version field to every mapping you create.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Compare two ATT&CK STIX bundles and list technique identifiers that appear in one release but not the other. This supports a migration review.

### Prerequisites and dependencies

Python 3.9 or later and two official Enterprise STIX JSON files stored locally. No external package is needed. Keep the files read-only.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

def ids(path):
    bundle = json.loads(Path(path).read_text(encoding="utf-8"))
    found = set()
    for obj in bundle["objects"]:
        if obj.get("type") != "attack-pattern":
            continue
        if obj.get("revoked") or obj.get("x_mitre_deprecated"):
            continue
        for ref in obj.get("external_references", []):
            if ref.get("source_name") == "mitre-attack":
                found.add(ref["external_id"])
    return found

old = ids("enterprise-attack-19.2.json")
new = ids("enterprise-attack-20.1.json")
print("added:", sorted(new - old))
print("removed:", sorted(old - new))
```

### How the code works

The helper function loads a bundle and returns the set of active technique identifiers. Set subtraction then shows added and removed identifiers. The result is a migration checklist. It does not explain why a change happened; read the official release notes for that.

### Execution

Place both official JSON files in the same folder as the script and run `python compare_releases.py` in a lab directory.

### Expected output format

Two Python lists printed as text. The exact contents depend on the two files you chose. Label any quoted result with the file versions.

### Error handling

FileNotFoundError means a bundle is missing. JSONDecodeError means the file is incomplete. An empty added list can be correct for a minor release; check the file names before assuming a bug.

### Security considerations

The script reads public files and prints public identifiers. It performs no network operations and needs no elevated permission.

### Limitations

The script compares identifiers only. It does not detect renames of the same object, and it does not compare detection strategies or analytics. Use official release notes for semantic changes.

### Testing method

Copy one file to both names and confirm that both lists are empty. Then use two known different releases and confirm that at least one list is non-empty. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. ATT&CK grew from internal research into a public catalog of adversary behavior. Knowing the history explains why the model uses tactics, why it is free, and why version control matters in detection work. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For version metadata, record the following: The release number in a report or rule repository tells you which catalog to compare against. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For object status flags, record the following: STIX objects carry `revoked` and `x_mitre_deprecated` flags that signal migration needs. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For external references, record the following: The MITRE external reference holds the public identifier for an object. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For change history, record the following: Release notes and update pages describe added, renamed, and removed content. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For rule metadata, record the following: Detection rules often store technique tags; these must be validated after each release. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For test fixtures, record the following: Lab data with technique tags reveals whether a parser handles current identifiers. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Identifier validation: Parse every T-number in a rule set and compare it with the current STIX bundle. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Deprecation scan: Flag rules that reference deprecated or revoked objects for review. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Tag drift alert: Alert when a rule's technique tag changes without a matching code change. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Release regression test: Run the rule test suite after each ATT&CK major release. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Documentation check: Confirm that every detection strategy names the version it was written against. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

A version migration is also a data quality exercise. Rules, reports, training slides, and lab exercises all carry technique tags. A change in the catalog does not update those artifacts automatically. A small migration register with columns for artifact, old identifier, new identifier, and owner keeps the work visible.

The distinction between a major and a minor release matters in automation. A minor release usually corrects typos or data errors, so rule tags rarely need review. A major release can add or restructure content, so a full validation is appropriate. A team that reviews every release equally wastes effort; a team that ignores major releases accumulates stale mappings.

Public history also shows that ATT&CK is a living catalog rather than a standard. A standard states requirements that remain stable until a new edition. A catalog is updated as adversaries change. Defensive programs must therefore treat mapping as continuous maintenance, not a one-time project.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Version pinning | A dated record showing: Pin the ATT&CK version used by automation and record it in configuration. |
| Migration register | A dated record showing: Keep a table of old identifiers and their replacements. |
| Change control | A dated record showing: Require review for any change to a technique tag. |
| Automated checks | A dated record showing: Use a script to validate identifiers before a rule set is deployed. |
| Training | A dated record showing: Teach analysts the difference between a name, an identifier, and a version. |
| Archive access | A dated record showing: Keep copies of old STIX bundles so that historical reports remain readable. |



Review point 1: watch for History is not a prediction. Past growth does not guarantee that future releases will follow the same pattern. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Release notes are summaries. They cannot replace a check of the actual STIX objects. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Old identifiers persist in documents. A revoked identifier can remain in reports for years. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Domain changes are easy to miss. An Enterprise change may not apply to Mobile or ICS. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Third-party summaries lag. Vendor articles may describe an older release without saying so. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Trademark use has rules. Public use of the ATT&CK name must respect MITRE's published guidance. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: History is not a prediction. Past growth does not guarantee that future releases will follow the same pattern. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Release notes are summaries. They cannot replace a check of the actual STIX objects. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Old identifiers persist in documents. A revoked identifier can remain in reports for years. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Domain changes are easy to miss. An Enterprise change may not apply to Mobile or ICS. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Third-party summaries lag. Vendor articles may describe an older release without saying so. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: Trademark use has rules. Public use of the ATT&CK name must respect MITRE's published guidance. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[01-Introduction-to-ATT-CK]] [[08-ATT-CK-Matrices-and-Structure]] [[09-Technique-Identifiers-and-Relationships]] [[10-STIX-and-TAXII]] [[36-ATT-CK-Limitations]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

ATT&CK evolved from a description of post-compromise behavior into a multi-domain catalog with detection guidance. Record the version in every mapping, check identifiers after major releases, and treat maintenance as continuous work.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Updates](https://attack.mitre.org/resources/updates/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK STIX Data Repository](https://github.com/mitre-attack/attack-stix-data) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Legal and Branding](https://attack.mitre.org/resources/legal-and-branding/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Learn](https://attack.mitre.org/resources/learn/) — MITRE or project documentation. Accessed 2026-11-27.