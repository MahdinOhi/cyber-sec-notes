---
title: exFAT
aliases:
  - Extended File Allocation Table
  - exFAT Forensics
tags:
  - digital-forensics
  - file-system-analysis
  - exfat
  - flash-storage
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: advanced
---

# exFAT

> [!info]+ Key idea
>
> exFAT is a Microsoft file system designed for flash media. It uses directory entries and an allocation bitmap instead of the cluster chains of FAT32. It has no journal and no checksums. Its records are simple, but its timestamps are local-time values with limited resolution and it keeps no change journal.

The Extended File Allocation Table file system, usually called exFAT, appears on SD cards, USB drives, and some cameras. It was created to overcome FAT32 limits on large files and volumes. An examiner who understands FAT can learn exFAT quickly, but the differences matter. This note explains the structures and the forensic consequences.

Related notes include [[FAT12-FAT16-FAT32]], [[File-Timestamps]], [[Deleted-Files]], and [[Directory-Entries]].

---

## 1. Fundamentals

### 1.1 Definition

exFAT is a file system that stores file metadata in directory entries and tracks free space with an allocation bitmap. It uses a file allocation table mainly for contiguous allocation hints and for transactional variants.

The design is simpler than NTFS and more capable than FAT32, which is why it suits flash media. It supports large files and large volumes without the cluster count limits of FAT32.

### 1.2 Purpose

exFAT was created for flash storage. Flash media benefits from reduced metadata writes and simple structures. exFAT avoids heavy journaling and complex metadata trees.

The file system also supports interoperability. Cameras, game consoles, and mobile devices can read and write exFAT media. That portability makes it common in cases involving removable storage.

### 1.3 Historical context

Microsoft introduced exFAT in 2006. It appeared in Windows Vista Service Pack 1 and later. A transactional variant called TexFAT was developed for embedded devices.

The file system specification is published by Microsoft. Examiners should consult the current specification before relying on a parser. Implementations can differ in details. A parser validated on one device may behave differently on another.

### 1.4 Terminology

The boot sector contains the BPB and the file system signature.

The allocation bitmap records which clusters are in use.

Directory entries are 32-byte records that describe files, directories, and control structures.

The upcase table maps lowercase characters to uppercase for name comparison.

TexFAT is a transactional variant with duplicated structures.

### 1.5 A simple example

Consider a photograph saved on an SD card formatted with exFAT. The directory holds a file directory entry with the file size, timestamps, and first cluster. Secondary entries hold the file name in Unicode. The allocation bitmap marks the clusters as used.

Deleting the photograph changes the directory entries and clears the corresponding bitmap bits. The image data may remain in the data area until another file reuses those clusters. An examiner can recover it through entry parsing or carving.

### 1.6 Why exFAT matters in forensics

exFAT is common on removable media. It often holds photographs, videos, and documents relevant to a case. Those files are frequently the focus of an examination, so correct parsing matters. Its simple structure aids recovery. Its timestamp handling and lack of a journal limit interpretation.

### 1.7 Volume layout

An exFAT volume has a defined order.

1. The boot sector in the reserved area.
2. Backup boot sectors.
3. The file allocation tables.
4. The allocation bitmap.
5. The upcase table.
6. The root directory and other directories.
7. The data area of clusters.

The BPB gives the offsets. An examiner records them before parsing entries so every later offset can be reproduced.

### 1.8 Relationship to FAT

exFAT reuses ideas from FAT. It has a boot sector, FAT copies, and 32-byte directory entries. It differs in several ways.

It uses an allocation bitmap as the authoritative free-space record. The FAT is not the primary chain record. It uses Unicode names directly instead of eight-dot-three short names. It supports files larger than four gigabytes. These differences change how recovery works.

### 1.9 Boot sector backups

exFAT writes backup boot sectors. Their locations are recorded in the boot sector. A damaged primary boot sector can be restored from a backup during analysis.

An examiner records the primary and backup values separately. If they disagree, the difference is a finding. It may come from damage or from an incomplete write. Repairing a boot sector is an analysis step that belongs only on a working copy.

### 1.10 Why no journal matters

exFAT has no journal. There is no record of intermediate changes. An examiner cannot reconstruct a sequence of operations from file system metadata alone.

This absence affects timeline work. Only the current state of entries and timestamps is available. Deleted entries may survive, but they carry no operation log. Correlation with external logs is more important on exFAT than on journaling file systems.

---

## 2. Technical Internals

### 2.1 The boot sector

