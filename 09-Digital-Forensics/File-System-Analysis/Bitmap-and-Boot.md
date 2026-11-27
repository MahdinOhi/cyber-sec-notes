---
title: Bitmap and Boot
aliases:
  - NTFS $Bitmap
  - NTFS $Boot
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

# Bitmap and Boot

> [!info]+ Key idea
>
> `$Bitmap` records which clusters are allocated, and `$Boot` describes the volume layout. They are small system files, but they let an examiner check allocation state, locate the Master File Table, and validate the structure of an NTFS image.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Do not boot from evidence media and do not run repair tools on it. A boot or repair changes metadata.

---

## 1. Fundamentals: Allocation Map and Volume Map

`$Bitmap` is MFT record 6. Its data attribute is a bitmap in which each bit represents one cluster of the volume. A set bit means the cluster is allocated. A clear bit means the cluster is free. NTFS uses this map when it allocates space for file data, directory indexes, and metadata files. The bitmap is itself a file, so its own clusters are marked allocated.

`$Boot` is MFT record 7. It contains a copy of the volume boot sector. The boot sector holds the BIOS Parameter Block (BPB) that describes sector size, cluster size, total sectors, the cluster address of `$MFT`, and the cluster address of `$MFTMirr`. Because record 7 is a file, an examiner can extract the boot sector through the MFT instead of reading sector 0 directly. This is useful when sector 0 is damaged.

Together these two files answer two questions. `$Boot` answers "where is everything?" and `$Bitmap` answers "what is in use?" An examiner uses both to validate a parsed image and to interpret deletion.

### 1.1 Why bitmaps matter

Allocation state is a strong forensic signal. When a file is deleted, NTFS frees its clusters in `$Bitmap`. The file content may still be in those clusters, but the bits now say free. If a new file is written, the bits become set again and the old content may be partially overwritten. By comparing bitmap state with file references from MFT records, an examiner can tell whether a deleted file's clusters are still available.

Bitmaps also exist at smaller scales. `$BITMAP` attributes inside MFT records mark which entries in an index or attribute list are used. These are different from the volume bitmap. Confusing them is a common error. The volume bitmap is the `$Bitmap` file. The index bitmap is an attribute inside a directory record.

### 1.2 Terminology

| Term | Meaning |
|---|---|
| Cluster | Smallest allocation unit on an NTFS volume |
| Volume bitmap | The `$Bitmap` file, one bit per cluster |
| Index bitmap | `$BITMAP` attribute inside a directory record |
| BPB | BIOS Parameter Block, layout description in the boot sector |
| VBR | Volume Boot Record, the boot sector as a structure |
| MFT LCN | Logical cluster number of `$MFT` from the BPB |
| Mirror LCN | Logical cluster number of `$MFTMirr` from the BPB |
| Allocation state | Whether a cluster is marked used or free |

### 1.3 A simple example

A volume has 4096-byte clusters. The `$Bitmap` file is 64 kilobytes, so it holds 524288 bits and can describe 524288 clusters. The examiner checks bit number 2048. It is set, so cluster 2048 is allocated. That cluster is the start of `$MFT`. Bit 16 is also set because `$MFTMirr` lives there. A deleted file once used clusters 9000 to 9005. Those bits are now clear, so the clusters are free and may still hold the old content.

The `$Boot` file contains the same BPB as sector 0. It says that bytes per sector is 512, sectors per cluster is 8, and the MFT starts at cluster 2048. Multiplying 2048 by 8 by 512 gives byte offset 8,388,608. The examiner seeks there to read record 0.

---

## 2. Technical Internals

### 2.1 The $Bitmap file

`$Bitmap` is a normal NTFS file with a non-resident `$DATA` attribute. Its data is a sequence of bytes interpreted from least significant bit to most significant bit within each byte. Bit 0 of byte 0 describes cluster 0, bit 1 describes cluster 1, and so on. The number of bytes depends on the cluster count of the volume.

NTFS allocates clusters from the bitmap. When a file grows, NTFS finds clear bits and sets them. When a file is deleted, NTFS clears the bits for its clusters. Metadata files have their bits set. Free space has clear bits. The bitmap does not record what used a cluster, only whether it is used.

A bitmap can become inconsistent after a crash. `$LogFile` records bitmap changes so recovery can replay them. An examiner who sees an allocated cluster with no corresponding file may be looking at a metadata area, a deleted file whose record was overwritten, or an inconsistency.

### 2.2 Index bitmaps

