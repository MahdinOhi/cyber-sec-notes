---
title: MFT and MFTMirr
aliases:
  - $MFT and $MFTMirr
  - NTFS Metadata Mirror
tags:
  - digital-forensics
  - file-system-analysis
  - ntfs
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: NTFS ext4 APFS Internals
difficulty: advanced
---

# MFT and MFTMirr

> [!info]+ Key idea
>
> `$MFT` is the Master File Table itself, and `$MFTMirr` is a small mirror of its first records stored elsewhere on the volume. Together they let the operating system find and repair the metadata database after damage, and they give the examiner two independent views of the most important NTFS structures.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Never run repair utilities on original media. A repair changes metadata and destroys the state that an examiner needs to observe.

---

## 1. Fundamentals: The Table and Its Mirror

`$MFT` is a file that contains the Master File Table. It is record 0 in its own table. The boot sector tells NTFS where the first cluster of `$MFT` is located. From that cluster, NTFS reads record 0, finds the run list for `$MFT`, and can read the whole table. `$MFTMirr` is record 1. It holds a copy of the first four MFT records, and it is placed at a different cluster address so that damage to one area does not destroy both copies.

The mirror is small. It is not a full backup of the MFT. It exists so the operating system can recover from damage to the beginning of `$MFT`. The first four records are `$MFT`, `$MFTMirr`, `$LogFile`, and `$Volume`. These are enough to locate the log and the volume metadata when the primary copy is unreadable. NTFS also stores a copy of the boot sector at the end of the volume in some configurations.

For an examiner, the two files have different values. `$MFT` is the primary source of truth for the current file inventory and for deleted records. `$MFTMirr` is a check on the first records and may preserve older versions of them. If the two disagree, the disagreement is a finding that needs explanation.

### 1.1 Why a mirror exists

NTFS was designed for reliability on disk systems of the 1990s. A bad sector near the start of the volume could make the MFT unreadable. By placing a copy of the critical first records elsewhere, NTFS can still boot and run a repair. The design also helps after a partial write caused by a crash. `$LogFile` records metadata transactions, and the mirror helps the repair process find the structures it must replay.

On modern storage, bad sectors are less visible because drives remap them. The mirror remains part of the format. Its forensic value has grown because it can preserve a second copy of metadata that attackers may overlook.

### 1.2 Terminology

| Term | Meaning |
|---|---|
| `$MFT` | System file that contains the Master File Table |
| `$MFTMirr` | System file that mirrors the first MFT records |
| BPB | BIOS Parameter Block, the structure in the boot sector that describes the volume |
| MFT cluster | Cluster address of the start of `$MFT` from the BPB |
| Mirror cluster | Cluster address of the start of `$MFTMirr` from the BPB |
| Run list | Mapping of a file's clusters, used by `$MFT` to describe its own location |
| Chkdsk | Windows disk check utility that can repair NTFS metadata |

### 1.3 A simple example

A volume is formatted with 4096-byte clusters. The boot sector says that `$MFT` starts at cluster 2048. The examiner seeks to byte offset 2048 multiplied by 4096 and reads record 0. That record describes `$MFT` and contains a non-resident `$DATA` attribute with a run list. The run list may show that the MFT is contiguous for several megabytes. The boot sector also says that `$MFTMirr` starts at cluster 16. The examiner reads the mirror there and compares the first four records with the primary copy. If the mirror shows an older `$Volume` record, that may indicate a recent volume label change.

---

## 2. Technical Internals

### 2.1 The boot sector as the entry point

The boot sector is sector 0 of the volume. It contains a jump instruction, an OEM name, the BIOS Parameter Block (BPB), and boot code. The BPB includes bytes per sector, sectors per cluster, reserved sectors, number of file allocation tables (zero for NTFS), total sectors, media descriptor, sectors per track, number of heads, hidden sectors, total sectors for large volumes, the cluster address of `$MFT`, the cluster address of `$MFTMirr`, clusters per MFT record, clusters per index block, volume serial number, and a checksum.

Two BPB fields are essential. The `$MFT` logical cluster number gives the start of the primary table. The `$MFTMirr` logical cluster number gives the start of the mirror. Both are cluster addresses, not byte addresses. To convert, multiply by sectors per cluster and bytes per sector.

The "clusters per MFT record" field needs care. If the value is positive, it is the number of clusters per record. If it is negative as a signed byte, the record size is 2 raised to the power of the absolute value. A value of 0xF6 as a signed byte is minus 10, which gives 2 to the power of 10, or 1024 bytes. This is the common encoding. An examiner who reads it as an unsigned 246 will calculate a wrong record size.

