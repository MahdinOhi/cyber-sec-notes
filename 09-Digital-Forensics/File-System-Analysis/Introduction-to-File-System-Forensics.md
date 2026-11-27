---
title: Introduction to File System Forensics
aliases:
  - File System Forensics Overview
tags:
  - digital-forensics
  - file-system-analysis
  - concept
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: file-system-analysis
---

# Introduction to File System Forensics

> [!info]+ Key idea
>
> File system forensics studies how a storage device organizes, names, stores, and tracks data. The structures left behind let an examiner reconstruct files, paths, times, and changes long after ordinary tools report that a file is gone.

## Introduction

A file system is the method an operating system uses to organize data on a storage device. It provides names for data, records where bytes live, tracks which space is free, and enforces access rules. Without a file system, a disk is only a long sequence of blocks with no inherent meaning.

File system forensics is the examination of those organizing structures for evidence. It asks questions that ordinary file browsing cannot answer. What file existed at this path before it was deleted? When did a directory change? Which blocks held a file before a rewrite? Why does an entry exist in a journal but not in the live directory tree?

This note introduces the field and its relationship to the rest of the investigation. It explains the layers involved, the artifacts produced, and the limits of the conclusions. It connects to later notes such as [[File-System-Fundamentals]], [[Metadata-File-System]], [[File-Timestamps]], and [[Deleted-Files]].

> [!important]+ Evidence integrity rule
>
> Examine a verified working copy, never the original evidence. Preserve the image, record hashes, and write all derived output to a separate directory. A matching hash supports integrity. It does not prove authenticity or correct collection.

## Fundamentals

Start with three ideas. A volume is a formatted region of a disk that holds a file system. A file is a named collection of bytes. Metadata is data about a file or a volume, such as its name, size, times, permissions, and location.

The file system keeps two kinds of information separate. The first is content: the actual bytes a user wrote. The second is metadata: the records that describe the content. Deleting a file usually removes or invalidates the metadata while leaving much of the content in place. That gap is the foundation of recovery.

A directory is a special file that maps names to metadata records. In many file systems the directory holds only names and references, not the file content. Understanding this separation explains why a name can disappear while the data survives, and why content can be recovered without a name.

Forensic examination works at several layers. The physical layer concerns sectors and blocks. The volume layer concerns partitions and file-system superblocks. The file-system layer concerns inodes, directory entries, allocation tables, and journals. The application layer concerns documents and user actions. File system forensics mainly works at the volume and file-system layers, then correlates upward.

The discipline follows the scientific method. The examiner forms a question, observes artifacts, proposes an explanation, tests it against other evidence, and reports what remains supported. Observation, interpretation, and assumption must stay separate in every report.

## Technical Internals

A file system is a set of on-disk data structures with defined formats. Most systems begin with a superblock or volume header near the start of the volume. The superblock records the file-system type, block size, total block count, free space, and feature flags. It tells a parser how to interpret everything else.

Beyond the superblock, different families use different designs. File Allocation Table (FAT) systems use a table that links clusters. NTFS (New Technology File System) uses a Master File Table with fixed-size records. ext4 (fourth Extended File System) uses inodes, block groups, and bitmaps. APFS (Apple File System) uses objects, containers, and checkpoints. Each design answers the same questions in a different way: which blocks belong to a file, which names point to it, and which space is free.

Allocation is the process of assigning blocks to files. When a file grows, the file system finds free blocks and records them. When a file shrinks or is deleted, blocks are marked free. The old bytes usually stay until new data overwrites them. Slack space is the unused portion of the final block of a file. Unallocated space is the set of blocks currently marked free. Both can hold remnants of earlier content.

Journalling adds a log of intended changes. Before modifying core structures, the file system writes a transaction description to a journal. After the change, it marks the transaction complete. On a crash, the file system can replay or discard incomplete transactions. For an examiner, a journal is a second record of recent activity that may outlive the live structures.

Copy-on-write systems such as Btrfs and APFS take another approach. Instead of overwriting a block in place, they write a new block and update a pointer. Older versions may remain until garbage collection removes them. Snapshots preserve a view of the file system at a point in time. These designs change what "deleted" means and what remnants may exist.

Time is recorded through timestamp fields attached to metadata. Common fields include creation, modification, metadata change, and access times. Their meaning depends on the file system and on the operating system that writes them. Time values must be interpreted with the host timezone and possible clock drift in mind.

## Forensic Analysis

Forensic analysis turns structures into supported statements. The process begins with identification. The examiner determines the file-system type, block size, volume boundaries, and feature flags. A wrong block size or a misunderstood feature flag leads to wrong offsets and wrong conclusions.

Next comes enumeration. The examiner lists files and directories, including deleted entries. Tools such as The Sleuth Kit or Autopsy parse the structures directly from an image instead of asking the operating system to mount it. This matters because a mount can update metadata and because an operating system hides entries that are no longer live.

Recovery follows enumeration. Metadata-based recovery uses surviving records to find a file's blocks and, often, its name. Carving ignores metadata and searches raw bytes for file signatures. Each method has strengths. Metadata recovery restores names and paths but fails when records are overwritten. Carving works on unallocated space but loses names and produces false positives.

