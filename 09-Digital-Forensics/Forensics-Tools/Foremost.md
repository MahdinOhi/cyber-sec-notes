---
title: Foremost
aliases:
  - Foremost File Carver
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

# Foremost

> [!info]+ Key idea
>
> Foremost is a free command-line carving tool that recovers files by reading header, footer, and internal data-structure definitions from a configuration file. It is a current, simply packaged tool often used for quick signature recovery from raw images.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Outputs shown are illustrative. Code validation is NOT_TESTED because no commands were executed during writing.

> [!warning]+ Configuration controls results
>
> Foremost only carves file types defined in its configuration file. A negative result means "no matching signatures for the enabled types," not "no files existed." Always record the configuration file used.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

Foremost is a file-carving program originally developed at the Naval Postgraduate School. It reads a raw input, scans for file headers and footers defined in a configuration file, and writes recovered files to an output directory. It is packaged in many forensic Linux distributions, including Kali Linux.

Foremost is current in the sense that it remains packaged and used. Development activity is slower than newer tools. It is not a discontinued tool, but an examiner should confirm the installed version and consider [[Scalpel]] when a newer carver is needed.

### Purpose and why it exists

When file-system metadata is unavailable, carving is the fallback. Foremost exists to make carving simple and configurable. The user chooses file types with a short option or edits a configuration file to add custom signatures.

Typical uses include:

- Recovering deleted images and documents from a raw image.
- Quick triage of unallocated space.
- Carving known file types with built-in definitions.
- Teaching the principles of signature-based recovery.

### Importance in cybersecurity

Foremost is widely taught because it makes the carving process visible. The configuration file shows exactly which headers and footers are used. This transparency supports reproducibility, even though the tool lacks a graphical interface.

### Supported operating systems

Foremost runs on Linux and macOS and is available in distribution repositories. It is a native command-line program with minimal dependencies. Windows use is possible through compatibility layers but is not the primary workflow.

### Supported evidence formats

Foremost works on raw byte streams. It accepts:

- Raw disk images.
- Individual files.
- Standard input when no input file is given.
- Device files with appropriate read access.

It does not read E01 containers. Convert a copy to raw format before carving if needed.

### Current status and licensing

Foremost is free software. It remains available in current Linux distributions. The version in Kali Linux was documented as 1.5.7 at the time of writing, with a configuration-driven carving model. Confirm the installed version on the target system.

### Key terminology

- Carving: recovering files by content patterns without file-system metadata.
- Header: the leading bytes that identify a file type.
- Footer: a trailing byte pattern that marks the end of a file.
- Configuration file: a text file that defines headers, footers, and extraction rules.
- Built-in type: a file type compiled into the tool and selectable with `-t`.
- Audit file: a text log named `audit.txt` that records carved files.

---

## 2. Technical internals: architecture and data structures

### Carving mechanism

Foremost processes the input sequentially. For each enabled file type, it looks for the configured header. When a header is found, it collects bytes until a matching footer or the maximum size is reached. The result is written to a subdirectory named after the file type.

```mermaid
flowchart TD
  A["Configuration file with signatures"] --> B["Load enabled file types"]
  B --> C["Read raw input"]
  C --> D{"Header match"}
  D -->|No| C
  D -->|Yes| E["Collect bytes until footer or size limit"]
  E --> F["Write to type subdirectory"]
  F --> G["Append entry to audit.txt"]
  G --> C
```

The diagram shows that the configuration file drives the whole process. Recovered files go into type-specific directories. The audit file records what was carved. Both are derived output.

### Configuration file structure

The configuration file defines file types as lines with fields such as extension, case sensitivity, header, footer, and maximum size. An examiner can add a custom type by writing a new line with the correct signature. Built-in types can be selected without editing the file.

### Internal data structure checks

Foremost can inspect internal data structures of some formats to improve reliability. This is one reason built-in types are preferred over hand-written signatures for common formats.

### Indirect block detection

