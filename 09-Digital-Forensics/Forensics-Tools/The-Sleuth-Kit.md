---
title: The Sleuth Kit
aliases:
  - TSK
  - Sleuth Kit
tags:
  - digital-forensics
  - forensics-tools
  - disk-forensics
  - command-line
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Disk and File System Tools
difficulty: advanced
---

# The Sleuth Kit

> [!info]+ Key idea
>
> The Sleuth Kit is a collection of open-source command-line tools and C libraries that read disk images layer by layer, from partition tables to file metadata and file content. It is the engine behind [[Autopsy]] and a reference implementation for reproducible disk forensics.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. All example outputs are labeled illustrative. Code validation is NOT_TESTED because commands were not executed during writing.

> [!warning]+ Authorized use only
>
> Analyze only images you are authorized to examine. Run all commands against a verified working copy. Keep the original evidence read-only and record the tool name, version, and command line used.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

The Sleuth Kit, often shortened to TSK, is a library and a set of command-line programs for forensic analysis of disk images. Brian Carrier started the project, and it remains open source and actively maintained. The current major line is 4.x.

TSK does not image disks. It reads images that were created by an imaging tool. It understands partition tables and many file systems, and it exposes the structures inside them as command output. Because it is command-line driven, it is easy to script and easy to audit.

### Purpose and why it exists

Graphical tools hide complexity. That is useful for speed but risky when an investigator needs to know exactly how a result was produced. TSK exists to expose each analysis step as a separate command with documented behavior.

Typical uses include:

- Listing partitions in an image.
- Showing file-system layout and parameters.
- Listing allocated and deleted directory entries.
- Reading metadata records for a file.
- Extracting file content by inode or address.
- Extracting unallocated space for carving.
- Building body files and timelines.

### Importance in cybersecurity

TSK is important because other tools depend on it. [[Autopsy]] uses TSK libraries for low-level access. Many forensic scripts call TSK tools. Learning TSK gives an investigator the ability to verify what a graphical tool reports.

### Supported operating systems

TSK tools run on Linux, macOS, and Windows. The source builds with standard C toolchains. Many distributions package it, so installation is usually simple. Windows users can use packaged binaries or build with supported toolchains.

### Supported evidence formats

| Input | Support | Notes |
|---|---|---|
| Raw image (DD) | Yes | Native format |
| E01 Expert Witness Format | Yes | Through libewf support |
| AFF4 | Yes in current builds | Through libaff4 support |
| Device files | Yes | Use only with write protection |
| Logical directories | Partial | Some tools accept file sets |

File-system support includes FAT, exFAT, NTFS, ext2, ext3, ext4, HFS, HFS+, ISO 9660, and UFS among others. Support varies by version.

### Current status and licensing

TSK is maintained and is not a historical tool. It is distributed under an open-source license. The official site and repository are the authoritative sources for version and feature information.

### Key terminology

- Image file: a file that contains a copy of storage media.
- Volume system: the partition table and partitions on a disk.
- File system: the structure that organizes files on a volume.
- Inode: a metadata record in Unix-like file systems.
- Master File Table record: the equivalent metadata record in NTFS.
- Allocation status: whether a file or block is marked in use.
- Slack space: unused bytes in an allocated unit.
- Unallocated space: space not assigned to any file.
- Body file: a text format that lists metadata for timeline construction.

---

## 2. Technical internals: architecture and data structures

### Layered model

TSK is built around four layers. Each layer has a matching set of tools and library functions. The model mirrors how an operating system accesses storage.

```mermaid
flowchart TD
  A["Disk image"] --> B["Volume system layer - mmls"]
  B --> C["File system layer - fsstat and fls"]
  C --> D["Metadata layer - istat"]
  D --> E["Content layer - icat and blkls"]
  E --> F["Derived output - body files and carved files"]
```

The diagram maps each layer to representative commands. `mmls` reads partition tables. `fsstat` reports file-system parameters and `fls` lists directory entries. `istat` displays metadata. `icat` and `blkls` read file and block content. Derived output such as body files is not evidence itself. It is analytical output.

### Volume system layer

The volume layer interprets partition tables such as Master Boot Record and GUID Partition Table. The `mmls` tool prints slot numbers, start and end offsets, lengths, and partition descriptions. Offsets are in sectors unless a different unit is requested.

### File-system layer

