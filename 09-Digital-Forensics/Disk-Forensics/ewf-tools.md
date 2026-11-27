---
title: ewf-tools
aliases:
  - ewfacquire
  - ewfverify
  - ewfinfo
  - libewf Tools
tags:
  - digital-forensics
  - disk-forensics
  - forensics-tools
  - acquisition
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Disk Imaging Tools
difficulty: intermediate
---

# ewf-tools

> [!info]+ Key idea
>
> The ewf-tools suite from libewf creates, inspects, and verifies E01 images from the command line. `ewfacquire` writes the image, `ewfinfo` reports its metadata and stored hashes, and `ewfverify` recomputes digests and checks block integrity.

This note covers the three tools used in a typical EWF workflow. Command names, options, default values, and example output were checked against the official manual pages dated June 2026. Output shown here is illustrative unless it is quoted directly from those manuals, and all code is labelled `NOT_TESTED` because nothing was executed while writing. Use these tools only on authorized laboratory disks or evidence for which acquisition permission exists.

> [!warning]+ Read-only handling of evidence
>
> `ewfinfo` and `ewfverify` read an existing image. `ewfacquire` reads a source device or raw image and writes a new EWF set to a different destination. Never acquire onto the source. Connect physical evidence through a write blocker. Work from a verified image, not the original.

---

## 1. Fundamentals: Definition, Purpose, and Terminology

### 1.1 What libewf and ewf-tools are

libewf is a library for accessing the Expert Witness Compression Format (EWF). The project repository describes its status as experimental and its license as LGPL-3.0-or-later. That status label is important. A tool can be widely used and still be labelled experimental by its maintainers. An examiner must validate the installed version locally before relying on it.

The repository lists several command-line tools. This note focuses on `ewfacquire`, which writes storage media data to EWF files, `ewfinfo`, which shows metadata in EWF files, and `ewfverify`, which verifies storage media data in EWF files. Related tools include `ewfacquirestream`, `ewfexport`, `ewfmount`, and `ewfrecover`. They are mentioned where relevant but not covered in depth.

### 1.2 Why the three-tool workflow exists

An acquisition is not complete when a file appears on disk. The examiner must show what the file contains, that the bytes match the source, and that the image has not changed since. Three separate questions produce three separate tools. `ewfacquire` answers how the image was made. `ewfinfo` answers what the container records. `ewfverify` answers whether the data still matches the stored digest and block checks.

Separation is a forensic strength. A single program that acquires and verifies could hide a mistake. Independent commands with different purposes let the examiner document each step. The digest computed at acquisition and the digest recomputed at verification should agree. See [[Cryptographic-Hashing]] and [[Hash-Verification]] for the theory.

### 1.3 EWF formats supported

The libewf repository states that read and write support exists for SMART `.s01` (EWF-S01) and EnCase `.E01` (EWF-E01) and `.Ex01` (EWF2-Ex01). It states that `.Ex01` bzip2 compression and encryption are not supported, and that Logical Evidence File formats `.L01` and `.Lx01` are read-only supported. The `ewfacquire` manual lists output format choices: `ewf`, `smart`, `ftk`, `encase1` through `encase5`, `encase6` as the default, `encase7`, `encase7-v2`, `linen5`, `linen6`, `linen7`, and `ewfx`.

The variety reflects the history of the format. EnCase implementations changed over time. A modern acquisition usually targets `encase6`, the default, because it permits segment files larger than two gibibytes. Older readers may require `encase5`. The examiner records the chosen format because it affects compatibility and segment limits. [[E01-Expert-Witness-Format]] describes the container concepts.

### 1.4 Compression concepts

The manual gives the compression option as a level or as `method:level`. The only documented method is `deflate`. Levels are `none`, which is the default, `empty-block`, `fast`, and `best`. Empty-block compression detects blocks of sectors containing entirely the same byte data and compresses them using the default compression level.

This matters in practice. A mostly empty disk has long runs of identical bytes and shrinks dramatically with empty-block compression. An encrypted or already-compressed disk barely shrinks. The compression setting changes the file size, not the decoded bytes. The examiner records the setting because it appears in the image metadata and in the acquisition record.

### 1.5 Segmentation

`ewfacquire` writes segment files. The `-S` option sets segment size in bytes. The documented default is 1.4 GiB, the minimum is 1.0 MiB, and the maximum is 7.9 EiB for `encase6` and later formats and 1.9 GiB for other formats. The first segment uses `.E01`, followed by `.E02`, `.E03`, and so on. The manual states that `encase6` and later allow segments greater than 2 GiB, which avoids a limitation in older formats.

