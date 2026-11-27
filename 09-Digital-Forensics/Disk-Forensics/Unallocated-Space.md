---
title: Unallocated Space
aliases:
  - Free Space Forensics
  - Unallocated Disk Space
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

# Unallocated Space

> [!info]+ Key idea
>
> Unallocated space is storage that a file system currently marks as free. It often holds remnants of old files because deletion removes pointers rather than content, but on solid state drives TRIM and garbage collection may leave it clean.

Unallocated space is one of the richest sources of forensic evidence on a magnetic disk. When a file is deleted, its blocks are marked free but the bytes often remain. The space may also hold old versions of files, remnants of former partitions, and data written outside any partition. Examining it can answer questions that file analysis alone cannot.

This note explains what unallocated space is, how the file system creates it, and what an examiner can find there. It covers scanning methods, interpretation, and the limits caused by device behaviour. The practical section gives read-only commands. The advanced section covers wiping, encryption, and large scale scanning.

## 1. Fundamentals: Free but Not Empty

### 1.1 Definition

Unallocated space is a set of storage blocks that the file system does not currently assign to any file or directory. The file system's allocation records mark them as available. The operating system may use them for new data. Until that happens, the bytes from previous content remain.

The term is easy to misunderstand. Unallocated does not mean blank. It describes the file system's bookkeeping state, not the physical content. A block marked free may hold a complete old file. An examiner reads those bytes directly from an image.

### 1.2 How space becomes unallocated

Space becomes unallocated in several ways. Deleting a file frees its blocks. Moving a file may free the old blocks after the copy is complete. Truncating a file frees the blocks beyond the new length. Formatting a partition rebuilds allocation records and may mark most blocks free. Deleting a partition leaves its former area outside any partition. Each path leaves a different pattern of remnants.

```mermaid
flowchart TD
  A["Allocated file blocks"] --> B["Delete operation"]
  B --> C["Allocation record marks blocks free"]
  C --> D["Bytes remain until reused"]
  D --> E["Examiner scans raw image"]
  E --> F["Recovered remnants"]
```

The diagram shows the path from allocated data to recovered remnant. The key step is that marking free does not erase. The examiner reads the raw image and ignores the file system's claim that the space is empty.

### 1.3 What can be found there

Unallocated space may contain complete deleted files, partial files, fragments, old versions of current files, directory entries, file system metadata, and remnants of earlier partitions. It may also contain data written by malware or hidden by a user. Each class has a different evidential value. A complete file with a valid structure is stronger than a fragment.

### 1.4 Unallocated space on different media

On a magnetic disk, unallocated space often preserves old data for a long time. On an SSD, TRIM may mark the corresponding pages invalid, and garbage collection may erase them. The logical view may show clean space. The examiner cannot assume that free space holds remnants. The medium and the time since deletion decide. See [[SSD-TRIM]], [[Deleted-Data-Recovery]].

> [!note]+ Observation and interpretation
>
> Finding a document in unallocated space supports the statement that a copy existed in the logical view. It does not prove who created it or when it was removed.

### 1.5 A simple mental model

Think of a book shelf where a label marks which slots hold books. Removing a label frees the slot, but the book is still there until someone takes it. The file system's allocation records are the labels. The bytes are the books. Unallocated space is the set of slots with no label. An examiner looks at the books, not at the labels. This model explains why free space can hold so much information.

### 1.6 Unallocated versus unpartitioned space

Unallocated space is inside a partition and marked free by that partition's file system. Unpartitioned space lies outside every partition. Both can hold remnants, but they are found in different ways. A file system parser reports unallocated ranges inside a volume. A partition table shows gaps between partitions. An examiner records which kind of space produced a finding. See [[Partition-Tables]].

### 1.7 Why the distinction matters in practice

A carved file found inside a partition's free space may have been written by that file system. A carved file found outside partitions may come from a deleted partition or from deliberate placement. The two findings support different interpretations. The examiner records the exact location. A statement that a file was deleted from a volume requires evidence that it came from that volume's free space.

