---
title: "Technique Identifiers and Relationships"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - identifiers
  - relationships
  - stix
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Technique Identifiers and Relationships

> [!info]+ Key idea
>
> Identifiers are the stable keys of ATT&CK. Relationships say how objects connect. Use identifiers in automation and read relationships before claiming that two objects are equivalent.

## Introduction

Every ATT&CK object has an identifier. Public identifiers use short forms such as T1059 for a technique, T1059.001 for a sub-technique, TA0002 for a tactic, and M1026 for a mitigation. STIX objects also have Universally Unique Identifiers, which are the internal keys used in data files.

Names are convenient for people but unstable for machines. A technique can be renamed between releases, while its identifier usually remains. Automation should store the public identifier and the catalog version, then resolve details from the official data.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

ATT&CK identifiers follow a simple pattern. T-numbers name techniques and sub-techniques. TA-numbers name tactics. M-numbers name mitigations. G-numbers name groups. S-numbers name software. DET-numbers name detection strategies. AN-numbers name analytics. DS-numbers name deprecated data sources. C-numbers name campaigns.

A sub-technique identifier appends a decimal suffix to the parent identifier. The parent technique remains valid. A coverage report can count either the parent or the children, but it must say which level it counted. Mixing the two produces misleading percentages.

Relationships are STIX objects with a relationship type. Common types in ATT&CK are `uses`, `mitigates`, `detects`, `subtechnique-of`, `attributed-to`, and `revoked-by`. A parser can follow these links to build a graph: groups use software and techniques, mitigations mitigate techniques, detection strategies detect techniques, and revoked objects point to replacements.

Revocation matters during migration. A revoked technique may still appear in old reports and rules. The `revoked-by` relationship identifies the replacement object. A migration tool should flag revoked identifiers and require a human decision before rewriting a rule.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Public identifier | The short external ID such as T1059.001. |
| STIX identifier | The internal UUID of an object. |
| Sub-technique | A variant with a decimal suffix. |
| Parent technique | The top-level technique above a sub-technique. |
| Relationship type | The verb that connects two STIX objects. |
| Revocation | The replacement of an object by a newer one. |
| Deprecation | A warning that an object should not be used for new work. |
| External reference | The metadata field that holds the public identifier. |
| Kill chain phase | The link from a technique to a tactic. |
| Object graph | The network of objects and relationships. |

A public identifier is stored in the `external_references` array of a STIX object, under the source name `mitre-attack`. A parser should read that field rather than parse the object's name. The same array also holds the official URL, which is useful in report footnotes.
A STIX identifier is a UUID prefixed by the object type. Relationship objects reference these UUIDs, not the short public identifiers. A script that wants to print a readable graph must build a lookup table from UUID to public identifier.
Revoked and deprecated are different states. A revoked object is replaced and should not be used. A deprecated object is retained but discouraged. A validation script must check both flags.

## Architecture and Structure

The object graph is more informative than a flat list. The diagram shows common relationship types.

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
| Technique object | The central behavior node. |
| Sub-technique relationship | Links a variant to a parent. |
| Uses relationship | Links groups or software to techniques. |
| Mitigates relationship | Links mitigations to techniques. |
| Detects relationship | Links detection strategies to techniques. |
| Attributed-to relationship | Links campaigns to groups. |
| Kill chain phase | Links techniques to tactics. |
| Revoked-by relationship | Links old objects to replacements. |
| External reference | Carries the public identifier and URL. |
| Validation report | Records unknown or revoked identifiers. |

A graph view supports better questions. Instead of asking which techniques a group uses, you can ask which mitigations cover the shared techniques of two groups. Instead of asking how many rules you have, you can ask which techniques have both a detection strategy and a tested analytic. The relationships make those queries possible.

## How It Works in Practice

Use this workflow to validate identifiers in a rule set.

1. Extract identifiers: Collect every T-number from rules and reports.
2. Load the official bundle: Use the v20.1 Enterprise file for Enterprise rules.
3. Build a lookup: Map public identifiers to active objects.
4. Check existence: Flag identifiers that are not in the lookup.
5. Check status: Flag revoked and deprecated objects.
6. Resolve replacements: Follow `revoked-by` to find a candidate replacement.
7. Record decisions: Write a table of old identifier, new identifier, and owner.
8. Update rules: Change tags only after a human review.

### Synthetic incident example

A fictional team runs an identifier check on its rule repository. It finds one rule tagged with a revoked defense impairment identifier and two rules tagged with a deprecated data source name in a comment. The tool reports all three. The engineer looks up the revoked technique and finds its replacement through the relationship object. She opens a change ticket for the rule tag and a separate documentation ticket for the comment. The tool does not rewrite anything automatically, because a behavior change must be reviewed by a person.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Rule metadata. The technique tags stored in detection rules. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Report text. Technique identifiers mentioned in threat reports. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Layer files. Navigator layers that reference technique identifiers. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Official STIX bundle. The authoritative source for existence and status. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Relationship objects. The links that reveal replacements and overlaps. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Change tickets. The record of a human decision to re-tag a rule. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

Identifier validation is a quality control step for detection content, not a detection itself.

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

