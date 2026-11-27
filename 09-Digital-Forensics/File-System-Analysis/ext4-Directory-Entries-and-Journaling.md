---
title: ext4 Directory Entries and Journaling
aliases:
  - ext4 Directory Entries
  - ext4 JBD2 Journal
tags:
  - digital-forensics
  - file-system-analysis
  - ext4
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: NTFS ext4 APFS Internals
difficulty: advanced
---

# ext4 Directory Entries and Journaling

> [!info]+ Key idea
>
> ext4 stores names in directory entries that point to inode numbers, and it protects metadata changes with the Journaling Block Device version 2 (JBD2). Deleted entries and journal transactions can preserve names and inodes long after a file disappears from a listing.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Replaying a journal or running a repair tool changes metadata and must happen only on a working copy.

---

## 1. Fundamentals: Names and Change Protection

An ext4 directory is a special file whose data blocks contain directory entries. Each entry stores a name and the inode number it points to. The inode holds the metadata and block map. This split means that recovering a name requires reading directory blocks, while recovering content requires reading the inode. An examiner often needs both.

Small directories use a linear list of entries. Large directories use a hashed tree called htree (a tree indexed by a hash of the file name). The htree accelerates name lookup. For forensics, both forms matter because deleted entries can survive in unused space inside directory blocks.

JBD2 is the logging layer used by ext4. Before ext4 changes metadata, it writes a transaction to the journal. After a crash, the journal is replayed so the file system returns to a consistent state. The journal can contain copies of inodes, directory blocks, and bitmaps. Those copies can preserve older metadata states, which makes the journal a forensic source.

The general journaling concept is covered in [[Journaling]], and directory entries are introduced in [[Directory-Entries]]. This note focuses on the ext4 implementation.

### 1.1 Terminology

| Term | Meaning |
|---|---|
| Directory entry | Structure that maps a name to an inode number |
| rec_len | Length of a directory entry, used to walk the block |
| htree | Hash-indexed directory tree for large directories |
| JBD2 | Journaling Block Device version 2, the ext4 journal layer |
| Transaction | Group of metadata changes committed together |
| Descriptor block | Journal block that lists the blocks in a transaction |
| Commit block | Journal block that marks a transaction complete |
| Internal journal | Journal stored in inode 8 of the file system |
| External journal | Journal stored on a separate device |

### 1.2 A simple example

A user creates `/home/user/notes.txt`. ext4 creates an inode for the file and adds a directory entry named `notes.txt` in the data blocks of `/home/user`. The entry stores the inode number. The inode stores size, timestamps, and extents. When the user deletes the file, ext4 marks the directory entry inactive, sets the inode deletion time, and clears bitmap bits. The entry bytes and inode usually remain.

If the system crashes while a rename is in progress, JBD2 may replay part of the transaction. The journal may contain both the old and new name. The examiner can read the journal on a working copy and reconstruct the sequence.

---

## 2. Technical Internals

### 2.1 Directory entry layout

A standard ext4 directory entry has this layout:

| Field | Size | Meaning |
|---|---:|---|
| Inode number | 4 bytes | Inode the entry points to, zero means free |
| Record length | 2 bytes | Distance to the next entry in the block |
| Name length | 1 byte | Length of the name |
| File type | 1 byte | Type code such as regular file or directory |
| Name | variable | Name bytes |

Every directory begins with two fixed entries. The entry named `.` points to the directory's own inode. The entry named `..` points to the parent inode. Their presence is a quick validation check.

A parser walks the block by adding the record length to the current offset. When it reaches an entry with inode zero, the slot is free. The bytes of the old name may still be there. When an entry is deleted, ext4 either sets its inode to zero or increases the previous entry's record length to cover it. Both patterns occur. An examiner should examine raw directory blocks rather than relying only on a tool that hides free entries.

### 2.2 Linear and hashed directories

```mermaid
flowchart TD
  DIR["Directory inode"] --> SMALL["Linear directory blocks"]
  DIR --> LARGE["Hashed htree directory"]
  SMALL --> E1["Dot entry"]
  SMALL --> E2["Dot-dot entry"]
  SMALL --> E3["File entries"]
  LARGE --> ROOT["dx_root with hash header"]
  ROOT --> NODE["dx_node index blocks"]
  NODE --> LEAF["Leaf directory blocks"]
  LEAF --> E4["File entries"]
  E3 --> DEL["Deleted entries remain"]
  E4 --> DEL
```