### 1.8 Volume shadow copies and snapshots

Some systems keep snapshots or shadow copies of volumes. These may contain earlier versions of files and file system structures. They are separate evidence products, not unallocated space. An examiner should check for them before concluding that a file is gone. Snapshot handling is vendor specific. The report names the source of each recovered file. File system snapshot topics appear in `05-File-System-Analysis/`.

## 2. Technical Internals: Scanning and Structure

### 2.1 The file system's view

A file system tracks allocated blocks in a structure such as a bitmap or allocation table. An examiner can read that structure to learn which blocks are marked free. The Sleuth Kit provides tools that report allocated and unallocated ranges. The examiner uses those ranges to focus a scan. A scan of the whole image is also possible but slower.

### 2.2 Signature scanning

A signature scan searches for byte patterns that mark the start of a file type. The examiner searches unallocated space for these patterns. A match is a candidate file. The tool follows the file's structure to find its end and extracts the bytes. This process is called carving. It is covered in detail in [[File-Carving]].

### 2.3 Headerless and fragmented data

Not every file type has a strong header. Plain text, for example, has no signature. An examiner searches for keywords or known phrases instead. Fragmented files present another problem. The blocks may not be contiguous, so a signature scan recovers only the first fragment. The examiner records partial recoveries as fragments.

### 2.4 Slack space versus unallocated space

Slack space is the unused part of an allocated block. Unallocated space is a block not assigned to any file. The two are different. Slack belongs to a current file; unallocated belongs to no current file. Both may hold remnants. An examiner reports which one produced a finding. See [[Slack-Space]].

### 2.5 Wiped free space

A disk cleanup tool may overwrite unallocated space with a pattern such as zeros. The logical view then shows uniform bytes. This makes carving impossible. Other explanations include a fresh installation, a secure erase command, or a region that never held data. The examiner lists alternatives before interpreting a clean region. See [[Anti-Forensic-Concepts]].

### 2.6 Encrypted free space

If a volume is encrypted, unallocated space contains ciphertext. Signature scanning fails because file headers are hidden. With the key, the examiner decrypts a working copy and scans that. The decrypted copy is a derived product. The report states that scanning was performed on decrypted data. See [[Encrypted-Volumes]].

### 2.7 File system allocation records

Different file systems track free space differently. Some use a bitmap where each bit represents a block. Others use a table of cluster chains. An examiner reads the appropriate structure to learn which blocks are free. The structure itself is evidence. A bitmap that marks a block free while the block holds a valid file header is a strong sign of deletion. The file system details are in `05-File-System-Analysis/`.

### 2.8 Data runs and fragment tracking

A file may be stored in several runs of blocks. When the file is deleted, the runs are freed individually. A carving tool that only reads the first run recovers a partial file. An examiner can sometimes follow the remaining runs by reading file system metadata or by matching content patterns. The recovered file is labelled partial if any run is missing.

### 2.9 Timestamps inside content

Some file formats store their own time values. A document may include a creation date in its body. A photograph may include an EXIF date. These values are part of the content, not the file system metadata. They reflect what the application wrote, under the clock and settings of that system. A report should describe them as embedded values and state any timezone assumption. They do not identify a person.

### 2.10 Compressed and sparse content

A compressed file in unallocated space may be harder to carve because its internal structure differs. A decompression step may be needed. A sparse file may contain long runs of zeros that represent empty regions. The examiner records the file format and the steps used to validate it. A carved compressed file should be decompressed into a separate working file and hashed.

## 3. Forensic Analysis: Evidence and Limits

### 3.1 Supported conclusions

A file found in unallocated space supports a statement that content with that structure existed in the logical view. A matching hash to a known file supports a statement that the content matches. A timestamp embedded in the content describes a value in the content, not necessarily the time of deletion. The examiner keeps these statements separate.

### 3.2 Unsupported conclusions

Unallocated content does not prove who wrote it. It does not prove when it was deleted. It does not prove that it was deliberately hidden. It does not prove that it was ever allocated in that exact location, because the device may have moved data. A report should avoid these claims.

