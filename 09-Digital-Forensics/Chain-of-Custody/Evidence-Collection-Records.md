---
title: Evidence Collection Records
aliases:
  - Collection Records
  - Evidence Intake Documentation
tags:
  - digital-forensics
  - chain-of-custody
  - documentation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Collection Records

> [!info]+ Key idea
>
> A collection record captures what was taken, from where, by whom, when, and with which tool at the moment of collection. It is the first link in the chain, and every later record depends on the accuracy of this one.

## 1. Fundamentals: what a collection record is

A collection record is the first formal document about an item of evidence. It is created when the item is taken into control. The record joins the identifier and description to the source, the collector, the time, the method, and the initial hash. Later forms refer back to it. If the collection record is vague, every later record inherits the vagueness.

The record answers six questions. What was collected? Where did it come from? Who collected it? When was it collected? How was it collected? Why was it collected? The "why" is usually the case reference and the authority under which collection happened. Answering all six keeps the record complete.

A beginner example: an examiner collects a hard drive from a training lab. The record states identifier `EX2026-EV-0011`, description "fictional 1 TB drive", source "lab bench 7", collector "Examiner 1 (fictional)", time "2026-11-27T10:05:00Z", method "bitstream acquisition with a write blocker", tool "training imager v1.2", and a SHA-256 hash. A reviewer can read this and know exactly what happened at the first moment of custody.

The record is made at collection, not later. A form filled from memory hours afterwards is less reliable. Details such as power state, visible damage, and connector type are easy to forget. The discipline of writing at the moment is more valuable than a perfect template completed later.

### Collection record versus intake record

Two documents are often confused. The collection record is created by the collector at the scene or source. The intake record is created by the storage custodian when the item is accepted into storage. The collection record describes acquisition. The intake record confirms receipt. Both are needed. The intake record is covered by [[Evidence-Intake-Form-Template]] and by [[Evidence-Storage]].

## 2. Technical internals: fields, structure, and recording

A collection record contains a fixed set of fields. The table below lists them with a short explanation. Fields marked as required should never be left blank without a written reason.

| Field | Required | Purpose |
|---|---|---|
| Evidence identifier | Yes | Links all later records |
| Case reference | Yes | Groups the item in the investigation |
| Item description | Yes | Distinguishes the object |
| Category | Yes | Selects handling rules |
| Source location | Yes | Establishes provenance |
| Source custodian | Yes | Records who released the item |
| Collector | Yes | Assigns responsibility |
| Date and time with timezone | Yes | Orders events |
| Clock source | Recommended | Explains the time value |
| Condition and power state | Yes | Separates existing from caused state |
| Acquisition method | Yes | Explains what was captured |
| Tool name and version | Yes | Supports repeatability |
| Hash algorithm and value | Yes | Provides integrity baseline |
| Verification status | Recommended | States whether the hash was checked |
| Storage destination | Yes | Shows where the item went first |
| Authority or scope | Yes | Confirms authorization |
| Notes and photographs | Recommended | Adds context |

### Writing condition

Condition must be written as observation. Examples of good entries are "case scratched on lower left", "device powered on when found", and "no visible labels on outer case". Examples of poor entries are "device looked suspicious" and "probably tampered with". The first set can be checked by a reader. The second set mixes interpretation into a field meant for facts.

Power state matters for digital devices. A powered-on phone may hold data in memory that is lost on shutdown. The record should state the observed state and the action taken. Do not write an instruction to change the state unless the procedure allows it. The record describes what happened; it does not teach a destructive step.

### Time, timezone, and clock source

Write the time in UTC when possible, for example `2026-11-27T10:05:00Z`. The `Z` means zero offset from UTC. If local time is used, include the offset, such as `+02:00`. State the clock source: wall clock, laboratory instrument, or system clock. A time from a system clock may be wrong if the clock drifted. The record states what the clock showed; it does not claim that the clock was correct.

