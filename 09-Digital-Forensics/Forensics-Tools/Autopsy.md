---
title: Autopsy
aliases:
  - Autopsy Forensic Browser
  - Autopsy Digital Forensics Platform
tags:
  - digital-forensics
  - forensics-tools
  - disk-forensics
  - autopsy
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Disk and File System Tools
difficulty: intermediate
---

# Autopsy

> [!info]+ Key idea
>
> Autopsy is a free, open-source graphical forensic platform that examines disk images through ingest modules built on The Sleuth Kit. It turns raw bytes into files, metadata, keyword hits, and timelines while the original evidence stays read-only.

This note is a working reference for the Autopsy forensic platform. It follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Every section separates observation from interpretation. Commands and outputs shown here are illustrative unless explicitly labeled as verified. The validation label for code in this note is NOT_TESTED because the commands were not executed in a live laboratory during writing.

> [!warning]+ Authorized use only
>
> Use Autopsy on images you are authorized to examine. Work on a verified working copy. Never point Autopsy at original evidence media in a way that could write to it. Preserve hashes and document every step.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

Autopsy is a graphical user interface for digital forensics investigation. It reads forensic disk images and presents the file system, deleted files, metadata, keyword search results, and timelines in a browser-like interface. Brian Carrier created the project, and it is maintained as an open-source effort associated with The Sleuth Kit. The current major line is Autopsy 4.x.

Autopsy does not acquire evidence by itself in the same way an imaging tool does. An investigator first creates a forensic image with a dedicated imager, verifies it, and then adds that image to an Autopsy case. Autopsy is an examination and analysis platform. It sits downstream of acquisition and upstream of reporting.

### Purpose and why it exists

Raw forensic images are difficult to read. A byte-for-byte image contains boot sectors, partition tables, file-system metadata, file content, and unallocated space mixed together. A human cannot navigate this directly. Autopsy exists to translate those bytes into structures an investigator can reason about.

Autopsy covers the full examination workflow in one place:

- Add an image as an evidence item.
- Verify image hashes.
- Ingest the image with modules that extract files, metadata, and artifacts.
- Browse directories, including deleted entries.
- Search keywords and regular expressions.
- Review file metadata, hashes, and extracted artifacts.
- Build timelines and bookmark findings.
- Export files and generate reports.

### Importance in cybersecurity

Autopsy is widely used because it is free, open source, and based on well-understood command-line tools. Students, small labs, and incident responders use it when commercial licenses are unavailable. Because it wraps The Sleuth Kit, findings can be cross-checked with independent command-line tools. This supports the forensic principle that conclusions should be reproducible.

### Supported operating systems

Autopsy is a Java application with native components. It runs on Windows, Linux, and macOS. The Windows installer bundles a Java runtime, which simplifies deployment. On Linux and macOS, the user usually installs a compatible Java runtime first. Version-specific requirements change over time, so the official installation page should be checked before deployment.

### Supported evidence formats

Autopsy reads several image and input formats. Exact support depends on the installed version and libraries.

| Input type | Typical support | Notes |
|---|---|---|
| Raw image (DD, .raw, .img) | Yes | Byte-for-byte copy, simplest format |
| Expert Witness Format (E01, Ex01) | Yes | Uses libewf-based readers |
| AFF4 | Yes in current releases | Advanced Forensic Format 4 with metadata |
| Logical files and directories | Yes | Added as logical evidence |
| Unallocated space | Yes | Surfaced through ingest and carving |
| Memory images | Limited | Autopsy is not a memory-analysis platform |

Evidence formats are explained further in `04-Disk-Forensics/` of this vault. Autopsy does not replace specialized memory tools such as [[Volatility-3-Tool]].

### Current status and licensing

Autopsy is actively maintained and free under an open-source license. It is a current tool, not a historical one. The underlying The Sleuth Kit is also maintained. The stable reference source is the official Autopsy site and the project repository.

### Key terminology

- Case: A container that holds evidence items, ingest results, bookmarks, and reports.
- Evidence item: A disk image, partition, or logical file set added to a case.
- Ingest module: A plug-in that processes evidence during ingest and produces artifacts.
- Artifact: A structured result produced by an ingest module, such as a web bookmark or an email message.
- Data source: The top-level object that represents added evidence.
- Keyword list: A set of words or regular expressions searched across content and metadata.
- Bookmark: An investigator annotation attached to a result.
- Timeline: A chronological view of file and artifact timestamps.

