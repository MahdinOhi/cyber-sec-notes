---
title: Disk Image Collection Lab
aliases:
  - Forensic Disk Imaging Lab
tags:
  - digital-forensics
  - evidence-collection
  - lab
  - disk-imaging
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Evidence Collection Labs
difficulty: intermediate
---

# Disk Image Collection Lab

> [!info]+ Key idea
>
> Protect the source with a validated write blocker, verify the image against the source hash, and analyze only a verified working copy.

## Lab Title

Acquiring and Verifying a Forensic Disk Image of a Disposable Virtual Disk


## Objective

The objective of this lab is to practice disk image collection on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. The learner needs basic Linux commands and an understanding of hashing and write protection.

## Estimated Completion Time

90 to 120 minutes, including setup, imaging, verification, and reporting.

## Learning Objectives

After completing this lab, the learner can:

1. Explain the difference between original evidence, a forensic image, and a working copy.
2. Acquire a bitstream image of a disposable virtual disk.
3. Apply and verify write protection before imaging.
4. Compute and compare source and image hashes.
5. Create a verified working copy for analysis.
6. Document the acquisition with identifiers, tools, times, and hashes.


## Prerequisites

Knowledge of volatile evidence and acquisition concepts. Read `[[Order-of-Volatility]]` before starting.

## Background Scenario

A training instructor has supplied a disposable virtual disk that simulates an evidence drive. The learner acts as an examiner who must image the disk without modifying it. The disk contains synthetic files only. The goal is to practice a defensible imaging workflow, not to recover real evidence.

This lab applies [[Forensic-Disk-Imaging]], [[Bitstream-Acquisition]], and [[Original-vs-Forensic-Image-vs-Working-Copy]].

## Evidence Description

The evidence is a virtual disk image supplied by the training environment. It contains:

- A small file system with synthetic text files.
- A known pattern in unallocated space created by the instructor.
- No real personal data or copyrighted content.

The virtual disk is the original evidence for this lab. The learner must not modify it.

## Evidence Identifiers

Use these identifiers consistently:

- Case identifier: `LAB-DISK-20261127`.
- Source disk identifier: `LAB-DSK-001`.
- Forensic image identifier: `IMG-DSK-001`.
- Working copy identifier: `WORK-DSK-001`.
- Working directory: `/work/lab-disk/`.
- Evidence storage: `/evidence/lab-disk/` (read-only for this lab).

See [[Evidence-Identification]].

## Authorization and Scope

This lab uses a disposable virtual disk owned by the training environment. The learner is authorized to read and image that disk. The learner is not authorized to image any other disk or to write to the source disk.

> [!warning]+ Authorization boundary
>
> Never image a disk you do not own or have explicit written permission to examine. This lab is confined to `LAB-DSK-001`.

## Required Software

- A Linux lab environment, physical or virtual.
- The `dd` utility from GNU coreutils or a forensic imaging tool supplied by the instructor.
- The `sha256sum` utility from GNU coreutils.
- Loop device support in the Linux kernel for verifying the image.
- Optional: a hardware or software write blocker for demonstration.

## Tool Versions

Record exact versions. Illustrative baseline:

- Linux kernel: current long-term support release.
- `dd`: coreutils 9.x.
- `sha256sum`: coreutils 9.x.
- Optional imaging tool: instructor-supplied version.

Verify with `dd --version` and `sha256sum --version`. Record what is actually present.

## Lab Architecture

The source disk is attached to the lab host through a loop device. The examiner writes the image to a working directory, not to the source. Hashes are stored in a records directory. A working copy is made from the image for any analysis.

```mermaid
flowchart TD
  SRC["Source virtual disk LAB-DSK-001"] --> LOOP["Loop device /dev/loopX"]
  LOOP --> PROTECT["Read-only protection"]
  PROTECT --> DD["dd imaging to raw file"]
  DD --> IMG["Forensic image IMG-DSK-001"]
  IMG --> HASH["Hash source and image, compare"]
  HASH --> WORK["Verified working copy WORK-DSK-001"]
  HASH --> STORE["Read-only evidence storage"]
```

The diagram shows protection between the source and the imaging tool. The image is hashed and compared before a working copy is made. The original is never mounted writable.

## Dataset Source