Inside a large directory record, `$BITMAP` marks which index blocks are in use. Inside an attribute list, it marks which entries are active. These bitmaps are small and usually resident. Deleting an index entry may clear a bit without erasing the entry bytes. Carving index blocks can recover names even when the file record is gone.

The distinction matters when a tool reports "bitmap file" without saying which one. The volume bitmap is at MFT record 6. An index bitmap is an attribute inside a directory record. The examiner should name the source explicitly in notes.

### 2.3 The $Boot file and BPB

```mermaid
flowchart TD
  SECTOR["Sector 0 VBR"] --> BPB["BIOS Parameter Block"]
  REC7["MFT record 7 $Boot"] --> COPY["Copy of the VBR"]
  COPY --> BPB
  BPB --> GEOM["Bytes per sector and sectors per cluster"]
  BPB --> MFTPTR["MFT logical cluster number"]
  BPB --> MIRRPTR["MFTMirr logical cluster number"]
  BPB --> SIZE["Clusters per MFT record"]
  GEOM --> OFFSET["Byte offset calculation"]
  MFTPTR --> OFFSET
  OFFSET --> REC0["MFT record 0"]
```

The diagram shows that both sector 0 and MFT record 7 contain boot information. The BPB provides geometry and pointers. Multiplying the MFT cluster number by sectors per cluster and bytes per sector gives the byte offset of record 0.

### 2.4 Key BPB fields

| Field | Typical value | Purpose |
|---|---:|---|
| Bytes per sector | 512 | Size of a physical or logical sector |
| Sectors per cluster | 8 | Number of sectors in one cluster |
| Reserved sectors | varies | Area before the file system data |
| Total sectors 16 or 32 or 64 | varies | Volume size |
| Media descriptor | 0xF8 | Fixed disk indicator |
| MFT logical cluster number | varies | Start of `$MFT` |
| MFTMirr logical cluster number | varies | Start of `$MFTMirr` |
| Clusters per MFT record | signed byte | Record size encoding |
| Clusters per index block | signed byte | Index block size |
| Volume serial number | varies | Identifier assigned at format |
| Boot signature | 0x55AA | End-of-sector marker |

The "clusters per MFT record" field needs special handling. A positive value is a cluster count. A negative signed byte means a power of two. The common value 0xF6 is minus 10, which gives 2 to the power of 10, or 1024 bytes. The index block value uses the same encoding, commonly 4096 bytes.

### 2.5 Boot code and its forensic meaning

The boot sector also contains executable boot code. On a Windows system the code loads the operating system bootloader. Malware can modify boot code to gain persistence. An examiner should compare the boot code with a known-good sample from the same Windows version and record any difference. A difference does not prove malware, because legitimate bootloader updates change the code.

The boot sector is a common target for anti-forensics because it is at a fixed location. Comparing sector 0 with the copy inside `$Boot` can reveal modification of one copy. If they differ, the examiner should record both hashes and investigate.

### 2.6 Relationship between bitmap and MFT

The bitmap and MFT must agree for an allocated file. If a record has a non-resident data attribute, the clusters in its runs should be marked allocated. If a record is not in use, its clusters should be marked free unless they were reused. A mismatch is important. It can result from a crash, from a repair, from carving artefacts, or from a tool that wrote to the volume.

For resident files there are no data clusters. The MFT record itself lives in clusters that are marked allocated. Deleting a resident file frees no data clusters, but the record slot becomes available. The bitmap therefore cannot show that a resident file was deleted.

---

## 3. Forensic Analysis

### 3.1 Observable evidence

From `$Bitmap` the examiner observes the allocation state of every cluster. From `$Boot` the examiner observes the BPB fields and boot code. Comparing sector 0 with `$Boot` reveals differences. Comparing bitmap state with MFT run lists reveals consistency or inconsistency. Bitmap slack, the unused bits in the last byte, can reveal data written before a volume was resized.

### 3.2 Artifact creation and storage

The bitmap is updated whenever clusters are allocated or freed. The boot sector is written at format time and may be updated by bootloader installation. `$Boot` as a file is updated when the boot sector changes. Both are recorded in `$LogFile` transactions. Deleting a file clears bits but does not erase cluster content.

### 3.3 Recovery methods

Recovery begins by extracting `$Bitmap` with `icat` and decoding bits in Python. The examiner then maps a candidate cluster to a byte and bit position. Recovery from `$Boot` begins by extracting record 7 and comparing it with sector 0. The BPB is decoded with a script or with `fsstat`.

