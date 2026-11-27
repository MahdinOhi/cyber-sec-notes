---
title: Scalpel
aliases:
  - Scalpel File Carver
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
difficulty: intermediate
---

# Scalpel

> [!info]+ Key idea
>
> Scalpel is a fast, file-system-independent carving tool that reads header and footer definitions from a configuration file. It is a rewrite of Foremost 0.69 and adds case-insensitive signatures, parallel-friendly options, and coverage block maps.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Outputs shown are illustrative. Code validation is NOT_TESTED because no commands were executed during writing.

> [!warning]+ Configuration is part of the method
>
> Scalpel carves only the file types defined in the selected configuration file. Record the exact configuration path and version in the case notes. A negative result is not proof that a file type was absent.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

Scalpel is a command-line file-carving program written by Golden G. Richard III at the University of New Orleans. It is a complete rewrite of Foremost 0.69. The Kali Linux documentation listed version 1.60 at the time of writing, which remains a current packaging baseline.

Scalpel reads a database of header and footer definitions and extracts matching files from disk images or raw devices. It is file-system independent, so it works on FAT, exFAT, NTFS, ext, and raw partitions alike.

### Purpose and why it exists

Foremost established a useful model but had performance and flexibility limits. Scalpel exists to carve faster and to give the examiner more control over signature matching. It supports case-insensitive headers, customizable definitions, and options that reduce redundant work.

Typical uses include:

- Recovering deleted files by signature.
- Carving specific file types from large images.
- Previewing which files would be carved without writing them.
- Using a coverage block map to avoid re-carving the same areas.

### Importance in cybersecurity

Scalpel is a standard carver in forensic Linux distributions. It bridges the gap between simple tools like [[Foremost]] and interactive tools like [[PhotoRec]]. Its configuration-driven design makes results reproducible when the configuration file is preserved.

### Supported operating systems

Scalpel runs on Linux and macOS and is available in distribution packages. It is a native command-line program with minimal dependencies. On Debian-based systems the package is named `scalpel`.

### Supported evidence formats

Scalpel reads raw byte streams:

- Raw disk images.
- Raw device files with read access.
- Multiple image files in one invocation where supported by the option set.

It does not read E01 containers. Convert a copy to raw format if carving from E01 evidence is required.

### Current status and licensing

Scalpel is current and open source. The Kali tools page was updated in December 2025 and described version 1.60. The project is not discontinued. The Kali tools page and distribution packages are practical authoritative references.

### Key terminology

- Header: the leading byte pattern of a file type.
- Footer: the trailing byte pattern of a file type.
- Configuration file: a text database of header and footer definitions.
- Carve: extract a file by signature without file-system metadata.
- Coverage block map: an experimental file that records which blocks were already carved.
- Cluster alignment: requiring a header to start on a cluster boundary.
- Audit file: a log of carving results.

---

## 2. Technical internals: architecture and data structures

### Carving process

Scalpel loads the configuration file, then scans the input for headers. When a header matches, it follows the definition until a footer is found or a size limit is reached. It writes the result to an output directory, organized by type unless the examiner disables organization.

```mermaid
flowchart TD
  A["Configuration file"] --> B["Load header and footer definitions"]
  B --> C["Scan raw image"]
  C --> D{"Header match"}
  D -->|No| C
  D -->|Yes| E["Collect bytes to footer or limit"]
  E --> F["Write carved file"]
  F --> G["Update audit log"]
  G --> C
  C --> H["Preview mode reports only"]
```

The diagram shows the normal scan loop and a separate preview path. Preview mode reports what would be carved without writing files. The configuration file controls all matching decisions.

### Configuration file details

The configuration file contains one definition per file type. Definitions include the extension, case sensitivity flag, header pattern, footer pattern, and maximum carve size. Lines beginning with a comment character are ignored. An examiner can add custom types by copying an existing definition and editing the patterns.

### Case-insensitive matching

Scalpel supports case-insensitive header definitions. This improves recovery of text-based formats where case varies. It can also increase false positives, so validation of results is still required.

### Coverage block map

