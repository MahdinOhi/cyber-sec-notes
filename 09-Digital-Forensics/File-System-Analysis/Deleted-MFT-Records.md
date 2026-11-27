---
title: Deleted MFT Records
aliases:
  - NTFS Deleted Record Recovery
  - Deleted MFT Entry Analysis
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

# Deleted MFT Records

> [!info]+ Key idea
>
> Deleting a file in NTFS usually clears one flag in its MFT record instead of erasing the record. The name, timestamps, streams, and data runs often remain, so deleted records are among the richest recovery artifacts on a Windows volume.

> [!warning]+ Evidence integrity rule
>
> Preserve the original evidence. Analyze a verified working copy. Never run recovery tools that write to the source. Record the acquisition method because solid-state drives may discard deleted data quickly.

---

## 1. Fundamentals: What Deletion Actually Does

When a user deletes a file in NTFS, the file system does not wipe the MFT record. It changes state. The in-use bit in the record header is cleared. The file's name entry in its parent directory is marked inactive. Its data clusters are freed in `$Bitmap`. A change record is written to `$UsnJrnl`. The record bytes, including the name and timestamps, usually stay where they were.

This behaviour explains why recovery is possible. It also explains why recovery is uncertain. The record remains only until NTFS reuses the slot. On a busy system that may happen minutes later. On a quiet system the record may survive for months. The examiner works with a snapshot and must state when the image was taken.

A deleted record is not a deleted file in the everyday sense. It is a record whose metadata says it is not allocated. The content may be resident in the record or in clusters described by runs. If the clusters have been reused, the content is gone even though the record survives. If the record has been reused, the name may survive only in the unused tail.

The general topic of deleted files is covered in [[Deleted-Files]]. This note focuses on the NTFS record layer.

### 1.1 Terminology

| Term | Meaning |
|---|---|
| Not-in-use record | MFT record whose in-use flag is clear |
| Deleted entry | Directory index entry marked inactive |
| Reuse | Allocation of a freed record slot to a new object |
| Slack | Unused bytes inside a record that can hold remnants |
| Carving | Searching raw bytes for record signatures without using the file system |
| Validation | Checking signature, fixups, and attribute lengths of a carved record |
| Run list | Mapping from file clusters to volume clusters in a non-resident attribute |

### 1.2 A simple example

A user deletes a small document. NTFS clears the in-use flag in its MFT record. The record still holds the file name, eight timestamps, and a resident `$DATA` attribute with the full text. The examiner reads all records, finds the cleared flag, and recovers the text directly from the record. No data cluster was ever involved.

Now consider a large photo. Its record holds a non-resident `$DATA` attribute with a run list. The record survives, so the examiner can recover the name and times. The pixels can be recovered only if the clusters in the run list still hold the original bytes. `$Bitmap` can tell whether those clusters are still free.

---

## 2. Technical Internals: Deletion and Recovery Mechanisms

### 2.1 The deletion sequence

```mermaid
flowchart TD
  A["User deletes file"] --> B["Clear in-use flag in MFT record"]
  B --> C["Mark directory index entry inactive"]
  C --> D["Free clusters in $Bitmap"]
  D --> E["Write change record to $UsnJrnl"]
  E --> F["Write metadata transaction to $LogFile"]
  F --> G["Record bytes remain until reuse"]
  G --> H{"Record reused"}
  H -->|No| I["Recover attributes and runs"]
  H -->|Yes| J["Only remnants in slack"]
  I --> K["Validate and document"]
```

The diagram shows the deletion path. NTFS changes flags and maps, writes journal entries, and leaves the record bytes. Recovery works while the record is not reused. If reuse occurs, only remnants may remain.

### 2.2 Flags and index state

The record header flags field has two important bits. Bit 0 marks the record in use. Bit 1 marks it as a directory. Deletion clears bit 0 and leaves bit 1. A not-in-use record with the directory bit set is a deleted folder candidate.

In the parent directory, the index entry may be marked inactive by changing a flag or by adjusting the entry length. The entry bytes often remain. Carving index blocks can recover names even when the file record has been overwritten. This is one reason to examine directories that once held relevant files.

### 2.3 What survives in a record

The following data commonly survives deletion:

