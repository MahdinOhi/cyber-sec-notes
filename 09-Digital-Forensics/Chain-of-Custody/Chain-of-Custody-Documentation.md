---
title: Chain of Custody Documentation
aliases:
  - Custody Documentation Set
  - Custody Forms and Manifests
tags:
  - digital-forensics
  - chain-of-custody
  - documentation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Chain of Custody Documentation

> [!info]+ Key idea
>
> Chain of custody documentation is the complete set of forms, logs, manifests, and reports that describe an item from collection to final disposition. The documents share one identifier and together form the proof of custody.

## 1. Fundamentals: the document set

No single form is a chain of custody. The chain is a set of documents that refer to the same item. Each document records one part of the history. A reviewer gathers them by identifier and reads them in time order.

The core set contains the collection record, the identification label record, the intake record, the transfer log, the storage record, the access log, the examination record, the integrity verification report, and the final disposition record. A manifest of hashes supports the integrity part. A failure or correction note may be added when needed.

A beginner example: an examiner collects a drive. The collection record names the source and hash. The label record shows the identifier that appears on the bag. The intake record shows acceptance into storage. The transfer log shows issue and return. The access log shows a file read. The examination record names the tool. The verification report states that the hash matched. The disposition record closes the case. Nine small documents tell the whole story.

### Documentation principles

Write at the moment of action. Use one identifier for one item. Write observations, not conclusions. Include time and timezone. Name the person or role. Correct with notes, not overwrites. Keep originals of records protected and separate from the evidence. These principles apply to every document in the set.

The seven reusable templates in this module implement these principles. They are linked at the end of this note and in the related notes list.

## 2. Technical internals: how documents link

Every document carries the item identifier in a prominent field. The identifier is the join key. A reviewer can search a paper file or a database by that value and retrieve all related records. A sub-identifier links derivatives to a parent.

The table below maps documents to the question each answers.

| Document | Question it answers |
|---|---|
| Collection record | What was taken and from where? |
| Identification label record | What code is on the item? |
| Intake record | Who accepted it into storage? |
| Transfer log | Who held it and when? |
| Storage record | Where is it now? |
| Access log | Who interacted with it? |
| Examination record | What was done to the working copy? |
| Integrity verification report | Did the hash match the baseline? |
| Disposition record | How did the chain end? |
| Manifest | Which files have which hashes? |

### Manifests

A manifest is a table of file names, hashes, sizes, and times. It is generated from a directory tree. A recursive manifest walks subdirectories so that every file is included. The manifest is stored outside the directory it describes. A reviewer uses it to confirm that files were not changed or lost.

A manifest has limits. It covers files that exist at generation time. A file added later is not in the manifest. A rename appears as a removal plus an addition. The manifest must be protected, because a person who can edit it can hide a change. Give it its own hash and store a copy in the case file.

### Document workflow

The diagram shows how documents accumulate over the life of an item. Each box is a document added to the case file.

```mermaid
flowchart TD
  A["Collection record"] --> B["Label record"]
  B --> C["Intake record"]
  C --> D["Transfer log entries"]
  D --> E["Storage record"]
  E --> F["Access log entries"]
  F --> G["Examination record"]
  G --> H["Verification report"]
  H --> I["Disposition record"]
  D --> J["Case file index"]
  H --> J
  I --> J
```

The case file index lists all documents and their locations. It is the entry point for a reviewer. A file without an index is hard to navigate even when the documents exist. See [[Digital-Evidence-Audit-Trails]] for the audit side.

## 3. Forensic analysis: reading the whole file

A reviewer reads documents as claims. Each claim should agree with the others. The identifier must be consistent. Times must be ordered. The seal number in the transfer log must match the storage record. The hash baseline in the collection record must match the verification report. The disposition record must follow the last transfer.

Interpretation is limited to what the documents and supporting sources show. A complete file supports the statement that custody was documented. It does not prove authenticity or correct collection. Source photographs and serial checks carry those claims.

Alternative explanations should be stated. A missing document may mean it was never created or it was filed elsewhere. A conflicting time may mean a clock error or a typing mistake. A verification report with no baseline reference may mean the baseline was lost. The reviewer should list these and seek support.

### Worked scenario: an index that omits a report

A case file has an index listing eight documents. A verification report exists in the folder but is not listed. A reviewer reads the index and concludes that no verification was performed. A later search finds the report.

The reviewer adds a note. The index was incomplete; the verification report exists and is dated before the examination record. The reviewer checks the hash values in the report against the baseline and confirms the match. The conclusion is revised: verification was performed, but the index failed to list it.

The lesson is that an index is a claim about completeness, not proof. A reviewer should sample the folder contents against the index. An examiner should update the index whenever a document is added. A matching hash supports integrity of the data; it does not repair an incomplete index.

## 4. Practical implementation: generating a recursive manifest