The `-d` option enables indirect block detection for Unix file systems. This is relevant when file content is stored through indirect block pointers. It is an advanced option and should be used only when the file-system layout is understood.

### Output structure

Foremost writes an `audit.txt` file and subdirectories for each recovered type, such as `jpg` or `pdf`. File names are generated. There is no original filename or directory path in standard carving output.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

The observable output is a set of carved files, an audit log, and type directories. Each carved file has generated names and offsets recorded in the audit file. There is no original metadata.

### Recovery mechanisms

Recovery is signature-based. Foremost does not use directory entries. It can recover data from unallocated space and from areas where the file system is damaged.

### Supported conclusions

Reasonable conclusions include:

- A header matching a file type was found at a recorded offset.
- A carved file has a given size and hash.
- The carved content conforms to a known format.

### Unsupported conclusions

Foremost output alone does not prove:

- The original filename or path.
- When the file was created.
- Who created it.
- That the file is complete and unfragmented.

### Alternative explanations and reliability

A carved JPEG can be a deleted photo, a thumbnail, an embedded image, or a false positive. Fragmentation causes truncation. Report alternatives and avoid overclaiming.

### Correlation

Compare carved file hashes with [[bulk_extractor]] features and [[Autopsy]] results. Map audit offsets back to files using [[The-Sleuth-Kit]]. Correlate content with logs in `08-Log-Analysis/` where relevant.

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical steps:

1. Install Foremost from the distribution package manager, for example `sudo apt install foremost` on Debian-based systems.
2. Confirm the version with `foremost -V`.
3. Locate the configuration file, commonly `/etc/foremost.conf`.
4. Prepare a writable output directory separate from the evidence.

Dependencies are minimal.

### Interface

Foremost has no graphical interface and no interactive menu. It runs from the command line and writes an output directory. The default output directory is named `output` in the current working directory.

### Command-line options

The following options are documented for Foremost version 1.5.7. Confirm them with `foremost -h` on the installed version.

| Option | Purpose |
|---|---|
| `-V` | Display copyright information and exit |
| `-t <types>` | Specify file types, for example `jpg,pdf` |
| `-d` | Enable indirect block detection for Unix file systems |
| `-i <file>` | Specify input file; default is standard input |
| `-a` | Write all headers with no error detection |
| `-w` | Write only the audit file, not the carved files |
| `-o <dir>` | Set output directory |
| `-c <file>` | Use a specific configuration file |
| `-q` | Quick mode, search on 512-byte boundaries |
| `-Q` | Quiet mode, suppress output messages |
| `-v` | Verbose mode |
| `-s <blocks>` | Skip a number of blocks |
| `-b <size>` | Set block size |
| `-k <size>` | Set maximum carve size |
| `-T` | Set timestamp for carved files in supported versions |

Option support can vary between releases. Record the help output in the case notes.

### Practical example: carving selected file types

Objective: carve JPEG and PDF files from a verified raw image into a dedicated directory.

Prerequisites: Foremost installed, a verified working copy, and a writable output directory.

```bash
# Purpose: display the installed version for the case record.
foremost -V

# Purpose: carve JPEG and PDF files from a raw image.
# Syntax: foremost -t jpg,pdf -i <image> -o <outdir> -v
# Privileges: read access to the image and write access to output.
foremost -t jpg,pdf -i /evidence/working_copy.raw -o /cases/case001/foremost -v

# Purpose: list the carved output.
ls -R /cases/case001/foremost
```

The first command records the version. The second carves two file types and writes verbose progress. The third lists results. The input image is only read.

#### Example input

A verified raw image containing a deleted JPEG file and a PDF document in unallocated space.

#### Expected output (illustrative, NOT_TESTED)

```text
Processing: /evidence/working_copy.raw
|*|
```

A resulting directory might contain:

```text
audit.txt
jpg/00000000.jpg
pdf/00002144.pdf
```

These names and values are illustrative. Foremost generates names at runtime.

#### Output interpretation

Observation: two files were carved into type directories and an audit file was created. Interpretation: signature matches were found. Unsupported conclusion: the files were originally named as shown or were created at a known time.

