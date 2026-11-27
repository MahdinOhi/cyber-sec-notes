---
title: ext4 Metadata Lab
aliases:
  - ext4 Metadata Examination Lab
tags:
  - digital-forensics
  - file-system-analysis
  - ext4
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis Labs
difficulty: intermediate
---

# ext4 Metadata Lab

> [!info]+ Key idea
>
> In this lab you create a synthetic ext4 image, preserve it, and read its superblock, block group descriptors, bitmaps, inodes, and directory entries. You will explain how these structures support a finding and where they stop.

---

## Lab Title

ext4 Superblock, Block Group, and Inode Examination


## Objective

The objective of this lab is to practice ext4 metadata on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. You need basic Linux command-line skills and familiarity with hexadecimal notation. Python is used for a small parser.

## Estimated Completion Time

Three to four hours. Add an hour if you have not used `debugfs` before.

## Learning Objectives

After completing this lab you can:

1. Create a synthetic ext4 image in an isolated environment.
2. Preserve the image with identifiers, hashes, and a working copy.
3. Locate the primary superblock and identify the magic value.
4. Read block size, block count, feature flags, and group layout.
5. Find backup superblocks and explain why they exist.
6. Inspect an inode and explain the four core timestamps plus creation time.
7. Read directory entries and identify a deleted entry pattern.
8. Separate observation, interpretation, and assumption in a finding.


## Prerequisites

Understanding of files, directories and metadata. Read `[[File-System-Fundamentals]]` before starting.

## Background Scenario

A training organization supplies a small ext4 image with a known set of files. One file was deleted during setup. The exercise asks you to identify the file system layout, read the superblock, inspect an inode, and find evidence of the deleted file in a directory block.

The image contains no real personal data. All names and content are synthetic. The exercise is performed in a disposable Linux virtual machine.

## Evidence Description

The evidence is a raw image of 64 megabytes containing one ext4 file system. It uses 4096-byte blocks and 256-byte inodes. The setup creates a root text file, a subdirectory, and a second file that is deleted before acquisition.

The volume has a superblock at byte offset 1024. Group descriptors follow it. Block groups contain block bitmaps, inode bitmaps, inode tables, and data blocks. A journal may be created by default depending on the `mkfs.ext4` version. Record its presence rather than assuming it.

The image is a synthetic teaching artifact. It is not a real case image.

## Evidence Identifiers

| Field | Example value |
|---|---|
| Case identifier | CASE-FSA-2026-004 |
| Evidence identifier | EV-FSA-2026-004-EXT4 |
| Image file name | ext4_synthetic.img |
| Original location | `/cases/CASE-FSA-2026-004/original/` |
| Working copy location | `/cases/CASE-FSA-2026-004/working/` |
| Output location | `/cases/CASE-FSA-2026-004/output/` |
| Collector | Learner name or pseudonym |
| Collection date and time | Record local time and UTC |
| Timezone of collector | Record offset from UTC |
| Acquisition method | Locally generated synthetic image |
| Hash algorithm | SHA-256 |
| Hash value | Record after creation |
| Verification status | Record after verification |

## Authorization and Scope

Use only a disposable virtual machine or a local laboratory directory. Do not point commands at a real disk or system volume. Do not run `e2fsck` with write options on the original image. Do not mount the image read-write after setup.

The scope is metadata examination. You are not asked to recover deleted content from blocks, analyze the journal in depth, or examine encryption. If you extend the exercise, create a second synthetic image.

## Required Software

1. Linux virtual machine with at least 2 GB free space.
2. `e2fsprogs` for `mkfs.ext4`, `dumpe2fs`, and `debugfs`.
3. The Sleuth Kit for `fsstat`, `fls`, and `istat`.
4. Python 3.9 or newer.
5. `sha256sum` and `xxd`.
6. A text editor.

Install with the package manager. On Debian or Ubuntu, use `sudo apt install e2fsprogs sleuthkit xxd python3`. Record your distribution and version.

## Tool Versions

