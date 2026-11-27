---
title: X-Ways Forensics
aliases:
  - X-Ways
  - WinHex Forensic Edition
tags:
  - digital-forensics
  - forensics-tools
  - disk-forensics
  - commercial-tool
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Disk and File System Tools
difficulty: advanced
---

# X-Ways Forensics

> [!info]+ Key idea
>
> X-Ways Forensics is a commercial Windows forensic suite built on the WinHex engine. It combines disk, partition, file-system, and carving analysis in a fast interface, with a refine-volume-snapshot workflow that prepares metadata for search and reporting.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Outputs shown are illustrative. Code validation is NOT_TESTED because no commands were executed during writing.

> [!warning]+ Commercial licensing
>
> X-Ways Forensics is licensed software that commonly uses a hardware license key. Verify current licensing terms and supported platforms on the vendor site before planning a deployment. Do not assume that a home or evaluation license permits casework.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

X-Ways Forensics is a digital forensics application developed by X-Ways Software Technology AG. It runs on Windows and is built on the WinHex hex editor engine. The tool is known for fast processing, a compact interface, and broad file-system support.

X-Ways is a full examination platform. It opens forensic images, interprets partitions and file systems, refines volume metadata, carves deleted data, searches content, and produces reports. It is a current tool, not a historical one.

### Purpose and why it exists

The tool exists to give examiners a single environment for deep disk analysis without a heavy database layer. Instead of a long ingest phase that writes a large index, X-Ways emphasizes direct access to the image and on-demand metadata refinement. This makes it attractive for triage and for large disks where storage of derived data is a concern.

Typical uses include:

- Opening raw images and E01 images.
- Examining NTFS, FAT, exFAT, ext, HFS, and APFS structures.
- Recovering deleted files and carving unallocated space.
- Building file reports and timelines.
- Searching keywords and regular expressions.
- Comparing files by hash and metadata.

### Importance in cybersecurity

X-Ways is used in professional laboratories and incident response. Its speed and detailed metadata views make it suitable for deep NTFS and ext analysis. Because it is commercial and closed source, results should be cross-checked with open tools such as [[The-Sleuth-Kit]] when findings are contested.

### Supported operating systems

X-Ways Forensics is a Windows application. Current releases target modern 64-bit Windows versions. The vendor site is the authority for exact version support. Linux and macOS file systems can be analyzed as evidence even though the host application runs on Windows.

### Supported evidence formats

| Input | Support | Notes |
|---|---|---|
| Raw image | Yes | Direct byte-for-byte access |
| E01 Expert Witness Format | Yes | Segmented images supported |
| X-Ways evidence files | Yes | Tool-specific container with metadata |
| Live disks | Yes with write protection | Requires blocker or read-only method |
| Logical files | Yes | Added as evidence objects |
| Memory images | Limited | Use [[Volatility-3-Tool]] for memory analysis |

The tool can create its own evidence file containers. These store metadata about the acquisition. Investigators must document which container format was used.

### Current status and licensing

X-Ways Forensics is maintained and released in numbered versions. It is commercial software. Licensing commonly involves a hardware dongle and may have separate terms for professional and non-professional use. The vendor site provides current pricing and version details.

### Key terminology

- Case: a collection of evidence items and analysis results.
- Evidence item: an image, disk, or logical file set added to the case.
- Volume snapshot: a structured view of a file system's metadata.
- Refine volume snapshot: the process of completing metadata such as hashes, timestamps, and deleted-entry status.
- Carving: recovery of files by content signature without file-system metadata.
- Simultaneous search: keyword search across multiple evidence items.
- Directory browser: the primary file-system navigation view.
- Case log: the tool's record of actions and results.

---

## 2. Technical internals: architecture and data structures

### Engine architecture

X-Ways builds on WinHex, a hex editor with low-level disk access. The forensic layer adds case management, volume snapshots, artifact parsing, and reporting.

```mermaid
flowchart TD
  A["Evidence item raw or E01"] --> B["Read-only access layer"]
  B --> C["Partition and file-system parser"]
  C --> D["Directory browser"]
  C --> E["Volume snapshot"]
  E --> F["Refine volume snapshot"]
  F --> G["Hashes and metadata"]
  F --> H["Deleted and carved entries"]
  G --> I["Search and reporting"]
  H --> I
```

