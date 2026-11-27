---
title: FTK Imager
aliases:
  - AccessData FTK Imager
  - Exterro FTK Imager
tags:
  - digital-forensics
  - forensics-tools
  - disk-forensics
  - imaging
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Disk and File System Tools
difficulty: beginner
---

# FTK Imager

> [!info]+ Key idea
>
> FTK Imager is a free forensic imaging and viewing tool used to create verified bitstream images and to browse evidence without altering it. It is commonly the first tool in a Windows-based examination workflow, before analysis in [[Autopsy]] or another suite.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. All example outputs are labeled illustrative. Code validation is NOT_TESTED because commands were not executed during writing.

> [!warning]+ Write protection matters
>
> Use a hardware or software write blocker when imaging original media. FTK Imager can open live devices, but the examiner is responsible for preventing writes. Never image original evidence onto the same physical disk.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

FTK Imager is a forensic imaging program originally developed by AccessData and now maintained by Exterro. The tool is free. It provides two related capabilities: acquiring forensic images and viewing evidence items. The graphical interface is the most common way to use it. A command-line executable supports scripting on Windows.

FTK Imager is an acquisition and preview tool, not a full analysis suite. It can show files and folders inside an image, export files, and compute hashes. It does not provide the deep artifact analysis and ingest modules of [[Autopsy]] or a commercial suite.

### Purpose and why it exists

Before analysis, an investigator needs a reliable copy of the evidence. FTK Imager exists to create that copy in standard formats and to verify it. It also lets an examiner preview an image quickly before committing to a full examination.

Common uses include:

- Imaging a disk, partition, or logical drive set.
- Creating an Expert Witness Format image with metadata and compression.
- Verifying an existing image.
- Previewing files and folders inside an image.
- Exporting selected files for further analysis.
- Capturing live system memory on Windows.

### Importance in cybersecurity

FTK Imager is widespread in incident response and law enforcement because it is free and produces widely accepted image formats. E01 images created by FTK Imager are readable by many other tools. This makes it a practical interchange point between tool ecosystems.

### Supported operating systems

Windows is the primary platform, and the graphical and command-line tools are most complete there. Historical builds for Linux and macOS have existed, but availability and features vary. An examiner should confirm the current supported platforms on the vendor page before planning a workflow on non-Windows systems.

### Supported evidence formats

| Operation | Formats |
|---|---|
| Create image | Raw (DD), E01, AD1 logical evidence file |
| Read image | Raw, E01, AD1, and other formats depending on version |
| Memory capture | Raw memory dump on Windows |
| Export | Files and folders to a chosen directory |

E01 stores the image in segments and includes metadata fields such as case number, examiner name, and hash values. AD1 is a logical evidence format used for selected files and folders.

### Current status and licensing

FTK Imager is maintained and is not a historical tool. It is distributed free of charge by Exterro. The vendor site is the authoritative source for current versions and downloads. The corporate ownership changed when Exterro acquired AccessData, so older documents may use the AccessData name.

### Key terminology

- Evidence item: a source added to the FTK Imager view, such as a disk or image.
- Image: a forensic copy of an evidence item.
- Raw image: a byte-for-byte copy with no metadata container.
- E01: Expert Witness Format image with metadata and optional compression.
- AD1: logical evidence file that holds selected files and folders.
- Verify: recompute a hash of an image and compare it with a stored value.
- Write blocker: hardware or software that prevents write commands reaching evidence.

---

## 2. Technical internals: architecture and data structures

### Acquisition architecture

FTK Imager reads a source through an operating-system interface or a write-blocked path. It streams bytes into an output file. For a raw image it writes bytes directly. For E01 it wraps sectors in a container that includes a header, compressed or uncompressed data blocks, and checksum values.

```mermaid
flowchart TD
  A["Original evidence disk"] --> B["Write blocker"]
  B --> C["FTK Imager read path"]
  C --> D["Raw image writer"]
  C --> E["E01 container writer"]
  D --> F["Hash calculation"]
  E --> F
  F --> G["Verification against stored hash"]
  G --> H["Working copy for analysis"]
```

The diagram shows that the write blocker sits between evidence and the tool. Both writers produce an image, and hash calculation covers the output. Verification compares a recomputed hash with the stored value. Only after verification should the image become a working copy for analysis.

