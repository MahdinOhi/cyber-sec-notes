---
title: Image Verification Lab
aliases:
  - Forensic Image Integrity Lab
tags:
  - digital-forensics
  - disk-forensics
  - lab
  - hashing
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: disk-forensics
difficulty: intermediate
---

# Image Verification Lab

> [!info]+ Key idea
>
> Verification proves that an image still matches the value recorded when it was created. Recompute hashes at every transfer, compare them with the record, and document the result every time.

## Lab Title

Image Verification Lab, Module 04 Lab 2. This lab verifies a forensic image, tests a working copy, and practices the response to an integrity failure.


## Objective

The objective of this lab is to practice image verification on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. The learner must understand cryptographic hashing and be able to run basic Linux commands. Experience from [[Disk-Image-Creation-Lab]] is helpful but not required.

## Estimated Completion Time

75 to 100 minutes. This includes hashing, manifest creation, deliberate corruption testing on a copy, and reporting.

## Learning Objectives

After finishing this lab, the learner can:

1. Explain the difference between integrity and authenticity.
2. Compute SHA-256 and MD5 digests with standard tools.
3. Build and verify a hash manifest for multiple files.
4. Detect a single-byte change in an image copy.
5. Document a verification result with values, timestamps, and tool versions.
6. Describe the correct response to a failed verification.
7. Explain why hashing does not prove correct collection.


## Prerequisites

Basic storage concepts and partition structure. Read `[[Storage-Device-Fundamentals]]` and `[[MBR]]` before starting.

## Background Scenario

An image was acquired during the exercise in [[Disk-Image-Creation-Lab]] and stored for one week. Before examination begins, the examiner must confirm that the image did not change in storage. A second examiner will later receive a copy of the image through a transfer process. Both examiners need a verification record.

> [!warning]+ Authorized environment only
>
> Use only images that you created in the lab or images supplied for training by your organization. Never alter a real evidence image to practice corruption detection. The deliberate corruption step in this lab applies to a disposable copy only.

The scenario is fictional and all identifiers are synthetic.

## Evidence Description

The evidence is the raw image produced in the previous lab, named `IMG-01-RAW.dd`. It holds a synthetic FAT or ext4 file system. The image is stored read-only in an `images` directory. A working copy named `IMG-01-RAW-work.dd` exists in a `working` directory.

The lab also creates a disposable corrupt test copy. This copy is clearly named `CORRUPT-TEST.dd`. It is not evidence. It exists only to show what a failed hash comparison looks like.

## Evidence Identifiers

| Identifier | Example value (illustrative) | Purpose |
|---|---|---|
| Case number | `LAB-04-VER-2026-001` | Groups all records |
| Evidence item | `EVD-01` | Refers to the imaged device |
| Forensic image | `IMG-01-RAW` | Names the verified image |
| Image hash record | `IMG-01-RAW.sha256` | Stores the baseline digest |
| Working copy | `WORK-01` | Names the examination copy |
| Corrupt test copy | `CORRUPT-TEST` | Names the disposable test file |
| Verifier | Learner initials | Records who recomputed hashes |
| Verification time | Local time with timezone | Places the check in time |

Replace example values with real ones. Never reuse an illustrative digest in a report.

## Authorization and Scope

The authorization covers the image and its derived copies only. The examiner may read and hash these files. The examiner may create new derived copies. The examiner may modify only the file named `CORRUPT-TEST.dd`. The examiner may not modify `IMG-01-RAW.dd` or any other file in `images/`.

The examination question is narrow: determine whether the stored image still matches its baseline digest, and determine whether the working copy matches the image at the moment of creation. The lab does not interpret file content.

## Required Software

- Linux lab host with `coreutils` for `sha256sum` and `md5sum`.
- `openssl` for an independent hash implementation.
- `xxd` from `vim-common` or `hexdump` for byte-level inspection.
- `python3` for manifest automation.
- A text editor.

All tools are standard in Linux distributions. No commercial license is needed.

## Tool Versions

Record the version of each hash tool on the lab host.

```bash
sha256sum --version | head -n 1
md5sum --version | head -n 1
openssl version
python3 --version
```

Expected output is a version line per tool. The values are host-specific and are not reproduced here. Write them into `verification-record/tools.txt`. A second implementation such as `openssl` provides a cross-check when one tool might be misconfigured.

