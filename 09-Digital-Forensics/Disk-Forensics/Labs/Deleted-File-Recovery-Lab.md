---
title: Deleted File Recovery Lab
aliases:
  - Metadata-Based Recovery Lab
tags:
  - digital-forensics
  - disk-forensics
  - lab
  - recovery
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: disk-forensics
difficulty: intermediate
---

# Deleted File Recovery Lab

> [!info]+ Key idea
>
> Metadata-based recovery follows file-system records left behind after deletion. It can restore names and paths that carving cannot, but success depends on how much metadata survived.

## Lab Title

Deleted File Recovery Lab, Module 04 Lab 5. This lab recovers synthetic deleted files from an ext4 image using read-only metadata analysis.


## Objective

The objective of this lab is to practice deleted file recovery on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. The learner should understand inodes and directory entries at a basic level. The concepts are introduced in this domain's notes on [[Inodes]] and [[Directory-Entries]].

## Estimated Completion Time

100 to 130 minutes. This includes image creation, deletion, metadata inspection, recovery, and reporting.

## Learning Objectives

After finishing this lab, the learner can:

1. Explain what an operating system changes when a file is deleted.
2. Compare metadata-based recovery with signature carving.
3. Use The Sleuth Kit tools `fls`, `istat`, and `icat` on a working copy.
4. Recover deleted file content to a separate output directory.
5. Interpret inode link counts, block pointers, and timestamps after deletion.
6. Recreate a deleted file's name and path where metadata survives.
7. State clearly what recovery does and does not prove about human actions.


## Prerequisites

Basic storage concepts and partition structure. Read `[[Storage-Device-Fundamentals]]` and `[[MBR]]` before starting.

## Background Scenario

A training workstation was used to prepare a report. Three synthetic files were deleted during cleanup. A supervisor asks whether the content can be recovered and what can be said about the deletion. The examiner must work from a forensic image and must not change the image during examination.

> [!warning]+ Authorized environment only
>
> Use only images you create or images you are authorized to examine. Recover files to a separate directory. Never run file-system repair tools on an evidence image.

The scenario is fictional. All names and data are synthetic.

## Evidence Description

The evidence is a 128 MiB raw image containing one ext4 file system. It holds eight synthetic text files and two small generated images. Three text files and one image are deleted before acquisition. A small amount of unrelated activity follows the deletion to simulate normal reuse.

The image contains no real personal information. Every file is created inside the lab.

## Evidence Identifiers

| Identifier | Example value (illustrative) | Purpose |
|---|---|---|
| Case number | `LAB-04-DEL-2026-001` | Groups records |
| Source image | `DEL-SOURCE.dd` | Names the acquired image |
| Working copy | `DEL-work.dd` | Names the examined copy |
| Deleted files | `DEL-01` through `DEL-04` | Names targets without guessing content |
| Known originals | `known/` | Holds pre-deletion copies for comparison |
| Recovery output | `output/recovered/` | Holds recovered files |
| Examiner | Learner initials | Records the operator |

Use real values in the case record. Illustrative values belong only in training text.

## Authorization and Scope

The authorization covers the synthetic image and derived copies. The examiner may read all metadata and content. The examiner may write recovered files to `output/recovered/`. The examiner may not mount the image read-write. The examiner may not modify the source image or run repair tools.

The examination question is: can the deleted files be recovered by metadata, and what metadata survived? The lab does not determine who deleted the files or when in wall-clock terms beyond what timestamps suggest.

## Required Software

- Linux host with `e2fsprogs` for `debugfs` and `dumpe2fs`.
- The Sleuth Kit for `fls`, `istat`, `icat`, `fsstat`, and `ils`.
- `sha256sum` and `file`.
- `python3` for record formatting.

All packages are open source and available in common repositories. No commercial license is needed.

## Tool Versions

```bash
fls -V
icat -V
debugfs -V 2>&1 | head -n 2
dumpe2fs -V 2>&1 | head -n 2
```

Purpose: record tool versions. Expected output is version strings. Some Sleuth Kit tools print a version with `-V`; others print it with no arguments. Capture whatever the tool provides and write it to `recovery-record/tools.txt`. Version data matters because metadata parsers change with file-system features.