### 2.2 The relationship between the files

```mermaid
flowchart TD
  BOOT["Boot sector BPB"] --> MFTADDR["MFT logical cluster number"]
  BOOT --> MIRRADDR["MFTMirr logical cluster number"]
  MFTADDR --> MFT["$MFT file"]
  MIRRADDR --> MIRR["$MFTMirr file"]
  MFT --> R0["Record 0 describes $MFT"]
  MFT --> R1["Record 1 describes $MFTMirr"]
  R0 --> RUNS["Run list of the MFT"]
  RUNS --> TABLE["All MFT records"]
  TABLE --> USER["User file records"]
  MIRR --> COPY["Copies of records 0 to 3"]
  COPY --> REPAIR["Repair path after damage"]
```

The boot sector points to both files. Record 0 of `$MFT` contains the run list for the whole table. The mirror holds copies of records 0 through 3. The repair path uses the mirror when the primary copy of those records is damaged.

### 2.3 What the mirror contains

`$MFTMirr` contains four complete MFT records in most NTFS versions. The first copy describes `$MFT`, so it may contain a run list for the table. The second describes `$MFTMirr` itself. The third describes `$LogFile`. The fourth describes `$Volume`. NTFS updates the mirror when these records change, but not necessarily at the same instant. The mirror can therefore be slightly older than the primary copy.

A common misconception is that `$MFTMirr` holds the first four records of the user file area. It does not. It holds the first four system records. Another misconception is that the mirror can restore deleted files. It cannot, because deleted user records live far beyond record 3.

### 2.4 Allocation and fragmentation of $MFT

When a volume is formatted, NTFS reserves an area for `$MFT` near the start of the data region. The initial size depends on volume size. As files are created, the table grows in chunks. NTFS tries to keep the MFT contiguous, but it cannot guarantee this on a busy volume. The run list in record 0 describes all fragments.

A heavily fragmented MFT causes problems for examination. A tool that assumes contiguity will read wrong bytes. A tool that follows the run list will read correctly. The examiner should verify that the parser uses record 0 rather than the boot sector alone for the full table. The boot sector only gives the first cluster.

### 2.5 Repair behaviour

When NTFS detects damage in the first records, it can use `$MFTMirr` during a consistency check. The utility replays `$LogFile` transactions and rebuilds the table. On a live system this changes metadata. On evidence it is forbidden. The correct procedure is to image the original, verify the image, and run any repair only on a separate working copy. Even then, the repaired copy must be labelled as derived evidence because its metadata differs from the image.

Repair can also create artifacts. A repaired volume may contain new entries in `$LogFile`, changed sequence numbers, and files in `found.000` or similar directories. An examiner must distinguish artifacts created by the repair from artifacts created before acquisition.

### 2.6 Boot sector backup

Some NTFS volumes keep a backup of the boot sector near the end of the volume. This backup can help when the primary boot sector is damaged. It is not part of `$MFTMirr`. The examiner should record whether the backup exists and compare the two copies. Differences in the `$MFT` cluster address can indicate a relayout or a deliberate change.

---

## 3. Forensic Analysis of $MFT and $MFTMirr

### 3.1 Observable evidence

From `$MFT` the examiner observes the full record inventory, allocated and deleted. From record 0 the examiner observes the run list and the size of the table. From `$MFTMirr` the examiner observes copies of the first four records. Comparing the two reveals differences in timestamps, volume flags, and run lists. The boot sector gives the cluster addresses and the record size encoding.

### 3.2 Artifact creation and storage

`$MFT` is updated constantly as files change. `$MFTMirr` is updated when its four records change. `$LogFile` records changes to both. The mirror is stored at a fixed cluster from the boot sector, so it is easy to find. The primary table may be fragmented, so its full extent is known only from its run list.

Deleting files does not change `$MFTMirr` because user records are outside the mirrored range. This is useful. The mirror is a stable reference point that an attacker may not think to modify.

### 3.3 Recovery methods

Recovery from `$MFT` follows the run list in record 0. Recovery from `$MFTMirr` reads four records at the mirror cluster. If the primary record 0 is damaged, the mirror copy may still give a valid run list for the table. If the boot sector is damaged, the mirror and a backup boot sector may help locate both files.

When the MFT area is partially overwritten, the examiner can carve records from unallocated space and compare them with the mirror. A carved record 0 that matches the mirror is strong evidence of an earlier MFT layout. Differences can show that the MFT moved or grew.

### 3.4 Supported conclusions