1. The signature `FILE` and a valid fixup array.
2. The sequence number and link count from before deletion.
3. All attributes, including `$STANDARD_INFORMATION` and `$FILE_NAME`.
4. Names in more than one namespace.
5. Eight timestamps.
6. Resident `$DATA` content for small files.
7. Non-resident run lists for large files.
8. Named alternate data streams.
9. Security identifiers and file flags.

If the record has been reused, the current attributes describe the new file. Older bytes may remain in the unused tail. Those remnants are weak evidence because they have no structure. A name in slack should be reported as a remnant, not as a recovered file.

### 2.4 Sequence numbers after deletion

NTFS increments the sequence number when a freed record is allocated again. A deleted record that has not been reused keeps its old sequence number. A reused record shows a higher number. An examiner can use this to distinguish a genuine deleted record from a stale copy. If a carved record has sequence number 3 and the live record at the same slot has sequence number 4, the carved copy is the older version.

### 2.5 Run lists and cluster state

A non-resident `$DATA` attribute keeps its run list after deletion. The run list maps logical clusters to physical clusters. Recovery software can follow it and write the bytes to a new file. Success depends on cluster reuse. `$Bitmap` shows whether the clusters are free. If they are allocated to a new file, the old content is partly or fully overwritten.

Sparse and compressed files need special handling. A sparse run marks a hole that reads as zeros. A compressed file stores data in compression units. A parser that ignores these flags will reconstruct the wrong content.

### 2.6 Journal support

`$UsnJrnl` records changes with reasons and names. A delete often produces records with indexable change and basic information change flags. `$LogFile` may hold fragments of the record before deletion. When the MFT record is damaged, these logs can supply the name or timestamps. The logs are circular, so older entries are overwritten.

### 2.7 Storage media effects

On a spinning hard disk, deleted bytes usually remain until overwritten. On a solid-state drive, the TRIM command can tell the controller that blocks are no longer needed. The controller may erase them during garbage collection. This can happen soon after deletion. The examiner should record the storage type and acquisition method. Absence of a deleted record does not prove that no file existed.

---

## 3. Forensic Analysis of Deleted Records

### 3.1 Observable evidence

The examiner observes not-in-use records with valid attributes, index entries marked inactive, free clusters with possible old content, USN records with change reasons, and log fragments with attribute bytes. Each observation has a source. The examiner records raw values before interpreting them.

### 3.2 Recovery methods

Recovery follows four paths. First, enumerate all records and filter by the in-use flag. Second, validate each candidate with signature, fixups, used size, and attribute chain. Third, extract resident content or follow run lists. Fourth, compare with journal entries and index remnants.

Carving is a separate path for records outside the live MFT area. The examiner searches for the `FILE` signature at plausible offsets and validates each hit. A hit without valid fixups is a candidate only, not a recovered record. A hit with valid fixups and a complete attribute chain is strong evidence.

### 3.3 Supported conclusions

A valid not-in-use record supports the conclusion that an object with those attributes existed and was no longer allocated at acquisition. A resident `$DATA` value supports the conclusion that the content bytes were present in the record. A run list supports the conclusion that the file once occupied those clusters. A sequence number higher than one supports the conclusion that the slot was reused at least once. A matching USN record supports the conclusion that the file system recorded a change for that file.

### 3.4 Unsupported conclusions

A deleted record does not prove who deleted the file. It does not prove when deletion occurred. It does not prove that the deletion was intentional. It does not prove that the file's content is complete. It does not prove that the file was ever in the reported path if the parent reference is broken. A name in slack does not prove a complete file existed.

### 3.5 Alternative explanations

A not-in-use record can result from deletion, a failed create, a file moved to another volume, a restore operation, or a tool that created and removed a temporary file. A free cluster with old content can result from deletion or from an unused area of a previously larger file. A missing record can result from reuse, TRIM, or an incomplete image. Each alternative should be assessed.

### 3.6 Reliability and limitations

Recovery is most reliable when the record validates and the clusters are still free. It is less reliable for carved fragments. It is limited by reuse, by storage technology, and by parser behaviour. Some tools show deleted entries only when the parent reference resolves. An examiner should use at least two tools and document disagreements.

