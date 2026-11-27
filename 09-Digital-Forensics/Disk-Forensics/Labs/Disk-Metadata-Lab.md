---
title: Disk Metadata Lab
aliases:
  - Volume and Disk Metadata Lab
tags:
  - digital-forensics
  - disk-forensics
  - lab
  - metadata
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: disk-forensics
difficulty: intermediate
---

# Disk Metadata Lab

> [!info]+ Key idea
>
> Disk metadata describes the container rather than the files. Partition GUIDs, volume labels, file-system UUIDs, and superblock fields help link a volume to a system, but they are mutable and must never be treated as proof of ownership.

## Lab Title

Disk Metadata Lab, Module 04 Lab 6. This lab records device, partition, and volume metadata from a synthetic image and evaluates what each field can support.


## Objective

The objective of this lab is to practice disk metadata on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. The learner should be able to read hexadecimal output and run basic Linux commands. Prior work in [[Partition-Inspection-Lab]] is helpful.

## Estimated Completion Time

90 to 110 minutes. Includes image preparation, metadata collection, parsing, and reporting.

## Learning Objectives

After finishing this lab, the learner can:

1. Distinguish device metadata, partition metadata, and file-system metadata.
2. Record disk GUIDs, partition type GUIDs, and unique partition GUIDs from GPT.
3. Read ext4 superblock fields such as volume name, UUID, feature flags, and time fields.
4. Explain which metadata fields are stable and which change during normal use.
5. Build a structured metadata inventory from tool output.
6. Correlate a volume identifier with a host record without overclaiming.
7. Document uncertainty around metadata values.


## Prerequisites

Basic storage concepts and partition structure. Read `[[Storage-Device-Fundamentals]]` and `[[MBR]]` before starting.

## Background Scenario

An examiner receives a synthetic disk image and a short intake note that mentions a volume label. The examiner must describe the disk and its volumes using metadata only. A second synthetic image from a different exercise has a similar label. The examiner must decide whether metadata alone links the two images.

> [!warning]+ Authorized environment only
>
> Inspect only images that you created or that you are authorized to examine. Never change metadata on an evidence image. All label and UUID changes in this lab apply to newly created disposable images.

The scenario is fictional and all identifiers are synthetic.

## Evidence Description

The evidence is two 128 MiB raw images. Image A has a GPT table, an EFI System Partition, and one ext4 data volume with a synthetic label. Image B has a single ext4 volume with the same label but different identifiers. Both images contain only generated text files.

The images are created for this lab. No real personal data or third-party content is present.

## Evidence Identifiers

| Identifier | Example value (illustrative) | Purpose |
|---|---|---|
| Case number | `LAB-04-META-2026-001` | Groups records |
| Image A | `META-A.dd` | Names the first image |
| Image B | `META-B.dd` | Names the second image |
| Disk GUID A | Generated at creation | Unique GPT disk identifier |
| Volume UUID A | Generated at formatting | Unique ext4 identifier |
| Examiner | Learner initials | Records the collector |
| Collection time | Local time with timezone | Places collection in time |

Replace generated example values with the real values observed in the lab. Never invent a GUID or UUID for a report.

## Authorization and Scope

The authorization covers the two synthetic images. The examiner may read all metadata fields. The examiner may create new disposable images for comparison. The examiner may not change metadata on either evidence image. The examiner may not connect the images to a production host.

The examination question is: what does the metadata describe, and can it link the two images? The lab does not identify a person or prove where a volume was used.

## Required Software

- Linux host with `util-linux` for `lsblk`, `blkid`, and `sgdisk`.
- `e2fsprogs` for `dumpe2fs` and `tune2fs`.
- The Sleuth Kit for `fsstat` as an independent file-system view.
- `xxd` and `python3`.

All tools are open source and widely packaged. No commercial license is required.

## Tool Versions

```bash
blkid -V
sgdisk --version
dumpe2fs -V 2>&1 | head -n 2
fsstat -V
```

Purpose: record versions before collection. Expected output is one version line per tool. Write the results into `metadata-record/tools.txt`. Metadata display formats change between releases, so version data supports later review.

## Lab Architecture

Metadata lives at several layers. The diagram shows which tool reads which layer. Each layer has a different scope and a different reliability profile.