The virtual disk is supplied by the training environment as a teaching dataset. It is synthetic and created for this course. No real evidence image is used. If a public dataset is supplied instead, the instructor must record its source and license before the lab begins.

## Dataset Licensing Information

The virtual disk is licensed for educational use within this course. Do not redistribute it outside the course. If a public dataset such as a NIST CFReDS or Digital Corpora image is used, verify its license and attribution requirements before use. No copyrighted third-party evidence is included in the supplied disk.

## Setup Instructions

1. Obtain the disposable virtual disk file from the instructor.
2. Create the working and record directories:

```bash
mkdir -p /work/lab-disk/{output,records,working}
mkdir -p /evidence/lab-disk
```

Purpose: separate image output, records, and working files. Expected output: the directories exist. Interpretation: never write the image into the evidence storage area.

3. Associate the disk file with a loop device in read-only mode:

```bash
sudo losetup -r -f --show /path/to/lab-disk.img
```

Purpose: expose the disk as a block device without write access. Options: `-r` sets read-only; `-f` finds a free loop device; `--show` prints the name. Privileges: elevated rights. Expected output: a device name such as `/dev/loop0`. Interpretation: record the name; verify it is read-only. Errors: "device busy" means the loop device is in use. Limitations: loop read-only is a software control; prefer stronger protection where available. See [[Software-Write-Blockers]].

4. Verify the read-only state:

```bash
cat /sys/block/loop0/ro
```

Purpose: confirm the kernel sees the device as read-only. Expected output: `1`. Interpretation: a `0` means the device is writable; stop and correct it.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Acquire volatile data before powering down the test machine. Confirm the target host is a lab system.

## Evidence Preservation Instructions

The original evidence is the source virtual disk file. It must never be modified. All imaging output goes to `/work/lab-disk/output/`. The source is exposed read-only through a loop device. Do not mount it writable, do not run repair tools, and do not change its file name.

> [!important]+ Original evidence rule
>
> Hash the source through the read-only device before imaging. If the source hash changes at any point, stop the lab and report the problem.

Keep the source file and the forensic image in read-only storage. Analyze only the working copy. See [[Evidence-Preservation-Strategy]].

## Step-by-Step Procedure

1. Create directories and attach the disk read-only.
2. Verify the read-only flag.
3. Hash the source device.
4. Image the source to a raw forensic image with `dd`.
5. Hash the image.
6. Compare the two hashes.
7. If they match, create a working copy from the image.
8. Verify the working copy against the image hash.
9. Write the collection record with tools, times, identifiers, and hashes.
10. Only after verification, mount the working copy read-only for any inspection.

Do not proceed past step 6 if the hashes differ. Investigate and reacquire. See [[Forensic-Acquisition-Verification]].

## Commands and Code

Each block is followed by an explanation. Validation status: `NOT_TESTED`. All output shown is illustrative and was not produced by executing commands in this environment.

### Hash the source device

```bash
sha256sum /dev/loop0 | tee /work/lab-disk/records/source.sha256
```

Purpose: obtain the source hash. Installation: GNU coreutils. Privileges: elevated rights may be needed. Expected output: a hexadecimal hash. Interpretation: record it; comparison comes later. Errors: read errors indicate a damaged source. Limitations: hashing reads every block and takes time.

### Image the source

```bash
dd if=/dev/loop0 of=/work/lab-disk/output/IMG-DSK-001.raw bs=4M \
  2>/work/lab-disk/records/dd-errors.log
```

Purpose: create a bitstream image. Installation: GNU coreutils. Syntax: `if` is the input device; `of` is the output file; `bs` sets block size; the redirect captures errors. Privileges: elevated rights for the device. Expected output: an image file and an error log. Interpretation: an empty error log indicates a clean read; any error means the image may be incomplete. Errors: "read failed" suggests a bad sector or device problem. Limitations: `dd` does not verify the copy; hashing does. Forensic relevance: the source must be read-only.

### Hash the image and compare

```bash
sha256sum /work/lab-disk/output/IMG-DSK-001.raw \
  > /work/lab-disk/records/image.sha256

diff <(awk '{print $1}' /work/lab-disk/records/source.sha256) \
     <(awk '{print $1}' /work/lab-disk/records/image.sha256)
```

