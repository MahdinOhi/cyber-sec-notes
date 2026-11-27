---
title: Files and Directories
aliases:
  - Files and Directory Structures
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

# Files and Directories

> [!info]+ Key idea
>
> A directory is a mapped list of names, not a folder that physically contains files. Understanding that mapping explains why names can vanish while content survives, and why paths must be reconstructed from metadata.

## Introduction

Users think of files as documents inside folders. A file system thinks differently. It stores records that describe data and separate structures that map names to those records. A directory is one of those structures. It is a special file whose content is a list of name-to-record mappings.

This note explains how files and directories are modeled, how names and paths are stored, and what remains after ordinary operations. It prepares the ground for [[Directory-Entries]], [[Inodes]], and [[Deleted-Files]].

> [!note]+ Terminology
>
> A path is a string that identifies a location in a directory tree. An absolute path starts at the root of the volume. A relative path starts at the current directory. A name is one component of a path.

## Fundamentals

A regular file is a named sequence of bytes. The file system does not interpret those bytes. It stores them in blocks and records which blocks belong to the file. Applications give the bytes meaning as text, images, or executable code.

A directory maps names to file records. In Unix-like systems, each directory entry contains a name and an inode number. In NTFS, directory entries are index entries inside an index structure. In FAT, a directory is a table of 32-byte records. In every case, the directory holds references, not the file content.

The root directory is the starting point of the tree. From it, paths descend through subdirectories. A path such as `/home/lab/report.txt` describes a chain of directories and a final file name. The file system resolves each component in turn.

Special file types exist beyond regular files. A directory is one. A symbolic link is a file whose content is a path to another object. A hard link is an additional directory entry that points to the same metadata record. Device files, sockets, and named pipes appear in Unix-like systems. Each type leaves different traces in metadata.

Names have rules. FAT historically used an 8.3 form with a short name and a three-character extension. Long names are stored in extra directory entries. NTFS and ext4 support long names with different limits and character rules. Many systems are case-sensitive; NTFS is case-preserving but often case-insensitive in normal use. These rules affect how a carved name should be interpreted.

Deletion usually changes the directory, not the content. The entry may be marked unused, removed from an index, or have its first character overwritten. The metadata record and data blocks may stay. Recovery therefore needs both structures: the data record for content and the directory remnants for name and path.

## Technical Internals

A Unix-like directory entry is small. It stores an inode number, an entry length, a name length, a file-type hint, and the name bytes. Entries are packed into directory blocks. When an entry is deleted, its length is often added to the previous entry's length so the space is skipped. The name bytes may remain in the raw block even though the entry is no longer live. That is why a raw hex view can reveal a deleted name.

The inode number is the key that links a name to metadata. An inode holds size, times, ownership, and block pointers. Several directory entries can reference one inode. That is how hard links work. The inode keeps a link count that records how many names point to it. When the count reaches zero, the inode may be freed.

ext4 uses different directory layouts depending on features. Linear directories store entries one after another. Hash-tree directories use hashed indexes for large directories. An examiner must know which layout is in use before interpreting raw entries. The superblock feature flags provide that information.

NTFS stores names as attributes within Master File Table records. A `$FILE_NAME` attribute holds the name, its length, a namespace flag, and timestamps specific to that name. A file can have more than one `$FILE_NAME` attribute, for example a short DOS name and a long name. NTFS also stores name entries in directory indexes. The same name can therefore appear in more than one structure, and the copies may have different times.

FAT uses 32-byte directory entries. A short entry holds the name, extension, attributes, starting cluster, and file size. A long file name is stored in one or more preceding entries of a special type. Deleting a file marks the short entry with a special leading byte. Long-name entries may remain intact, which helps path reconstruction.

Copy-on-write systems use different structures. APFS stores file names and records as objects in a tree. A directory is a key-value map from names to object identifiers. A snapshot may hold an older version of that map. Btrfs uses extent-backed b-tree nodes. In both systems the idea of a name-to-object mapping remains, but the storage layout differs sharply from linear directory blocks.

Paths are resolved one component at a time. The operating system reads the root record, finds the next name in its directory, obtains the child record, and repeats. A path is therefore a derived result, not a single stored string. Carving tools that report a full path have reconstructed it from multiple structures.

## Forensic Analysis

Reconstructing a deleted file's path is a multi-step task. First, find the deleted directory entry and read its name bytes. Second, identify the parent directory record. Third, repeat upward until the root is reached. Fourth, join the components. Any broken link in that chain produces an incomplete path.

Observation and interpretation must stay separate. A name in a raw directory block is an observation. The statement that a file with that name existed at that path is an interpretation that depends on intact parent records. The statement that a person placed it there is unsupported without more evidence.

