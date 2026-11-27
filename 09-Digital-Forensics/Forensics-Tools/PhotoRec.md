---
title: PhotoRec
aliases:
  - Photo Recovery
  - CGSecurity PhotoRec
tags:
  - digital-forensics
  - forensics-tools
  - disk-forensics
  - file-carving
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Disk and File System Tools
difficulty: beginner
---

# PhotoRec

> [!info]+ Key idea
>
> PhotoRec is a free, file-system-independent carving tool that recovers files by scanning for content signatures. It ignores directory entries and metadata, so it can recover data when the file system is damaged, but it usually cannot restore original filenames or timestamps.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Outputs shown are illustrative. Code validation is NOT_TESTED because no commands were executed during writing.

> [!warning]+ Recover to a different device
>
> Always write recovered files to a storage device different from the source. PhotoRec is interactive and will ask for a destination. Choosing the source device can destroy the very data you are trying to recover.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

PhotoRec is a free data-recovery program developed by Christophe Grenier and distributed by CGSecurity. It is bundled with [[TestDisk]] but is a separate program with a separate purpose. TestDisk repairs partitions and file systems. PhotoRec recovers file content by signature.

PhotoRec is current and actively distributed. It is not a historical tool. Despite the name, it recovers many file types, not only photographs.

### Purpose and why it exists

File systems track files through metadata. When metadata is damaged or erased, normal file access fails. PhotoRec exists for that situation. It reads raw bytes and looks for known file headers and footers. If it finds a match, it extracts the byte range as a recovered file.

Typical uses include:

- Recovering files from a corrupted or reformatted volume.
- Recovering files when directory entries are gone.
- Carving unallocated space from a forensic image.
- Recovering media from memory cards and removable drives.
- Extracting embedded files from raw byte streams.

### Importance in cybersecurity

PhotoRec is a standard carving tool in forensic labs. It is fast, free, and supports hundreds of file signatures. Its limitations are equally important: recovered names are generated, fragmentation breaks recovery, and timestamps are not preserved. An investigator who understands these limits avoids overclaiming.

### Supported operating systems

PhotoRec runs on Windows, Linux, macOS, and DOS-like environments. The CGSecurity downloads page provides builds for each platform. On Linux it is available through most distribution package managers.

### Supported evidence formats

PhotoRec works on raw byte streams rather than forensic containers. It accepts:

- Raw disk devices.
- Raw image files created by DD or similar tools.
- Partitions and unallocated spaces selected through its interface.
- Files and memory cards presented as block devices.

It does not natively read E01 images. Convert a copy of an E01 image to raw format before carving, and document the conversion. Never convert the original evidence.

### Current status and licensing

PhotoRec is distributed as free software under a GNU license. CGSecurity is the authoritative source. The tool remains in active use and distribution.

### Key terminology

- Carving: extracting files by matching content patterns, without file-system metadata.
- Header: the first bytes of a file that identify its type.
- Footer: a byte pattern that marks the end of some file types.
- Signature: a known header or footer pattern for a file type.
- Unallocated space: disk area not assigned to a file.
- Fragmentation: a file stored in non-contiguous pieces.
- recup_dir: the default name pattern for directories of recovered files.

---

## 2. Technical internals: architecture and data structures

### Carving mechanism

PhotoRec scans the input in blocks. For each block it compares bytes against a database of file signatures. When a header matches, it begins writing bytes to a recovery file. For file types with a footer, it stops at the footer. For types without a footer, it uses a maximum size and validation rules.

```mermaid
flowchart TD
  A["Raw device or image"] --> B["Read blocks sequentially"]
  B --> C{"Header matches signature"}
  C -->|No| B
  C -->|Yes| D["Start recovery file"]
  D --> E{"Footer found or size limit"}
  E -->|No| D
  E -->|Yes| F["Validate recovered content"]
  F --> G["Write to recup directory"]
  G --> B
```

The diagram shows the scan loop. A header starts a candidate file. A footer or size limit ends it. Validation reduces false positives. The recovered file is written to a directory chosen by the examiner.

### Signature database