All segments form one logical image. A missing segment makes the set incomplete, even if the first file opens. Record every segment name and size. Verify the set as a whole with `ewfverify`.

### 1.6 Digests

`ewfacquire` always calculates MD5. The `-d` option adds `sha1` or `sha256`. The manual says additional digest types besides MD5. The log file written with `-l` records acquisition errors and the digest. `ewfverify` by default calculates the digest types stored in the EWF segment files, or MD5 if none are stored; the `-d` option overrides that choice with `md5`, `sha1`, or `sha256`.

A stored digest is convenient but not independent. It sits inside the same container as the data. A separate manifest written at acquisition is stronger. A match supports integrity of the bytes. It does not prove authenticity or correct device selection.

### 1.7 Status statement

Verifier note. The manual pages were fetched from the official repository and are dated June 2026. The repository README labels the project experimental. Installation package names and version strings must be confirmed on the target system. Nothing in this note should be read as a claim that a specific distribution ships a specific version.

---

## 2. Technical Internals: Architecture, Options, and Processing

### 2.1 Workflow architecture

The three tools operate on different stages. The source is read once. The acquired image is a derived object. Metadata and verification results are further derived records.

```mermaid
flowchart TD
  A["Source device or raw image"] --> B["ewfacquire with options"]
  B --> C["EWF segment set E01 E02"]
  B --> D["Acquisition log with digest"]
  C --> E["ewfinfo for metadata"]
  C --> F["ewfverify for integrity"]
  D --> G["Case record"]
  E --> G
  F --> G
  G --> H["Working copy for analysis"]
```

The diagram shows that analysis starts only after verification. The working copy is a separate object from the original evidence and the forensic image. [[Original-vs-Forensic-Image-vs-Working-Copy]] explains the distinction.

### 2.2 Acquisition internals

`ewfacquire` reads from a file or device until it encounters a read error. It then retries the number of times set with `-r`, which defaults to 2. If it still cannot read, it can zero the remainder of the sectors defined as error granularity with `-w`. The manual states that this mimics EnCase-like behavior. The `-g` option sets error granularity in sectors. The `-b` option sets sectors read per chunk and defaults to 64. The `-P` option overrides bytes per sector, which defaults to 512.

These options affect how read failures are represented. A zeroed range is placeholder data, not recovered evidence. The error information is recorded in the image and can be shown with `ewfinfo -e`. An examiner must read that output before making any claim about a sector range.

### 2.3 Threading and buffers

The `-j` option sets the number of concurrent processing jobs. Zero means single-threaded mode. The documented default is 4 when multi-threaded mode is supported. The `-p` option sets the process buffer size and defaults to the chunk size. The `-x` option uses data chunk functions instead of buffered read and write functions.

More jobs can increase throughput but can also expose unstable source hardware. If a disk produces read errors under load, the examiner records the setting and considers a slower reacquisition. Speed is not a measure of forensic quality.

### 2.4 Metadata input

In attended mode, which is the default, `ewfacquire` asks for the information it needs. The manual example shows prompts for image path and filename without extension, case number, description, evidence number, examiner name, notes, media type, media characteristics, EWF file format, compression method, compression level, start offset, number of bytes to acquire, segment size, bytes per sector, sectors per chunk, error granularity, retries, and zero-on-error behavior.

Equivalent command-line options exist for most fields: `-C` case number, `-D` description, `-E` evidence number, `-e` examiner name, `-N` notes, `-m` media type, `-M` media flags, `-o` offset, `-B` number of bytes, `-f` format, `-c` compression, `-t` target, and `-S` segment size. The `-u` option selects unattended mode and disables user interaction.

Metadata is self-reported. A case number typed at a prompt does not prove who typed it. The chain-of-custody record is authoritative for identity and authorization.

### 2.5 Special acquisition modes

The `-m` option selects media type from `fixed`, `removable`, `optical`, and `memory`. The `-M` option selects media flags `logical` or `physical`, with `physical` as the default. The `-T` option supplies a table of contents file in CUE format for optical disc raw images. The `-s` option swaps byte pairs, which the manual describes as conversion between big and little endian. The `-o` option starts acquisition at an offset and `-B` limits the number of bytes acquired. The `-2` option names a secondary target. The `-R` option resumes acquisition at a safe point.

Each of these changes what the image represents. An offset acquisition is not a full disk image. A logical acquisition may omit unused space. A report must state the mode. [[Logical-Acquisition]] and [[Bitstream-Acquisition]] cover the consequences.