Directory entries have their own timestamps in some file systems. ext4 directory entries do not carry times, but the inode of the directory does. NTFS `$FILE_NAME` attributes carry creation, modification, and change times that can differ from `$STANDARD_INFORMATION` times. Those differences can indicate a rename or a copy operation. They can also result from normal cross-volume moves.

Name residue has limits. A long file name can survive while the short entry is overwritten. A name can be split across entries whose order is no longer obvious. A name can be repeated in unallocated space from an older file with the same name. Without all linking structures, an examiner cannot assign residue to a particular version.

Multiple names create ambiguity. A hard link gives two paths to the same content. A symbolic link gives one path whose content is another path. A carved name may belong to either case. The file-type hint in a directory entry helps, but it can be stale. Check the metadata record before classifying.

Directory changes are strong event indicators. A new entry suggests creation or rename into that directory. A removed entry suggests deletion or rename out. A changed parent reference suggests a move. Each event can have several innocent explanations, so correlate with other artifacts before reporting a conclusion.

Reliability varies. Directory structures are precise about the current tree. Deleted entries are less reliable because their bytes may be partially overwritten. Reconstructed paths are weaker still when parent records are gone. Report a path as partial when any component is inferred.

## Practical Implementation

The examples below are illustrative and have not been executed for this document. Validation status: NOT_TESTED. Use a working copy, never an original image.

```bash
# List directory entries with full paths, including deleted ones
fls -r -p case-image.dd > output/all-paths.txt
fls -r -d -p case-image.dd > output/deleted-paths.txt
```

Purpose: reconstruct paths from directory structures. `-r` recurses, `-p` prints paths, and `-d` limits output to deleted entries. Expected output is one path per line with a metadata marker. A missing path component appears as a placeholder. A parse error suggests an unsupported directory layout.

```bash
# Inspect the directory entry and inode for one deleted file
istat case-image.dd 41237
icat case-image.dd 41237 > output/file-41237.bin
```

Purpose: read the metadata record and extract content by inode number. Expected output is a record followed by a recovered file. Compare the recovered size with the size in the record.

A Python script can search a raw image for name-like byte strings and report their offsets.

```python
# Search an image for a known name and report byte offsets. NOT_TESTED.
from pathlib import Path

image = Path("case-image.dd")
needle = b"project_notes.txt"
data = image.read_bytes()

positions = []
start = 0
while True:
    found = data.find(needle, start)
    if found == -1:
        break
    positions.append(found)
    start = found + 1

for offset in positions:
    print(f"offset {offset} (0x{offset:x})")
```

Objective: locate name residue in raw bytes. Dependencies: Python 3 standard library. Installation: system Python. Structure: read the image, repeatedly find the byte string, and print each offset in decimal and hexadecimal. Key function: `bytes.find` with a moving start position finds all occurrences. Execution: run on a small working copy to keep memory use reasonable. Expected output: one line per occurrence. Error handling: no occurrences produce no output; add a count if desired. Evidence integrity: the image opens read-only. Limitations: the script does not know which occurrence belongs to which directory, and it loads the whole image into memory.

## Advanced Perspectives

Automation should preserve the distinction between names recovered from live entries and names recovered from residue. A timeline tool that merges them without a source label can mislead. Store a source field for every path: live directory, deleted entry, name residue, or carved header.

Cross-volume moves complicate names. When a file moves between volumes with different naming rules, a new name entry may be created and the old name may remain in a journal or index. NTFS name attributes from different namespaces can preserve both a short and a long name. Report both and state which one the live tree used.

Large directories change parsing. Hash-tree directories in ext4 and index structures in NTFS are optimized for lookup, not for simple linear reading. A parser that ignores the index may miss entries. Validate tool output against a known synthetic directory before trusting it on case data.

Snapshots add another dimension. A name present in a snapshot may not appear in the live tree. The same inode may have different names in different snapshots. An examiner should name the snapshot or checkpoint when reporting a recovered path.

Anti-forensic indicators include deliberately overwritten name bytes, names split across damaged entries, and many duplicate names placed in unallocated space. These patterns can also arise from ordinary churn. Describe the pattern and list plausible explanations instead of asserting intent.

Research continues on reconstructing paths from partial directory remnants. Techniques use inode reference counts, parent pointers where available, and journal records to rebuild broken chains. Every technique should be measured against generated datasets with known ground truth before it is used in a finding.

## Summary

Files and directories are separate structures joined by references. Names live in directories. Content lives in blocks described by metadata records. Deletion often breaks the reference while leaving both sides intact. Recovery and path reconstruction depend on how much of that mapping survives.

Continue with [[Directory-Entries]] for entry layouts, [[Inodes]] for metadata records, and [[Deleted-Files]] for the full deletion and recovery sequence.

## Worked Path Reconstruction

A worked example makes the mapping concrete. The facts below are invented for teaching.

