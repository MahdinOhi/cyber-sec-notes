---
title: TestDisk
aliases:
  - CGSecurity TestDisk
tags:
  - digital-forensics
  - forensics-tools
  - disk-forensics
  - partition-recovery
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Disk and File System Tools
difficulty: intermediate
---

# TestDisk

> [!info]+ Key idea
>
> TestDisk is a free, interactive tool that repairs partition tables and recovers deleted partitions and files by analyzing boot sectors and file-system structures. It is a current CGSecurity tool and the companion to [[PhotoRec]].

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Outputs shown are illustrative. Code validation is NOT_TESTED because no commands were executed during writing.

> [!warning]+ Never repair original evidence
>
> TestDisk can write partition tables and boot sectors. Use it on a working copy only. Writing a repaired partition table to original evidence destroys the original state and can invalidate the case.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

TestDisk is a data-recovery program developed by Christophe Grenier and distributed by CGSecurity. It focuses on partition recovery and boot-sector repair. It can recover lost partitions, rewrite partition tables, restore boot sectors, and undelete files in some file systems.

TestDisk is current and actively distributed. It is not a historical tool. It is often bundled with [[PhotoRec]] in the same package.

### Purpose and why it exists

Boot sectors and partition tables are small structures with large consequences. If a partition entry is overwritten or a boot sector is damaged, an entire volume can appear empty. TestDisk exists to reconstruct those structures from residual data on the disk.

Typical uses include:

- Finding deleted or overwritten partitions.
- Rebuilding a Master Boot Record or GUID Partition Table entry.
- Restoring a damaged boot sector using a backup copy.
- Recovering deleted files from FAT, NTFS, and ext file systems.
- Inspecting partition layout before deeper analysis.

### Importance in cybersecurity

TestDisk is useful when an investigator receives damaged media or a misconfigured image. It helps determine whether missing data is due to a partition-table problem or to actual erasure. That distinction affects both recovery strategy and conclusions.

### Supported operating systems

TestDisk runs on Windows, Linux, macOS, and DOS-like environments. CGSecurity provides platform builds, and Linux distributions package it. The text interface works consistently across platforms.

### Supported evidence formats

TestDisk works on raw devices and raw image files. It does not read E01 containers directly. Convert a copy of an E01 image to raw if partition recovery is needed, and document the conversion.

Supported file systems for partition detection and file recovery include FAT, exFAT, NTFS, ext2, ext3, ext4, HFS+, and several others. Exact support is version-specific.

### Current status and licensing

TestDisk is free software distributed under a GNU license. CGSecurity is the authoritative source. The tool remains current.

### Key terminology

- Partition table: a structure that describes how a disk is divided.
- Boot sector: the first sector of a volume that holds file-system parameters.
- Master Boot Record: the legacy partition table format.
- GUID Partition Table: the modern partition table format.
- Quick Search: a fast scan for partition structures.
- Deeper Search: a slower scan that looks for more candidates.
- Geometry: the cylinder, head, and sector values used to interpret a disk.
- Undelete: recovering a file from a surviving directory entry.

---

## 2. Technical internals: architecture and data structures

### Partition detection mechanism

TestDisk searches for boot sectors and file-system signatures at expected and alternative locations. It uses disk geometry and partition-table entries to propose candidates. Each candidate is shown to the user, who decides whether it is valid.

```mermaid
flowchart TD
  A["Raw disk or image"] --> B["Read partition table"]
  B --> C["Quick Search for boot sectors"]
  C --> D{"Candidate found"}
  D -->|No| E["Deeper Search"]
  D -->|Yes| F["List candidate partitions"]
  E --> F
  F --> G["User reviews candidates"]
  G --> H{"Write partition table"}
  H -->|Yes| I["Write to copy only"]
  H -->|No| J["Exit without change"]
```

The diagram shows the decision path. Searches only read data. Writing a partition table is a separate, explicit user action. In forensic work the "write" branch should be applied only to a working copy.

### Quick Search and Deeper Search

Quick Search checks standard locations for boot sectors and partition entries. Deeper Search scans more broadly and can find partitions that have been overwritten or moved. Deeper Search is slower and can produce false candidates.

### Boot sector repair

Many file systems store a backup boot sector. TestDisk can compare the primary and backup copies and restore one from the other. Repair changes the working copy and must be documented.

