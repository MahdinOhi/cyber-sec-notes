---
title: Deleted Data Recovery
aliases:
  - Deleted File Recovery
  - Data Recovery Forensics
tags:
  - digital-forensics
  - disk-forensics
  - recovery
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Images and Recovery
difficulty: intermediate
---

# Deleted Data Recovery

> [!info]+ Key idea
>
> Deleted data recovery restores content that the file system no longer tracks. It works when old bytes remain in storage, and it fails when those bytes were overwritten, trimmed, or made invisible by the device. Recovery is never guaranteed.

Deleted data recovery is one of the most requested forensic tasks. A user deletes a file, and an examiner tries to bring it back. The result depends on what happened after deletion. On a magnetic disk, the old bytes often remain until the space is reused. On a solid state drive, TRIM and garbage collection may erase them quickly. The medium and the passage of time decide the outcome.

This note explains how deletion works, what remains, and how recovery is attempted. It gives special attention to why recovery is not always possible. The forensic sections cover supported conclusions and alternatives. The practical section shows safe carving on prepared images. The advanced section covers SSD behaviour, fragmentation, and overwriting limits.

## 1. Fundamentals: What Deletion Does

### 1.1 Deletion as a logical act

In most file systems, deleting a file does not erase its content. The file system marks the file's name or record as no longer in use and marks its blocks as free. The bytes stay where they were. The operating system may reuse those blocks later when it needs space. Until then, the content can be read from the raw blocks.

This distinction is essential. Deletion changes metadata. It does not, by itself, change the data bytes. A recovery tool reads the raw blocks and reconstructs the file. The tool succeeds only if the bytes are still there.

### 1.2 What remains after deletion

After deletion, several things may remain. The directory entry may still be present with a deletion mark. The file's metadata record may still list its size and block locations. The data blocks may still hold the original bytes. Parts of the file may be in slack space. A journal may record the deletion event. Each remnant is a potential source of evidence.

```mermaid
flowchart TD
  A["File before deletion"] --> B["Directory entry marked deleted"]
  A --> C["Metadata record marked free"]
  A --> D["Data blocks unchanged"]
  A --> E["Journal entry recorded"]
  D --> F["Recovery by reading raw blocks"]
  B --> G["Name and size recovery"]
  E --> H["Timing correlation"]
```

The diagram shows several paths from a deleted file to recovery. The data path supports content recovery. The metadata path supports name and size recovery. The journal path supports timing. A successful case often combines all three.

### 1.3 Why recovery is not always possible

Recovery fails when the old bytes are gone or unreachable. There are several causes. The operating system may have reused the free blocks for new data. A cleanup tool may have overwritten free space with zeros. On an SSD, TRIM may have told the controller to discard the blocks, and garbage collection may have erased them. Wear leveling may have moved data so that old pages are no longer mapped. A file may have been fragmented, with some blocks overwritten and others intact.

These causes are properties of the system and the time since deletion. They are not failures of the examiner. A report should never promise recovery before checking. The examiner images the device promptly and examines what remains. See [[SSD-TRIM]], [[Garbage-Collection]], and [[Wear-Leveling]].

> [!note]+ Observation and interpretation
>
> Finding intact bytes in free space supports the statement that a copy existed there. It does not prove who deleted the file or when. Those claims need metadata, logs, or other sources.

### 1.4 A short history of deleted data recovery

Early personal computers stored files in simple structures where deletion changed a few bytes. Recovery tools could often restore a file completely. As file systems grew more complex, recovery became less certain. Journaling, logging, and caching added more places where remnants could appear. Solid state storage changed the picture again by erasing data in the background.

The history explains why recovery advice changes over time. A method that worked on a magnetic disk from decades ago may fail on a modern SSD. An examiner should rely on current device behaviour, not on habits formed on older hardware. See [[Storage-Device-Fundamentals]].

### 1.5 Types of deletion