The diagram shows that the volume snapshot is a derived structure. Refinement fills in metadata and identifies deleted entries. Search and reporting operate on the refined data. The original evidence remains unchanged throughout.

### Volume snapshot mechanism

A volume snapshot is a compact representation of file-system entries. X-Ways first reads the directory structure quickly, then refines it in a second pass. Refinement can compute hashes, extract metadata, identify deleted files, and mark slack space. This two-stage design keeps initial opening fast.

### Data structures

X-Ways keeps case data in tool-managed files. Investigators should treat these files as derived output. They can be regenerated from the preserved image, but the annotations and case log must be backed up separately.

The tool reads file-system structures directly. For NTFS this includes Master File Table records and attributes. For ext file systems it includes inodes and directory entries. Details are covered in `05-File-System-Analysis/`.

### Search and indexing

X-Ways supports keyword and regular-expression searches. Searches can run across allocated content, unallocated space, and metadata. The exact indexing behavior depends on version and configuration. An examiner should document whether a search was index-based or a linear scan.

### Carving engine

The carving engine scans for file headers and footers. It can use built-in signatures or user-defined definitions. Carving results are usually presented as files with generated names. The examiner must not confuse a carved file with a file recovered from a directory entry.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

X-Ways shows partitions, directories, allocated and deleted entries, metadata fields, file content, slack space, and carved results. It can display hexadecimal views of raw sectors. Each view is an observation produced by a parser.

### Recovery mechanisms

Recovery occurs through three paths:

1. Directory-entry recovery when metadata survives.
2. Carving by signature from unallocated space.
3. Extraction from container formats and archives.

The distinction matters. A recovered directory entry can preserve a filename and timestamps. A carved file usually cannot.

### Supported conclusions

Reasonable conclusions include:

- A file entry with a given name and status exists in a volume snapshot.
- A computed hash matches a reference hash.
- A keyword occurs at a given offset in a file or unallocated area.
- A file system has specific parameters such as sector size and cluster size.

### Unsupported conclusions

X-Ways output alone does not prove:

- Who created, modified, or deleted a file.
- The exact time a person acted.
- That a carved file originated from a particular path.
- That a hash match proves authenticity.

### Alternative explanations and reliability

Deleted entries can result from routine cleanup. Timestamps can be altered or affected by timezone settings and clock drift. Carved data can be fragmented. State these alternatives and separate observation from interpretation.

### Correlation

Compare X-Ways findings with [[The-Sleuth-Kit]] output for independent verification. Correlate file timestamps with logs from `08-Log-Analysis/` and network evidence from `07-Network-Forensics/`.

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical steps:

1. Confirm the host Windows version and licensing requirements on the vendor site.
2. Obtain the installer from the official source.
3. Install with administrative privileges.
4. Attach the license key.
5. Verify the version in the help menu and record it in the case notes.

Dependencies are bundled. The tool does not require a separate Java runtime.

### Interface

The interface has these main areas:

- Case tree: lists evidence items and volumes.
- Directory browser: shows files and folders with metadata columns.
- Viewer pane: shows file content, hex view, or parsed artifacts.
- Search pane: shows keyword and regular-expression results.
- Report pane: shows generated reports and bookmarks.
- Tool menus: provide imaging, refine, carving, and hashing functions.

New users should practice on a small synthetic image before using a large evidence set.

### Command-line options

X-Ways Forensics is primarily graphical. Command-line support is limited and version-dependent. Some related X-Ways utilities have their own command-line interfaces. Do not assume that a flag documented for one release works in another.

For any command-line use, record the exact executable name, version, and full argument string in the examination log. When no stable command-line interface is available, document GUI settings with screenshots or exported configuration.

### Practical example: opening an image and refining a snapshot

Objective: open a verified raw image, refine the volume snapshot, and export a deleted file.

Prerequisites: X-Ways installed and licensed, a verified working-copy image, and a writable export directory.

Procedure:

