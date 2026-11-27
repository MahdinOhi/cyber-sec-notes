---
title: Directory Entries
aliases:
  - Directory Entry Structures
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

# Directory Entries

> [!info]+ Key idea
>
> A directory entry is the on-disk record that binds a name to a metadata record. Its bytes often survive deletion, which makes it one of the most useful artifacts for recovering file names and paths.

## Introduction

A directory entry is the smallest unit of naming in a file system. It holds a name and a reference to the record that describes the file. Directory entries are packed into directory blocks or index nodes. When a file is deleted, the entry is rarely erased completely. Its remnants can reveal the name and sometimes the path.

This note explains entry layouts in ext4, FAT, and NTFS. It describes deletion markers, long-name handling, and path reconstruction. It connects to [[Files-and-Directories]], [[Inodes]], and [[Deleted-Files]].

> [!note]+ Terminology
>
> An entry is live when the file system treats it as valid. An entry is deleted when its bytes remain but the file system no longer uses it. The bytes of a deleted entry are residue, not a live record.

## Fundamentals

A directory entry answers one question: which name points to which file record? It does not hold the file content. It usually does not hold all the file metadata. It holds a name, a type hint, and a reference.

In Unix-like systems the reference is an inode number. In NTFS it is a file record reference. In FAT it is a starting cluster number combined with fields in the entry itself. The design determines how much can be recovered when the entry is damaged.

Entry size and layout are fixed for a given file system. ext4 entries are variable in total length but share a common header. FAT entries are exactly 32 bytes. NTFS entries live in index structures with fixed-size elements. Knowing the layout is required before reading raw bytes.

Deleted entries are marked, not wiped. A file system may change the first byte, clear a flag, set a special type value, or merge the entry's length into the previous entry. In many cases the name bytes remain untouched. Recovery tools read those bytes and report a deleted entry.

Entry order matters. Directory blocks are filled sequentially in many designs. A deleted entry may sit between two live entries. Its position can hint at when the name was added relative to its neighbors, but that hint is weak and must not be treated as a time.

Multiple entries can point to one record. Hard links create several names with the same inode number. NTFS can store a long name and a short name for the same file. FAT long names use several entries. An examiner must decide whether entries describe one file or several.

## Technical Internals

An ext4 linear directory is a sequence of entries. Each entry begins with an inode number in little-endian form, followed by a record length, a name length, and a file-type value. The name follows immediately. The record length tells a parser where the next entry begins. When an entry is deleted, the file system often adds its length to the previous entry's length, causing parsers to skip it. The raw name bytes stay in the block.

ext4 also supports hash-tree directories for large directories. In that layout, entries are still stored in blocks, but an index at the start helps lookup. A parser must account for the index before reading entries. Feature flags in the superblock indicate which layout is in use.

A FAT short directory entry is 32 bytes. It holds a short name and extension, an attribute byte, a starting cluster, and a logical file size. A deleted entry has its first byte set to a special marker. Long file names are stored in preceding entries with a special attribute. Those entries hold pieces of the name in Unicode and include a checksum. A deleted short entry may leave the long-name pieces intact, which supports name recovery.

NTFS stores directory entries as index entries in a B-tree-like structure. Each entry includes a file reference, a name length, a namespace type, and the name in Unicode. The `$FILE_NAME` attribute inside the target file record holds a similar name and times. Directory index entries may be slack-filled or relocated when entries are removed. Residual index entries can reveal names that no longer appear in the live tree.

APFS uses a different model. A directory is a key-value store where the key is a name and the value is an object identifier. Entries are stored in b-tree nodes. Snapshots preserve older versions of the map. A name may exist in a snapshot but not in the live view.

Slack within directory blocks is another source. Directory blocks have unused bytes after the last entry. Those bytes may contain remnants of earlier entries. A raw scan can find names that a structured parser skips.

Character encoding matters. FAT long names use UTF-16 code units. ext4 names are byte strings interpreted by the operating system. NTFS names use UTF-16. A carved name in the wrong encoding appears as garbage. Record the encoding assumption when reporting a recovered name.

## Forensic Analysis

Path reconstruction joins entries up the tree. Start with the target entry and read its name. Find the parent directory record. Read that parent's own entry to learn its name. Repeat until the root is reached. Join the components with the separator used by the file system.

Each step can fail. A parent entry may be deleted. A directory inode may be reused. A name may be partially overwritten. When a step fails, report a partial path such as a parent identifier followed by an unknown component. Do not invent a missing name.

Deleted-entry analysis must distinguish residue from live state. A name in a raw directory block is residue. It proves that the bytes existed there at some point. It does not prove that the file was deleted by a user. The same residue can result from a rename, a move, or a tool that rewrote the directory.

Name duplication creates ambiguity. A file can have a short name and a long name. A hard link can place the same name in two directories. A new file can reuse a deleted name. Without timestamps on the entry itself, the examiner cannot tell which version a residue belongs to.

