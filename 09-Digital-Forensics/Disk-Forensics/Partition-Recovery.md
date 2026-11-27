---
title: Partition Recovery
aliases:
  - Recovering Deleted Partitions
  - Disk Partition Forensics
tags:
  - digital-forensics
  - disk-forensics
  - recovery
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Images and Recovery
difficulty: advanced
---

# Partition Recovery

> [!info]+ Key idea
>
> Partition recovery finds and reconstructs partition layouts that are damaged or no longer listed. It uses table remnants, file system signatures, and boot structures, and any reconstructed layout is derived evidence rather than original data.

A partition table is the map of a disk. When an entry is deleted or the table is damaged, the data may still be present. An examiner can find partitions by looking for file system signatures at plausible offsets. The recovered layout must be labelled as derived evidence because it was inferred, not read from an intact table.

This note explains why partition layouts disappear, how examiners locate partitions, and how to interpret the result. It covers MBR and GPT cases, extended chains, and validation. The practical section gives read-only commands. The advanced section covers reconstruction, dynamic disks, and reporting.

## 1. Fundamentals: Lost and Damaged Layouts

### 1.1 What partition recovery means

Partition recovery is the process of identifying partitions that are not correctly described by the current partition table. It may involve finding a deleted entry, following a broken extended chain, or using a backup GPT. The goal is to locate the ranges that once held file systems so they can be analysed.

The recovered layout is an interpretation. A table entry read from an intact structure is an observation. A partition inferred from a file system signature is a conclusion based on evidence. The report must distinguish them.

### 1.2 Why partitions disappear

Partitions disappear for several reasons. A user or tool may delete a partition entry. A disk may be repartitioned, overwriting the table. A sector containing the table may be damaged. A hybrid MBR may present conflicting views. A virtual disk may have been resized, moving a backup GPT. Each case leaves a different pattern.

```mermaid
flowchart TD
  A["Disk with original partition table"] --> B["Deletion or damage event"]
  B --> C["Entries missing or inconsistent"]
  C --> D["Data areas remain"]
  D --> E["Scan for file system signatures"]
  E --> F["Infer candidate partition ranges"]
  F --> G["Validate with metadata"]
```

The diagram shows the path from a lost table to a candidate layout. The scan finds signatures. Validation checks whether they belong to real file systems. The inferred layout is recorded as derived evidence.

### 1.3 Signs of a lost partition

Several signs suggest a lost partition. A file system signature appears at an offset with no matching table entry. A gap exists between partitions where a signature is found. A partition entry has a zeroed type but retains other fields. Primary and backup GPT copies disagree. An extended chain stops early. Each sign is a lead.

### 1.4 What recovery can and cannot restore

Recovery can restore a candidate layout for analysis. It can reveal file systems that were not listed. It cannot prove when a partition was deleted or who deleted it. It cannot recover data that was overwritten when a new partition was created. A new file system written into the old area may have destroyed the old content. See [[Deleted-Data-Recovery]].

> [!note]+ Observation and interpretation
>
> A file system signature at an unlisted offset is an observation. Saying that a partition was deleted is an interpretation with alternatives, such as a partition that was never registered.

### 1.5 A short history of partition recovery

Early disks had simple tables with few entries. Recovery meant searching for a boot sector at likely offsets. As extended partitions appeared, recovery had to follow chains. GPT added redundancy, which made recovery easier when one copy survived. Modern encrypted and virtual disks added new complications. The history explains why examiners use several methods rather than one.

### 1.6 Alignment as a search aid

Partition starts often follow alignment rules. Many modern disks start the first partition at LBA 2048. A search for file system signatures can focus on aligned offsets. This reduces false positives. The examiner records the alignment assumption. Older disks may start partitions at LBA 63, so a narrow search can miss them. The search should cover plausible values for the era of the disk.

### 1.7 Why data survives a deleted entry

Deleting a partition changes the table, not the data area. The file system structures inside the partition remain. A superblock or boot sector still contains valid metadata. The examiner can parse it once the start offset is found. This is why partition recovery often succeeds on magnetic disks. On an SSD, TRIM may have erased the area, making recovery unlikely.