Purpose: compute the image hash and compare hashes. Syntax: `awk` extracts the hash field; `diff` compares them. Expected output: no output from `diff` means the hashes match. Interpretation: a match supports that the image is exact. Errors: any difference stops the workflow. Limitations: the comparison assumes both hashes were computed correctly.

### Create and verify a working copy

```bash
cp /work/lab-disk/output/IMG-DSK-001.raw \
   /work/lab-disk/working/WORK-DSK-001.raw

sha256sum /work/lab-disk/working/WORK-DSK-001.raw
```

Purpose: create a working copy and hash it. Expected output: a hash equal to the image hash. Interpretation: only after this match should analysis begin. Limitations: `cp` may not preserve all metadata; use appropriate flags if needed.

### Inspect the working copy read-only

```bash
sudo losetup -r -f --show /work/lab-disk/working/WORK-DSK-001.raw
```

Purpose: expose the working copy read-only for later file-system analysis. Options: `-r` read-only. Expected output: a loop device name. Interpretation: analyze this device, not the source. Limitations: this is a software control; the working copy is disposable, so risk is low.

## Expected Output

The learner should produce:

- `output/IMG-DSK-001.raw`, a raw forensic image.
- `records/source.sha256`, `records/image.sha256`, and `records/dd-errors.log`.
- `working/WORK-DSK-001.raw`, a verified working copy.
- A written collection record with identifiers, tools, times, and hashes.

Illustrative hash excerpt (not real values):

```text
placeholder-source-hash  /dev/loop0
placeholder-image-hash   /work/lab-disk/output/IMG-DSK-001.raw
```

Never fabricate hash values. The learner must record the real hashes from the lab.

## Technical Explanation

A bitstream image copies every sector of a device, including unallocated space. That is why it can support recovery of deleted data. The `dd` tool reads blocks from the input and writes them to the output. It does not interpret file systems and it does not verify the result. Verification comes from hashing.

Write protection matters because opening a device can cause writes. A read-only loop device prevents the kernel from writing to the source through that path. The learner verifies the kernel flag before imaging. See [[Hardware-Write-Blockers]] and [[Software-Write-Blockers]].

The working copy exists so that tools can modify data without touching the image of record. If an analysis goes wrong, the learner discards the working copy and makes a fresh one from the image. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Extended technical notes

A raw image contains bytes in the same order as the source device. That property is what allows a hash comparison. It also means the file is exactly as large as the source, which can be inconvenient but is useful for verification. Formats that compress or segment data need a different comparison method, usually a hash of the reconstructed stream reported by the imaging tool. This lab uses raw output to keep the comparison direct.

The loop device is a Linux kernel feature that treats a file as a block device. Creating it with `-r` sets a read-only flag. That flag protects the source from writes through that loop device, but it is a software control. A hardware blocker is stronger. The lab uses the loop device because it is available in a virtual environment. In a real case, validate the exact method on disposable media.

`dd` copies blocks from input to output. The block size affects speed but not content when the copy is clean. The error log matters more than the progress output. Any read error means the image may be incomplete. Option `conv=noerror,sync` can continue past errors and pad blocks, but that changes the handling of bad sectors. Use it only when the method is documented and the gaps are recorded.

Hashing the source twice, once before and once after imaging, is a stronger check than hashing only once. It can detect a change caused by the acquisition itself. Hashing the image and comparing with the source supports the claim that the copy is exact. These are two different claims and both need records.

### Glossary for this lab

Bitstream image is a byte-for-byte copy including unallocated space. Loop device is a Linux feature that maps a file to a block device. Read-only flag is a kernel setting that rejects writes through that device. Raw image is an uncompressed image with no container metadata. Block size is the unit `dd` reads and writes. Bad sector is a block that cannot be read. Source hash is the hash of the evidence device. Image hash is the hash of the copy. Working copy is a duplicate used for analysis. Verification status describes the result of a comparison. Illustrative output is example text not produced by a real run.

### Worked verification record

A complete record for this lab lists the source identifier, the loop device name, the read-only flag value, the source hash, the image hash, the comparison result, the `dd` error log path, the tool versions, the working copy hash, and the UTC times. If any field is missing, the verification is incomplete even when the hashes match. The record is what allows a reviewer to distinguish a verified image from an unverified file.

### Common lab mistakes and how to avoid them

Mistake one: attaching the source device writable. Verify the kernel read-only flag before hashing or imaging. A writable loop device can change the source.