### 2.6 ewfverify internals

`ewfverify` reads the EWF set and recomputes digests over the decoded bytes. It also checks the data against the stored block information. The `-f` option chooses input format: `raw`, the default, or `files`, which is restricted to logical volume files. The `-l` option writes verification errors and the digest to a log. The `-p` option sets the process buffer size, documented as 32768 by default. The `-w` option zeroes sectors on checksum error. The `-q` option shows minimal status information, and `-v` enables verbose output to standard error.

The tool prints a success line when verification completes without error. The manual example ends with `ewfverify: SUCCESS`. A failure line or a non-zero exit condition requires reading the log. A checksum failure localizes a problem to a block; it does not by itself explain the cause.

### 2.7 ewfinfo internals

`ewfinfo` decodes the container and reports its fields. The `-i` option limits output to acquisition information, `-m` to media information, and `-e` to read error information. The `-f` option selects `text` output, the default, or `dfxml`. The `-B` option writes logical file information as a bodyfile, and `-H` shows the logical files hierarchy. The `-F` option shows information about a specific file entry path. The `-d` option sets date format: `ctime`, the default, `dm`, `md`, or `iso8601`. The `-s` option sets the path separator.

The manual example groups output into four sections: acquiry information, EWF information, media information, and digest hash information. Fields include case number, description, examiner name, evidence number, notes, acquisition date, system date, operating system used, software version used, file format, sectors per chunk, error granularity, compression method, compression level, set identifier, media type, whether the media is physical, bytes per sector, number of sectors, media size, and stored digests.

### 2.8 Installation

Package names vary by distribution. On Debian-based systems, the tools are commonly provided by a package whose name includes `libewf`. Confirm the exact package with the local package manager before installing.

```bash
# Discover the available package name on the local system.
apt-cache search libewf

# Example install after confirming the name on that system.
sudo apt-get install libewf-tools

# Confirm tool availability and version.
ewfacquire -V
ewfverify -V
ewfinfo -V
```

Explanation. The first command searches package metadata. The second is a typical install form and is not a verified instruction for every release. The three version commands use the documented `-V` option. Record the printed version in the case notes.

---

## 3. Forensic Analysis: Observation, Interpretation, and Limits

### 3.1 Keeping the layers separate

> [!note]+ Observation and interpretation
>
> Observation: `ewfverify` printed a stored MD5 and a calculated MD5 with the same value and ended with SUCCESS. Interpretation: the decoded bytes match the stored digest at the time of verification. Unsupported conclusion: the image was collected correctly or the source was authentic. Those claims need independent records.

### 3.2 What each tool contributes

`ewfinfo` contributes descriptive observations about the container. `ewfverify` contributes an integrity observation about the decoded bytes. `ewfacquire` contributes the acquisition record. None of them establishes who acted or why. A report should attribute each observation to the tool that produced it.

### 3.3 Reading metadata critically

Acquisition date and system date are recorded values. They depend on the clock of the acquiring machine. An incorrect timezone or clock drift can shift them. See [[Timezones]] and [[Clock-Synchronization]]. The software version field identifies the tool that wrote the image. Compare it with the version recorded in the acquisition log. A mismatch is a lead to investigate, not proof of tampering.

The set identifier is a value reported by `ewfinfo`. It can help distinguish image sets. It is not a cryptographic guarantee of origin. The password field in the manual example shows `N/A`. A password field does not mean the image was protected.

### 3.4 Reading verification output

A matching digest supports the statement that the decoded bytes still match the value stored at acquisition. A mismatch supports the statement that something differs. Alternative explanations include storage decay, an incomplete segment set, a wrong input format, a partial copy, or deliberate change. The examiner does not select one without further evidence.

When `-f files` is used, verification applies to logical file data rather than raw storage media data. The manual example shows a single file entry with a stored and calculated digest. A success in that mode is not a verification of the whole disk. State the mode in the report.

### 3.5 Error information

`ewfinfo -e` shows read error information recorded during acquisition. If errors exist, the examiner lists the affected ranges and states that content for those ranges is not supported. A zeroed range is a placeholder created by the acquisition tool, not recovered content. An alternative explanation is a genuine all-zero region, so the error record must be consulted.

### 3.6 Correlation

The EWF metadata can be compared with the acquisition log, the evidence identifier record, and later analysis results. [[Disk-Image-Verification]] gives the broader verification procedure. [[Digital-Evidence-Integrity-CoC]] explains how the integrity record fits into custody. Correlation is strongest when independent tools agree.