### 3.7 Correlation

Correlate deleted records with USN change records, directory index remnants, `$Bitmap` state, and content hashes. A deleted record with a matching USN entry and free clusters gives a coherent picture. A deleted record with no journal support may still be genuine if the journal was disabled or wrapped. Report the strength of the correlation.

---

## 4. Practical Implementation

### 4.1 Environment

Use a Linux laboratory system with The Sleuth Kit and Python. Work on a verified copy of an authorized forensic image. All commands are reference syntax. Validation status for all code is `NOT_TESTED`. Output is illustrative.

### 4.2 Listing deleted entries

```bash
# Purpose: list allocated and deleted file names with record numbers
fls -r -p -d /cases/CASE-0001/working/ntfs.img > /cases/CASE-0001/output/fls_deleted.txt

# Purpose: inspect a deleted candidate record
istat /cases/CASE-0001/working/ntfs.img 55 > /cases/CASE-0001/output/istat_55.txt

# Purpose: extract the content of a deleted resident file
icat /cases/CASE-0001/working/ntfs.img 55 > /cases/CASE-0001/output/recovered_55.bin
```

`fls` with `-d` shows deleted entries. `istat` prints the record metadata. `icat` extracts content. Expected illustrative output from `fls` is a line beginning with an asterisk and a record number. Interpretation: the asterisk marks a deleted entry. The record number identifies the source. `icat` may produce a file if the data is resident or the runs are intact, or an empty file if the clusters were reused.

Errors include using the original image and writing recovered files into the evidence directory. Limitation: `fls` may not show deleted entries whose parent reference is broken.

### 4.3 Carving candidates

```bash
# Purpose: find FILE signatures as a screening step
grep -aob 'FILE' /cases/CASE-0001/working/ntfs.img > /cases/CASE-0001/output/file_offsets.txt
```

The output is a list of byte offsets. Most will be false positives. A carver must validate each candidate. Screening is useful because it is fast. It must not be reported as recovery by itself.

### 4.4 Validating carved records with Python

```python
# Objective: validate carved FILE-signature records using fixups
# Dependencies: Python 3.9 or newer, standard library only
# Validation status: NOT_TESTED
import struct
from pathlib import Path

IMAGE = Path("/cases/CASE-0001/working/ntfs.img")
RECORD_SIZE = 1024
data = IMAGE.read_bytes()

for offset in range(0, len(data) - RECORD_SIZE, 512):
    record = data[offset:offset + RECORD_SIZE]
    if record[0:4] != b"FILE":
        continue
    usa_off, usa_cnt = struct.unpack_from("<HH", record, 4)
    if not (0 < usa_off < RECORD_SIZE - 4) or usa_cnt < 2:
        continue
    fixup_value = struct.unpack_from("<H", record, usa_off)[0]
    valid = True
    for sector in range(usa_cnt - 1):
        tail = 512 * (sector + 1) - 2
        if tail + 2 > RECORD_SIZE:
            valid = False
            break
        if struct.unpack_from("<H", record, tail)[0] != fixup_value:
            valid = False
            break
    first, flags = struct.unpack_from("<HH", record, 20)
    if valid and 0 < first < RECORD_SIZE:
        print("candidate_offset", offset, "flags", hex(flags))
```

The script scans at 512-byte steps, checks the signature, reads the fixup array, and verifies each sector tail. It also checks that the first attribute offset is inside the record. Interpretation: a printed offset is a validated candidate. It still needs attribute parsing before it is called a recovered file.

Error handling skips malformed candidates. Evidence integrity: the script reads the image into memory and writes nothing. Limitation: scanning every 512 bytes can miss a record that starts at an unaligned offset. A production carver should test all offsets in a target range.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline should enumerate live records, not-in-use records, and carved candidates into separate tables. Each row should carry the source, offset or record number, validation results, raw record hash, name, sequence number, and flag. Combining the three tables with a deduplication step reduces repeated review. Identical raw hashes show duplicate copies of the same record.

Automation should preserve confidence levels. A live record has high confidence. A not-in-use record with valid fixups has high confidence for existence. A carved record with valid fixups has medium confidence because its context is unknown. A name in slack has low confidence. The report should reflect these levels.