```mermaid
flowchart TD
  A["Raw image file"] --> B["GPT header and partition entries"]
  A --> C["File-system superblock"]
  B --> D["Disk GUID and partition GUIDs"]
  C --> E["Volume UUID, label, feature flags, time fields"]
  D --> F["Structured metadata inventory"]
  E --> F
  F --> G["Comparison between images"]
```

The two branches are independent. A GPT disk GUID identifies the partition table. A file-system UUID identifies the volume inside a partition. They are not the same value and must not be compared as if they were.

## Dataset Source

The dataset is generated by the learner with `sgdisk`, `mkfs.ext4`, and generated text files. No external dataset is required.

For additional practice, a learner may use a synthetic image from Digital Corpora at `https://digitalcorpora.org/` after checking the current terms on the official site. This lab does not depend on an external source.

## Dataset Licensing Information

The generated images are original synthetic material. The learner may release them under CC0 1.0 Universal for this exercise. Third-party images retain their own licenses. Record the source and license of any downloaded image. Do not republish third-party content.

## Setup Instructions

1. Create `case-LAB-04-META-2026-001` with `images`, `working`, `metadata-record`, and `output`.
2. Create two 128 MiB sparse files named `META-A.dd` and `META-B.dd`.
3. On image A, create a GPT table with an EFI System Partition and an ext4 data partition. Use `sgdisk` to generate fresh GUIDs.
4. Format the data partition with `mkfs.ext4 -L LABDATA` so the label is synthetic and non-personal.
5. On image B, format a single ext4 volume with the same label `LABDATA` but a different UUID.
6. Copy the images into `working/` and set the originals read-only.
7. Hash both original images and record the values.
8. Attach working copies through loop devices if a tool requires a block device.

> [!important]+ Labels are not identities
>
> Two volumes can share a label. A label is a human-friendly string chosen by a user or installer. It is not a unique identifier. This lab deliberately uses the same label twice to show that point.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Confirm the exact device path before any imaging command. Never image the host disk.

## Evidence Preservation Instructions

Keep originals read-only. Use working copies for all tools. `tune2fs` and `sgdisk` can change metadata; in this lab they are used only during creation on disposable files, never on the evidence copies.

Record metadata before any tool writes to a working copy. If a tool requires a writable mount, use a new copy and note the change. Prefer `blkid` and `dumpe2fs` in read-only mode because they read superblock structures directly.

Store the metadata inventory in `metadata-record/`, separate from the images. A metadata record is analytical output and must not be written into the evidence image.

## Step-by-Step Procedure

1. Confirm original images are read-only and hashed.
2. Run `blkid` on each working image and record type, label, and UUID.
3. Run `sgdisk -p` on image A and record the disk GUID and partition GUIDs.
4. Run `dumpe2fs -h` on each ext4 volume and record feature flags, block size, inode count, and time fields.
5. Run `fsstat` as an independent check on the ext4 volumes.
6. Inspect the GPT header bytes with `xxd` and locate the disk GUID region.
7. Write a Python parser that extracts the disk GUID and first partition type GUID from the raw image.
8. Build a comparison table for the two images.
9. State which fields match and which differ.
10. Write a report that separates observation from interpretation.

## Commands and Code

The commands below are illustrative and not executed for this document. Validation status: NOT_TESTED.

```bash
# Create GPT layout on image A
sgdisk --zap-all working/META-A.dd
sgdisk -n 1:2048:34815 -t 1:ef00 working/META-A.dd
sgdisk -n 2:34816:262143 -t 2:8300 working/META-A.dd
```

Purpose: create a new GPT with two partitions. `--zap-all` removes existing labels and GUIDs. `-n` adds a partition with start and end sectors. `-t` sets a type code. Expected output is a summary of changes. Never run this on an evidence image.

```bash
# Read identifier information from both images
blkid working/META-A.dd
blkid working/META-B.dd
```

Purpose: show block-device attributes found in superblocks. Expected output includes `TYPE`, `LABEL`, and `UUID` when present. A missing `UUID` means the superblock was not recognized or the tool lacks support for that format.

```bash
# Display GPT metadata
sgdisk -p working/META-A.dd
```

Purpose: print the partition table with disk GUID and partition GUIDs. Expected output is a table followed by identifier lines. Record every GUID exactly, including hyphens.

```bash
# Read ext4 superblock fields
sudo dumpe2fs -h working/META-A.dd 2>/dev/null | head -n 60
```

Purpose: show the superblock header without the full block listing. `-h` limits output to the header. Expected output includes volume name, last mounted path, UUID, feature flags, and time fields. A bad magic number error means the superblock location is not where the tool expects it.