The diagram shows that a small directory is a linear list of entries, while a large directory is a hash tree with index nodes and leaf blocks. Deleted entries can remain in both.

### 2.3 Hashed trees

When a directory grows beyond a block, ext4 may enable the `dir_index` feature and build an htree. The root block contains a special header with a fake dot entry and dot-dot entry followed by hash index information. Index nodes contain pairs of hash values and block numbers. Leaf blocks hold normal directory entries ordered by hash.

The htree structure matters in forensics because deleted entries in leaf blocks can be recovered by carving. A parser that only follows active index entries may miss free slots. Also, a rename in a hashed directory may move an entry to a different leaf block, leaving remnants in the old block.

### 2.4 Journal architecture

The internal journal is usually inode 8. An external journal lives on another device and is referenced by the superblock's journal UUID. The journal begins with a journal superblock that records the journal sequence number, block size, and start of the log. After that, the journal is a circular sequence of transactions.

A transaction contains three parts. First, a descriptor block lists the blocks that will be written and gives each a tag. Second, the data blocks contain the new metadata content. Third, a commit block marks the transaction complete and includes a sequence number and checksum. JBD2 may write several transactions before the journal wraps.

### 2.5 Journaling modes

| Mode | Behaviour | Forensic effect |
|---|---|---|
| Journal | Metadata and data are written to the journal | File content may appear in journal blocks |
| Ordered | Metadata is journaled, data is written before commit | Metadata copies remain, data usually not in journal |
| Writeback | Metadata is journaled, data order is not guaranteed | Weaker ordering guarantees |

Ordered is the common default. In this mode the journal preserves metadata but not file data. An examiner should not assume that file content is present in the journal. A file's name and inode can be present while its content is not.

### 2.6 Journal forensic value

Journal blocks can contain copies of inodes, directory blocks, block bitmaps, and inode bitmaps. A deleted inode may be present in an older transaction. A renamed file may have both old and new names in different transactions. Because transactions have sequence numbers, the examiner can order them.

The journal is circular. Old transactions are overwritten as new ones are written. A short journal on a busy system may hold only minutes of activity. An examiner should acquire the image quickly and record the journal size.

---

## 3. Forensic Analysis of Directory Entries and Journal

### 3.1 Observable evidence

The examiner observes directory entry names, inode numbers, record lengths, file types, free slots with remnants, htree index blocks, journal transaction sequence numbers, and journaled metadata blocks. These are observations from the working copy.

### 3.2 Artifact creation and storage

Directory entries are created when a file or directory is created and removed or modified on deletion or rename. Journal transactions are written before metadata changes. Bitmaps and inodes are copied into the journal. Deletion does not erase directory entry bytes or journal history beyond normal reuse.

### 3.3 Recovery methods

Recovery begins by parsing all directory blocks, including free entries. Names from free entries are matched with deleted inodes by inode number. The examiner then parses the journal, grouping blocks by transaction sequence. Journaled directory blocks can reveal names that no longer exist in the live tree. Journaled inodes can reveal timestamps and block maps from before deletion.

A useful technique is to hash each journaled metadata block and compare it with the current block. A difference shows a state change. The examiner can reconstruct the order of changes from transaction sequence numbers.

### 3.4 Supported conclusions

A directory entry supports the conclusion that a name referred to an inode at the time the block was written. A free entry with a name supports the conclusion that the name once existed. A journaled inode supports the conclusion that the inode held those values at a recorded transaction. A journaled directory block supports the conclusion that the file system wrote that directory state.

### 3.5 Unsupported conclusions

A directory entry does not prove who created the file. A journal transaction does not prove the wall-clock time of an event unless the clock is verified. A rename in the journal does not prove intent. A free entry does not prove that the file was deleted rather than moved. A journaled inode does not prove that its blocks still hold original content.

### 3.6 Alternative explanations

A free entry can result from deletion, a move, a rename, or a failed create. A name in the journal can result from a normal application operation. A missing journal can result from a small size, a wrap, or an external journal that was not acquired. A journal transaction that disagrees with the current file system can result from a crash or a repair. Each alternative should be recorded.

### 3.7 Reliability and limitations

