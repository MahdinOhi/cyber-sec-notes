---
title: FAT12 FAT16 FAT32
aliases:
  - FAT File System
  - FAT12
  - FAT16
  - FAT32
tags:
  - digital-forensics
  - file-system-analysis
  - fat
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: advanced
---

# FAT12, FAT16, and FAT32

> [!info]+ Key idea
>
> The FAT family maps file names to clusters through a file allocation table. FAT12, FAT16, and FAT32 differ in entry width and volume limits. FAT stores names and times in simple directory entries. Its simplicity makes it easy to parse and easy to recover from, but it offers little redundancy and no change log.

The File Allocation Table (FAT) family is one of the oldest file system designs still in use. It appears on memory cards, universal serial bus (USB) drives, and embedded devices. An examiner meets it often in removable media cases. This note explains the structures, the differences between variants, and the forensic consequences.

Related notes include [[Directory-Entries]], [[File-Timestamps]], and [[Deleted-Files]].

---

## 1. Fundamentals

### 1.1 Definition

FAT is a file system that uses a table to record the allocation state of clusters. Each cluster has an entry in the table. The entry is either free, reserved, bad, or points directly to the next cluster in a chain.

A file occupies one or more clusters allocated as a unit. The directory entry records the first cluster and the file size. The table supplies the rest of the chain.

### 1.2 Variants

FAT12 uses 12-bit table entries. It was designed for small media such as floppy disks.

FAT16 uses 16-bit entries. It supported early hard disks and memory cards.

FAT32 uses 32-bit entries, of which 28 bits address clusters. It supports large volumes and is common on removable drives.

The variant is determined by the number of clusters in the data area, not by the volume size alone. A small cluster size can push a modest volume into a higher variant. The examiner reads the BPB rather than guessing from capacity.

### 1.3 Historical context

FAT was created in the late 1970s for early microcomputers. It was simple and portable. FAT16 appeared with larger disks. FAT32 appeared to overcome the size limits of FAT16. Later systems moved to NTFS, exFAT, and ext families, but FAT remains common because of its wide support.

### 1.4 Terminology

A sector is the smallest addressable unit on the device, usually 512 bytes.

A cluster is the unit of allocation. It consists of one or more sectors.

The boot sector is the first sector of the volume. It holds the BIOS parameter block (BPB).

The file allocation table is the array of cluster entries. There are usually two copies.

The root directory is a fixed area on FAT12 and FAT16. On FAT32 it is a normal cluster chain.

### 1.5 A simple example

Consider a file of 3,000 bytes on a volume with 512-byte clusters. The file needs six clusters. The directory entry records the first cluster. The FAT entry for that cluster points to the second cluster, and so on. The last entry holds an end-of-chain marker.

Deleting the file sets the first byte of its directory entry to a deletion marker. The FAT entries may be set to free. The data in the six clusters often remains until another file claims those clusters. This gap between name removal and data removal is the basis of most FAT recovery.

### 1.6 Why FAT matters in forensics

FAT is simple and well documented. That makes it a good teaching model and a common recovery target. Its age also means that many tools handle it reliably across platforms. An examiner still validates each tool because parser errors are easy to make. Deleted entries retain much information. The main limitation is weak redundancy. Damage to the boot sector or both FAT copies can be serious.

### 1.7 Volume layout

A FAT volume has a defined order.

1. Reserved area, which includes the boot sector and possibly a backup boot sector.
2. One or more file allocation tables.
3. The root directory area on FAT12 and FAT16.
4. The data area, divided into clusters.

An examiner records the start of each area. Those offsets depend on the BPB values.

### 1.8 Deriving offsets from the BPB

Offsets are computed from BPB fields. The FAT area starts after the reserved sectors. Each FAT occupies the number of sectors recorded in the sectors-per-FAT field. The root directory starts after the FAT copies. The data area starts after the root directory area.

Cluster two is the first data cluster. Cluster numbers begin at two because zero and one are reserved. To find the byte offset of a cluster, the examiner computes the data area start and adds the cluster index times the cluster size.

A single wrong field shifts every later offset. An examiner validates computed offsets against known structures before parsing entries.

### 1.9 Directory hierarchy

FAT directories are files of directory entries. A directory entry with the directory attribute points to a cluster holding more entries. The special entries dot and dot-dot refer to the directory itself and its parent.

FAT32 root directories also follow this model. A directory chain may be fragmented. An examiner walks the chain to read all entries.

