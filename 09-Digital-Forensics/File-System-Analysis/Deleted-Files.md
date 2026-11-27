---
title: Deleted Files
aliases:
  - File Deletion and Recovery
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

# Deleted Files

> [!info]+ Key idea
>
> Deleting a file usually removes its name from the directory tree, not its bytes. Recovery works by reading the metadata and data that remain, but neither recovery nor residue proves who deleted a file or why.

## Introduction

A delete operation is a change to bookkeeping. The operating system marks space as free and removes the name from the live tree. The bytes often stay where they were until something else uses the space. That gap is the basis of deleted-file forensics.

This note explains what deletion changes in common file systems, how recovery works, and what conclusions are supported. It builds on [[Directory-Entries]], [[Inodes]], [[File-Allocation]], and [[Journaling]].

> [!warning]+ Never alter evidence
>
> Do not mount an evidence image read-write, run repair tools on it, or recover files into it. Work on a verified copy and write recovered output to a separate directory.

## Fundamentals

Deletion has two parts. The file system removes or invalidates the name, and it marks the metadata and data blocks free. These parts do not have to happen at the same time or in the same structure.

A deleted file is not immediately erased. Its content remains until new data overwrites the blocks. Its metadata remains until the record is reused. Its name may remain as residue in a directory block. Each of these remnants has a different lifetime.

Residue is not the same as a live file. A name in a raw directory block is evidence that the bytes existed there. It is not proof that the file was deleted by a user. A rename, a tool operation, or a crashed write can leave the same pattern.

Recovery methods fall into two groups. Metadata-based recovery follows surviving records to the exact blocks and often restores the name. Carving searches raw bytes for file signatures and cannot restore names. A strong examination uses both and labels each result by method.

Deletion is common and ordinary. Operating systems delete temporary files during updates. Applications write a new copy and delete the old one. Browsers clear caches. An examiner should not treat a deleted file as suspicious without context.

## Technical Internals

On ext4, unlinking a file removes its directory entry, reduces the inode link count, and clears bits in the inode and block bitmaps when the count reaches zero. The inode fields and data blocks usually remain. The delete time field may be set. A journal transaction records the change before it is applied.

Deleting a directory is more complex. The directory entry is removed, its inode is freed, and its own entries may remain in the directory block until reused. Child files may keep valid inodes with no live parent path. Path reconstruction then fails even though content is recoverable.

On NTFS, deletion marks the file record as not in use, updates the allocation bitmap, and removes or relocates index entries. `$STANDARD_INFORMATION` and `$FILE_NAME` attributes may remain in the record. The `$LogFile` and `$UsnJrnl` can hold records of the change. Those journals are separate artifacts with their own limits.

On FAT, deletion sets the first byte of the short directory entry to a special marker. The starting cluster and size fields remain. The File Allocation Table entries for the file's clusters are marked free. The cluster chain may still be readable in the table, which supports recovery. Long-name entries may remain intact above the marked entry.

Copy-on-write systems behave differently. APFS and Btrfs write new objects rather than overwriting old ones. A deleted file may remain in a snapshot or until garbage collection removes unreferenced objects. "Deleted" then has a different meaning from in-place file systems.

Overwriting is the main limit. When a new file takes the freed blocks, old bytes are replaced. Partial overwriting leaves fragments. Slack space can keep old bytes even after a block is reused. The more activity after deletion, the lower the recovery rate.

TRIM changes the picture on solid-state drives. The operating system tells the drive which blocks are no longer needed. The drive may erase them internally, and a later raw read returns zeros. The file-system map looks unchanged. Magnetic disks do not have this behavior.

Secure deletion tools overwrite data deliberately. Their effect depends on the storage technology and on whether they can address the physical locations. On solid-state drives and wear-leveling systems, the result is uncertain. An examiner should not assume that a file is gone because a tool claims to have wiped it, nor that it remains because the tool was not used.

## Forensic Analysis

Start with the question. Recovery answers what content existed. It does not answer who deleted it or why. Keep those questions separate from the first step.

Identify evidence of deletion. Look for deleted directory entries, free inodes with intact pointers, file records marked unused, or journal records describing an unlink. Record each observation with its source structure. A deleted entry from a directory block and a journal record are different observations.

Reconstruct the file. Use metadata when records survive. The inode or file record supplies size and location. Directory residue supplies a name if available. Use carving when metadata is gone. Report which method produced the result and whether the content is complete.

Validate recovery. Compare the recovered size with the recorded size. Check file structure where possible. Compare digests with known originals in a lab. In real cases, a carved file with a valid header is a candidate until structurally validated.

Assess timing carefully. Deletion time fields, directory times, and journal records can suggest a sequence. They are measured by the host clock and can be changed by tools. Do not tie them to a person. State the timezone and the possibility of clock drift.

Look for alternatives. A missing file may have been deleted, renamed, moved to another volume, never created on this image, or hidden by encryption. A residual name may belong to an older file with the same name. A recovered copy may be a temporary version created by an editor. List these before drawing a conclusion.