Not all deletion is the same. A normal delete removes a name and frees blocks. A secure delete overwrites the content. A format operation rebuilds file system structures and may leave old data in place. A move operation changes a name without removing content. A file replacement writes a new version into some of the same blocks. Each operation leaves a different pattern. The examiner describes the observed pattern before naming a cause.

### 1.6 Why free space is not empty

A file system marks blocks free when it no longer needs them. Marking is a bookkeeping act. The bytes remain until something writes over them. Free space may therefore contain old documents, old versions of current files, fragments, and entire file systems from earlier partitions. An examiner scans free space because it is a record of past content. The amount of surviving data depends on how heavily the disk was used after deletion.

## 2. Technical Internals: Recovery Mechanisms

### 2.1 File system metadata recovery

Some file systems keep a record that lists a file's name, size, timestamps, and block locations. When a file is deleted, the record may be marked free but not zeroed. A tool can read such records and reconstruct the file's name and layout. The success of this method depends on whether the record was overwritten. File system details are in `05-File-System-Analysis/`.

### 2.2 Raw block recovery

When metadata is gone, an examiner can still read the data blocks. If the file was stored contiguously, the blocks may form a readable file. If it was fragmented, the blocks may be scattered and mixed with other data. The examiner looks for file signatures at block boundaries and follows the structure of the file type. This process is called carving. See [[File-Carving]].

### 2.3 Slack space and partial remnants

A file's last block may not be full. The unused part is slack space. If a previous, larger file occupied that block, its old bytes may remain in the slack. Recovery from slack space produces fragments, not complete files. An examiner may find a header or a text fragment there. The finding supports the statement that a fragment existed. See [[Slack-Space]].

### 2.4 Journal and log remnants

Journaling file systems record changes before applying them. A journal may contain a deleted file's metadata or data blocks. An examiner can parse the journal for remnants. This is a separate source from the file system's main structures. It may preserve entries that the main structure no longer holds. See `05-File-System-Analysis/` for journal analysis.

### 2.5 The role of unallocated space

Unallocated space is storage that the file system marks as free. It is the main place where deleted data remains. An examiner scans unallocated space for signatures and known content. The space may also hold old copies of files that were replaced. Finding a document there supports the statement that a copy existed in the logical view. See [[Unallocated-Space]].

### 2.6 Overwriting and its effects

When new data is written into a freed block, the old bytes are replaced. Partial overwriting may leave a file header intact but corrupt its body. Full overwriting removes the content. Secure erase tools deliberately overwrite free space. On a magnetic disk, a single overwrite makes ordinary recovery impossible. On an SSD, secure erase may also clear spare areas through the controller. The examiner treats overwritten data as unrecoverable by normal means.

### 2.7 File signatures and structure validation

Carving tools look for signatures, which are byte patterns at the start of a file type. A JPEG begins with a recognisable pattern. A portable document format file begins with a different pattern. A signature alone is not proof of a valid file. The examiner validates by checking internal structure and trying to open the file in a safe viewer. A false positive occurs when random bytes happen to match a signature. Validation removes most false positives.

### 2.8 Header only and footer only recovery

Some file types place key information at the start or end. If the header survives but the body is overwritten, the tool may produce a file that opens but has no content. If a footer survives, the tool may infer the file length. The examiner records which parts were found. A partial recovery is labelled as partial. A claim about the full content of the original file is not supported.

### 2.9 Recovery from mobile and removable media

Memory cards and USB drives use flash and present logical blocks through a controller. Deleted files may be recoverable if TRIM is not active. The examiner images the card through a write blocker and carves the image. The same principles apply. The card's small size often means rapid reuse of free space, which reduces the recovery window.

## 3. Forensic Analysis: Evidence and Interpretation

### 3.1 What a recovery produces

A recovery may produce a complete file, a partial file, a fragment, or a metadata record. Each product has a different evidential value. A complete file with a matching hash to a known original is strong evidence of content. A fragment supports a statement about part of that content. A metadata record supports a statement about a name or size. The examiner labels each product.

