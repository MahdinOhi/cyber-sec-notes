---
title: File Carving Lab
aliases:
  - Signature-Based Carving Lab
tags:
  - digital-forensics
  - disk-forensics
  - lab
  - carving
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: disk-forensics
difficulty: intermediate
---

# File Carving Lab

> [!info]+ Key idea
>
> File carving recovers data by recognizing file headers and footers without using file-system metadata. It works on unallocated space, but it cannot restore original names, and it produces false positives that must be reviewed.

## Lab Title

File Carving Lab, Module 04 Lab 4. This lab carves synthetic files from a disposable image using signature-based tools and a small custom carver.


## Objective

The objective of this lab is to practice file carving on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. The learner needs basic command-line skills and a basic understanding of file headers. No programming experience beyond reading simple Python is required.

## Estimated Completion Time

90 to 120 minutes. This includes dataset creation, carving with two methods, review of results, and reporting.

## Learning Objectives

After finishing this lab, the learner can:

1. Explain how signature-based carving differs from metadata-based recovery.
2. Prepare a synthetic image with known planted files and deleted files.
3. Run PhotoRec against a working copy in read-only mode.
4. Interpret carved output and identify false positives.
5. Explain why carving cannot recover original file names or directory paths.
6. Build a minimal header-footer carver in Python.
7. Record limits and uncertainty in a carving report.


## Prerequisites

Basic storage concepts and partition structure. Read `[[Storage-Device-Fundamentals]]` and `[[MBR]]` before starting.

## Background Scenario

A training image contains several small files. Some files were deleted through normal file operations. The file-system metadata for those files is partially overwritten. The examiner must try to recover the file content without relying on directory entries. The result will be compared with the known originals to measure success and false positives.

> [!warning]+ Authorized environment only
>
> Carve only images you created or images you are authorized to examine. Write all carved output to a separate directory. Never write carved files back into the evidence image.

The scenario is fictional. All data is synthetic and generated inside the lab.

## Evidence Description

The evidence is a 64 MiB raw image with one partition. The image contains ten synthetic text files, two small PNG (Portable Network Graphics) images, and one PDF (Portable Document Format) file. Five of the text files are deleted before acquisition. The PNG files are deleted after being written. The PDF remains allocated.

The images are generated with ordinary tools. No real documents, photographs, or personal information are used.

## Evidence Identifiers

| Identifier | Example value (illustrative) | Purpose |
|---|---|---|
| Case number | `LAB-04-CAR-2026-001` | Groups records |
| Source image | `CARVE-SOURCE.dd` | Names the acquired image |
| Working copy | `CARVE-work.dd` | Names the carved copy |
| Output directory | `output/photorec` | Holds carved files |
| Known originals | `known/` | Holds the pre-deletion copies |
| Examiner | Learner initials | Records the operator |
| Carving time | Local time with timezone | Places the run in time |

Keep the `known/` directory outside the image. It is the ground truth for comparison and must not be planted on the evidence media.

## Authorization and Scope

The authorization covers the synthetic image and its derived copies. The examiner may read all bytes. The examiner may write carved files only to `output/`. The examiner may not modify the source image. The examiner may not carve other disks connected to the host.

The examination question is: which file contents can be recovered by signature carving, and how reliable is the result? The lab does not attribute files to a person or prove when deletion occurred.

## Required Software

- Linux host with `PhotoRec`, part of the TestDisk package.
- `dd`, `truncate`, `sha256sum`, and `find` from `coreutils` and `findutils`.
- `file` for file-type identification.
- `python3` for a minimal custom carver.
- A text editor.

Installation is through the distribution package manager. PhotoRec is open source and widely packaged.

## Tool Versions

```bash
photorec --version 2>/dev/null || photorec /? 2>&1 | head -n 5
file --version | head -n 1
python3 --version
```

Purpose: capture the tool versions used for carving. PhotoRec may not support a simple version flag; record the version shown in its banner or package metadata. Expected output is version information. Write it into `carve-record/tools.txt`. Version matters because carving signatures change between releases.

## Lab Architecture

The workflow separates known originals, evidence image, working copy, and carved output. The custom carver reads the working copy and writes only to its own output directory.