## 2. Technical Internals: MBR and GPT Cases

### 2.1 MBR deleted entries

In an MBR table, deleting a partition often zeroes its 16 byte entry. The data area remains. An examiner looks for file system signatures at sector boundaries. A signature at LBA 2048 with no table entry suggests a deleted partition. The CHS fields may be empty while the LBA fields retain values. The examiner records the raw entry bytes.

### 2.2 Extended partition chains

An MBR extended partition contains a linked list of boot records. Each describes a logical drive and points to the next. A broken link hides later drives. Recovery involves reading the chain, identifying the break, and inferring the next offset. The inferred link is derived evidence. The examiner never writes the repaired chain into the evidence image.

### 2.3 GPT primary and backup

GPT stores two copies of the table. If the primary is damaged, the backup at the end of the disk may be intact. The examiner reads the backup header and entry array and compares them with the primary. A match supports a statement about the layout. A disagreement means one copy changed. A disk that was resized may have a backup header at an unexpected location.

### 2.4 Zeroed GPT entries

Deleting a GPT partition usually zeroes the type GUID. The unique GUID, start and end LBAs, flags, and name may remain. The examiner can read those fields even though the entry is marked unused. A file system signature at the recorded start LBA supports the inference. A claim of deliberate hiding needs more evidence. See [[GPT]].

### 2.5 File system signatures as anchors

A file system places a recognisable structure at a known offset from its partition start. Finding that structure suggests a partition start. The examiner searches at sector boundaries and at common alignment values such as LBA 2048. A candidate is validated by parsing the file system. A signature alone is not enough.

### 2.6 Validation of candidate partitions

A candidate partition is validated by checking that its file system metadata is internally consistent. A superblock or boot sector should contain plausible values for size and block count. The size should fit within the disk image. The file system should parse with a tool. A failed validation means the candidate is rejected or marked uncertain.

### 2.7 The backup GPT as evidence

The backup GPT is a second copy written by the partition tool. When the primary is damaged, the backup can restore the layout. The examiner computes checksums on both copies. A valid backup with an invalid primary suggests damage to the primary area. Two valid but different copies suggest that one was written later. The examiner records which copy was used as the basis for analysis.

### 2.8 Protective MBR as a clue

A single MBR entry of type 0xEE covering the disk indicates GPT. If the GPT header is missing, the protective entry still suggests that GPT was used. The examiner looks for the header at LBA 1 and for a backup at the end. A protective MBR without a readable GPT may mean damage or an incomplete image. See [[MBR]] and [[GPT]].

### 2.9 Extended chain offsets

An extended boot record sits at a known offset inside the extended partition. Its first entry describes a logical drive. Its second entry points to the next boot record. The offsets are relative to the extended partition start. An examiner calculates each position and reads the link. A zero link ends the chain. A link pointing outside the extended area is invalid and suggests damage.

### 2.10 Partition type hints

A partition type code or GUID hints at intended use. A recovered entry with a Windows type suggests a Windows partition. A Linux type suggests a Linux partition. The hint helps choose a parser. It does not prove the contents. The examiner validates with a file system signature. A mismatched type is a finding that may reflect reformatting.

## 3. Forensic Analysis: Confidence and Alternatives

### 3.1 Grading candidate partitions

A candidate with a table remnant, a valid file system signature, and consistent metadata is strong. A candidate with only a signature is moderate. A candidate inferred from a gap alone is weak. The examiner grades each candidate and states the basis. A report that presents all candidates as equally certain is misleading.

### 3.2 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Valid file system signature at LBA 2048 | A file system structure exists there | A partition was deliberately deleted |
| Zeroed MBR entry with retained LBA | The entry is no longer active | Who removed it |
| Backup GPT differs from primary | The copies are inconsistent | Which copy is authentic |
| Signature in gap between partitions | A structure exists in the gap | A partition was hidden |

The table shows the narrow claims that partition evidence supports.

### 3.3 Alternative explanations