```bash
# Independent file-system view
fsstat working/META-A.dd | head -n 30
```

Purpose: confirm the file-system type and parameters with a different parser. Expected output is a structured summary. Agreement between tools increases confidence in the observation; disagreement must be investigated.

```bash
# Inspect the GPT header region
xxd -s 512 -l 96 working/META-A.dd
```

Purpose: view the primary GPT header. The disk GUID is stored as 16 bytes at byte offset 56 within the header. The text `EFI PART` appears at the start. Expected output is a hex dump. GUID byte order is mixed-endian, so a direct string comparison with `blkid` output will not match without conversion.

The Python parser below reads the GPT header and formats the disk GUID.

```python
# Read the GPT disk GUID from a raw image. NOT_TESTED.
import uuid
from pathlib import Path

image = Path("working/META-A.dd")
with image.open("rb") as handle:
    handle.seek(512)
    header = handle.read(92)

signature = header[:8]
raw_guid = header[56:72]
disk_guid = uuid.UUID(bytes_le=raw_guid)

print("signature:", signature.decode("ascii", errors="replace"))
print("disk GUID:", disk_guid)
```

Objective: extract and display the GPT disk GUID. Dependencies: Python 3 standard library. Installation: system Python. Structure: seek to LBA 1, read 92 bytes, decode the signature, and convert 16 bytes with `bytes_le`. Key function: `uuid.UUID(bytes_le=...)` handles the mixed-endian layout used by GPT. Execution: run from the case directory. Expected output: a signature line and a hyphenated GUID. Error handling: a short read produces a wrong value; check that the signature is `EFI PART` first. Evidence integrity: the image opens in read-only mode. Limitations: the parser reads only the disk GUID, not partition entries, and assumes a 512-byte sector.

A small CSV inventory can be built from observed values.

```python
# Write a metadata inventory. NOT_TESTED.
from pathlib import Path

header = "field,image_a,image_b,stable"
rows = [
    ("label", "LABDATA", "LABDATA", "no"),
    ("type", "ext4", "ext4", "yes"),
    ("uuid", "observed-a", "observed-b", "no"),
]
lines = [header] + [",".join(row) for row in rows]
Path("metadata-record/inventory.csv").write_text("\n".join(lines) + "\n")
print("\n".join(lines))
```

Objective: store comparison fields in a structured record. Dependencies: Python 3 standard library. Structure: a header row plus observed values. Key detail: replace placeholder text with actual tool output. Evidence integrity: writes only to the record directory. Limitations: the script does not collect values automatically.

## Expected Output

The learner should see a shared label, different file-system UUIDs, and different disk GUIDs. Illustrative values only, not captured output:

```text
Image A: TYPE="ext4" LABEL="LABDATA" UUID="1111-aaaa"
Image B: TYPE="ext4" LABEL="LABDATA" UUID="2222-bbbb"
```

```text
Disk GUID: 12345678-1234-1234-1234-123456789abc
```

These values are examples. Real GUIDs and UUIDs are generated at creation time and must be observed, never invented.

## Technical Explanation

Disk metadata exists at several layers. Device-level metadata includes model, serial number, and firmware version reported by the operating system. Partition-level metadata includes the GPT disk GUID, the partition type GUID, and the unique partition GUID. File-system-level metadata includes the volume label, file-system UUID, feature flags, block size, and time fields in the superblock.

A GUID (Globally Unique Identifier) is a 128-bit value used in GPT. A UUID (Universally Unique Identifier) is the same size and is used by ext4 and many other systems. The terms are nearly interchangeable in practice. The byte order differs between on-disk GPT structures and the text display, which is why a raw hex dump does not look like the formatted string.

The GPT disk GUID identifies the partition table. It is generated when the table is created and can be regenerated by tools. It does not identify the physical disk across all workflows. A disk re-partitioned with the same data gets a new disk GUID.

The ext4 UUID identifies the file system. It can be changed with `tune2fs`. It is not a cryptographic identity and it is not tied to hardware. The label is even weaker: it is a human-readable string chosen at formatting time. Two volumes can share a label, as this lab demonstrates.

Superblock time fields record file-system events. The last mount time and last write time reflect file-system activity, not user actions. They depend on the system clock and timezone. A volume moved between hosts can carry a time from a different clock. Report these fields as recorded values with explicit uncertainty.

