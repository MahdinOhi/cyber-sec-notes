---
title: Cloud Records Collection Lab
aliases:
  - Synthetic Cloud Audit Log Collection Lab
tags:
  - digital-forensics
  - evidence-collection
  - lab
  - cloud-forensics
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Evidence Collection Labs
difficulty: intermediate
---

# Cloud Records Collection Lab

> [!info]+ Key idea
>
> Use only synthetic exports, record provider metadata, hash each file, and parse a working copy rather than the file of record.

## Lab Title

Collecting and Preserving Synthetic Cloud Audit Records


## Objective

The objective of this lab is to practice cloud records collection on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. The learner needs basic JSON awareness, hashing skills, and an understanding of cloud audit logs.

## Estimated Completion Time

90 to 120 minutes, including setup, collection, verification, and reporting.

## Learning Objectives

After completing this lab, the learner can:

1. Explain why cloud evidence is collected through supported interfaces rather than physical imaging.
2. Work with a synthetic cloud audit export that mimics a provider log format.
3. Record provider, service, region, account, time range, and interface metadata.
4. Compute and verify a hash for the export file.
5. Create a working copy and parse it without modifying the original.
6. Separate observation, interpretation, and assumption when reading cloud records.


## Prerequisites

Knowledge of volatile evidence and acquisition concepts. Read `[[Order-of-Volatility]]` before starting.

## Background Scenario

A training instructor has supplied a synthetic cloud audit export as a set of local JSON files. The learner acts as an examiner who must preserve and examine the export. No real cloud account is accessed. The files simulate a control-plane audit log from a cloud provider and contain no real personal data. The goal is to practice cloud collection metadata and integrity discipline.

This lab applies [[Cloud-Evidence-Collection]] and [[Cloud-Audit-Logs]] from the log analysis domain.

## Evidence Description

The evidence is a synthetic cloud audit export:

- A JSON file containing a list of control-plane events.
- A companion file listing object storage access events.
- A README describing the fictional provider, region, and account used in the scenario.

All records are invented for teaching. They contain no real account identifiers, credentials, or personal data.

## Evidence Identifiers

Use these identifiers consistently:

- Case identifier: `LAB-CLD-20261127`.
- Export identifier: `CLD-001`.
- Export file: `CLD-001-control-plane.json`.
- Working directory: `/work/lab-cloud/`.
- Evidence storage: `/evidence/lab-cloud/` (read-only for this lab).

See [[Evidence-Identification]].

## Authorization and Scope

This lab uses local synthetic files owned by the training environment. The learner is authorized to read and copy those files. The learner is not authorized to access any real cloud account, to use real credentials, or to collect data from any system outside the lab.

> [!warning]+ Authorization boundary
>
> Do not connect to a real cloud provider in this lab. Use only the supplied synthetic files. Real cloud collection requires written authorization and a documented legal hold.

## Required Software

- A Linux lab environment.
- Python 3.11 or later for parsing JSON.
- `sha256sum` from GNU coreutils.
- A text editor for the collection record.
- Optional: `jq` for JSON inspection.

## Tool Versions

Record exact versions. Illustrative baseline:

- Python 3.11 or later.
- `sha256sum`: coreutils 9.x.
- `jq`: 1.7, if used.
- Linux kernel: current long-term support release.

Verify with `python3 --version` and `sha256sum --version`. Do not assume the baseline matches the environment.

## Lab Architecture

The synthetic export files are placed in a source directory that represents a provider export. The learner copies them into a working directory, hashes them, and stores them read-only. Parsing happens on a working copy.

```mermaid
flowchart TD
  SRC["Synthetic provider export directory"] --> COPY["Copy into working directory"]
  COPY --> HASH["Compute SHA-256 hash"]
  HASH --> RECORD["Write provider and region metadata"]
  HASH --> STORE["Read-only evidence storage"]
  HASH --> PARSE["Parse working copy with Python"]
  PARSE --> REPORT["Report with observation and limits"]
```

The diagram shows that the export is copied, hashed, and recorded. The original source files are not edited. Parsing runs on a working copy so that formatting or analysis cannot change the file of record.

## Dataset Source

The dataset is a synthetic cloud audit export created by the training environment for this course. It is stored as local JSON files. No real provider API is called. No real cloud tenancy, subscription, or account is involved.

## Dataset Licensing Information

The synthetic dataset is licensed for educational use within this course. Do not redistribute it outside the course. If a public dataset is supplied instead, the instructor must record its source, license, and attribution requirements before use. Python and `jq` follow their own open-source licenses; verify those before redistribution.