A signature in a gap may come from a deleted partition or from data written there directly. A zeroed entry may reflect deletion or an unused slot. A GPT mismatch may reflect damage, an interrupted update, or an edit. A missing extended chain link may reflect damage or a partition that never existed. The examiner lists alternatives.

### 3.4 Correlation with other evidence

A candidate partition becomes stronger when other sources agree. An operating system configuration file may refer to a partition GUID. A boot loader may list a path. A backup may contain files from the partition. Agreement raises confidence. Disagreement signals change. See [[EFI-System-Partition]] and `06-Operating-System-Security/`.

### 3.5 Reporting reconstructed layouts

A report states which structures were read, which were inferred, and what evidence supported each inference. It labels the reconstructed table as derived evidence. It records the byte ranges and validation method. It states alternatives. A reader can then decide how much weight to give the layout.

### 3.6 Observation versus reconstruction in practice

A careful report might say: the MBR at LBA 0 contains four entries, of which one is unused; a file system signature was found at LBA 2048; a candidate partition was inferred from that signature. This wording separates the observed table from the inferred partition. A less careful report might say the disk had five partitions. The second statement goes beyond the evidence. The difference matters to a reviewer.

### 3.7 The role of file system metadata

File system metadata often records the total size and block count. These values help infer a partition length. A superblock may also record a volume label or identifier. The examiner uses these values as supporting evidence. A label is a clue, not proof of ownership. A volume identifier can be compared with operating system configuration data.

### 3.8 Negative results

A scan that finds no lost partitions should be reported as such. It states the offsets scanned and the signatures used. A negative result may mean that no partition was removed or that the area was overwritten. It may also mean that the signature set was too narrow. The examiner lists these limits. A negative result is not proof that no partition ever existed.

### 3.9 The difference between lost and hidden

A lost partition is one whose entry was removed or damaged. A hidden partition is one deliberately kept out of the normal view. The bytes may look similar in an image. The examiner avoids claiming hiding without evidence of intent. An aligned gap with a valid file system may be an old partition or a recovery area. Alternatives are listed. See [[Hidden-Data]].

### 3.10 Reporting confidence

A confidence statement helps a reader. Strong confidence rests on a table remnant plus a valid file system. Moderate confidence rests on a signature alone. Low confidence rests on a gap alone. The examiner states the grade and the reason. A reader can then weigh the finding against other evidence. Confidence is about support, not certainty.

## 4. Practical Implementation: Read-Only Inspection

### 4.1 Lab only rule

All commands below assume a prepared image. Do not write partition tables to evidence. Use read-only modes. Output goes to a separate working directory.

> [!warning]+ Safety boundary
>
> Partition tools can rewrite tables with a single command. Use only list modes. A reconstructed table belongs in a working copy, never on evidence.

### 4.2 Listing partitions

```bash
# Purpose: list partitions in a prepared image read-only.
# Install: util-linux provides fdisk; The Sleuth Kit provides mmls.
fdisk -l evidence.raw
mmls evidence.raw
```

Expected output shows partition slots and start sectors. Interpretation uses LBA values. A common error is entering interactive mode. The limitation is that a damaged table may be partially reported.

### 4.3 Searching for file system signatures

```bash
# Purpose: search a prepared image for a known file system signature.
# Install: grep with binary support.
grep -aob 'EFI PART' evidence.raw
```

The `-a` flag treats binary data as text. The `-o` flag prints only the match. The `-b` flag prints the byte offset. Expected output is a list of offsets. Interpretation checks whether offsets align with LBA boundaries. A common error is assuming an offset is an LBA. The limitation is that a match may be coincidental.

### 4.4 A Python signature locator

```python
# Objective: find file system signature offsets in a prepared image.
# Dependencies: Python 3 standard library only.
from pathlib import Path

def find(path: str, signature: bytes) -> list:
    """Return byte offsets of a signature."""
    data = Path(path).read_bytes()
    hits = []
    start = 0
    while True:
        pos = data.find(signature, start)
        if pos == -1:
            break
        hits.append(pos)
        start = pos + 1
    return hits

print(find("evidence.raw", b"EFI PART")[:20])
```