File timestamps inside the item are separate observations. They describe the file system, not the time a person acted. Keep them out of the collection record's time field. See [[Evidence-Identification-CoC]] for the identifier rules and [[Digital-Evidence-Integrity-CoC]] for integrity concepts.

### An example record

The YAML below uses fictional values only. The hash shown is a placeholder and must never be copied into a real record.

```yaml
evidence_id: EX2026-EV-0011
case_reference: EX2026
category: storage
description: "Fictional 1 TB drive, grey case"
source_location: "Lab bench 7"
source_custodian: "Lab supervisor (fictional role)"
collector: "Examiner 1 (fictional role)"
collected_utc: "2026-11-27T10:05:00Z"
clock_source: "Laboratory clock synchronized to UTC"
condition: "Case scratched at lower left, device powered off"
acquisition_method: "Bitstream acquisition through write blocker"
tool: "training imager v1.2"
hash_algorithm: "SHA-256"
hash_value: "illustrative-placeholder-not-a-real-hash"
verification_status: "pending review"
storage_destination: "Shelf A, bag SEAL-0011"
authority: "Authorized training exercise EX2026"
```

The workflow from identification to storage is shown below. Each arrow is a step that must be recorded before the next step begins.

```mermaid
flowchart TD
  A["Confirm authority and scope"] --> B["Assign evidence identifier"]
  B --> C["Photograph and describe condition"]
  C --> D["Select acquisition method and tool"]
  D --> E["Compute initial hash value"]
  E --> F["Write and sign collection record"]
  F --> G["Seal and deliver to storage"]
```

## 3. Forensic analysis: reading a collection record critically

A reviewer treats the record as an observation. It states that the collector wrote certain values at a certain time. It does not prove that every value is correct. Interpretation begins when the reviewer compares the record with other sources: photographs, the case register, the tool log, and the hash of the acquired image.

Supported conclusions come from agreement between sources. If the photograph shows the described scratch, if the register shows the same identifier, and if the tool log names the same version, the reviewer can say that the record is consistent with those sources. Unsupported conclusions go beyond the record. A reviewer cannot say that the item was untouched before collection, because the record begins at collection.

Alternative explanations should be stated when sources disagree. A tool version mismatch may mean a typo or a different tool used for a second image. A hash placeholder in a record may mean a draft was filed by mistake. A missing condition entry may mean the collector forgot or the item was not inspected. The reviewer should list these and say which is supported.

A matching hash has a specific meaning here. If the hash in the collection record matches the hash of the stored image, that supports integrity from collection to storage. It does not prove authenticity or correct collection. The wrong drive could have been collected with a perfect hash. Source checks and photographs address that question.

### Worked scenario: a record with a placeholder hash

A training case files a collection record with the text `illustrative-placeholder-not-a-real-hash` in the hash field. The item is stored correctly, and the working copy is hashed later. The analyst compares the working copy hash with the placeholder and sees a mismatch.

The analyst does not conclude that the evidence changed. The analyst checks the acquisition tool log, which contains a real SHA-256 value. The analyst computes the hash of the stored image and compares it with the tool log value. The two match. The analyst writes a note stating that the collection record contains a placeholder, that the tool log holds the real baseline, and that the stored image matches the tool log. The note includes the time of the check and the analyst's role label.

The review now has a coherent explanation. The mismatch came from an incomplete record, not from a changed item. The analyst kept the original record and added a correction note rather than overwriting it. This preserves the audit trail. It also shows why verification status should be recorded: a record marked "pending review" tells the reader that the baseline was not yet confirmed.

Alternative possibilities were considered. The stored image could have changed. The tool log could have been mistyped. A different file could have been hashed. The analyst ruled these out by recomputing from the stored image and comparing with the tool log. The conclusion is limited to the stored image; it says nothing about the item before collection.

## 4. Practical implementation: validating a collection record

The script below checks a collection record for missing required fields and for an obvious placeholder hash. It is a training aid, not a validated tool.

Objective: catch incomplete records before they enter the case file.

Dependencies: Python 3 and the standard library. No installation is needed.