### File undelete mechanism

For FAT and NTFS, TestDisk can list deleted directory entries and copy their content. Recovery depends on the entry and data area surviving. For ext file systems, recovery support is more limited.

### Data structures

TestDisk reads Master Boot Record and GUID Partition Table structures, volume boot records, file allocation tables, Master File Table records, and ext superblocks. These structures are explained in `04-Disk-Forensics/` and `05-File-System-Analysis/`.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

TestDisk shows partition entries, boot-sector parameters, candidate partitions, and deleted file entries. These are observations about on-disk structures. A candidate partition is a proposal, not proof of a former volume.

### Recovery mechanisms

Recovery occurs through partition reconstruction, boot-sector restoration, and directory-entry undelete. TestDisk is not a general carving tool. Use [[PhotoRec]], [[Foremost]], or [[Scalpel]] for signature-based recovery.

### Supported conclusions

Reasonable conclusions include:

- A partition table entry exists or is missing.
- A boot sector matches a known file-system signature.
- A deleted directory entry exists in a file system.
- A candidate partition has specific start and end sectors.

### Unsupported conclusions

TestDisk output alone does not prove:

- That a candidate partition once held a specific operating system.
- Who deleted a partition or file.
- When a deletion occurred.
- That a restored partition is byte-identical to the original layout.

### Alternative explanations and reliability

A missing partition can result from accidental reformatting, malware, disk failure, or intentional hiding. A candidate partition may be a false match. State alternatives and avoid presenting reconstruction as historical fact.

### Correlation

Compare TestDisk findings with [[The-Sleuth-Kit]] `mmls` output and with [[Autopsy]] views. Correlate partition changes with logs in `08-Log-Analysis/` where available.

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical steps:

1. Download TestDisk from the official CGSecurity page or install it from the package manager.
2. Verify the version on the help screen.
3. Prepare a working copy of the evidence image.
4. Create a destination directory for any recovered files.

On Debian-based systems the package name is commonly `testdisk`. Dependencies are minimal.

### Interface

TestDisk uses a text menu. The typical sequence is:

1. Create or use a log file.
2. Select the disk or image.
3. Select the partition table type.
4. Choose Analyse.
5. Run Quick Search.
6. Optionally run Deeper Search.
7. Review candidate partitions.
8. Write the partition table only on a working copy, or exit without changes.
9. Use the file recovery menu for undelete operations.

### Command-line options

TestDisk is interactive. Commonly documented launcher forms include:

| Form | Purpose |
|---|---|
| `testdisk` | Start interactive mode |
| `testdisk /log` | Start with logging enabled |
| `testdisk /log <device>` | Start with device preselected and logging enabled |
| `testdisk /list <device>` | List partition information in supported versions |
| `testdisk /help` | Show help in supported versions |

Option availability varies by build. Confirm with the installed version. Do not assume that a flag exists on every platform.

### Practical example: searching for a lost partition

Objective: find a missing partition in a working-copy image without modifying the image.

Prerequisites: TestDisk installed, a verified working copy, and a writable log location.

Procedure:

1. Start TestDisk with logging.
2. Select the raw image file.
3. Choose the partition table type, often Intel for MBR or EFI GPT for GUID Partition Table.
4. Select Analyse.
5. Run Quick Search.
6. If no partition is found, run Deeper Search.
7. Mark candidates and confirm with the file list.
8. Exit without writing if the goal is analysis only.

```bash
# Purpose: start TestDisk on a working-copy image with logging.
# Install: apt install testdisk provides TestDisk on Debian-based systems.
# Syntax: testdisk /log /evidence/working_copy.raw
# Privileges: read access to the image and write access to the log.
testdisk /log /evidence/working_copy.raw

# Purpose: hash the image after the session to confirm it was not changed.
sha256sum /evidence/working_copy.raw
```

The first command starts the interactive session. The second verifies that the image hash is unchanged after analysis. This check is important because TestDisk can write.

#### Example input

A working-copy raw image whose second partition is missing from the partition table.

#### Expected output (illustrative, NOT_TESTED)

```text
TestDisk 7.x, Data Recovery Utility
Disk /evidence/working_copy.raw - 20 GB / 18 GiB
Partition table type: Intel

Analyse Disk /evidence/working_copy.raw - CHS 2433 255 63
Current partition structure:
  1 * FAT32  LBA 63    2047
Search for partition...
  2 P NTFS   LBA 2048  41943039
```