### 3.2 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Recovered document content matches a known file | A copy with that content existed | Who created or deleted it |
| Deleted directory entry with a name | The name existed in that directory | When a person deleted it |
| Fragment in slack space | Part of an older file remained | The whole file was once there |
| File blocks partly overwritten | The file is incomplete | A person deliberately destroyed it |

The table shows the repeated pattern. Content and structure are strong. Identity and intent are weak without more evidence.

### 3.3 Alternative explanations

A recovered file may be an old version rather than the final version. A fragment in slack may come from a different file with similar content. A deleted entry may result from a move operation rather than a deliberate deletion. A gap in free space may result from normal reuse. The examiner lists these alternatives before interpreting.

### 3.4 Timestamps and time claims

A deleted file's timestamps record file system events under a system clock. They do not identify a person. They can be changed. Timezone handling and clock drift affect their meaning. A report should state the timezone assumption and avoid claiming that a timestamp proves when a person acted. See `05-File-System-Analysis/` for timestamp semantics.

### 3.5 Correlation with other sources

Recovery evidence is stronger when it agrees with logs, memory artifacts, and backups. A recovered file whose content matches an email attachment found elsewhere gains context. A deletion time that matches a log event raises confidence. Disagreement signals clock drift or a different source. Cross-source correlation is covered in later modules.

### 3.6 Recovered metadata versus recovered content

A recovered name and a recovered body are different evidence products. A directory entry may survive even when the data blocks are overwritten. The reverse also happens. A report should state which was recovered. A statement that a file named report.txt was deleted requires a name source. A statement that a document with certain text existed requires content. Mixing the two produces a claim that neither source supports alone.

### 3.7 Duplicate and stale copies

File systems and applications create copies. A recovered document may be an autosave, a temporary file, or an older version. The examiner compares hashes and content with current files. A duplicate does not prove a separate act of creation. The report describes the recovered item as a copy found in free space and leaves authorship to other evidence.

### 3.8 The meaning of a recovery failure

A failed recovery is not proof that a file never existed. It shows that no recoverable remnant was found in the examined image. The file may have been overwritten, trimmed, or stored in an area not captured. The examiner states the negative result carefully. "No recoverable copy was found in the examined image" is accurate. "The file never existed" is not.

## 4. Practical Implementation: Safe Carving

### 4.1 Lab only rule

All commands below assume a prepared image or a synthetic test image. Never run recovery tools against evidence. Write all recovered output to a separate working directory. Do not mount the image read-write.

> [!warning]+ Safety boundary
>
> Recovery tools write extracted files. If the output directory is the evidence location, data can be destroyed. Check output paths carefully.

### 4.2 Checking available tools

The Sleuth Kit provides read-only analysis tools for many file systems. The `fls` command lists directory entries including deleted ones.

```bash
# Purpose: list allocated and deleted entries from a prepared image.
# Install: The Sleuth Kit provides fls.
# Syntax: fls -r -d <image>
fls -r -d evidence.raw
```

Expected output lists file entries with deletion markers. Interpretation distinguishes allocated from deleted entries. A common error is running the tool on the original image rather than a working copy. The limitation is that support varies by file system. See `05-File-System-Analysis/`.

### 4.3 Carving with PhotoRec

PhotoRec searches for file signatures in raw data. It is designed for recovery and works on a copy of the image.

```bash
# Purpose: carve files from a prepared image into a working directory.
# Install: testdisk package provides photorec.
# Syntax: photorec /log /d <output_dir> /cmd <image> [options]
photorec /d /cases/work/carved evidence.raw
```

Expected output is a set of recovered files with generated names. Interpretation requires validating each file. A common error is carving into the source directory. The limitation is that carved files often lack original names and metadata. Validation status: NOT_TESTED.

### 4.4 A Python header scanner

This example searches a prepared image for a known file signature. It is read-only.