## Lab Architecture

Verification happens at three points: after acquisition, after storage, and after transfer. Each point produces a record that compares a new hash with the baseline.

```mermaid
flowchart TD
  A["Baseline hash at acquisition"] --> B["Store image read-only"]
  B --> C["Recompute hash after storage"]
  C --> D{"Match baseline"}
  D -->|Yes| E["Log pass and continue"]
  D -->|No| F["Quarantine image and report"]
  E --> G["Transfer copy"]
  G --> H["Recompute hash at receiver"]
  H --> I{"Match baseline"}
  I -->|Yes| J["Log transfer complete"]
  I -->|No| F
```

The diagram shows that a failure at any stage leads to the same action: quarantine and report. No stage permits silent repair. The receiver must not accept a copy whose hash differs, even if the difference seems small.

## Dataset Source

The dataset is the learner-generated image from [[Disk-Image-Creation-Lab]]. If that image is unavailable, create a new 64 MiB loopback file with synthetic text content and acquire it with the method in that lab. No external data is needed.

## Dataset Licensing Information

The image is original synthetic material created by the learner. The learner may release it under CC0 1.0 Universal for this exercise. Third-party training images keep their own licenses. If a training image is supplied by an organization, follow that organization's written terms and record the source identifier in the verification record.

## Setup Instructions

1. Open the case directory from the previous lab or create `case-LAB-04-VER-2026-001`.
2. Create `verification-record` as a subdirectory.
3. Confirm the baseline hash file from acquisition exists. If it does not, compute a new baseline from the stored image and label it as a new baseline with the current date, not as the original baseline.
4. Confirm the image file is read-only.
5. Make a disposable copy of the image for the corruption test. Name it `CORRUPT-TEST.dd` and place it outside `images/`.
6. Record the current date, time, and timezone in the verification record.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Confirm the exact device path before any imaging command. Never image the host disk.

## Evidence Preservation Instructions

Do not write to the stored image. Hash tools only read their inputs. However, some file systems update access times on read. That does not change file content and does not change the content hash, but it can matter in a broader timeline. Record access-time behavior if the case requires it.

Keep the baseline hash file in a separate directory from the image. If both are lost together, verification becomes impossible. Store a second copy of the baseline in a different location, such as a printed report or a separate disk.

Never practice corruption on the evidence image. The corrupt test copy must carry a name that makes its status obvious. Keep it in a directory labeled `disposable`.

## Step-by-Step Procedure

1. Read the baseline digest from the acquisition record.
2. Recompute the SHA-256 digest of the stored image with `sha256sum`.
3. Compare the two values character by character. Record pass or fail.
4. Recompute the digest with `openssl dgst -sha256` as an independent check.
5. Record both digest values and both tool versions.
6. Recompute the MD5 digest as a secondary check. Note that MD5 is weaker than SHA-256 and is used only for compatibility with older records.
7. Build a manifest that lists the image and the working copy with their digests.
8. Verify the manifest with `sha256sum -c`.
9. Corrupt one byte in `CORRUPT-TEST.dd` using a Python script that writes to that disposable file only.
10. Hash the corrupt copy and confirm the digest changed.
11. Attempt to verify the corrupt copy against the original manifest. Record the failure.
12. Write a short verification report with observations, interpretations, and limitations.

## Commands and Code

The commands below are illustrative and have not been executed for this document. Validation status: NOT_TESTED. Use your own paths and values.

```bash
# Recompute the image digest
sha256sum images/IMG-01-RAW.dd | tee verification-record/recheck.sha256
```

Purpose: compute the SHA-256 digest and save it. `tee` writes to both screen and file. Expected output is a 64-character hexadecimal digest and the path. A "No such file" error means the path is wrong. If the digest differs from the baseline, do not proceed to examination.

```bash
# Independent hash implementation
openssl dgst -sha256 images/IMG-01-RAW.dd
```

Purpose: cross-check the digest with a different implementation. Expected output format is `SHA2-256(file)= digest`. The digest should equal the `sha256sum` result. A difference suggests a tool configuration problem rather than a file change; investigate before reporting.

```bash
# Secondary MD5 digest for older workflows
md5sum images/IMG-01-RAW.dd | tee verification-record/recheck.md5
```

Purpose: produce an MD5 (Message Digest 5) digest for compatibility. MD5 produces 128 bits. Known collision attacks make MD5 unsuitable as the primary integrity check. Use it only when an existing record requires it.