When a file record is damaged, the bitmap can still show which clusters were in use at acquisition. That narrows the search for file content. When a deleted file's run list survives, the bitmap tells whether those clusters were reused. If they are still free, recovery is more likely to succeed.

### 3.4 Supported conclusions

A clear bit supports the conclusion that NTFS treated the cluster as free at the time of acquisition. A set bit supports the conclusion that NTFS treated it as allocated. A valid BPB supports the conclusion that the recorded geometry and pointers are internally consistent. A difference between sector 0 and `$Boot` supports the conclusion that the two copies are not identical.

### 3.5 Unsupported conclusions

A clear bit does not prove that the cluster contains no old data. A set bit does not prove which file owns the cluster. A BPB does not prove the volume was never moved or resized. A boot code difference does not prove malicious modification. A bitmap mismatch does not prove tampering.

### 3.6 Alternative explanations

A clear bit with old content can result from normal deletion. A set bit with no known file can result from metadata, a deleted file whose record is gone, or a cluster reserved by the file system. A boot sector difference can result from a legitimate bootloader update, a repair, or malware. A bitmap inconsistency can result from a crash or from an incorrect parser.

### 3.7 Reliability and limitations

The bitmap is reliable as a record of allocation state at acquisition. It is not a record of content. The boot sector is reliable for geometry when it passes basic checks, such as a valid signature and plausible cluster size. On solid-state drives, the bitmap may say free while the controller has already erased the physical page. On encrypted volumes, neither file can be read until unlocked.

### 3.8 Correlation

Correlate bitmap bits with MFT run lists, `$Bitmap` changes with `$LogFile`, and boot fields with `$Boot` and with a backup boot sector. Correlate the volume serial number with registry and event log references. A consistent picture across these sources supports a finding about volume structure. A mismatch should be reported with alternatives.

---

## 4. Practical Implementation

### 4.1 Environment

Use a Linux laboratory system with The Sleuth Kit and Python. Work on a verified working copy. Validation status for all code is `NOT_TESTED`. Output shown is illustrative.

### 4.2 Extracting the bitmap

```bash
# Purpose: extract the volume bitmap from MFT record 6
icat /cases/CASE-0001/working/ntfs.img 6 > /cases/CASE-0001/output/bitmap.bin

# Purpose: print volume geometry from the working copy
fsstat /cases/CASE-0001/working/ntfs.img > /cases/CASE-0001/output/fsstat.txt
```

`icat` extracts the raw `$Bitmap` data. `fsstat` prints geometry including cluster size and cluster count. Interpretation: the size of `bitmap.bin` should be at least the cluster count divided by eight. A smaller file indicates a short read or a sparse bitmap.

Errors include an incorrect record number and a wrong image path. Limitation: the bitmap does not identify files.

### 4.3 Checking a cluster's allocation state

```python
# Objective: report whether a chosen cluster is allocated
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
from pathlib import Path

BITMAP = Path("/cases/CASE-0001/output/bitmap.bin")
data = BITMAP.read_bytes()
cluster = 9000

byte_index = cluster // 8
bit_index = cluster % 8
if byte_index >= len(data):
    print("cluster_out_of_range")
else:
    byte = data[byte_index]
    allocated = bool(byte & (1 << bit_index))
    print("cluster", cluster, "byte", byte_index, "bit", bit_index,
          "allocated", allocated)
```

The script converts a cluster number to a byte index and a bit index. It tests the bit with a left shift. Interpretation: `allocated` true means NTFS marked the cluster in use. A false value means the cluster was free at acquisition. Error handling checks the range. Evidence integrity: the script reads a derived file. Limitation: cluster numbering starts at zero in the bitmap.

### 4.4 Comparing sector 0 with $Boot

```bash
# Purpose: extract MFT record 7 which contains $Boot
icat /cases/CASE-0001/working/ntfs.img 7 > /cases/CASE-0001/output/boot_record_7.bin

# Purpose: read the first 512 bytes of the working copy
dd if=/cases/CASE-0001/working/ntfs.img of=/cases/CASE-0001/output/boot_sector0.bin bs=512 count=1 status=none

# Purpose: compare the two copies
cmp -l /cases/CASE-0001/output/boot_sector0.bin /cases/CASE-0001/output/boot_record_7.bin
```

`dd` reads sector 0. `cmp -l` lists byte positions that differ. Expected output is empty if the copies match. Interpretation: differences in the BPB fields or boot code should be investigated. Differences in the update sequence area may be normal if the file copy includes fixups.