## Lab Architecture

The workflow separates deletion from analysis. A working copy is attached read-only through a loop device. Recovery writes to a distinct output directory.

```mermaid
flowchart TD
  A["Create files and record digests"] --> B["Delete selected files"]
  B --> C["Acquire image"]
  C --> D["Create working copy"]
  D --> E["Mount or open read-only"]
  E --> F["List deleted entries with fls"]
  F --> G["Inspect inode with istat"]
  G --> H["Extract content with icat"]
  H --> I["Compare digests with known originals"]
```

Each tool reads the same working copy. The arrow from inspection to extraction means the inode number learned from `fls` is the input for `icat`. The final comparison measures recovery quality without making claims about intent.

## Dataset Source

The dataset is generated by the learner. Create the files with a text editor or a small script. Create the images with a local generator. No external dataset is required.

For extended practice, a learner may use a public file-system image from Digital Corpora at `https://digitalcorpora.org/`, after checking the current license and terms. This lab does not depend on an external source.

## Dataset Licensing Information

The generated files and image are original synthetic material. The learner may release them under CC0 1.0 Universal for this exercise. Third-party images keep their own licenses. Do not redistribute third-party images and do not mix them into this case without recording source and license.

## Setup Instructions

1. Create `case-LAB-04-DEL-2026-001` with `known`, `images`, `working`, `recovery-record`, and `output/recovered` directories.
2. Create a 128 MiB sparse file and format it with ext4 using `mkfs.ext4`.
3. Create the synthetic files in `known/` and record their SHA-256 digests.
4. Mount the image loopback read-write, copy the files into it, and record the resulting paths.
5. Delete three text files and one image with the ordinary delete command.
6. Create and delete one unrelated temporary file to simulate reuse.
7. Unmount the image and acquire `images/DEL-SOURCE.dd` with `dd`.
8. Copy the image into `working/DEL-work.dd`.
9. Set the source image read-only and record its hash.

> [!important]+ Read-only examination
>
> Mount the working copy with the `ro` option or open it through The Sleuth Kit, which reads images directly. A read-write mount can update metadata and destroy the very records this lab studies.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Confirm the exact device path before any imaging command. Never image the host disk.

## Evidence Preservation Instructions

Preserve the source image with `chmod 444`. Verify with `ls -l`. Use only the working copy for every tool. The Sleuth Kit reads image files without mounting them, which is the safest approach for this lab.

Do not run `fsck` (file-system consistency check) on either copy. A repair tool may clear exactly the inconsistent structures that contain deleted-file metadata. If a file system must be repaired for a legitimate reason, work on a new copy and document the command and its effects.

Write recovered files to `output/recovered/` with generated names. Recovered file names from metadata are useful context, but keep them separate from the known originals so comparisons remain clear.

## Step-by-Step Procedure

1. Confirm the source image hash and read-only state.
2. Use `fsstat` to record the file-system type, block size, and inode range.
3. Use `fls -r -d` on the working copy to list deleted entries and their inode numbers.
4. For one deleted inode, run `istat` and record link count, timestamps, and block pointers.
5. Extract the content with `icat` into `output/recovered/`.
6. Repeat for the other deleted inodes.
7. Use `fls -r -p` to view full paths where the metadata still supports path reconstruction.
8. Compare digests with the `known/` directory.
9. Use `debugfs` on a separate copy to check the inode records directly if needed.
10. Write a report separating observed metadata from interpretation.

## Commands and Code

Commands below are illustrative and not executed for this document. Validation status: NOT_TESTED.

```bash
# Format the test image
truncate -s 128M images/new.ext4
mkfs.ext4 -q -F images/new.ext4
```

Purpose: create an ext4 file system in a file. `-q` reduces output and `-F` forces operation on a regular file. Expected output is a formatted image with no text under `-q`. If the tool refuses to format a mounted file, unmount it first.

```bash
# List deleted entries recursively
fls -r -d working/DEL-work.dd
```

Purpose: list deleted file and directory entries with their inode numbers. `-r` recurses and `-d` shows deleted entries. Expected output has lines beginning with `d/d` for deleted regular files. An empty result means the directory entries were overwritten or the image path is wrong.

```bash
# Inspect one inode
istat working/DEL-work.dd 12345
```