The function loads the whole image, so use small lab images. Error handling should catch `FileNotFoundError`. Validation status: NOT_TESTED.

### 4.5 Windows partition listing

```powershell
# Purpose: list partitions on a lab disk read-only.
Get-Partition -DiskNumber 0 |
  Select-Object PartitionNumber,Offset,Size,Type
```

Expected output includes byte offsets. Interpretation divides by sector size to get LBAs. A common error is running without elevation. The limitation is that friendly type names may not match raw codes.

### 4.6 Reading the backup GPT header

This Python example reads the backup GPT header from the last logical block of a raw image. It is read-only.

```python
# Objective: check for a backup GPT magic in the last logical block.
# Dependencies: Python 3 standard library only.
from pathlib import Path

path = Path("evidence.raw")
size = path.stat().st_size
with path.open("rb") as handle:
    handle.seek(size - 512)
    last = handle.read(512)
print("backup GPT magic:", last[:8] == b"EFI PART")
```

The function seeks to the final 512 byte block. A True result is consistent with a backup GPT header at the end. It does not prove that the backup is valid. Error handling should catch `OSError`. Validation status: NOT_TESTED.

### 4.7 Using TestDisk in a lab

TestDisk can analyse partition structures and propose a layout. It must be used on a copy.

```bash
# Purpose: analyse partitions in a prepared image with TestDisk.
# Install: testdisk package.
# Syntax: testdisk /log evidence.raw
testdisk /log evidence.raw
```

Expected output is a log with candidate partitions. Interpretation reviews each candidate. A common error is accepting a proposed table and writing it to the image. The limitation is that proposals are inferences. Validation status: NOT_TESTED.

### 4.8 Recording sector offsets and LBAs

A recovered candidate should be recorded in both byte offsets and logical block addresses. The byte offset supports direct seeking in a raw image. The LBA supports comparison with table fields. The examiner states the logical block size used for conversion. A report that gives only one coordinate makes review harder. Both values are simple to record and useful later.

## 5. Advanced: Reconstruction and Complex Layouts

### 5.1 Rebuilding an MBR entry

When an entry is missing but a file system start is known, an examiner can infer a start LBA and length. The length may come from the file system metadata. The inferred entry is written only into a working copy so that the file system can be mounted read-only. The report labels the entry as reconstructed. The original image remains unchanged.

### 5.2 Dynamic disks and RAID

Windows dynamic disks store volume layout in a database at the end of the disk. A simple partition table parser misses it. Software RAID arrays may span several disks. An examiner records disk signatures and member order. Specialist tools reconstruct the volume. The reconstruction is derived evidence. See `06-Operating-System-Security/`.

### 5.3 Resized virtual disks

A virtual disk that grew after partitioning may have a backup GPT header that is no longer in the last block. Firmware may move it on first boot. An examiner checks the header pointer and the image size. A mismatch is consistent with resizing. The inference is recorded with alternatives.

### 5.4 Encryption and hidden layouts

An encrypted volume may have no readable file system signature. Partition recovery then relies on table remnants. A hidden volume may have no entry at all. The examiner records the limits. See [[Encrypted-Volumes]] and [[Hidden-Data]].

### 5.5 Large scale partition scans

A large case may require scanning many images. Automation records candidate offsets, signatures, and validation results. Work queues track progress. A candidate that fails validation is flagged but not discarded. The raw image is preserved. Tool versions are logged.

### 5.6 Research and standards

Partition recovery depends on table and file system behaviour. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Trusted test images from NIST CFReDS and Digital Corpora support practice. Verify licensing before use.

### 5.7 Working copies for reconstruction

Reconstruction is performed on a working copy. The examiner may write an inferred entry into the copy so that a file system can be mounted read-only. The original image is never changed. The reconstructed copy receives its own identifier and hash. The report names both the original image and the reconstructed copy. This separation keeps derived evidence distinct.

### 5.8 Correlating with boot configuration