#### Common errors

- Empty output: the selected types did not match or the area was overwritten.
- Permission denied: the output directory is not writable.
- Configuration file not found: specify the path explicitly with `-c`.
- Carved files are truncated: fragmentation or size limits.

#### Troubleshooting

Confirm the version and option list with `-h`. Try a broader type list on a copy. Run with `-v` to see progress. Use [[The-Sleuth-Kit]] to inspect the image structure if no files are carved.

---

## 5. Advanced usage: automation, correlation, and limits

### Custom configuration

Add a custom signature line to a copy of the configuration file for a file type not supported by default. Test custom signatures on synthetic data first. Store the configuration file with the case record so the carve is reproducible.

### Audit-only mode

The `-w` option writes only the audit file. This is useful for quickly estimating what would be carved without writing many files. It reduces storage use during triage.

### Batch processing

Foremost is scriptable. Run one command per image and store outputs in separate directories. Record the command line and version for each run. Hash the audit files as derived evidence.

### Cross-source correlation

Compare carved file hashes with [[bulk_extractor]] results and known-file hash sets. Map audit offsets to files in [[Autopsy]] to add context.

### Encrypted evidence and anti-forensics

Encrypted data rarely matches file signatures. A negative carve does not prove absence of data. Anti-forensic overwriting can make carving impossible. State these limits.

---

## Evidence-integrity considerations

- Carve verified working copies only.
- Write carved files to a separate directory and never to the evidence location.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Keep the configuration file with the case record.
- Treat carved files and audit logs as derived evidence with their own hashes.
- A matching hash supports integrity. It does not establish authenticity.
- Label carved files clearly and avoid presenting generated names as original names.

---

## Limitations

- No native E01 support.
- Original filenames and timestamps are not recovered.
- Fragmented files are recovered poorly.
- Results depend on the configuration file.
- Slower than some modern carvers on large images.
- False positives occur with broad signatures.

---

## Tool selection and comparative context

Foremost is a simple, transparent carver. It is not always the fastest or the most configurable. The choice depends on the size of the image, the need for tuning, and the level of automation required.

| Need | Better fit | Reason |
|---|---|---|
| Simple configuration-driven carving | Foremost | Built-in types and readable config file |
| Faster carving with tuning options | [[Scalpel]] | Header and footer database with preview mode |
| Interactive recovery with many signatures | [[PhotoRec]] | Large built-in signature set |
| Structured strings instead of files | [[bulk_extractor]] | Extracts features with offsets |
| Recovery from surviving metadata | [[TestDisk]] | Uses directory entries where available |

Foremost is a good teaching tool because its configuration file shows exactly what a signature looks like. That transparency supports reproducibility. The examiner can preserve the configuration file with the case and explain why a file type matched.

A common mistake is assuming that the built-in types cover every relevant format. If a format is not enabled, Foremost will not find it. Another mistake is using the default output directory in a shared working folder, which mixes results from different cases. Always set an explicit output directory.

Licensing is not a constraint. Foremost is free software. The trade-off is speed and a smaller set of tuning options compared with newer carvers.

---

## Additional worked example: adding a custom file type

Objective: add a custom signature to a case-local configuration file and carve that type.

Prerequisites: Foremost installed, a verified working copy, and a synthetic test file with known content for validation.

Procedure:

1. Copy the default configuration file into the case directory.
2. Add a definition for the target file type using its header and footer bytes.
3. Test the definition against a synthetic file before using it on evidence.
4. Run Foremost with `-c` pointing to the case-local file.
5. Review the audit file and validate carved output.
6. Hash the configuration file and carved files.

```bash
# Purpose: copy the configuration file into the case directory.
cp /etc/foremost.conf /cases/case001/foremost.conf

# Purpose: carve using the case-local configuration and selected types.
foremost -c /cases/case001/foremost.conf -t jpg,customtype \
  -i /evidence/working_copy.raw -o /cases/case001/foremost_custom -v

# Purpose: hash the configuration file as part of the method record.
sha256sum /cases/case001/foremost.conf
```