```python
# Objective: find byte offsets of a known signature in a prepared image.
# Dependencies: Python 3 standard library only.
from pathlib import Path

def find_signature(path: str, signature: bytes, chunk: int = 1048576) -> list:
    """Return byte offsets where a signature begins."""
    found = []
    base = 0
    overlap = b""
    with Path(path).open("rb") as handle:
        while True:
            data = overlap + handle.read(chunk)
            if not data:
                break
            start = 0
            while True:
                pos = data.find(signature, start)
                if pos == -1:
                    break
                found.append(base + pos)
                start = pos + 1
            base += len(data) - len(overlap)
            overlap = data[-(len(signature) - 1):]
    return found

print(find_signature("evidence.raw", b"\xff\xd8\xff")[:10])
```

The signature shown is a JPEG start pattern. The offsets are illustrative and must be validated by examining the surrounding bytes. Error handling should catch `FileNotFoundError`. The image is opened read only. Validation status: NOT_TESTED.

### 4.5 Windows recovery tools

On a lab Windows system, forensic suites provide carving and deleted entry recovery. The examiner records the tool and version. PowerShell can hash recovered files.

```powershell
# Purpose: hash recovered files in a working directory.
Get-ChildItem .\carved -File |
  ForEach-Object { Get-FileHash -Algorithm SHA256 $_.FullName }
```

Expected output is a list of hashes. Interpretation compares them with known files. The limitation is that a hash of a carved file is meaningful only if the file is complete.

### 4.6 Validating a recovered file

After carving, the examiner checks the file's structure. A valid file opens in a viewer or parses with a library. A file that fails validation is labelled as a fragment. The examiner records the validation method. A hash of an invalid fragment is still useful for tracking the bytes, but it does not prove that the file was complete.

### 4.7 Recording offsets

A recovered file should be tied to a byte offset or block range in the image. The offset lets another examiner find the same bytes. It also shows whether the file came from unallocated space, slack space, or a journal. The report states the coordinate system, such as byte offset from the start of a raw image. A container format may require decoding first.

### 4.8 A note on tool output

Recovery tools often report many files, including system files and false positives. The examiner does not treat the tool's output as a finding. Each candidate is validated and classified. The tool's name and version are recorded because behaviour changes between versions. A list of recovered file names is a starting point for analysis, not a conclusion.

## 5. Advanced: SSDs, Fragmentation, and Limits

### 5.1 SSD deletion behaviour

On an SSD, deletion may be followed by a TRIM command. The controller marks the corresponding pages invalid. Garbage collection later erases the blocks. The old bytes may be gone within minutes. An examiner cannot assume that a deleted file survives on an SSD. The correct response is to image quickly and check what remains. See [[SSD-Architecture]] and [[SSD-TRIM]].

### 5.2 Fragmentation

A fragmented file is stored in many blocks. After deletion, some blocks may be reused while others remain. Recovery may produce only part of the file. The examiner records which portions were recovered. A statement about the whole file requires evidence that all parts were present. Fragmentation is a common reason that recovery is partial.

### 5.3 Encryption and recovery

If the file system or device is encrypted, raw blocks contain ciphertext. Carving for signatures will fail because the file structure is hidden. Recovery requires the key and a decrypted working copy. The examiner documents the presence of encryption and the limits it creates. See [[Encrypted-Volumes]].

### 5.4 The limit of magnetic recovery

Even on a magnetic disk, recovery has limits. Overwritten data cannot be recovered with ordinary tools. Specialist laboratory techniques have been explored in research, but they are not routine casework. An examiner should not claim that overwritten content can be restored with standard software. See [[Disk-Forensic-Limitations]].

### 5.5 Large scale recovery

A large case may require scanning many images for deleted content. Automation records tool versions, signatures used, and output locations. Each recovered file is hashed. Work queues track progress. Results are stored separately from images. False positives are expected and must be reviewed.

### 5.6 Research and standards

Recovery methods depend on file system and device behaviour. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Trusted test images from NIST CFReDS and Digital Corpora support practice. Verify licensing before use.

### 5.7 Preserving the recovery result