| Tool | Command to check | Example output | Your recorded version |
|---|---|---|---|
| Linux kernel | `uname -r` | 6.1.0 | Record |
| `mkfs.ext4` | `mkfs.ext4 -V` | 1.47.0 | Record |
| `dumpe2fs` | `dumpe2fs -V` | 1.47.0 | Record |
| `debugfs` | `debugfs -V` | 1.47.0 | Record |
| `fsstat` | `fsstat -V` | 4.12.0 | Record |
| Python | `python3 --version` | 3.11.2 | Record |

## Lab Architecture

```mermaid
flowchart TD
  A["Synthetic ext4 image"] --> B["Hash original"]
  B --> C["Verified working copy"]
  C --> D["dumpe2fs for superblock"]
  C --> E["debugfs for inode and directory"]
  C --> F["fls and istat cross-check"]
  C --> G["Python superblock parser"]
  D --> H["Structured notes"]
  E --> H
  F --> H
  G --> H
```

The diagram shows that four independent read paths are used. Agreement between them increases confidence.

## Dataset Source

The dataset is a synthetic ext4 image created locally in this lab. It is generated from empty space and short text strings. No third-party dataset or real personal data is used.

Public training images are available from NIST CFReDS and Digital Corpora. Verify availability and licensing before use. Do not substitute them for the synthetic image in this exercise.

## Dataset Licensing Information

The image is original synthetic data generated by the learner. No external data or copyrighted content is included. The learner controls its use. Tool licenses are separate. The Sleuth Kit, e2fsprogs, and Python are open-source projects with their own terms. Verify current terms on official project pages.

## Setup Instructions

1. Create case directories and a command log.
2. Create a 64 megabyte raw image with `dd`.
3. Format it with `mkfs.ext4` using 4096-byte blocks.
4. Mount the image, create a file and a directory, delete a file, and unmount.
5. Hash the original twice and create a working copy.
6. Run `dumpe2fs -h` and the full `dumpe2fs` on the working copy.
7. Inspect an inode with `debugfs`.
8. List directory entries and locate a deleted entry.
9. Parse the superblock with Python.
10. Cross-check with The Sleuth Kit.

Validation status for all code is `NOT_TESTED`. Output shown is illustrative and not captured.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Mount evidence images read-only with `norecovery` where the tool supports it.

## Evidence Preservation Instructions

After unmounting, treat the original image as evidence. Never mount it read-write and never run a write-enabled repair on it. Create the working copy and verify its hash before analysis. Keep all derived output in the output directory.

`debugfs` opens images read-write by default when given a writable file. Use the `-r` flag for read-only mode when your version supports it, or operate only on the working copy. Record the flag used.

## Step-by-Step Procedure

1. Record case and evidence identifiers.
2. Create and format the synthetic image.
3. Create and delete files, then unmount.
4. Hash the original and create the verified working copy.
5. Run `dumpe2fs -h` and record superblock fields.
6. Run full `dumpe2fs` and list backup superblock groups.
7. Use `fls` to find inode numbers and deleted entries.
8. Use `debugfs -R 'stat <inode>'` to inspect an inode.
9. Read the directory block that contains the deleted name.
10. Parse the superblock with Python and compare with `dumpe2fs`.
11. Write a finding with clear separation of observation, interpretation, and assumption.

## Commands and Code

Create the image.

```bash
mkdir -p /cases/CASE-FSA-2026-004/{original,working,output}
cd /cases/CASE-FSA-2026-004/original
dd if=/dev/zero of=ext4_synthetic.img bs=1M count=64 status=none
mkfs.ext4 -q -b 4096 -I 256 ext4_synthetic.img
mkdir -p /mnt/ext4_lab
mount -o loop ext4_synthetic.img /mnt/ext4_lab
printf 'synthetic ext4 root\n' > /mnt/ext4_lab/root_note.txt
mkdir -p /mnt/ext4_lab/docs
printf 'synthetic kept file\n' > /mnt/ext4_lab/docs/keep.txt
printf 'synthetic removed file\n' > /mnt/ext4_lab/docs/removed.txt
rm /mnt/ext4_lab/docs/removed.txt
umount /mnt/ext4_lab
```