```python
REQUIRED = ["evidence_id", "case_reference", "source_location",
            "collector", "collected_utc", "acquisition_method",
            "tool", "hash_algorithm", "hash_value"]

def validate_record(record):
    problems = []
    for field in REQUIRED:
        value = str(record.get(field, "")).strip()
        if not value:
            problems.append(f"missing field: {field}")
    recorded = str(record.get("hash_value", "")).lower()
    if "placeholder" in recorded or "illustrative" in recorded:
        problems.append("hash value looks like a placeholder")
    if "T" not in str(record.get("collected_utc", "")):
        problems.append("collection time is not in ISO 8601 form")
    return problems

if __name__ == "__main__":
    sample = {
        "evidence_id": "EX2026-EV-0011",
        "case_reference": "EX2026",
        "source_location": "Lab bench 7",
        "collector": "Examiner 1 (fictional)",
        "collected_utc": "2026-11-27T10:05:00Z",
        "acquisition_method": "Bitstream acquisition",
        "tool": "training imager v1.2",
        "hash_algorithm": "SHA-256",
        "hash_value": "illustrative-placeholder-not-a-real-hash",
    }
    found = validate_record(sample)
    print("Record passes basic checks" if not found else "\n".join(found))
```

Code structure: `REQUIRED` lists the fields that must have a value. `validate_record` loops over the list, converts each value to text, and flags empty entries. It then looks for placeholder words in the hash and for an ISO 8601 marker in the time. The main block supplies a fictional sample that deliberately fails one check.

Execution: save as `validate_record.py` and run `python validate_record.py`. Expected output is one line: `hash value looks like a placeholder`. Interpretation: the record must be completed with a real hash from the acquisition tool before it is filed.

Error handling: the function does not raise on a missing dictionary key because `record.get` supplies an empty string. Limitation: the script cannot tell whether a hash value is correct. It only spots an obvious placeholder. It does not check timezones, signatures, or authority. Validation status: NOT_TESTED.

Evidence integrity implication: validation reads record data only. It must be run on a copy if the original record is stored on read-only media. Passing the check does not prove the record is accurate; it only shows that required fields are present.

## 5. Advanced practice: records across many items and sources

Large incidents produce many collection records. Manual forms become slow and inconsistent. Teams use a register that enforces required fields and rejects duplicate identifiers. The register writes its own audit trail of who created or changed a record. This protects the records from silent edits.

Different sources need different method notes. A bitstream image of a disk, a logical export from a phone, a memory dump, and a cloud export are captured by different tools. Each record should name the method and its limit. A logical export does not include deleted data. A memory dump is a snapshot at a moment. A cloud export reflects what the provider supplied. Writing these limits at collection prevents overclaiming later.

Encrypted evidence adds a limit. The record can state that a device was locked and that no content was extracted. The hash covers the acquired data, not the plaintext. The report must keep the same limit. See [[Evidence-Return-and-Disposal]] for how the chain closes.

Research topics include automated capture of tool versions and automatic hashing at acquisition. These reduce human error but do not replace the collector's observation of condition. The core rule remains: write what happened at the moment it happened.

## Common mistakes at collection

The following mistakes appear often in training exercises. Each has a practical fix that belongs in the record itself.

1. Recording a time without a timezone. A reviewer cannot place such a time in order against a time from another site. Write UTC with a `Z` suffix or include an offset such as `+02:00`.
2. Writing the tool name without the version. A tool may change its output between versions. Record both.
3. Describing condition with a conclusion. Write "case scratched" rather than "tampered with". A conclusion belongs in analysis with support.
4. Copying a hash from memory. Compute the hash with a tool and copy the exact output. A single wrong character makes verification fail.
5. Filing a blank field with a dash. A dash does not say why the value is missing. Write "not observed" or "not applicable" with a reason.
6. Collecting the wrong item. Confirm source with a second method such as a photograph, a serial check, or a witness role.

These rules are small but they protect the record. A form filled with precise observations is more useful than a form filled with confident guesses.

### Historical and professional context