Directory parsing is reliable when record lengths are valid and when the dot entries validate the block. Journal parsing is reliable when transaction checksums validate. Limitations include htree complexity, journal wrap, and tool support for newer checksum features. On solid-state drives, old journal blocks may be discarded.

### 3.8 Correlation

Correlate directory entries with inode numbers and inode deletion times. Correlate journal transactions with bitmap changes and with system logs. A deleted inode, a free directory entry with the same inode number, and a journal transaction showing the deletion form a strong chain of observations.

---

## 4. Practical Implementation

### 4.1 Environment

Use a Linux laboratory system with `e2fsprogs` and The Sleuth Kit. Work on a working copy. All commands are reference syntax. Validation status for all code is `NOT_TESTED`. Output is illustrative.

### 4.2 Listing directory entries

```bash
# Purpose: list entries in a directory by inode number
debugfs -R 'ls -l <2>' /cases/CASE-0001/working/ext4.img > /cases/CASE-0001/output/root_dir.txt

# Purpose: list allocated and deleted names with The Sleuth Kit
fls -r -p -d /cases/CASE-0001/working/ext4.img > /cases/CASE-0001/output/fls_ext4.txt
```

`debugfs` reads the directory named by inode 2, usually the root. `fls` lists names including deleted entries. Expected illustrative output from `fls` shows a leading asterisk for deleted entries. Interpretation: match the inode number from a deleted entry to a deleted inode found with `istat`.

Errors include a wrong inode number and a hashed directory that the tool cannot fully reconstruct. Limitation: `debugfs` may hide free entries.

### 4.3 Inspecting the journal

```bash
# Purpose: print journal information for the internal journal in inode 8
debugfs -R 'stat <8>' /cases/CASE-0001/working/ext4.img > /cases/CASE-0001/output/journal_inode.txt

# Purpose: dump journal blocks for review
debugfs -R 'logdump -i <8>' /cases/CASE-0001/working/ext4.img > /cases/CASE-0001/output/journal_dump.txt
```

Expected illustrative output includes the journal inode fields and a list of transaction sequence numbers with block ranges. Interpretation: a transaction that contains a directory block is a candidate source of recovered names. Limitation: `logdump` is version dependent and may not decode checksums on all builds.

### 4.4 Parsing directory entries with Python

```python
# Objective: walk directory entries in a raw directory block
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import struct
from pathlib import Path

IMAGE = Path("/cases/CASE-0001/working/ext4.img")
BLOCK_SIZE = 4096
block_number = 9210

with IMAGE.open("rb") as handle:
    handle.seek(block_number * BLOCK_SIZE)
    block = handle.read(BLOCK_SIZE)

pos = 0
while pos + 8 <= BLOCK_SIZE:
    inode, rec_len = struct.unpack_from("<IH", block, pos)
    name_len = block[pos + 6]
    file_type = block[pos + 7]
    if rec_len < 8 or pos + rec_len > BLOCK_SIZE:
        print("invalid_record_length at", pos)
        break
    name = block[pos + 8:pos + 8 + name_len].decode("utf-8", errors="replace")
    state = "deleted_or_free" if inode == 0 else "active"
    print("inode", inode, "name", repr(name), "type", file_type, state)
    pos += rec_len
```

The script reads a directory block and walks entries using record length. It prints inode number, name, file type, and state. Interpretation: an entry with inode zero is free and may be a deleted name. Error handling stops on invalid record lengths. Evidence integrity: the image is read only. Limitation: the block number must be known from the inode's extent tree.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline should parse every directory block, including free slots, into a table of names and inode numbers. It should parse the journal into transactions and store journaled blocks with their sequence numbers. Joining by inode number reveals names that no longer exist in the live tree. Hashing raw entries allows deduplication.

Automation must handle htree directories and metadata checksums. A parser that ignores free slots will miss deleted names. A parser that ignores checksums may accept corrupted transactions.

### 5.2 Timeline construction

Directory entries do not carry their own timestamps. The inode supplies times, and the journal supplies transaction order. A timeline builder can place a name change between two transaction sequence numbers. The wall-clock time must come from other sources. The examiner should label journal-derived order as a sequence, not a precise time.

### 5.3 Cross-source correlation

Correlate recovered names with deleted inodes, journal transactions, and application logs. A name found in a free directory entry and in a journal transaction with the same inode number is strong evidence. Correlate transaction sequence with bitmap changes to infer allocation events.

