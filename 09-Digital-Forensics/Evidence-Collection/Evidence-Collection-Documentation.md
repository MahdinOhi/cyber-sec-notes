---
title: Evidence Collection Documentation
aliases:
  - Collection Documentation
  - Acquisition Records
tags:
  - digital-forensics
  - evidence-collection
  - documentation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Collection Concepts and Workflows
---

# Evidence Collection Documentation

Evidence collection documentation is the written and structured record of what was collected, how, by whom, and under what conditions. Good documentation makes the work repeatable and defensible.

> [!info]+ Key idea
>
> If an action is not recorded, it cannot be explained later. Record identifiers, times, timezones, methods, tools, hashes, and every transfer at the moment they happen.

Documentation supports [[Forensic-Documentation]], [[Evidence-Collection-Records]], and [[Chain-of-Custody-Documentation]]. This note focuses on the collection stage.

```mermaid
flowchart TD
  ID["Assign evidence identifier"] --> TIME["Record UTC time and timezone"]
  TIME --> METHOD["Record method tool and version"]
  METHOD --> HASH["Record hash and verification status"]
  HASH --> STORE["Record storage transfers and examination"]
```

The diagram lists the fields that make a collection record usable. Missing any field leaves a gap in the chain.

---

## Fundamentals

### Why documentation matters

Collection happens once. If the record is missing, an examiner cannot recreate the conditions. Documentation:

- Shows what was collected and what was not.
- Proves the chain of custody from source to analysis.
- Lets another examiner repeat or challenge the work.
- Separates fact from interpretation.
- Protects the investigation against doubt.

### What must be recorded

For each item collect:

- Evidence identifier.
- Source and exact location.
- Collector name and role.
- Date, time, and timezone of collection.
- Acquisition method and why it was chosen.
- Tool name, version, and settings.
- Hash algorithm and value.
- Verification status.
- Storage location.
- Transfer history.
- Examination history.

This list matches the evidence integrity rule in [[Evidence-Integrity]].

### Observation, interpretation, assumption

Every note should separate three things:

- Observation: what was directly seen or measured.
- Interpretation: what it may mean.
- Assumption: what is taken as true without proof.

Keeping them separate prevents an examiner from presenting a guess as a fact. See [[Forensic-Hypothesis-Development]].

### Forms of documentation

Documentation takes several forms:

- Handwritten notes made at the scene.
- Structured forms and templates.
- Command logs and tool output.
- Photographs and diagrams.
- Hash manifests and verification reports.
- Transfer and access logs.

Use more than one form when the evidence is important. [[Evidence-Intake-Form-Template]] and [[Evidence-Integrity-Verification-Report-Template]] are reusable templates in this domain.

---

## Technical internals

### Identifiers

An evidence identifier must be unique and stable. A common pattern combines case number, item number, and date, such as `CASE-20261127-E02`. Record the identifier on the item label, in the collection record, and in every file name. Avoid reusing identifiers. See [[Evidence-Identification-CoC]].

### Time recording

Use Coordinated Universal Time (UTC) for all records. Also record the original timezone of any device or log. Record the clock source and any known offset. Do not write "the file was created at 9 am" without a timezone. See [[Timezones]] and [[Clock-Synchronization]] in the log analysis domain, referenced by path text.

### Tool and version records

Tool versions change output. Record the exact version, the operating system, and relevant settings. For a command-line tool, save the full command string. For a graphical tool, record the options selected. A tool whose version is unknown weakens the record.

### Hash manifests

A hash manifest lists file names and hash values. Store it separately from the files it describes. Protect the manifest itself with a hash or signature. [[Cryptographic-Hashing]] and [[Hash-Manifest-Lab]] explain manifests.

### Secure records

Documentation is itself evidence. Store it with access control and backups. Do not edit original notes after the fact without recording the change. If a correction is needed, add a dated correction entry rather than erasing the original text. [[Digital-Evidence-Audit-Trails]] covers audit records.

---

## Forensic analysis

### Observable evidence in records

Documentation records are observable evidence about the process. They show what the examiner did, not what the suspect did. A collection record stating that a device was unlocked at 09:00 UTC is an observation about the collection context.

### Artifacts created by documentation