The exFAT boot sector is 512 bytes. It begins with a jump instruction and an OEM name field that contains a signature. The BPB follows with values such as bytes per sector, sectors per cluster, reserved sector count, FAT count, volume length, FAT offset and length, cluster heap offset, root directory cluster, and volume serial number.

All multi-byte values are little-endian. The examiner validates them against the device size. A mismatch suggests damage or a misleading label.

### 2.2 The file allocation table

exFAT usually has one or two FAT copies. Each cluster has a 32-bit entry. Special values mark free and end-of-chain clusters.

For a contiguous file, the FAT may hold an end-of-chain marker at the last cluster without listing every intermediate cluster. The allocation bitmap confirms which clusters are used.

This design reduces metadata writes. It also means a FAT walk alone may not reveal the full extent of a file. The examiner combines the starting cluster, the size, the bitmap, and the FAT.

### 2.3 The allocation bitmap

The allocation bitmap is the authoritative record of cluster use. Each bit corresponds to a cluster. A set bit means the cluster is in use.

Creating a file sets bits. Deleting a file clears bits. The data remains until overwritten. The bitmap is stored in a directory entry that points to its clusters.

An examiner compares the bitmap with the clusters implied by file sizes. A cluster marked free that still holds file bytes is a residue artifact.

### 2.4 Directory entries

exFAT directory entries are 32 bytes. A file directory entry records attributes, timestamps, the first cluster, and the file size. Secondary entries hold the file name as UTF-16 characters. Control entries describe the allocation bitmap and upcase table. An end-of-directory marker closes the directory.

The exact type byte values are defined in the specification. An examiner verifies them against the current document rather than relying on memory.

### 2.5 Names and the upcase table

exFAT stores names in Unicode without short-name aliases. This removes the eight-dot-three limitation and the long-name reconstruction problem found in FAT. It also means a deleted entry may lose its name if the secondary entries are overwritten. The upcase table supports case-insensitive comparison. A tool that does not use the upcase table may mishandle name matching.

Names can be long and can contain characters not allowed in FAT. An examiner records names as decoded Unicode and preserves the raw bytes.

### 2.6 Timestamps

exFAT timestamps are stored as 32-bit values with a resolution of about ten milliseconds. They are based on local time rather than UTC. The reference date is 1980-01-01.

This has two consequences. First, precision is limited but better than FAT. Second, there is no timezone marker. A timestamp must be reported as recorded local time unless the system timezone is independently known.

Clock drift applies as with any system clock and can shift values by minutes. See [[File-Timestamps]] and [[Timeline-Reconstruction]].

### 2.7 TexFAT

TexFAT adds transactional safety. It uses two FATs and two allocation bitmaps. Changes are written to one set and then committed to the other. This protects against power loss on embedded devices.

An examiner encountering TexFAT must identify which set is current. A wrong choice produces incorrect allocation state.

TexFAT is uncommon on general-purpose media. It appears in embedded systems and some industrial devices. An examiner who sees two FATs and two bitmaps should consider it before interpreting free space.

### 2.8 Comparison with FAT32

The table below compares the two file systems.

| Property | FAT32 | exFAT |
|---|---|---|
| Names | Short names plus long entries | Unicode entries |
| Free-space record | FAT entries | Allocation bitmap |
| Maximum file size | About four gigabytes | Much larger |
| Timestamps | Local, two-second | Local, about ten milliseconds |
| Journal | None | None |
| Checksums | None | None |

The table shows why exFAT needs different tooling even though it resembles FAT.

### 2.9 Structure map

The diagram shows the parsing sequence.

```mermaid
flowchart TD
  A["Read boot sector"] --> B["Compute offsets from BPB"]
  B --> C["Locate FAT and bitmap"]
  C --> D["Locate root directory"]
  D --> E["Parse directory entries"]
  E --> F["Reconstruct Unicode names"]
  F --> G["Read size and first cluster"]
  G --> H["Combine bitmap and FAT for extents"]
  H --> I["Read data clusters and hash"]
```

The diagram shows that the bitmap and FAT are used together. Neither alone gives the complete picture.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records the boot sector values, entry offsets, decoded names, timestamps, size, and cluster information. The tool and version belong in the record.

### 3.2 Interpretation

Interpretation reconstructs the file and its allocation. A clean entry and contiguous clusters support a complete file. A cleared bitmap bit with intact data suggests deletion.

Interpretation must not claim who created or deleted the file. exFAT records operations performed by software.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- This directory entry names a file with this size.
- The timestamps have these recorded local values.
- The bitmap marks these clusters as used or free.
- The data at these clusters matches this hash.