### Raw image structure

A raw image contains sectors in order. It has no header that describes the source. The examiner must record geometry, sector size, and hash separately. This simplicity makes raw images easy for other tools to read.

### E01 structure

E01 divides the image into segments. Each segment holds blocks with checksums. The container stores metadata such as case number, evidence number, examiner, description, and acquisition hash. Compression reduces size but increases CPU time. Segment size can be limited to support storage media with size limits.

### Hash calculation

FTK Imager computes hash values during acquisition and during verification. Common algorithms include MD5 and SHA-1 in older workflows, with SHA-256 supported in newer contexts. A hash computed at acquisition and a hash recomputed later can be compared. A match supports integrity. It does not establish authenticity.

### Preview architecture

When viewing an image, FTK Imager interprets partition tables and file systems in a read-only manner. It presents a tree of drives, folders, and files. Export writes only to a directory chosen by the examiner. The image itself is never modified during normal preview.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

FTK Imager exposes partitions, directories, files, and metadata fields in a preview. It can show deleted files in some file systems. It displays file hashes when configured. Memory capture produces a raw dump that must be analyzed elsewhere with [[Volatility-3-Tool]].

### Recovery mechanisms

The main recovery mechanism in FTK Imager is file export from the image. Deleted-file visibility depends on file-system support and surviving metadata. FTK Imager is not a dedicated carving tool. For signature-based recovery use [[PhotoRec]], [[Foremost]], or [[Scalpel]] on a working copy.

### Supported conclusions

Reasonable conclusions include:

- An image was created from a source on a given date with a given tool version.
- The stored and recomputed hashes match.
- A named file exists in a partition of the image.
- A file has a computed hash value.

### Unsupported conclusions

FTK Imager output alone does not prove:

- That the source media was authentic or unmodified before acquisition.
- That a deleted file was deleted by a specific person.
- That file timestamps reflect human action times.
- That an exported file is complete if carving or partial recovery was involved.

### Alternative explanations and reliability

A hash match can result from a correctly copied image or from comparing the wrong files. Image metadata fields are entered by a person and can be wrong. Deleted-file visibility depends on file-system state. State these alternatives when reporting.

### Correlation

Use the image hash to link FTK Imager records to chain-of-custody documents. Compare exported file hashes with results from [[bulk_extractor]] or [[Autopsy]]. Correlate acquisition times with system logs from `08-Log-Analysis/`.

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical installation steps:

1. Download the installer from the official vendor page.
2. Verify the download using any published checksum.
3. Run the installer with administrative privileges.
4. Attach a write-protected source disk or prepare an image file.
5. Launch FTK Imager and confirm the version in the help menu.

Dependencies are bundled in the Windows installer. For graphical acquisition, no separate Java runtime is needed.

### Interface

The graphical interface has these areas:

- Evidence tree: lists added evidence items and their partitions.
- File list: shows files in the selected folder.
- Preview pane: shows file content in text or hex form.
- Properties pane: shows metadata and hash values.
- Menus: provide image creation, verification, export, and memory capture functions.

The "Create Disk Image" wizard guides the examiner through source selection, image type, destination, metadata fields, and hashing. The "Verify Disk Image" function reads an image and compares hashes.

### Command-line options

The command-line executable is commonly named `ftkimager`. The exact options depend on the installed version, so run the help command first.

| Option | Purpose |
|---|---|
| `--help` | Show command help |
| `--list-drives` | List available physical drives |
| `--e01` | Create an E01 image |
| `--e01-max-file-size <MB>` | Limit segment size |
| `--compression <level>` | Set compression level where supported |
| `--verify` | Verify the resulting image |
| `--hash` | Compute hash values during acquisition |

Treat this table as a starting point. Confirm every option with `ftkimager --help` on the target version. Do not assume that an option exists in a different release.

### Practical example: imaging a disk to E01

Objective: create an E01 image of a write-protected disk and verify it.

Prerequisites: FTK Imager installed, a hardware write blocker, and sufficient destination space.

Procedure in the graphical interface:

1. Select File, then Create Disk Image.
2. Select the physical drive as source.
3. Add an image destination and choose E01.
4. Enter case metadata.
5. Enable hashing and verification.
6. Start acquisition and save the acquisition log.
7. Run Verify Disk Image on the result.