The version and values are illustrative. Never report them as captured evidence.

#### Output interpretation

Observation: the search proposed an NTFS partition starting at sector 2048. Interpretation: a partition candidate exists in the image. Unsupported conclusion: the partition once contained a specific operating system or was intentionally deleted.

#### Common errors

- Wrong partition table type: no candidates found. Try the other type on a copy.
- Candidates look wrong: geometry mismatch. Confirm sector size and image size.
- Write fails: the image file is read-only. This is a useful protective control for analysis.
- Recovered files are unreadable: the directory entry survived but data was overwritten.

#### Troubleshooting

Start with Quick Search before Deeper Search. Compare candidate offsets with `mmls` from [[The-Sleuth-Kit]]. Verify the image hash after every session. Record all menu choices in the examination log.

---

## 5. Advanced usage: automation, correlation, and limits

### Working-copy discipline

Because TestDisk can write, labs often keep the analysis image read-only at the file-system level. This prevents accidental writes while allowing the tool to read. If reconstruction is required, create a second working copy specifically for that purpose.

### Cross-source correlation

Partition offsets found by TestDisk can be matched with file-system offsets in [[The-Sleuth-Kit]] and with views in [[Autopsy]]. A partition change near a known event time is a lead, not proof.

### Large disks and slow searches

Deeper Search on a large disk is slow. Limit the search area where possible. Use external snapshots and integrity checks before and after long sessions.

### Encrypted evidence and anti-forensics

TestDisk can detect hidden or overwritten partitions as structural anomalies. It cannot decrypt volumes. An unusual partition layout can result from legitimate configuration or from hiding; report uncertainty.

### Emerging techniques

CGSecurity updates file-system support over time. Validate new versions with synthetic images before casework. Keep recovery sessions reproducible by logging all choices.

---

## Evidence-integrity considerations

- Use verified working copies only, and prefer read-only images for exploration.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Keep original media, image, working copy, reconstructed copy, and recovered files separate.
- Never write a repaired partition table to original evidence.
- Verify the image hash after every TestDisk session.
- A matching hash supports integrity. It does not establish authenticity.
- Separate observation, interpretation, and assumption for every candidate partition.

---

## Limitations

- Interactive workflow limits automation.
- Does not read E01 containers directly.
- Candidate partitions can be false positives.
- Boot-sector repair changes the analyzed copy.
- Undelete support varies by file system.
- Cannot decrypt or interpret encrypted volumes.

---

## Tool selection and comparative context

TestDisk is a partition and boot-sector recovery tool. It is not a general carver and not a full forensic suite. Choosing it correctly avoids damage to evidence.

| Need | Better fit | Reason |
|---|---|---|
| Recover lost partitions on a copy | TestDisk | Searches for partition and boot structures |
| Recover file content by signature | [[PhotoRec]] | Carving without metadata |
| List partitions read-only with a command | [[The-Sleuth-Kit]] | `mmls` is scriptable and non-writing |
| Graphical image analysis | [[Autopsy]] | Case management and ingest modules |
| Commercial validated suite | [[EnCase-Forensic]] | Integrated processing and reporting |

TestDisk is interactive and can write. For evidence work, the safe pattern is to explore a read-only working copy first, then create a second working copy if reconstruction is genuinely required. The original evidence must never be written.

A common mistake is accepting the first candidate partition without checking its content. Deeper Search can propose false candidates. Confirm a candidate by listing files in it or by comparing its start sector with an independent partition listing from [[The-Sleuth-Kit]].

Another mistake is recording the tool's menu choices only in memory. Because the workflow is interactive, reproducibility depends on documentation. Record each menu selection, the partition table type, and whether any write was performed. Take screenshots of candidate lists where practical.

Licensing is not a constraint. TestDisk is free software. The main cost is the learning curve of the text menus and the risk of accidental writes.

---

## Additional worked example: undeleting a file from a working copy

Objective: recover a recently deleted file from a file-system volume on a working-copy image.

Prerequisites: TestDisk installed, a working-copy image, and an output directory outside the evidence store.

Procedure:

1. Hash the working-copy image.
2. Start TestDisk with logging.
3. Select the image and the correct partition table type.
4. Open the advanced file-system menu for the target partition.
5. Choose the undelete option and list deleted entries.
6. Copy selected entries to the output directory.
7. Verify the image hash again to confirm no write occurred.
8. Hash each recovered file.

