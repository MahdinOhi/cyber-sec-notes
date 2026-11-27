---
title: Autopsy and Sleuth Kit Comparison Lab
aliases:
  - Autopsy Sleuth Kit Comparison Lab
tags:
  - digital-forensics
  - forensics-tools
  - comparison
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 10 Forensics Tools
difficulty: intermediate
---

# Autopsy and Sleuth Kit Comparison Lab

> [!info]+ Key idea
>
> Autopsy and The Sleuth Kit share the same underlying framework but present different interfaces. In this lab you examine one synthetic image with both, compare their outputs, and document where each tool is strong, where it is limited, and which observations need independent verification.

## Lab Title

Autopsy and The Sleuth Kit Comparison Lab: examining the same synthetic disk image with a graphical platform and its command-line foundation.


## Objective

The objective of this lab is to practice autopsy sleuth kit comparison on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. You should understand file-system metadata and basic command-line use. The challenge is not tool installation but careful comparison and honest reporting of differences.

## Estimated Completion Time

180 to 240 minutes. The time covers setup, image verification, two examinations, a structured comparison, and a written limitation statement.

## Learning Objectives

After finishing this lab you can:

1. Explain the relationship between Autopsy and The Sleuth Kit.
2. Verify a working copy before analysis.
3. Recover a deleted file with both interfaces.
4. Compare artefact counts and metadata fields across tools.
5. Distinguish an observation from an interpretation in tool output.
6. Document at least three limitations of each approach.
7. Write a finding that states what the tools support and what they do not.


## Prerequisites

Familiarity with the underlying forensic domain. Read the related domain and tool notes before starting.

## Background Scenario

A training coordinator supplies a synthetic disk image for a comparison exercise. The image contains a small file system, a few text files, and one file that was deliberately deleted before the image was made. You are asked to find the deleted file, identify its metadata, and compare how Autopsy and The Sleuth Kit present the result.

The case is fictional. All content is generated text. You work in an isolated virtual machine. You do not have permission to examine any other system.

> [!warning]+ Ethical boundary
>
> Use only the supplied synthetic image and an authorised laboratory. Do not point either tool at a real disk, a shared drive, or a system you do not own. Do not modify the source image.

## Evidence Description

The evidence is a raw disk image containing one FAT or NTFS-style partition with a small set of files. It includes:

- Three text files with generated content.
- One subdirectory with a second text file.
- One file that was deleted before imaging, leaving a recoverable directory entry or metadata record.
- File timestamps that were set deliberately during creation.

The image is a bitstream copy of a disposable virtual disk. It has a recorded SHA-256 value supplied by the coordinator. Your first task is to confirm that value.

## Evidence Identifiers

| Identifier | Value or rule | Purpose |
|---|---|---|
| Case number | `LAB-TOOL-01` | Labels all outputs |
| Evidence item | `IMG-001` | Synthetic disk image |
| Source file name | `lab-disk.img` | Local working file |
| Image hash | SHA-256 supplied by coordinator | Verifies the copy |
| Working copy | `lab-disk-working.img` | File used for all tool runs |
| Examiner | Your laboratory alias | Appears in notes |
| Examination date | Date of the session | Appears in notes |
| Timezone | UTC for all reported times | Prevents ambiguity |

## Authorization and Scope

The lab coordinator authorises examination of `IMG-001` inside the isolated virtual machine. The scope is the supplied image only. You may not mount the image as writable, may not alter the original copy, and may not use network access to obtain additional data. Any output must be written to the designated case output directory.

## Required Software

- Autopsy, installed from the official distribution.
- The Sleuth Kit command-line tools, bundled with Autopsy or installed separately.
- A hashing utility such as SHA-256 tooling provided by the operating system.
- A text editor for the comparison table and report.
- An isolated virtual machine with enough free disk space for case output.

## Tool Versions

Record the exact versions before starting.

| Tool | Version field | Where to find it |
|---|---|---|
| Autopsy | Application version | Help, About |
| The Sleuth Kit | `fls -V`, `icat -V` | Command line |
| Hash utility | Tool help | Command line |
| Host operating system | OS version and build | System information |

A version difference is a legitimate explanation for output differences. Do not compare results from different versions without noting the fact.

## Lab Architecture

The diagram shows the evidence flow and the point where the two tools diverge.