A valid boot sector supports the conclusion that the volume used the recorded cluster size and record size. A run list that shows multiple extents supports the conclusion that the MFT is fragmented. A difference between the primary and mirror copies of `$Volume` supports the conclusion that at least one copy changed after the other was written. A valid mirror supports the conclusion that the volume used NTFS and that the first four system records were intact at some point.

### 3.5 Unsupported conclusions

The mirror does not prove that the volume was never damaged. It does not prove that all user records are intact. It does not prove when a change occurred. A run list does not prove that the MFT was contiguous at an earlier time. A difference between copies does not prove tampering, because normal update ordering can produce it.

### 3.6 Alternative explanations

A mismatch between `$MFT` and `$MFTMirr` can come from a crash between updates, from a repair utility, from a tool that wrote metadata on a live system, or from deliberate modification. A fragmented MFT can come from normal use, from a small initial allocation, or from a clone operation. A damaged boot sector can come from hardware failure, malware, or an interrupted update.

### 3.7 Reliability and limitations

The mirror is reliable when its records pass fixup checks. It is limited to four records. The primary table is the only complete source for user files. On solid-state drives, TRIM can reduce the survival of old MFT copies. On encrypted volumes, neither file can be read until the volume is unlocked.

### 3.8 Correlation

Correlate the boot sector values with `$Boot` as a file, record 7. Correlate record 0's run list with `$Bitmap` to check that the MFT clusters are marked allocated. Correlate `$Volume` flags with event logs that show unclean shutdowns. Correlate differences between mirror and primary with `$LogFile` transactions.

---

## 4. Practical Implementation

### 4.1 Environment

Use a Linux laboratory system with The Sleuth Kit and a hex viewer. All commands are reference syntax. Validation status for all code is `NOT_TESTED`. Shown output is illustrative and not captured.

### 4.2 Reading the boot sector with fsstat

```bash
# Purpose: print NTFS volume information from the working copy
fsstat /cases/CASE-0001/working/ntfs.img > /cases/CASE-0001/output/fsstat.txt
```

Expected illustrative output includes sector size, cluster size, total sectors, `$MFT` cluster, `$MFTMirr` cluster, clusters per MFT record, and volume serial number. Interpretation: check that the record size is 1024 bytes and that the mirror cluster differs from the MFT cluster. If the mirror address points inside the MFT area, the image may be malformed.

Errors include pointing at a partition image with an offset. If the image contains a whole disk, use the appropriate offset option. Limitation: `fsstat` reports the parsed boot sector, not necessarily the backup copy.

### 4.3 Extracting the mirror file

```bash
# Purpose: extract MFT record 1 which describes $MFTMirr
icat /cases/CASE-0001/working/ntfs.img 1 > /cases/CASE-0001/output/mirr_record_1.bin

# Purpose: read the mirror records at the cluster given by the BPB
dd if=/cases/CASE-0001/working/ntfs.img of=/cases/CASE-0001/output/mirr_area.bin bs=4096 skip=16 count=4 status=none
```

`icat` extracts record 1 from the parsed table. `dd` reads four clusters from mirror cluster 16 with a 4096-byte cluster size. The `status=none` flag suppresses progress output. Interpretation: the `dd` output should contain four records beginning with `FILE`. If it does not, the cluster address or cluster size is wrong.

Errors include an incorrect `bs` value. The forensic relevance is that `dd` provides a raw view independent of the parser. Limitation: `dd` must not be pointed at the original evidence with write flags.

### 4.4 Parsing BPB fields with Python

```python
# Objective: read key BPB fields from an NTFS boot sector
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import struct
from pathlib import Path

IMAGE = Path("/cases/CASE-0001/working/ntfs.img")

with IMAGE.open("rb") as handle:
    boot = handle.read(512)

oem = boot[3:11].decode("ascii", errors="replace")
bytes_per_sector = struct.unpack_from("<H", boot, 11)[0]
sectors_per_cluster = boot[13]
reserved_sectors = struct.unpack_from("<H", boot, 14)[0]
total_sectors_16 = struct.unpack_from("<H", boot, 16)[0]
media = boot[21]
total_sectors_32 = struct.unpack_from("<I", boot, 32)[0]
mft_cluster = struct.unpack_from("<Q", boot, 48)[0]
mirror_cluster = struct.unpack_from("<Q", boot, 56)[0]
clusters_per_record = struct.unpack_from("<b", boot, 64)[0]

if clusters_per_record > 0:
    record_size = clusters_per_record * sectors_per_cluster * bytes_per_sector
else:
    record_size = 2 ** (-clusters_per_record)

print("oem:", oem)
print("bytes_per_sector:", bytes_per_sector)
print("sectors_per_cluster:", sectors_per_cluster)
print("mft_cluster:", mft_cluster)
print("mirror_cluster:", mirror_cluster)
print("record_size:", record_size)
```