Feature flags indicate which ext4 capabilities are enabled. They matter for tool compatibility. A parser that does not understand a flag may misread other fields. Record the flags so another examiner knows what the parser faced.

## Evidence Interpretation

Observation: both images have label `LABDATA`. Interpretation: the same human-readable string was chosen at formatting. Supported conclusion: the labels match. Unsupported conclusion: the volumes came from the same system. Labels are chosen by people and installers and are easy to reproduce.

Observation: the file-system UUIDs differ. Interpretation: the volumes were formatted at different times or had different identifiers assigned. Supported conclusion: they are distinct file systems at the identifier level. Unsupported conclusion: they never coexisted on one host. A host can hold many volumes.

Observation: the GPT disk GUID exists only on image A. Interpretation: image A has a GPT partition table and image B does not. Supported conclusion: the containers differ. Unsupported conclusion: image B was created earlier or later.

Observation: `dumpe2fs` and `fsstat` agree on block size. Interpretation: both parsers read the same structure correctly. Supported conclusion: the block size observation is reliable. Unsupported conclusion: the volume has no damage. These tools read selected fields, not every structure.

Observation: a last mount time is present. Interpretation: the file system recorded a mount event at that clock value. Alternative explanation: the value was copied by a cloning tool or changed by a metadata editor. Do not tie it to a person.

## Alternative Explanations

Matching labels can result from a standard installation script, a shared company naming convention, or deliberate copying. A label is a weak correlation signal at best.

A changed UUID can result from reformatting, from a cloning tool that assigns new identifiers, or from an explicit change with `tune2fs`. The same physical volume can have two UUIDs at two points in time. Conversely, a clone can preserve a UUID exactly, so a matching UUID does not prove two images are independent.

A missing GUID field can mean the tool could not parse the structure, not that the structure is absent. Check the raw bytes before concluding that a field does not exist.

A time field that seems inconsistent with other evidence may reflect clock drift, timezone conversion, or a host in a different region. State the timezone assumption explicitly in every report.

## Validation Procedure

1. Confirm both original images are read-only and hashes are unchanged.
2. Confirm `blkid`, `dumpe2fs`, and `fsstat` agree on file-system type and block size.
3. Confirm the GPT signature `EFI PART` appears in image A at LBA 1.
4. Confirm the Python parser's GUID matches `sgdisk` output after endian conversion.
5. Confirm every recorded UUID and GUID was copied from tool output.
6. Confirm the comparison table lists both matching and differing fields.
7. Confirm metadata was written only to `metadata-record/`.
8. Have a second learner check two GUID strings character by character.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

Metadata fields are mutable. They are useful for correlation, not attribution. The lab uses ext4 and GPT; NTFS, APFS, and FAT expose different fields. Device-level metadata from a physical disk is not available for a loopback file.

Tool output depends on parser support for file-system features. A new feature flag can produce incomplete output even when the image is healthy. The Python parser handles only one GPT field and assumes a 512-byte sector.

The lab does not cover host records such as `/etc/fstab` or registry mount points. Correlating a volume identifier with a host requires those external sources and a separate chain of reasoning. A matching identifier is a lead, not a conclusion about where the volume was used.


## Troubleshooting

If the device path is wrong, stop before running any imaging command. A short image usually means a read error; record it and acquire again into a new file. A hash mismatch invalidates the working copy.

## Cleanup Instructions

1. Detach any loop devices used for inspection.
2. Confirm original images are read-only and unchanged.
3. Keep the metadata inventory in `metadata-record/`.
4. Delete temporary working copies if instructed.
5. Do not use `tune2fs` or `sgdisk` on evidence images at any point.
6. Record cleanup time and performer.

## Review Questions

1. Name three layers of disk metadata and give one field from each.
2. Why is a volume label not a unique identifier?
3. What does a GPT disk GUID identify, and what does it not prove?
4. Why does a raw hex dump of a GUID not match the formatted string?
5. Why should file-system time fields not be tied to a person?
6. How can a matching UUID arise without a shared history?

## References

- [GPT fdisk documentation](https://www.rodsbooks.com/gdisk/) — Roderick W. Smith. Accessed 2026-11-27.
- [util-linux blkid manual](https://www.man7.org/linux/man-pages/man8/blkid.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [ext4 documentation in the Linux kernel](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — Linux kernel documentation. Accessed 2026-11-27.
- [tune2fs manual](https://www.man7.org/linux/man-pages/man8/tune2fs.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
