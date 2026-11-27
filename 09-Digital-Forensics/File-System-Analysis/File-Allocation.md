---
title: File Allocation
aliases:
  - Block Allocation and File Storage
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

# File Allocation

> [!info]+ Key idea
>
> File allocation decides which blocks hold a file's bytes. The map of free and used blocks records both current state and the history of reuse, which is why unallocated space and slack space are central to recovery.

## Introduction

A file system allocates space in fixed units called blocks or clusters. A file's bytes occupy one or more of these units. The file system must remember which units belong to which file and which are free. That bookkeeping is allocation.

Allocation matters to forensics because it determines where remnants live. Unused units may still hold deleted content. The unused tail of a partially filled block may hold earlier data. A fragmented file leaves its bytes in several places, which affects both recovery and interpretation.

This note explains allocation units, free-space tracking, extents, fragmentation, slack, and sparse files. It connects to [[File-System-Fundamentals]], [[Inodes]], and [[Deleted-Files]].

> [!note]+ Unit names
>
> A block is the allocation unit in Unix-like file systems. A cluster is the same idea in FAT and NTFS. Both mean the smallest amount of space the file system assigns to a file.

## Fundamentals

Allocation works in whole units. A file of 100 bytes occupies at least one 4096-byte block. The remaining 3996 bytes are unused by that file. This unused tail is slack space. It can hold bytes from a previous file.

Free space is space not currently assigned to any live file. When a file is deleted, its blocks usually become free. The bytes remain until a new file writes over them. Unallocated space is therefore a store of potential evidence and also a source of noise.

The file size and the allocated size differ. Logical size is what applications see. Allocated size is the number of whole blocks assigned. A small file has a large allocated size relative to its content. Examiners record both.

Fragmentation occurs when a file's blocks are not contiguous. It happens as free space breaks into small pieces. A file system tries to reduce fragmentation, but long-lived volumes usually show some. Fragmentation makes simple carving less reliable.

Allocation state is dynamic. A block can hold version one of a file, then become free, then hold part of version two. Old bytes may survive in slack even after the block is reused. A single block can therefore contain evidence from more than one point in time.

Sparse files are an exception. A sparse file has holes that the file system does not store as data. Reading a hole returns zeros. The logical size can be large while allocated blocks are few. Sparse files matter when interpreting size and when carving.

## Technical Internals

FAT tracking uses a table with one entry per cluster. Each entry holds a value that means free, bad, end of chain, or the number of the next cluster. A file is a chain that starts at a recorded cluster and follows entries until the end marker. The table is duplicated in FAT systems, which provides a recovery source if one copy is damaged.

ext4 uses bitmaps and extents. A block bitmap has one bit per block in a block group. A set bit means the block is in use. An inode stores extents, each describing a contiguous run of blocks with a logical start and a physical start. Small files may use an extent stored directly in the inode. Larger files use an extent tree.

NTFS uses a `$BITMAP` file for volume allocation and a `$DATA` attribute for file location. Resident data fits inside the file record. Non-resident data uses extent lists that map logical cluster numbers to virtual cluster numbers. NTFS can also compress or sparsely store data, which changes the mapping.

APFS and Btrfs use copy-on-write allocation. A write goes to a new block rather than overwriting the old one. The old block becomes free only when no snapshot refers to it. Allocation state therefore reflects a set of versions rather than one linear history.

Slack space has two common forms. RAM slack is the unused portion of the last sector written, historically filled with data from memory buffers. File slack is the remainder of the final cluster after the last sector. Modern systems often zero these areas, but not always. Both can hold residual bytes.

Allocation algorithms influence where old data survives. First-fit allocates the first free block it finds. Best-fit chooses a block close in size. ext4 uses group allocation and preallocation to keep related files near each other. Preallocation reserves space before a file grows, which reduces fragmentation but can leave unused reserved blocks if the write is interrupted.

Delayed allocation is another factor. Some file systems wait before assigning blocks to a write, then allocate a larger contiguous run. A crash during that window can leave a file with no allocated blocks even though its size field is large. That state is not necessarily evidence of tampering.

TRIM is a storage command that tells a solid-state drive which blocks the file system no longer needs. The drive may erase those blocks internally. After TRIM, deleted content often cannot be recovered even though the file system map looks unchanged. Magnetic disks do not behave this way.

## Forensic Analysis

Allocation state is a strong observation about the present. A bit set in a bitmap means the file system considers that block used. It does not prove that the block holds valid data. A cleared bit means the block is free. It does not prove the bytes are gone.

Compare the allocation map with file records. A block marked used but not referenced by any live file may belong to a deleted file, a reserved area, or a metadata structure. A live file whose blocks are marked free is inconsistent and may indicate a damaged or manipulated structure.

Slack space requires careful handling. Bytes in slack may come from an older file, from memory, or from random data. A matching file signature in slack does not prove a complete file once existed there. Report the location, length, and content type without claiming ownership or intent.