Each recovered file is exported to a working directory with a unique name. Its hash is recorded. The report states the byte offset or source block range, the tool, and the validation method. The original image is not changed. If a recovered file is later shown to be a false positive, the record still shows how it was found. Transparency makes the work reviewable.

### 5.8 Time sensitivity in practice

The chance of recovery falls with use. An examiner should image a device as early as possible. On a running system, every minute of activity may overwrite free space. On an SSD, background maintenance may erase stale pages. A decision to shut down or image live must be made with the case goals in mind and documented. The general volatility guidance is in `03-Evidence-Collection/`.

### 5.9 Reporting negative results

A report that finds no deleted data should say so plainly. It should state the methods used and the limits. A negative result can be useful. It may show that free space was clean, which is consistent with wiping or trimming. It may also reflect a short recovery window. The examiner lists alternatives and avoids a claim of certainty.

### 5.10 Recovery and anti-forensic indicators

Uniform free space, missing metadata, and inconsistent journals may suggest anti-forensic activity. They may also result from normal cleanup or a fresh installation. The examiner records the patterns and lists alternatives. A claim of deliberate concealment needs more than an absence of data. See [[Anti-Forensic-Concepts]].

### 5.11 Recovery in encrypted volumes

Encrypted volumes hide file structure. Deleted data recovery through signature scanning usually fails because bytes are ciphertext. With the key, the examiner decrypts a working copy and then applies normal recovery. The decrypted copy is a derived product with its own hash. The report states that recovery was performed on decrypted data, not on raw encrypted blocks.

## 6. Common Mistakes and Misconceptions

- Assuming deleted data always remains on the disk.
- Promising recovery before examining the image.
- Treating a carved file as complete without validation.
- Claiming that a timestamp proves when a person deleted a file.
- Ignoring TRIM on solid state drives.
- Writing recovered files into the evidence location.
- Claiming that overwritten data can be restored with standard tools.

## 7. How This Note Fits the Module

This note explains recovery. [[Unallocated-Space]], [[Slack-Space]], and [[File-Carving]] cover the places and methods. [[SSD-TRIM]] and [[Garbage-Collection]] explain why recovery fails on flash. [[Encrypted-Volumes]] covers encrypted evidence. File system structures are in `05-File-System-Analysis/`.

## 8. Summary

Deleted data recovery restores content that the file system no longer tracks. It works when old bytes remain in free space, slack space, metadata records, or journals. It fails when bytes are overwritten, trimmed, erased, or unmapped. The examiner images quickly, works on copies, validates recovered files, and states limits. A recovered file supports a statement about content, not about who deleted it or why. Uncertainty and alternatives belong in the report.

The most important habit is to treat recovery as a question, not a promise. The examiner asks what remnants survived and what they show. The answer may be a complete file, a fragment, or nothing at all. Each answer is useful when reported accurately. An overstated recovery claim can mislead a case, while a careful negative result can still narrow the questions.

## Practical Reflections on Deleted Data

Recovery work is shaped by time. The moment a device is collected starts a clock. Every use of a running system may overwrite freed blocks. Every idle period on an SSD may let maintenance erase stale pages. An examiner cannot stop these processes, but can record when they might have acted. A prompt image and an honest statement of timing are the best available responses.

The second habit is to grade results. A complete file with a valid structure is different from a header fragment. A fragment is different from a keyword hit. A report that treats all three as equal overstates the weaker ones. Grading lets a reader see which findings can carry weight. It also protects the examiner from being asked to defend a claim that the data never supported.

A third habit is to separate content from attribution. A recovered document shows that certain bytes existed. It does not show who wrote them, when they were deleted, or why. The examiner leaves those questions to other evidence. A report that adds an unsupported author or motive turns a useful recovery into a weak conclusion. The discipline of stopping at the evidence is not a limitation of the work. It is what makes the finding usable when it is combined with the rest of the case.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [PhotoRec Documentation](https://www.cgsecurity.org/wiki/PhotoRec) - Christophe Grenier. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) - Digital Corpora Project. Accessed 2026-11-27.