The `-m` and `-u` options generate and use a coverage block map. This is experimental. It records how many carved files contain each block so a later pass can skip already carved areas. Use it only after testing on synthetic data.

### Output organization

By default Scalpel organizes carved files into subdirectories by file type. The `-O` option disables this organization. Carved names are generated from offsets. Original filenames and paths are not recovered.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

Scalpel produces carved files, an audit file, and optional coverage maps. Each carved file has a generated name and an associated offset in the audit file. No original metadata is preserved by the carving process.

### Recovery mechanisms

Recovery is signature-based. Scalpel does not read directory entries. It works when file-system metadata is missing or damaged. For metadata-based recovery use [[TestDisk]] or file-system tools in [[Autopsy]].

### Supported conclusions

Reasonable conclusions include:

- A header matching a defined type was found at a recorded offset.
- A carved file has a given size and hash.
- The carved content conforms to the expected format.

### Unsupported conclusions

Scalpel output alone does not prove:

- The original filename, path, or owner.
- Creation or modification times.
- Who created the file.
- That the file is complete and unfragmented.

### Alternative explanations and reliability

A carved file may be a deleted original, an embedded object, a cached copy, or a false positive. Fragmentation causes truncation. State alternatives and treat each carved file as a lead until corroborated.

### Correlation

Map audit offsets to files with [[The-Sleuth-Kit]]. Compare carved file hashes with [[bulk_extractor]] features and [[Autopsy]] results. Correlate content with logs in `08-Log-Analysis/`.

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical steps:

1. Install Scalpel from the distribution package manager, for example `sudo apt install scalpel` on Debian-based systems.
2. Confirm the version with `scalpel -V`.
3. Locate the default configuration file, commonly under `/etc/scalpel/`.
4. Copy the configuration file into the case directory if it will be edited.
5. Prepare a writable output directory on a separate volume.

Dependencies are minimal.

### Interface

Scalpel has no graphical interface. It runs from the command line. Output goes to a directory chosen with `-o`. Progress and errors appear on standard output.

### Command-line options

The following options are documented for Scalpel version 1.60 in the Kali tools page. Confirm them with `scalpel -h` on the installed version.

| Option | Purpose |
|---|---|
| `-b` | Carve even when footers are not found within the maximum size |
| `-c <file>` | Choose a configuration file |
| `-d` | Generate a header and footer database; experimental |
| `-h` | Print help and exit |
| `-i <file>` | Read image names from a file |
| `-m <file>` | Generate or update a carve coverage block map; experimental |
| `-n` | Do not add extensions to extracted files |
| `-o <dir>` | Set output directory |
| `-O` | Do not organize carved files by type |
| `-p` | Preview mode; report what would be carved |
| `-q <clustersize>` | Carve only when the header is cluster aligned |
| `-r` | Find only the first of overlapping headers and footers |
| `-s <num>` | Skip a number of bytes in each image |
| `-t <dir>` | Set directory for coverage block maps |
| `-u` | Use a coverage block map during carving; experimental |
| `-v` | Verbose mode |
| `-V` | Print copyright information and exit |

Options are version-specific. Record the help output in the case notes.

### Practical example: preview and carve JPEG files

Objective: preview and then carve JPEG files from a verified raw image using a case-local configuration file.

Prerequisites: Scalpel installed, a verified working copy, and a writable output directory.

```bash
# Purpose: display the installed version for the case record.
scalpel -V

# Purpose: preview what would be carved without writing files.
# Syntax: scalpel -c <config> -p <image>
scalpel -c /cases/case001/scalpel.conf -p /evidence/working_copy.raw

# Purpose: carve into a dedicated output directory.
# Syntax: scalpel -c <config> -o <outdir> <image>
scalpel -c /cases/case001/scalpel.conf -o /cases/case001/scalpel_out /evidence/working_copy.raw

# Purpose: list carved output.
ls -R /cases/case001/scalpel_out
```

The first command records the version. The second previews results. The third performs the carve. The fourth lists output. The input image is read only.

#### Example input

A verified raw image containing a deleted JPEG file, a case-local configuration file with the JPEG header and footer definition, and an output directory outside the evidence store.