---

## 2. Technical internals: architecture and data structures

### Layered architecture

Autopsy follows the same layered model as The Sleuth Kit. Each layer maps to a stage of disk analysis. This design lets the tool move from physical bytes to human-readable files in controlled steps.

```mermaid
flowchart TD
  A["Original evidence disk"] --> B["Verified forensic image"]
  B --> C["Working copy analyzed by Autopsy"]
  C --> D["Disk and volume layer"]
  D --> E["File system layer"]
  E --> F["Metadata layer"]
  F --> G["Content and file content layer"]
  G --> H["Ingest modules"]
  H --> I["Artifacts and search index"]
  I --> J["Reports and bookmarks"]
```

The diagram shows the flow from original evidence to report. The first three steps are acquisition and integrity steps that happen outside Autopsy. Autopsy operates from the working copy onward. The disk and volume layer reads partition tables. The file-system layer interprets directories and allocation structures. The metadata layer reads inode or Master File Table records. The content layer reads file bytes. Ingest modules consume these layers and produce searchable artifacts.

### Relationship to The Sleuth Kit

Autopsy calls The Sleuth Kit libraries for low-level access. The Sleuth Kit provides functions to open images, list partitions, walk directories, read metadata, and extract file content. Autopsy adds the graphical interface, case management, indexing, and plug-in framework. This means an artifact seen in Autopsy can often be reproduced with a command such as `fls` or `icat` from The Sleuth Kit.

### Case database and storage

A case stores its configuration and results in a local database. The exact storage engine has changed across versions, so the investigator should treat internal database files as tool-managed data. Derived data such as the keyword index is also stored in the case directory. Reports and exported files are written to an output directory chosen by the investigator.

The case directory is analytical output. It must not be confused with the forensic image. It can be deleted and rebuilt from the image by re-running ingest, provided the original image is preserved.

### Ingest module architecture

Ingest modules run in two modes:

- File ingest modules process each file as it is discovered. Examples include file-type identification, hash lookup, EXIF extraction, and email parsing.
- Data-source ingest modules process the whole data source at once. Examples include carving, keyword search indexing, and timeline generation.

Modules can be enabled or disabled per case. Disabling unneeded modules reduces processing time. Enabling hash lookup against a reference set such as the National Software Reference Library reduces noise by flagging known system files.

### How ingest works

During ingest, Autopsy walks the file-system tree through The Sleuth Kit. For every file it collects metadata, computes configured hashes, extracts strings and keywords, and invokes applicable file ingest modules. Deleted files are recovered from residual metadata where the file system permits it. Carving modules scan unallocated space for file headers and footers.

Keyword search uses an index. The index is built once during ingest and queried afterwards. This makes searches fast but means the index must be rebuilt if the image changes. A forensic image should never change, so this is normally a non-issue.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

Autopsy presents several classes of observable evidence:

- Directory listings with allocated and deleted entries.
- File metadata such as timestamps, size, owner, and permissions.
- File content for allocated and recoverable deleted files.
- Unallocated space and slack space.
- Keyword hits with offsets and context.
- Hash matches against known-file sets.
- Extracted artifacts such as browser history, email messages, and registry entries.

Each class is an observation produced by a defined mechanism. A deleted directory entry is an observation. A claim that a user deleted a file at a specific time is an interpretation and needs additional support.

### Artifact creation and storage location

Artifacts are created by ingest modules from underlying bytes. For example, a web bookmark artifact is created when a module recognizes a browser bookmark file structure. The artifact is stored in the case database, not in the image. The original file remains in the image and can be extracted independently.

An investigator should be able to trace every artifact back to a source file and an offset. Autopsy supports this through the artifact's source mapping. If that link is missing, the artifact should be treated with caution.

### Recovery methods

Autopsy recovers data through three main paths:

1. Metadata-based recovery of deleted files where file-system records still exist.
2. Carving by file signature from unallocated space.
3. Extraction of embedded content from container formats such as archives or email stores.

Metadata-based recovery can preserve filenames and timestamps. Carving usually cannot. The distinction matters because a carved file with a generic name does not prove where the file lived in the file system.

### Supported conclusions

From Autopsy output an investigator can reasonably conclude:

- A file with specific content existed on the image at a given path.
- A file entry was marked deleted in the file-system metadata.
- A byte sequence matching a keyword occurred at a specific offset.
- A hash matched a known file in a reference set.