## Setup Instructions

1. Obtain the synthetic export from the instructor. It should contain:

```text
lab-cloud-export/
  CLD-001-control-plane.json
  CLD-001-object-access.json
  README.txt
```

2. Create directories:

```bash
mkdir -p /work/lab-cloud/{source,output,records,working}
mkdir -p /evidence/lab-cloud
```

Purpose: separate source, output, records, and working files. Expected output: directories exist. Interpretation: never write into the evidence storage area.

3. Copy the supplied files into the source directory:

```bash
cp /path/to/lab-cloud-export/* /work/lab-cloud/source/
```

Purpose: stage the synthetic export. Expected output: files appear in the source directory. Interpretation: treat this copy as the original for the lab; do not edit it.

4. Confirm UTC time:

```bash
date -u +%Y-%m-%dT%H:%M:%SZ
```

Purpose: anchor the collection in UTC. Expected output: a timestamp. Interpretation: record it in the collection record.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Acquire volatile data before powering down the test machine. Confirm the target host is a lab system.

## Evidence Preservation Instructions

The original evidence is the synthetic export in the source directory. It must not be modified. All analysis uses a working copy in `/work/lab-cloud/working/`. Hashes are written to `/work/lab-cloud/records/`.

> [!important]+ Original evidence rule
>
> Do not pretty-print or reformat the source JSON. Do not add fields to it. Hash it first, then copy it, then parse the copy.

In cloud collection there is no physical source device to hash. The export file is the evidence. Its hash protects the file from change. See [[Forensic-Acquisition-Verification]].

## Step-by-Step Procedure

1. Stage the synthetic export and record UTC time.
2. Read the README for fictional provider, region, and account details.
3. Hash each export file.
4. Store the export files read-only in evidence storage.
5. Create working copies from the export files.
6. Verify working copy hashes.
7. Parse the working copy to count events and list event types.
8. Write the collection record with provider metadata and hashes.
9. Write a report separating observation, interpretation, and assumption.
10. Confirm the source files are unchanged.

## Commands and Code

Each block is followed by an explanation. Validation status: `NOT_TESTED`. All output shown is illustrative and was not produced by executing commands in this environment.

### Inspect the export file structure

```bash
head -n 20 /work/lab-cloud/source/CLD-001-control-plane.json
```

Purpose: view the start of the JSON file. Installation: any Linux shell. Expected output: the first lines of a JSON document. Interpretation: identify top-level keys such as `Events`. Errors: binary output suggests a wrong file. Limitations: `head` shows only the beginning; validate the whole file later.

### Hash the export files

```bash
cd /work/lab-cloud/source
sha256sum *.json README.txt \
  > /work/lab-cloud/records/exports.sha256
```

Purpose: record integrity for each export file. Installation: GNU coreutils. Expected output: a manifest with hashes and file names. Interpretation: store the manifest outside the source directory. Limitations: the manifest does not prove the export was complete at the provider.

### Create and verify working copies

```bash
cp /work/lab-cloud/source/*.json /work/lab-cloud/working/

cd /work/lab-cloud/working
sha256sum -c /work/lab-cloud/records/exports.sha256
```

Purpose: copy files for analysis and verify them. Expected output: `OK` for each JSON file. Interpretation: a match allows analysis to begin. Limitations: `README.txt` is not copied here, so its entry will fail if included in the check; copy it too or check only JSON files.

### Parse the working copy

```python
"""
Objective: summarize event types in a synthetic cloud audit export.
Dependencies: Python 3.11+ standard library.
Installation: none required.
Validation status: NOT_TESTED. Illustrative example.
"""
import json
from collections import Counter
from pathlib import Path

path = Path("/work/lab-cloud/working/CLD-001-control-plane.json")
data = json.loads(path.read_text(encoding="utf-8"))
events = data.get("Events", []) if isinstance(data, dict) else data
counts = Counter(event.get("EventName", "unknown") for event in events)
for name, count in sorted(counts.items()):
    print(f"{name}: {count}")
print(f"Total events: {len(events)}")
```

Purpose: count events by name. Structure: `json.loads` parses the file; `Counter` tallies event names. Expected output: a list of event names with counts and a total. Interpretation: compare with the scenario description in the README. Error handling: a malformed JSON file raises `json.JSONDecodeError`; a production script should catch it. Limitations: event names alone do not prove who acted. Evidence-integrity implications: this reads the working copy only.

### Validate JSON before parsing