### 5.4 Encrypted and damaged volumes

LUKS blocks parsing until unlocked. Ext4 encryption may leave directory names visible while hiding file content. A damaged journal can still yield readable transactions if the parser skips bad blocks. Replay must happen on a working copy. Replayed results are derived evidence.

### 5.5 Anti-forensic indicators

Indicators include directory blocks with names systematically erased, journals that are missing or unusually small, transaction sequences with gaps, and names in the journal that do not appear in the directory tree. These can also arise from secure deletion tools, log rotation, or normal churn. A baseline is essential.

### 5.6 Research and emerging work

Research focuses on recovering directory entries from journal blocks, validating htree structures after deletion, and estimating transaction time from system logs. New ext4 features add checksums and flags. Reference tables need regular review. Deterministic parsing should remain the standard, with heuristics used only for triage.

---

### Worked Example: A Deleted Name in a Directory Block

This example is illustrative. The examiner reads a 4096-byte directory block from a working copy. The first entry has inode 2, record length 12, name length 1, file type 2, and name `.`. The second entry has inode 2, record length 12, name length 2, file type 2, and name `..`. These two entries validate the block as a directory block.

The third entry has inode 12, record length 32, name length 9, file type 1, and name `keep.txt`. The fourth entry has inode 0, record length 24, name length 10, file type 1, and name `gone.txt`. An inode value of zero marks the slot as free. The examiner records the name as a deleted directory entry. The interpretation is that a name `gone.txt` once occupied this slot. The examiner does not claim that a person deleted it.

The examiner reads inode 13, because the deleted entry may have pointed to it before the inode field was cleared. Inode 13 has a nonzero deletion time and a link count of zero. Its size and extent tree are intact. The examiner now has two observations that fit together. The directory block preserves the name, and the inode preserves the metadata. The conclusion that a file named `gone.txt` existed is stronger than either source alone.

The examiner then parses the journal. A transaction with sequence number 440 contains a metadata block whose bytes match this directory block except for the inode field of the fourth entry. In the journaled copy, that field is 13. This confirms the link between the name and inode 13. The examiner records the journal as a third source and notes its sequence number as an ordering clue.

### Journal Modes and What They Preserve

The journaling mode determines what appears in journal blocks. In journal mode, both metadata and data are written to the journal. File content may therefore be present. In ordered mode, metadata is journaled and file data is written before the commit. The journal preserves the metadata but not the data. In writeback mode, ordering is weaker. An examiner should not assume that content is present in the journal. The mode can be recorded from the file system mount configuration when that information is available.

A transaction is written in three parts. The descriptor block lists the blocks that will change. The data blocks hold the new metadata. The commit block closes the transaction with a sequence number. An examiner who finds a descriptor block can list the blocks in the transaction. An examiner who finds a commit block can order the transaction. A transaction without a commit block may be incomplete and should be reported as such.

### Hashed Directory Challenges

Large directories use an htree. The root block contains a header with hash information. Index nodes point to leaf blocks. Leaf blocks hold normal directory entries. A parser that follows only active index entries can miss free slots in leaf blocks. An examiner who wants deleted names should parse all leaf blocks, including slots with inode zero.

A rename in a hashed directory can move an entry from one leaf block to another. The old leaf may keep the previous name in a free slot. The examiner can find both the old and new name by parsing all leaves. The htree order does not give time order. Time must come from inode timestamps or journal sequence numbers.

### Journal Wrap and Recovery Limits

The journal is a circular buffer. When it fills, old transactions are overwritten. A busy volume may hold only a few minutes of changes. An examiner who needs older changes should look at snapshots, backups, or older file versions. Absence of a transaction does not prove that no change occurred.

Replaying a journal on a working copy can restore consistency, but it changes metadata. The result is derived evidence. The examiner should keep the original working copy unchanged and make a second copy for replay. Both copies should be hashed and labelled.

### Field Reference and Interpretation Limits

The table below lists the fields used in directory and journal analysis. Each value is an observation.

| Source | Field | Forensic use | Limit |
|---|---|---|---|
| Directory entry | Inode number | Joins a name to metadata | Zero marks a free slot |
| Directory entry | Record length | Walks the block | Bad length stops parsing |
| Directory entry | Name length | Locates the name | Must stay inside record length |
| Directory entry | File type | Gives a type hint | May be unknown on older formats |
| Directory block | Dot entry | Validates the block | Present only in directory blocks |
| Journal | Transaction sequence | Orders changes | Not a wall-clock time |
| Journal | Descriptor tags | Lists changed blocks | Tags are not file names |
| Journal | Commit ID | Confirms a complete transaction | Missing commit means incomplete |
| Journal | Metadata block copy | Shows a previous state | May be overwritten quickly |