Deleted directory entries within a directory are marked the same way as deleted file entries. Their names and clusters may remain.

### 2.12 Long name reconstruction details

Long file name entries use the attribute value that marks them as long name slots. Each slot holds up to thirteen UTF-16 characters. The sequence number occupies the first byte. The last slot uses a special bit.

The order is reversed on disk. The examiner reads the slots in reverse sequence order. A checksum calculated from the short name must match the checksum in each long slot. A mismatch suggests damage or an inconsistent tool.

Many deleted files lose only the first byte of the short entry. The long slots survive and can still provide the name. This is why a tool that ignores long slots misses evidence.

---

## 2. Technical Internals

### 2.1 The boot sector and BPB

The boot sector begins with a jump instruction and an OEM name. The BIOS parameter block follows. Important fields include bytes per sector, sectors per cluster, reserved sector count, number of FAT copies, root entry count, total sectors, media descriptor, sectors per FAT, sectors per track, heads, and hidden sectors.

FAT32 adds fields for sectors per FAT32, root cluster number, FSInfo sector, and backup boot sector.

Every offset is interpreted as a little-endian value. A wrong byte order produces nonsense values.

### 2.2 FAT entry values

Each cluster has an entry. On FAT12 entries are packed three to two bytes. On FAT16 each entry is two bytes. On FAT32 each entry is four bytes with the high four bits reserved.

Special values mark free clusters, reserved clusters, bad clusters, and end of chain. The exact values are defined by the specification.

The examiner reads entries to reconstruct chains. A chain that loops or points to a free cluster indicates damage.

### 2.3 Directory entries

A standard directory entry is 32 bytes. It holds an 11-byte name, an attribute byte, a case byte, creation time and date fields, access date, high cluster bits, write time and date, low cluster bits, and file size.

The name uses an eight-dot-three convention with the name and extension padded by spaces. The first byte is set to `0xE5` when the entry is deleted. A value of `0x00` means the entry and all following entries are unused.

Attributes mark a volume label, directory, archive, hidden, or read-only object.

### 2.4 Long file names

Long file names are stored in extra directory entries placed before the short entry. Each long entry holds part of the name in UTF-16 characters. The entries are numbered in reverse order. A checksum links them to the short entry.

An examiner who reads only short entries loses the full name. Recovery tools reconstruct the long name from the sequence and checksum.

### 2.5 Timestamps in FAT

FAT stores creation, modification, and access values. Creation and modification include a time and a date. Access stores only a date.

Time has a two-second resolution. Dates begin at 1980. FAT does not store a timezone. An examiner reports FAT times as recorded local wall-clock values unless the system timezone is known.

### 2.6 FAT32 FSInfo

FAT32 includes an FSInfo sector. It records a hint for the next free cluster and the count of free clusters. These values are hints, not authoritative. An examiner should not treat them as exact allocation state.

### 2.7 Comparison of variants

The table below compares the three variants.

| Property | FAT12 | FAT16 | FAT32 |
|---|---|---|---|
| Entry width | 12 bits | 16 bits | 28 bits used of 32 |
| Typical media | Floppy disks | Small cards | USB drives and cards |
| Root directory | Fixed | Fixed | Cluster chain |
| Backup boot sector | No | Rare | Yes |
| Maximum clusters | About 4,084 | About 65,524 | Large |

The table is a guide. Exact limits depend on the specification and implementation.

### 2.8 Structure map

The diagram shows how FAT structures connect.

```mermaid
flowchart TD
  A["Boot sector and BPB"] --> B["Define sector and cluster size"]
  B --> C["Locate FAT copies"]
  C --> D["Locate root directory"]
  D --> E["Read directory entries"]
  E --> F["Find first cluster and size"]
  F --> G["Walk FAT chain"]
  G --> H["Read data clusters"]
  H --> I["Validate and hash content"]
```

The diagram shows the dependency order. A wrong BPB value breaks every later step and produces plausible but incorrect results.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records the BPB values, the FAT copy used, the directory entry bytes, and the cluster chain. Example: the entry at this offset carries a deletion marker and records first cluster and size.

### 3.2 Interpretation

Interpretation reconstructs the file. A chain that ends cleanly supports a complete file. A chain that breaks suggests fragmentation or damage.

Interpretation must not claim who created or deleted the file. FAT records operations, not people.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- This entry names a file with this size and first cluster.
- The chain visits these clusters.
- The data at those clusters matches this format and hash.
- The entry carries a deletion marker.

