---
title: Hash Verification
aliases:
  - Hash Verification Workflow
  - Verifying Hash Manifests
tags:
  - digital-forensics
  - chain-of-custody
  - hashing
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Hash Verification

> [!info]+ Key idea
>
> Hash verification recomputes a hash and compares it with a recorded baseline. A match supports integrity of the bits between the two computations. It does not prove authenticity or correct collection.

## 1. Fundamentals: what verification means

Verification is the act of checking a current value against a recorded value. In forensics, the recorded value is the baseline hash computed at collection or acquisition. The current value is computed from the stored item at a later time. The two are compared character by character.

Verification has three uses. It confirms that a forensic image was copied without change. It confirms that a working copy is safe to examine. It checks that stored evidence remains unchanged during a long retention period. Each use requires a baseline and a clear record of the comparison.

A beginner example: a collection record contains SHA-256 value `H1` for image `EX2026-EV-0070-IMG.raw`. An analyst computes the hash of that image and obtains `H2`. If `H1` equals `H2`, the analyst records a successful verification with the time. If they differ, the analyst does not proceed with examination. The analyst investigates the difference first.

### Verification terms

| Term | Meaning |
|---|---|
| Baseline | Hash value recorded at an earlier point |
| Current value | Hash computed now |
| Match | All characters agree |
| Mismatch | At least one character differs |
| Verification record | Written statement of the comparison |
| Manifest | Table of item names, hashes, and metadata |

A match is a statement about the two data sets at the moments they were hashed. It is not a statement about the item before the baseline was recorded. See [[Cryptographic-Hashing]] for how hash values are produced.

## 2. Technical internals: the verification workflow

A sound verification follows a fixed order. The examiner identifies the item and the algorithm. The examiner reads the baseline from a protected record. The examiner computes the current value from the named file. The examiner compares the values as text, using the same case convention. The examiner records the result, the time, and the tool.

The diagram shows the decision path. A mismatch stops the workflow.

```mermaid
flowchart TD
  A["Select item and algorithm"] --> B["Read baseline from record"]
  B --> C["Compute current hash"]
  C --> D{"Values match"}
  D -->|No| E["Stop and investigate mismatch"]
  D -->|Yes| F["Write verification record"]
  F --> G["Proceed with examination or storage"]
  E --> H["Check path algorithm and record entry"]
  H --> I{"Explained"}
  I -->|Yes| F
  I -->|No| J["Escalate and preserve item"]
```

The decision point protects the chain. A mismatch is a question, not an accusation. The investigator checks common causes before treating it as changed evidence.

### Comparing text correctly

Hash values are usually written in lowercase hexadecimal. If one record uses uppercase and another lowercase, a direct text comparison can fail even though the values are the same. Normalize both values to the same case before comparing. Strip surrounding whitespace. Do not strip characters inside the value.

A manifest should include the algorithm name. If a record holds a SHA-256 value and the tool computes SHA-1, the comparison is invalid even if both values look similar in length. Record the algorithm in the verification entry.

### Verification record fields

A verification record contains the item identifier, the file name, the algorithm, the baseline value and its source, the current value, the result, the time with timezone, the tool and version, and the operator role. A note may describe any investigation of a mismatch. Keep the record separate from the item.

## 3. Forensic analysis: interpreting results

A match supports integrity for the period between the two computations. That is the whole claim. It does not prove authenticity or correct collection. A drive collected from the wrong source can be verified perfectly. See [[Digital-Evidence-Integrity-CoC]] for the distinction.

A mismatch requires investigation. Possible explanations include a changed file, a wrong file path, a different algorithm, a transcription error in the baseline, and a tool that wrote to the image. The examiner checks each. A conclusion should name which explanation is supported and which remains open.

Alternative explanations must be stated when the evidence is ambiguous. If the baseline cannot be located, the examiner cannot verify. The report should say that verification was not possible rather than assume a match. If the tool output is inconsistent across runs, the examiner should record both results.

### Worked scenario: a working copy that changed

An analyst verifies a working copy before analysis. The baseline hash comes from the image record. The computed hash differs. The analyst stops and checks the path. The path points to an older copy made before a tool upgrade. A fresh copy from the current image produces the expected value.

The analyst records the finding. The first path was a stale working copy. The second path matched the baseline. The analysis proceeds on the second copy. The stale copy is preserved with a note so that a reviewer can see why it was rejected. A hash comparison identified the problem; it did not explain it. The path check supplied the explanation.

The lesson is that verification plus investigation is the method. A mismatch alone does not tell you what happened.

## 4. Practical implementation: verifying files against a manifest

The first Python example reads a CSV manifest with columns `filename` and `sha256`, computes the SHA-256 value of each file, and reports the result.

Objective: verify a set of files against recorded baseline hashes.

Dependencies: Python 3 and the standard library. No installation is needed.

