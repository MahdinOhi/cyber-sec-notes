---
title: "STIX and TAXII"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - stix
  - taxii
  - automation
  - data-exchange
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# STIX and TAXII

> [!info]+ Key idea
>
> STIX is the JSON data format that carries ATT&CK objects. TAXII is the transport protocol used to exchange STIX data. Together they let tools consume the catalog without scraping a website.

## Introduction

Structured Threat Information Expression, or STIX, is an OASIS standard for representing cyber threat information as structured objects. Trusted Automated eXchange of Indicator Information, or TAXII, is an OASIS standard for exchanging that information over HTTP. MITRE publishes ATT&CK as STIX bundles and also serves them through TAXII collections.

Machine-readable data enables repeatable work. A parser can validate identifiers, generate Navigator layers, and build coverage reports from the same source that powers the website. Manual copying is slow and error-prone.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

STIX 2.1 is the current specification version used by ATT&CK. A STIX bundle is a JSON object with an `objects` array. Each object has a type, an identifier, creation and modification times, and type-specific properties. ATT&CK adds custom object types and custom properties, such as `x-mitre-tactic` and `x_mitre_platforms`.

TAXII 2.1 defines services and collections. A collection is a logical container of STIX objects. A client can discover collections, get an object by identifier, and poll for objects changed since a given date. Polling supports incremental updates instead of downloading the full catalog each time.

MITRE's GitHub repository publishes Enterprise, Mobile, and ICS bundles, including versioned files for every release. The official v20.1 Enterprise file is the authoritative local source for this module. A TAXII endpoint is useful when a tool needs automatic updates, but a local file is simpler for study and labs.

Custom properties matter. A generic STIX viewer will show the object type but may not render ATT&CK-specific fields. A purpose-built tool reads `kill_chain_phases` for tactic placement, `x_mitre_platforms` for platform metadata, and `external_references` for public identifiers.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| STIX | Structured Threat Information Expression, a JSON representation standard. |
| TAXII | Trusted Automated eXchange of Indicator Information, a transport standard. |
| Bundle | A STIX container with an `objects` array. |
| Object | A single structured record with a type and identifier. |
| Custom object type | A type defined by a community, such as `x-mitre-analytic`. |
| Custom property | A field beginning with `x_`, defined outside the core standard. |
| Collection | A TAXII container of STIX objects. |
| Polling | Requesting objects changed since a known time. |
| Marking definition | A statement about handling or copyright. |
| Identity object | The creator of a STIX object. |

A bundle is not a database. It is a snapshot. A tool that loads a bundle once will not see later changes. A program that needs current data should either download a fresh bundle or poll a TAXII collection.
Custom properties are legitimate in STIX. The standard defines a namespace with the `x_` prefix so that communities can extend objects. ATT&CK uses this mechanism heavily. A strict validator that rejects unknown properties will reject ATT&CK data.
Marking definitions carry copyright and terms of use. ATT&CK objects use a marking that points to MITRE's terms. A redistributor must respect those terms and should not reproduce full proprietary text where a summary is sufficient.

## Architecture and Structure

The flow from publisher to consumer has several layers. The diagram shows where STIX and TAXII fit.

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
| Publisher | MITRE produces ATT&CK objects. |
| STIX bundle | A JSON snapshot of objects. |
| TAXII server | A service that exposes collections and supports polling. |
| Client | A tool that requests objects. |
| Parser | Code that filters and indexes objects. |
| Identifier lookup | A map from UUID to public identifier. |
| Relationship graph | Links between objects. |
| Navigator layer | A visualization built from parsed data. |
| Coverage report | A report built from rules and parsed techniques. |
| Validation log | A record of unknown or revoked identifiers. |

A practical pipeline downloads or polls data, parses it into indexes, validates local artifacts against the indexes, and produces views. Each stage can fail independently. A robust tool reports which stage failed instead of silently producing an empty report.

## How It Works in Practice

A typical automation workflow follows.