---

## 4. Practical Implementation: An Authorized Lab Workflow

### 4.1 Objective

Acquire a disposable lab disk to a segmented E01 set, inspect its metadata, verify its integrity, and write an independent manifest. Use a source disk with no valuable data and a destination on a separate physical disk.

### 4.2 Prerequisites

libewf tools installed, a known source device, root privileges for device access, sufficient destination space, and written authorization. Confirm the source with `lsblk` before acquisition and record its model and serial. Attach physical evidence through a write blocker.

### 4.3 Acquisition command

The command below is illustrative. Values such as device name, case number, and path are examples and must be replaced.

```bash
# Illustrative only. NOT_TESTED. Replace example values.
sudo ewfacquire \
  -C "LAB-2026-014" \
  -D "Disposable training disk" \
  -E "EVD-014" \
  -e "Lab Student" \
  -N "Authorized lab acquisition" \
  -m removable \
  -M physical \
  -f encase6 \
  -c deflate:empty-block \
  -d sha256 \
  -S 1000000000 \
  -l /case/log/acquire.log \
  /dev/sdX
```

Explanation of purpose and options. `-C`, `-D`, `-E`, `-e`, and `-N` set case metadata. `-m removable` and `-M physical` describe the media. `-f encase6` selects the modern EnCase variant and allows larger segments. `-c deflate:empty-block` turns on empty-block compression. `-d sha256` adds SHA-256 alongside the default MD5. `-S` sets the segment size in bytes. `-l` writes errors and the digest to a log. The final argument is the source device.

Privileges. Device access normally requires root. The destination directory must already exist and be writable by the acquiring process. The source must not be mounted read-write.

Expected output. In attended mode the tool prints detected device information, asks for missing fields, displays the values it will use, then reports progress and completion. It prints a calculated MD5 at the end when not quiet. Actual wording depends on the version.

Interpretation. Progress percentages describe bytes read, not correctness. The digest is the acquisition-time reference. Compare it with the verification result.

Limitations. An offset or byte limit changes the scope. Do not call a partial acquisition a full disk image. The `-w` option was not used because placeholder bytes require explicit justification.

### 4.4 Inspecting metadata

```bash
# Show all metadata in human-readable form.
ewfinfo -d iso8601 /case/image.E01

# Show only acquisition information.
ewfinfo -i /case/image.E01

# Show only read error information.
ewfinfo -e /case/image.E01
```

Explanation. The first command uses ISO 8601 dates, which reduce ambiguity in reports. The second limits output to fields entered at acquisition. The third reports read errors. All three are read operations on the image.

Illustrative output shape, based on the manual example and not captured here:

```text
Acquiry information:
        Case number:            LAB-2026-014
        Examiner name:          Lab Student
        Acquiry date:           2026-11-27T10:00:12
EWF information:
        File format:            EnCase 6
        Sectors per chunk:      64
        Compression method:     deflate
Media information:
        Media size:             ...
Digest hash information:
        MD5:                    ...
        SHA256:                 ...
```

Interpretation. The lines show the categories to look for. A real report quotes the actual output and names the tool version.

### 4.5 Verification command

```bash
# Verify the whole EWF set. The first segment name represents the set.
ewfverify -d sha256 -l /case/log/verify.log /case/image.E01

# Quiet verification for repeat checks.
ewfverify -q /case/image.E01
```

Explanation. `-d sha256` requests SHA-256 calculation. `-l` writes verification errors and the digest to a log. The source argument is the first file of the segment set; the tool reads all segments. `-q` reduces output while still producing a result.

Illustrative output from the manual pattern:

```text
MD5 hash stored in file:        <stored value>
MD5 hash calculated over data:  <calculated value>
ewfverify: SUCCESS
```

Interpretation. SUCCESS supports integrity of the decoded bytes against the stored digest. It does not validate the acquisition method. If values differ, stop and investigate before analysis.

### 4.6 Independent manifest

```python
from __future__ import annotations

import hashlib
import json
from pathlib import Path

def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(1024 * 1024), b""):
            h.update(chunk)
    return h.hexdigest()

segments = sorted(Path("/case").glob("image.E*"))
record = {
    "evidence_id": "EVD-014",
    "segments": {p.name: sha256_file(p) for p in segments},
    "validation": "NOT_TESTED",
}
print(json.dumps(record, indent=2))
```

Objective. Hash every segment with an independent implementation and produce a JSON record.

Dependencies. Python 3 standard library only. The path pattern must match the actual segment names. Execution is `python3 manifest.py` with output redirected to the case directory.