Errors include comparing files of different length. Limitation: record 7 may be stored with the MFT fixup applied, so a byte-for-byte comparison can show expected differences.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline should decode the whole bitmap into a table of cluster state and join it with run lists from every MFT record. Clusters marked allocated but not referenced by any record are candidates for metadata, lost files, or inconsistency. Clusters marked free but holding file signatures are candidates for deleted content. This approach scales to large images when the bitmap and records are stored in a database.

Automation should record the acquisition state. A bitmap decoded from a working copy reflects that copy, not necessarily the original media at an earlier time.

### 5.2 Timeline construction

The bitmap has no timestamp of its own. Its value comes from correlation. A cluster freed at some point can be tied to a USN record that describes a delete. A cluster reused can be tied to a USN record for a new file. This gives an approximate timeline of allocation changes. The examiner should label these as inferred events, not direct observations.

### 5.3 Cross-source correlation

Correlate bitmap state with MFT runs, `$LogFile` bitmap transactions, `$UsnJrnl` delete records, and file content signatures. A deleted file whose clusters remain free and whose content signature is present supports a recovery conclusion. A cluster marked allocated with no record may be part of the MFT area, which the BPB can confirm.

### 5.4 Encrypted and damaged volumes

BitLocker prevents reading both files until the volume is unlocked. On a damaged volume, a backup boot sector may be available near the end of the media. A damaged bitmap can be reconstructed from MFT run lists, but the result is derived evidence and must be labelled as such. Repair should happen only on a working copy.

### 5.5 Anti-forensic indicators

An attacker may clear the bitmap, modify boot code, or point the BPB to a false MFT location. Indicators include a bitmap that is mostly clear on a heavily used volume, a BPB whose MFT cluster points into free space, boot code that differs from a trusted baseline, and sector 0 that differs from `$Boot` in suspicious ways. These indicators need a baseline and careful alternative explanations.

### 5.6 Research and emerging work

Research examines bitmap consistency after crashes, boot code comparison across Windows versions, and recovery of cluster state from log transactions. Newer Windows releases change boot code, so baselines need version-specific samples. Deterministic comparison is preferred. Heuristic scoring can help triage but should not be reported as proof.

---

### Worked Example: Testing Allocation Consistency

This example is a teaching scenario. The examiner extracts `$Bitmap` and decodes bit 9000. The bit is clear, so cluster 9000 is marked free. The examiner then reads MFT record 60. Its non-resident `$DATA` attribute has a run list that begins at physical cluster 9000 and continues for 12 clusters. This is an inconsistency. A record claims data in clusters that the bitmap says are free.

The examiner lists possible explanations. First, the file may have been deleted. Deletion clears the record's in-use flag and frees clusters. But record 60 shows in use, so this is unlikely. Second, the image may be inconsistent because of a crash between metadata writes. Third, a tool may have misread the bitmap because of a wrong cluster size. Fourth, the run list may be from an extension record that belongs to another file. Fifth, a repair utility may have changed the bitmap without updating all records.

The examiner tests the simplest explanation first. The boot sector says 4096 bytes per cluster. The bitmap size is 128 kilobytes, which describes 1,048,576 clusters. Cluster 9000 is in range. The examiner re-reads byte 1125 of the bitmap, because 9000 divided by 8 is 1125 with remainder 0. Bit 0 of that byte is clear. The calculation is correct.

The examiner then checks the record's in-use flag again with a second tool. Both tools report in use. The examiner checks `$UsnJrnl` for records with file reference 60. A recent `DATA_EXTEND` record supports the run list. The examiner checks `$LogFile` for bitmap transactions. A transaction shows that the bitmap bytes for clusters 9000 to 9011 were changed from set to clear. This supports the conclusion that the bitmap was modified after the file data was written.

The report states the observations in order. It does not claim tampering. It lists a crash, a repair, and a failed write as alternatives. It states that the file content may still be present because clearing a bit does not erase data. This example shows how a simple bit test becomes a structured finding when it is checked against records, journals, and logs.

### Bitmap Slack and Volume Resize

The last byte of a bitmap may contain unused bits. On a correctly formatted volume those bits are set to one so that no cluster is accidentally treated as free. An examiner who sees clear bits in the tail should check whether the volume was resized or whether the bitmap was truncated. A copy taken during a resize may show a bitmap that is shorter than the cluster count in the boot sector.