### 5.2 Timeline construction

Deleted records contribute timestamps from before deletion. They do not carry a deletion time. USN records can add a change time and reason. An examiner can build a sequence: file created, modified, then a USN change with flags consistent with deletion. The final step is an inference, not an observation. The timeline should label it as inferred.

### 5.3 Cross-source correlation

Correlate deleted records with `$Bitmap`, `$UsnJrnl`, `$LogFile`, directory index remnants, and content hashes. A deleted record whose name appears in a carved index block is stronger than one without. A recovered file whose hash matches a known document is stronger than an unnamed remnant. Report each correlation with the sources.

### 5.4 Encrypted and damaged volumes

BitLocker blocks parsing until unlocked. A damaged image may yield records with failed fixups. The examiner should continue parsing past bad records and log errors. Repair tools must run only on a working copy. Recovered files from a repaired copy are derived evidence.

### 5.5 Anti-forensic indicators

Indicators include MFT areas with many zeroed records, deleted records with erased attribute tails, journals that are absent or cleared, sequence numbers that are uniformly high, and index entries that are consistently wiped. These can also result from security software, defragmentation, or normal churn. A baseline is needed before claiming deliberate hiding.

### 5.6 Research and emerging work

Research focuses on recovery from solid-state drives where TRIM limits survival, reconstruction of records from `$LogFile` fragments, and validation methods for carved records. Machine-learning classifiers have been proposed for detecting deliberately wiped records, but they require labelled data. Deterministic validation should remain the standard, with statistical methods used only for triage.

---

### Worked Example: Recovering a Deleted File and Testing Its Clusters

This example is illustrative and not based on captured evidence. The examiner enumerates all records on a working copy and finds record 120 with the in-use bit clear. The signature is `FILE`, the fixups validate, and the used size is 480 bytes. The attribute chain contains `$STANDARD_INFORMATION`, `$FILE_NAME`, and a non-resident `$DATA` attribute. The name is `budget.xlsx`. The run list has three extents starting at clusters 5000, 5120, and 5300 with counts 40, 60, and 20. The real size is 491,520 bytes, which matches 120 clusters of 4096 bytes.

The examiner records these as observations. The interpretation is that an object with that name and size was not allocated at acquisition. The examiner does not claim that a person deleted it.

The next step is a bitmap test. The examiner decodes the bits for clusters 5000 to 5059, 5120 to 5179, and 5300 to 5319. All are clear. This supports the conclusion that the clusters were free at acquisition. Free clusters may still hold old bytes. The examiner reads those byte ranges from the working copy into a separate output file and hashes the result.

The examiner then checks whether a USN record exists for file reference 120. One record has reason `DATA_OVERWRITE` and another has reason `CLOSE`. No record has an explicit delete flag. The examiner reports this carefully. The USN records show changes to the file. They do not prove the delete event. The in-use flag is the direct evidence of non-allocation.

The examiner checks the directory index of the parent. An inactive entry contains the name `budget.xlsx`. This is a second source for the name. The parent reference in the record resolves to that directory. The examiner can now place the file in a path. Without the index entry, the path would be uncertain.

The final report lists four sources: the MFT record, the bitmap, the USN journal, and the directory index. It gives a confidence level for each. The name has high confidence because two sources agree. The content has medium confidence because the clusters were free but no hash comparison with an original file was possible. The deletion event has medium confidence because the flag is clear but no journal entry proves the timing.

### When the Record Is Gone

A deleted file whose MFT record has been reused leaves weaker traces. The examiner may still find the name in an index block or in `$UsnJrnl`. The clusters may hold the content. To connect a name to content, the examiner needs an intermediate link. A USN record gives a file reference. If the current record at that reference has a different name, the examiner reports that the slot was reused. The old name and the old content cannot be joined without further evidence.

A carved record from unallocated space may provide the missing link. The examiner searches for `FILE` signatures and validates fixups. A carved record with sequence number 2 and a name that matches the index remnant is a candidate older version. If its run list points to the free clusters holding the content, the chain is complete. If the run list is damaged, the examiner must report uncertainty.

### Recovery Output and Evidence Integrity