Command-line equivalent, with version-dependent options:

```bash
# Purpose: list available physical drives before imaging.
# Syntax: ftkimager --list-drives
# Privileges: run from an elevated command prompt on Windows.
ftkimager --list-drives

# Purpose: create an E01 image and verify it.
# Syntax: ftkimager <source> <destination> --e01 --verify --hash
# The source identifier must match an entry from the drive list.
ftkimager "\\\\.\\PhysicalDrive1" "C:\\cases\\case001\\disk01" --e01 --verify --hash
```

The first command lists sources. The second images a physical drive to an E01 destination and requests verification and hashing. The double backslashes are an illustrative Windows path representation. Confirm the exact syntax on the installed version.

#### Example input

A write-blocked physical drive presented as `PhysicalDrive1`, a destination path on a separate evidence-grade storage volume, and a case number recorded in the image metadata.

#### Expected output (illustrative, NOT_TESTED)

```text
Image created successfully.
MD5:    d41d8cd98f00b204e9800998ecf8427e...
SHA-1:  da39a3ee5e6b4b0d3255bfef95601890afd80709...
Verification: PASSED
```

These values are placeholders. Never copy them into a report as real results.

#### Output interpretation

Observation: the tool reports successful creation and a passed verification. Interpretation: the image copy matches the hash computed at acquisition. Unsupported conclusion: the image is authentic. Authenticity requires independent documentation and chain of custody.

#### Common errors

- "Access denied": the process lacks administrative privileges or the drive is not writable-blocked as expected.
- "Insufficient space": destination volume too small; use a larger volume or segment the image.
- "Source in use": the source is mounted with active writes; detach or write-block it.
- Hash mismatch during verification: the image changed or the wrong file was verified. Stop and investigate.

#### Troubleshooting

Re-run the drive list to confirm identifiers. Confirm hash values before and after acquisition. Check free space on the destination. Record all error messages in the acquisition log.

---

## 5. Advanced usage: automation, correlation, and limits

### Scripted acquisition

On Windows, the command-line executable can be called from a script for repeated acquisitions. A script should accept the output path as an argument, record the tool version, compute an independent hash, and write a log. Auto-run scripts must include a verification step. Do not rely on the tool's success message alone.

### Memory capture

FTK Imager can capture physical memory on Windows. The result is a raw dump that must be analyzed with a memory platform such as [[Volatility-3-Tool]] or [[MemProcFS]]. Acquisition changes system state, so record the time and method. Memory capture is covered in `06-Memory-Forensics/`.

### Logical acquisition and targeted export

AD1 logical images are useful when only selected files are in scope. They reduce storage and processing time. The examiner must document selection criteria because a logical image is not a complete copy of the media.

### Large disks and segmentation

E01 segmentation supports storage media with file-size limits. Choose a segment size that fits the destination and record it. Verification must cover all segments. Missing segments make the image unreadable.

### Encrypted evidence and anti-forensics

FTK Imager copies encrypted data as opaque bytes. It cannot decrypt volumes. Anti-forensic techniques may hide partitions or alter metadata. Compare partition listings with other tools when inconsistency is suspected.

---

## Evidence-integrity considerations

- Preserve original evidence and use write blockers during acquisition.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Keep original media, forensic image, working copy, exported files, and logs separate.
- Save the acquisition and verification logs with the case record.
- A matching hash supports integrity. It does not establish authenticity or correct collection.
- Do not claim that file timestamps prove when a person acted.

---

## Limitations

- FTK Imager is not a full analysis suite.
- Graphical imaging requires careful manual configuration.
- Command-line options vary by version.
- Carving is not its strength; use dedicated carving tools.
- Memory capture is Windows-focused.
- Encrypted content cannot be interpreted without keys.

---

## Tool selection and comparative context

FTK Imager is an acquisition and preview tool. It is not a full examination suite. Choosing it correctly means understanding what it does and what it leaves to other tools.

| Need | Better fit | Reason |
|---|---|---|
| Free, standard forensic imaging | FTK Imager | Creates verified raw and E01 images |
| Deep artifact analysis | [[Autopsy]] or [[X-Ways-Forensics]] | FTK Imager has limited analysis features |
| Commercial validated suite | [[EnCase-Forensic]] | Integrated processing and reporting |
| Pure command-line imaging in scripts | `dd` with careful controls | FTK Imager command line is Windows-focused |
| Signature-based file recovery | [[PhotoRec]] | FTK Imager is not a dedicated carver |

