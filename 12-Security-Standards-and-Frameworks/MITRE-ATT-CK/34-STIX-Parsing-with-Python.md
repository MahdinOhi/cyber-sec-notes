---
title: "STIX Parsing with Python"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Advanced
tags:
  - mitre-attack
  - python
  - stix
  - parsing
  - automation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# STIX Parsing with Python

> [!info]+ Key idea
>
> A STIX parser converts an ATT&CK JSON bundle into useful indexes. Parse structure first, then relationships, and validate every public identifier before generating any report.

## Introduction

STIX parsing is the process of reading a STIX JSON bundle and extracting objects, fields, and relationships into structures that a program can query. Python is a common choice because the standard library includes a JSON parser.

Automation needs reliable indexes. A coverage report, a Navigator layer, or a migration check all begin with the same parsing steps. Building those steps once avoids duplicated and inconsistent logic.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

An ATT&CK STIX bundle is a JSON object with an `objects` array. Objects use STIX types such as `attack-pattern`, `course-of-action`, `intrusion-set`, `relationship`, and custom ATT&CK types such as `x-mitre-analytic`.

Public identifiers live in `external_references`. The reference with source name `mitre-attack` holds the familiar identifier and official URL. Internal relationships use STIX UUIDs, so a parser must build a map from UUID to public identifier to produce readable output.

ATT&CK objects can be revoked or deprecated. A parser that includes them will produce reports that count invalid techniques. Filter those states unless the purpose is explicitly to analyze migrations.

Relationships hold much of the meaning. `subtechnique-of` builds the hierarchy, `mitigates` links defenses, `uses` links groups and software, `detects` links detection strategies to techniques, and `revoked-by` identifies replacements.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Bundle | A STIX JSON container. |
| Object type | The `type` field of an object. |
| External reference | Metadata holding a public identifier. |
| UUID | The internal STIX identifier. |
| Relationship | An object that links two objects. |
| Index | A lookup structure built by the parser. |
| Revoked | A state indicating replacement. |
| Deprecated | A state indicating discourage use. |
| Custom property | An `x_`-prefixed field. |
| Validation | Checking that data meets expectations. |

A parser should fail loudly. If the bundle lacks an `objects` array, the program should stop with a clear message. Silent failure produces empty reports that look like real zeros.
Indexes make later stages simple. A map from UUID to public identifier, a map from identifier to name, and a list of relationships by type cover most needs. Building them once avoids repeated scans of a large bundle.
Custom properties carry ATT&CK-specific meaning. `kill_chain_phases` places a technique under tactics. `x_mitre_platforms` records platforms. A parser that ignores these fields loses the structure that makes ATT&CK useful.

## Architecture and Structure

A robust pipeline has separate stages. The diagram shows the flow from file to output.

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
| JSON loader | Reads the bundle from disk. |
| Structure validator | Checks required top-level keys. |
| Object filter | Selects active objects by type. |
| Identifier index | Maps UUID to public identifier. |
| Relationship index | Groups relationships by type. |
| Technique index | Stores names, phases, and platforms. |
| Query layer | Answers questions from the indexes. |
| Output writer | Produces reports or layers. |
| Error log | Records skipped or invalid objects. |
| Version stamp | Records the source file version. |

Separating parsing from interpretation is important. The parser builds neutral indexes. The report layer decides what a relationship means for coverage. If the catalog changes, only the parser may need adjustment; if the reporting question changes, only the report layer changes.

## How It Works in Practice

A practical parsing workflow follows.

1. Load the file: Read the official v20.1 bundle from disk.
2. Validate structure: Confirm the `objects` array exists.
3. Filter objects: Keep active objects and the types you need.
4. Build indexes: Create identifier and relationship maps.
5. Resolve references: Replace UUIDs with public identifiers.
6. Answer a question: List techniques for a tactic or mitigations for a technique.
7. Write output: Produce a table, layer, or report.
8. Log the run: Record source, version, counts, and skipped objects.

### Synthetic incident example

A fictional team builds a parser that lists the mitigations for a chosen technique. The loader reads the bundle. The index maps mitigation UUIDs to M-numbers. The relationship index finds `mitigates` links whose target is the chosen technique. The output lists M-identifiers and names. When the team upgrades to a new ATT&CK release, only the input file changes; the parser still works because the object structure is stable.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Input bundle. The source of all objects and relationships. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Version metadata. The release number recorded with the run. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Parse log. Counts of objects by type and skipped records. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Identifier index. The map used to print readable output. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Relationship index. The grouped links used for graph queries. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Output file. The generated report or layer. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

Parsers need their own quality checks.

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