```mermaid
flowchart TD
  A["Source synthetic image"] --> B["Verify SHA-256"]
  B --> C["Create verified working copy"]
  C --> D["Autopsy graphical case"]
  C --> E["Sleuth Kit command line"]
  D --> F["Autopsy artefact view"]
  E --> G["fls icat and istat output"]
  F --> H["Comparison table"]
  G --> H
  H --> I["Written findings and limitations"]
```

Both tools read the same working copy. Outputs go to separate directories. The comparison table combines observations; it does not replace either tool's output.

## Dataset Source

The primary dataset is a synthetic disk image created for this lab by the training coordinator. It contains generated text only and no real personal information. If your course instead supplies a public sample image, record its exact name, URL, and download date here before use.

Public images can be obtained from Digital Corpora at `https://digitalcorpora.org/` and from NIST CFReDS at `https://www.cfreds.nist.gov/`. These organisations are authoritative, but each sample carries its own terms. Do not assume that a sample is redistributable.

## Dataset Licensing Information

The synthetic image used here is generated teaching material. It carries no third-party licence obligations beyond the training programme's own rules. You may use it inside the laboratory and may describe it in a report. You may not redistribute it outside the course without permission.

If you substitute a public dataset, record the licence statement shown on that dataset's download page, the download date, and any attribution requirement. Do not state that a dataset is free or open merely because it is reachable. If the licence is unclear, do not use the dataset.

## Setup Instructions

1. Start the isolated virtual machine and log in with the laboratory account.
2. Create the case directories.

```bash
mkdir -p /case/lab01/evidence /case/lab01/output/autopsy /case/lab01/output/tsk
```

3. Copy the supplied image into the working directory under the name `lab-disk-working.img`.
4. Record the supplied SHA-256 value in your notes.
5. Confirm the host has enough free space for an Autopsy case database.
6. Launch Autopsy and note the version. Confirm the command-line tools respond.

```bash
fls -V
icat -V
```

Expected output is a version line for each tool. If a command is not found, fix the PATH or installation before continuing.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Run tools against working copies only. Record the installed tool version before analysis.

## Evidence Preservation Instructions

The original image stays in a read-only evidence folder. All tool runs use the working copy.

```bash
sha256sum /case/lab01/evidence/lab-disk.img
sha256sum /case/lab01/working/lab-disk-working.img
```

Compare both values with the coordinator's value. If any value differs, stop and report the discrepancy. Do not continue analysis and do not silently replace the file.

After each tool run, hash the working copy again. A stable hash supports the statement that your tools did not change the image.

## Step-by-Step Procedure

1. Verify the working copy hash and record it.
2. In Autopsy, create a new case named `LAB-TOOL-01`.
3. Add `lab-disk-working.img` as a disk image data source.
4. Run the default ingest modules. Record every module selected.
5. In the file tree, browse the partition and record the files visible.
6. Search the deleted-file or file-system views for the deliberately deleted file. Note how Autopsy presents its name and metadata.
7. Export the recovered file to the Autopsy output directory and hash it.
8. Open a terminal. List the partition with `fls`.
9. Identify the deleted entry and its metadata address.
10. Use `istat` on that address to read metadata.
11. Use `icat` to export the deleted file to the Sleuth Kit output directory.
12. Hash the exported file and compare with the Autopsy export.
13. Fill in the comparison table.
14. Write the finding and limitation statement.

## Commands and Code

List the image partitions. Validation status: NOT_TESTED; commands are documented tool syntax and must be run in your own laboratory.

```bash
mmls /case/lab01/working/lab-disk-working.img
```

`mmls` prints the partition table with offsets. Record the offset of the partition you will examine.

List files including deleted entries.

```bash
fls -r -p -o <offset> /case/lab01/working/lab-disk-working.img > /case/lab01/output/tsk/fls-all.txt
```

`-r` recurses, `-p` shows full paths, and `-o` sets the partition offset in sectors. Deleted entries are normally marked. Record the exact address shown for the deleted file.

Read metadata for that address.

```bash
istat -o <offset> /case/lab01/working/lab-disk-working.img <address>
```

`istat` prints the metadata record including timestamps and size. Copy the output into your notes.

Export the deleted content.

```bash
icat -o <offset> /case/lab01/working/lab-disk-working.img <address> \
  > /case/lab01/output/tsk/recovered.txt
sha256sum /case/lab01/output/tsk/recovered.txt
```