Boot configuration data may refer to partitions by GUID or path. A match with a recovered partition supports the inference. A mismatch may mean the configuration refers to a different disk or an older layout. The examiner records the exact values. Boot configuration is covered in [[EFI-System-Partition]] and `06-Operating-System-Security/`.

### 5.9 Preserving raw remnants

Before reconstructing, the examiner preserves the raw table bytes. A hex dump or extracted sector is stored as evidence. A reader can then see exactly what was present before inference. This matters because reconstruction changes bytes in the working copy. The raw remnant is the observation. The reconstructed table is the interpretation.

### 5.10 Partition recovery on SSDs

Solid state drives may have trimmed the data area after a partition was deleted. A file system signature may be absent even though a partition once existed. Table remnants may still survive in the logical view. The examiner records the device type and treats a negative signature scan as inconclusive. See [[SSD-TRIM]].

### 5.11 Multiple candidate layouts

A disk may support more than one plausible layout. An old MBR and a newer GPT may both leave traces. An examiner records each candidate and the evidence for it. A report should not silently choose one. The choice may depend on which operating system was configured to use the disk. Boot configuration and file system evidence help decide.

### 5.12 Tool disagreement

Different tools may propose different layouts. The difference usually comes from assumptions about alignment, signatures, or damaged fields. The examiner records each result and explains the basis. A tool proposal is a hypothesis. Validation with file system metadata decides which hypothesis is best supported. A tool name alone is not a justification.

## 6. Common Mistakes and Misconceptions

- Treating an inferred partition as original evidence.
- Claiming who deleted a partition from an empty entry.
- Writing a reconstructed table to evidence.
- Trusting a signature without validation.
- Ignoring the backup GPT when the primary is damaged.
- Assuming a gap always means a hidden partition.
- Forgetting that repartitioning may have destroyed old data.

## 7. How This Note Fits the Module

This note explains partition recovery. [[Partition-Tables]], [[MBR]], and [[GPT]] define the structures. [[Disk-Geometry]] explains CHS fields. [[File-Carving]] recovers content from data areas. [[Hidden-Data]] covers hidden volumes. File systems are in `05-File-System-Analysis/`.

## 8. Summary

Partition recovery locates partitions that a damaged or changed table no longer lists. It uses table remnants, file system signatures, backup GPT copies, and extended chain analysis. Every reconstructed layout is derived evidence. The examiner grades candidates by supporting evidence, validates with file system metadata, and states alternatives. Claims about who deleted a partition or when are not supported by the layout alone.

The central habit is to preserve the raw remnant before inferring anything. A table entry that reads zero is evidence. A candidate partition derived from a signature is an interpretation. Keeping them separate lets a reviewer follow the reasoning. A recovered layout is useful precisely because it is transparent about what was observed and what was inferred.

## Practical Reflections on Partition Recovery

Partition recovery is an exercise in careful inference. The table says one thing, and the data areas say another. The examiner records both before choosing an explanation. A reconstructed layout is useful precisely because it is labelled as derived. A reader can see the raw remnant and the reasoning that led from it to a candidate partition.

The method also teaches humility. A tool can propose a layout, but the proposal is a hypothesis. Validation with a file system signature and consistent metadata turns it into a finding. Even then, the finding is about current state. It does not say who removed an entry or when. Reports that stay within that boundary remain useful when other evidence is added later.

The examiner should also record the acquisition limitations. A logical image through the normal interface may miss a hidden area. A resized virtual disk may hold a backup header at an unexpected place. An encrypted volume may leave no signature at all. Each of these can make a partition appear lost when it is simply outside the examined view. Listing the limitation prevents a negative result from being read as proof that no partition existed.

A short training exercise helps here. A learner can delete a partition in a disposable virtual disk, image it, and try both table based and signature based recovery. Comparing the results shows why both methods are needed. It also shows that a reconstructed layout is a conclusion, not a discovery. Use only synthetic disks for this work.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [UEFI Specification](https://uefi.org/specifications) - Unified Extensible Firmware Interface Forum. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [TestDisk Documentation](https://www.cgsecurity.org/wiki/TestDisk) - Christophe Grenier. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