Unallocated space is both useful and noisy. Recovery tools scan it for known signatures. The result is a candidate, not a fact. False positives arise because headers can appear by chance inside other data. Validate each candidate structurally.

Fragmentation affects the choice of method. If an inode still holds a correct extent list, metadata-based recovery can reassemble a fragmented file. If metadata is gone, simple carving reads contiguous bytes and produces a corrupted file. A mismatch between carved size and expected size suggests fragmentation.

Sparse files can mislead. A carved file that reports a large logical size but small allocated size may be sparse. A digest comparison against a known original must account for holes. Treat zeros from holes as part of the logical file, not as missing data.

Correlate allocation evidence with time. A block reused after a deletion may contain mixed content. The file-system times of the new owner file can bound when the old content was overwritten only in a limited sense. They do not prove the exact moment of reuse.

## Practical Implementation

The following commands are illustrative and have not been executed for this document. Validation status: NOT_TESTED. Work on a copy.

```bash
# Show block groups and allocation summaries
dumpe2fs -h case-image.dd | grep -E 'Block count|Free blocks|Block size|Group count'
```

Purpose: read volume-level allocation parameters. `grep` filters the long output to key fields. Expected output is four labeled lines. A missing field means the superblock was not parsed correctly.

```bash
# List files with their allocated block ranges
fls -r case-image.dd > output/file-list.txt
istat case-image.dd 2048
```

Purpose: enumerate files and inspect one inode's block pointers. Expected output is a listing plus a metadata record with extent information. Compare logical size with block count.

```bash
# Examine raw bytes of unallocated space with a signature search
grep -a -b -o '%PDF-' case-image.dd | head -n 20
```

Purpose: find PDF headers in raw bytes. `-a` treats binary input as text, `-b` prints byte offsets, and `-o` prints only the match. Expected output is offset-and-match pairs. A large number of matches suggests false positives and requires review.

A Python helper can read a block and report how much of it appears unused after a known file length.

```python
# Compute slack length for a file of known size. NOT_TESTED.
BLOCK_SIZE = 4096

def slack_length(logical_size: int) -> int:
    remainder = logical_size % BLOCK_SIZE
    if remainder == 0:
        return 0
    return BLOCK_SIZE - remainder

for size in (100, 4096, 5000):
    print(size, slack_length(size))
```

Objective: calculate unused bytes in the final block. Dependencies: Python 3 standard library. Installation: system Python. Structure: a function using modulo arithmetic. Key detail: a size exactly equal to a block boundary leaves no slack. Execution: run in a scratch directory. Expected output: three size-and-slack pairs. Error handling: negative sizes are not meaningful; validate inputs. Evidence integrity: no image is touched. Limitations: the function does not distinguish RAM slack from file slack and assumes the file starts at a block boundary.

## Advanced Perspectives

Allocation analysis at scale uses structured inventories. Record for each file the logical size, allocated size, extent list, block group, and allocation state. Such data supports queries about which regions were recently reused and which hold the most residual content.

Copy-on-write systems change the meaning of free space. A block may be free in the live view but still referenced by a snapshot. An examiner must ask which view a tool parsed. Reporting a block as unallocated without naming the view can be wrong.

Deduplication can map many logical files to one stored block. Allocation maps then show less space than the sum of file sizes. Recovery of one file may reveal content shared with others, which complicates attribution.

Anti-forensic indicators include unusually high zero-fill in slack, allocation patterns that contradict file times, and repeated carving hits with no matching metadata. These can arise from privacy tools, secure deletion utilities, or ordinary rewriting. List alternative causes before suggesting intent.

Cloud sync and virtual machine images add layers. A virtual disk inside a host file has its own allocation map, and the host file has another. Carving the host image may find fragments of the guest file system. The examiner must state which layer produced each artifact.

Emerging research includes fragment reassembly using file-structure validation, entropy-based classification of slack, and allocation-aware carving that reads bitmaps to prioritize regions. Each method needs validation against generated images where the true allocation history is known.

## Summary

Allocation links files to blocks and tracks what is free. That bookkeeping creates slack space and unallocated space, the two main homes of residual evidence. Strong analysis records allocation state as an observation, compares it with metadata, and accounts for fragmentation, sparse files, copy-on-write, and TRIM before drawing conclusions.

Continue with [[Inodes]] for the records that hold block pointers, the disk-domain notes in `Disk-Forensics/` for slack and unallocated space, and [[Deleted-Files]] for the full recovery sequence.

## Allocation in a Worked Example

The following example is invented for teaching. It shows how allocation state guides recovery choices.

An examiner has a synthetic ext4 image with a block size of 4096 bytes. The volume summary reports 32768 total blocks and 21400 free blocks. Those numbers describe the present allocation state. They say nothing about which free blocks once held a particular file.

A deleted entry points to inode 61120. The examiner reads the inode and finds a logical size of 20000 bytes and two extents. The first extent covers blocks 9000 to 9004. The second covers blocks 12000 to 12003. Nine blocks are needed for 20000 bytes, and the extents provide nine blocks. The file was fragmented into two runs.