1. Create a new case and set the case directory on a writable volume.
2. Add the raw image as an evidence item.
3. Verify the image hash against the acquisition record.
4. Open the volume in the directory browser.
5. Run Refine Volume Snapshot and select the needed metadata options.
6. Locate a deleted entry and export it to the export directory.
7. Hash the exported file and record the result.

There is no reliable universal command line for this workflow. The integrity steps can be performed with a scripted hash command outside the tool.

```bash
# Purpose: hash the working copy before opening it in X-Ways.
# Install: sha256sum ships with GNU coreutils.
# Syntax: sha256sum <file>
# Privileges: read access is sufficient.
sha256sum /evidence/working_copy.raw

# Purpose: hash an exported file after analysis.
sha256sum /cases/case001/export/deleted_file.bin
```

The first command records the pre-analysis hash. The second records the hash of derived output. These are different objects and must be labeled differently in the report.

#### Example input

A verified raw image with an NTFS volume containing a deleted text file, and an export directory outside the evidence store.

#### Expected output (illustrative, NOT_TESTED)

```text
9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08  /evidence/working_copy.raw
2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824  /cases/case001/export/deleted_file.bin
```

The values are illustrative hashes and must not be reported as real evidence values.

#### Output interpretation

Observation: two hash values were produced for two distinct files. Interpretation: the exported file has a stable identity for reporting. Unsupported conclusion: the exported file is complete or originally stored at the path shown in X-Ways. Completeness needs independent validation.

#### Common errors

- License key not recognized: reattach the key and confirm the version licensing terms.
- Image opens with no volumes: the wrong volume snapshot options were selected or the image is damaged.
- Refine produces no deleted entries: the option to include deleted entries was not enabled.
- Export fails: the destination directory is read-only or path length limits are exceeded.

#### Troubleshooting

Confirm the image hash first. Re-open the volume snapshot with different options. Use [[The-Sleuth-Kit]] to check whether deleted entries exist in the image. Record each change of settings in the case log.

---

## 5. Advanced usage: automation, correlation, and limits

### Scripting and repeatability

X-Ways casework is largely graphical, so repeatability depends on documentation. Record the version, refine options, search expressions, and carving definitions. Some workflows use external scripts to hash inputs and outputs around the GUI steps.

### Timelines and cross-source correlation

X-Ways supports timeline views and metadata export. Compare file timestamps with event logs in `08-Log-Analysis/` and with network sessions in `07-Network-Forensics/`. Treat timestamp correlation as a lead rather than proof.

### Large-scale processing

For large disks, refine only the metadata needed for the question. Carving unallocated space on a large image can take hours and produce many false positives. Use hash sets to filter known system files where possible.

### Encrypted evidence and anti-forensic indicators

X-Ways can locate encrypted containers but cannot decrypt them without keys. Anti-forensic indicators include wiped metadata, inconsistent timestamps, and unusual file sizes. Report these as observations with explicit uncertainty.

### Emerging techniques

The vendor adds file-system and artifact support over time. Validate new features with a synthetic image before casework. Cross-check important findings with an independent tool family.

---

## Evidence-integrity considerations

- Analyze verified working copies only.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Keep the case file, derived snapshots, and exported files separate from the forensic image.
- Do not write exports into the evidence directory.
- A matching hash supports integrity. It does not establish authenticity.
- Separate observation, interpretation, and assumption in every finding.
- Do not claim that timestamps prove a person's actions without timezone and clock-drift analysis.

---

## Limitations

- Commercial license and hardware key required.
- Windows-only host application.
- Command-line automation is limited and version-dependent.
- Closed-source internals require independent verification for contested findings.
- Carving produces generic names and can miss fragmented files.
- Encrypted content is inaccessible without keys.

---

## Tool selection and comparative context

X-Ways Forensics is a commercial Windows examination platform. It is fast and detailed, but it is not the only choice. The decision usually balances licensing cost, interface preference, and verification needs.

| Need | Better fit | Reason |
|---|---|---|
| Fast commercial Windows suite | X-Ways Forensics | Direct disk access and quick refine workflow |
| Free graphical analysis | [[Autopsy]] | Open source with ingest modules |
| Transparent scriptable structures | [[The-Sleuth-Kit]] | One command per analysis layer |
| Vendor-supported integrated suite | [[EnCase-Forensic]] | Commercial support and EnScript automation |
| Acquisition only | [[FTK-Imager]] | Free imaging with E01 output |