Purpose: build a small ext4 volume with one deleted file. `-b 4096` sets block size. `-I 256` sets inode size. `-q` reduces output. `printf` writes short content.

Privileges: root or `sudo` for mount operations. Expected output is silent. Errors include a busy loop device and an invalid block size.

Preserve and parse.

```bash
cd /cases/CASE-FSA-2026-004/original
sha256sum ext4_synthetic.img | tee /cases/CASE-FSA-2026-004/output/original.sha256
cp ext4_synthetic.img /cases/CASE-FSA-2026-004/working/ext4_working.img
sha256sum /cases/CASE-FSA-2026-004/working/ext4_working.img

dumpe2fs -h /cases/CASE-FSA-2026-004/working/ext4_working.img > /cases/CASE-FSA-2026-004/output/dumpe2fs_header.txt
dumpe2fs /cases/CASE-FSA-2026-004/working/ext4_working.img > /cases/CASE-FSA-2026-004/output/dumpe2fs_full.txt
fsstat /cases/CASE-FSA-2026-004/working/ext4_working.img > /cases/CASE-FSA-2026-004/output/fsstat.txt
fls -r -p -d /cases/CASE-FSA-2026-004/working/ext4_working.img > /cases/CASE-FSA-2026-004/output/fls.txt
```

Purpose: hash, copy, and read metadata from four sources. Expected output includes two identical hashes and three text reports. Interpretation: compare block size, inode count, and feature flags across tools.

Inspect an inode and a directory.

```bash
debugfs -r -R 'stat <12>' /cases/CASE-FSA-2026-004/working/ext4_working.img > /cases/CASE-FSA-2026-004/output/inode_12.txt
debugfs -r -R 'ls -l <2>' /cases/CASE-FSA-2026-004/working/ext4_working.img > /cases/CASE-FSA-2026-004/output/root_ls.txt
istat /cases/CASE-FSA-2026-004/working/ext4_working.img 12 > /cases/CASE-FSA-2026-004/output/istat_12.txt
```

Purpose: read inode 12 and the root directory. The `-r` flag opens the image read-only. Replace inode 12 with the number found in `fls`. Expected output includes mode, size, link count, four timestamps, and any creation time.

Python superblock parser.

```python
# Objective: read core ext4 superblock fields
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import struct
import uuid
from pathlib import Path

IMAGE = Path("/cases/CASE-FSA-2026-004/working/ext4_working.img")
with IMAGE.open("rb") as handle:
    handle.seek(1024)
    sb = handle.read(1024)

magic = struct.unpack_from("<H", sb, 0x38)[0]
inodes = struct.unpack_from("<I", sb, 0)[0]
blocks = struct.unpack_from("<I", sb, 4)[0]
log_block_size = struct.unpack_from("<I", sb, 24)[0]
blocks_per_group = struct.unpack_from("<I", sb, 32)[0]
inodes_per_group = struct.unpack_from("<I", sb, 40)[0]
inode_size = struct.unpack_from("<H", sb, 0x58)[0]
descriptor_size = struct.unpack_from("<H", sb, 0xFE)[0]
fs_uuid = uuid.UUID(bytes_le=sb[0x68:0x78])

print("magic:", hex(magic))
print("block_size:", 1024 << log_block_size)
print("blocks:", blocks, "inodes:", inodes)
print("blocks_per_group:", blocks_per_group)
print("inodes_per_group:", inodes_per_group)
print("inode_size:", inode_size, "descriptor_size:", descriptor_size)
print("uuid:", fs_uuid)
```

The script seeks to byte 1024 and unpacks fields at documented offsets. Interpretation: magic must be `0xEF53`. Block size is 1024 shifted left by the log value. Compare each value with `dumpe2fs` output. Error handling is minimal. Evidence integrity: the script opens the image read-only.