### 3.3 Alternative explanations

A document in free space may be an old version, a temporary file, an autosave, or a deleted file. Uniform free space may result from wiping, trimming, or never having been used. A fragment may come from a file that was moved rather than deleted. The examiner lists alternatives and uses metadata and logs to narrow them.

### 3.4 Correlation with metadata

A recovered file becomes stronger when a deleted directory entry lists the same name and size. A journal entry may show the deletion. A backup may contain an identical copy. Agreement across sources raises confidence. Disagreement signals that one source changed. File system metadata is covered in `05-File-System-Analysis/`.

### 3.5 Reporting unallocated findings

A report states the byte range, the file system, the method used, the tool and version, and the validation result. It states that the content came from unallocated space. It does not claim authorship or intent. A reader can then judge the finding against other evidence.

### 3.6 Degrees of confidence

A finding can be graded. A complete file with a valid structure and a matching hash is strong. A fragment with a recognisable header is moderate. A keyword hit in raw bytes is weak until validated. The examiner uses these grades in the report. A reader can then see which findings are solid and which are leads. This practice avoids treating every tool output equally.

### 3.7 Historical versus current state

Unallocated space is a record of past states. It may contain data from years ago or from seconds ago. The image alone rarely says which. A file system timestamp may help, but it records an event under a clock. A report should avoid claiming that old content is recent or that recent content is old. Other evidence must supply time.

### 3.8 Privacy and scope

Unallocated space may contain sensitive personal data from previous owners of a device. An examiner should scan only within the scope of the authorization. Findings outside scope are noted but not explored. This limit protects the subject of the investigation and keeps the case focused. The authorization should state which data may be examined.

### 3.9 Distinguishing old data from hidden data

A fragment in free space may be old data left by normal use. It may also be data placed there deliberately to avoid the file system. The bytes alone rarely decide. The examiner looks at allocation patterns, repeated structures, and references in other artifacts. A claim of deliberate hiding requires evidence of intent. Without it, the finding is described as content in unallocated space. See [[Hidden-Data]].

## 4. Practical Implementation: Scanning Safely

### 4.1 Lab only rule

All commands below assume a prepared image. Do not write to evidence. Output goes to a separate working directory.

> [!warning]+ Safety boundary
>
> Carving tools write extracted files. Never direct output into the evidence location.

### 4.2 Listing unallocated ranges

The Sleuth Kit tool `dls` lists unallocated data units from a file system image.

```bash
# Purpose: list unallocated data units from a prepared image.
# Install: The Sleuth Kit provides dls.
# Syntax: dls <image>
dls evidence.raw
```

Expected output is a list of addresses or data units that are unallocated. Interpretation uses those addresses to focus a scan. A common error is using the tool on an image with an unsupported file system. The limitation is that the output depends on the file system parser.

### 4.3 String search on an image

The `strings` utility finds printable sequences in a file. It is read-only.

```bash
# Purpose: find printable strings in a prepared image.
# Install: binutils provides strings.
# Syntax: strings -t d <image>
strings -t d evidence.raw | head -n 50
```

The `-t d` option prints decimal byte offsets. Interpretation treats each string as a lead, not a finding. A common error is assuming that a string belongs to a file. The limitation is that strings can appear in binary data by chance.

### 4.4 A Python unallocated scan

This example searches a raw image for a keyword and reports byte offsets. It is read-only.

```python
# Objective: find keyword byte offsets in a prepared image.
# Dependencies: Python 3 standard library only.
from pathlib import Path

def find_keyword(path: str, keyword: bytes) -> list:
    """Return byte offsets of a keyword in a file."""
    data = Path(path).read_bytes()
    offsets = []
    start = 0
    while True:
        pos = data.find(keyword, start)
        if pos == -1:
            break
        offsets.append(pos)
        start = pos + 1
    return offsets

print(find_keyword("evidence.raw", b"confidential")[:20])
```