NTFS offers extra evidence. `$FILE_NAME` attributes carry their own times, which can differ from `$STANDARD_INFORMATION` times. A difference may indicate a rename or a cross-volume move. The namespace flag indicates whether the name is a short DOS name, a Windows name, or a POSIX name. Report each name with its namespace.

Validation improves reliability. Compare the inode number from a directory entry with the inode parsed from the metadata table. If they disagree, the entry may be stale. Compare FAT long-name checksums with the short-name fields. If they disagree, the pieces may come from different files.

Correlation with journals helps. A journal transaction may record a directory change that explains a residual entry. A directory's own modification time may bracket the change. Agreement raises confidence, but neither source proves who acted.

## Practical Implementation

The commands below are illustrative and have not been executed for this document. Validation status: NOT_TESTED. Use a working copy.

```bash
# List live and deleted entries with paths
fls -r -p case-image.dd > output/paths.txt
fls -r -d -p case-image.dd > output/deleted-entries.txt
```

Purpose: enumerate directory entries directly from the image. `-r` recurses, `-p` shows paths, and `-d` shows deleted entries. Expected output is one line per entry with a type marker and metadata reference. A parse error may mean an unsupported directory layout.

```bash
# Inspect the raw bytes of a small directory
icat case-image.dd 2 | xxd | head -n 40
```

Purpose: view the content of a directory inode as hex. Inode 2 is the root directory in many ext file systems. Expected output shows inode numbers and name bytes. The layout depends on the directory format and must be interpreted with the correct offsets.

```bash
# Search raw bytes for a known name
grep -a -b -o 'report.txt' case-image.dd | head -n 20
```

Purpose: locate name residue and report byte offsets. Expected output is offset-and-match lines. Multiple hits require review because the same name can appear in several directories or in old entries.

A Python helper can display candidate ASCII names from a raw block.

```python
# Extract printable ASCII strings from a directory block. NOT_TESTED.
from pathlib import Path

image = Path("case-image.dd")
with image.open("rb") as handle:
    handle.seek(4096 * 100)
    block = handle.read(4096)

current = bytearray()
for byte in block:
    if 32 <= byte < 127:
        current.append(byte)
    else:
        if len(current) >= 4:
            print(current.decode("ascii"))
        current.clear()
if len(current) >= 4:
    print(current.decode("ascii"))
```

Objective: show printable strings in one block as a quick triage step. Dependencies: Python 3 standard library. Installation: system Python. Structure: collect printable bytes and print sequences of at least four characters. Key detail: the seek offset must be a real block boundary in the working copy. Execution: run from the case directory. Expected output: one candidate string per line. Error handling: a short read produces fewer results. Evidence integrity: input opens read-only. Limitations: the script does not decode UTF-16 names and cannot tell which strings are actual entries.

## Advanced Perspectives

Bulk path reconstruction should record confidence. Label a path as live, deleted-entry based, residue based, or inferred. A timeline that mixes these categories without labels can mislead a reviewer.

Large directories need special handling. Hash-tree directories and NTFS indexes store entries in structures optimized for lookup. A tool that reads only linear blocks may miss entries. Validate tool output against a synthetic directory with known names before relying on it.

Slack analysis can reveal names from long-gone entries. A directory block that was resized or rewritten may hold older entry bytes beyond the current end. Report such names as residue with an unknown date. Do not attach them to a specific event without correlation.

Copy-on-write systems preserve old directory maps in snapshots. A name can exist in several views with different targets. Report the snapshot or checkpoint when available. If the view is unknown, say so.

Encrypted file systems hide directory entries until unlock. The container-level metadata remains visible. After unlock with a known key, directory entries are part of the decrypted view and must be labeled as derived evidence. Cross-domain background belongs in `04-Cryptography/`.

Anti-forensic indicators include deliberately overwritten name bytes, entries with inconsistent lengths, and many duplicate names in slack. Legitimate operations can produce these patterns. Describe the observation and list plausible causes.

Research focuses on rebuilding broken parent chains, decoding mixed encodings, and validating parsers across file-system versions. Any new technique should be measured against generated images with known directory trees.

## Summary

Directory entries bind names to metadata records. Their bytes survive deletion more often than the live tree suggests. Strong analysis reads the correct layout, reconstructs paths one component at a time, labels residue as residue, and states uncertainty when a parent link is broken.

Continue with [[Files-and-Directories]] for the naming model, [[Inodes]] for the record side of the mapping, and [[Deleted-Files]] for the recovery workflow.

## Entry Analysis in Practice

The following example is invented for teaching. It shows how raw directory bytes become a reported artifact.

An examiner has a synthetic ext4 image. The tool listing shows a deleted entry with inode number 61120 and a reconstructed path `/finance/budget-notes.txt`. The examiner does not accept the path at once. She records the tool, version, and the fact that the entry was marked deleted.

