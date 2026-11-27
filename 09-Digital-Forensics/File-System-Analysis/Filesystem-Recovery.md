---
title: Filesystem Recovery
aliases:
  - File System Recovery
  - Data Recovery from File Systems
tags:
  - digital-forensics
  - file-system-analysis
  - data-recovery
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: advanced
---

# Filesystem Recovery

> [!info]+ Key idea
>
> Filesystem recovery reconstructs data that is no longer reachable through normal directory access. It works because deletion often removes names and pointers faster than it erases the underlying bytes. Recovery never proves who acted or when a person acted. It only shows what can still be read from a preserved image.

Recovery is one of the most misunderstood areas of digital forensics. Popular media shows instant restoration of any deleted file. Real recovery is slower and less certain. It depends on file-system behavior, storage technology, elapsed time, and luck. This note explains why recovery works, when it fails, and how an examiner reports results without overstating them.

The material connects directly to [[Deleted-Files]], [[File-Carving]], and [[Journaling]]. It also builds on the storage concepts in `04-Disk-Forensics/`. Use path text for that domain and keep the deep file-system detail here.

---

## 1. Fundamentals

### 1.1 Definition and purpose

Filesystem recovery is the process of reading data from a storage medium after the normal access path has been removed or damaged. The normal path is a chain. A user opens a path, the operating system resolves the name, the file system finds a directory entry, the entry points to metadata, and the metadata points to data blocks. Recovery breaks into this chain at one point and rebuilds a usable result from what remains.

The purpose is not to restore a working system. The purpose is to obtain evidence. An examiner recovers a deleted document, a partial database page, an old directory entry, or a journal record. Each recovered object is then evaluated for relevance and reliability.

### 1.2 Why recovery is possible

Most file systems separate three things that a user thinks of as one object:

- The name and its location in a directory.
- The metadata that describes size, ownership, timestamps, and block locations.
- The data blocks that hold file content.

Deletion usually touches the first item. It may mark the name as unused, remove a directory entry, or unlink a reference. The metadata and the data can remain unchanged for a period. If the examiner reads the raw image instead of asking the operating system for the file, the leftover structures can still be parsed.

A simple analogy helps. Removing a library card from the catalogue does not remove the book from the shelf. The book is still there until someone reshelves or destroys it. Recovery reads the shelf, not the catalogue.

### 1.3 Main recovery categories

Recovery work falls into three broad categories.

Logical recovery uses intact file-system metadata. The file system still knows enough to locate the data. Examples include an unlinked file whose inode still exists, a file with a renamed directory entry, or a file recoverable from a snapshot.

Carving recovery ignores metadata and searches the raw bytes for known structures. It looks for headers, footers, and internal consistency. Carving recovers content but usually loses the original name, path, and timestamps. The related note [[File-Signatures]] explains the identification step.

Structural reconstruction rebuilds damaged file-system structures. It repairs a boot sector, a partition table, a superblock, or a master file table. Tools such as TestDisk perform this kind of work. Structural reconstruction is risky because a wrong repair changes interpretation.

### 1.4 Important terminology

Examiners use precise words to avoid confusion.

A deleted file is no longer referenced by a live directory entry, but some metadata or data may remain.

An orphan is a metadata object with no directory entry. In ext file systems an inode with zero link count is an orphan.

Slack space is the unused bytes at the end of a final block or cluster. It can contain remnants of earlier data. See `04-Disk-Forensics/Slack-Space.md`.

Unallocated space is space that the file system marks as free. It can still hold old content until it is reused. See `04-Disk-Forensics/Unallocated-Space.md`.

A working copy is a verified duplicate of a forensic image. All recovery experiments happen on a working copy. The original evidence is never modified.

### 1.5 A first simple example

Consider a small file saved on a FAT32 volume. The directory entry holds the name, size, and first cluster. The FAT chain holds the remaining clusters. When the user deletes the file, the first byte of the directory entry changes to a deletion marker. The FAT chain entries can be set to free. The data clusters often keep their original bytes.

An examiner reads the raw image. The examiner finds a directory entry with a deletion marker. The name and size are still legible. Even if the FAT chain was cleared, the size suggests how many clusters to read from the recorded starting cluster. The result is a candidate recovery. It is not a guarantee. The clusters may have been reused.

---

## 2. Technical Internals

### 2.1 What deletion actually changes

Different file systems implement deletion in different ways. The pattern is still similar.

In FAT family systems, the directory entry first byte becomes `0xE5`. The FAT entries for the cluster chain may be marked free. The data area is untouched. New files can overwrite the clusters at any time.