An examiner finds a deleted name in a raw ext4 directory block. The bytes read `budget-notes.txt`. Beside the name, the entry stores inode number 77120. This is an observation from one structure. The examiner records the byte offset of the block and the raw entry bytes before interpreting anything.

The examiner reads inode 77120. The inode reports a logical size of 8192 bytes, a link count of zero, and two extents. The link count is consistent with deletion. The extents point to blocks that still contain data. The examiner extracts the content into an output directory and records its digest.

Now the examiner reconstructs the path. The directory block that held the deleted entry belongs to a directory with inode 77000. The examiner reads inode 77000 and finds that it is a directory. A search of its parent directory finds a live entry named `finance` that references inode 77000. The parent of that directory is the root. The reconstructed path is `/finance/budget-notes.txt`.

Each link in that chain is checked. The examiner confirms that the name bytes are intact, that the inode number in the entry matches the inode read, that the parent entry is live, and that the root is correctly identified. If any link were broken, the report would say partial path and list the known components.

The examiner then asks what the path supports. It supports the statement that a file with that name was linked from that directory at some point. It does not support a claim about who created the file. It does not prove that the file was deleted by a user. The inode times are recorded separately with a timezone statement.

### Special Cases

Hard links break the assumption that one inode has one path. Two entries in different directories can reference inode 77120 with different names. Both names are valid paths to the same content. A report should list both and state that they are hard links. The link count in the inode provides a check. If the count is two and only one live entry is found, the second entry may be deleted or in another directory that was not examined.

Symbolic links add a different twist. The entry points to a file whose content is a path string. Recovering the link file gives a string, not the target content. The target may exist, may have been deleted, or may be outside the image. Report the recovered string and do not assume the target was present.

Renames leave overlapping evidence. A rename may create a new entry and mark the old one deleted. Both names may appear in raw blocks. Without times on the entries themselves, the examiner cannot tell which name was current last. Directory times and journal records can help, but they are separate artifacts with their own limits.

Long names in FAT span several entries. A deleted short entry may leave the long-name entries intact. The checksum in those entries can confirm that the pieces belong together. If the checksum fails, the pieces may come from different files. Report the name as uncertain.

### Validation Checklist

A short checklist keeps path reconstruction honest. Confirm the file-system layout before reading raw entries. Confirm the entry length chain so the parser is not reading shifted bytes. Confirm that each inode number resolves to a record of the expected type. Confirm that each parent directory entry is live or note that it is deleted. Record the source of every component. State the confidence of the final path.

A path built from residue is weaker than a live path. A path with a missing component is partial. A path from a carved header is not a path at all. These categories should never share one column without a label.

## Questions and Answers

Does a directory physically contain its files? No. It holds names and references. The content lives in blocks described by metadata records. This separation explains why names can vanish while content survives.

What is a hard link? An additional directory entry that points to the same metadata record. Both names are valid paths. The link count in the record provides a check.

What is a symbolic link? A file whose content is a path string. Recovering it gives the string, not the target content. The target may be absent from the image.

Why can a path be incomplete? Path reconstruction walks up through parent records. A deleted or reused parent breaks the chain. Report the known components and say which step failed.

Can the same name belong to two files? Yes. A name can be reused after deletion. Two directories can hold the same name. Without linking structures, residue cannot be assigned to a specific version.

Do short and long names describe one file in FAT? Often yes. Long-name entries precede the short entry and carry a checksum. A failed checksum means the pieces may be unrelated.

How should a recovered name be reported? Give the exact bytes, the encoding assumption, the source structure, and the confidence of the path. Do not normalize case without noting the platform rule.

## Practice Scenarios

A learner builds a synthetic tree with three directories and ten files. She deletes one file and records which directory entry held its name. A tool recovers the content by inode number. She then reconstructs the path from the parent chain and compares it with the original path she recorded before deletion. The exercise shows how much of a path depends on parent records.

A second learner tests hard links. He creates two names for one inode, deletes one name, and examines the remaining entry. The link count drops from two to one. The content stays available. He reports both original paths and states that one name no longer exists in the live tree.

A third learner copies a volume between hosts and observes that name times changed. She does not treat the change as suspicious. She records the copy operation as a plausible cause and checks other fields for corroboration.

A fourth scenario uses FAT long names. A long name survives above a marked short entry. The checksum validates, so the learner reports the name with reasonable confidence. When the checksum fails in a second case, the name is reported as uncertain.

## References

- [ext4 documentation in the Linux kernel](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — Linux kernel documentation. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit community. Accessed 2026-11-27.
- [Microsoft NTFS technical documentation](https://learn.microsoft.com/en-us/windows/win32/fileio/file-systems) — Microsoft. Accessed 2026-11-27.
- [APFS reference](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/APFS_Guide/Introduction/Introduction.html) — Apple. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