```bash
# Compare with the baseline digest manually recorded earlier
cat original-record/image.sha256
cat verification-record/recheck.sha256
```

Purpose: display both values for comparison. Expected output is two lines per file. Compare the hexadecimal strings, not just the first few characters. A single changed character means a changed file.

A manifest automates comparison. Create it with the following format.

```text
3f7a1c...  images/IMG-01-RAW.dd
9b2e4d...  working/IMG-01-RAW-work.dd
```

The text above is illustrative. Each line contains a digest, two spaces, and a relative path. Generate the real manifest from real files.

```bash
# Verify every entry in a manifest
sha256sum -c verification-record/manifest.sha256
```

Purpose: check each listed file against its recorded digest. Expected output is one `OK` or `FAILED` line per entry. A `FAILED` result means the file changed or the manifest is wrong. A "no properly formatted checksum lines found" error means the manifest format is invalid.

The corruption test must touch only the disposable file. The Python example below changes one byte at a known offset.

```python
# Corrupt one byte in a disposable test copy. NOT_TESTED.
from pathlib import Path

target = Path("disposable/CORRUPT-TEST.dd")
offset = 1024

with target.open("r+b") as handle:
    handle.seek(offset)
    original = handle.read(1)
    changed = bytes([original[0] ^ 0x01])
    handle.seek(offset)
    handle.write(changed)

print(f"Changed byte at offset {offset} in {target}")
```

Objective: show how a tiny change affects a digest. Dependencies: Python 3 standard library. Installation: use the system Python. Structure: the file opens in read-write binary mode, seeks to byte 1024, flips one bit with the XOR operator, writes it back, and prints a message. Key detail: `r+b` permits writing; this is safe only because the target is disposable. Execution: run from the case directory with `CORRUPT-TEST.dd` in `disposable/`. Expected output: one confirmation line. Error handling: a missing file raises `FileNotFoundError`. Evidence integrity: never point this script at an evidence image. Limitations: the example changes a fixed offset; it does not simulate a partial write or a damaged sector.

```bash
# Show the changed byte and then hash the corrupt copy
xxd -s 1024 -l 16 disposable/CORRUPT-TEST.dd
sha256sum disposable/CORRUPT-TEST.dd
```

Purpose: inspect the modified region and compute the new digest. `xxd -s` starts at an offset and `-l` limits the length. Expected output is a hex dump and a digest. The digest must differ from the original image digest.

## Expected Output

A successful verification produces a digest identical to the baseline and an `OK` line for each manifest entry. The corrupt copy produces a different digest and a `FAILED` line. Illustrative evidence only, not captured output:

```text
images/IMG-01-RAW.dd: OK
working/IMG-01-RAW-work.dd: OK
```

```text
disposable/CORRUPT-TEST.dd: FAILED
```

Do not place illustrative digests into a real verification record. The only trustworthy values are those produced on the lab host and saved with a timestamp.

## Technical Explanation

A cryptographic hash function maps data of any length to a fixed-length value. SHA-256 produces 256 bits. The function is deterministic, so the same input always gives the same output. It is also sensitive to input changes, so a one-bit change produces a completely different digest.

Integrity means that data has not changed. Authenticity means that the data comes from the claimed source. A hash supports integrity when a trustworthy baseline exists. It does not establish authenticity by itself. A hash cannot tell who created a file or whether the collection method was proper.

MD5 and SHA-1 have known collision weaknesses. A collision occurs when two different inputs produce the same digest. SHA-256 has no practically demonstrated collision at the time of writing. Use SHA-256 or SHA-3 for new records and keep older digests only for compatibility.

A hash manifest lists many files and their digests in one text file. The `sha256sum -c` option reads the manifest and recomputes each digest. This scales better than manual comparison and reduces transcription errors.

Verification at multiple points detects different failures. A check after storage detects accidental change or corruption. A check after transfer detects truncation or substitution during movement. A check at the receiver confirms that the transfer was complete. Each check needs its own timestamp and verifier name.

Access time is a separate concern. Reading a file can update its access timestamp on some file systems. That change is metadata, not content, and it does not alter the content digest. In a case where access timestamps matter, use a read-only mount or record the access-time behavior.

## Evidence Interpretation