The Python example below walks a directory tree and writes a CSV manifest with file paths, sizes, and SHA-256 values. It reads files only and writes output to a separate location.

Objective: create a baseline manifest for a case folder without modifying the evidence.

Dependencies: Python 3 and the standard library. No installation is needed.

```python
import csv
import hashlib
import os

def sha256_file(path, chunk_size=1024 * 1024):
    digest = hashlib.sha256()
    with open(path, "rb") as handle:
        for chunk in iter(lambda: handle.read(chunk_size), b""):
            digest.update(chunk)
    return digest.hexdigest()

def build_manifest(root):
    rows = []
    for directory, subdirs, files in os.walk(root):
        subdirs.sort()
        for name in sorted(files):
            full = os.path.join(directory, name)
            relative = os.path.relpath(full, root).replace(os.sep, "/")
            rows.append({
                "path": relative,
                "size_bytes": os.path.getsize(full),
                "sha256": sha256_file(full),
            })
    return rows

def write_manifest(rows, output_path):
    fields = ["path", "size_bytes", "sha256"]
    with open(output_path, "w", newline="", encoding="utf-8") as handle:
        writer = csv.DictWriter(handle, fieldnames=fields)
        writer.writeheader()
        writer.writerows(rows)

if __name__ == "__main__":
    manifest = build_manifest("case_files")
    write_manifest(manifest, "manifests/baseline_manifest.csv")
    print(f"Manifest written with {len(manifest)} entries")
```

Code structure: `sha256_file` reads in chunks. `build_manifest` uses `os.walk` to visit every subdirectory, sorts names for stable output, and stores paths relative to the root with forward slashes. `write_manifest` writes a CSV with a fixed column order. The main block writes the manifest to a separate `manifests` folder.

Execution: save as `make_manifest.py`, place files under `case_files`, and run `python make_manifest.py`. Expected output is a line stating the number of entries. The CSV contains one row per file. Interpretation: the manifest is the baseline for later verification.

Error handling: an unreadable file raises a permission error. Limitation: the script follows the directory as it exists at that moment. It does not resolve symbolic links specially and does not record timestamps. Store the manifest outside the folder it describes. Validation status: NOT_TESTED.

Evidence integrity implication: the script reads evidence files only. Write derived output to a separate working directory. The manifest supports integrity checks; it does not prove authenticity or correct collection. See [[Hash-Verification]] for verification against a manifest.

## 5. Advanced practice: documentation at scale

Large cases use templates stored in a register. Fields are filled once and reused. The system generates the index automatically. Each document receives its own version history. A reviewer can see when a form was created and changed.

Cross-domain documentation links to other modules. A timeline built in `05-File-System-Analysis/` or a packet analysis in `07-Network-Forensics/` produces reports that cite evidence from this chain. Each report should name the item identifier and the derived file. Do not repeat full explanations from those domains.

Encrypted evidence requires a documentation note about what could not be examined. Cloud evidence requires a note about the provider and the export method. Anti-forensic indicators require observations and alternative explanations. These notes are part of the same set.

Research topics include machine-readable custody records and automatic index generation. These reduce clerical errors. They do not remove the need for a reviewer to read the documents.

## Further depth: writing the case file index

The index is a short table. Each row names a document type, the file name or paper location, the date, and the item identifier. Add a column for the author role. Add a column for notes when a document is missing or unusual.

Order the rows by time. A reviewer can then follow the case chronologically. Group rows by item when the case has several items. A separate section can list derived files and their parent items.

Write a short cover note. State the case reference, the number of items, the date range, and where the original evidence is stored. State any known gaps. State where the hash baselines are kept. A cover note of one page makes the file usable.

Check the index before closing. Open each listed document and confirm it exists. Then list the folder contents and confirm each file appears in the index. Both directions matter. A one-way check misses files that exist but are unlisted.

## Building and reviewing the file

A case file is usable only when a reviewer can find documents quickly. The following practices make the file work in practice.

1. Use a fixed naming pattern. A pattern such as case reference, document type, and item identifier makes files sortable. Avoid names that depend on a person's memory.
2. Keep an index. List each document type, file name, date, and item identifier. Add a column for the author role.
3. Write a cover note. State the case reference, number of items, date range, storage location, and known gaps.
4. Group by item. When a case has several items, create a section for each. Place that item's documents together.
5. Link derivatives. A derived file should name its parent item and the tool that produced it. A reviewer can then follow the lineage.
6. Keep manifests outside the evidence folder. A manifest stored with the files it describes is easy to overwrite by accident.
7. Version documents. If a form is replaced, keep the old version and write a note. A silent replacement hides a decision.
8. Use readable formats. Plain text, CSV, and PDF are more durable than a proprietary database export.
9. Check both directions. Compare the index with the folder, then compare the folder with the index. A one-way check misses unlisted files.
10. Close with a summary. State each item's final state and where the records are kept.