The first command preserves the configuration. The second runs the carve with the case-local file. The third records the configuration hash. The custom type name is illustrative.

#### Example input

A working-copy image containing a synthetic file whose header and footer were added to the case-local configuration.

#### Expected output (illustrative, NOT_TESTED)

```text
Processing: /evidence/working_copy.raw
|*|
```

A carved result might appear as:

```text
audit.txt
customtype/00000000.dat
```

These names are illustrative. Never report them as captured evidence.

#### Output interpretation

Observation: a file was carved using a custom definition. Interpretation: the byte pattern matched the configured header and footer. Unsupported conclusion: the file is the original file or was created by a specific application.

#### Error handling

If the custom definition matches too many files, tighten the footer or maximum size. If it matches nothing, verify the header bytes from the synthetic file. Store both successful and failed configuration versions in the case record.

---

## Reporting and documentation checklist

Record the following for each Foremost carve.

- The image path, size, and hash algorithm and value.
- The Foremost version reported by `-V`.
- The configuration file path and its hash.
- The file types enabled with `-t`.
- Any options such as `-q`, `-d`, or `-w` and the reason for using them.
- The output directory and audit file location.
- Generated names and offsets from the audit file.
- Hashes of carved files.
- Validation performed on custom signatures.
- Alternatives for each carved artifact.

This checklist makes the carve reproducible and prevents configuration choices from being hidden.

---

## Common workflow sequence

A Foremost examination follows a short sequence. First, define the file types that matter. Second, verify the working-copy hash. Third, copy and validate the configuration file. Fourth, run a quick audit-only pass with `-w` if the image is large. Fifth, run the full carve into an output directory. Sixth, hash the audit file and carved files. Seventh, map interesting results back to offsets. Eighth, correlate with other evidence and report limitations.

The audit-only pass is useful because it shows what would be carved without writing thousands of files. It reduces storage use and helps refine the type list. It is a triage step, not a substitute for the full carve.

Fragmentation is the main technical limit. Foremost follows a header until a footer or maximum size. When a file is stored in separate pieces, the carve can stop early or include bytes from another file. This produces truncated or corrupt output. The presence of a valid header does not guarantee a complete file, and a corrupt carved file does not prove that the original was corrupt.

Media behavior matters as much as tool behavior. On a solid-state drive, TRIM and garbage collection can remove data before acquisition. A negative carve can therefore reflect media state rather than user action. Report "no matching signatures found under the enabled configuration" rather than "no such files existed." This wording keeps the conclusion within the evidence.

Built-in types are preferable to hand-written signatures for common formats because they inspect internal data structures. A custom definition that only checks a header will match many false positives. When a custom type is necessary, validate it against both a positive sample and a negative sample. Store both samples' hashes in the method record so that another examiner can repeat the validation.

---

The audit file is part of the evidence record. It records which headers were found and where carved files were written. Preserve it with the same care as the carved files. If a report cites a carved file, the audit entry is the link back to the byte offset in the image.

---

## Related notes

- [[Scalpel]] — faster carver and a rewrite of Foremost 0.69.
- [[PhotoRec]] — interactive carver with a large signature database.
- [[bulk_extractor]] — feature extraction for cross-checking.
- [[File-Carving]] — concepts behind signature-based recovery.
- [[File-Signatures]] — header and footer patterns.
- [[Evidence-Integrity]] — rules for derived evidence.

For topics outside this domain, use path text: `04-Disk-Forensics/`, `05-File-System-Analysis/`.

---

## References

- [foremost package documentation](https://www.kali.org/tools/foremost/) — OffSec. Foremost version 1.5.7 documented at time of writing. Accessed 2026-11-27.
- [Foremost source repository](https://github.com/radumarias/foremost) — Foremost maintainers and mirrors. Accessed 2026-11-27.
- [CGSecurity PhotoRec](https://www.cgsecurity.org/wiki/PhotoRec) — Christophe Grenier and CGSecurity. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