Unsupported conclusions include the following.

- A named person deleted the file.
- The recorded time is the exact time of a human action.
- The file was intentionally hidden.

### 3.4 Artifact creation

Creating a file writes a directory entry and marks clusters in the FAT. Writing data may extend the chain. Deletion marks the entry and frees clusters. Renaming changes the name bytes while keeping the chain.

Residue remains in data areas until clusters are reused. FAT has no journal, so deleted entries are the main change record.

This absence is important. A FAT image cannot show a history beyond what surviving entries and data reveal. An examiner should not assume that routine operations were logged elsewhere on the volume.

### 3.5 Reliability and limitations

Reliability is moderate. Deleted entries survive until overwritten. FAT chains may be cleared on deletion, which forces carving by size and starting cluster.

The boot sector is a single point of failure. FAT32 provides a backup. FAT12 and FAT16 may not.

### 3.6 Alternative explanations

A deleted entry may come from a user action, an application cleanup, or a format operation. A broken chain may come from damage, an interrupted write, or deliberate manipulation. A long name mismatch may come from a tool that wrote an inconsistent entry.

### 3.7 Correlation

FAT findings combine with other evidence. A file time can be compared with the super timeline. A recovered name can be compared with application artifacts. Use path text for other domains.

### 3.8 Common mistakes

The first mistake is ignoring long file name entries. The second is trusting FSInfo counts. The third is assuming a deleted entry means erased data. The fourth is treating FAT local times as UTC. The fifth is claiming that deletion shows intent by a person.

### 3.9 Worked scenario

An examiner finds a deleted directory entry with a short name and three long name entries. The entry records a size and first cluster. The FAT chain for that cluster is cleared.

The examiner reconstructs the long name from the entries and checks the checksum. The size suggests how many clusters to read. The examiner extracts that range and validates it as an image file.

The interpretation is limited. A file with that name and size existed. Its content may be recoverable. The examiner does not say who deleted it or when.

---

## 4. Practical Implementation

### 4.1 Inspecting the boot sector

```bash
# Show the first 96 bytes of a FAT volume boot sector
xxd -l 96 working/volume.dd
```

Purpose: inspect BPB fields. Installation: `xxd`. Syntax: `xxd -l LENGTH FILE`. Privileges: none. Expected output: hexadecimal bytes with an ASCII column. Interpretation: bytes per sector and sectors per cluster appear at documented offsets. Limitation: values must be read little-endian.

### 4.2 The Sleuth Kit

```bash
# List directory entries including deleted ones
fls -r -d -o 2048 working/volume.dd
```

Purpose: enumerate FAT entries. Installation: The Sleuth Kit. Syntax: `fls -r -d -o OFFSET IMAGE`. Privileges: none. Expected output: names with metadata addresses. Interpretation: deleted entries are leads. Limitation: long names may be reconstructed by the tool.

### 4.3 Python: parsing the BPB

This script reads key BPB fields from a volume image. It reads only.

```python
#!/usr/bin/env python3
"""Read key BIOS parameter block fields from a FAT image."""
import struct
from pathlib import Path

IMAGE = Path("working/volume.dd")

def main():
    with IMAGE.open("rb") as handle:
        boot = handle.read(96)
    bps = struct.unpack_from("<H", boot, 11)[0]
    spc = boot[13]
    reserved = struct.unpack_from("<H", boot, 14)[0]
    fats = boot[16]
    root_entries = struct.unpack_from("<H", boot, 17)[0]
    print(f"bytes_per_sector={bps}")
    print(f"sectors_per_cluster={spc}")
    print(f"reserved_sectors={reserved}")
    print(f"fat_copies={fats}")
    print(f"root_entries={root_entries}")

if __name__ == "__main__":
    main()
```

Objective: extract BPB values. Dependencies: Python 3 standard library. Installation: none. Structure: `struct.unpack_from` with little-endian format. Execution: `python3 parse_bpb.py`. Expected output: labeled values. Interpretation: these values define all other offsets. Error handling: a short read raises an error. Limitation: FAT32 fields are not read here. Code validation: NOT_TESTED.

### 4.4 Python: decoding FAT timestamps