Consider the operating environment. Many systems delete temporary files automatically. Cloud sync clients replace local files with placeholders. Backup software changes archive flags. Context from other artifacts often explains a deletion better than an assumption of intent.

## Practical Implementation

The commands below are illustrative and have not been executed for this document. Validation status: NOT_TESTED. Use a working copy.

```bash
# List deleted entries with paths
fls -r -d -p case-image.dd > output/deleted-paths.txt
```

Purpose: enumerate deleted directory entries. `-r` recurses, `-d` shows deleted entries, and `-p` shows reconstructed paths. Expected output is one line per entry. An empty result means no deleted entries were parsed, not that no file was ever deleted.

```bash
# Inspect the metadata record for one deleted inode
istat case-image.dd 41237
```

Purpose: show times, size, link count, and block pointers for a deleted inode. Expected output is a labeled record. A link count of zero is typical. Missing pointers mean carving may be the only option.

```bash
# Extract content from the inode into a separate output directory
icat case-image.dd 41237 > output/recovered-001.bin
sha256sum output/recovered-001.bin > output/recovered-001.sha256
```

Purpose: recover content by inode number and record its digest. Expected output is a file and a hash line. Never redirect into the image directory.

```bash
# Carve with a signature tool on the same working copy
photorec /d output/carved case-image.dd
```

Purpose: attempt signature-based recovery when metadata is incomplete. Expected output is an interactive session and a set of carved files. Review carved files for false positives and structural validity.

A Python helper can detect whether recovered data begins with a known header.

```python
# Check recovered files against a small signature map. NOT_TESTED.
from pathlib import Path

signatures = {
    "png": b"\x89PNG\r\n\x1a\n",
    "pdf": b"%PDF-",
}

for path in sorted(Path("output/recovered").glob("*.bin")):
    head = path.read_bytes()[:16]
    match = next(
        (name for name, signature in signatures.items() if head.startswith(signature)),
        "unknown",
    )
    print(path.name, match)
```

Objective: classify recovered files by header bytes. Dependencies: Python 3 standard library. Installation: system Python. Structure: a signature dictionary and a loop over output files. Key detail: only the first 16 bytes are read. Execution: run after recovery. Expected output: one name-and-type line per file. Error handling: empty files are reported as unknown. Evidence integrity: reads only output files. Limitations: a header match does not prove a valid file and the map covers only two formats.

## Advanced Perspectives

Recovery at scale needs a consistent result schema. Record the source image, inode or record number, method, name source, reconstructed path, size expected, size recovered, digest, validation result, and confidence label. A reviewer must be able to tell metadata recovery from carving.

Journals add a second chance. NTFS `$UsnJrnl` can record delete and rename events with timestamps and file references. ext4 journal transactions can show directory changes. These records are bounded and may have been overwritten. Use them as supporting context, not as a complete history.

Fragmentation changes outcomes. Metadata pointers can reassemble a fragmented file. Carving cannot, and the result may contain unrelated bytes between fragments. A recovered file whose internal structure is invalid should be labeled partial.

Snapshots and backups preserve versions. A file deleted from the live view may exist in a snapshot or a backup image. Each source has its own acquisition and integrity record. Do not merge them without labeling.

Encrypted volumes hide the structures discussed here until unlock with a known key. The container metadata stays visible. The decrypted view is derived evidence and must be labeled. Cross-domain background belongs in `04-Cryptography/`.

Anti-forensic indicators include wiped slack, inconsistent deletion times, and many carved false positives. Privacy tools and normal cleanup produce similar patterns. Report indicators with alternative explanations.

Research focuses on fragment reassembly, residual directory entry decoding, and models of deletion behavior per file system and operating system. Any new method should report measured recovery rates and false positives against generated ground truth.

## Summary

Deletion removes names and marks space free. It usually leaves content, metadata, and residue for a period. Recovery follows those remnants with metadata or carving. Strong analysis records the method, validates the result, and stops before claims about who acted or why.

Continue with [[Journaling]] for residual change records, [[Directory-Entries]] for name residue, and [[Deleted-File-Recovery-Lab]] for a practical exercise.

## Worked Deletion Examination

The example below is invented for teaching. It shows the full path from a deleted entry to a reported finding.

An examiner receives a synthetic ext4 image. Identification confirms the type, version, and block size. The image is hashed and a working copy is made. The working copy is hashed again. Every later tool reads the working copy.

Enumeration lists one deleted entry named `draft-summary.txt` with inode number 61120. The examiner records the entry bytes and their offset. She reads the inode and finds a logical size of 12000 bytes, a link count of zero, three extents, and a deletion time. The extents point to blocks that are marked free in the bitmap.

She extracts the content into an output directory. The recovered file is 12000 bytes and its digest matches a known lab original. She labels the method as metadata-based recovery. The name source is deleted directory entry residue.

A second deleted entry has the name `old-notes.txt` but its inode has been reused. The inode now describes a different file with unrelated content. The examiner does not extract it as the deleted file. She records that the name survives but the metadata is inconsistent. She notes that carving might find remnants elsewhere, but she will not attach them to this name.