```python
import csv
import hashlib

def file_sha256(path, chunk_size=1024 * 1024):
    digest = hashlib.sha256()
    with open(path, "rb") as handle:
        for chunk in iter(lambda: handle.read(chunk_size), b""):
            digest.update(chunk)
    return digest.hexdigest()

def verify_manifest(manifest_path, folder):
    results = []
    with open(manifest_path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            name = row["filename"]
            expected = row["sha256"].strip().lower()
            actual = file_sha256(f"{folder}/{name}").lower()
            results.append((name, expected == actual))
    return results

if __name__ == "__main__":
    for name, ok in verify_manifest("manifest.csv", "case_files"):
        print(f"{name}: {'MATCH' if ok else 'MISMATCH'}")
```

Code structure: `file_sha256` reads the file in chunks and returns a hex digest. `verify_manifest` opens the manifest with `csv.DictReader`, normalizes the expected value to lowercase, computes the current value, and appends a result tuple. The main block prints a status for each file.

Execution: save as `verify_manifest.py`, place the manifest and files in the stated folders, and run `python verify_manifest.py`. Expected output is one line per file with `MATCH` or `MISMATCH`. Interpretation: a match supports integrity of that file since the manifest was made.

Error handling: a missing file raises `FileNotFoundError` and stops the run. Limitation: the script assumes SHA-256 for every row and builds paths with a forward slash. Use `os.path.join` for portable paths. Validation status: NOT_TESTED.

Evidence integrity implication: the script reads files only. Run it on a copy of the case folder if the environment requires read-only access to originals. Record the results in the verification log.

## 5. Practical implementation: detecting mismatches between manifests

The second example compares two manifests and reports added, removed, and changed files. This is useful after a batch of images is moved or copied.

Objective: find differences between a baseline manifest and a current manifest.

Dependencies: Python 3 and the standard library.

```python
import csv

def load_manifest(path):
    table = {}
    with open(path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            table[row["filename"]] = row["sha256"].strip().lower()
    return table

def find_mismatches(baseline_path, current_path):
    baseline = load_manifest(baseline_path)
    current = load_manifest(current_path)
    added = sorted(set(current) - set(baseline))
    removed = sorted(set(baseline) - set(current))
    changed = sorted(
        name for name in set(baseline) & set(current)
        if baseline[name] != current[name]
    )
    return added, removed, changed

if __name__ == "__main__":
    added, removed, changed = find_mismatches("baseline.csv", "current.csv")
    print("Added:", added)
    print("Removed:", removed)
    print("Changed:", changed)
```

Code structure: `load_manifest` builds a dictionary from file name to hash. `find_mismatches` uses set operations to identify names present in only one manifest and a comprehension to find names whose values differ. The main block prints the three lists.

Execution: save as `find_mismatches.py` and run `python find_mismatches.py`. Expected output is three lists of file names, possibly empty. Interpretation: a changed entry means the hash value differs between the two manifests. The cause still needs investigation.

Error handling: a missing column raises a `KeyError`. Limitation: a file renamed between manifests appears as one removal and one addition. The script does not detect renames. It also does not verify that either manifest is trustworthy. Validation status: NOT_TESTED.

Evidence integrity implication: comparison of manifests is a document-level check. It does not touch the evidence files. Keep both manifests in the case file.

## 6. Advanced practice: verification in complex settings

Large case folders may contain thousands of files. Batch verification tools process them in order and write a report. A mismatch stops the batch or is flagged for review. Store the verification report with the case file. Record the tool version and the time.

Encrypted evidence can only be verified in its encrypted form. A reviewer must not claim that plaintext was verified. Cloud exports can be verified as files. The provider's own logs are separate evidence. Memory images are snapshots; verification confirms the snapshot file, not the state of memory before capture.

Cross-domain verification follows the same rules. An image analysed in `05-File-System-Analysis/` and a capture used in `07-Network-Forensics/` each need a baseline. The identifier from this domain links them.

Research topics include streaming verification for very large images and authenticated storage formats. These improve scale but do not change the basic comparison. See [[Evidence-Management-Systems]] for automated verification in a register.

## Further depth: reporting verification

Write a verification statement with five parts. Name the item and file. Name the algorithm. State the baseline source. State the result. State the time and tool. A complete example in plain text is: "The SHA-256 value computed from `EX2026-EV-0070-IMG.raw` on 2026-11-27 matched the baseline recorded in the collection record." This sentence supports integrity without overclaiming.

Do not write that the item is authentic or that collection was correct. Those are separate claims. If a reviewer needs them, point to the source records. A report that mixes them invites a challenge that the hash cannot answer.

State the scope of verification. A whole-image hash covers the whole image. A hash of an export covers only the export. If only part of a folder was verified, say so. Partial coverage should not be presented as complete.

Keep a record of failed verifications. A mismatch that was explained is still a historical event. The explanation belongs with it. A later reader should be able to see both the problem and its resolution.

## Reporting verification in a case file

A verification report should be short and precise. Name the item, the file, the algorithm, the baseline source, the result, the time, and the tool. A sentence such as "The SHA-256 value computed from the stored image matched the baseline in the collection record" is enough. It supports an integrity claim without overclaiming.

Do not write that the item is authentic. Do not write that collection was correct. Those claims need different records. If a reader asks about them, point to the source documentation and the acquisition record.