The script reads 512 bytes and unpacks fields at documented BPB offsets. The signed read at offset 64 handles the negative encoding. Interpretation: `oem` should read `NTFS    ` for a standard volume. `bytes_per_sector` is usually 512. `record_size` should be 1024.

Error handling is minimal. A production script should validate the signature and file length. Evidence integrity: the image is opened read-only. Limitation: the script assumes a standard NTFS boot sector layout and does not handle whole-disk offsets.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

An enterprise workflow parses the boot sector and both MFT files for every image. It stores BPB fields, the MFT run list, mirror cluster, record size, and a hash of the first four primary and mirror records. Comparing hashes across images can reveal a common source or a cloned volume. A change in the `$MFT` cluster across two images of the same system may indicate relayout or an incomplete image.

Automation should record parse confidence. A boot sector that fails validation should not be used to calculate offsets. A run list that contains an invalid entry should be logged and skipped rather than guessed.

### 5.2 Timeline construction

`$MFT` drives the file timeline. `$MFTMirr` contributes four records, mainly `$Volume` and `$LogFile`. Changes to `$Volume` flags can be compared with shutdown events in event logs. The mirror timestamps may preserve an earlier state. A timeline builder should include both copies with a source label so the reader knows which file supplied each time.

### 5.3 Cross-source correlation

Correlate the record 0 run list with `$Bitmap` cluster allocation and with `$LogFile` transactions. A run list that points to clusters marked free is an inconsistency worth reporting. Correlate the volume serial number from the BPB with registry or event log references to the volume. Correlate `$Volume` dirty flags with unclean shutdown records.

### 5.4 Encrypted and damaged volumes

BitLocker encrypts the volume, so BPB fields may not be visible until the volume is unlocked. Some BitLocker volumes keep a cleartext boot sector that identifies the encrypted volume. The examiner should acquire and hash the encrypted image first. On a damaged volume, a backup boot sector and `$MFTMirr` can help locate the structures. Repair must happen only on a working copy.

### 5.5 Anti-forensic indicators

An attacker might modify the BPB to mislead a parser, corrupt record 0, or alter the mirror. Indicators include a mirror cluster that points into the MFT, a record size value that does not match observed record boundaries, a run list with impossible extents, and primary and mirror copies that disagree in the volume serial number. These indicators require comparison with a baseline or a second image. Normal repair activity can produce some of the same patterns.

### 5.6 Research and emerging techniques

Research focuses on reconstructing fragmented MFTs from log data, recovering older boot sector copies, and validating mirror consistency across volume versions. Newer Windows features change how the MFT is allocated, so parsers need regular testing against synthetic images with known layout. Deterministic validation remains the standard. Statistical methods can rank candidates but should not replace structural checks.

---

### Worked Example: A Damaged Primary MFT

This example is a teaching scenario. It does not describe a real case. The examiner has a working copy of an NTFS image. The primary boot sector is readable. It reports 512 bytes per sector, 8 sectors per cluster, `$MFT` at cluster 2048, and `$MFTMirr` at cluster 16. The signed clusters-per-record field is `0xF6`, so each record is 1024 bytes. The byte offset of `$MFT` is 2048 multiplied by 8 and then by 512, which is 8,388,608. The byte offset of `$MFTMirr` is 16 multiplied by 8 and then by 512, which is 65,536.

The examiner reads record 0 at the MFT offset. Its signature is `BAAD`. Its fixup array is present, but several attributes are truncated. Record 1 at the same area is also unreadable. The primary table cannot be walked with confidence. The examiner does not repair the image. Instead, the examiner reads four records at the mirror offset. Each begins with `FILE`. The first mirror record describes `$MFT` and contains a non-resident `$DATA` attribute with a run list. The run list shows three extents, so the MFT is fragmented. This is an important observation. A tool that assumes a contiguous MFT would read wrong bytes after the first extent.

The examiner writes the run list into a table. Each extent has a physical start cluster and a cluster count. Multiplying by 4096 bytes per cluster gives byte offsets. The examiner then reads record 0 from each extent and finds one copy with a valid `FILE` signature and correct fixups. This copy is a later version of record 0 than the mirror copy, because its LSN is higher. The examiner now has a valid map of the MFT.

Next, the examiner compares the mirror copies of records 2 and 3 with the recovered primary copies. Record 2 describes `$LogFile`. Both copies agree on the run list. Record 3 describes `$Volume`. The mirror copy has an older volume name. The examiner records the difference as an observation. The interpretation is that the volume label changed after the mirror was last updated. The alternative explanation is that a repair utility changed one copy. Without a log entry or event record, the examiner cannot choose between them.