PhotoRec supports many formats, including JPEG, PNG, GIF, TIFF, PDF, DOCX, ZIP, MP3, MP4, and many raw camera formats. The exact list is version-specific. PhD (parameter, header, footer, data) definitions describe how each format is recognized.

### Name generation

Recovered files receive generated names such as `f1234567.jpg`. The number often relates to the offset where the header was found. There is no original directory path. This is the central forensic limitation of carving.

### Validation and false positives

PhotoRec applies format-specific checks to reduce false positives. For example, it may verify internal structure before accepting a JPEG. False positives still occur, especially in compressed or encrypted data that randomly matches a signature.

### Fragmentation behavior

PhotoRec recovers contiguous data well. Fragmented files are often truncated or split. Solid-state drives with TRIM may leave little recoverable data. These limits are covered in `04-Disk-Forensics/`.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

The observable output is a set of recovered files with generated names, file types, sizes, and offsets. The tool may also create a log that records actions and settings. There is no original metadata in the recovered files beyond what the file format itself contains.

### Recovery mechanisms

Recovery is purely signature-based. PhotoRec does not consult file-system metadata. This is an advantage when metadata is gone and a disadvantage when metadata could have preserved names and times.

### Supported conclusions

Reasonable conclusions include:

- A byte sequence matching a file signature was found at a given offset.
- A recovered file has a specific hash and size.
- The recovered content has a specific format and internal structure.

### Unsupported conclusions

PhotoRec output alone does not prove:

- The original filename or path.
- When the file was created or modified.
- Who created the file.
- That the recovered file is complete and unaltered.

### Alternative explanations and reliability

A recovered JPEG may be a deleted photo, a cached thumbnail, an embedded image inside another file, or random data that matched the signature. Report alternatives explicitly. Reliability falls with fragmentation and heavy overwrite.

### Correlation

A carved file hash can be compared with hash sets in [[bulk_extractor]] or [[Autopsy]]. A recovered offset can be compared with file-system structures in [[The-Sleuth-Kit]]. Correlate recovered content with logs in `08-Log-Analysis/` where appropriate.

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical steps:

1. Download PhotoRec from the official CGSecurity page or install it from the distribution package manager.
2. Verify the download if a checksum is published.
3. Confirm the version in the help screen.
4. Prepare a destination directory on a separate storage device.

Dependencies are minimal on Linux. Windows builds are self-contained.

### Interface

PhotoRec uses a text-based interactive menu. The user selects a disk or image, a partition or file-system type, the file types to recover, and a destination directory. The program then scans and reports progress. A log file can be created with the `/log` option.

The interface is intentionally simple. Each screen asks one question. New users should practice on a synthetic image before working on evidence.

### Command-line options

PhotoRec is mostly interactive. Commonly documented launcher forms include:

| Form | Purpose |
|---|---|
| `photorec` | Start interactive mode |
| `photorec /log` | Start interactive mode and write a log file |
| `photorec /log <device>` | Start with a device preselected and logging enabled |
| `photorec <image>` | Start with an image file preselected |
| `photorec -h` | Show help in supported versions |

Option names vary across builds. Confirm with the installed version. Do not assume that an option from one platform exists on another.

### Practical example: carving a raw image

Objective: recover files from a verified raw image into a separate output directory.

Prerequisites: PhotoRec installed, a verified working-copy image, and a destination directory on a different device.

Procedure:

1. Start PhotoRec with logging enabled.
2. Select the raw image file as the source.
3. Choose the partition or whole-image scan.
4. Select file types to recover.
5. Choose the destination directory on a separate device.
6. Start the scan and wait for completion.
7. Stop the scan when the recovered set is sufficient.
8. Hash the output directory contents and record the log.

```bash
# Purpose: start PhotoRec on a raw image with logging.
# Install: apt install testdisk provides PhotoRec on Debian-based systems.
# Syntax: photorec /log /evidence/working_copy.raw
# Privileges: read access to the image and write access to the output.
photorec /log /evidence/working_copy.raw

# Purpose: hash the recovered output after the scan.
# Syntax: find <dir> -type f -exec sha256sum {} \;
find /cases/case001/recovered -type f -exec sha256sum {} \; > /cases/case001/recovered_hashes.txt
```

The first command starts the interactive recovery session. The second creates a hash manifest of all recovered files. The second command reads derived output only.