```python
#!/usr/bin/env python3
"""Decode a FAT date and time word pair."""
import datetime as dt

def decode(date_word, time_word):
    year = 1980 + ((date_word >> 9) & 0x7F)
    month = (date_word >> 5) & 0x0F
    day = date_word & 0x1F
    hour = (time_word >> 11) & 0x1F
    minute = (time_word >> 5) & 0x3F
    second = (time_word & 0x1F) * 2
    return dt.datetime(year, month, day, hour, minute, second)

def main():
    sample = decode(0x5A3C, 0x8A00)
    print(sample.isoformat())

if __name__ == "__main__":
    main()
```

Objective: convert FAT fields to a readable time. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 fat_time.py`. Expected output: an ISO string shown as illustrative. Interpretation: the value is local wall-clock time with two-second resolution. Error handling: invalid fields raise an error. Limitation: no timezone is attached. Code validation: NOT_TESTED.

### 4.5 Python: directory entry inventory

```python
#!/usr/bin/env python3
"""List directory entries from a FAT data area sample."""
from pathlib import Path

IMAGE = Path("working/volume.dd")
OFFSET = 2048
COUNT = 512

def main():
    with IMAGE.open("rb") as handle:
        handle.seek(OFFSET)
        data = handle.read(COUNT * 32)
    for index in range(COUNT):
        entry = data[index * 32:(index + 1) * 32]
        if not entry or entry[0] == 0x00:
            break
        marker = entry[0] == 0xE5
        name = entry[:11].decode("ascii", errors="replace")
        print(index, "deleted" if marker else "active", name)

if __name__ == "__main__":
    main()
```

Objective: enumerate entries and mark deletions. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 fat_entries.py`. Expected output: indexed names with status. Interpretation: many entries are part of long name sequences. Code validation: NOT_TESTED.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline parses BPB values, walks directory trees, reconstructs long names, and hashes content. Deleted entries are flagged. Results carry the image identifier and offsets.

### 5.2 Cross-source correlation

FAT times can be compared with the super timeline. Recovered names can be compared with application artifacts. A file on a removable drive can be compared with mount records.

### 5.3 Anti-forensic indicators

Indicators include many entries with deletion markers, chains cleared on deletion, boot sectors overwritten, and inconsistent long name checksums. These are observations, not proof of who acted.

### 5.4 Encrypted volumes

FAT itself provides no encryption. An encrypted container stored on a FAT volume hides its content. The FAT metadata may still show the container file name and size.

### 5.5 Research and validation

FAT specifications are stable. Tools are well understood. Validation still requires lab images with known structures. Test images help confirm BPB interpretation and long name reconstruction.

### 5.6 Reporting

A report states BPB values, entry offsets, names, chains, hashes, tools, and alternatives. It separates observation from interpretation. FAT timestamps are reported as recorded local values with timezone uncertainty. It never claims that a deletion proves who acted.

A method section records the image hash, the tool versions, the FAT copy used, and the validation steps. A reader needs this to judge whether a recovered chain is reliable. A chain read from one FAT copy that disagrees with the other is flagged.

### 5.9 Common errors in FAT analysis

A frequent error is assuming the media uses FAT32 because it is large. The variant depends on cluster count. The examiner computes the count from the BPB.

Another error is reading a multi-byte field in the wrong order. FAT stores little-endian values. A big-endian read produces impossible sizes.

A third error is trusting the FSInfo free count. It is a hint. The authoritative state comes from the FAT entries themselves.

A fourth error is reporting FAT times in UTC without a basis. FAT has no timezone. The value is local wall-clock time as recorded by the device.

### 2.9 FAT12 entry packing

FAT12 packs entries three to two bytes. To read an entry, the examiner computes a byte offset from the cluster number. If the cluster number is even, the entry uses the low twelve bits of the two-byte value at that offset. If it is odd, the entry uses the high twelve bits.

This packing is a common source of parser errors. A tool that treats entries as aligned 16-bit values reads wrong chains. An examiner validates a parser against a known image before casework.

### 2.10 Root directory differences

On FAT12 and FAT16 the root directory occupies a fixed area after the FAT copies. Its size comes from the root entry count in the BPB. It cannot grow beyond that limit.

On FAT32 the root directory is a normal cluster chain whose first cluster comes from the BPB. This removes the fixed limit. It also means the root directory can be fragmented.

The difference matters for recovery. A deleted root entry on FAT12 sits in a known area. On FAT32 it sits in a data cluster that may be reused.

### 2.11 Cluster chains and fragmentation

A large file may occupy clusters that are not contiguous. The FAT chain records the order. Fragmentation has two forensic effects.