X-Ways is strong when an examiner needs to inspect file-system metadata directly and move quickly between volumes. It is less suitable when a laboratory requires a fully scripted pipeline, because the core workflow is graphical. Closed-source processing also means that an important finding should be cross-checked with an independent tool family.

Licensing is a practical constraint. A hardware key is commonly required, and terms can differ between professional and non-professional use. Verify current terms before casework. Do not assume that an evaluation copy is suitable for evidence analysis.

A common mistake is treating the volume snapshot as the evidence. The snapshot is derived. It can be rebuilt from the preserved image. The case file, bookmarks, and case log are the irreplaceable analytical output and must be backed up.

Another mistake is refining with every option enabled on a large image. This consumes time and creates a large derived data set. Refine only the metadata needed for the investigative question, then record exactly which options were selected.

---

## Additional worked example: documenting a repeatable search

Objective: run a keyword search and preserve enough information to reproduce it.

Prerequisites: a licensed X-Ways installation, a case with a refined volume snapshot, and a writable output directory.

Procedure:

1. Open the case and confirm the image hash in the case properties.
2. Define the search expression and scope in the search dialog.
3. Run the search and record the number of hits.
4. Export the search results to a case directory.
5. Capture a screenshot of the search settings.
6. Bookmark any relevant result with the source offset.

```powershell
# Purpose: list case artifacts and their sizes for the case record.
Get-ChildItem -Path "D:\cases\case001" -Recurse -File |
  Select-Object FullName, Length, LastWriteTime

# Purpose: hash the exported search results as derived evidence.
Get-FileHash -Algorithm SHA256 -Path "D:\cases\case001\search_results.txt"
```

The first command lists the case directory so derived files are visible. The second records a hash of exported search output. These commands document analytical output, not the forensic image.

#### Example input

A case with a refined NTFS volume and a search expression limited to text files in a specific folder.

#### Expected output (illustrative, NOT_TESTED)

```text
FullName                                   Length
D:\cases\case001\search_results.txt          20480
D:\cases\case001\search_settings.png        184320
```

The paths and sizes are illustrative. Never report them as captured evidence.

#### Output interpretation

Observation: search output and a settings screenshot were preserved. Interpretation: the search is reproducible from the documented settings. Unsupported conclusion: the presence of a keyword proves a person read or wrote the file.

#### Error handling

If the search returns no hits, confirm the scope and whether deleted entries were included. If results are numerous, narrow the condition rather than discarding the run. Keep both the broad and narrow result sets as derived evidence.

---

## Reporting and documentation checklist

Record the following for each X-Ways examination.

- The tool version and license identifier recorded without exposing secrets.
- The image path, size, and hash algorithm and value.
- The case directory location and backup location.
- The refine volume snapshot options selected.
- The search expressions, conditions, and scopes used.
- The carving definitions and maximum sizes where carving was performed.
- The names and hashes of all exported files.
- Findings marked as derived from directory entries or from carving.
- Cross-checks performed with [[The-Sleuth-Kit]] or another tool family.
- Separation of observations, interpretations, and assumptions in the report.

This checklist supports reproducibility and makes clear which findings came from metadata and which came from content patterns.

---

## Related notes

- [[The-Sleuth-Kit]] — independent verification of file-system findings.
- [[Autopsy]] — open-source analysis platform for comparison.
- [[FTK-Imager]] — imaging tool used before X-Ways analysis.
- [[File-Carving]] — concepts behind signature-based recovery.
- [[NTFS-Timestamps]] — semantics of NTFS time fields.
- [[Evidence-Integrity]] — governing rules for working-copy analysis.

For topics outside this domain, use path text: `04-Disk-Forensics/`, `05-File-System-Analysis/`, `08-Log-Analysis/`.

---

## References

- [X-Ways Forensics](https://www.x-ways.net/forensics/) — X-Ways Software Technology AG. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [The Sleuth Kit](https://www.sleuthkit.org/) — Brian Carrier and Contributors. Accessed 2026-11-27.