```bash
# Purpose: start TestDisk with logging on a working copy.
testdisk /log /evidence/working_copy.raw

# Purpose: confirm the image hash after an analysis-only session.
sha256sum /evidence/working_copy.raw

# Purpose: hash recovered output files.
find /cases/case001/testdisk_recovered -type f -exec sha256sum {} \; \
  > /cases/case001/testdisk_hashes.txt
```

The first command starts the interactive session. The second verifies that analysis did not change the image. The third hashes derived output.

#### Example input

A working-copy image with a FAT32 partition containing a deleted text file.

#### Expected output (illustrative, NOT_TESTED)

```text
Deleted file: NOTES.TXT   Size: 2048 bytes
Copy done.
```

This text is illustrative. TestDisk's actual menu messages vary by version.

#### Output interpretation

Observation: a deleted entry was listed and copied. Interpretation: a directory entry survived and content was readable. Unsupported conclusion: the file was deleted by a person at a known time.

#### Error handling

If the undelete list is empty, the entry may have been overwritten. If a copied file is unusable, its data blocks may have been reused. If the image hash changed after the session, stop and investigate immediately.

---

## Reporting and documentation checklist

Record the following for each TestDisk session.

- The image path, size, and hash before and after the session.
- The TestDisk version and platform.
- The selected partition table type.
- Every menu choice made during Analyse and Deeper Search.
- Each candidate partition and whether it was accepted or rejected.
- Whether any write operation was performed and on which copy.
- The names, sizes, and hashes of recovered files.
- The log location and any screenshots of candidate lists.
- Cross-checks with [[The-Sleuth-Kit]] partition listings.
- Alternatives for each reconstruction conclusion.

This checklist controls the main risk of TestDisk: unintentional writes to evidence.

---

## Common workflow sequence

A safe TestDisk session follows a fixed order. The order exists because the tool can write to the media it reads.

1. Define the question, such as whether a partition is missing.
2. Verify the working-copy image hash.
3. Start TestDisk with logging and select the image.
4. Select the partition table type and record the choice.
5. Run Analyse, then Quick Search before Deeper Search.
6. Review candidates and reject those that do not match known structures.
7. Exit without writing unless reconstruction is explicitly required.
8. If reconstruction is required, use a second working copy and document the write.
9. Verify the image hash after the session.
10. Hash any recovered files and record menu choices.

The workflow separates analysis from modification. Analysis-only sessions should leave the image unchanged, and the post-session hash proves that. Reconstruction sessions are a separate activity with a separate copy and a separate record.

A partition candidate is not historical fact. It is a structure that TestDisk proposes based on current bytes. To strengthen the finding, compare it with an independent partition listing and with file-system content. State whether the partition was active, deleted, or reconstructed during analysis.

Boot-sector repair deserves the same caution. Restoring a backup boot sector on a working copy can make a volume readable, but the restored layout is a reconstruction. The report must say that the volume was modified for analysis and must not present the reconstructed state as the original state of the evidence. Preserve both the before and after hashes of the working copy so the change is visible.

---

The final report should describe partition changes in the language of reconstruction. A partition entry recovered by TestDisk is a structure found in current bytes. It is not a record of a historical event. When a volume was made readable by a repair on a working copy, say that explicitly and preserve both versions of the copy.

---

## Related notes

- [[PhotoRec]] — companion carving tool for file content.
- [[The-Sleuth-Kit]] — independent partition listing with `mmls`.
- [[Foremost]] — configuration-driven carver.
- [[Partition-Recovery]] — concepts behind partition reconstruction.
- [[MBR]] and [[GPT]] — partition table formats.
- [[Evidence-Integrity]] — governing principles for working-copy work.

For topics outside this domain, use path text: `04-Disk-Forensics/`, `05-File-System-Analysis/`.

---

## References

- [CGSecurity TestDisk](https://www.cgsecurity.org/wiki/TestDisk) — Christophe Grenier and CGSecurity. Accessed 2026-11-27.
- [CGSecurity downloads](https://www.cgsecurity.org/) — CGSecurity. Accessed 2026-11-27.
- [TestDisk package documentation](https://www.kali.org/tools/testdisk/) — OffSec. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