The examiner then parses the whole MFT with the recovered run list. Deleted records are found, but some names are missing. The examiner reads `$LogFile` transactions and finds fragments of two MFT records with names. These are derived from a second source and are labelled as such. The final report states which names came from the primary MFT, which came from the mirror, and which came from log data. Each source is recorded separately.

### Common Offset Errors

The first common error is forgetting to apply a partition offset. If the image contains a whole disk with a GUID Partition Table (GPT), the NTFS volume may start at sector 2048 or later. All cluster offsets must be added to that base. A parser without the offset will read the partition table instead of the boot sector.

The second error is treating the clusters-per-record field as unsigned. A value of `0xF6` is 246 as an unsigned byte but minus 10 as a signed byte. The correct record size is 2 to the power of 10, or 1024 bytes. A parser that uses 246 will calculate an enormous record size and fail.

The third error is assuming the mirror is a full copy. It holds only the first four records. An examiner who expects to recover deleted user files from `$MFTMirr` will be disappointed. The mirror is a repair aid and a check on early metadata, not a backup of the volume inventory.

The fourth error is running a repair utility on evidence. Any repair writes new metadata. If a repair is needed for analysis, the examiner must make a new working copy, run the repair there, and label the result as derived evidence. The original image stays untouched.

### Why the Two Copies Can Differ

NTFS updates the primary and mirror records at different times. A change to `$Volume`, such as a label change or a dirty flag update, may be written to the primary record first. The mirror is updated later. A crash between the two writes leaves them different. This is normal behaviour and does not prove tampering.

A difference in the `$MFT` run list is more significant. It suggests that the table was extended or moved after the mirror was written. The examiner should compare the run list with cluster allocation state. If the new extents are allocated and the old extents are free, a grow operation is likely. If both are allocated, the table may have been relocated by a repair. Each possibility should be recorded with its evidence.

### Field Reference for the Boot Sector and Mirror

The table below summarizes the fields an examiner reads most often. Each field has a direct forensic use. None of them proves who acted on the system.

| Field | Direct forensic use | Main limitation |
|---|---|---|
| Bytes per sector | Converts sector counts to byte offsets | May be emulated on advanced format drives |
| Sectors per cluster | Converts cluster counts to byte offsets | Wrong value breaks all later offsets |
| MFT logical cluster number | Locates the start of `$MFT` | Gives only the first cluster, not the full extent |
| MFTMirr logical cluster number | Locates the mirror copy | Points to four records only |
| Clusters per MFT record | Determines record size | Negative signed value encodes a power of two |
| Volume serial number | Links the volume to configuration records | Can be changed by a reformat |
| Volume length | Checks image completeness | May disagree with a truncated image |
| Boot signature | Detects a damaged boot sector | Present on both valid and modified sectors |

A second table is useful for the four mirrored records.

| Record | File | What a difference between copies may mean |
|---|---|---|
| 0 | `$MFT` | The table was extended or relocated |
| 1 | `$MFTMirr` | The mirror itself was updated at a different time |
| 2 | `$LogFile` | The log was resized, recreated, or cleared |
| 3 | `$Volume` | The label, flags, or version changed |

An examiner should not treat a difference as suspicious by itself. NTFS updates primary and mirror records at different times. A crash between writes leaves them different. A repair utility also changes them. The examiner needs a log entry, an event record, or a second image to choose an explanation.

### Recording the Evidence Chain

The examiner should record the offset used for every read. A whole-disk image needs a partition offset. A partition image does not. If two examiners use different offsets, they will read different bytes and produce different reports. The command log should include the offset option for every tool.

The examiner should also record the record size calculation. Write the raw byte value, its signed interpretation, and the resulting size. For a value of `0xF6`, the signed value is minus 10 and the size is 1024 bytes. This simple line prevents a common error.

When a backup boot sector is available, hash it and compare it with sector 0. A difference in boot code may reflect a bootloader update. A difference in the MFT cluster field may reflect a relayout. A difference in the volume serial number may reflect a reformat or a clone. Each possibility should be listed.

Finally, the examiner should state which copy supplied each conclusion. A value read from the primary MFT is not the same as a value read from the mirror. A report that mixes them without labels cannot be reviewed. Labelling is especially important when the two copies disagree.

## References

- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [NTFS Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview) — Microsoft Learn. Accessed 2026-11-27.
- [libfsntf](https://github.com/libyal/libfsntf) — Joachim Metz. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