`icat` writes the data associated with the address. The hash lets you compare with the Autopsy export.

## Expected Output

Illustrative expected observations, not fabricated tool output:

- `mmls` shows at least one partition with an offset.
- `fls` shows three live files, one subdirectory file, and one deleted entry.
- `istat` shows timestamps and a size for the deleted entry.
- `icat` produces a text file whose hash matches the Autopsy export if both tools recovered the same content.
- Autopsy shows the deleted file in its deleted-file view with a name derived from the metadata record.

Exact names, timestamps, and hashes depend on the supplied image. Do not copy values from this note into your report.

## Technical Explanation

Autopsy and The Sleuth Kit share core libraries. Autopsy adds a case database, ingest modules, and a graphical interface. The Sleuth Kit exposes individual commands such as `fls`, `istat`, and `icat`. Because both use the same parsing logic, agreement is expected for straightforward artefacts. Differences arise from presentation, module settings, and the way each tool handles damaged or partially overwritten metadata.

A deleted file remains recoverable when its metadata record and data units still exist and have not been reused. The file name shown by a tool comes from the directory entry or metadata record. It may be incomplete. A recovered timestamp describes metadata values, not a verified time of user action. See [[File-Timestamps]] and [[Deleted-MFT-Records]].

## Evidence Interpretation

Observation: both tools reported a deleted file and produced an export with the same hash. This supports the statement that the same data units were recovered by both paths.

Interpretation: the file was deleted before imaging. This is supported by the deleted flag and the comparison with the live file list.

Unsupported conclusion: who deleted the file and when. Timestamps can reflect file creation, modification, or metadata changes. They do not identify an actor. Write the unsupported part explicitly in your report.

If the two exports differ, state that as an observation. Do not decide which tool is correct until you inspect the metadata record and the raw bytes.

## Alternative Explanations

- A deleted entry may be a leftover from file system normalisation rather than a user deletion.
- A recovered name may be partial because the directory entry was overwritten.
- A mismatch between exports may come from a wrong partition offset, not a tool defect.
- A timestamp may reflect a copy operation during image construction.
- Autopsy may not display a file if an ingest module filtered it.

List these alternatives and say what would test each one.

## Validation Procedure

1. Confirm the working copy hash before and after analysis.
2. Confirm both exports have the same hash. If not, re-check the offset and address.
3. Open the recovered text file and confirm it contains generated laboratory content.
4. Re-run `fls` and compare with the first output hash.
5. Have a partner repeat the Autopsy export and compare hashes.
6. Record the comparison table with tool versions and settings.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

Autopsy limitations for this lab:

- Ingest modules may hide artefacts behind filters.
- The graphical view can summarise metadata instead of showing raw fields.
- Case database behaviour adds derived records that must be preserved.
- A beginner may trust the artefact tree without checking source addresses.

The Sleuth Kit limitations for this lab:

- Commands require correct offsets and addresses.
- Output is raw and needs interpretation.
- No built-in case management or annotation.
- A wrong offset produces plausible but wrong results.

Shared limitations:

- Neither tool proves who acted or why.
- Neither tool recovers overwritten data.
- Both depend on file-system support for the image.


## Troubleshooting

If a command fails, confirm the installed version and its help output. A tool that outputs no records may need a different input format. Never treat an empty result as a negative finding without a second method.

## Cleanup Instructions

1. Close Autopsy and export the case report if required.
2. Stop all command-line sessions.
3. Keep the original image and working copy in their folders.
4. Archive case notes, comparison table, and output hashes.
5. Delete temporary files created by the virtual machine if policy requires it.
6. Do not delete the evidence image. Retain it for the next session.

### Reporting the comparison honestly

A comparison lab produces two kinds of result. The first kind is the technical difference between tools. The second kind is the analyst's interpretation of that difference. The report must keep them apart.

Begin the report with the setup facts: image identifier, hash, tool versions, and the exact commands or module selections. These facts allow a reader to repeat the work. A comparison without version information is only an anecdote. Record also the partition offset used with the Sleuth Kit commands, because a different offset produces different output.

Next, present the comparison table. Each row names an artefact and the observation from each tool. Use neutral wording such as "reported" or "displayed" rather than "found the truth". When both tools agree, say that they agree. When they differ, say what differed: file name, timestamp, path, or metadata field.