Purpose: show inode metadata. Replace `12345` with an inode number from `fls`. Expected output includes the link count, sizes, time values, and block pointers. A link count of zero is typical after deletion. If block pointers are missing, the content may have been overwritten.

```bash
# Extract deleted file content
icat working/DEL-work.dd 12345 > output/recovered/recovered-001.bin
```

Purpose: write the content of an inode to a new file. `icat` reads the image and writes raw bytes to standard output, which is redirected into the output directory. Expected output is a file whose size should match the recorded size. Do not redirect into `working/` or `images/`.

```bash
# Reconstruct full paths where possible
fls -r -p working/DEL-work.dd
```

Purpose: display entries with full path prefixes. Deleted entries may appear with their original parent path intact. Expected output is a tree-like listing. Paths can be incomplete if a parent directory was also deleted.

```bash
# File-system summary
fsstat working/DEL-work.dd | head -n 40
```

Purpose: show file-system parameters such as block size, inode size, and feature flags. Expected output is a structured summary. Record the block size because it sets the unit used in `istat` block pointers.

```bash
# Direct inode inspection on a disposable copy
sudo debugfs -R 'stat <12345>' working/DEL-work.dd
```

Purpose: read an inode through the ext4 debugging tool. The angle brackets around the inode number are part of the required syntax. Expected output is a detailed inode dump. Use this on a copy only; `debugfs` can write if given write commands.

A Python helper can build a recovery manifest from recorded values.

```python
# Write a recovery manifest from observed metadata. NOT_TESTED.
from pathlib import Path

rows = [
    ("DEL-01", "12345", "deleted", "recovered-001.bin"),
    ("DEL-02", "12346", "deleted", "recovered-002.bin"),
]
header = "evidence_id,inode,state,output_file"
lines = [header] + [",".join(row) for row in rows]
Path("recovery-record/manifest.csv").write_text("\n".join(lines) + "\n")
print("\n".join(lines))
```

Objective: store recovery metadata in a simple comma-separated file. Dependencies: Python 3 standard library. Installation: system Python. Structure: a list of tuples is joined into CSV lines and written to disk. Key detail: values must come from tool output, not from guesses. Execution: run after recovery. Expected output: the manifest printed and saved. Error handling: a missing directory raises an error, so create directories first. Evidence integrity: only the record directory is written. Limitations: the script does not verify that output files exist; add a check if a stricter workflow is needed.

## Expected Output

The learner should see deleted entries in `fls`, inode metadata with zero link count in `istat`, and recovered content whose digests match some known originals. Illustrative summary only, not captured output:

```text
d/d 12345: synthetic-report.txt
d/d 12346: draft-notes.txt
```

```text
recovered-001.bin: digest matches known/synthetic-report.txt
recovered-002.bin: partial, extra trailing bytes
```

Do not paste illustrative inode numbers or digests into a real report. Every value must come from the lab host.

## Technical Explanation

Deleting a file on an ext4 file system involves several changes. The directory entry is marked as unused or removed from the directory block. The inode's link count drops, and when it reaches zero the inode and its blocks are marked free in bitmaps. The file content often remains unchanged until those blocks are allocated to new data.

Recovery works because those structures are still readable. The Sleuth Kit reads the image directly and interprets the file-system structures. `fls` finds directory entries, including entries marked deleted. `istat` reads an inode and reports its metadata and block pointers. `icat` reads the blocks listed in the inode and writes their bytes.

A zero link count is typical after deletion. It does not prove that the content is gone. It means the file system no longer has a live name pointing to the inode. The data blocks remain until reused.

Timestamps in an inode can survive deletion. The modification time, change time, and access time describe file-system events relative to the system clock. They do not prove when a person acted. Clock drift, timezone settings, and later metadata updates can change their meaning. Report them as recorded values, not as testimony.

Partial recovery happens when some blocks were reused. `icat` still reads whatever the inode points to, so the output can contain old and new data mixed together. Digest comparison in the lab reveals this clearly. In real casework, structural validation and context replace the known-original comparison.

Directories complicate recovery. If a parent directory entry was overwritten, path reconstruction fails even though the file inode survives. The file can still be extracted by inode number. Record both the content result and the path result separately.