She locates the directory block in a hex view. The entry begins with a little-endian inode number. The next two bytes give the total record length. The following byte gives the name length. The file-type value identifies a regular file. The name bytes follow. She records each field with its byte offset.

She checks the record length chain. The sum of entry lengths must reach the end of the valid directory data. If an entry length is zero or points beyond the block, the parser may be misaligned. In this image the chain is consistent. That supports the observation that the entry belongs to this directory block.

She checks the name bytes. They are intact ASCII characters. The length field matches the number of bytes before the next entry. She records the name exactly, including case. She does not normalize it to lower case because case may matter on the original platform.

She checks the parent. The directory block belongs to inode 61000. A live entry in the root references inode 61000 with the name `finance`. The root entry is live. The reconstructed path is now supported by three observations. She still labels the name source as deleted entry residue.

She reads inode 61120. The inode's recorded size and extents support recovery. She extracts the file into an output directory and records its digest. The report links the digest to the inode number and the recovered name.

### When the Chain Breaks

Real entries are often damaged. A name may be partly overwritten by a new entry. The record length may be inconsistent because the directory was resized. The parent inode may have been reused. Each break reduces the confidence of the path.

When a break occurs, report the components that are known. A parent identifier with an unknown name is better than a guessed path. A name with an unknown parent is better than a fabricated directory. State exactly which step failed.

### NTFS Name Copies

NTFS gives an examiner two name sources. A directory index entry holds a name. The file record holds one or more `$FILE_NAME` attributes. Both can survive deletion. Their times can differ.

If the two names differ, list both with their namespace flags. A short DOS name and a long Windows name can refer to the same file. They are not evidence of two files. If the times differ, record both and mention rename or cross-volume move as possible causes. Do not choose one as correct without more evidence.

### FAT Long Names

Long names in FAT are stored in entries that precede the short entry. Each piece holds part of the name in Unicode. A checksum ties the pieces to the short name. After deletion, the short entry is marked while the long-name pieces may remain.

A recovery report should state whether the checksum validated. A valid checksum supports that the pieces belong together. A failed checksum means the pieces may be residual from another file. Report the name as uncertain in that case.

### Slack and Residual Names

Directory blocks have unused bytes. Those bytes can hold entries from earlier states of the directory. A raw string search often finds names that a structured parser skips. Such names are residue with unknown timing.

Record the byte offset of every residual name. Record the block number and the file system view if snapshots exist. Do not attach a residual name to a live file without a reference that links them.

### Validation Checklist

A short checklist supports consistent work. Confirm the directory layout from feature flags. Confirm the record length chain. Confirm the name length and encoding. Confirm the inode reference resolves. Confirm the parent chain step by step. Record the source of each component. Label the final path as live, deleted-entry based, residue based, or partial.

## Questions and Answers

What does a directory entry store? A name, a type hint, and a reference to a metadata record. It does not hold file content. In ext4 the reference is an inode number.

Why can a deleted name still be read? Deletion marks an entry as unused rather than erasing its bytes. The name remains until something overwrites that part of the directory block.

How is a path reconstructed? Walk upward through parent directories one entry at a time until the root is reached. Any broken link makes the path partial.

What is a record length chain? Each ext4 entry records its own total length, so the next entry can be found. A broken chain means the parser may be misaligned.

Why are NTFS names sometimes duplicated? A file can have a short DOS name and a long Windows name. Both are valid. Report each with its namespace and note that they refer to one file.

What does a FAT long-name checksum do? It ties long-name entries to a short entry. A failed checksum means the pieces may come from different files.

Can a name in slack be dated? Not from the entry itself. Use directory times, journals, or other sources as weak brackets. Report the timing as unknown when no source supports it.

Why label the name source? A live entry and a deleted entry carry different confidence. A reviewer needs that distinction before accepting a path.

## Practice Scenarios

A learner records a live directory listing, deletes a file, and then reads the raw directory block. The deleted entry still shows the name and inode number. The learner compares the raw bytes with the listing and explains why the tool moved the entry into a deleted category.

A second learner tests a large directory that uses a hash index. A simple raw scan misses entries that a structured parser finds. The learner records that the layout controls tool coverage and validates the tool against a generated directory before case work.

A third learner finds two names referencing one inode. She checks the link count and reports a hard link. When one name is deleted, the count drops and the other name remains valid. The content is still available.

A fourth learner finds a UTF-16 name in an NTFS index. A byte-level tool shows interleaved null bytes. The learner decodes it correctly and records the encoding assumption. Without that step, the name would have appeared as garbage.

## References

- [ext4 documentation in the Linux kernel](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — Linux kernel documentation. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit community. Accessed 2026-11-27.
- [Microsoft NTFS technical documentation](https://learn.microsoft.com/en-us/windows/win32/fileio/file-systems) — Microsoft. Accessed 2026-11-27.
- [FAT file system specification](https://learn.microsoft.com/en-us/windows/win32/fileio/exfat-specification) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