Unsupported conclusions include the following.

- A named person created or deleted the file.
- The recorded time is an exact human event time.
- The deletion was intentional or concealed.

### 3.4 Artifact creation

Creating a file writes directory entries and sets bitmap bits. Writing updates timestamps and may extend allocation. Deleting changes entry bytes and clears bitmap bits. There is no journal to record intermediate steps.

Residue remains in clusters until reuse. On flash media, TRIM and garbage collection may remove it quickly.

### 3.5 Reliability and limitations

Reliability depends on intact entries and bitmap. Both can be damaged. The lack of checksums means corruption may go undetected.

The timestamp format is a notable limitation. Local-time values with no timezone create systematic offsets in timelines. The examiner records this uncertainty.

### 3.6 Alternative explanations

A deleted entry may come from a user action, an application cleanup, or a formatting operation. A free bit with data may come from deletion or from an inconsistency. A name mismatch may come from a tool that decoded Unicode incorrectly.

### 3.7 Correlation

exFAT findings combine with other evidence. A file time can be compared with a super timeline. A recovered photograph can be compared with location artifacts. Use path text for other domains.

### 3.8 Common mistakes

The first mistake is treating exFAT like FAT32. The second is assuming timestamps are UTC. The third is relying on the FAT alone for extents. The fourth is ignoring the upcase table. The fifth is claiming that deletion shows intent by a person.

### 3.9 Worked scenario

An examiner finds a deleted file directory entry with intact secondary name entries. The size records a video file. The bitmap marks the former clusters as free. The data still contains a video stream.

The examiner records the entry bytes, decoded name, timestamps, and cluster list. The data is extracted and validated as a video file and hashed.

The interpretation is limited. A file with that name and size existed. The extracted bytes may be its content. The examiner does not say who deleted it or when. The local-time timestamps are reported with timezone uncertainty.

---

## 4. Practical Implementation

### 4.1 Inspecting the boot sector

```bash
# Show the first 128 bytes of an exFAT boot sector
xxd -l 128 working/card.dd
```

Purpose: inspect the boot signature and BPB fields. Installation: `xxd`. Syntax: `xxd -l LENGTH FILE`. Privileges: none. Expected output: hexadecimal bytes and ASCII. Interpretation: the signature identifies exFAT. Limitation: offsets must be read from the specification.

### 4.2 The Sleuth Kit

```bash
# List exFAT directory entries including deleted ones
fls -r -d -o 2048 working/card.dd
```

Purpose: enumerate entries. Installation: The Sleuth Kit. Syntax: `fls -r -d -o OFFSET IMAGE`. Privileges: none. Expected output: names with addresses. Interpretation: deleted entries are leads. Limitation: support depends on tool version.

### 4.3 Python: reading boot fields

```python
#!/usr/bin/env python3
"""Read selected exFAT boot sector fields."""
import struct
from pathlib import Path

IMAGE = Path("working/card.dd")

def main():
    with IMAGE.open("rb") as handle:
        boot = handle.read(128)
    bps = struct.unpack_from("<H", boot, 0x0B)[0]
    spc = boot[0x0D]
    reserved = struct.unpack_from("<H", boot, 0x0E)[0]
    fats = boot[0x10]
    print(f"bytes_per_sector={bps}")
    print(f"sectors_per_cluster={spc}")
    print(f"reserved_sectors={reserved}")
    print(f"fat_count={fats}")

if __name__ == "__main__":
    main()
```

Objective: extract key BPB values. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 exfat_boot.py`. Expected output: labeled values. Interpretation: values define other offsets. Error handling: short reads raise errors. Limitation: only a subset of fields is read. Code validation: NOT_TESTED.

### 4.4 Python: decoding exFAT timestamps

```python
#!/usr/bin/env python3
"""Decode an exFAT 32-bit timestamp into local date and time."""
import datetime as dt

BASE = dt.datetime(1980, 1, 1)

def decode(value):
    return BASE + dt.timedelta(milliseconds=value * 10)

def main():
    sample = 1_200_000_000
    print(decode(sample).isoformat())

if __name__ == "__main__":
    main()
```

Objective: convert a timestamp value. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 exfat_time.py`. Expected output: an ISO string shown as illustrative. Interpretation: the result is local wall-clock time with no timezone. Error handling: large values may exceed the datetime range. Code validation: NOT_TESTED.

### 4.5 Python: directory entry scan