Observation: the stored image digest equals the baseline. Interpretation: the image content did not change between the two measurements. Supported conclusion: the image is suitable for examination under the recorded baseline. Unsupported conclusion: the image was collected correctly. That requires the acquisition record.

Observation: the working copy digest differs from the image digest. Interpretation: the working copy changed after creation. Common causes include tool writes, file-system metadata updates, or a copy made from a different source. Record the difference and recreate the working copy from the image if needed.

Observation: the corrupt test copy has a different digest. Interpretation: the single-byte change was detected. Supported conclusion: SHA-256 is sensitive to small changes. Unsupported conclusion: every form of damage produces a digest change. If both the file and its manifest are altered by the same actor, the comparison can still pass. That is why the baseline should be stored separately.

Observation: `openssl` and `sha256sum` report different digests. Interpretation: investigate the command line or the file path. Do not assume the file changed. Cross-check with a third tool and review the command syntax.

## Alternative Explanations

A digest mismatch may come from a wrong path rather than a changed file. Confirm the exact filename and directory before reporting a failure. Relative paths in manifests are resolved from the current working directory, so run verification from the directory where the manifest was created.

A mismatch may come from line-ending changes in the manifest file. A manifest copied through a text editor or a Windows system may gain carriage returns. Keep manifests in their original encoding and copy them as binary files.

A match may be misleading if the baseline was computed after the image had already changed. This is why the baseline must be created during acquisition and stored separately. A new baseline created later is a different claim and must be labeled as such.

A working copy can differ from the image because the copy operation preserved content but the examiner later mounted it read-write. That is expected. Recreate the copy rather than trying to restore it.

## Validation Procedure

1. Confirm the baseline digest exists in `original-record/`.
2. Confirm the recheck digest was produced on the lab host at the recorded time.
3. Compare all 64 hexadecimal characters of both digests.
4. Confirm the independent `openssl` result matches.
5. Confirm manifest verification reports `OK` for the image.
6. Confirm the corrupt test copy reports `FAILED`.
7. Confirm the corrupt test file is outside `images/` and clearly named.
8. Have a second learner repeat the comparison and sign the report.

Record each check with the observed value. A check without a value is not a verification.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

Hashing detects changes after the baseline is set. It cannot detect changes before that point. It cannot prove that a device was not tampered with before collection. It cannot prove that omitted regions never contained data.

A digest covers only the bytes in the file. It does not cover the media, the label, the package, or the custody record. Storage hardware can fail silently, so periodic re-verification is useful for long cases.

The lab uses SHA-256 and MD5 on synthetic data. Real cases may use deduplicating storage, compressed images, or formats whose digests depend on metadata fields. Those cases require format-aware verification.

Verification also depends on the baseline being trustworthy. A baseline computed after a mistake is still a baseline, but it no longer describes the original acquisition. Label a new baseline with the date it was created and the reason. Never overwrite an older baseline to make a current file match. Keep the history of values so a reviewer can see when the record changed.


## Troubleshooting

If the device path is wrong, stop before running any imaging command. A short image usually means a read error; record it and acquire again into a new file. A hash mismatch invalidates the working copy.

## Cleanup Instructions

1. Keep the verification record and the manifest with the case.
2. Delete the disposable corrupt test copy when the exercise ends.
3. Confirm the evidence image is still read-only.
4. Record the cleanup date and the name of the person who performed it.
5. Store the second copy of the baseline in its separate location.
6. Leave the working copy intact for the next lab unless instructed otherwise.

## Review Questions

1. What does a matching hash prove, and what does it not prove?
2. Why is an independent hash implementation useful?
3. Why is MD5 retained if SHA-256 is stronger?
4. What action is required after a failed verification?
5. How can a manifest path cause a false failure?
6. Why must the baseline be stored separately from the image?

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [FIPS 180-4, Secure Hash Standard](https://csrc.nist.gov/publications/detail/fips/180/4/final) — NIST. August 2015. Accessed 2026-11-27.
- [SWGDE Best Practices for Forensic Imaging](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [GNU Coreutils Manual: sha256sum invocation](https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html) — Free Software Foundation. Accessed 2026-11-27.
- [OpenSSL dgst documentation](https://docs.openssl.org/master/man1/openssl-dgst/) — OpenSSL Project. Accessed 2026-11-27.
- [NIST Computer Forensics Reference Data Sets](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