In NTFS, the master file table record is marked as not in use in the record header. The file name attribute and data attribute may remain. The `$Bitmap` file marks the clusters as free. The `$LogFile` and the update sequence number journal (USN journal) can retain records of the deletion event.

In ext2, ext3, and ext4, the inode deletion time is set, the link count is reduced, and the block pointers may be cleared. In ext4 the extent tree may be zeroed. Directory entries can be removed or merely marked. The journal can hold older copies of blocks.

In copy-on-write systems such as Btrfs and APFS, deletion does not erase old blocks immediately. Snapshots and older checkpoints can preserve previous versions. This behavior changes both the opportunity and the complexity of recovery.

### 2.2 Metadata lifetimes

Metadata and data age at different rates. Understanding this difference is essential.

Directory entries are often the first structure to change. A rename may write a new entry and leave the old one. A deletion may change a single byte.

Inodes and master file table records persist longer. Their internal fields may still hold timestamps, size, and block maps after the name is gone.

Data blocks persist the longest on spinning disks. On solid-state drives, TRIM and garbage collection can erase pages quickly. Wear leveling means the physical location no longer matches the logical location. Recovery from solid-state media is therefore less reliable. See `04-Disk-Forensics/SSD-TRIM.md` and `04-Disk-Forensics/Wear-Leveling.md`.

### 2.3 The role of journals

A journal is a log of intended changes. File systems such as NTFS, ext3, ext4, XFS, and ReFS use journals to keep metadata consistent after a crash.

Journals help recovery in two ways. First, they may contain committed transaction records that describe files. Second, replaying a journal can reconstruct metadata that was in flight when the system stopped.

Journals also limit recovery. A journal is finite and wraps around. Older records are overwritten within minutes or hours on a busy system. An examiner must acquire the image before relying on journal content.

The NTFS `$LogFile` and `$Extend\$UsnJrnl` are separate structures with different purposes. The USN journal records file changes for applications. It can list a deletion, a rename, and a timestamp even after the master file table record is reused.

### 2.4 Structural dependencies

Recovery tools parse file systems in layers.

1. The partition table defines where volumes start. See `04-Disk-Forensics/MBR.md` and `04-Disk-Forensics/GPT.md`.
2. The volume boot sector or superblock defines block size, cluster size, and structure locations.
3. Allocation tables, bitmaps, or B-trees define which units are in use.
4. Directory structures map names to metadata objects.
5. Metadata objects map to data units.

A failure at any layer blocks the layers above it. A damaged boot sector can make an intact file system unreadable until the examiner supplies alternate parameters. This is why structural reconstruction must be documented carefully.

### 2.5 Write protection and acquisition

Recovery must begin with a verified image. A hardware write blocker prevents the operating system from writing to the source. A software write blocker provides a similar guard but depends on the operating system.

The examiner records the evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history. A matching hash supports integrity. It does not establish authenticity.

Never run a recovery tool against original evidence. Some tools attempt automatic repair. That changes the target. Use a working copy and keep the original isolated.

### 2.6 Comparing recovery approaches

The table below compares the main approaches. No single approach is best in every case.

| Approach | Needs metadata | Keeps original name | Keeps timestamps | Works on solid-state media | Main risk |
|---|---|---|---|---|---|
| Logical recovery | Yes | Usually | Usually | Limited by TRIM | Metadata may be reused |
| Inode or record extraction | Partial | Sometimes | Sometimes | Limited | Metadata may be zeroed |
| Carving | No | No | No | Limited by TRIM | False positives and fragments |
| Journal replay | Yes | Sometimes | Sometimes | Limited | Journal wraps quickly |
| Snapshot or checkpoint mining | Yes | Yes | Yes | Often better | Complex version interpretation |
| Structural reconstruction | Partial | Usually | Usually | Depends on damage | Wrong repair changes meaning |

The table shows a trade-off. Methods that keep more context depend on intact metadata. Methods that need no metadata lose names and times. An examiner often runs several approaches and compares the results. Agreement between approaches increases confidence. Disagreement requires explanation.

The workflow is shown below.

```mermaid
flowchart TD
  A["Preserve original evidence"] --> B["Acquire forensic image"]
  B --> C["Verify image hash"]
  C --> D["Create verified working copy"]
  D --> E["Select recovery approach"]
  E --> F["Logical recovery from metadata"]
  E --> G["Carving from raw bytes"]
  E --> H["Structural reconstruction"]
  F --> I["Record recovered objects"]
  G --> I["Record recovered objects"]
  H --> I["Record recovered objects"]
  I --> J["Validate and report with limits"]
```