```python
#!/usr/bin/env python3
"""Scan exFAT directory entries and report type bytes."""
from pathlib import Path

IMAGE = Path("working/card.dd")
OFFSET = 4096
COUNT = 128

def main():
    with IMAGE.open("rb") as handle:
        handle.seek(OFFSET)
        data = handle.read(COUNT * 32)
    for index in range(COUNT):
        entry = data[index * 32:(index + 1) * 32]
        if not entry:
            break
        print(index, hex(entry[0]))

if __name__ == "__main__":
    main()
```

Objective: inspect entry type bytes. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 exfat_entries.py`. Expected output: indexed type bytes. Interpretation: types are defined in the specification. Code validation: NOT_TESTED.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline parses boot sectors, entries, and bitmaps across many cards. It reconstructs names and hashes content. Results carry offsets and tool versions.

### 5.2 Flash media considerations

exFAT often runs on flash media. TRIM and garbage collection can remove residue. Wear leveling means logical clusters do not map to fixed physical pages. Recovery success depends on controller behavior.

### 5.3 Cross-source correlation

A file time can be compared with the super timeline. A recovered photograph can be compared with camera artifacts. Use path text for other domains.

### 5.4 Anti-forensic indicators

Indicators include cleared bitmaps with intact data, many deleted entries, and timestamps that cluster unnaturally. These are observations. They do not identify who acted.

### 5.5 Research and validation

exFAT implementations vary. A parser must be tested against images from several devices. Validation results belong in the case record.

### 5.6 Additional limitations

exFAT has no journal or checksums. It cannot show a change history. Corruption may be silent. These limits shape interpretation.

### 5.7 Reporting

A report states boot values, entry offsets, decoded names, timestamps with timezone uncertainty, cluster extents, hashes, tools, and alternatives. It never claims that a timestamp proves when a person acted.

The method section records the acquisition method, the image hash, the parser version, and whether the bitmap and FAT were cross-checked. This context lets a reader judge the result. A report without it presents conclusions without a visible basis.

### 5.10 Timestamps in timelines

exFAT timestamps are local values without a zone. When building a timeline, an examiner records the assumed timezone and the resulting uncertainty. If the timezone is unknown, the events remain labeled as recorded local time.

A clock on a camera or phone may differ from the clock on a computer. Cross-device correlation needs a tolerance. See [[Timeline-Reconstruction]] for the general method.

### 5.11 Limits of structural evidence

exFAT entries show the state of a directory at acquisition. They do not show the history of that directory. A file may have been created, renamed, and deleted before the image was taken. Only the surviving entries and data remain.

The examiner reports what is present. Statements about absence are limited to what was examined. This discipline keeps findings defensible.

### 2.10 Detailed directory entry layout

A file directory entry holds an entry type byte, a count of secondary entries, a checksum, attribute flags, timestamps, a first cluster number, and a data length. Secondary entries hold the Unicode name in chunks. Each name entry has a type byte and a name length.

The checksum covers the secondary entries. It lets a tool detect a set of entries that belongs together. A mismatch suggests damage or an inconsistent write.

Control entries describe the allocation bitmap and the upcase table. The bitmap entry records which clusters hold the bitmap. The upcase table entry records its cluster and length. An examiner must locate these control entries before interpreting allocation and names.

Deleted entries are marked with a deletion byte. The secondary name entries often remain intact. A parser that reconstructs names from secondary entries can recover files whose short portion was cleared.

### 2.11 Cluster heap and data area

The cluster heap begins at the offset recorded in the boot sector. Cluster numbering starts at two. The first cluster of a file points into the heap.

To compute a byte offset, the examiner reads the cluster heap offset and cluster size from the boot sector. The offset of a cluster is the heap start plus the cluster index times the cluster size. A wrong cluster size shifts all reads.

The allocation bitmap has one bit per cluster. The bit index maps to a cluster number. An examiner validates the bitmap length against the number of clusters in the volume.

### 2.12 Name encoding

Names are stored as UTF-16 little-endian code units. A name entry can hold up to fifteen characters. Several entries are used for longer names.

An examiner decodes names with the correct encoding. A tool that assumes a single-byte encoding produces garbled names. Raw bytes are preserved so decoding can be repeated later.

The upcase table supports case-insensitive comparison. It is stored as a table of code units. A tool that ignores it may fail to match names that differ only in case.

### 3.10 Reliability of allocation state

The allocation bitmap is authoritative but not self-validating. A corrupted bit can mark a used cluster as free or the reverse. A tool that reports free space as empty is wrong. The examiner compares bitmap state with actual bytes.

The FAT provides a second view. For contiguous files the FAT may only mark the end. The examiner uses size and starting cluster to infer the rest. Agreement between bitmap, FAT, and content strengthens a finding.

### 3.11 Worked scenario with alternatives

Consider a card with a deleted file directory entry. The secondary name entries are intact and reconstruct a video file name. The size is large. The allocation bitmap marks a range of clusters as free, but the clusters still contain video data.

The examiner records the entry bytes, decoded name, timestamps, bitmap state, and cluster list. The data is extracted and validated as a video stream. A hash is computed.

The interpretation is limited. A file with that name and size once existed. The extracted bytes may be its content. Possible alternatives include partial overwrite by a later recording and a different file that reused some clusters.

The timestamps are local values. Without a known timezone they are reported as recorded. The examiner does not say who deleted the file.

### 3.12 Flash-specific interpretation

Flash media complicates residue analysis. TRIM may instruct the controller to erase pages. Garbage collection may move and erase data. Wear leveling means logical clusters no longer map to fixed physical locations.

An examiner should not assume that a free cluster still holds old bytes. It may have been erased at the physical level. This is a limitation of the medium, not of exFAT. See `04-Disk-Forensics/SSD-TRIM.md` and `04-Disk-Forensics/Wear-Leveling.md`.

### 4.6 Python: checking bitmap consistency

This script compares bitmap bits with a list of clusters reported by file entries. It reads prepared inputs.

```python
#!/usr/bin/env python3
"""Compare allocation bitmap bits with a list of expected clusters."""
from pathlib import Path