Writing notes creates files and may change timestamps on the collector's system. Keep documentation on a separate system from evidence where possible. Record that documentation was created, so the examiner's own files are not confused with evidence.

### Supported and unsupported conclusions

From a complete record the examiner can state what was collected and verified. The examiner cannot claim that the record proves the evidence was untouched before collection. Records describe the examination process; they are not proof of the underlying event.

### Alternative explanations

A missing record may mean an oversight, a lost file, or an action that was never performed. A timestamp that differs between systems may reflect clock drift. state these alternatives.

### Reliability and correlation

Reliability improves when records are made at the time of action and reviewed by a second person. Correlate collection records with transfer logs and tool logs. [[Evidence-Transfer]] and [[Evidence-Examination-Records]] describe the wider record chain.

---

## Practical implementation

The following examples are illustrative and were not executed. Validation status: `NOT_TESTED`.

### A structured collection record

```yaml
evidence_id: "CASE-20261127-E02"
item_description: "lab test SSD, disposable"
source_location: "lab bench A, sealed container 20261127-02"
collector: "lab operator"
collection_utc: "2026-11-27T10:15:00Z"
source_timezone: "UTC"
method: "dead acquisition through hardware write blocker"
tool: "illustrative imaging tool"
tool_version: "illustrative"
settings: "raw image, SHA-256"
source_hash: "illustrative-placeholder"
image_hash: "illustrative-placeholder"
verification_status: "pending"
storage_location: "/evidence/CASE-20261127-E02/"
transfers: []
examination_history: []
```

Purpose: capture the required fields in one place. Expected output: a YAML file. Interpretation: empty lists for transfers and examination show that nothing has happened yet; fill them as work proceeds. Limitation: never fabricate hash values.

### Appending a transfer entry

```yaml
- from: "lab bench A"
  to: "evidence locker 2"
  utc: "2026-11-27T10:40:00Z"
  custodian: "lab operator"
  hash_checked: true
  hash_match: true
```

Purpose: document movement of evidence. Expected output: an entry added to the `transfers` list. Interpretation: a true hash match supports integrity during transfer. Limitation: this is a record, not a physical seal.

### Saving command output as a log

```bash
# Capture the exact commands and output used during collection.
{
  echo "date: $(date -u +%Y-%m-%dT%H:%M:%SZ)"
  echo "command: sha256sum /dev/sdb"
  sha256sum /dev/sdb
} | tee /work/case-20261127-001/logs/collection.log
```

Purpose: preserve a command log. Installation: any Linux shell. Expected output: a text log with the UTC time, command, and hash. Interpretation: the log shows exactly what was run. Limitation: shell history can be edited; protect the log file. Forensic relevance: keep the log with the case record.

### Manifest from a log

```python
"""
Objective: parse a simple collection log and list the hashes it contains.
Dependencies: Python 3.11+ standard library.
Installation: none required.
Validation status: NOT_TESTED. Illustrative example.
"""
from pathlib import Path

log = Path("/work/case-20261127-001/logs/collection.log").read_text(encoding="utf-8")
for line in log.splitlines():
    if line.startswith("command:") or len(line.split()) == 2:
        print(line)
```

Structure: the script reads the log and prints command lines and hash lines. Limitations: a real parser should validate format and protect the log from change.

---

## Advanced

### Automated record generation

A script can create a collection record skeleton from command-line arguments. Use it to reduce missing fields, but always review the output.

```python
"""
Objective: build a collection record skeleton with required fields.
Dependencies: Python 3.11+ standard library.
Installation: none required.
Validation status: NOT_TESTED. Illustrative example.
"""
from datetime import datetime, timezone

def skeleton(evidence_id: str) -> dict:
    return {
        "evidence_id": evidence_id,
        "collector": "fill in",
        "collection_utc": datetime.now(timezone.utc).isoformat(),
        "source": "fill in",
        "method": "fill in",
        "tool_version": "fill in",
        "hash_algorithm": "SHA-256",
        "hash_value": "fill in after measurement",
        "verification_status": "pending",
    }

print(skeleton("CASE-20261127-E03"))
```

Structure: `skeleton` returns a dictionary with all required fields. Limitations: placeholders must be replaced with real values; never leave invented hashes.

### Cross-source documentation

