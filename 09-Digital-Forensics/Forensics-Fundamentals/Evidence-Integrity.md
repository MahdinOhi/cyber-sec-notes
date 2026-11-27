---
title: Evidence Integrity
aliases:
  - Digital Evidence Integrity
  - Integrity of Evidence
tags:
  - digital-forensics
  - fundamentals
  - evidence-quality
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Evidence Quality and Practice
difficulty: beginner
---

# Evidence Integrity

> [!info]+ Key idea
>
> Evidence integrity means the evidence has not changed in an undocumented way. A matching hash supports integrity, but it does not prove authenticity or correct collection. Integrity comes from records, working-copy discipline, and controlled handling.

Integrity is the first evidence quality that examiners learn, and the one most often misunderstood. It is common to hear that a hash proves integrity. That statement is too strong. A hash detects change between two data sets. It cannot tell who created either data set, whether the collector followed procedure, or whether the item was the one intended. This note explains integrity as a practical property of a process.

## 1. Fundamentals: Definition and Purpose

### 1.1 A working definition

Evidence integrity is the condition in which data remains unchanged from collection to reporting, or any change is fully documented and justified. The phrase "in an undocumented way" is essential. Change is not always forbidden. A working copy is created from an image, and that is a deliberate change in location. A live acquisition changes memory. What matters is that the change is known, recorded, and understood.

Integrity has two sides. The first is prevention: protect the original from unintended change. The second is detection: notice if change occurred. Both are needed. Prevention without detection leaves silent errors. Detection without prevention leaves a broken case.

### 1.2 Why integrity matters

Findings are only as trustworthy as the data behind them. If an examiner cannot show that the examined data matches the collected data, a reviewer cannot connect a finding to the source. In a legal setting, weak integrity may affect admissibility. In an operational setting, it may lead to the wrong decision. Integrity is therefore not a technical nicety. It is the foundation of the whole process.

### 1.3 What integrity does not mean

Integrity is not authenticity. A perfectly preserved file may be a forgery. Integrity is not reliability of interpretation. A preserved artifact may be misread. Integrity is not relevance. An unchanged file may have nothing to do with the question. These are separate qualities, treated in [[Evidence-Authenticity]], [[Evidence-Reliability]], [[Evidence-Relevance]], and [[Evidence-Admissibility]].

> [!warning]+ Common mistake
>
> Do not write that a hash proves the evidence is genuine. Write that the hash supports integrity between the source and the copy. Authenticity needs separate evidence.

### 1.4 The integrity diagram

```mermaid
flowchart TD
  A["Identify source"] --> B["Record identifier and condition"]
  B --> C["Acquire with documented method"]
  C --> D["Compute source hash"]
  D --> E["Compute image hash"]
  E --> F{"Values match"}
  F -->|No| G["Stop and document failure"]
  F -->|Yes| H["Create working copy"]
  H --> I["Verify working copy hash"]
  I --> J["Log every access and transfer"]
```

The decision node shows the critical gate. A mismatch is not a minor issue to ignore. It stops the case until the cause is understood.

## 2. Technical Internals: How Integrity Is Maintained

### 2.1 Hashing

A cryptographic hash function maps data of any size to a fixed-length value. SHA-256 is a common choice. The function is deterministic, so the same input gives the same output. It is sensitive to change, so a small edit produces a different digest. It is also impractical to find two different inputs with the same digest under a strong algorithm.

Hashing supports integrity in a narrow way. It compares the bytes of one data set with the bytes of another at a given moment. It says nothing about the meaning of those bytes or their origin. Record the algorithm with the value, because a SHA-256 value cannot be compared with an MD5 value.

### 2.2 Write blockers

A write blocker prevents write commands from reaching a storage device during acquisition. Hardware write blockers sit between the device and the analysis machine. Software write blockers use operating system settings to mount a device read-only. The choice depends on the situation. A hardware blocker is stronger but not always available.