BITMAP = Path("working/bitmap.bin")
EXPECTED = Path("reports/expected-clusters.txt")

def main():
    bitmap = BITMAP.read_bytes()
    expected = [int(line) for line in EXPECTED.read_text().splitlines() if line.strip()]
    mismatch = []
    for cluster in expected:
        index = cluster - 2
        byte = bitmap[index // 8]
        bit = (byte >> (index % 8)) & 1
        if bit != 1:
            mismatch.append(cluster)
    print(f"expected={len(expected)} marked_free={len(mismatch)}")
    if mismatch:
        print(mismatch[:20])

if __name__ == "__main__":
    main()
```

Objective: find clusters expected by files but marked free. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 bitmap_check.py`. Expected output: counts and a sample list. Interpretation: a mismatch may mean deletion, corruption, or a stale file entry. Code validation: NOT_TESTED.

### 4.7 Python: extracting a cluster range

```python
#!/usr/bin/env python3
"""Extract a contiguous range of clusters from an exFAT image."""
from pathlib import Path

IMAGE = Path("working/card.dd")
OUT = Path("working/extracted.bin")
HEAP_OFFSET = 4_194_304
CLUSTER_SIZE = 128 * 1024
START = 42
COUNT = 16

def main():
    with IMAGE.open("rb") as source:
        source.seek(HEAP_OFFSET + (START - 2) * CLUSTER_SIZE)
        data = source.read(COUNT * CLUSTER_SIZE)
    OUT.write_bytes(data)
    print(f"wrote {len(data)} bytes")

if __name__ == "__main__":
    main()
```

Objective: read a cluster range into a working file. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 extract_clusters.py`. Expected output: a byte count. Interpretation: values are illustrative and must come from the BPB. Error handling: a short read returns fewer bytes. Limitation: non-contiguous files need multiple ranges. Code validation: NOT_TESTED.

### 4.8 Validation

Validate findings by parsing the image with a second tool. Compare decoded names and bitmap state. Record tool versions and image hashes.

### 5.8 Common errors

A frequent error is treating the FAT as the only allocation source. The bitmap is authoritative. Another error is assuming UTC timestamps. A third is ignoring secondary name entries.

A fourth error is assuming free clusters are empty on flash media. TRIM may have erased them. A fifth is claiming that a deletion shows intent by a person.

### 5.9 Reporting detail

A report states boot values, entry offsets, decoded names, local-time timestamps with uncertainty, cluster extents, hashes, tools, and alternatives. It states that no journal exists. It separates observation from interpretation.

---

## Summary

exFAT uses directory entries and an allocation bitmap to manage flash media. It supports large files and Unicode names. It has no journal and no checksums. Timestamps are local-time values with limited resolution. Parse the boot sector, then entries, then the bitmap and FAT together. State limits on time and intent.

---

## References

- [Microsoft exFAT File System Specification](https://learn.microsoft.com/en-us/windows/win32/fileio/exfat-specification) — Microsoft. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [Linux kernel exFAT documentation](https://www.kernel.org/doc/html/latest/filesystems/exfat.html) — The Linux Kernel Organization. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