1. Choose a source: Use the official v20.1 bundle for study or a TAXII collection for updates.
2. Record the version: Save the release number with the result.
3. Load the bundle: Parse JSON and check that an `objects` array exists.
4. Build indexes: Create maps for techniques, tactics, mitigations, and public identifiers.
5. Follow relationships: Build links for uses, mitigates, detects, and revoked-by.
6. Validate artifacts: Check rule tags against the active technique set.
7. Generate output: Write a layer, a report, or a gap list.
8. Log the run: Record source, version, counts, and errors.

### Synthetic incident example

A fictional team maintains a coverage report. A scheduled job downloads the official v20.1 Enterprise bundle, builds a lookup of public identifiers, and reads technique tags from the rule repository. One tag refers to a revoked technique. The job writes a warning instead of failing. The report shows two counts: total rules and rules with current identifiers. The distinction prevents the team from reporting a coverage number that includes an invalid tag.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Bundle metadata. Object counts and modification times help detect an incomplete download. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use External references. Provide public identifiers and official URLs. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Relationship objects. Provide the graph needed for mitigations and detection strategies. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Custom properties. Provide platform and tactic metadata. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Version files. Versioned bundle names make a run reproducible. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Run logs. Record the source and time of each automated run. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

STIX quality checks protect the detection pipeline from silent errors.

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

Approach 1 is Schema sanity check. Confirm that the bundle parses and has an `objects` array. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Identifier uniqueness check. Report duplicate identifiers, which indicate a malformed merge. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Relationship integrity check. Flag relationships that point to missing objects. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Stale version alert. Warn when the pinned version differs from the published current version. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Empty output alert. Fail a job that produces a report with zero techniques without an explanation. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Pinned source. Use a specific versioned bundle for reproducible reports. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Checksums. Record a hash of the input file with each run. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Input validation. Reject malformed bundles before downstream processing. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Least-privilege automation. Run parsers with a normal account and read-only inputs. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Change control. Review changes to parsing code and mapping rules. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Documentation. State which object types and custom properties the tool supports. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Inspect a bundle: Print the type counts of the Enterprise bundle.
2. Resolve an identifier: Given a UUID, print its public identifier.
3. List relationship types: Count each relationship type in the bundle.
4. Find a custom property: Print one object that uses `x_mitre_platforms`.
5. Simulate a failure: Truncate a copy of the JSON and confirm the parser reports an error.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Load a local ATT&CK STIX bundle, count object types, and print one technique with its public identifier and kill chain phases.

### Prerequisites and dependencies

Python 3.9 or later and the official Enterprise STIX JSON file. No external package is required. The code reads a local file and makes no network calls.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from collections import Counter
from pathlib import Path

bundle = json.loads(Path("enterprise-attack.json").read_text(encoding="utf-8"))
objects = bundle.get("objects", [])
print("object types:")
for kind, total in Counter(o.get("type") for o in objects).most_common(8):
    print(f"  {kind}: {total}")

for obj in objects:
    if obj.get("type") != "attack-pattern" or obj.get("revoked"):
        continue
    tid = next((r.get("external_id") for r in obj.get("external_references", [])
                if r.get("source_name") == "mitre-attack"), None)
    if tid == "T1059":
        phases = [p.get("phase_name") for p in obj.get("kill_chain_phases", [])]
        print("example:", tid, obj["name"], phases)
        break