```mermaid
flowchart TD
  A["Create known synthetic files"] --> B["Build image and plant files"]
  B --> C["Delete selected files"]
  C --> D["Acquire source image"]
  D --> E["Create working copy"]
  E --> F["Carve with PhotoRec"]
  E --> G["Carve with custom Python carver"]
  F --> H["Compare with known originals"]
  G --> H
  H --> I["Report recovered, missing, and false positives"]
```

The two carving paths are independent. Running both lets the learner compare a mature tool with a simple implementation. Their differences illustrate why carving is heuristic rather than exact.

## Dataset Source

The dataset is generated by the learner. Create synthetic text files with repeated simple sentences. Create PNG images with a local image tool or a small Python script that writes a valid PNG. Create the PDF with a simple generator. No external data is needed.

For additional practice, a learner may use training images from Digital Corpora at `https://digitalcorpora.org/`, after reading the current license and terms on the official site. This lab does not require that source.

## Dataset Licensing Information

The generated files and image are original synthetic material. The learner may release them under CC0 1.0 Universal for this exercise. If a third-party training image is used, keep its own license and source record. Do not claim ownership of downloaded material and do not redistribute it without permission.

## Setup Instructions

1. Create `case-LAB-04-CAR-2026-001` with subdirectories `known`, `images`, `working`, `carve-record`, and `output`.
2. Create ten text files in `known/` with distinct content and names such as `synthetic-01.txt`.
3. Create two small PNG files and one PDF file in `known/` using local tools.
4. Create a 64 MiB loopback image and a file system inside it.
5. Mount the image read-write, copy the files into it, then delete five text files and both PNG files with the ordinary delete command.
6. Unmount the image.
7. Acquire a raw image of the loopback file into `images/CARVE-SOURCE.dd` using the method in [[Disk-Image-Creation-Lab]].
8. Copy the image into `working/CARVE-work.dd`.
9. Hash the source image and record the value.

> [!important]+ Synthetic content only
>
> Do not place real documents, photographs, or downloaded personal data in the test image. Deleted data often remains recoverable, so anything placed on the image should be safe to recover.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Confirm the exact device path before any imaging command. Never image the host disk.

## Evidence Preservation Instructions

Set `images/CARVE-SOURCE.dd` read-only. Perform carving only on `working/CARVE-work.dd`. PhotoRec writes recovered files to a chosen output directory and should never be pointed at the evidence image as its output.

Keep the `known/` directory on the host file system, not inside the image. Record its file hashes before planting so that recovered content can be compared by digest rather than by visual inspection.

Document that carving is a read operation on the input and a write operation on the output. Confirm the output directory is empty before each run, or use a new subdirectory, so results from different runs are not mixed.

## Step-by-Step Procedure

1. Confirm the source image hash is recorded and the file is read-only.
2. Start PhotoRec with the working copy as input.
3. Select the data partition if prompted. Choose the carving output directory under `output/photorec`.
4. Let PhotoRec complete and note the number of recovered files.
5. Identify recovered file types with `file`.
6. Compare digests of recovered files with digests of the known originals.
7. Run the custom Python carver on the same working copy with its own output directory.
8. Compare the two sets of results.
9. List recovered files, missing files, and false positives in `output/results.txt`.
10. Record tool versions and the exact command options used.

## Commands and Code

The commands below are illustrative and not executed for this document. Validation status: NOT_TESTED.

```bash
# Start PhotoRec in interactive mode on the working copy
sudo photorec /log /d output/photorec working/CARVE-work.dd
```

Purpose: run signature-based carving. `/log` writes a session log. `/d` sets the output directory. The final argument is the input image. Administrative privileges may be needed for block devices but are usually unnecessary for a file. Expected output is an interactive menu followed by a scan summary. A "No partition found" message means PhotoRec did not recognize a table; choose the whole image option. Always confirm the output path before starting the scan.

```bash
# Identify recovered files by content
find output/photorec -type f -print0 | xargs -0 file
```

Purpose: determine each recovered file's type from its content rather than its name. Expected output is one line per file with a detected type. A "data" result means the file type is unknown or the header is damaged.

```bash
# Compare recovered content with known originals by digest
sha256sum known/* output/photorec/*/* 2>/dev/null | sort
```