State the scope of the check. A whole-image hash covers all captured bytes. A hash of one export covers only that export. If only a subset of files was verified, say which subset. Partial coverage must not be presented as complete.

Keep failed checks. A mismatch that was explained is still part of the history. Write both the mismatch and the explanation. A later reader should see why one path was rejected and another accepted. Deleting the failed entry would hide a decision.

## Worked case: mixed algorithm records

A case file contains three hash records. The first uses SHA-256, the second uses SHA-1, and the third uses MD5. A reviewer wants one consistent verification statement for the whole case.

The reviewer does not compare values across algorithms. Each record is verified with its own algorithm. The reviewer computes SHA-256 for the first, SHA-1 for the second, and MD5 for the third. Each current value is compared with its baseline. All three match.

The report states that verification used the algorithm recorded with each baseline. It adds that older algorithms provide weaker assurance and that new SHA-256 baselines have been computed for future checks. The old values remain in the file. The reviewer does not replace them.

A reader might ask whether the three matches prove that the items came from the right sources. They do not. The matches support integrity of the stored data. Source records, labels, and collection forms carry the authenticity and collection claims. The report keeps those sections separate.

## Review checklist for verification work

Use these questions before you sign a verification record.

1. Is the baseline from a protected source? A baseline written on the same sheet as the current value is weaker than one in the case record.
2. Is the algorithm the same for both values? Comparing different algorithms is invalid even if the strings look similar.
3. Is the text normalized? Use one case convention and strip outer whitespace. Do not edit characters inside the value.
4. Is the file path correct? A stale working copy is a common cause of a mismatch. Check the full path.
5. Is the scope stated? A whole image and an export are different. Say which one was verified.
6. Is the tool named? Record the tool name and version with the result.
7. Is the time recorded? Verification is an event in the chain. Write the time with timezone.
8. Are mismatches investigated? Check path, algorithm, and record entry before concluding that evidence changed.
9. Are explained mismatches preserved? Keep both the problem and the explanation in the file.
10. Is the statement cautious? Write that the match supports integrity. Do not write that it proves authenticity.

## Verifying after a move

Evidence is often moved between storage areas, sites, or systems. Verify at the end of each move. A hash computed after arrival and compared with the pre-move baseline supports that the data was unchanged during transport. It does not prove that the package was not opened.

For physical moves, combine the hash check with the seal check. The seal record addresses the container. The hash addresses the bits. A reviewer needs both. If either is missing, say so.

For digital moves, compare the hash of the destination file with the source baseline. Record both paths and the accounts used. Access logs at each end show the transfer event. A match supports integrity of the copy; it does not prove that the correct source was selected.

When a move involves many files, use a manifest. Compare the current manifest with the baseline manifest and list added, removed, and changed entries. Treat a rename as a removal plus an addition. Investigate each changed entry before drawing a conclusion.

## Review questions

1. What claim does a matching hash support, and what claims does it not support?
2. Why should hexadecimal values be normalized before comparison?
3. Name three causes of a mismatch other than changed evidence.
4. What is the difference between verifying a file and comparing two manifests?
5. Why should explained mismatches remain in the case file?

An explained mismatch is part of the history of the item. Keeping it shows the reviewer that the problem was found and resolved. Removing it would hide a decision.

Record verification as an event with a time and an operator. A comparison without a time cannot be placed in the chain. A comparison without an operator cannot be attributed. See [[Evidence-Access-Log-Template]] for the event log that often holds this entry.

## Common misconceptions

| Misconception | Correction |
|---|---|
| A match proves the evidence is genuine | It compares bits; source records address genuineness. |
| A mismatch always means tampering | Check path, algorithm, and record entry first. |
| Verification needs no record | The comparison must be written down with time and tool. |
| Renamed files are unchanged | A rename appears as removal plus addition in manifest comparison. |
| Case differences in hex text are mismatches | Normalize case before comparing. |

## Summary

Compute a current hash and compare it with a recorded baseline. Use the same algorithm and normalize the text. Record the result with item, time, and tool. A matching hash supports integrity between the two computations. It does not prove authenticity or correct collection. Investigate mismatches before drawing conclusions and keep both problems and explanations in the record.

Verification is an event in the chain, not a calculation done in isolation. Write it with the same care as a transfer: name the item, the time, the tool, and the person. A verification statement that lacks these fields cannot be placed in the timeline of the case. A reviewer who cannot place it may ignore it.

The same discipline applies to manifests. A manifest is a snapshot of a set of files at a moment. It is not a permanent statement about those files. When files are added, removed, or renamed, make a new manifest and compare it with the old one. Keep both. A current manifest that silently replaces an older one removes the evidence of change that verification is meant to find. A match supports integrity of the bits at that moment. It does not prove authenticity or correct collection.

## References

- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [NIST SP 800-107 Rev. 1: Recommendation for Applications Using Approved Hash Algorithms](https://csrc.nist.gov/pubs/sp/800/107/r1/final) — NIST. February 2012. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [Python documentation: hashlib — Secure hashes and message digests](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python documentation: csv — CSV File Reading and Writing](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