The function loads the whole file, so it is suitable only for small lab images. Error handling should catch `FileNotFoundError`. The image is opened read only. Validation status: NOT_TESTED.

### 4.5 Windows search

On a lab Windows system, PowerShell can search bytes in a small image using a script. Forensic suites are preferred for large images.

```powershell
# Purpose: search a small prepared image for an ASCII keyword.
$bytes = [System.IO.File]::ReadAllBytes(".\evidence.raw")
$needle = [System.Text.Encoding]::ASCII.GetBytes("confidential")
$matches = @()
for ($i = 0; $i -le $bytes.Length - $needle.Length; $i++) {
  $hit = $true
  for ($j = 0; $j -lt $needle.Length; $j++) {
    if ($bytes[$i + $j] -ne $needle[$j]) { $hit = $false; break }
  }
  if ($hit) { $matches += $i }
}
$matches | Select-Object -First 20
```

Expected output is a list of byte offsets. Interpretation treats matches as leads. The limitation is that the script is slow on large files and uses significant memory.

### 4.6 A chunked keyword scanner

The earlier Python example loads the whole image. This version reads in chunks so it works on larger lab images. It is read-only. The overlap keeps matches that cross a chunk boundary.

```python
# Objective: find a keyword in a large image using bounded memory.
# Dependencies: Python 3 standard library only.
from pathlib import Path

def scan(path: str, keyword: bytes, chunk: int = 1048576) -> list:
    """Return keyword byte offsets using a sliding overlap."""
    hits = []
    base = 0
    overlap = b""
    with Path(path).open("rb") as handle:
        while True:
            data = overlap + handle.read(chunk)
            if not data:
                break
            start = 0
            while True:
                pos = data.find(keyword, start)
                if pos == -1:
                    break
                hits.append(base + pos)
                start = pos + 1
            base += len(data) - len(overlap)
            overlap = data[-(len(keyword) - 1):]
    return hits

print(scan("evidence.raw", b"confidential")[:20])
```

Error handling should catch `FileNotFoundError`. The evidence-integrity implication is that the image is opened read only. Validation status: NOT_TESTED.

## 5. Advanced: Wiping, Encryption, and Scale

### 5.1 Detecting wiped free space

A wiped region reads as a uniform pattern across many blocks. The examiner records the pattern and extent. Possible causes include a wiping tool, a secure erase, or a fresh installation. A claim of deliberate wiping needs more evidence. The pattern alone cannot identify the tool that produced it. See [[Anti-Forensic-Concepts]].

### 5.2 Old partitions and file systems

Unpartitioned space may hold remnants of a former file system. A signature at the expected offset supports the statement that such a structure exists. A deleted partition is one explanation. Another is a partition that was never created. The examiner checks for redundant metadata and file system signatures. See [[Partition-Recovery]].

### 5.3 SSD free space

On an SSD, free space may be clean because TRIM and garbage collection erased old pages. An examiner should not interpret clean free space as evidence of wiping. It may be normal device behaviour. The examiner records the device type and states the limitation. See [[SSD-TRIM]].

### 5.4 Large scale scanning

Scanning many large images requires automation. The examiner uses chunk based searches to control memory use. Each hit is recorded with image identifier, offset, keyword, and tool version. Hits are reviewed manually. Work queues track progress. Output goes to a separate store.

### 5.5 Research and standards

Unallocated space analysis depends on file system and device behaviour. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Trusted test images from NIST CFReDS and Digital Corpora support practice. Verify licensing before use.

### 5.6 Reporting limitations

A report should state that the scan covered a defined byte range with a defined method. It should state that no finding does not prove absence. It should list device behaviours that may have removed data. These limits statements are small but essential to accuracy.

### 5.7 Carving output management

A large scan may produce thousands of files. The examiner organises output by type and validates a sample. Each file receives a name that reflects its source offset. A manifest records hashes and offsets. False positives are common, especially with short signatures. The examiner records how many candidates were reviewed and how many were accepted.

### 5.8 Correlation with allocated files