Document how sources relate. A note that a packet capture was taken at the same time as a remote process listing enables later correlation. Use UTC and record each source's timezone. See [[Network-Evidence-Acquisition]] and [[Remote-Evidence-Collection]].

### Cloud documentation

For cloud collection record provider, service, region, account, time range, interface, and tool version. [[Cloud-Evidence-Collection]] lists these fields. The export file is the evidence; the record explains how it was obtained.

### Anti-forensic considerations

If records are missing, state that clearly rather than reconstructing from memory. A gap in documentation is itself a finding about the process. Record the gap and its effect on confidence.

### Long-term preservation

Store documentation with the evidence and keep backups. Records may be needed years later. Use stable formats and avoid proprietary tools where possible. [[Evidence-Preservation-Strategy]] covers long-term handling.

---

## Summary

Documentation records what was collected, how, and by whom. Capture identifiers, UTC times, timezones, methods, tools, hashes, verification, storage, transfers, and examination history. Make records at the time, separate observation from interpretation, and never fabricate values.

## Record Quality, Review, and Correction

A record is useful only if it is complete and reviewable. This section gives a quality process for collection documentation.

### Completeness check

A complete collection record answers who, what, when, where, how, and with what tool. Check that the evidence identifier appears on the item, in the file name, and in the record. Check that the source location is specific enough to find the item again. Check that the collector is named. Check that times are in Coordinated Universal Time and that original timezones are recorded. Check that the method and its reason are stated. Check that tool name and version are present. Check that the hash algorithm, value, and verification status are present. Check that storage and transfers are recorded. A missing field is filled with a real value or marked as unknown; it is never guessed.

### An example of a filled record

A lab record might read: evidence identifier `CASE-20261127-E02`; source `lab test SSD in sealed container`; collector `lab operator`; collection time `2026-11-27T10:15:00Z`; timezone UTC; method `dead acquisition through hardware write blocker`; reason `preserve volatile metadata and unallocated space`; tool `imaging tool, version recorded`; hash algorithm SHA-256; verification status verified after comparison; storage `evidence locker 2`. Every field is concrete. No value is invented. Compare this with an empty template to see the difference between a form and a record.

### Corrections

Mistakes in notes happen. Correct them with a dated entry that states the original value, the corrected value, and the reason. Never erase the original text in a way that hides the change. A correction entry protects the integrity of the documentation itself. If a hash value was recorded incorrectly, record both the incorrect and correct values, explain how the error was found, and re-verify the file. See [[Digital-Evidence-Audit-Trails]].

### Review checklist

A second person should review the record before the case closes. The reviewer checks identifiers, times, timezones, tool versions, hashes, verification status, storage, transfers, and examination history. The reviewer also checks that observation, interpretation, and assumption are separated. Any gap is returned to the collector with a specific question. A review that only checks spelling is not a quality review.

### Digital versus handwritten records

Handwritten notes are made at the scene and later transcribed. Preserve the original notes; do not discard them after transcription. Digital records are easier to search but can be edited without trace. Protect them with access control and backups. If a digital record is changed, keep a version history. Both forms are evidence of the process. [[Evidence-Storage]] describes custody controls.

### A worked documentation exercise

A lab collects a network capture. The examiner writes the identifier, interface, filter, snap length, tool version, UTC start and end, timezone, hash algorithm, and hash value in one record. A second examiner reads only the record and successfully identifies the file and reproduces the settings on a synthetic replay. That is the test of a good record: another person can understand the collection without asking the collector. If the second examiner must guess, the record is incomplete.

### Limits of documentation

A record describes the process; it does not prove the evidence is authentic. A complete record with matching hashes cannot show that the source was correct before collection. State that limit in the report. Documentation reduces uncertainty but does not remove it.

## Key Terms and Guided Review

### Glossary

Access log is a record of who opened or viewed evidence. It is part of the examination history.

Chain of custody is the documented sequence of custody, transfers, and access. Collection records are its first link.

Collection record is the structured description of what was collected, how, by whom, and under what conditions.

Correction entry is a dated note that changes an earlier value while preserving the original. Never erase the earlier entry silently.

Evidence identifier is a unique label assigned to an item. It appears on the item, in file names, and in records.