Every recovered file goes into a separate output directory. The examiner records the source record number, the byte offsets read, the decoding method, and a hash of the output. Recovered files are analytical output, not original evidence. They must never be written back into the evidence directory.

A recovered file can be wrong. Run lists can be damaged. Clusters can be reused. A sparse run can be misread as data. A compressed file can be reconstructed incorrectly. The examiner should validate recovered content with a file signature check and a hash where possible. A mismatch should be reported, not hidden.

### Storage Media Considerations

On a spinning disk, deleted bytes often persist until overwritten. On a solid-state drive, TRIM can cause the controller to erase pages soon after deletion. The examiner should record the storage type and the acquisition method. If the image came from a live system, deletion and acquisition may have been separated by minutes of writes. If the image came from a powered-off drive, the controller may already have performed garbage collection. Absence of a record is not proof that a file never existed.

### Decision Table for Deleted Record Evidence

The table below helps an examiner assign a confidence level. Confidence describes the strength of the evidence, not the importance of the file.

| Evidence | Confidence | Why |
|---|---|---|
| Allocated record with valid fixups | High for current existence | Current file system state |
| Not-in-use record with valid fixups and a name | High for past existence | Structure validates |
| Not-in-use record with failed fixups | Medium | Bytes may be torn or misaligned |
| Carved record with valid fixups | Medium for past existence | Context and path may be unknown |
| Name in directory entry slack | Low to medium | No complete record needed |
| Name in journal only | Medium | Change recorded, may be old slot version |
| Name in record slack only | Low | No structure validates the bytes |

A finding should state which row supports it. A name supported by a not-in-use record and a journal entry is stronger than a name supported by slack alone.

### Worked Example: A False Positive From Carving

A carver reports a `FILE` signature at byte offset 12,288,000. The examiner checks the fixup array. The fixup offset points beyond the record. The examiner marks the candidate invalid. A second candidate at offset 16,384,000 has a valid fixup offset, but the first attribute offset is 0xFFFF. The examiner marks it invalid as well.

A third candidate validates. Its attribute chain contains `$STANDARD_INFORMATION`, `$FILE_NAME`, and `$DATA`. The name is `invoice.pdf`. The record is not in use. The examiner checks the parent reference. It resolves to a directory record that is also not in use. The directory entry with the same name is found in an index block. The examiner now has a coherent result with three supporting sources.

This example shows why a signature hit is only a candidate. Structural validation removes most false positives. Cross-source validation removes most remaining errors.

### Distinguishing Deletion From Move

A record marked not in use may come from a move to another volume. The source record is released and the target record is created. The examiner can look for a matching name and hash on another volume in the same image set. A match supports a move. A journal entry with a rename flag may also appear. Without such evidence, the examiner should say that the record is not allocated and avoid choosing between delete and move.

A move within the same volume usually renames the index entry and updates `$FILE_NAME` times. The record may remain allocated. The examiner should not label this as deletion. The eight timestamps may diverge, which is a clue to the move but not proof of it.

### Handling Recovered Content

Recovered content is analytical output. Write it to a separate directory. Name it with the case identifier, record number, and a sequence value. Record a hash. Do not write it back into the evidence directory. Do not treat it as original evidence.

A recovered file can contain fragments of another file. Slack at the end of the last cluster may hold bytes from a previous object. A parser that uses the file size field will stop at the right byte. A carver that ignores the size may include slack. The examiner should record the size used and the hash of the exact output.

### Time Statements in Recovery Reports

A deleted record's timestamps describe the object before deletion. They do not give the deletion time. A journal record may give a change time, but the exact pattern varies. An examiner should write that the record was not allocated at acquisition and that its timestamps describe the last recorded metadata state. Any statement about deletion time needs a source and an explicit uncertainty.

## References

- [File System Forensic Analysis](https://www.pearson.com/store/p/file-system-forensic-analysis/P100000104126) — Brian Carrier. Addison-Wesley. 2005. Accessed 2026-11-27.
- [NTFS Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview) — Microsoft Learn. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) — The Sleuth Kit Project. Accessed 2026-11-27.
- [USN journal overview](https://learn.microsoft.com/en-us/windows/win32/fileio/usn-journal) — Microsoft Learn. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