### Worked Example: A Rename Seen in Two Places

An examiner parses a directory block and finds an active entry `new.txt` with inode 60. A free slot in the same block contains the name `old.txt` with inode zero. The examiner records both as observations.

The journal contains transaction sequence 700 with a directory block where the entry has inode 60 and name `old.txt`. Transaction sequence 701 contains a directory block with the same inode and name `new.txt`. The examiner records the two journal states. Interpretation: the file system changed the name between those transactions. The examiner does not claim a person performed the rename.

The inode 60 change time is close to the journal sequence boundary. This supports the rename interpretation. The examiner records the timezone used for the timestamp conversion. The report lists the directory block, the free slot, and both journal transactions as separate sources.

### Journal Replay and Derived Evidence

Replaying a journal on a working copy restores consistency. It also changes metadata. The examiner should keep one working copy untouched and make a second copy for replay. Both copies should be hashed and labelled. Analysis results from the replayed copy must be described as derived evidence.

A replay can recover a file system to a consistent state after a crash. It can also apply changes that overwrite the older state the examiner wanted to see. The examiner should decide whether replay is useful before running it. In many cases, parsing the raw journal is safer than replaying it.

### Htree Validation Checklist

When a directory uses a hash tree, the examiner should validate four items. First, the root block must contain the header fields. Second, index node entry counts must be within the maximum. Third, each index entry must point to a block inside the file system. Fourth, all leaf blocks must be parsed, including free slots. A parser that follows only active entries will miss deleted names.

The hash value orders entries by name hash, not by time. The examiner should not infer event order from leaf position. Time comes from inode timestamps and journal sequence numbers.

### Writing the Finding

A directory and journal finding should list each name with its source block or transaction. It should state the inode number and whether the entry is active or free. It should give the journal sequence order separately from wall-clock time. It should list alternative explanations for each change. A statement that a file existed is supported by an entry. A statement that a person renamed it requires independent evidence.

### Common Examination Questions

Can a deleted directory entry give a creation time? No. The entry stores a name, inode number, record length, and file type. It does not store timestamps. The times come from the inode. If the inode was reused, the old times are lost. A journal transaction may hold an older copy of the inode and restore the times.

Can the journal prove a delete? Usually not. It can show a state where a name was present and a later state where it was absent. It can also show a state where an inode had a deletion time. That supports a file system deletion event. It does not identify the actor. A delete can be performed by a user, a script, a cleanup job, or an application.

Why might a name appear in a journal but not in any directory block? The journal is circular and can hold a state that was later overwritten on disk. A directory block may have been reused. The journal may also hold a block from a directory that was itself deleted. The examiner should report the name with the journal transaction as its source.

Why might two tools list different names for one inode? Hard links give one inode more than one name. A rename can leave a free slot in one block and an active entry in another. A parser that hides free slots will show fewer names. The examiner should parse raw directory blocks when the question concerns deleted or historical names.

Does a checksum failure mean the evidence was altered? No. A crash, a bad sector, or a parser that misreads a feature flag can produce the same result. The examiner should record the failure and look for another source of the same value. A conclusion about alteration needs multiple independent indicators.

What is the safest order of operations? Preserve the original image. Make a verified working copy. Parse the raw structures before any replay. Replay only on a second working copy when needed. Label every derived result. Record tool versions, command lines, and timezones. This order protects the evidence and makes the report reviewable.

## References

- [ext4 Data Structures and Algorithms](https://docs.kernel.org/filesystems/ext4/index.html) — Linux Kernel Documentation. Accessed 2026-11-27.
- [Journaling the Linux ext2fs Filesystem](https://docs.kernel.org/filesystems/ext4/journal.html) — Linux Kernel Documentation. Accessed 2026-11-27.
- [JBD2 documentation](https://docs.kernel.org/filesystems/jbd2/index.html) — Linux Kernel Documentation. Accessed 2026-11-27.
- [debugfs manual page](https://man7.org/linux/man-pages/man8/debugfs.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