The file-system layer interprets superblocks, boot sectors, allocation tables, and directories. `fsstat` prints volume parameters. `fls` lists directory contents and can include deleted entries. Deleted entries are shown with a marker, commonly an asterisk, when the metadata still exists.

### Metadata layer

The metadata layer reads the record that describes a file. `istat` prints timestamps, size, ownership, and block pointers. The layout differs between NTFS and ext file systems, but the concept is the same.

### Content layer

The content layer reads raw bytes. `icat` extracts the content of a file by its metadata address. `blkls` extracts unallocated blocks or all blocks. This is the input that carving tools consume.

### Data structures and outputs

TSK produces several structured outputs:

- Human-readable tables on standard output.
- Body files with pipe-delimited metadata records.
- Extracted files written to a directory chosen by the examiner.
- Hex and string views through companion utilities.

An investigator must keep these outputs separate from the image. Re-running a command should reproduce the same output from the same image.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

TSK exposes partition boundaries, file-system type, directory entries, metadata records, file content, and unallocated blocks. A listing that marks an entry as deleted is an observation about allocation status. It is not proof of user action.

### Recovery mechanisms

Recovery happens through metadata or through carving. TSK supports metadata recovery when a directory entry or metadata record survives. It supports carving indirectly by exporting unallocated blocks that a tool such as [[Foremost]] or [[Scalpel]] can scan.

### Supported conclusions

Reasonable conclusions from TSK output include:

- The image contains a partition of a given type at a given offset.
- A file with a given name and metadata address existed in the file system.
- A directory entry is marked as unallocated.
- File content at a metadata address has a given hash.

### Unsupported conclusions

TSK output alone does not establish:

- Who created or deleted a file.
- The exact wall-clock time of a human action.
- That a deleted file can be fully recovered.
- That a byte pattern is malicious.

### Alternative explanations and reliability

A deleted entry can result from normal application behavior. Timestamps can be changed by tools or affected by clock drift. Carving from solid-state media is unreliable after TRIM. State alternatives explicitly and separate observation from interpretation.

### Correlation

TSK results strengthen when compared with [[Autopsy]] results and with log sources in `08-Log-Analysis/`. Because TSK and Autopsy share a code base, agreement between them is expected and is not fully independent verification. Cross-check with a different tool family when the finding is important.

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

On Debian or Ubuntu the package is commonly installed with the package manager. On other systems build from source.

```bash
# Purpose: install TSK on a Debian-based system.
# Install: apt is the standard package manager.
# Syntax: sudo apt install sleuthkit
# Privileges: administrative rights are required for installation.
sudo apt install sleuthkit

# Purpose: print version information for the case record.
tsk_version=$(dpkg-query -W -f='${Version}' sleuthkit 2>/dev/null)
printf 'sleuthkit version: %s\n' "$tsk_version"
```

The first command installs the tool set. The second reads the installed package version for documentation. Adjust the command for non-Debian systems. Record the version in the examination notes.

### Interface

TSK has no graphical interface. Each tool reads arguments and writes text to standard output. This design supports piping and scripting. An examiner typically runs commands in a terminal and redirects output to a case directory.

### Command-line options and important commands

| Command | Purpose | Common options |
|---|---|---|
| `img_stat` | Show image file details | `-t` type |
| `mmls` | List partitions | `-t` type, `-o` offset |
| `fsstat` | Show file-system parameters | `-o` offset, `-f` type |
| `fls` | List directory entries | `-r` recursive, `-d` deleted only, `-p` full paths, `-o` offset |
| `istat` | Show metadata details | `-o` offset, volume address |
| `icat` | Extract file content | `-o` offset, metadata address |
| `blkls` | Extract block content | `-o` offset, `-s` start block, `-e` end block |
| `tsk_gettimes` | Produce timeline data | `-o` offset |

Options vary between releases. Always confirm with the installed version's manual page.

### Practical example: listing partitions and files

Objective: identify partitions in an image and list deleted files in a partition.

Prerequisites: a verified raw image, TSK installed, and a writable output directory.

```bash
# Purpose: list partitions in the raw image.
# Syntax: mmls <image>
# Output helper: -t identifies the volume system type.
mmls /evidence/working_copy.raw

# Purpose: list all entries recursively including deleted ones.
# Syntax: fls -r -p -o <sector offset> <image>
# The offset comes from the mmls start sector of the partition.
fls -r -p -o 2048 /evidence/working_copy.raw > /cases/case001/fls_full.txt
```