Examination history is the list of tools and analyses applied to an item. It supports repeatability.

Hash manifest is a list of files and hash values. It accompanies the collection record.

Legal hold is an instruction to preserve data. Its identifier and scope belong in the record when applicable.

Original timezone is the timezone configured on the source. Record it alongside the UTC time.

Prototype record is a draft form. A filled record must replace every placeholder with real or explicitly unknown values.

Reviewer is a second person who checks the record for completeness and consistency. A review is not a spelling check.

Structured form is a record with fixed fields. It reduces omissions compared with free text.

Timezone is an offset from Coordinated Universal Time. All analysis times should be normalized to UTC.

Tool version is the exact release of a tool used in collection. Output can change between versions.

Transfer entry is a record of movement from one location or custodian to another, with time and hash check.

### Guided review questions

Question one: what must a collection record contain at minimum? Guidance: identifier, source, collector, UTC date and time, timezone, method, tool and version, hash algorithm and value, verification status, storage, transfers, and examination history.

Question two: why write times in UTC? Guidance: it allows correlation across sources in different timezones. Record the original timezone separately.

Question three: how should an incorrect hash value be corrected? Guidance: add a dated correction entry with the old value, new value, and reason, then re-verify the file.

Question four: why preserve handwritten notes after transcription? Guidance: they are original evidence of the process and may contain information not copied.

Question five: what makes a review useful? Guidance: checking every required field, hash, and separation of observation from interpretation, then returning gaps to the collector.

Question six: why record the tool version? Guidance: output and behavior change between releases. Without the version the work is harder to repeat.

Question seven: what does a record not prove? Guidance: it does not prove the evidence was authentic or complete before collection. State that limit.

## Extended Documentation Workflow

A complete record is built through a sequence of small entries. The following workflow expands the field list into actions.

1. Before collection, open a record for the case and assign identifiers for each expected item. The identifier is written on the label, used in the file name, and entered in the record.

2. Record the authorization details: who authorized collection, the scope, the systems or items named, and the date. This context explains why the action was lawful.

3. At the scene, photograph the item in place if the method allows it. Record the physical condition, any visible damage, and the location. A description without a photograph may be challenged later.

4. Record the collector's name and role. If several people collect, record who performed each action. A general phrase such as "the team" is not specific enough.

5. Write the UTC date and time of collection. Also record the timezone of the source and the clock source. If the source clock was wrong, say so and give the offset.

6. Describe the acquisition method in one precise sentence. State whether it was live or dead, physical or logical, and what tool performed it. The method must be consistent with the item's nature.

7. Record the reason for the method. A choice between live and dead acquisition affects what data survives. Explaining the reason makes the choice reviewable.

8. Write the tool name and exact version. Add relevant settings such as block size, filter, snap length, or mount options. Output can change between versions and settings.

9. Record the hash algorithm and value. If a source hash and an image hash were computed, record both and the comparison result. Never copy a value from an example.

10. Record verification status as verified, pending, or failed. A blank status is a gap. If verification failed, record what happened and what was done next.

11. Record the storage location and the custodian who controls it. Include the physical container or logical volume. A file path alone may be ambiguous if the volume is not named.

12. Add a transfer entry for every movement. Include from, to, UTC time, custodian, and hash check result. A transfer without a hash check is still recorded, with that fact stated.

13. Add an examination entry for every tool run on a working copy. Include the tool, version, command or options, and the UTC time. This history supports repeatability.

14. Separate observation, interpretation, and assumption in narrative notes. Write them as three labelled lines when the point matters. This discipline prevents a guess from becoming a fact in the report.

15. Make corrections with dated entries. State the original value, the corrected value, and the reason. Preserve the original text.

16. Have a reviewer check the record against this workflow. The reviewer should be able to identify the item, reproduce the settings, and find every transfer. Any gap returns to the collector.

17. Preserve the record with the case. Keep handwritten originals and digital versions. Protect digital records with access control and backups. See [[Evidence-Storage]].

The length of this workflow reflects the amount of context a collection produces. A hash without an identifier, a method without a reason, and a time without a timezone are each incomplete. The record is what turns a technical action into a reviewable forensic step.

## References

- [NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Best Practices for Computer Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI Guidelines on Best Practice for Forensic Science Providers](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