Write blockers address prevention. They do not remove the need for hashing. A blocker may fail, and a hash may reveal a change that the blocker missed.

### 2.3 Data product separation

The following table shows why names matter.

| Product | Integrity expectation | Typical record |
|---|---|---|
| Original evidence | Preserved unchanged | Identifier, condition, location, seal |
| Forensic image | Matches source at byte level | Hash, acquisition method, tool version |
| Working copy | Matches image at byte level | Hash, creation time, operator |
| Derived evidence | Traced to a named extraction | Source identifier, tool, parameters |
| Analytical output | Clearly labeled as interpretation | Author, date, sources used |

Treating these products as interchangeable destroys integrity. A chart is not an image. A working copy is not the original. A derived database is not the evidence itself.

### 2.4 Metadata records

A defensible record includes the evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history. Each field answers a question a reviewer will ask. Missing fields are gaps, not minor omissions.

### 2.5 Live acquisition and change

Live acquisition changes the system under examination. A tool occupies memory and creates processes. This is an unavoidable trade-off. Integrity in this setting means recording the change, not pretending it did not happen. Record start and end time, tool version, and observed effects.

## 3. Forensic Analysis: Integrity in Reasoning

### 3.1 Observation, interpretation, assumption

- Observation. Two digests are equal under SHA-256.
- Interpretation. The two data sets were byte-identical at the time of hashing.
- Assumption. The source was correctly identified and the image came from it.

The third statement is not established by the hash. It requires the identifier record, the collector's notes, and the chain of custody. A reviewer who sees only a hash cannot confirm it.

### 3.2 Alternative explanations for a mismatch

A hash mismatch may mean alteration, a wrong source, a different algorithm, a read error, a concurrent change, or a transcription error in the record. The examiner investigates rather than guessing. The first action is to stop analysis. The second is to check the algorithm and the source identifier. The third is to document the finding and consider reacquisition if possible.

### 3.3 Integrity of derived data

Derived evidence, such as an extracted database or a decoded log, has its own integrity needs. Record the source image identifier, the tool, the version, the parameters, and a hash of the output. Without those fields, a reader cannot reproduce the extraction.

### 3.4 Forensic soundness

Integrity is one component of [[Forensic-Soundness]]. Soundness also requires validated methods, alternatives, and limits. A perfect hash record cannot rescue an examination that used an unverified tool or ignored competing explanations.

## 4. Practical Implementation: Integrity Checks in a Lab

### 4.1 Objective

Create a synthetic file, hash it, copy it, verify the copy, then demonstrate a mismatch. All work happens in a disposable directory.

### 4.2 Dependencies

A POSIX shell with `sha256sum` or macOS `shasum -a 256`. Python 3 standard library for a small verification script. No installation is needed on most systems.

### 4.3 Commands

```bash
mkdir -p integrity-lab/evidence integrity-lab/work
printf 'synthetic integrity sample\n' > integrity-lab/evidence/note.txt
sha256sum integrity-lab/evidence/note.txt > integrity-lab/work/source.sha256
cp integrity-lab/evidence/note.txt integrity-lab/work/note_copy.txt
sha256sum -c integrity-lab/work/source.sha256
```

Purpose. Create a baseline hash, copy the file, and verify the copy against the baseline. The `-c` flag reads a hash file and checks each listed file.

Expected output. A line stating that the file is OK when the digest matches. Interpretation. The check supports integrity between the baseline and the checked file, provided the checked file is the intended path. Errors. A failed check prints a warning. Stop and investigate. Limitations. The hash file itself must be protected; anyone who changes both the file and its hash record defeats the check.

### 4.4 Demonstrating a mismatch

```bash
printf 'extra text\n' >> integrity-lab/work/note_copy.txt
sha256sum -c integrity-lab/work/source.sha256
```

Purpose. Change the working copy and repeat the check. Expected output. A failed verification message. Interpretation. The digest changed because the data changed. This is a correct detection, not a tool failure.