## Evidence Interpretation

Observation: `fls -d` lists an entry with an inode number. Interpretation: a directory entry marked deleted exists. Supported conclusion: a file name was present in that directory at some earlier point. Unsupported conclusion: the file was deleted by a user action; the entry may be a leftover from a rename or a tool operation.

Observation: `istat` reports a zero link count and intact block pointers. Interpretation: the inode is no longer linked but still describes data location. Supported conclusion: content extraction is likely possible. Unsupported conclusion: the extracted bytes are the most recent version of the file.

Observation: a recovered digest matches a known original. Interpretation: exact content recovery succeeded. Alternative explanation: the same content existed in another file that was also deleted. Metadata cannot distinguish identical copies without names.

Observation: a recovered file has extra trailing bytes. Interpretation: some blocks were reused or the file spanned slack space. Record the file as partial and describe the discrepancy in bytes.

Observation: `fls -p` cannot show a full path. Interpretation: parent directory information is incomplete. Do not guess the path from the file name.

## Alternative Explanations

A deleted entry can result from a normal delete command, a rename, a file-system repair, or an application that writes through a temporary file. These operations can leave similar metadata. Only surrounding context supports a conclusion about which occurred.

A zero link count with intact content can also occur for a file whose name was replaced by a new version. The old inode remains until its blocks are reused. This is common with editors and backup software.

Timestamps can be changed by tools that copy or touch files. A modification time that looks old does not prove old content. The change time in ext4 records inode-level changes and may give a different signal, but it is also tool-dependent.

A failed recovery does not prove that the file never existed. The blocks may have been overwritten by subsequent writes. Absence of evidence is not evidence of absence.

## Validation Procedure

1. Confirm the source image hash is unchanged after examination.
2. Confirm the working copy was opened read-only by The Sleuth Kit or mounted with `ro`.
3. Confirm each inode number used with `icat` came from `fls` or `ils` output.
4. Confirm recovered files were written only to `output/recovered/`.
5. Compare each recovered digest with the known originals and record the result.
6. Record the size reported by `istat` beside the actual recovered file size.
7. Confirm no repair tool was run on any copy.
8. Have a second learner verify at least one recovery by repeating the `icat` command.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

Recovery depends on metadata survival. Heavy use after deletion reduces success. Solid-state drives with TRIM may discard blocks before acquisition. The lab uses ext4; NTFS, APFS, and FAT behave differently and require different tools.

The Sleuth Kit output is precise but requires interpretation. A tool line such as `d/d` is an observation, not a conclusion. Reports must keep the two separate.

The lab does not cover encrypted file systems or compressed files. Recovery of an encrypted file without a key yields ciphertext that cannot be validated by digest against a known plaintext.

Finally, the lab measures recovery against known originals. That comparison is available because the learner created the data. In casework the original is unknown, so the examiner must rely on structure, content review, and corroboration. A recovered result should be reported as a candidate until those checks are done. Record the validation method beside every result.


## Troubleshooting

If the device path is wrong, stop before running any imaging command. A short image usually means a read error; record it and acquire again into a new file. A hash mismatch invalidates the working copy.

## Cleanup Instructions

1. Close all tools and unmount any loop mounts.
2. Keep recovered files in `output/recovered/` for review.
3. Confirm the source image is still read-only and unchanged.
4. Remove temporary files created during setup if they are no longer needed.
5. Save tool versions and the manifest in `recovery-record/`.
6. Record cleanup date and performer.

## Review Questions

1. What changes on ext4 when a file is deleted, and what often remains?
2. Why can `icat` recover a file when `fls -p` cannot show its path?
3. What does a zero link count mean, and what does it not mean?
4. Why must a file-system repair tool not be run on an evidence image?
5. How does digest comparison help in a lab but not in a typical real case?
6. Why do timestamps not prove when a person deleted a file?

## References

- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — Basis Technology and The Sleuth Kit community. Accessed 2026-11-27.
- [ext4 documentation in the Linux kernel](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — Linux kernel documentation. Accessed 2026-11-27.
- [debugfs manual](https://www.man7.org/linux/man-pages/man8/debugfs.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [SWGDE Best Practices for Forensic Imaging](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