#### Example input

A verified raw image containing a deleted JPEG file, and a recovery directory at `/cases/case001/recovered` on a separate volume.

#### Expected output (illustrative, NOT_TESTED)

```text
recup_dir.1/f0000128.jpg
recup_dir.1/f0000512.pdf
Photorec log written: photorec.log
```

The names and paths are illustrative. PhotoRec generates names at scan time. Do not report illustrative names as real recovered files.

#### Output interpretation

Observation: two files were recovered with generated names. Interpretation: signature matches were found and content was extracted. Unsupported conclusion: the files were originally named as shown or were created at a known time.

#### Common errors

- Destination on the source device: severe risk of overwriting recoverable data. Stop immediately.
- No files recovered: the file types were excluded or the area has been overwritten.
- Permission denied: the process cannot write to the destination.
- Scan never ends: large images with broad file-type selection take time; stop when sufficient.

#### Troubleshooting

Confirm the destination is on a separate device. Narrow the file types to reduce time. Use [[TestDisk]] to check partition structure if the image appears empty. Record the PhotoRec log with the case.

---

## 5. Advanced usage: automation, correlation, and limits

### Targeted carving

Carve a specific area by selecting a partition or unallocated space in the interface. Targeted carving reduces false positives and processing time. Combine with [[The-Sleuth-Kit]] block extraction to isolate a region.

### Batch workflows

PhotoRec is interactive, so automation is limited. Scripts can hash inputs and outputs around the tool. Run separate sessions for separate images and store results in separate directories.

### Cross-source correlation

Compare recovered file hashes with [[bulk_extractor]] features and known-file hash sets. A recovered file that matches an e-mail attachment hash is a stronger lead than a file with no context.

### Encrypted evidence and anti-forensics

Encrypted files rarely match signatures. PhotoRec cannot decrypt content. Anti-forensic wiping can make recovery impossible. Report a negative result as "no matching signatures found," not "no files existed."

### Emerging techniques

Signature databases expand over time. Re-carve an image with a newer version only if the version is documented. Keep the original image unchanged.

---

## Evidence-integrity considerations

- Analyze verified working copies only.
- Write recovered files to a separate device and directory.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Keep the image, working copy, recovered files, and logs separate.
- A matching hash supports integrity. It does not establish authenticity.
- Label recovered files as carved output. Do not present generated names as original filenames.
- State alternatives and uncertainty for every carved artifact.

---

## Limitations

- Original filenames and timestamps are not recovered.
- Fragmented files are poorly recovered.
- TRIM and heavy overwrite can eliminate recoverable data.
- No native support for E01 containers.
- Interactive workflow limits automation.
- False positives occur when random data matches a signature.

---

## Tool selection and comparative context

PhotoRec is one of several carving tools. It is not always the best one. Selection depends on whether metadata survives, how fragmented the data is, and whether the workflow needs configuration control.

| Need | Better fit | Reason |
|---|---|---|
| Interactive carver with many built-in signatures | PhotoRec | Large signature database and simple menus |
| Fast configuration-driven carver | [[Scalpel]] | Header and footer database with tuning options |
| Configuration-driven carver with audit log | [[Foremost]] | Simple, transparent configuration |
| Feature extraction rather than file recovery | [[bulk_extractor]] | Finds strings and offsets instead of files |
| Recovery from surviving directory entries | [[TestDisk]] | Uses file-system metadata |

PhotoRec works best when file content is contiguous. Recovering a fragmented video file is unlikely to produce a usable result. Solid-state media with TRIM often has little left to recover. These are media limits, not tool defects.

A common mistake is assuming that a recovered file is the original file. The name, path, and timestamps are generated. The content may be a thumbnail, an embedded object, or a partial fragment. Report a carved file as a content match with an offset, not as a documented original document.

Another mistake is choosing the source device as the destination. PhotoRec asks for a destination directory during the interactive session. If the destination is on the same device, new writes can destroy unrecovered data. Always attach a separate storage device before starting.

Licensing is not a constraint. PhotoRec is free software. The cost is the interactive workflow, which is harder to automate than the command-line carvers. Scripts can hash inputs and outputs around the tool, but the scan settings are selected manually.