### Unsupported conclusions

Autopsy output alone does not prove:

- Who performed an action.
- Exactly when a person acted, because timestamps reflect file-system events and can be altered or affected by clock drift.
- That a carved file was created by a particular application.
- That a hash match proves authenticity of a file.

These limits are a direct application of the evidence-integrity rules in `01-Forensics-Fundamentals/`.

### Alternative explanations and reliability

Every artifact has alternative explanations. A deleted entry can result from a user action, an application cleanup, an operating system update, or anti-forensic activity. A keyword hit can come from a real document, a cached fragment, or random bytes. An investigator must state uncertainty explicitly and list plausible alternatives.

Reliability depends on the file system, the quality of the image, and the module. NTFS metadata recovery is generally well understood. Carving from heavily fragmented solid-state drives is less reliable because TRIM and wear leveling can erase data before imaging. These constraints are covered in `04-Disk-Forensics/`.

### Correlation with other sources

Autopsy findings gain strength when correlated with other sources. A browser history artifact can be compared with network logs in `07-Network-Forensics/`. A process list from memory can be compared with files on disk. A timeline built in Autopsy can be compared with event logs from `08-Log-Analysis/`. Correlation across sources is a core advanced skill.

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical installation steps are:

1. Obtain the installer from the official Autopsy website or build from the project repository.
2. Confirm the installer checksum if the site publishes one.
3. On Windows, run the installer with administrative privileges.
4. On Linux or macOS, install a compatible Java runtime and follow the project build instructions.
5. Launch Autopsy and confirm the version from the help menu.

Dependencies include a Java runtime, native libraries for image formats, and optional Python components for some ingest modules. The exact dependency list is version-specific.

### Interface

The Autopsy interface has these main areas:

- Tree pane: shows the case, data sources, and file-system tree.
- Result pane: shows files, artifacts, and search results.
- Content pane: shows details of the selected item, including hex and text views.
- Ingest status bar: shows module progress.
- Toolbar: provides case creation, add data source, search, and report functions.

A new user should first explore the tree pane and content pane with a small test image before processing a large case.

### Command-line options

Autopsy is primarily a graphical tool. It does have a launcher command with a small set of options. These options control startup, not analysis.

| Option | Purpose |
|---|---|
| `autopsy` | Launch the graphical interface |
| `autopsy -h` | Show launcher help |
| `autopsy --help` | Show extended launcher help in some versions |
| `autopsy --home-path <path>` | Set the application home directory |
| `autopsy --no-splash` or `-n` | Start without the splash screen in supported versions |
| `autopsy --debug` | Start with debug logging in supported versions |

The available flags change between releases. Run the help command on the installed version and record the exact output in the case notes. Do not assume that a flag from one release exists in another.

### Practical example: adding a verified image to a case

Objective: create a case, add a raw image, and run a minimal ingest with file-type and hash modules.

Prerequisites: a verified working-copy image, Autopsy installed, and a writable case directory separate from the evidence store.

Procedure:

1. Start Autopsy.
2. Select "New Case" and provide a case name and case directory.
3. Add the image as a data source.
4. Select the ingest modules needed for the question.
5. Start ingest and wait for completion.
6. Browse results and bookmark findings.
7. Generate a report to the output directory.

The corresponding integrity work is done outside Autopsy with a hashing command.

```bash
# Purpose: hash the working copy before analysis.
# Install: sha256sum is part of GNU coreutils on Linux.
# Syntax: sha256sum <file>
# Privileges: read access to the image is enough.
sha256sum /evidence/working_copy.raw

# Purpose: start the Autopsy graphical interface.
autopsy --no-splash
```

The first command prints a 256-bit hash and the filename. The second command starts the interface without a splash screen. If the launcher rejects `--no-splash`, consult `autopsy -h` on that version. The hash must be recorded in the chain-of-custody record before ingest begins.

#### Example input

A raw image file named `working_copy.raw` stored in `/evidence/`, with a case directory in `/cases/case001/`.

#### Expected output (illustrative, NOT_TESTED)

```text
d41d8cd98f00b204e9800998ecf8427e...  /evidence/working_copy.raw
```

The Autopsy interface then shows a case tree with one data source and a list of ingested files. This output is illustrative because no command was executed during writing.

#### Output interpretation