The first command identifies the partition table. The second lists entries recursively with full paths and writes them to a file. The offset is the partition start sector reported by `mmls`. Using the wrong offset is a common cause of empty output.

#### Example input

`working_copy.raw` containing a GUID Partition Table with an EFI system partition starting at sector 2048.

#### Expected output (illustrative, NOT_TESTED)

```text
DOS Partition Table Format
Sector Size: 512
Slot  Start        End          Length       Description
00:  0000000000    0000002047   0000002048   Unallocated
01:  0000002048    0000020480   0000018433   EFI System
02:  *0000020481   0002000000   0001979520   NTFS
```

Here the asterisk marks the active partition. The values are illustrative. Do not treat them as captured evidence.

#### Output interpretation

Observation: `mmls` reported three slots and one active NTFS partition. Interpretation: the image contains a GPT with a Windows-style layout. Unsupported conclusion: the image came from a specific machine. Hardware identity requires other evidence.

#### Common errors

- "Cannot open image": the path is wrong or read permission is missing.
- Empty `fls` output: the offset does not point to the start of the file system.
- "Unsupported file system": the file system is not compiled into this build.
- Garbled names: encoding mismatch; record the encoding used.

#### Troubleshooting

Recheck the offset with `mmls`. Confirm the image hash before and after the run. Try `fsstat` on the same offset to verify that TSK recognizes the file system. Record each attempt in the examination log.

---

## 5. Advanced usage: automation, correlation, and limits

### Body files and timelines

TSK can produce body files that feed timeline tools. A body file contains pipe-delimited records with metadata and timestamps. Timeline reconstruction is covered in `05-File-System-Analysis/`. Scripts can call `fls` and `istat` across many images and merge the results.

### Bulk processing

For many images, a shell loop can run the same command set on each image and store output in separate directories. Each run should record the image hash, tool version, and command. Parallelism should be limited to avoid overwhelming storage.

### Cross-source correlation

TSK file listings can be compared with registry artifacts, event logs, and network captures. A path found in memory strings can be checked against `fls` output. A carved file hash can be compared with hashes from [[bulk_extractor]].

### Encrypted evidence and anti-forensics

TSK sees encrypted containers as opaque files. It can show metadata such as size and timestamps but not plaintext. Anti-forensic indicators include wiped metadata records and inconsistent allocation states. Treat these as leads and state uncertainty.

### Emerging techniques

TSK continues to add file-system support. New plugin and module ecosystems extend carving and artifact parsing. Before relying on a new feature, test it against a synthetic image with known content.

---

## Evidence-integrity considerations

- Run commands on verified working copies only.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Keep image, working copy, derived listings, and carved files in separate directories.
- Redirect output to a case directory and never into the evidence directory.
- A matching hash supports integrity but does not prove authenticity.
- Distinguish observation, interpretation, and assumption in every conclusion.
- Do not claim that timestamps prove a person's actions without timezone and clock-drift analysis.

---

## Limitations

- Command-line output requires practice to interpret.
- File-system support varies by build and version.
- Deleted-file recovery depends on surviving metadata.
- TSK does not acquire images or analyze memory.
- Graphical review is better handled in [[Autopsy]].
- Carving quality depends on fragmentation and storage technology.

---

## Tool selection and comparative context

Choosing a disk-analysis tool depends on the question, the evidence format, and the need for reproducibility. The Sleuth Kit occupies a specific place in the toolchain. It is best when an examiner needs transparent, scriptable access to file-system structures. It is less convenient when a large case requires visual review of thousands of artifacts.

| Need | Better fit | Reason |
|---|---|---|
| Transparent, scriptable structure access | The Sleuth Kit | One command per analysis layer |
| Visual review and ingest modules | [[Autopsy]] | Graphical case management built on TSK |
| Creating images | [[FTK-Imager]] | TSK does not acquire images |
| Signature-based recovery | [[Scalpel]] or [[PhotoRec]] | TSK exports blocks but is not a dedicated carver |
| Commercial validated suite | [[EnCase-Forensic]] or [[X-Ways-Forensics]] | Vendor support and integrated reporting |