#### Expected output (illustrative, NOT_TESTED)

```text
Scalpel version 1.60
Carving from /evidence/working_copy.raw
Output directory: /cases/case001/scalpel_out
```

A resulting directory might contain:

```text
audit.txt
jpg-0/00000000.jpg
```

The names and values are illustrative. Scalpel generates names at runtime.

#### Output interpretation

Observation: a carved JPEG file was written with a generated name. Interpretation: a signature match was found and content was extracted. Unsupported conclusion: the file was originally named as shown or was created at a known time.

#### Common errors

- Configuration file not found: pass an explicit path with `-c`.
- Empty output: the file type is not enabled or the area is overwritten.
- Permission denied: the output directory is not writable.
- Too many carved files: broaden validation or narrow the configuration.

#### Troubleshooting

Run `scalpel -h` to confirm options. Use preview mode `-p` before a full carve. Test custom signatures on synthetic data. Verify the image hash before and after the carve.

---

## 5. Advanced usage: automation, correlation, and limits

### Custom signatures

Create a case-local configuration file with only the needed file types. Add custom definitions for formats not included by default. Test each custom definition on synthetic files with known content before casework.

### Preview and triage

Preview mode `-p` writes an audit log without carving files. This is useful for triage on large images. It reduces storage use and helps decide which types to carve fully.

### Performance tuning

Cluster alignment with `-q` can reduce false positives when file systems align headers. The experimental coverage map options `-m` and `-u` can reduce repeated work across multiple passes. Validate these features on synthetic data first.

### Batch processing

Scalpel is scriptable. Run one command per image and store outputs in separate directories. Preserve the configuration file and command line with each run. Hash audit files as derived evidence.

### Encrypted evidence and anti-forensics

Encrypted files rarely match signatures. A negative carve does not prove absence. Anti-forensic overwriting can make recovery impossible. State limits in reports.

---

## Evidence-integrity considerations

- Carve verified working copies only.
- Write output to a separate directory.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Preserve the configuration file with the case record.
- Treat carved files and audit logs as derived evidence with their own hashes.
- A matching hash supports integrity. It does not establish authenticity.
- Label carved files clearly and state alternatives for every artifact.

---

## Limitations

- No native E01 support.
- Original filenames and timestamps are not recovered.
- Fragmented files are recovered poorly.
- Coverage block map options are experimental.
- False positives are possible with broad signatures.
- Results depend entirely on the configuration file.

---

## Tool selection and comparative context

Scalpel is a configuration-driven carver with useful tuning options. It is not the only choice. Selection depends on image size, file-type coverage, and the need for a predictable audit trail.

| Need | Better fit | Reason |
|---|---|---|
| Fast carver with tuning options | Scalpel | Case-insensitive signatures and preview mode |
| Simple built-in configuration | [[Foremost]] | Predecessor with straightforward options |
| Interactive carver with many signatures | [[PhotoRec]] | Large built-in signature database |
| Feature extraction with offsets | [[bulk_extractor]] | Finds strings rather than files |
| Recovery from metadata | [[TestDisk]] | Uses surviving directory entries |

Scalpel is strongest when the examiner knows which file types matter and wants control over matching. Preview mode supports triage on large images. Coverage block map options can reduce repeated work, but they are experimental and must be validated.

A common mistake is enabling every file type in the configuration. This produces many false positives and long run times. Start with the types relevant to the question, then expand only if the results justify it.

Another mistake is treating carved names as original names. Scalpel generates names from offsets and organizes files by type. The original path is not recovered by carving.

Licensing is not a constraint. Scalpel is free software. The cost is that results depend heavily on the configuration file and on validation of results.

---

## Additional worked example: preview then targeted carve

Objective: preview carving results for two file types, then carve only if the preview is promising.

Prerequisites: Scalpel installed, a verified working copy, and a case-local configuration file.

Procedure:

1. Hash the working-copy image.
2. Copy the default configuration into the case directory.
3. Enable only the relevant file types.
4. Run Scalpel with `-p` to preview.
5. Review the audit output and decide whether to carve.
6. Run the full carve into an output directory.
7. Hash the configuration, audit file, and carved files.