Purpose: list digests so matching content can be found. Expected output is digest lines sorted together. Matching digests identify recovered originals. Differences do not always mean failure; a recovered file may contain trailing data from the original cluster.

The custom carver below recognizes PNG and PDF signatures. It writes only to its own output directory.

```python
# Minimal header and footer carver for PNG and PDF. NOT_TESTED.
from pathlib import Path

source = Path("working/CARVE-work.dd")
outdir = Path("output/custom")
outdir.mkdir(parents=True, exist_ok=True)

PNG_START = b"\x89PNG\r\n\x1a\n"
PNG_END = b"IEND\xaeB`\x82"
PDF_START = b"%PDF-"
PDF_END = b"%%EOF"

data = source.read_bytes()
found = []

for signature, footer, extension in (
    (PNG_START, PNG_END, "png"),
    (PDF_START, PDF_END, "pdf"),
):
    position = 0
    count = 0
    while True:
        start = data.find(signature, position)
        if start == -1:
            break
        end = data.find(footer, start)
        if end == -1:
            break
        end += len(footer)
        payload = data[start:end]
        path = outdir / f"carved-{extension}-{count:03d}.{extension}"
        path.write_bytes(payload)
        found.append((path.name, len(payload)))
        count += 1
        position = end

for name, size in found:
    print(f"{name}: {size} bytes")