A common mistake is to treat agreement between TSK and Autopsy as independent verification. The two share the same underlying libraries, so they can reproduce the same parsing error. For an important finding, cross-check with a tool from a different code family, such as [[X-Ways-Forensics]], and then confirm at the byte level.

Licensing is not a barrier for TSK. It is open source, so it can be deployed widely and audited. The cost is a steeper learning curve. New users should learn `mmls`, `fsstat`, `fls`, `istat`, and `icat` in that order, because each command builds on the previous one's output.

Another selection factor is evidence format. TSK reads raw images natively and reads E01 through library support. If the laboratory's images are stored in a less common container, confirm support before planning the workflow. Converting a copy is acceptable, but the conversion must be documented and the original preserved.

---

## Additional worked example: extracting a deleted file by metadata address

Objective: recover the content of a deleted file whose metadata address was found in `fls` output.

Prerequisites: a verified working-copy image, TSK installed, an identified partition offset, and an output directory outside the evidence store.

The `fls` listing marks deleted entries with a status character. An entry line contains a file type, a metadata address, and a path. The metadata address is the key to extraction. The `icat` command reads content by that address even when the directory entry is no longer active.

```bash
# Purpose: find deleted files in a partition and save the listing.
fls -r -d -p -o 2048 /evidence/working_copy.raw > /cases/case001/deleted.txt

# Purpose: show metadata for a candidate address from the listing.
istat -o 2048 /evidence/working_copy.raw 128-128-3

# Purpose: extract the content by metadata address.
icat -o 2048 /evidence/working_copy.raw 128-128-3 > /cases/case001/recovered_128.bin

# Purpose: hash the recovered content as derived evidence.
sha256sum /cases/case001/recovered_128.bin
```

The first command lists only deleted entries. The second displays metadata for one address. The third extracts content. The fourth records a hash of the derived output. The address format shown is illustrative of one file-system convention; confirm the address syntax produced by the installed version.

#### Example input

A working-copy image with an NTFS partition starting at sector 2048 and a deleted text file whose metadata address appears in `deleted.txt`.

#### Expected output (illustrative, NOT_TESTED)

```text
d/d 128-128-3:  notes.txt
Type: regular file
Size: 4096 bytes
```

The values are placeholders. Do not report them as captured evidence.

#### Output interpretation

Observation: a deleted entry was listed, metadata was displayed, and content was extracted. Interpretation: the metadata record survived and content was readable. Unsupported conclusion: the file was deleted by a person at the displayed time. Timestamps reflect file-system events and can be altered.

#### Error handling and limitations

If `icat` produces an empty file, the data blocks may have been reused. If `istat` fails, the metadata record may be damaged. A carved file from [[Scalpel]] may still exist even when metadata recovery fails. Record each attempt and its result in the examination log.

---

## Reporting and documentation checklist

For every TSK examination, record the following in the case notes.

- The image path, size, and hash algorithm and value.
- The tool version and the exact command line for each operation.
- The partition table type and the offset used for each file-system command.
- The file-system type reported by `fsstat`.
- The status of every recovered item, including whether it was allocated or deleted.
- The output path and hash of every extracted file.
- Any command that failed and the reason recorded at the time.
- Which findings were cross-checked with a different tool family.
- Which conclusions are observations and which are interpretations.
- Alternative explanations for deleted entries and timestamp anomalies.

This checklist keeps the examination reproducible. A reader of the report should be able to repeat each command on the same image and obtain the same result.

---

## Related notes

- [[Autopsy]] — graphical front end built on TSK.
- [[Foremost]] — carving tool that can consume TSK block output.
- [[Scalpel]] — another carving tool for unallocated space.
- [[File-Carving]] — concepts behind signature-based recovery.
- [[NTFS-Master-File-Table]] — structure behind NTFS metadata analysis.
- [[Evidence-Integrity]] — governing principles for working-copy analysis.

For topics outside this domain, use path text: `04-Disk-Forensics/`, `05-File-System-Analysis/`, `08-Log-Analysis/`.

---

## References

- [The Sleuth Kit](https://www.sleuthkit.org/) — Brian Carrier and Sleuth Kit Contributors. Accessed 2026-11-27.
- [The Sleuth Kit Source Repository](https://github.com/sleuthkit/sleuthkit) — Sleuth Kit Contributors. Accessed 2026-11-27.
- [Autopsy Digital Forensics Platform](https://www.autopsy.com/) — Autopsy Project. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