## Expected Output

The following values are illustrative and were not captured from a real run.

```text
magic: 0xef53
block_size: 4096
blocks: 16384 inodes: 16384
blocks_per_group: 8192
inodes_per_group: 2048
inode_size: 256 descriptor_size: 32
```

`dumpe2fs -h` output includes a volume name, UUID, last mounted path, feature flags, mount count, and creation time. `fls` output includes an asterisk line for the deleted file. `debugfs stat` shows a mode, size, link count, timestamps, and extent information.

## Technical Explanation

The ext4 superblock begins at byte offset 1024. Its magic value is `0xEF53`. It records block size, block and inode counts, group sizes, feature flags, and the UUID. Group descriptors follow the superblock. Each group has a block bitmap, inode bitmap, inode table, and data blocks. Backup superblocks exist in selected groups so the file system can recover from damage to the primary copy.

An inode holds metadata and a block map. Core fields include mode, size, four Unix epoch timestamps, deletion time, link count, flags, and extents. With 256-byte inodes, a creation time and nanosecond fields are also present. Directory entries hold names and inode numbers. A deleted entry can be identified by an inode value of zero or by a record length that skips the entry.

The deletion time in an inode is a file system event. It does not prove who deleted the file or that the clock was correct.

### Extended Notes on ext4 Metadata

Read the superblock in a fixed order. Confirm the magic first. Then read block size, block count, and inode count. Then read blocks per group and inodes per group. Then read the feature flags. Only after those steps should you calculate group count or inode table addresses. A parser that calculates addresses before reading flags may use the wrong descriptor size.

The group descriptor table may use 32-byte or 64-byte entries. The superblock records the size. A 64-byte descriptor carries high halves of block addresses for very large volumes. A parser that assumes 32 bytes will read the wrong bitmap block on a 64-bit file system. Record the descriptor size from your own parse and compare it with `dumpe2fs`.

Backup superblocks are not in every group. When `sparse_super` is enabled, backups appear in group 1 and in groups numbered as powers of 3, 5, and 7. When `sparse_super2` is enabled, only a few backups exist near the end of the file system. The examiner should list the backup groups reported by `dumpe2fs` rather than assuming a pattern.

The `flex_bg` feature changes where bitmaps and inode tables are placed. With this feature, the metadata of several groups is packed into the first group of a set. A parser that ignores the feature will search the wrong block. The examiner should record the feature flags before interpreting a group descriptor.

An inode's mode field encodes both the file type and permissions. A regular file and a directory have different type bits. A symbolic link has its own type. The link count tells how many names point to the inode. A link count of zero with a nonzero deletion time is a deleted inode. A link count of zero with no deletion time can be a failed create.

Extents should be checked against the inode size. If the extent ranges cover more blocks than the size requires, the parser or the inode is wrong. A common cause is a feature flag that the parser does not understand. Record the disagreement rather than choosing one value.

Directory entries store names and inode numbers. The record length field lets a parser walk the block. An entry with inode zero is free. The old name bytes may remain. A deleted entry found in a directory block is a good source for a name. An inode found separately is a good source for timestamps. Joining them by inode number creates a stronger finding than either alone.

### Why Two Tools Can Disagree

`debugfs` and The Sleuth Kit use different parsers. They may disagree on feature support, on how they show timestamps, and on whether they display deleted entries. A disagreement is not proof that one tool is wrong. The examiner should record both outputs and identify which field differs. If the difference is a timestamp, check timezone handling. If the difference is a name, check namespace and deletion state. If the difference is a block address, check feature flags.

### Handling Read-Only Access

Some `debugfs` versions open images read-write by default. The `-r` flag forces read-only access. Use it and record the command. If your version does not support `-r`, operate only on the working copy and never on the original. An examiner who accidentally opens the original read-write has changed evidence. The event must be recorded even if no data was visibly modified.

## Evidence Interpretation