```

Objective: recover files by finding a start signature and the next matching footer. Dependencies: Python 3 standard library. Installation: system Python. Structure: the script reads the whole image into memory, loops over two signature pairs, writes each recovered span to a new file, and prints a summary. Key functions: `bytes.find` locates signatures; `write_bytes` stores output. Execution: run from the case directory on an image of modest size. Expected output: one line per carved file. Error handling: a missing footer is skipped, which is a limitation. Evidence integrity: input opens read-only through `read_bytes`, and output goes to a separate directory. Limitations: the script loads the entire image into memory, does not validate file structure, does not handle fragmentation, and stops a PNG at the first IEND chunk which may be followed by trailing data.

```bash
# Verify a carved PNG structurally
file output/custom/carved-png-000.png
```

Purpose: confirm the carved output is recognized as a PNG. Expected output includes the word PNG and image dimensions if the header is intact. If `file` reports data, the carver may have included a partial header or extra bytes.

## Expected Output

The learner should recover some deleted text and PNG content, the allocated PDF, and a number of false positives. Illustrative summary only, not captured output:

```text
Recovered files: 14
Text files matching known originals: 4 of 5 deleted
PNG files matching known originals: 1 of 2 deleted
PDF recovered: yes
False positives: 3
```

These numbers are examples. Real results depend on the file system, deletion pattern, and subsequent writes. Never report illustrative numbers as findings from a real case.

## Technical Explanation

File carving recovers content without file-system metadata. A carver scans raw bytes for known signatures. A signature is a byte pattern near the start of a file, often called a magic number or header. Some formats also have a footer that marks the end. A carver takes the bytes between a header and a footer as one recovered file.

Carving differs from metadata-based recovery. Metadata recovery follows directory entries and allocation records to the exact blocks of a file. It can restore names and paths. Carving cannot, because names live in metadata that carving deliberately ignores. A carved file gets a generated name and an uncertain origin.

Fragmented files defeat simple carving. If a file's blocks are not contiguous, the bytes between header and footer belong partly to other data. The carver produces a corrupted file with no warning. More advanced carvers try to validate internal structures or use file-system clues to assemble fragments.

False positives are common. A header can appear inside an unrelated file, inside slack space, or in random data. A carver may report a file that was never a real file. Review every carved result with a type-identification tool and, where possible, by opening the file in a safe viewer.

Unallocated space is the main carving target. It holds data from deleted files until the space is reused. On solid-state drives, TRIM (a command that tells the drive to discard unused blocks) may erase that data quickly. Carving success on magnetic media does not transfer to solid-state media.

Hash comparison is the cleanest way to measure a lab result. Because the learner knows the original files, a matching digest proves exact recovery. In real casework the original is unknown, so the examiner relies on structural validation and context instead.

## Evidence Interpretation

Observation: a recovered file's digest matches a known original. Interpretation: the exact content was recovered. Supported conclusion: signature carving can recover deleted content from this image. Unsupported conclusion: the file was deleted at a particular time or by a particular person.

Observation: a recovered text file contains extra bytes at the end. Interpretation: the carver included part of the next block, likely cluster slack or adjacent data. Record the file as partial. Do not treat it as an exact copy.

Observation: a carved PNG opens correctly. Interpretation: the header, footer, and internal structure survived. Alternative explanation: the file was never deleted and was recovered from allocated space. Check the file-system metadata separately if that distinction matters.

Observation: PhotoRec reports a file that `file` identifies as data. Interpretation: likely a false positive or a truncated file. Supported conclusion: the signature matched. Unsupported conclusion: a valid file existed at that offset.

Observation: the custom carver finds fewer files than PhotoRec. Interpretation: the simple signature set is narrower. This is expected and illustrates why mature tools maintain large signature libraries.

## Alternative Explanations

A matching digest can also occur if the known original was accidentally copied into the output directory. Verify that output directories are empty before each run and that known files live outside the image.

A missing deleted file does not prove that carving failed. The blocks may have been reused by the operating system after deletion. File-system journaling may have overwritten the content. The only honest statement is that the content was not recovered by this method from this image.

A carved file with a valid header may come from an older version of that file, not the most recent one. File editors often write a new copy and leave the old copy in unallocated space. Without metadata, the carver cannot say which version is newer.

A signature match inside a compressed or encrypted file is not evidence of a plaintext file. High-entropy data can contain accidental signatures. Structural validation reduces but does not remove this risk.

## Validation Procedure

1. Confirm the source image hash is unchanged after carving.
2. Confirm all carved output is outside `images/` and `working/`.
3. Confirm each carved file is identified by `file` and record the type.
4. Compare digests with the `known/` directory and record exact matches.
5. Mark each non-matching carved file as partial, false positive, or unknown.
6. Confirm the custom carver did not write into its input file.
7. Record the number of files found by each tool.
8. Have a second learner review at least three carved files and confirm the classification.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

Carving cannot recover file names, directory paths, or timestamps. It cannot guarantee completeness. It cannot reliably handle fragmented files with simple methods. It cannot prove when a file existed or who created it.

PhotoRec has a large signature set but still misses formats outside that set. The custom carver recognizes only two formats. Results from one tool should not be presented as the total set of recoverable data.

The lab uses a small image and synthetic files. Real disks are larger, fragmented, and heavily reused. Solid-state media with TRIM behaves differently from the loopback file used here.

Carving also depends on the signature set built into each tool. A format outside that set will not appear in the results even when its bytes are intact. An examiner should state which tool and signature version were used and should not describe an empty result as proof that no file of interest ever existed.


## Troubleshooting

If the device path is wrong, stop before running any imaging command. A short image usually means a read error; record it and acquire again into a new file. A hash mismatch invalidates the working copy.

## Cleanup Instructions

1. Keep carved output for review; it is analytical output, not evidence.
2. Delete the disposable working copy if instructed, or retain it for later labs.
3. Confirm the source image is read-only and unchanged.
4. Remove any temporary mount points created during setup.
5. Record the cleanup date and performer.
6. Do not place carved files into the case evidence directory.

## Review Questions

1. What information does carving lose compared with metadata-based recovery?
2. Why do false positives occur in carving?
3. What happens when a carved file is fragmented?
4. How can a digest comparison measure carving success in a lab?
5. Why does TRIM reduce carving success on solid-state drives?
6. Why should a carved file not be attributed to a person without other evidence?

## References

- [PhotoRec documentation](https://www.cgsecurity.org/wiki/PhotoRec) — CGSecurity. Accessed 2026-11-27.
- [TestDisk and PhotoRec manual](https://www.cgsecurity.org/testdisk_doc.pdf) — CGSecurity. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [The Sleuth Kit: File Carving](https://wiki.sleuthkit.org/index.php?title=File_Carving) — The Sleuth Kit community. Accessed 2026-11-27.
- [libmagic file command documentation](https://www.man7.org/linux/man-pages/man1/file.1.html) — Linux man-pages project. Accessed 2026-11-27.