The diagram separates preservation from recovery. Every branch reaches the same recording step. Reporting is the final gate. No recovered object is reported without a validation step.

---

## 3. Forensic Analysis

### 3.1 Observable evidence

An examiner observes structures, not events. Typical observations include a directory entry with a deletion marker, an inode with a deletion time, a journal record with a change type, or a byte sequence that matches a known header.

Each observation must be recorded with its exact location. Location means volume, offset, cluster, block, or record number. Without a location, another examiner cannot reproduce the finding.

### 3.2 Interpretation

Interpretation explains what an observation may mean. A deletion marker suggests that a name was unlinked. It does not show who unlinked it. A journal record suggests that a change was committed. It does not show which human or process requested the change.

Keep interpretation separate from observation in notes and reports. A clean format is a table with three columns: observation, interpretation, and assumption. This discipline prevents a guess from becoming a fact in a later report.

### 3.3 Supported and unsupported conclusions

Supported conclusions stay close to the data.

- A file with the given name and size was present on the image at some earlier time.
- The bytes recovered from these clusters match a known format and have this hash.
- A journal record with this change type exists at this offset.

Unsupported conclusions go beyond the data.

- A specific person deleted the file.
- The deletion happened at exactly this wall-clock time.
- The file was intentionally hidden.

Timestamps recorded by a file system are values stored in metadata. They do not prove when a person acted. They can be set by software, changed by synchronization tools, or shifted by timezone errors. Clock drift can move them. Always describe them as recorded values.

### 3.4 Alternative explanations

Every recovery result has more than one explanation.

A deleted directory entry can come from a user action, an application cleanup, an operating system update, or a tool that recreated a file. A recovered fragment can come from a deleted file, an old version of a live file, a temporary file, or a cache. A mismatch between two timestamps can come from clock drift, timezone conversion, or intentional manipulation.

Stating alternatives is not weakness. It is the core of forensic reasoning. A finding is stronger when the examiner shows that alternatives were considered.

### 3.5 Reliability and limitations

Reliability depends on several factors.

- Media type. Spinning disks retain overwritten data less cleanly than solid-state media retains it, but solid-state TRIM removes it faster.
- Time. Busy systems reuse space quickly.
- File size. Large fragmented files are harder to reconstruct.
- File system. Journaling and copy-on-write systems add complexity.
- Encryption. Encrypted content looks random and cannot be carved without keys.
- Compression. Compressed streams are hard to validate by header alone.

An examiner reports a confidence level in plain words. Terms such as high, medium, and low confidence must be defined in the report.

### 3.6 Validation of recovered objects

A recovered object is not evidence until it is validated. Validation has several parts.

First, the examiner verifies the image hash again after recovery work. This confirms that analysis did not change the evidence.

Second, the examiner confirms the exact source location. The volume, offset, cluster, block, or record must be recorded. Another examiner should be able to navigate to the same bytes.

Third, the examiner checks internal consistency. A recovered document should have a valid structure. A recovered image should decode. A recovered archive should list its members without errors.

Fourth, the examiner hashes the recovered object and records the algorithm and value. The hash identifies the exact bytes that were examined.

Fifth, the examiner states the recovery method and tool version. A carving result and a logical result have different meaning even when the bytes match.

Validation does not prove authenticity. A valid structure can be created by a tool. A matching hash only shows that two sets of bytes are the same.

### 3.7 Cross-source correlation

Recovery becomes more useful when it is correlated with other sources. A recovered file can be compared with a log entry in `08-Log-Analysis/`. A recovered name can be compared with a memory artifact in `06-Memory-Forensics/`. A recovered network configuration can be compared with a packet capture in `07-Network-Forensics/`.

Correlation uses path text for those domains. Do not copy their explanations here. Reference them and keep the reasoning in this domain.

---

## 4. Practical Implementation

### 4.1 Safety rules for practical work

Use a synthetic or authorized image. Never modify original evidence. Work on a mounted read-only working copy or parse the image file directly in Python. Write all derived output to a separate working directory.

Command examples below are for lab environments. Read-only flags matter. The tool versions must be recorded before analysis.

### 4.2 Recovery tools

The Sleuth Kit provides command-line tools that read images without mounting them. `fls` lists directory entries including deleted ones. `icat` extracts a file by inode or record number. ` photorec` and `testdisk` come from the same project family but are separate tools; PhotoRec carves by content and TestDisk repairs structure.

A typical read-only listing with The Sleuth Kit uses `fls`.

```bash
# List allocated and deleted entries from an image offset
fls -r -o 2048 evidence.dd
```