| Difference observed | Likely technical cause | What to check before reporting |
|---|---|---|
| File name differs | Directory entry overwritten or tool uses metadata name | Compare raw metadata record |
| Timestamp differs | Timezone display or different timestamp field | Normalise both to UTC |
| One tool omits the file | Ingest filter or wrong offset | Re-run with recorded settings |
| Export hashes differ | Different byte range exported | Verify address and partition offset |

The interpretation section states what the comparison supports. Agreement between two tools that share a library is supporting evidence, not independent confirmation. Say that plainly. It is tempting to treat two outputs as two witnesses, but Autopsy and The Sleuth Kit share parsing logic. A genuine independent check would be a different tool family or direct byte inspection with [[Hex-Editors]].

The assumption section names what the tools cannot show. Neither tool proves when a person deleted a file. Neither tool establishes that the recovered content was the original content rather than a partial remnant. The timestamps describe metadata values and may reflect operations during image creation. See [[File-Timestamps]].

Limitations belong in a dedicated paragraph, not a footnote. State that the image is synthetic and small. State that a real image with damaged metadata may behave differently. State that the lab tested only one file system and one tool version. These statements do not weaken the exercise; they make the result usable.

Finally, archive the evidence. Keep the working copy, both exports, both logs, and the report together. A future reader should be able to answer the question again without rebuilding the dataset. See [[Forensic-Documentation]].

### Optional extension

If time permits, add a third tool from the same module, such as [[PhotoRec]] or [[Foremost]], and compare carving results with file-system-based recovery. Carving does not use metadata, so file names and timestamps will differ. That difference is educational: it shows that recovery method changes the evidence you get. Record the third tool's version and output hash in the same comparison table.

### Common student errors

Students often report that Autopsy "found" a file and the Sleuth Kit "did not", when in fact the file was visible in both but presented differently. The word found should be reserved for an artefact that exists in the evidence; both tools read the same evidence. Another common error is forgetting the partition offset in `fls` and `icat`. A wrong offset produces a valid-looking directory listing from the wrong place.

A third error is treating the Autopsy artefact tree as a file listing. The tree contains derived records created by modules. A file can be absent from the tree and still present in the data source. Use the file tree view for files and the artefact tree for parsed results. Confusing them leads to false absence claims.

| Error | Why it happens | Correction |
|---|---|---|
| "Autopsy found it, TSK did not" | Different presentation of same record | Compare source addresses |
| Wrong offset | Partition table not read | Run `mmls` first |
| Artefact tree used as file list | Module output is derived | Use the file tree view |
| Hash skipped | Assumption that tools are read-only | Hash before and after |

A fourth error is skipping the hash check after analysis. A tool can write temporary files near a working copy. Re-hashing confirms that the image itself did not change. If it did, stop and report the incident rather than continuing.

### What a completed report should contain

The report should include the case identifier, image hash, tool versions, partition offset, both exports with hashes, the comparison table, and a limitation paragraph. It should state clearly which observations came from which tool. It should state that agreement is expected because the tools share libraries. It should state that the deleted file's timestamp does not identify who deleted it.

A good report also includes one sentence about what was not tested. For example, this lab did not test a damaged partition table, an encrypted volume, or a file system outside the one supplied. That sentence prevents a reader from generalising beyond the exercise. See [[Forensic-Reporting]].

## Review Questions

1. Why is the working copy used instead of the original image?
2. What does `fls` show that Autopsy presents in a different form?
3. Why can two tools produce different file names for the same deleted record?
4. Which observation in your table supports the conclusion that the file was deleted?
5. Which conclusion about timing is not supported by the timestamps alone?
6. Name one setting in Autopsy that could change the result.
7. What would you check before reporting a mismatch between exports?
8. How does a matching hash help, and what does it not prove?

## References

- [Autopsy Digital Forensics Platform](https://www.autopsy.com/) — Basis Technology. Accessed 2026-11-27.
- [Autopsy User Guide](https://www.autopsy.com/support/documentation/) — Basis Technology. Accessed 2026-11-27.
- [The Sleuth Kit](https://www.sleuthkit.org/) — Brian Carrier and contributors. Accessed 2026-11-27.
- [The Sleuth Kit Command Line Documentation](https://www.sleuthkit.org/sleuthkit/man/) — Brian Carrier and contributors. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