Observation: the tool produced a hash string and a populated case tree. Interpretation: the image was readable and ingest completed. Unsupported conclusion: the hash proves the image is authentic. A matching hash only supports integrity against a previously recorded value.

#### Common errors

- Wrong Java version: the application fails to start. Install a supported runtime.
- Ingest module crash: one module fails while others continue. Check the ingest log.
- Image not recognized: the image format may be unsupported in that version. Convert a copy, not the original.
- Case directory on read-only storage: reports cannot be written. Choose a writable output path.
- Hash mismatch after ingest: the image was modified, which should never happen. Stop and investigate.

#### Troubleshooting

Start with the ingest log and the application log. Reduce the module set to isolate a failing module. Rebuild the case from the preserved image if the case database becomes inconsistent. Record every failure in the examination log.

---

## 5. Advanced usage: automation, correlation, and limits

### Automation and repeatable configuration

Autopsy is GUI-driven, so full automation is limited. Repeatability comes from documenting the exact module set, keyword lists, and hash sets used in a case. Some deployments use the underlying The Sleuth Kit command-line tools in scripts for bulk processing, then use Autopsy for review.

A scripted workflow can compute hashes, verify images, and run command-line carving before opening the graphical tool. This keeps the evidence-integrity steps repeatable even when the analysis interface is graphical.

### Timelines and cross-source correlation

The timeline feature places file-system events on a chronological axis. An investigator can filter by timestamp type and artifact type. Correlation with network captures and event logs increases confidence. For example, a file modification near the time of an outbound connection is a lead, not proof of causation.

### Large-scale processing and multi-user cases

Large images stress the index and the case database. Practical mitigations include disabling unneeded ingest modules, using fast local storage for the case directory, and processing data sources in batches. Multi-user configurations exist but require careful access control so that two examiners do not overwrite each other's annotations.

### Encrypted evidence and anti-forensic indicators

Autopsy cannot read encrypted file content without a key. It can still show encrypted containers as files and may surface metadata. Anti-forensic indicators include wiped file entries, inconsistent timestamps, and unusual padding. A tool flag such as a deleted entry is an observation. The conclusion that someone deliberately hid evidence requires correlation and must be stated with uncertainty.

### Emerging techniques

The forensic field moves toward automation, machine-assisted triage, and cloud evidence. Autopsy continues to add ingest modules for new artifacts. An examiner should verify module behavior against a controlled test image before relying on it in a real case.

---

## Evidence-integrity considerations

- Preserve original evidence and analyze verified working copies.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Keep original evidence, forensic image, working copy, derived evidence, and analytical output separate.
- A matching hash supports integrity. It does not establish authenticity or prove correct collection.
- Do not claim that file timestamps prove when a person acted. Explain timezone handling and clock drift.
- Never modify the image opened in Autopsy. All exports go to a separate output directory.
- Label untested output as illustrative. Do not present illustrative text as a real capture.

---

## Limitations

- Autopsy is an examination tool, not an acquisition tool.
- It is not a memory-analysis platform; use [[Volatility-3-Tool]] for memory.
- Carving quality depends on fragmentation and storage media behavior.
- Encrypted content is inaccessible without keys.
- Some artifacts depend on version-specific ingest modules.
- Graphical workflows are harder to automate than command-line tools.
- Results must be cross-checked with independent tools such as [[The-Sleuth-Kit]].

---

## Related notes

- [[The-Sleuth-Kit]] — the command-line foundation used by Autopsy.
- [[FTK-Imager]] — an imaging tool often used before Autopsy analysis.
- [[PhotoRec]] — a carving tool that can complement Autopsy carving.
- [[Volatility-3-Tool]] — for memory images, which Autopsy does not analyze.
- [[File-Carving]] — concepts behind signature-based recovery.
- [[Timeline-Reconstruction]] — methods used with Autopsy timelines.
- [[Evidence-Integrity]] — rules that govern working-copy analysis.

For topics outside this domain, use path text: `04-Disk-Forensics/`, `05-File-System-Analysis/`, `07-Network-Forensics/`, `08-Log-Analysis/`.

---

## References

- [Autopsy Digital Forensics Platform](https://www.autopsy.com/) — Autopsy Project. Accessed 2026-11-27.
- [Autopsy Source Repository](https://github.com/sleuthkit/autopsy) — Autopsy Project. Accessed 2026-11-27.
- [The Sleuth Kit](https://www.sleuthkit.org/) — Brian Carrier and Sleuth Kit Contributors. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