Purpose: enumerate file names and metadata addresses, including deleted entries. Installation: install The Sleuth Kit from the distribution package or the official repository. Syntax: `fls` followed by options and the image path. `-r` recurses. `-o` sets the sector offset where the partition starts. Privileges: no root privileges are needed when reading an image file. Options: `-d` shows only deleted entries, `-p` shows full paths. Expected output: one line per entry with a type character, an address, and a name. Interpretation: a line beginning with a deletion marker indicates an unlinked entry. Errors usually mean a wrong offset or an unsupported file system. Limitation: `fls` cannot recover content that has been fully overwritten.

To extract a specific content address, use `icat`.

```bash
# Extract the content of metadata address 42 to a working directory
icat evidence.dd 42 > working/recovered-42.bin
```

Purpose: write the data associated with a metadata address. Syntax: `icat image address`. Privileges: none for image input. Expected output: raw bytes written to standard output, redirected into the working directory. Interpretation: the result is content, not a verified original file. Hash it and record the address. Limitation: if the metadata is damaged, `icat` fails or returns partial data.

TestDisk runs in an interactive menu and can rebuild partition or boot structures. PhotoRec scans for signatures and writes carved files to an output directory. Both must be pointed at a working copy. Their automatic repair modes must be treated as analysis steps, not as fixes to original evidence.

### 4.3 Python: inventory of recovered objects

This script walks a directory of recovered files, records size and hashes, and writes a comma-separated inventory. It reads only. It writes output to a separate working directory.

```python
#!/usr/bin/env python3
"""Build a read-only inventory of recovered files with hashes."""
import csv
import hashlib
import os
from pathlib import Path

SOURCE = Path("working/recovered")
OUTPUT = Path("reports/recovered-inventory.csv")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(CHUNK), b""):
            digest.update(chunk)
    return digest.hexdigest()

def main():
    rows = []
    for path in sorted(SOURCE.rglob("*")):
        if not path.is_file():
            continue
        stat = path.stat()
        rows.append({
            "relative_path": str(path.relative_to(SOURCE)),
            "size_bytes": stat.st_size,
            "mtime_epoch": int(stat.st_mtime),
            "sha256": sha256_file(path),
        })
    OUTPUT.parent.mkdir(parents=True, exist_ok=True)
    with OUTPUT.open("w", newline="", encoding="utf-8") as handle:
        writer = csv.DictWriter(handle, fieldnames=[
            "relative_path", "size_bytes", "mtime_epoch", "sha256"])
        writer.writeheader()
        writer.writerows(rows)
    print(f"Inventoried {len(rows)} files")

if __name__ == "__main__":
    main()
```

Objective: produce a reproducible inventory of recovered files. Dependencies: Python 3 standard library only. Installation: none. Structure: `sha256_file` reads in chunks so large files do not exhaust memory. `main` walks the directory, collects size and modification time, hashes each file, and writes CSV. Execution: `python3 inventory_recovered.py`. Expected output: a line stating the count and a CSV file. Interpretation: modification time is the time recorded by the file system when the recovered copy was written, not the original event time. Preserve any original timestamp separately. Error handling: an unreadable file raises an exception and stops the run; add explicit error capture before production use. Evidence-integrity implication: hashing each recovered object supports later verification. Limitation: `rglob` follows directory structure but does not resolve file-system-level deletion state. Code validation: NOT_TESTED.

### 4.4 Python: duplicate detection among recovered files

Duplicate detection reduces review effort and can link copies of the same content.

```python
#!/usr/bin/env python3
"""Group recovered files by SHA-256 to find duplicates."""
import hashlib
from collections import defaultdict
from pathlib import Path

SOURCE = Path("working/recovered")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(CHUNK), b""):
            digest.update(chunk)
    return digest.hexdigest()

def main():
    groups = defaultdict(list)
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            groups[sha256_file(path)].append(str(path))
    for digest, paths in sorted(groups.items()):
        if len(paths) > 1:
            print(digest, len(paths))
            for item in paths:
                print("  ", item)

if __name__ == "__main__":
    main()
```

Objective: find identical content across recovered files. Dependencies: Python 3 standard library. Installation: none. Structure: a dictionary maps each hash to a list of paths. Only groups with more than one path are printed. Execution: `python3 find_duplicates.py`. Expected output: hash values with counts and paths, printed as illustrative text. Interpretation: identical hashes mean identical bytes. They do not mean one file was copied from the other. Error handling: unreadable files raise exceptions. Limitation: chunked hashing is exact but slow on large data sets. Code validation: NOT_TESTED.

### 4.5 Python: a small header-based carver