---

## Additional worked example: carving selected types from a memory card

Objective: recover only JPEG and PDF files from a working-copy image of a memory card.

Prerequisites: PhotoRec installed, a verified working-copy image, and an output directory on a separate device.

Procedure:

1. Hash the working-copy image.
2. Start PhotoRec with logging enabled.
3. Select the image file as the source.
4. Choose the whole-image scan.
5. In the file-type selection screen, deselect all types except JPEG and PDF.
6. Select the output directory on the separate device.
7. Start the scan and stop it when the recovered set is stable.
8. Hash every recovered file and preserve the log.

```bash
# Purpose: start PhotoRec on a working-copy image with logging.
photorec /log /evidence/card_work.raw

# Purpose: count recovered files by type after the scan.
find /cases/case001/photorec -type f | sed 's/.*\.//' | sort | uniq -c
```

The first command starts the interactive session. The second summarizes recovered files by extension. The second command reads derived output only.

#### Example input

A working-copy raw image of a memory card containing deleted JPEG photographs and one PDF document.

#### Expected output (illustrative, NOT_TESTED)

```text
      7 jpg
      1 pdf
```

These counts are illustrative. Never report them as real recovery results.

#### Output interpretation

Observation: eight files were recovered, mostly JPEG. Interpretation: eight signature matches were found for the enabled types. Unsupported conclusion: eight original files existed or were deleted by a person.

#### Error handling

If no files are recovered, confirm that the correct types were enabled and that the destination is separate. If recovered files are truncated, fragmentation or overwrite is likely. If the log is missing, rerun the scan on the working copy and save the log before reporting results.

---

## Reporting and documentation checklist

Record the following for each PhotoRec recovery.

- The image path, size, and hash algorithm and value.
- The PhotoRec version and platform.
- The source selection and scan area chosen in the menus.
- The file types enabled during the scan.
- The destination device and directory.
- The PhotoRec log location and hash.
- The generated names and offsets of recovered files.
- The hash of each recovered file.
- A clear label that names are generated by the tool.
- Alternatives for each artifact, including embedded objects and false positives.

This checklist prevents carved output from being presented as metadata-rich evidence.

---

## Common workflow sequence

A PhotoRec recovery follows a predictable sequence. Following the same sequence every time reduces mistakes and makes the work reviewable.

1. Define the investigative question. State which file types are relevant and why.
2. Identify the source image and verify its hash against the acquisition record.
3. Attach a separate destination device with enough free space.
4. Start PhotoRec with logging and select the working-copy image.
5. Choose the scan area and enable only the relevant file types.
6. Run the scan and stop it when the recovered set is stable.
7. Hash the recovered files and preserve the log.
8. Review the files and map interesting results back to offsets.
9. Correlate carved content with other evidence.
10. Report each artifact with an explicit limitation statement.

Each step has a documentation output. The question and scope go into the examination plan. The hash goes into the integrity record. The log and hash manifest go into the derived-evidence store. The final report states which files were carved and which conclusions are not supported.

Skipping steps is the usual cause of weak results. A scan without a documented type selection cannot be reproduced. A recovery without a log cannot be defended. A carved file without a hash cannot be compared with other evidence later.

---

## Related notes

- [[TestDisk]] — companion tool for partition and file-system repair.
- [[Foremost]] — alternative carving tool with configuration files.
- [[Scalpel]] — faster carver with header and footer definitions.
- [[File-Carving]] — concepts behind signature-based recovery.
- [[Deleted-Data-Recovery]] — recovery mechanisms and limits.
- [[SSD-TRIM]] — why solid-state recovery often fails.
- [[Evidence-Integrity]] — governing principles for derived output.

For topics outside this domain, use path text: `04-Disk-Forensics/`, `05-File-System-Analysis/`.

---

## References

- [CGSecurity PhotoRec](https://www.cgsecurity.org/wiki/PhotoRec) — Christophe Grenier and CGSecurity. Accessed 2026-11-27.
- [CGSecurity downloads](https://www.cgsecurity.org/) — CGSecurity. Accessed 2026-11-27.
- [PhotoRec package documentation](https://www.kali.org/tools/testdisk/) — OffSec. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