Artifact creation is central to interpretation. When a file is deleted, the operating system may mark an inode free, remove a directory entry, update a bitmap, and write a journal record. Each action produces a distinct trace. When a file is renamed, an old name may linger in a directory block. When a file is edited, an older copy may remain in unallocated space. The examiner reads these traces as evidence of events, not as direct evidence of human intent.

Correlation strengthens conclusions. A timestamp from a directory entry can be compared with a journal record, an application log, or a network event. Agreement across independent sources raises confidence. Disagreement requires explanation: clock drift, timezone conversion, delayed writes, or a tool that changed metadata.

Reliability varies by artifact. Allocation bitmaps are precise about current state but say nothing about past content. Timestamps are precise numbers but ambiguous in meaning. Carved files are concrete bytes with uncertain provenance. A report should grade each artifact by how directly it supports a claim.

Unsupported conclusions must be named. File timestamps do not prove when a person acted. A deleted entry does not prove who deleted it. Encryption does not prove an intent to hide evidence. Absence of a file does not prove it never existed. Stating these limits is part of the analysis, not an afterthought.

## Practical Implementation

The practical workflow begins before analysis. Maintain a case directory with four separate areas: original evidence, forensic image, verified working copy, and analytical output. Record the evidence identifier, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, and verification status.

A typical Linux examination uses read-only tools on an image. The commands below are illustrative and have not been executed for this document. Validation status: NOT_TESTED.

```bash
# Identify the file system and volume parameters from a working copy
fsstat working/case-image.dd | head -n 40
fls -r -p working/case-image.dd > output/file-list.txt
```

Purpose: read file-system parameters and list files with full paths. `fsstat` reports the type, block size, and metadata ranges. `fls` reads directory structures directly from the image. `-r` recurses and `-p` includes paths. Expected output is a structured summary and a text listing. A "not a supported file system" error means the offset or image path is wrong. These tools read the image and do not mount it, which protects the working copy.

```bash
# Recover a deleted file by inode number into a separate output directory
icat working/case-image.dd 87341 > output/recovered-001.bin
sha256sum output/recovered-001.bin > output/recovery.sha256
```

Purpose: extract content from a known inode and record its digest. The inode number comes from `fls`. Redirection must target the output directory. Expected output is a file whose digest can be compared with other records. A missing inode number produces an error. Never redirect recovered content into the image directory.

Python can parse a simple directory listing and flag deleted entries for review.

```python
# Flag deleted entries from a saved fls listing. NOT_TESTED.
from pathlib import Path

lines = Path("output/file-list.txt").read_text(encoding="utf-8", errors="replace").splitlines()
deleted = [line for line in lines if line.startswith("d/d")]

Path("output/deleted-entries.txt").write_text("\n".join(deleted) + "\n")
print(f"Deleted entries flagged: {len(deleted)}")
```

Objective: separate deleted entries for focused review. Dependencies: Python 3 standard library. Installation: system Python. Structure: read the listing, filter lines with the deleted marker, save them, and print a count. Key detail: `d/d` is a tool-specific marker for a deleted regular file. Execution: run after `fls` creates the listing. Expected output: a count line. Error handling: a missing file raises `FileNotFoundError`. Evidence integrity: the script reads output text and writes only to the output directory. Limitations: the filter depends on tool syntax and does not interpret timestamps.

Windows examiners use tools such as FTK Imager, Autopsy, and the Sleuth Kit ports. The same principles apply: work on a copy, parse structures directly, and write derived files elsewhere. Cross-platform work requires careful timezone handling because a Windows file system stores time in a different form from many Unix systems.

## Advanced Perspectives

Large cases require automation. An examiner may process hundreds of images with a script that identifies file systems, extracts file lists, and builds a common timeline. Automation must log every command and version. A silent failure in a bulk job can hide evidence, so each run should produce a per-image status file.

Timeline reconstruction combines file-system times with log and memory artifacts. File-system timestamps form the backbone because they exist for nearly every file. They must be normalized to a single timezone and labeled with their source. Coarse timestamps from one source should not be treated as equivalent to precise timestamps from another.

Encrypted volumes change the analysis path. Container metadata may be visible while all file names and content stay hidden. If a key is available, the decrypted view is derived evidence and must be labeled as such. If no key is available, the examiner stops at the container level and says so. Cross-domain background on encryption belongs in `04-Cryptography/`.

Anti-forensic indicators deserve attention. Inconsistent timestamps, wiped slack space, unusually sparse journals, and mismatched directory records can suggest deliberate manipulation. They can also arise from normal tools. Report them as indicators with alternative explanations, not as proof.

Cloud and synced folders complicate ownership of artifacts. A file may exist locally as a placeholder while its content lives on a server. File-system metadata then describes the sync client's cache, not the original document. Correlate with application configuration and network records before drawing conclusions.

Research and emerging techniques include file-system-aware carving that uses allocation metadata to reassemble fragments, machine-learning classifiers for artifact triage, and improved parsers for copy-on-write systems. Any new method must be validated against known datasets before it supports a finding. Validation means measuring both correct recoveries and false positives.