### 4.5 Verification script

```python
from __future__ import annotations

import hashlib
from pathlib import Path


def sha256(path: Path) -> str:
    hasher = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(65536), b""):
            hasher.update(block)
    return hasher.hexdigest()


def verify(source: Path, copy: Path) -> bool:
    return sha256(source) == sha256(copy)


if __name__ == "__main__":
    base = Path("integrity-lab")
    print(verify(base / "evidence" / "note.txt", base / "work" / "note_copy.txt"))
```

Objective. Compare two files by digest. Structure. `sha256` streams in blocks. `verify` returns a boolean. Expected output. `True` or `False`. Interpretation. `True` supports byte equality at that moment. Error handling. A missing file raises an error; in production, catch and record it. Evidence-integrity implications. The script reads only. Limitations. No time, operator, or tool version is recorded by the script itself.

Validation status: NOT_TESTED. Not executed in this writing environment.

## 5. Advanced: Integrity at Scale

### 5.1 Automation and manifests

Large cases use manifests that list every file with its hash, size, and path. The manifest itself is hashed and stored with the case. Automation must record its version and inputs. A manifest that can be silently edited provides weak assurance. Write-once storage or append-only logs improve it.

### 5.2 Cloud evidence

A cloud export cannot be hashed against provider storage because the examiner does not hold that storage. Integrity then rests on documenting the request, account, service, method, and time, plus hashing the saved export. The claim is narrower: these saved files have not changed since they were saved.

### 5.3 Memory evidence

A memory image can be hashed, but the source cannot be hashed in the same way because it changes continuously. Integrity rests on tool version, capture window, and documented footprint. The report states this difference clearly.

### 5.4 Anti-forensic considerations

An actor who can alter a file may also alter its hash record if both are accessible. Integrity records should be stored separately from the evidence they describe. Independent timestamps and access logs add strength. No technical control removes the need for a chain of records.

## 6. Common Mistakes and Misconceptions

- Treating a hash as proof of authenticity.
- Forgetting to record the hash algorithm.
- Hashing only the working copy and never the source.
- Analyzing original evidence because imaging seems slow.
- Ignoring a mismatch instead of documenting it.
- Storing the hash manifest beside the evidence it describes.

## 7. Relationship to Other Notes

[[Digital-Evidence-Characteristics]] explains copyability. [[Evidence-Authenticity]], [[Evidence-Reliability]], [[Evidence-Relevance]], and [[Evidence-Admissibility]] define the other qualities. [[Forensic-Soundness]] places integrity in the wider process. [[Digital-Evidence-Preservation]] and the chain of custody module cover the practical records.

## 8. Summary

Integrity means evidence has not changed without record. Prevent change with write blockers and working copies. Detect change with hashes and comparisons. Record identifiers, algorithms, values, tools, times, and transfers. A hash is a comparison tool, not a certificate of truth. Integrity is one link in a chain that also requires authenticity, reliability, relevance, soundness, and honest reporting.

## 9. Worked Scenario: A Mismatch That Was Not an Attack

### 9.1 Setting

A training case supplies a synthetic disk image and a hash manifest created at acquisition. The examiner verifies the image before examination and finds that the digest does not match the manifest. The initial reaction might be to suspect tampering. The examiner follows a stricter process.

### 9.2 First response

The examiner stops all examination. No tool is run on the image. The mismatch is recorded with date, time, timezone, operator, and tool version. The image is isolated in a separate directory so that it cannot be used accidentally.

### 9.3 Checking mundane causes

The examiner checks four things. First, the algorithm recorded in the manifest. Second, the path in the manifest, which may point to a different file. Third, whether the manifest was copied from another case. Fourth, whether the image was opened by a tool that wrote to it. The fourth possibility is checked against the examination log, which shows that no tool was run.

### 9.4 Finding the cause