The examiner extracts the content by inode number. The recovered file is 20000 bytes and its digest matches a known original in the lab. A carving tool run on the same image finds a header for this file type but stops early because it assumes contiguous bytes. The comparison shows why metadata is preferred when it survives.

The examiner then examines slack. The last block of the file holds 20000 modulo 4096, which is 2512 bytes of content. The remaining 1584 bytes are slack. A signature scan finds a fragment of an older document in those bytes. The examiner reports the fragment as residue in slack with unknown provenance. No claim is made about when it was written.

Next the examiner looks at a different deleted file whose inode has been reused. The entry name survives, but the inode now describes an unrelated file. Allocation state shows the blocks as used by the new file. The examiner does not attempt to recover the old content from those blocks. The inode evidence is inconsistent, and carving would produce a misleading result.

### Fragmentation Decisions

Fragmentation changes the recovery plan. When an inode survives, use its extent list and accept non-contiguous blocks. When the inode is gone, try carving and expect partial results. When a file has many small extents, a carved result is unlikely to be valid. Record the number of extents as a predictor of success.

A file with many extents also suggests a long-lived or heavily used volume. That context can support statements about volume activity, but not about a specific person. The pattern can arise from ordinary use.

### Sparse and Compressed Cases

Sparse files need special handling. A sparse file may report a logical size far larger than its allocated blocks. Reading the file returns zeros in the holes. A digest of the logical file includes those zeros. A digest of allocated blocks only would differ. Record which form was hashed.

Compressed files also blur size. A compressed stream may hold more logical bytes than physical bytes. NTFS records allocated and initialized sizes separately. ext4 compression features change how extents map to content. Use a tool that understands the feature flag or report that the value may be incomplete.

### TRIM and Solid-State Media

TRIM is the most important limit for modern storage. The file system tells the solid-state drive which blocks are free. The drive may erase them at a later time. A raw image taken after TRIM may contain zeros where deleted content used to be. The allocation bitmap still shows those blocks as free.

This behavior explains a common surprise. The same procedure recovers a deleted file from a magnetic disk and fails on a solid-state drive. Neither result suggests tampering. The difference is storage behavior. State the media type in the report.

### Recording Allocation Evidence

Use a consistent format for allocation observations. Record block number, state, source structure, and tool. Record extents as logical start, physical start, and length. Record slack as block number, occupied byte count, and slack byte count. Record any carved hit with its byte offset and validation result.

This format supports review. A reviewer can check one line against one command. A report that mixes conclusions with raw state makes review difficult. Keep the two apart.

## Questions and Answers

What is the difference between logical size and allocated size? Logical size is what an application sees. Allocated size is the number of whole blocks assigned. A sparse file can show a large logical size with few blocks.

Why does slack space matter? It can hold bytes from an earlier file that occupied the same block. Those bytes are residue with unknown provenance and must be reported as such.

Does a free block contain no data? No. Free means the file system considers it available. Old bytes often remain until a write overwrites them.

What does TRIM change? It tells a solid-state drive that blocks are no longer needed. The drive may erase them. A raw read may then return zeros even though the map shows the blocks as free.

How does fragmentation affect recovery? Surviving extents can reassemble a fragmented file. Carving cannot and may produce a corrupt result. Record the number of extents as a predictor.

What is preallocation? Reserving blocks before a file grows. It reduces fragmentation but can leave reserved blocks unused if a write is interrupted. That state is not proof of tampering.

Why record allocation state with a tool name? Different tools parse different features. A reviewer needs to know which parser produced a bit or extent value.

Can allocation state prove when a file was deleted? No. It describes the present. Times and journals are separate artifacts with their own limits.

## Practice Scenarios

A learner creates a file of 5000 bytes on a volume with 4096-byte blocks. She calculates that two blocks are allocated and that 3192 bytes of the second block are slack. She then writes a second small file into a fresh image and observes that the old bytes in slack can sometimes be seen in a raw hex view. The exercise explains why slack is a distinct artifact.

A second learner deletes a fragmented file and recovers it from extents. The recovered digest matches the original. She then tries carving on the same image and gets a shorter file. The comparison shows why surviving metadata outranks signature scanning.

A third learner repeats the exercise on a solid-state device that supports TRIM. The deleted content is gone. The learner reports the media difference instead of treating the result as a failure of method.

A fourth learner examines a sparse file. Logical size is large and allocated blocks are few. She hashes the logical view and states that holes read as zeros. The record prevents a reviewer from misreading the small allocation count.

## References

- [ext4 documentation in the Linux kernel](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — Linux kernel documentation. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit community. Accessed 2026-11-27.
- [Microsoft NTFS technical documentation](https://learn.microsoft.com/en-us/windows/win32/fileio/file-systems) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [APFS reference](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/APFS_Guide/Introduction/Introduction.html) — Apple. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