| Statement | Category | Basis |
|---|---|---|
| Superblock magic is 0xEF53 | Observation | Python parser |
| Block size is 4096 bytes | Observation | Parser and `dumpe2fs` agree |
| The image contains an ext4 file system | Interpretation | Magic and layout consistency |
| A person deleted the file at the recorded time | Assumption | Not supported by metadata alone |
| `fls` marks an entry as deleted | Observation | Tool output |
| The name once referred to an inode | Interpretation | Directory entry structure |

Report each conclusion with its source. Do not promote an assumption into a finding.

## Alternative Explanations

A deleted directory entry can result from the `rm` command in setup, a rename, or a failed create. A nonzero deletion time can come from normal file replacement. A mismatch between tools can come from feature flags that one tool does not support. A missing creation time can come from 128-byte inodes. A missing journal can come from format options.

If the superblock magic is not `0xEF53`, check the byte offset and whether the image contains a partition table.

### Reporting Checklist

A complete finding in this lab contains five parts. First, an evidence section with identifiers and hashes. Second, a method section with tool names, versions, and the commands used. Third, an observations section with raw values from the superblock, an inode, and a directory block. Fourth, an interpretation section that states what each value supports. Fifth, a limitations section that states what the values do not support.

Record the raw superblock magic, block size, block count, inode count, feature flags, and UUID. Record the inode number, mode, size, link count, four core timestamps, creation time where present, and deletion time. Record the directory block offset, the name found, and the state of its inode field. Each value should have a source name such as `dumpe2fs -h`, `debugfs stat`, or Python parser.

State the timezone used for any converted timestamp. A raw Unix second value is not a local time. A tool that displays local time must be labelled. A difference between two tools that equals the timezone offset is a display issue.

The assumption column of your table should include the statement that the system clock was correct. Nothing in the image proves that. It should also include any statement about who created or removed a file. If you need to make such a statement, list the independent source that would be required, such as an event log or a login record.

## Validation Procedure

1. Confirm that the original hash is unchanged after analysis.
2. Confirm that the working copy hash matches the original.
3. Confirm that Python, `dumpe2fs`, and `fsstat` agree on block size and group layout.
4. Confirm that the superblock magic is `0xEF53`.
5. Confirm that at least one backup superblock is reported.
6. Confirm that `fls` and `debugfs` agree on a deleted name or inode.
7. Confirm that the inode's link count and deletion time are consistent with deletion.
8. Record tool versions and timezone.

A matching hash supports integrity. It does not prove authenticity.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The image is small and uses default features. It does not show flexible block groups, 64-bit descriptors, encryption, or a large journal. Solid-state drives may discard deleted data quickly. Live acquisition changes metadata. Output shown is illustrative and labelled `NOT_TESTED`.


## Troubleshooting

If a parser reports an unsupported feature, record the tool version and use a second parser. Missing metadata does not prove the file was never present. Timezone errors often invert event order; normalize to UTC.

## Cleanup Instructions

1. Confirm no loop device remains attached.
2. Keep the original image and hash manifest.
3. Archive reports and scripts under the output directory.
4. Remove empty mount points.
5. Record the end time of the lab.
6. Do not delete case records.

## Review Questions

1. Why is the superblock at byte offset 1024?
2. What does the magic value `0xEF53` confirm?
3. Why do backup superblocks exist?
4. Which inode field records deletion time?
5. How can a directory entry show deletion?
6. Why is deletion time not proof of human action?
7. What can cause two tools to disagree on layout?

## References

- [ext4 Data Structures and Algorithms](https://docs.kernel.org/filesystems/ext4/index.html) — Linux Kernel Documentation. Accessed 2026-11-27.
- [Ext4 Disk Layout](https://ext4.wiki.kernel.org/index.php/Ext4_Disk_Layout) — ext4 Wiki. Accessed 2026-11-27.
- [dumpe2fs manual page](https://man7.org/linux/man-pages/man8/dumpe2fs.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [debugfs manual page](https://man7.org/linux/man-pages/man8/debugfs.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