The manifest records SHA-256, and the current tool also uses SHA-256. The path is correct. The manifest belongs to this case. The examiner then checks the acquisition note and discovers that the manifest was created from the source device before acquisition finished, while the image was finalized afterwards. The device received a small metadata update during that interval. The bytes legitimately differ.

### 9.5 Interpretation

- Observation. The digests differ.
- Interpretation. The data sets are not byte-identical at the time of comparison.
- Assumption. Someone altered the evidence deliberately.

The third statement is rejected. A documented acquisition timing issue explains the difference.

### 9.6 Response

The examiner documents the cause, preserves both the manifest and the image, and requests a new acquisition if the question requires strict byte identity. If reacquisition is impossible, the report states that the image and manifest differ for a documented reason and that findings are based on the image with that limitation.

### 9.7 Alternatives considered

The examiner also considers read errors, a wrong source device, and a transcription error in the manifest. Each is tested against records. A read error would likely appear in the acquisition log. A wrong device would appear in the identifier chain. A transcription error would appear as a digest with an incorrect length or format. None of these fit.

### 9.8 Lesson

A mismatch is a question, not a conclusion. The correct response is to stop, document, and investigate mundane causes before suspecting deliberate action. Integrity work is largely disciplined record keeping. The hash detected a difference; the records explained it.

## 10. Worked Scenario: Integrity Across Four Transfers

### 10.1 Setting

A synthetic case moves one disk image through four hands. The examiner must keep integrity from acquisition to report. Nothing in this scenario involves real people or private data.

The image is named E-SYN-014 and is acquired from a laboratory workstation. At each transfer, a hash is computed and compared with the previous value. The manifest records the algorithm, value, operator, time, timezone, and purpose of the transfer.

### 10.2 Acquisition

The collector records the device identifier and condition, then creates the image with a named tool and version. A SHA-256 digest is computed from the source where possible and from the image. The values match. The verification record states the algorithm and result. The original disk is sealed and stored separately from the image.

### 10.3 First transfer: image to analysis machine

The image is copied to the analysis machine. Both the source copy and the destination copy are hashed. The values match. The transfer record names the operator, the time in Coordinated Universal Time (UTC), and the storage location. The working copy is created from this verified image, not from the original disk.

### 10.4 Second transfer: working copy to examination area

The working copy is moved into a separate examination directory. A hash is computed before and after the move. The values match. The examination log notes the directory path and the tool used to read the copy. No tool writes to the image.

### 10.5 Third transfer: extracted artifacts

An application database is extracted from the working copy. This is derived evidence, not the image. It receives its own identifier and hash. The record states the source image identifier, the parser name and version, and the parameters used. A reader can now trace the database back to the image and the device.

### 10.6 Fourth transfer: report appendix

A digest of the image is printed in the report appendix. The value is copied by hand from the manifest. Before finalizing, the examiner compares the printed value with the manifest character by character. A transcription error is found and corrected. This small check prevents a false integrity claim in the report.

### 10.7 Observation, interpretation, assumption

- Observation. Each pair of digests matched at the time of comparison.
- Interpretation. The data sets were byte-identical at those moments.
- Assumption. The image came from the device named in the record.

The third statement is supported by the identifier records and chain, not by the hashes alone.

### 10.8 Alternative explanations

A mismatch at any stage could have meant alteration, a wrong path, a different algorithm, or a read error. Because hashes were computed at every transfer, the examiner could localize the cause quickly. The transcription error in the report appendix was found before publication.

### 10.9 Finding

Integrity was maintained across four transfers. Each step produced a record. The original was never analyzed. Derived evidence carried its own provenance. The report digest matched the manifest after correction.

### 10.10 Lessons

Integrity is not a single check. It is a habit repeated at every boundary where data changes hands. Record the algorithm and value every time. Store records separately from data. Check copied values before publishing them.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [RFC 3227, Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227) — Internet Engineering Task Force. February 2002. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/feb2023) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