Mistake two: selecting the wrong loop device. Device names can change. Record the source file path and the reported device name together.

Mistake three: ignoring the `dd` error log. An empty log indicates a clean read; any error means the image may be incomplete. Save the log with the case records.

Mistake four: comparing a source hash with a container hash. This lab uses raw output so a direct comparison is valid. Other formats need a different method.

Mistake five: analyzing the image of record. Run tools on the working copy. The image stays read-only and is re-verified after analysis.

Mistake six: forgetting the second source hash. Hashing the source after acquisition detects a change caused by imaging. One hash cannot do that.

Mistake seven: assuming a plausible file size proves completeness. Size is a sanity check only. The hash comparison is the real test.

Mistake eight: leaving placeholder hashes in the record. Never copy illustrative values. Measure and record real values.

### Closing note

Disk imaging is the clearest example of the evidence layer model. The source disk is the original, the raw file is the forensic image, and the copy used for analysis is the working copy. Every hash in this lab has a specific job. The first source hash establishes a baseline. The second source hash detects change during acquisition. The image hash compares the copy with the source. The working copy hash verifies that analysis may begin. A reviewer who sees all four values can follow the chain without asking questions. A reviewer who sees only one value cannot. The learner should leave this lab with the habit of recording all four, in order, with UTC times and tool versions.

### Final reminder

A reviewer should be able to reconstruct this acquisition from the record alone. Check that the source identifier, loop device name, read-only flag, source hash before and after, image hash, working copy hash, tool versions, error log path, and UTC times are all present. If any field is missing, add it from measured values rather than from memory. The image is useful only while its chain is intact. Once the chain is broken, a new image must be acquired from the original source. That is why the record is prepared during acquisition, not after it.

## Evidence Interpretation

Observation: the source and image hashes match. Interpretation: the image is byte-identical to the source at the time of hashing. Assumption: the source was not modified before hashing. The learner must not extend the conclusion beyond the measurement.

Observation: the `dd` error log is empty. Interpretation: no read errors were reported. Assumption: the device had no bad sectors that `dd` silently skipped. Verify with a second tool if the case matters.

## Alternative Explanations

- A hash mismatch may come from a wrong device path, a tool error, or a source that changed.
- An empty error log may hide errors if `dd` options suppress them.
- A read-only flag of `1` may reflect the loop device, not the underlying file.
- A working copy that differs may have been modified by a previous analysis step.

State these alternatives and test the important ones.

## Validation Procedure

1. Confirm the read-only flag was `1` before imaging.
2. Confirm the source and image hashes are identical.
3. Confirm the working copy hash equals the image hash.
4. Confirm the `dd` error log is empty.
5. Confirm the collection record lists tool versions, UTC times, identifiers, and hashes.
6. Confirm the source file hash is unchanged after the lab.
7. Have a second learner recompute one hash independently.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

- A raw image contains no metadata about acquisition settings; the record supplies that context.
- `dd` may not report every read error.
- Loop read-only is a software control, weaker than a hardware blocker.
- The source is synthetic and small; real disks take much longer.
- All output is illustrative and was not generated in this environment.


## Troubleshooting

If a volatile artifact is missing, record the collection order and the time gap. Do not infer that the artifact never existed. A permission error usually means the collector lacks the required lab privileges.

## Cleanup Instructions

1. Detach loop devices with `losetup -d` when finished.
2. Keep the image and records until the report is reviewed.
3. Do not delete the source virtual disk.
4. Remove the working copy only after the instructor confirms the report is complete.
5. Return any borrowed tools or datasets.
6. Keep the collection record with the case files.

## Review Questions

1. Why is a bitstream image preferred over a logical copy for evidence?
2. What does a matching hash prove, and what does it not prove?
3. Why must the working copy be created from the image rather than the source?
4. What is the purpose of the `dd` error log?
5. How does a read-only loop device protect the source, and what are its limits?
6. Why must the source hash be checked again after the lab?

## References

- [NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [dd(1) coreutils manual](https://www.gnu.org/software/coreutils/manual/html_node/dd-invocation.html) — GNU Project. Accessed 2026-11-27.
- [losetup(8) manual page](https://man7.org/linux/man-pages/man8/losetup.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [SWGDE Best Practices for Computer Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