```

### How the code works

The script parses the bundle, counts object types, and finds the command and scripting interpreter technique by its public identifier. It prints the tactic short names recorded in the kill chain phase field. The identifier T1059 is verified in the official v20.1 Enterprise data.

### Execution

Run `python inspect_bundle.py` from a lab folder containing the official JSON file.

### Expected output format

A short list of object type counts followed by an example line with an identifier, name, and tactic short names. Exact counts depend on the release.

### Error handling

JSONDecodeError indicates a damaged file. A missing example line means the chosen identifier is absent in that bundle. Check the file version before changing the identifier.

### Security considerations

The script uses only local public data. It does not require credentials or network access, and it writes no files.

### Limitations

The script does not validate the STIX specification and does not follow relationships. It is an inspection aid for learning, not a production parser.

### Testing method

Copy the JSON file and remove the `objects` key from the copy; confirm the script prints an empty type list rather than crashing. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. STIX is the JSON data format that carries ATT&CK objects. TAXII is the transport protocol used to exchange STIX data. Together they let tools consume the catalog without scraping a website. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For bundle metadata, record the following: Object counts and modification times help detect an incomplete download. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For external references, record the following: Provide public identifiers and official URLs. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For relationship objects, record the following: Provide the graph needed for mitigations and detection strategies. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For custom properties, record the following: Provide platform and tactic metadata. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For version files, record the following: Versioned bundle names make a run reproducible. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For run logs, record the following: Record the source and time of each automated run. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Schema sanity check: Confirm that the bundle parses and has an `objects` array. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Identifier uniqueness check: Report duplicate identifiers, which indicate a malformed merge. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Relationship integrity check: Flag relationships that point to missing objects. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Stale version alert: Warn when the pinned version differs from the published current version. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Empty output alert: Fail a job that produces a report with zero techniques without an explanation. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Incremental updates are useful but easy to get wrong. TAXII polling with a time marker returns objects modified after that time. A client must apply changes in order and handle both new and revoked objects. A naive client that only adds objects will keep stale versions.

A data pipeline should separate parsing from interpretation. Parsing reads JSON and builds indexes. Interpretation decides what a relationship means for coverage. Mixing the two makes it hard to audit a result when the catalog changes.

Copyright and licensing deserve attention. ATT&CK data is public, but MITRE's terms still apply. A derived product should attribute the source and version. Notes in this vault summarize concepts in original words rather than reproducing full standard text.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Pinned source | A dated record showing: Use a specific versioned bundle for reproducible reports. |
| Checksums | A dated record showing: Record a hash of the input file with each run. |
| Input validation | A dated record showing: Reject malformed bundles before downstream processing. |
| Least-privilege automation | A dated record showing: Run parsers with a normal account and read-only inputs. |
| Change control | A dated record showing: Review changes to parsing code and mapping rules. |
| Documentation | A dated record showing: State which object types and custom properties the tool supports. |



Review point 1: watch for STIX is a format, not a control. It carries data but does not make an environment secure. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for TAXII needs a server. A local bundle is simpler for most lab work. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Custom properties vary. A generic viewer may not display ATT&CK fields. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Bundles are snapshots. Polling is required for fresh data. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Ordering matters. Incremental updates must be applied in sequence. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Terms of use apply. Attribute the source and respect MITRE's rules. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: STIX is a format, not a control. It carries data but does not make an environment secure. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: TAXII needs a server. A local bundle is simpler for most lab work. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Custom properties vary. A generic viewer may not display ATT&CK fields. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Bundles are snapshots. Polling is required for fresh data. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Ordering matters. Incremental updates must be applied in sequence. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: Terms of use apply. Attribute the source and respect MITRE's rules. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[09-Technique-Identifiers-and-Relationships]] [[32-ATT-CK-Navigator-Usage]] [[34-STIX-Parsing-with-Python]] [[35-Coverage-Report-Generation]] [[36-ATT-CK-Limitations]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

STIX carries ATT&CK objects as JSON and TAXII moves them between systems. Use the official v20.1 bundle for reproducible work, validate structure before interpretation, and record source and version in every output.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [OASIS STIX 2.1 Specification](https://docs.oasis-open.org/cti/stix/v2.1/cs01/stix-v2.1-cs01.html) — MITRE or project documentation. Accessed 2026-11-27.
- [OASIS TAXII 2.1 Specification](https://docs.oasis-open.org/cti/taxii/v2.1/cs01/taxii-v2.1-cs01.html) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK STIX Data Repository](https://github.com/mitre-attack/attack-stix-data) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.