A carving run finds a text header in unallocated space. The carved file is truncated at 9000 bytes. The examiner labels it partial and does not assign it a name. She records the byte offset and the validation result.

She now builds a sequence. The deletion time in the inode is close to the directory modification time. A journal transaction is consistent with a directory change. The three sources agree on order. She writes that order in the report and states that the host clock may be wrong.

### Alternative Explanations

The deleted entry could come from a user delete, a rename, an application cleanup, or a tool that rewrote the directory. The journal cannot distinguish these by itself. The examiner lists all four in the report.

The recovered file could be a temporary copy created by an editor. Many applications write a new version and delete the old one. Without application evidence, the examiner cannot say which version was current.

The carved fragment could come from an older document with a similar header. A header match is not proof of a complete file. The examiner keeps it separate from the metadata-based recovery.

### Severity of Limits

Not all limits are equal. Inode reuse makes attribution to a name unreliable. Overwritten blocks make content unrecoverable. TRIM on solid-state media may erase content before acquisition. Missing keys make encrypted content unreadable. Clock drift weakens timing claims. Each limit should be named at the point where it affects a conclusion.

A report that lists limits only at the end can hide them. Put the limit next to the statement it affects. This habit keeps the reasoning visible.

### What the Finding Can Say

A strong finding in this example says that a file with the recovered name was present, that its content was recovered by a named method, that its digest matched a known original in the lab, and that three structures support a deletion sequence. It says that the actor is unknown and that intent is not established.

A weak finding would say that someone deleted the file to hide it. Nothing in the examined artifacts supports that claim. The difference between the two findings is not style. It is forensic discipline.

## Questions and Answers

Does deleting a file erase its content? Usually not. The file system marks space free and removes or invalidates the name. The bytes remain until new data overwrites them. Solid-state media with TRIM is an important exception.

What survives deletion most often? Data blocks, inode or file record fields, directory name residue, allocation bitmaps, and journal records. Each survives for a different reason and with a different reliability.

Why can a name be recovered without content? The directory entry holding the name may survive while the blocks were overwritten. The reverse also occurs. Content can be carved while the name is gone.

What is inode reuse? The file system may assign a freed inode to a new file. The record then mixes old and new fields. Do not attribute content to an old name when reuse is suspected.

How does carving differ from metadata recovery? Carving scans raw bytes for signatures and loses names. Metadata recovery follows records and can restore names and paths. Use both and label which produced each result.

Why does fragmentation hurt carving? A fragmented file has unrelated bytes between its parts. A carver that assumes contiguous data produces a corrupted file. Extents from a surviving inode handle fragmentation correctly.

Can a deletion time prove who deleted a file? No. It is a host-clock value in a metadata field. It can support a sequence with other records. It cannot identify a person.

What does a missing file prove? Very little. It may have been deleted, renamed, moved, never created on this image, or hidden by encryption. List the plausible explanations before concluding.

Why not run a file-system repair tool on evidence? A repair can clear the inconsistent structures that hold deleted-file evidence. Work on a copy and document the command if repair is genuinely required.

How should a recovered file be reported? State the method, the name source, the path confidence, the size comparison, the validation result, and the digest. Then state the limits next to the conclusion they affect.

## Practice Scenarios

A learner deletes a synthetic file on ext4 and immediately acquires an image. The inode has a zero link count and intact extents. Recovery by inode number succeeds. The learner writes the method beside the result so the reviewer knows that the name came from residue and the content from metadata.

A second learner waits and creates several new files before acquisition. Some blocks are reused. Recovery produces one complete file, one partial file, and one failure. The learner records each outcome separately and does not generalize from the success.

A third learner repeats the exercise on FAT. The short entry is marked but the starting cluster and size survive. The cluster chain in the allocation table is still readable. Recovery succeeds. The learner notes that the structure differs from ext4 even though the result looks similar.

A fourth learner examines an NTFS image. The file record is marked unused, and the update sequence number journal holds a delete event. The two artifacts agree on the file reference. The learner writes a supported sequence but stops before naming an actor.

A fifth learner uses a carving tool on the same image. It finds a header in unallocated space with no matching name. The learner labels it a candidate, validates its structure, and keeps it separate from the metadata recovery. The report shows both methods with their own confidence levels.

The practice sequence ends with a discipline note. Every recovered item needs a method label and a confidence label. Without them, a complete metadata recovery and a fragile carved candidate appear equally strong in a report. The distinction is not cosmetic. It is the difference between a finding and a lead.

## References

- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit community. Accessed 2026-11-27.
- [ext4 documentation in the Linux kernel](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — Linux kernel documentation. Accessed 2026-11-27.
- [PhotoRec documentation](https://www.cgsecurity.org/wiki/PhotoRec) — CGSecurity. Accessed 2026-11-27.
- [Microsoft NTFS technical documentation](https://learn.microsoft.com/en-us/windows/win32/fileio/file-systems) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