Expected output. A JSON object mapping each segment name to a SHA-256 value. Interpretation: these hashes describe the container files, not the decoded evidence. Keep them separate from the digest reported by `ewfverify`.

Error handling. An empty segment list means the path pattern is wrong. A permission error means the case directory is not readable. Do not change evidence permissions to work around it.

Limitations. This script does not verify block checksums. That is the role of `ewfverify`.

### 4.7 Common errors and responses

| Symptom | Likely cause | Response |
|---|---|---|
| Permission denied on device | Missing root privileges | Use an authorized lab account and record the operator |
| Image set will not verify | Missing or renamed segment | Restore the full set with original names |
| Digest mismatch | Corruption, partial copy, or alteration | Stop, preserve logs, consider reacquisition |
| Read errors reported | Damaged media or unstable link | Record ranges, retry with lower load if authorized |
| Format rejected by other tool | Wrong EWF variant selected | Record the chosen format and use a compatible reader |

---

## 5. Advanced: Automation, Recovery, and Limits

### 5.1 Unattended acquisition

The `-u` option disables user interaction. Combine it with explicit metadata options so that no field falls back to a placeholder value. Log the full command line and capture standard error. A silent failure in unattended mode is possible, so always run `ewfverify` afterward.

Automation must keep device confirmation explicit. A script that selects a device by position can image the wrong disk. Use stable identifiers and verify them immediately before acquisition.

### 5.2 Resume and secondary targets

The `-R` option resumes acquisition at a safe point. Use it only with a clear record of the original attempt. A resumed image has a history that must be documented. The `-2` option writes a secondary target, which can be useful for a second copy. Treat each target as a separate derived object with its own hash.

### 5.3 Recovering damaged sets

The libewf repository lists `ewfrecover` as a special variant of `ewfexport` that creates a new set of EWF files from a corrupt set. This is a recovery operation on a derived image, not on original evidence. Preserve the corrupt set before attempting recovery. Record every step, because the output is a new object with its own integrity record.

### 5.4 Mounting and exporting

`ewfmount` mounts EWF files read-only through a FUSE layer. `ewfexport` exports storage media data to split raw format or a specific EWF version. Both are useful when an analysis tool does not read EWF directly. Export to a working directory, never over the original image. Hash the export and record the conversion.

### 5.5 Large-scale processing

For many images, use `-j` to control concurrency and `-b` to control chunk size. Record both. Plan segment size around the destination media and reader compatibility. A 1.4 GiB default is convenient for older media but creates many files on a large disk. `encase6` permits larger segments.

### 5.6 Cross-source correlation

The acquisition date reported by `ewfinfo` can anchor a timeline. It is not proof of when files were created. Compare it with endpoint logs, [[DNS-Logs]], and network capture times using a documented timezone. See [[Event-Correlation]]. State clock assumptions in the report.

### 5.7 Limits and cautions

- The project README labels libewf experimental. Validate locally before casework.
- `.Ex01` bzip2 compression and encryption are not supported according to the repository.
- Logical Evidence File formats are read-only supported.
- `ewfverify` confirms integrity against stored data. It does not authenticate the source.
- `ewfinfo` metadata is self-reported.
- Zeroed sectors on read error are placeholders, not evidence.
- Digest values describe decoded bytes or container files depending on the tool. Do not mix the two.

> [!important]+ Reporting rule
>
> Record tool names, versions, the full command lines, source identifier, segment names, digest types and values, verification result, read errors, and the mode used. Separate observation, interpretation, and assumption in every finding.

---

## References

- [ewfacquire(1) manual page](https://raw.githubusercontent.com/libyal/libewf/main/manuals/ewfacquire.1) — libewf project, Kees Mastwijk and Joachim Metz. Dated 2026-06-27. Accessed 2026-11-27.
- [ewfverify(1) manual page](https://raw.githubusercontent.com/libyal/libewf/main/manuals/ewfverify.1) — libewf project. Dated 2026-06-27. Accessed 2026-11-27.
- [ewfinfo(1) manual page](https://raw.githubusercontent.com/libyal/libewf/main/manuals/ewfinfo.1) — libewf project. Dated 2026-06-17. Accessed 2026-11-27.
- [libewf repository README](https://github.com/libyal/libewf) — Joachim Metz and contributors. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE 17-F-002-2.1 Best Practices for Computer Forensic Acquisitions](https://www.nist.gov/osac/standards-library/swgde-17-f-002-21) — SWGDE, OSAC Registry. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