```bash
python3 -m json.tool /work/lab-cloud/working/CLD-001-control-plane.json \
  > /dev/null && echo VALID_JSON
```

Purpose: check that the file is valid JSON. Installation: Python 3.11+. Expected output: `VALID_JSON` on success. Interpretation: invalid JSON suggests a corrupted export. Limitations: validity does not prove completeness.

### Cloud collection record excerpt

```yaml
evidence_id: "CLD-001"
provider: "fictional lab provider"
service: "control-plane audit log"
region: "lab-region-1"
account_or_subscription: "lab-account"
time_range_utc: "2026-11-27T00:00:00Z/2026-11-27T23:59:59Z"
interface: "local synthetic export"
tool: "cp and sha256sum"
tool_version: "illustrative"
export_time_utc: "illustrative"
hash_algorithm: "SHA-256"
hash_value: "illustrative-placeholder"
verification_status: "pending"
```

Never fabricate hash values. Use real measured values in a real lab.

## Expected Output

The learner should produce:

- `records/exports.sha256` with hashes for each source file.
- `working/` copies of the JSON files.
- A printed summary of event names and counts.
- A written collection record with provider metadata.
- A short report separating observation, interpretation, and assumption.

Illustrative parser output (not real data):

```text
ConsoleLogin: 3
CreateBucket: 1
PutObject: 2
Total events: 6
```

The values above are illustrative. Record real output from the supplied dataset.

## Technical Explanation

Cloud evidence usually arrives as an export through a console, command-line interface, or API. The examiner cannot image provider infrastructure. The export file becomes the evidence, and its hash protects it. Provider metadata such as region, account, and time range is essential because the file alone may not describe its scope.

This lab uses local synthetic files to avoid real cloud access. The workflow mirrors real collection: stage the export, hash it, store it read-only, copy it, and parse the copy. Parsing can reformat data, so it must never touch the file of record.

Control-plane logs record management actions. An event name such as `ConsoleLogin` indicates an action was recorded by the provider. It does not prove who performed it. Identity can be spoofed or shared. See [[Cloud-Evidence-Collection]].

### Extended technical notes

A JSON file is structured text with keys and values. Cloud providers use JSON for many exports because it is machine-readable. An examiner can validate a JSON file with a parser before analysis. A file that parses is not necessarily complete. Completeness depends on the export request, the time range, and pagination. Record those separately from the parse result.

In this lab the export is local and synthetic. That choice avoids real credentials and real personal data. The workflow still mirrors real collection: stage the export, hash it, store it read-only, copy it, and parse the copy. A real collection would add provider, region, account, and legal hold details. Those fields are present in the record so the habit is formed.

Event names such as `ConsoleLogin` or `CreateBucket` are labels assigned by a provider. They describe a recorded action. They do not identify a human actor. An identity in a log may be shared, assumed through a role, or compromised. Corroboration from sign-in logs and network evidence is needed before attribution. See `Log-Analysis/Cloud-Audit-Logs.md`.

`Get-FileHash` style hashing on Linux uses `sha256sum`. The algorithm must be stated in the record. A provider may supply its own checksum. Record it if present, but do not treat it as an independent verification. An independent hash is computed by the examiner from the received file.

`json.tool` validates structure by parsing and reformatting. Reformatting changes bytes, so validation must run on a working copy, never on the file of record. This is a small but important discipline. Many examiners have altered evidence by pretty-printing it in place.

### Glossary for this lab

JSON stands for JavaScript Object Notation, a structured text format. Control plane refers to management actions on a cloud service. Event is a recorded action. Pagination is the return of results in pages. Region is a geographic area where a provider operates resources. Account or subscription is the container that owns resources. Hash is a fixed-length value computed from data. Working copy is a duplicate used for analysis. Collector artifact is a change caused by the examination. Illustrative output is example text not produced by a real run.

### Why provider metadata matters

A file named `control-plane.json` could come from any provider, region, or account. Without metadata it cannot be interpreted. The record supplies the context the file lacks. It also lets a reviewer ask the right question: did the export cover the right window, and were all pages retrieved? A hash alone cannot answer either question. The combination of metadata and hash is what makes a cloud export useful as evidence.

### Common lab mistakes and how to avoid them

Mistake one: contacting a real cloud provider. This lab uses local synthetic files only. No real credentials are needed or permitted.

Mistake two: editing the source JSON to make it valid. Pretty-printing changes bytes. Validate and parse a working copy instead.

Mistake three: forgetting provider metadata. A JSON file without provider, region, account, and time range cannot be interpreted. Record all fields.