```bash
# Purpose: preview carving results without writing files.
scalpel -c /cases/case001/scalpel.conf -p /evidence/working_copy.raw

# Purpose: carve into a dedicated output directory.
scalpel -c /cases/case001/scalpel.conf -o /cases/case001/scalpel_out \
  /evidence/working_copy.raw

# Purpose: hash the configuration file for the method record.
sha256sum /cases/case001/scalpel.conf
```

The first command previews. The second performs the carve. The third preserves the method. The configuration file must be reviewed before both runs.

#### Example input

A working-copy image with hundreds of small JPEG files and a small number of PDF files, with a case-local configuration enabling only those two types.

#### Expected output (illustrative, NOT_TESTED)

```text
Scalpel version 1.60
Preview complete: 214 candidate headers
```

This text is illustrative and does not represent captured tool output.

#### Output interpretation

Observation: the preview reported a candidate count. Interpretation: many potential matches exist for the enabled types. Unsupported conclusion: the files are relevant or were deleted by a person.

#### Error handling

If the preview reports too many candidates, tighten the configuration or restrict the scan area. If carving produces many unusable files, validate the footer definitions. Keep both the preview audit and the full carve audit.

---

## Reporting and documentation checklist

Record the following for each Scalpel carve.

- The image path, size, and hash algorithm and value.
- The Scalpel version reported by `-V`.
- The configuration file path and its hash.
- Whether preview mode was used.
- All options used, including `-q`, `-b`, and experimental map options.
- The output directory and audit file location.
- Generated names and offsets for reported files.
- Hashes of carved files.
- Validation of any custom signature.
- Alternatives for each carved artifact.

This checklist makes the carve reproducible and supports review of false positives.

---

## Common workflow sequence

A Scalpel examination follows a controlled order. Define the question. Verify the working copy. Copy and review the configuration. Preview with `-p`. Decide whether to carve. Run the full carve into a separate directory. Hash the method record and output. Map reported files back to offsets. Correlate with [[Autopsy]] or [[bulk_extractor]]. Report limitations.

Preview is the step that distinguishes a planned carve from a broad sweep. It lets the examiner estimate workload and false-positive volume before committing storage. Use it consistently.

Case-insensitive matching is useful for text-based formats but increases the chance of false positives. When a definition matches too many files, the first response should be to inspect the header and footer bytes in the configuration, not to discard all results. Tightening a footer or reducing the maximum carve size often improves the output without changing the tool.

The experimental coverage options need special care. A coverage block map records which areas were already carved. If it is used incorrectly, later passes can skip areas that still contain relevant data. Use these options only after validating behavior on a synthetic image with known file placement, and record that validation in the case notes.

Output organization also affects review. By default Scalpel groups carved files into type directories, which makes it easy to browse by format. The `-O` option removes that grouping and puts all files in one directory. Use grouping for exploratory review and flat output when a script expects a single directory. Record the choice because it changes where an examiner will look for a reported file.

Carving should be treated as a lead-generation step. A carved file gains meaning only when it is mapped to an offset, compared with other evidence, and interpreted with stated alternatives. The tool produces objects; the examiner produces conclusions.

---

## Related notes

- [[Foremost]] — predecessor of Scalpel.
- [[PhotoRec]] — interactive carver with a large built-in signature set.
- [[bulk_extractor]] — feature extraction for cross-checking.
- [[File-Carving]] — concepts behind signature-based recovery.
- [[File-Signatures]] — header and footer patterns.
- [[Evidence-Integrity]] — rules for derived evidence.

For topics outside this domain, use path text: `04-Disk-Forensics/`, `05-File-System-Analysis/`.

---

## References

- [scalpel package documentation](https://www.kali.org/tools/scalpel/) — OffSec. Scalpel version 1.60 documented at time of writing, page updated 2025-12-09. Accessed 2026-11-27.
- [foremost package documentation](https://www.kali.org/tools/foremost/) — OffSec. Accessed 2026-11-27.
- [CGSecurity PhotoRec](https://www.cgsecurity.org/wiki/PhotoRec) — Christophe Grenier and CGSecurity. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