Collection records grew from property logs used for physical evidence. Digital investigations added hashes and tool versions because digital items can be copied and changed without visible marks. ISO/IEC 27037 groups identification, collection, acquisition, and preservation as related activities. NIST SP 800-86 presents preservation and documentation as part of incident response, although that document is now old guidance. SWGDE publishes practice guidance for digital evidence. A learner should consult current local guidance for the exact form to use. The principles in this note are stable; the template is not universal.

## Why collection records fail in practice

Collection records fail for predictable reasons. Understanding those reasons helps an examiner write a record that survives review years later.

The first reason is haste. A collector who is processing several items at once may write one form and assume it covers all of them. Each item needs its own record. A single form that lists three drives cannot tell a reader which hash belongs to which drive. The fix is to write a short record per item at the moment of collection, even if the text is brief.

The second reason is reliance on tools to remember details. A forensic tool may log the tool version, the start time, and the hash. That log is useful, but it does not describe the scene. The collector must still record the source location, the visible condition, and the power state. A tool log and a collection record are complementary sources. A reviewer compares them. Agreement supports the record; disagreement raises a question that must be answered.

The third reason is unclear authority. A record should state why the item was collected and under what authorization. In a training lab, the authority is the exercise itself. In a real case, it may be a warrant, a consent, or a policy. The record does not need to reproduce the legal document. It needs to point to it. Without that link, a reviewer cannot tell whether the collection was authorized.

The fourth reason is mixing observation with conclusion. A collector who writes "suspicious laptop" has recorded an interpretation. A collector who writes "laptop, black case, powered on, no visible damage" has recorded observations. The second form is more useful because a reader can check it against a photograph. Conclusions can be written later in the analysis, with support.

## Cross-checking the collection record

A collection record becomes reliable when it agrees with independent sources. The examiner can perform a simple cross-check with four comparisons.

First, compare the identifier on the label with the identifier in the record and in the register. All three must match. Second, compare the description and condition with the collection photograph. If the record says the case was scratched, the photograph should show it. Third, compare the tool name and version in the record with the tool log. A mismatch may be a typo or a different tool used for a second acquisition. Fourth, compare the hash in the record with the hash produced by the tool. These checks are cheap and catch most errors.

When a cross-check fails, the examiner writes a note rather than changing the original record. The note states what was compared, what differed, and which source was treated as authoritative. For a hash, the tool output is normally the authoritative source because it was produced automatically. For a description, the photograph is usually stronger than memory. For an identifier, the register decides. The reasoning belongs in the note so a later reader can follow it.

A cross-check does not turn a weak record into a strong one. If the record has no hash field at all, there is nothing to compare. If the photograph is missing, the description cannot be checked. The examiner records the limitation. A report that says "collection record could not be cross-checked against a photograph" is more trustworthy than one that silently assumes the record is correct.

The same discipline applies to digital-only items. A cloud export has no photograph, but it has a provider log, an export file, and a hash. The record should name all three. A memory image has a capture time and a tool log. The record should name both. The principle is the same: one source states the claim, and a second source allows a check.

## Common misconceptions

| Misconception | Correction |
|---|---|
| Collection records can be completed at the end of the case | Write them at collection; memory loses detail. |
| A hash value proves the record is complete | It covers bits only, not fields or provenance. |
| Condition may include a suspicion | Write observations; keep interpretation for analysis. |
| File timestamps are the collection time | Record the clock time; treat file timestamps separately. |
| One form suits every acquisition method | State the method and its limits in each record. |

## Summary

Create the collection record at the moment of acquisition. Answer what, where, who, when, how, and why. Record condition as observation, state the clock source, and name the tool and version. Provide a real hash baseline and a verification status. A matching hash supports integrity after collection; it does not prove authenticity or correct collection. Correct errors with notes rather than overwriting records.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Python documentation: csv — CSV File Reading and Writing](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
- [RFC 3161: Time-Stamp Protocol](https://www.rfc-editor.org/rfc/rfc3161) — Internet Engineering Task Force. August 2001. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