Mistake four: ignoring pagination in a real export. A first page is not the whole result. Retrieve all pages or record the gap.

Mistake five: treating an event name as a person. `ConsoleLogin` records an action by an identity, not a human. Seek corroboration before attribution.

Mistake six: skipping hash verification. Hash the export, store it read-only, and verify the working copy before parsing.

Mistake seven: treating a valid parse as proof of completeness. Structure says nothing about missing events. State the limit.

Mistake eight: copying illustrative parser output into the report. Use measured output and label any example clearly.

### Closing note

Cloud collection replaces physical imaging with supported exports and metadata. The learner should finish this lab able to explain why the export file is hashed, why provider and region are recorded, and why parsing happens on a copy. The synthetic dataset avoids real credentials, but the discipline is the same as a real case. An event name records an action, not a person, and attribution requires corroboration from other sources. A valid JSON parse says nothing about completeness. State those limits in the report and keep original exports untouched. See [[Cloud-Evidence-Collection]] for the full set of collection rules.

### Final reminder

Cloud evidence depends on context more than any other source in this module. The same JSON structure could come from any provider, region, account, or time range. Before closing the lab, confirm that your record states all of them, along with the interface, tool version, export time, and hash. Confirm that the source files were never edited and that parsing used a working copy. Confirm that every interpretation names its alternatives. A reviewer who can answer those questions from the record has a usable examination; one who must ask has an unfinished one.

### One last check

Recompute the hash of each source export and compare it with the manifest. Write the result and the UTC time in the case record. A final check closes the loop between collection and reporting and shows that the files of record stayed unchanged throughout the exercise.

## Evidence Interpretation

Observation: the export contains three `ConsoleLogin` events. Interpretation: the provider recorded three login events in the window. Assumption: the same person performed them. The learner must not make that claim without identity corroboration.

Observation: a `CreateBucket` event appears. Interpretation: a bucket creation was recorded. Assumption: it was malicious. It may be normal administration. Offer alternatives.

Observation: the file has a valid JSON structure. Interpretation: it parses. Assumption: it contains every event from the provider. Pagination or retention limits may mean otherwise. State uncertainty.

## Alternative Explanations

- Missing events may reflect a limited export window or provider pagination.
- An event with an unexpected account may reflect a role assumption, not an attacker.
- A timestamp that seems wrong may reflect timezone conversion.
- A malformed file may be a copy error rather than provider corruption.
- An unusual event name may be normal for the fictional provider in the scenario.

List alternatives for each finding and mark uncertainty explicitly.

## Validation Procedure

1. Confirm each source file hash matches the manifest.
2. Confirm working copy hashes equal source hashes.
3. Confirm the JSON files parse successfully.
4. Confirm the collection record lists provider, service, region, account, time range, interface, tools, versions, and hashes.
5. Confirm the source directory was not modified.
6. Confirm the report separates observation, interpretation, and assumption.
7. Have a second learner recompute one hash independently.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

- No real cloud provider is contacted, so API behavior and rate limits are not practiced.
- The export is synthetic and small.
- A hash cannot prove the export was complete at the provider.
- Provider timestamp resolution and timezone handling are simulated.
- All output is illustrative and was not generated in this environment.


## Troubleshooting

If a volatile artifact is missing, record the collection order and the time gap. Do not infer that the artifact never existed. A permission error usually means the collector lacks the required lab privileges.

## Cleanup Instructions

1. Keep the export files and records until the report is reviewed.
2. Do not edit the source files.
3. Discard working copies after the report if requested.
4. Delete any temporary scripts that are no longer needed.
5. Confirm no real cloud credentials were used or stored.
6. Keep the collection record with the case files.

## Review Questions

1. Why is cloud evidence collected through supported interfaces rather than physical imaging?
2. What metadata must accompany a cloud export?
3. Why is the export file hashed rather than a source device?
4. Why must parsing happen on a working copy?
5. What does a `ConsoleLogin` event prove, and what does it not prove?
6. Why must alternatives accompany every interpretation?

## References

- [NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST Cloud Computing Forensic Science Challenges (NISTIR 8006)](https://csrc.nist.gov/pubs/ir/8006/final) — NIST. Accessed 2026-11-27.
- [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) — Amazon Web Services. Accessed 2026-11-27.
- [Google Cloud Audit Logs overview](https://cloud.google.com/logging/docs/audit) — Google LLC. Accessed 2026-11-27.
- [SWGDE Best Practices for Computer Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