## Worked scenario: the document with no date

A reviewer opens a transfer form in the case file. The form has no date field filled. The custody log has an entry for the same handover with a time.

The reviewer compares the form with the log and with the seal record. Both support the date in the log. The reviewer writes a note that the form was incomplete, that the log and seal record supply the date, and that the original form was kept unchanged.

The conclusion is limited. The handover is documented by two sources. The form alone would not support a date. A matching hash of the transferred image supports integrity of the data. It does not prove that the handover happened at the stated time.

The corrective action is to add a required date field to the form template. A case file that uses [[Chain-of-Custody-Log-Template]] and [[Evidence-Transfer-Form-Template]] together makes this kind of cross-check easy. See [[Evidence-Handling-Errors]] for correction practice.

## Additional worked examples

Example one concerns a form filed under the wrong case. A transfer form for case EX2026 was placed in another case folder. The custody log had the entry, but the case file index did not list the form. A reviewer found the form during a folder search. The examiner added it to the index and wrote a note explaining the misfiling. The chain remained usable because the identifier on the form was correct.

Example two concerns a manifest with a path separator problem. A manifest created on Linux used forward slashes. A Windows tool reported every file as missing. The examiner normalized the separators in a copy of the manifest and kept the original. The verification then succeeded. The note stated that the problem was path formatting, not changed files. A matching hash supported integrity of each file.

Example three concerns a verification report with no baseline source. The report listed a current value and a result of `MATCH`. The baseline record number was blank. A reviewer could not confirm what had been compared. The examiner located the baseline in the collection record and added a note with the record number and date. The report was retained with the note. The reviewer stated that the original report was incomplete.

Example four concerns an index that listed a document twice. Two entries pointed to the same file with different dates. The examiner checked the file's history and found that it had been revised. Both versions were kept. The index was corrected to list both with their own names. The note stated that one was a revision of the other.

Example five concerns a closing summary that omitted an item. The file had ten items; the summary named nine. A reviewer found the tenth item in the storage record with status `Stored`. The examiner added it to the summary and stated that it remained in controlled storage under a retention rule. The file was then closed.

These examples show that documentation quality is a practical skill. The documents exist to be read by someone who was not present. A matching hash supports integrity of data. It does not prove that the index is complete or that every document was filed correctly. See [[Evidence-Handling-Errors]] and [[Chain-of-Custody-Log-Template]].

## Review questions

1. Name five documents in the core custody set.
2. Why is the identifier the join key across documents?
3. What does a recursive manifest cover?
4. Why should an index be checked in both directions?
5. What should a cover note contain?

A good answer to the fifth question names the case reference, the number of items, the date range, the storage location, and any known gaps. A reader who opens the file should know these facts within a minute.

## Keeping the file together

Documents are useful only when they stay together. Keep them in one case folder or one bound file. Use the same identifier on every page. Add a new document to the index at the moment it is created. A document that is not indexed may as well not exist.

When the case closes, make one final pass. Confirm that every item has a collection record and a disposition record. Confirm that every issue has a return. Confirm that every hash baseline has a verification report or a note explaining why verification was not performed. Write the closing summary.

A matching hash supports integrity of the data. It does not prove authenticity or correct collection. It does not repair a missing document. The file as a whole carries those claims.

## Final note on the reader

Write every document for a reader who was not present. That reader has the file, the records, and your words. They do not have your memory. A short clear entry is worth more than a detailed one that assumes shared context. Name the identifier, the time, the actor, and the source.

A matching hash supports integrity of the data. It does not prove authenticity or correct collection. It does not make an index complete or a form accurate. The documents together carry the chain. Keep them consistent, readable, and honest.

## Common misconceptions

| Misconception | Correction |
|---|---|
| One form is the chain of custody | The chain is a set of linked documents. |
| A manifest lists every file forever | It is a snapshot at generation time. |
| The index proves completeness | It is a claim that must be checked against the folder. |
| Manifests may be stored with the evidence | Keep them separate and protect them. |
| A hash baseline replaces other documents | It supports integrity only. |

## Review questions

1. Name five documents in the core custody set.
2. Why is the identifier the join key?
3. What does a recursive manifest cover?
4. Why must an index be checked in both directions?
5. What should a cover note contain?

## Summary

Build a complete document set that shares one identifier. Include collection, label, intake, transfer, storage, access, examination, verification, and disposition records. Keep manifests separate from the files they describe and check indices in both directions. A matching hash supports integrity after hashing; it does not prove authenticity or correct collection. Write clearly, correct with notes, and preserve the whole file.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Python documentation: os — Miscellaneous operating system interfaces](https://docs.python.org/3/library/os.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python documentation: csv — CSV File Reading and Writing](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