First, carving by contiguous range fails. A carved file may contain only the first fragment. Second, deleted chains may be cleared, so the examiner cannot rely on the table. Recovery then depends on file signatures and size estimates.

### 3.10 Reliability of FAT evidence

FAT evidence is useful but bounded. Deleted names survive until the entry space is reused. Data survives until clusters are reused. On a busy removable drive, both can happen quickly.

The FAT copies provide some redundancy. An examiner compares them. A disagreement suggests damage or manipulation. The backup boot sector on FAT32 provides another check.

The FSInfo sector is not a copy of the FAT. It holds hints only. Treating it as authoritative is a known error.

### 3.11 Worked scenario with alternatives

Consider a USB drive with a deleted entry for a document. The short name and long name entries are intact. The FAT chain is cleared. The size field suggests twelve clusters.

The examiner records the entry bytes and offset. The long name is reconstructed and the checksum verified. Twelve clusters are read from the recorded starting point. The result is validated as a document.

The interpretation is limited. A file with that name and size once existed. The extracted bytes may be its content. Possible alternatives include a different file that reused the same clusters and a partial overwrite.

The examiner does not say who deleted the file or when a person acted.

### 3.12 Time interpretation

FAT times are local wall-clock values. There is no timezone field. The examiner records the timezone of the acquisition system only as an assumption.

Clock drift also matters. A device clock may have been wrong. Without independent evidence, the recorded times are presented as values, not as absolute event times. See [[File-Timestamps]] for the general treatment.

### 4.6 Python: FAT12 entry extraction

This function reads a FAT12 entry for a given cluster and shows the bit handling.

```python
#!/usr/bin/env python3
"""Read a FAT12 cluster entry from a table image."""
from pathlib import Path

TABLE = Path("working/fat.bin")

def fat12_entry(table, cluster):
    offset = cluster + (cluster // 2)
    pair = int.from_bytes(table[offset:offset + 2], "little")
    if cluster % 2 == 0:
        return pair & 0x0FFF
    return (pair >> 4) & 0x0FFF

def main():
    table = TABLE.read_bytes()
    for cluster in [2, 3, 4, 5]:
        print(cluster, hex(fat12_entry(table, cluster)))

if __name__ == "__main__":
    main()
```

Objective: demonstrate FAT12 entry unpacking. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 fat12_entry.py`. Expected output: cluster numbers and hex values. Interpretation: special values indicate end of chain or free clusters. Code validation: NOT_TESTED.

### 4.7 Python: walking a FAT16 chain

```python
#!/usr/bin/env python3
"""Walk a FAT16 chain from a starting cluster."""
from pathlib import Path

TABLE = Path("working/fat.bin")
END = 0xFFF8

def read_entry(table, cluster):
    offset = cluster * 2
    return int.from_bytes(table[offset:offset + 2], "little")

def main():
    table = TABLE.read_bytes()
    cluster = 10
    chain = []
    while 2 <= cluster < 0xFFF0 and len(chain) < 1000:
        chain.append(cluster)
        cluster = read_entry(table, cluster)
        if cluster >= END:
            break
    print(chain)

if __name__ == "__main__":
    main()
```

Objective: reconstruct a cluster chain. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 fat16_chain.py`. Expected output: a list of cluster numbers. Interpretation: a loop or short chain suggests damage. The limit prevents infinite loops. Code validation: NOT_TESTED.

### 4.8 Validation

Validate FAT findings by parsing the image with a second tool. Confirm BPB values and compare extracted content hashes. Record the FAT copy used.

### 5.7 Additional limitations

FAT has no access control and no journal. It cannot show who accessed a file. It cannot show operations older than the surviving entries. These limits are structural, not tool failures.

### 5.8 Reporting detail

A report states BPB values, offsets, names, chain clusters, hashes, and tool versions. It reports times as recorded local values. It states that deletion does not identify a person.

---

## Summary

The FAT family uses a file allocation table to link clusters into chains. FAT12, FAT16, and FAT32 differ in entry width and layout. Directory entries hold names, times, size, and first cluster. Deletion marks the name and frees clusters, often leaving data. Parse the BPB first, then entries, then chains. State limits on times and intent.

---

## References

- [Microsoft FAT File System Specification](https://learn.microsoft.com/en-us/windows/win32/fileio/fat-file-system) — Microsoft. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [Linux kernel FAT documentation](https://www.kernel.org/doc/html/latest/filesystems/vfat.html) — The Linux Kernel Organization. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