FTK Imager is free, which makes it attractive for teaching and small labs. Its E01 output is widely compatible, so images can move between tool ecosystems. The main risk is assuming that preview equals analysis. A file listed in the evidence tree has been parsed, but no artifact interpretation has been performed.

A common mistake is imaging a live disk without a write blocker. FTK Imager will open a live device, but the tool does not guarantee that writes are blocked. Hardware write blockers are preferred. Software write blockers have limits and must be validated before use.

Another common mistake is confusing the acquisition hash with the verification hash. Both are recorded, but they answer different questions. The acquisition hash describes the bytes written at acquisition time. The verification hash recomputed later supports integrity over time. A mismatch means the image changed and the case must be paused.

Licensing is simple because the tool is free. The examiner still needs a separate analysis platform for most cases. Many workflows use FTK Imager to acquire, [[Autopsy]] to analyze, and [[The-Sleuth-Kit]] to verify specific structures.

---

## Additional worked example: verifying an existing image

Objective: verify an E01 image that was acquired earlier and confirm that all segments are present.

Prerequisites: FTK Imager installed, the complete set of E01 segments, and the original acquisition record with stored hash values.

Procedure:

1. Confirm the segment count from the acquisition record.
2. List the segment files in the evidence directory.
3. Open the Verify Disk Image function in the graphical interface.
4. Select the first segment and run verification.
5. Compare the displayed hash with the acquisition record.
6. Save the verification log to the case directory.

```bash
# Purpose: list all E01 segments before verification.
Get-ChildItem -Path "C:\evidence\case001" -Filter "disk01.E0*" | Select-Object Name, Length

# Purpose: compute an independent hash of the first segment.
Get-FileHash -Algorithm SHA256 -Path "C:\evidence\case001\disk01.E01"
```

The first command lists segments and sizes so missing files are visible. The second computes a hash for an independent record. PowerShell is used because the workflow is Windows-based.

#### Example input

Three segments named `disk01.E01`, `disk01.E02`, and `disk01.E03`, with an acquisition record containing SHA-256 values for each.

#### Expected output (illustrative, NOT_TESTED)

```text
disk01.E01   2147483648
disk01.E02   2147483648
disk01.E03     641728512
```

These sizes are illustrative placeholders. Never report them as real evidence values.

#### Output interpretation

Observation: three segments were listed and a hash was computed. Interpretation: the evidence set appears complete and has a stable value. Unsupported conclusion: the image is authentic. Authenticity requires chain of custody.

#### Error handling

If a segment is missing, do not attempt a partial verification as a substitute for the full image. If the hash differs from the acquisition record, stop work and investigate before any further analysis. Record the exact time of the discrepancy.

---

## Reporting and documentation checklist

Record the following for each FTK Imager acquisition.

- The evidence identifier and a description of the source media.
- The collector name, date, time, and timezone.
- The write-blocker make, model, and verification status.
- The tool name, version, and exact image type and options.
- The acquisition hash algorithm and value.
- The verification result and the time it was performed.
- The destination path and storage location of every segment.
- The transfer history from acquisition to storage.
- Any error messages and how they were resolved.
- The name of the analyst who received the verified image.

This record links the image to the chain-of-custody documentation and makes the acquisition reproducible in principle.

---

## Related notes

- [[Autopsy]] — analysis platform used after imaging.
- [[The-Sleuth-Kit]] — command-line verification of image contents.
- [[PhotoRec]] — carving tool for deleted files.
- [[Volatility-3-Tool]] — analysis of memory dumps captured by FTK Imager.
- [[Write-Blockers]] — required controls for original media.
- [[Bitstream-Acquisition]] — concepts behind forensic imaging.
- [[Disk-Image-Verification]] — verification workflow.

For topics outside this domain, use path text: `03-Network-Security/`, `04-Disk-Forensics/`, `06-Operating-System-Security/`.

---

## References

- [Exterro](https://www.exterro.com/) — Exterro, Inc. Accessed 2026-11-27.
- [FTK Imager product information](https://www.exterro.com/) — Exterro, Inc. Product page URL could not be verified during writing; use the vendor site navigation. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