After a volume grows, NTFS extends the bitmap. Old trailing bytes become active cluster bits. An examiner comparing two images of the same volume may see the bitmap grow while the cluster count in the boot sector grows too. This is normal. A mismatch between cluster count and bitmap length in a single image suggests damage or an incomplete acquisition.

### Why a Set Bit Is Not Ownership

The bitmap records state, not ownership. A set bit means some object claims the cluster. It does not say which object. To assign ownership, the examiner must find a run list that references the cluster. Metadata files own clusters too. The MFT area, the mirror, the log, and directory indexes all occupy allocated clusters. A set bit with no user file run list is common and does not imply a hidden file. The examiner should locate the metadata areas with the boot sector before treating unattributed clusters as suspicious.

### Field Reference and Interpretation Limits

The table below summarizes the values used in bitmap and boot analysis. Each value is an observation from the working copy.

| Value | Source | Use | Limit |
|---|---|---|---|
| Bytes per sector | BPB | Sector to byte conversion | May be emulated on large-sector drives |
| Sectors per cluster | BPB | Cluster to byte conversion | Wrong value breaks all offsets |
| Total sectors | BPB | Checks image size | Truncated images disagree |
| MFT cluster | BPB | Locates record 0 | First cluster only |
| MFTMirr cluster | BPB | Locates the mirror | Four records only |
| Clusters per record | BPB | Determines record size | Signed value encodes a power of two |
| Volume serial | BPB | Links volume to configuration | Changes on reformat |
| Boot signature | Sector 0 | Detects damage | Present on modified sectors too |
| Cluster bit state | `$Bitmap` | Allocation state at acquisition | Says nothing about content |
| Index bitmap bits | `$BITMAP` attribute | Active index blocks | Different from volume bitmap |

An examiner should not write a finding from a single field. A boot sector value is useful when it agrees with `$Boot`, with a backup copy, and with observed record boundaries. A cluster bit is useful when it agrees with a run list or with a journal entry. Agreement across sources is the basis for confidence.

### Worked Example: Locating a Metadata Area

The examiner reads a boot sector with 512 bytes per sector and 8 sectors per cluster. The MFT cluster is 2048. The mirror cluster is 16. The examiner calculates the MFT byte offset as 2048 times 8 times 512, which is 8,388,608. The mirror byte offset is 16 times 8 times 512, which is 65,536.

The examiner checks bit 2048 in the bitmap. It is set. This supports the conclusion that the MFT cluster is allocated. The examiner checks bit 16. It is set. This supports the conclusion that the mirror cluster is allocated. These are consistency checks. They do not prove that the records at those offsets are valid. The examiner still reads the `FILE` signature and fixups.

The examiner then checks clusters 9000 to 9015. All bits are clear. A deleted file's run list points to those clusters. The examiner concludes that the clusters were free at acquisition. The old content may still be present. The examiner reads the bytes into the output directory and hashes them. The hash is labelled as derived evidence.

### Boot Code Comparison

The boot sector contains executable code. On a Windows volume, the code loads the operating system bootloader. Legitimate updates change this code. Malware can also change it. A comparison with a trusted baseline from the same Windows version can reveal a difference. A difference is an observation. It is not proof of malware.

The examiner should hash sector 0 and the copy inside `$Boot`. If they differ, list the differing byte ranges. Differences in BPB fields may reflect an update to the MFT location. Differences in boot code need a baseline. Differences in the final signature may reflect damage.

### Why Allocation State Is Not Deletion Time

A clear bit means NTFS considered the cluster free at acquisition. It does not say when that happened. The delete may have occurred seconds or months earlier. A journal record may give a change time, but the bitmap has no timestamp of its own. The examiner should not report a clear bit as a deletion time.

A set bit also has limits. It says that some object claims the cluster. The object may be a metadata file, a deleted file whose record was reused, or a current user file. Ownership requires a run list. The examiner should find a run list before naming an owner.

### Common Errors

The first error is adding a partition offset to a cluster number without applying sector and cluster conversion. The second error is reading the bitmap as most-significant-bit first. NTFS uses least-significant-bit first within each byte. The third error is assuming every group of clear bits is a deleted file. Free space includes never-used areas of the volume.

The fourth error is writing derived output into the evidence directory. A carved file written into the original directory changes the evidence. The fifth error is running a repair utility on original media. Repair changes metadata and destroys the state under examination. Both errors should be avoided by working on a verified copy.

## References

- [NTFS Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview) — Microsoft Learn. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [libfsntf](https://github.com/libyal/libfsntf) — Joachim Metz. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