## Summary

File system forensics converts on-disk structures into evidence. It depends on a clear separation between content and metadata, a verified working copy, and careful distinction between observation and interpretation. The field rewards methodical work: identify the structures, enumerate what exists and what existed, recover with a documented method, and report only what the artifacts support.

The notes that follow build this foundation into depth. [[Files-and-Directories]] explains naming and organization. [[Inodes]] and [[Directory-Entries]] explain the core records. [[File-Timestamps]] and [[File-Permissions-FS]] cover time and access control. [[Deleted-Files]] and [[Journaling]] explain recovery and residual records. The labs in `Disk-Forensics/Labs/` apply these ideas to synthetic images.

## Worked Case Example

A short example shows how the ideas fit together. The facts below are invented. No real person or organization is involved.

An examiner receives a synthetic image from a lab workstation. The intake note says that a report may have been deleted. The examiner first records the evidence identifier, the collector, the date and time with timezone, and the hash of the image. The image is copied to a working directory, and the copy is hashed again. Only the working copy will be opened by any tool.

The examiner identifies the file system before looking for files. The volume uses ext4 with a block size of 4096 bytes. This parameter matters because every offset in later commands is measured in blocks of that size. The examiner records the tool name and version that produced the identification.

Next the examiner lists live and deleted entries. Three deleted entries appear with names that look like draft reports. Two of them have inode numbers with intact block pointers. One has no pointers left. The examiner extracts the first two by inode number into an output directory and hashes both files. The third is passed to a carving tool, which finds a header but no complete footer. That result is labeled partial.

The examiner then reads the metadata for each recovered file. One file has a modification time from the lab week and a change time three minutes later. Another has a creation time older than its modification time, which suggests that it was copied from somewhere else. The examiner writes both values into the report with the timezone assumption stated. No sentence says that a person acted at those times.

Finally the examiner checks the directory that held the files. Its modification time falls close to the change times of the recovered files. That supports a sequence of directory changes. The examiner also checks the journal and finds a transaction consistent with the removals. Two independent structures now agree on the sequence.

The report separates three sections. Observations list raw values and their source structures. Interpretations state what those values suggest, such as a file that was likely copied. Limitations state what cannot be concluded, including who performed the actions and whether the files were ever opened by a person. The examiner does not claim that encryption was used because no container was found, and does not claim that deletion was malicious because cleanup is routine.

This example shows the value of method. Each step produces a record that another examiner can repeat. Each conclusion is tied to a named artifact. Each gap is stated rather than filled with a guess.

### Common Mistakes

New examiners make a few repeatable mistakes. They mount the original image read-write and change the evidence. They trust a displayed file name without checking which structure supplied it. They treat a timestamp as a statement about a person. They report a carved file as complete without validating its structure. They omit the tool version and cannot reproduce their own result.

A simple checklist prevents most of these errors. Confirm the working copy. Confirm the file-system parameters. Record the source of every field. Convert times with a stated timezone. Validate recovered content. State at least one alternative explanation for each interpretation.

## Questions and Answers

Why not use the operating system to browse an evidence image? A mount can update metadata and replay a journal. Direct parsing reads the image without changing it. Use a working copy if a mount is unavoidable.

What is the difference between carving and metadata recovery? Carving reads raw bytes and ignores names. Metadata recovery follows records and can restore names and paths. They answer different questions and should both be reported by method.

Does a matching image hash prove a file is authentic? No. It supports integrity after acquisition. Authenticity and correct collection require separate documentation.

Can file timestamps prove when a person acted? No. They record file-system events measured by a host clock. State the timezone and clock limits and avoid claims about people.

Why keep observation separate from interpretation? A reviewer must be able to see which statement came from a structure and which is an inference. Mixing them hides uncertainty and weakens the report.

What should an examiner do when artifacts disagree? List the possible causes, check independent sources, and state the remaining uncertainty. Do not force agreement.

## Practice Scenarios

A learner receives an image and a note that a file was deleted. Before opening any tool, the learner writes the evidence identifier, the time, the timezone, and the hash of the image. That habit is the first forensic act. It comes before interpretation and makes every later step reviewable.

A second learner asks why the case uses a working copy instead of the original. The answer is that direct parsing and mounts can change metadata. The working copy can be recreated from the image if a tool damages it. The image can be recreated from the original only by repeating acquisition, which is slower and less clean.

A third scenario involves disagreement. A file time suggests one sequence and a log suggests another. The learner does not discard either. She records both, checks the timezone of each, and looks for a clock synchronization event. The report states that the relative order is uncertain.

These scenarios show that method matters more than tool choice. A simple tool used on a documented copy with clear limits produces a better finding than a powerful tool used without a record.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit community. Accessed 2026-11-27.
- [Autopsy digital forensics platform](https://www.autopsy.com/) — Basis Technology. Accessed 2026-11-27.
- [SWGDE Best Practices for Forensic Imaging](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [NIST Computer Forensics Reference Data Sets](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