Approach 1 is Schema check. Stop if the top-level structure is missing. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Duplicate identifier check. Report duplicate STIX identifiers. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Dangling relationship check. Flag relationships that point to unknown objects. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Status check. Count revoked and deprecated objects for visibility. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Deterministic output check. Run twice and compare output hashes. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Pinned input. Use a versioned file and record its name. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Read-only input. Never modify the downloaded bundle. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Unit tests. Test the parser with a tiny handcrafted bundle. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Error logging. Write a summary of skipped objects. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Modular design. Keep parsing separate from reporting. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Documentation. State which object types and properties are supported. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Count object types: Print a count for each type in the bundle.
2. Build an index: Map UUIDs to public identifiers for techniques.
3. Follow a relationship: List mitigations linked to one technique.
4. Find dangling links: Report relationships with missing targets.
5. Test with a small file: Use a handcrafted bundle with three objects.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Parse a local ATT&CK STIX bundle into indexes and print the mitigations linked to a chosen technique. This is a reusable pattern for coverage and mapping tools.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack-20.1.json` file in the lab folder. No external package is required. Use a lab folder and a normal user account.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

TARGET = "T1003"  # Verified in ATT&CK v20.1 Enterprise data.
bundle = json.loads(Path("enterprise-attack-20.1.json").read_text(encoding="utf-8"))
if "objects" not in bundle:
    raise SystemExit("Not a STIX bundle: objects array missing")

public = {}
names = {}
active = set()
for obj in bundle["objects"]:
    oid = obj.get("id")
    if not oid:
        continue
    for ref in obj.get("external_references", []):
        if ref.get("source_name") == "mitre-attack" and ref.get("external_id"):
            public[oid] = ref["external_id"]
            names[oid] = obj.get("name", "")
    if obj.get("type") == "attack-pattern" and not obj.get("revoked"):
        active.add(oid)

target_ids = {oid for oid, pid in public.items() if pid == TARGET}
for rel in bundle["objects"]:
    if rel.get("relationship_type") != "mitigates":
        continue
    if rel.get("target_ref") in target_ids:
        source = rel.get("source_ref")
        print(public.get(source, source), names.get(source, "unknown"))
```

### How the code works

The parser first validates the bundle structure. It builds a map from object UUID to public identifier and name, and a set of active technique objects. It then finds the UUID or UUIDs for the chosen public identifier and scans `mitigates` relationships whose target matches. The result is a list of M-identifiers and mitigation names. No network call is made.

### Execution

Place the official bundle in the lab folder and run `python stix_mitigations.py`. Change `TARGET` only to another verified identifier.

### Expected output format

Lines with a mitigation identifier and name. The exact list depends on the release file. Treat it as illustrative until executed.

### Error handling

`SystemExit` with the message means the input is not a STIX bundle. A missing file raises FileNotFoundError. No output can mean the identifier is absent or revoked; verify with the official page.

### Security considerations

The script reads a public local file and prints public metadata. It needs no credentials and writes no files.

### Limitations

The script does not check deprecation, does not resolve sub-techniques of the target, and does not follow revoked-by links. It is a compact teaching parser, not a production library.

### Testing method

Use a handcrafted bundle with one technique and one mitigation relationship; confirm the output line. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. A STIX parser converts an ATT&CK JSON bundle into useful indexes. Parse structure first, then relationships, and validate every public identifier before generating any report. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For input bundle, record the following: The source of all objects and relationships. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For version metadata, record the following: The release number recorded with the run. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For parse log, record the following: Counts of objects by type and skipped records. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For identifier index, record the following: The map used to print readable output. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For relationship index, record the following: The grouped links used for graph queries. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For output file, record the following: The generated report or layer. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Schema check: Stop if the top-level structure is missing. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Duplicate identifier check: Report duplicate STIX identifiers. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Dangling relationship check: Flag relationships that point to unknown objects. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Status check: Count revoked and deprecated objects for visibility. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Deterministic output check: Run twice and compare output hashes. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Large bundles are tens of megabytes. Repeated scans are slow. An index built once and reused across queries is much faster. A tool that generates several reports should parse once and then answer many questions from memory.

Incremental data from TAXII requires merge logic. A new version of an object replaces the old one, and revoked objects must remain visible for migration analysis. A naive append operation produces duplicates and wrong relationships.

A parser should be testable. A tiny handcrafted bundle with one technique, one mitigation, and one relationship is enough to test the main path. Add a case for a revoked object and one for a dangling relationship. These small tests prevent silent regressions.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Pinned input | A dated record showing: Use a versioned file and record its name. |
| Read-only input | A dated record showing: Never modify the downloaded bundle. |
| Unit tests | A dated record showing: Test the parser with a tiny handcrafted bundle. |
| Error logging | A dated record showing: Write a summary of skipped objects. |
| Modular design | A dated record showing: Keep parsing separate from reporting. |
| Documentation | A dated record showing: State which object types and properties are supported. |



Review point 1: watch for Structure can change. Custom properties may be added in new releases. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Relationships use UUIDs. A public identifier index is required. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Status flags matter. Revoked objects can distort counts. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Bundles are snapshots. Fresh data requires a new download or polling. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Parsing is not interpretation. Meaning is assigned in the report layer. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for A parser needs tests. Small handcrafted bundles are sufficient. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: Structure can change. Custom properties may be added in new releases. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Relationships use UUIDs. A public identifier index is required. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Status flags matter. Revoked objects can distort counts. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Bundles are snapshots. Fresh data requires a new download or polling. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Parsing is not interpretation. Meaning is assigned in the report layer. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: A parser needs tests. Small handcrafted bundles are sufficient. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[09-Technique-Identifiers-and-Relationships]] [[10-STIX-and-TAXII]] [[32-ATT-CK-Navigator-Usage]] [[35-Coverage-Report-Generation]] [[STIX-Parsing-Lab]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Parse ATT&CK STIX in stages: load, validate, filter, index, resolve, and report. Keep parsing separate from interpretation. Validate identifiers and status flags before any coverage claim is produced.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [OASIS STIX 2.1 Specification](https://docs.oasis-open.org/cti/stix/v2.1/cs01/stix-v2.1-cs01.html) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK STIX Data Repository](https://github.com/mitre-attack/attack-stix-data) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Mitigations](https://attack.mitre.org/mitigations/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.