Carving reads a raw image and extracts byte ranges that start with a known header. This example is intentionally small. It demonstrates the idea without claiming production quality. It writes only to the working directory.

```python
#!/usr/bin/env python3
"""Carve byte ranges that begin with a known header from a raw image."""
from pathlib import Path

IMAGE = Path("working/evidence.dd")
OUT = Path("working/carved")
HEADER = b"\x89PNG\r\n\x1a\n"
FOOTER = b"IEND\xaeB`\x82"
CHUNK = 1024 * 1024

def main():
    OUT.mkdir(parents=True, exist_ok=True)
    data = IMAGE.read_bytes()
    start = 0
    count = 0
    while True:
        pos = data.find(HEADER, start)
        if pos < 0:
            break
        end = data.find(FOOTER, pos)
        end = end + len(FOOTER) if end >= 0 else pos + 65536
        payload = data[pos:end]
        (OUT / f"carve-{count:05d}.png").write_bytes(payload)
        count += 1
        start = pos + 1
    print(f"Wrote {count} candidate ranges")

if __name__ == "__main__":
    main()
```

Objective: extract candidate file ranges from an image using a header and footer. Dependencies: Python 3 standard library. Installation: none. Structure: the script loads the image into memory, searches for the header, then searches for the footer after it, and writes the range. `CHUNK` is defined but unused because the example keeps the whole image in memory for clarity. Execution: `python3 carve_png.py`. Expected output: a count of written files and PNG files in the output directory. Interpretation: each file is a candidate, not a verified original. A footer may belong to a different object, so validation is required. Error handling: a missing image raises an exception. Limitation: whole-image loading is unsuitable for large images and the footer search can cross object boundaries. Do not use this script on original evidence. Code validation: NOT_TESTED.

### 4.6 Choosing a recovery method

Examiners choose by asking questions in order.

1. Is the file system intact? If yes, try logical recovery from metadata.
2. Is the name gone but metadata present? Try inode or record extraction.
3. Is metadata gone but content recognizable? Try carving with [[File-Signatures]].
4. Are structures damaged? Try structural reconstruction on a working copy.
5. Is the media solid-state with TRIM? Expect reduced success and record that limit.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

Large cases contain thousands of images. Manual recovery does not scale. Examiners build pipelines that parse images, extract metadata, hash content, and index results. Tools such as Plaso generate timelines from many sources. Automation must preserve provenance. Each extracted object should carry the image identifier, offset, and tool version that produced it.

### 5.2 Encrypted evidence

Encrypted content cannot be recovered by signature alone. Carving tools see random bytes. If the volume uses full disk encryption, the examiner needs keys or a live image. See `04-Disk-Forensics/Full-Disk-Encryption.md`. File-based encryption may leave unencrypted metadata but encrypted content. Recovery then yields structure but not meaning.

### 5.3 Cloud and network sources

Network file systems and cloud sync clients create local caches. Recovery from these caches may reveal offline versions. [[Network-File-System-Considerations]] covers the server and client split. Recovered cache files must be correlated with server-side records before any conclusion about events.

### 5.4 Anti-forensic indicators

An examiner should recognize signs that recovery is being defeated.

- Secure deletion tools that overwrite content.
- Repeated TRIM operations on solid-state media.
- Journal truncation.
- Timestamps set to uniform values.
- File names replaced with random strings.
- Encryption applied after the event of interest.

These indicators suggest limits, not intent by a specific person. Report them as observations with alternative explanations.

### 5.5 Research and emerging techniques

Recovery research focuses on solid-state behavior, encrypted volumes, and container formats. Copy-on-write file systems such as APFS and Btrfs preserve old versions in snapshots. Research continues on recovering data from checkpoints and on interpreting clone relationships. An examiner should read current vendor documentation before relying on a tool for a new file system version.

### 5.6 Reporting discipline

A recovery report states the method, the tool and version, the image hash, the exact offsets, and the validation steps. It separates observation from interpretation. It lists alternatives. It avoids claims about people. A good report lets another examiner repeat the work and reach the same observations.

---

## Summary

Filesystem recovery reads data through a broken access path. It works because deletion often removes names before content. It is limited by reuse, TRIM, encryption, and time. Logically recoverable files keep metadata. Carved files lose names and times. Structural reconstruction must happen only on working copies. Every result is recorded with location and hash, interpreted cautiously, and reported with alternatives.

---

## References

- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and The Sleuth Kit contributors. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [TestDisk and PhotoRec Documentation](https://www.cgsecurity.org/wiki/TestDisk) — Christophe Grenier. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ext4 Documented in the Linux Kernel Documentation](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — The Linux Kernel Organization. Accessed 2026-11-27.