A carved file in free space may match a current file. The examiner compares hashes. A match shows that a copy existed in free space as well as in allocated space. A difference may indicate an older version. The report describes the relationship without claiming which came first. This comparison is a practical example of cross layer correlation.

### 5.9 Free space on enterprise storage

Enterprise arrays may use thin provisioning, compression, and deduplication. A logical block that appears free to the host may be handled differently by the array. An examiner receives a snapshot or export rather than direct device access. The provider's process becomes part of the evidence chain. Claims about physical location are not supported by such an image.

### 5.10 File system specific behaviours

Journaling file systems may keep recent changes in a journal area that is not part of ordinary free space. Copy on write file systems may preserve old versions in structures that look like free space to simpler tools. An examiner should use a parser that understands the file system rather than relying only on raw signatures. The file system modules cover these behaviours in depth.

### 5.11 Using known file hashes

An examiner may have a hash set of known files, such as operating system components. Comparing unallocated content against such a set can filter out common system remnants. A match to a known system file is less interesting than unmatched content. A mismatch does not prove significance. The examiner uses hash sets as a triage tool, not as a conclusion.

### 5.12 Preserving the raw context

When a file is carved from free space, the examiner preserves the surrounding bytes. Context may show a file header before the signature or a footer after the data. A report can then describe the byte range accurately. A carved file without context is harder to validate. The Sleuth Kit and similar tools can export both the carved file and its source range.

### 5.13 Training with known images

Learners should practise on images where the expected remnants are known. The Sleuth Kit sample images and Digital Corpora datasets provide such material. The learner deletes a synthetic file in a virtual machine and verifies what remains. This exercise teaches that results vary with file system and medium. Verify dataset licensing before use.

## 6. Common Mistakes and Misconceptions

- Believing unallocated means empty.
- Treating a keyword hit as proof of a file.
- Assuming free space on an SSD holds old data.
- Claiming authorship or intent from a recovered fragment.
- Confusing slack space with unallocated space.
- Ignoring encryption before scanning.
- Writing carved output into the evidence location.

## 7. How This Note Fits the Module

This note explains unallocated space. [[Deleted-Data-Recovery]] covers recovery. [[Slack-Space]] covers the allocated tail. [[File-Carving]] covers extraction. [[SSD-TRIM]] explains clean free space. File system allocation is in `05-File-System-Analysis/`.

## 8. Summary

Unallocated space is storage marked free by the file system. It often holds deleted files, old versions, and fragments because marking free does not erase content. On solid state drives it may be clean because of TRIM and garbage collection. The examiner scans it with signatures and keywords, validates candidates, and records byte ranges and tool versions. Findings support statements about content, not authorship, time, or intent.

The central lesson is that a file system's label is not the same as the bytes beneath it. Free is a claim about availability. The raw image shows what is actually stored. An examiner who reads the bytes can recover evidence that the file system no longer describes. But the same examiner must remember that the medium may already have erased the past. Accuracy lies in holding both ideas at once.

## Practical Reflections on Unallocated Space

Free space is a record of what a system no longer describes. That makes it valuable and easy to misread. A document found there may be old, incomplete, or unrelated to the case question. The examiner validates each candidate and states the byte range. A keyword hit is a lead, while a validated file is a finding. Treating the two differently keeps the report honest.

The medium matters as much as the method. A magnetic disk may preserve free space for months. A solid state drive may leave it clean within minutes. The examiner should not interpret clean free space as evidence of wiping without considering the device. Listing this alternative is a small step in writing but a large step in accuracy. It keeps normal device behaviour from being mistaken for human action.

A third consideration is scope. Free space may contain data belonging to earlier owners of a device. The examiner examines only what the authorization allows. A finding outside scope is noted without exploration. This restraint is practical as well as ethical. A report focused on the case question is easier to read and harder to challenge. A broad, unfocused scan may produce many interesting but irrelevant results that obscure the finding that matters.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) - Digital Corpora Project. Accessed 2026-11-27.
- [GNU strings documentation](https://www.gnu.org/software/binutils/) - GNU Project. Accessed 2026-11-27.