Approach 1 is Unknown identifier alert. Flag any T-number that is absent from the current bundle. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Revoked tag alert. Flag rules that use a revoked identifier. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Level mismatch alert. Flag a report that mixes parent and sub-technique counts without explanation. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Relationship completeness. Check that a technique intended for detection has a detection strategy. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Review gate. Require review before a tag change is merged. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Version pinning. Store the ATT&CK version used by validation scripts. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Identifier standard. Require public identifiers in all rule metadata. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Human review. Never auto-rewrite a rule tag without review. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Migration register. Track old-to-new identifier decisions. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Automated checks in CI. Run validation when rule files change. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Documentation hygiene. Keep deprecated names out of new comments and notes. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Build a lookup: Map UUIDs to public identifiers for techniques only.
2. Find a revoke: Locate one `revoked-by` relationship and print both names.
3. Validate a rule set: Extract T-numbers from local rules and list unknowns.
4. Count by level: Compare parent-only and all-level technique counts.
5. Follow a relationship: List the mitigations linked to one technique.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Build a public-identifier lookup from a local STIX bundle and report revoked techniques with their replacement identifiers.

### Prerequisites and dependencies

Python 3.9 or later and the official Enterprise STIX JSON file. No external package is required.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

bundle = json.loads(Path("enterprise-attack.json").read_text(encoding="utf-8"))
public = {}
active = set()
for obj in bundle["objects"]:
    if obj.get("type") != "attack-pattern":
        continue
    for ref in obj.get("external_references", []):
        if ref.get("source_name") == "mitre-attack":
            public[obj["id"]] = ref["external_id"]
    if not obj.get("revoked"):
        active.add(obj["id"])

for rel in bundle["objects"]:
    if rel.get("relationship_type") != "revoked-by":
        continue
    old, new = rel.get("source_ref"), rel.get("target_ref")
    if old in public and new in public:
        print(f"{public[old]} revoked -> {public[new]}")
```

### How the code works

The first loop builds a map from STIX identifier to public identifier. It also records which technique objects are active. The second loop reads `revoked-by` relationships and prints readable old and new identifiers. A team can use the output as a migration checklist.

### Execution

Run `python revoked_map.py` next to the official bundle in a lab folder.

### Expected output format

Lines of the form old identifier, arrow, new identifier. Some replacements may point to non-technique objects and will not print; that is expected.

### Error handling

An empty result means the bundle has no revoked technique relationships, which may be correct. A missing file raises FileNotFoundError.

### Security considerations

The script reads public local data and prints public identifiers. It makes no network calls and needs no credentials.

### Limitations

The script does not check deprecation flags, and it does not verify that the replacement is active. Always confirm a migration against the official technique page.

### Testing method

Use a handcrafted bundle with one revoked-by relationship and confirm the printed pair. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. Identifiers are the stable keys of ATT&CK. Relationships say how objects connect. Use identifiers in automation and read relationships before claiming that two objects are equivalent. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For rule metadata, record the following: The technique tags stored in detection rules. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For report text, record the following: Technique identifiers mentioned in threat reports. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For layer files, record the following: Navigator layers that reference technique identifiers. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For official stix bundle, record the following: The authoritative source for existence and status. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For relationship objects, record the following: The links that reveal replacements and overlaps. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For change tickets, record the following: The record of a human decision to re-tag a rule. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Unknown identifier alert: Flag any T-number that is absent from the current bundle. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Revoked tag alert: Flag rules that use a revoked identifier. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Level mismatch alert: Flag a report that mixes parent and sub-technique counts without explanation. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Relationship completeness: Check that a technique intended for detection has a detection strategy. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Review gate: Require review before a tag change is merged. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

A graph-based view makes overlap visible. Two mitigations that cover the same set of techniques may be candidates for consolidation. Two techniques that share the same data components may be good candidates for a single behavior chain. These are analytical interpretations, not official ATT&CK statements, so label them as such in reports.

Identifier validation should run in continuous integration. When a rule author adds a tag, a check can reject an unknown identifier before the rule is merged. This is a small automation with a large effect on long-term data quality.

Sub-technique level choice is a policy decision. A team that reports only parent techniques will appear to have broad coverage. A team that reports only sub-techniques will produce a long and hard-to-read list. Many teams publish both: parent level for management, sub-technique level for engineering.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Version pinning | A dated record showing: Store the ATT&CK version used by validation scripts. |
| Identifier standard | A dated record showing: Require public identifiers in all rule metadata. |
| Human review | A dated record showing: Never auto-rewrite a rule tag without review. |
| Migration register | A dated record showing: Track old-to-new identifier decisions. |
| Automated checks in CI | A dated record showing: Run validation when rule files change. |
| Documentation hygiene | A dated record showing: Keep deprecated names out of new comments and notes. |



Review point 1: watch for Identifiers can be revoked. A tag can become invalid after a release. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Names can be renamed. Do not join datasets on name alone. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Relationships are claims. A `uses` link reflects reporting, not certainty. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Parent counts differ from child counts. Always state the counting level. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for UUIDs are internal. Public reports should use public identifiers. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Automation needs review. A tool can flag a replacement but cannot approve it. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: Identifiers can be revoked. A tag can become invalid after a release. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Names can be renamed. Do not join datasets on name alone. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Relationships are claims. A `uses` link reflects reporting, not certainty. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Parent counts differ from child counts. Always state the counting level. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: UUIDs are internal. Public reports should use public identifiers. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: Automation needs review. A tool can flag a replacement but cannot approve it. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[03-Tactics-Techniques-and-Procedures]] [[08-ATT-CK-Matrices-and-Structure]] [[10-STIX-and-TAXII]] [[34-STIX-Parsing-with-Python]] [[36-ATT-CK-Limitations]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Store public identifiers and the catalog version in every artifact. Use STIX relationships to resolve tactics, mitigations, and replacements. Validate identifiers automatically, but let a person approve each migration.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Mitigations](https://attack.mitre.org/mitigations/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [OASIS STIX 2.1 Specification](https://docs.oasis-open.org/cti/stix/v2.1/cs01/stix-v2.1-cs01.html) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK STIX Data Repository](https://github.com/mitre-attack/attack-stix-data) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.