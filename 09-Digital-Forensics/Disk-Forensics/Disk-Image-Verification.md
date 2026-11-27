---
title: Disk Image Verification
aliases:
  - Forensic Image Verification
  - Image Hash Verification
tags:
  - digital-forensics
  - disk-forensics
  - integrity
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Images and Recovery
difficulty: intermediate
---

# Disk Image Verification

> [!info]+ Key idea
>
> Disk image verification checks that a copy matches the data it came from. A matching cryptographic hash supports integrity, but it does not prove authenticity, correct collection, or that the source device held no hidden data.

Verification is the step that turns a copy into evidence. An image without verification is a file of unknown origin. An examiner computes hashes, compares sizes, checks container integrity, and records the results. The goal is to show that the image used in analysis is the same data that was acquired from the device.

This note explains what verification does and does not establish. It covers hash functions, acquisition hashes, size checks, container checks, and working copy verification. The forensic sections describe supported conclusions and limitations. The practical section gives read-only commands. The advanced section covers manifests, periodic checks, and stronger integrity models.

## 1. Fundamentals: What Verification Means

### 1.1 Definition and purpose

Verification is the process of confirming that a forensic image matches the source data and has not changed since acquisition. In practice, the examiner computes a cryptographic hash of the image and compares it with a hash recorded at acquisition. A match supports the statement that the bytes are the same. A mismatch means the image must not be used until the difference is explained.

The purpose is integrity. Integrity means the data has not been altered. Verification does not answer whether the original device was collected properly, whether the collection was lawful, or whether the image is authentic. Those are separate questions answered by procedures and records.

### 1.2 Hash functions in forensics

A cryptographic hash is a function that maps data of any size to a fixed length value. Common algorithms in forensics are MD5, SHA-1, and SHA-256. SHA-256 is preferred for new work because it has stronger resistance to collisions. A hash is often called a digital fingerprint, but that analogy is limited. A fingerprint is unique to a person. A hash is a value that can be computed by anyone from the same data.

```mermaid
flowchart TD
  A["Source device logical blocks"] --> B["Hash computed at acquisition"]
  A --> C["Image file written"]
  C --> D["Hash computed from image"]
  B --> E{"Hashes match"}
  D --> E
  E -->|Yes| F["Integrity supported"]
  E -->|No| G["Investigate and reacquire"]
```

The diagram shows the comparison. Both hashes come from the same source. A match supports integrity. A mismatch requires investigation. The examiner never ignores a mismatch.

### 1.3 Acquisition hash and image hash

Many tools compute a hash while reading the device. This is the acquisition hash. After the image is stored, the examiner computes a hash of the file. This is the image hash. If they match, the stored file contains the bytes that were read. If they differ, the file changed during or after writing, or the tool reported a different value than expected.

Both values are recorded. They may be identical or different depending on the format. For a raw image, they should match exactly. For a container, the stored hash may cover decoded bytes while a file hash covers the container. The examiner states which is which.

### 1.4 Size and completeness checks

Verification also includes size checks. For a raw image, the expected size is the number of logical blocks multiplied by the logical block size. A match supports completeness. A smaller file suggests a partial acquisition. A larger file suggests a header. A container has a different expected size because of metadata. The examiner records the expected raw size separately.

### 1.5 What verification proves

A matching hash proves that two byte sequences are identical at the time of comparison. That is all. It supports a statement about integrity between those two points. It does not prove who created the data, when it was created, or whether the acquisition method was correct. A report should state the result precisely.

> [!note]+ Observation and interpretation
>
> A matching hash supports the statement that the image and the recorded value match. It does not prove authenticity or correct collection. Those claims need independent evidence.

### 1.6 A short history of forensic hashing

Forensics first used MD5 because it was fast and widely available. As hash research advanced, SHA-1 and then SHA-256 became preferred. Older case files still contain MD5 values, so examiners must be able to verify them. The history explains why a modern case may contain several hash algorithms for the same image. The report should list each algorithm and value rather than choosing one.

### 1.7 Why verification is done twice

Verification happens at acquisition and again before analysis. The first check confirms that the image was written correctly. The second confirms that it was not changed in storage. A third check after analysis confirms that the process did not affect it. These checks are cheap and repeatable. A missing check leaves a gap in the evidence chain that another examiner will notice.

### 1.8 Verification and transfer

Every transfer of an image is a chance for error. A copy may be truncated, a file may be renamed, or a segment may be omitted. Hashing before and after each transfer detects these problems. The transfer record names the source, destination, time, and hash. A reader can then follow the image through its moves. This practice is a core part of chain of custody.

## 2. Technical Internals: Hash Properties and Records

### 2.1 Collision and preimage resistance

A good hash makes it impractical to find two different inputs with the same output. This is collision resistance. It also makes it impractical to reconstruct an input from its hash. This is preimage resistance. MD5 has known collision weaknesses, so it is retained mainly for compatibility with older images. SHA-256 is preferred when a choice exists.

A forensic examiner does not need to compute collisions. The practical point is algorithm choice. An old E01 image may contain an MD5 hash. The examiner verifies it and also computes SHA-256 for the decoded data. The report names both.

### 2.2 Hash scope

Hash scope means exactly what was hashed. A hash of a whole image covers every byte in the file. A hash of a partition covers only that range. A hash of a carved file covers derived bytes. A hash of a container file covers metadata as well as data. Each value answers a different question. A report should name the scope.

### 2.3 Hash manifests

A manifest is a structured record of hashes. It lists identifiers, file names, algorithms, values, sizes, and times. The manifest is created at acquisition and checked at each transfer. A working copy has its own entry that names the source image. A manifest prevents confusion when many images are handled.

### 2.4 Container verification

E01 files store an evidence hash inside the container. A tool verifies block checksums and the stored hash. AFF4 volumes may store hash streams. The examiner verifies each available level. A container hash and a decoded hash are different values. Both are recorded. See [[E01-Expert-Witness-Format]] and [[AFF-and-AFF4-Concepts]].

### 2.5 Working copy verification

When a working copy is created, its hash is recorded. After analysis, the hash is checked again. A change means the working copy was modified, which may be acceptable if the change was intentional and documented. The verified image should remain unchanged. A contaminated working copy is discarded and recreated.

### 2.6 Failed verification

A failed verification has several possible causes. The file may have changed. The wrong file or algorithm may have been used. The acquisition may have been partial. A storage error may have corrupted the file. The examiner investigates each cause. The image is not used for conclusions until the failure is explained. A failed check is recorded as a fact.

### 2.7 Hash values in reports

A hash value is a long string of hexadecimal characters. A report should print it in full, not abbreviate it. The algorithm must be named. A reader can then recompute and compare. A report that says "hash verified" without the value is much less useful. The value is the evidence that makes the statement checkable.

### 2.8 Algorithm choice in new cases

For new work, SHA-256 is a sensible default. It is widely supported and has strong resistance to collisions. MD5 may still be needed to verify older images. SHA-1 is weaker than SHA-256 but may appear in legacy records. The examiner records the algorithm rather than assuming that all hashes are equivalent. A stronger algorithm can be added alongside a legacy one.

### 2.9 Working copy records

A working copy record names the source image, the time created, the tool used, and the hash. It also records when the copy was discarded. If a copy is modified intentionally, the change is described. An unmodified copy should retain its original hash. This record separates the preserved image from the analysed copy.

## 3. Forensic Analysis: Interpretation of Results

### 3.1 Observable facts

Verification produces facts. A hash value is a fact. A comparison result is a fact. A size check is a fact. A container checksum result is a fact. These facts say nothing about people or intent. The examiner records them and stops.

### 3.2 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Source and image hashes match | The image matches the source at byte level | The collection was lawful |
| Container hash matches record | The container file was not changed | The metadata is truthful |
| Image size matches expected | Byte count is consistent | No read errors occurred |
| Working copy hash changed | The copy was modified | Evidence was deliberately tampered with |

The table shows that verification supports technical statements about bytes. Broader claims require other evidence.

### 3.3 Alternative explanations

A hash mismatch may result from a copy error, a storage failure, a wrong algorithm, or a deliberate change. The examiner tests the simple explanations first. A file copied twice may have two hashes if one copy is truncated. A container may have been renamed but not changed. A wrong hash in a manifest may be a typing error. Alternatives are listed.

### 3.4 Correlation with chain of custody

Verification results belong in the chain of custody. A hash recorded at acquisition should appear in the transfer log. A working copy should name its source. A reader can follow the image from device to analysis. Agreement across records supports the chain. A missing hash or an unexplained mismatch weakens it.

### 3.5 Reporting verification

A report states the algorithm, the source hash, the image hash, the comparison result, the size check, and any container checks. It names the tool and version. It states that a matching hash supports integrity only. This short section tells the reader exactly what was verified.

### 3.6 Integrity and authenticity are different

Integrity asks whether data changed. Authenticity asks whether data is what it claims to be. A hash answers the first question. It cannot answer the second without a trusted comparison point. A signature can bind a hash to a signer, but the signer could sign an incorrect image. The examiner states which question was answered. Confusing the two is a common error in reports.

### 3.7 Correct collection is a separate claim

An image may hash perfectly and still be the wrong device. A collector may have imaged the wrong disk or used a write blocker incorrectly. The hash cannot detect these errors. Correct collection is established by procedure, identifiers, and records. Verification supports the chain, but it does not replace careful collection. A report should not imply otherwise.

### 3.8 Verification of derived products

Carved files and extracted records are derived evidence. Each should be hashed and recorded. The hash proves that the derived file did not change after extraction. It does not prove that the carving was correct. The method and tool version support that claim. A reader can then distinguish integrity of the derived file from reliability of the method.

### 3.9 Size checks in practice

A size check is quick and catches common errors. For a raw image, the examiner multiplies the reported logical block count by the block size and compares with the file size. A matching value supports completeness. A difference of a few bytes suggests a header. A much smaller file suggests a partial acquisition. A much larger file suggests a wrong unit or a container. The check does not prove that every block read correctly, which is why hashes and error logs are also needed.

## 4. Practical Implementation: Verification Commands

### 4.1 Lab only rule

All commands below assume prepared images. Do not write to evidence. Output goes to a separate working directory.

> [!warning]+ Safety boundary
>
> Verification tools are read-only when used correctly. Check flags before execution and avoid any option that writes to the image.

### 4.2 Hashing on Linux

```bash
# Purpose: compute MD5 and SHA-256 hashes of a prepared image.
# Install: coreutils provides md5sum and sha256sum.
md5sum evidence.raw
sha256sum evidence.raw
```

Expected output is a hash and path for each algorithm. Interpretation compares each with the recorded value. A common error is hashing a symbolic link instead of the file. The limitation is that a hash says nothing about authenticity.

### 4.3 Hashing on Windows

```powershell
# Purpose: compute a SHA-256 hash of a prepared image.
# Install: built into modern Windows PowerShell.
Get-FileHash -Algorithm SHA256 .\evidence.raw
```

Expected output is a hash and path. Interpretation compares with the record. A common error is hashing a mounted volume. The limitation is that only the file is covered.

### 4.4 A Python multi hash function

```python
# Objective: compute MD5 and SHA-256 hashes of a prepared image.
# Dependencies: Python 3 standard library only.
import hashlib
from pathlib import Path

def hashes(path: str) -> dict:
    """Return MD5 and SHA-256 digests computed in chunks."""
    md5 = hashlib.md5()
    sha = hashlib.sha256()
    with Path(path).open("rb") as handle:
        for chunk in iter(lambda: handle.read(1048576), b""):
            md5.update(chunk)
            sha.update(chunk)
    return {"md5": md5.hexdigest(), "sha256": sha.hexdigest()}

print(hashes("evidence.raw"))
```

The function reads in chunks so large images are handled safely. Error handling should catch `FileNotFoundError`. The image is opened read only. Validation status: NOT_TESTED.

### 4.5 Verifying E01

```bash
# Purpose: verify block checksums and stored hash of a prepared E01 image.
# Install: libewf tools package.
ewfverify evidence.E01
```

Expected output reports block checks and the stored hash result. Interpretation looks for a match. A common error is verifying only one segment. The limitation is that the stored hash may be MD5. See [[E01-Expert-Witness-Format]].

### 4.6 Size check

```bash
# Purpose: report the exact byte size of a prepared image.
# Install: coreutils provides stat.
stat -c '%s' evidence.raw
```

Expected output is a byte count. Interpretation compares with expected capacity. A common error is mixing decimal and binary units. The limitation is that container files include metadata.

### 4.7 A Python manifest check

This example compares computed hashes with values stored in a simple dictionary. It is read-only.

```python
# Objective: compare computed hashes with recorded values.
# Dependencies: Python 3 standard library only.
import hashlib
from pathlib import Path

recorded = {"evidence.raw": "PLACEHOLDER_SHA256_VALUE"}

def sha256(path: str) -> str:
    digest = hashlib.sha256()
    with Path(path).open("rb") as handle:
        for chunk in iter(lambda: handle.read(1048576), b""):
            digest.update(chunk)
    return digest.hexdigest()

for name, expected in recorded.items():
    actual = sha256(name)
    print(name, "match:", actual == expected)
```

The placeholder must be replaced with a real recorded value. Error handling should catch `FileNotFoundError`. The evidence-integrity implication is that the file is opened read only. Validation status: NOT_TESTED.

### 4.8 Verifying a working copy before and after

The same hashing command is run twice on the working copy. The first value is recorded when the copy is created. The second is recorded at the end of analysis. A change may be expected if the examiner created derived output inside the copy, which is why output should go elsewhere. A change that cannot be explained is a problem. The verified image should never change.

### 4.9 Documenting a failed check

When a check fails, the examiner records the image identifier, the expected value, the computed value, the tool, the version, and the time. The image is set aside. The examiner checks for a wrong file, a wrong algorithm, or a transfer error. A new copy is made from the source if possible. The failed check is not deleted from the record. It is a fact that belongs with the case.

## 5. Advanced: Stronger Integrity Models

### 5.1 Periodic verification

Images stored for years should be checked periodically. A hash manifest with dates records each check. A change triggers investigation and restoration from another copy. Storage media decay and incomplete backups are common causes. Periodic checks are part of preservation.

### 5.2 Chained hashes and manifests

A manifest may be signed or hashed itself. This creates a chain where the manifest value can be checked. A digital signature can add attribution to the person who created the manifest. The signature proves that the manifest was signed by a key, not that the acquisition was correct. The examiner states the distinction.

### 5.3 Merkle trees

A Merkle tree hashes data in layers so that a small part can be verified without hashing everything. Large storage systems use this idea. In forensics, it can help locate a changed region in a very large image. The principle is the same as per block checks in E01. The examiner records the method if it is used.

### 5.4 Museum and research datasets

Training images from trusted sources are useful for practice. The examiner verifies the downloaded image against a published hash. A mismatch may mean a corrupted download. Licensing terms must be checked before use. NIST CFReDS and Digital Corpora are commonly cited sources. Verify current availability and terms.

### 5.5 Large scale verification

Fleet cases require automation. Each image is hashed on ingest and at each transfer. A queue records which checks are complete. Failures are flagged. Tool versions are logged. Results are written to a separate store. Automation reduces human error but must be monitored.

### 5.6 Research and standards

Verification practice is supported by professional guidance. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify tool behaviour against current documentation.

### 5.7 Verification across formats

A case may use raw, E01, and AFF4 images. Each format offers different integrity data. Raw relies on external hashes. E01 stores an evidence hash and per block checks. AFF4 may store hash streams. The examiner verifies each according to its design and records the results. A decoded copy should hash the same across formats. A difference means one container did not decode correctly.

### 5.8 Evidence storage and checksum drift

Storage systems may silently change data over time. Periodic hashing detects this before it becomes a crisis. A manifest with dates shows when each check happened. A failure triggers restoration from a verified copy. The restored copy is rehashed and the event is recorded. This cycle keeps a long lived case defensible.

### 5.9 Verification in distributed workflows

Large teams may work on the same image from different locations. Each location should verify the image before analysis. A central manifest holds the authoritative hash. A local copy that fails is replaced. Access logs show who held each copy. A distributed workflow increases the chance of transfer errors, so verification at each handoff is essential.

### 5.10 Limits of a hash in a cloned environment

Cloned disks share hashes at the moment of cloning. A matching hash therefore does not identify a unique physical device. If two images have the same hash, the examiner cannot tell from the hash which device was imaged. Device identifiers and acquisition records answer that question. A report should not treat a hash as a device identity. See [[MBR]] for disk signature correlation.

### 5.11 Verification and legal scrutiny

A report may be read by a reviewer who did not perform the work. Verification records are what let that reviewer test the claim. A missing algorithm, an abbreviated hash, or an unexplained mismatch weakens the report. The examiner writes verification results in a way that a reader can reproduce with a standard tool. Clarity here protects the work.

### 5.12 Verification as a habit, not a step

Verification works best when it is a habit applied at every stage rather than a single step at the end. The examiner hashes at acquisition, after transfer, before analysis, and after analysis. Each hash is recorded with context. This repetition is not wasteful. It catches errors early, when they can still be fixed. A case that rechecks its evidence at each boundary is easier to defend than one that trusts a single value written at the start.

## 6. Common Mistakes and Misconceptions

- Treating a matching hash as proof of authenticity.
- Comparing a container hash with a decoded evidence hash.
- Hashing a working copy instead of the image.
- Ignoring a failed verification.
- Using MD5 for new work when SHA-256 is available.
- Forgetting to record tool versions and scope.
- Assuming a size check proves that every block was read.

## 7. How This Note Fits the Module

This note explains verification. [[Disk-Imaging]] covers acquisition. [[Raw-Images]], [[E01-Expert-Witness-Format]], and [[AFF-and-AFF4-Concepts]] cover formats. [[Bitstream-Images]] covers the image concept. Chain of custody practice is in `02-Chain-of-Custody/`.

## 8. Summary

Verification confirms that a forensic image matches the data it came from and has not changed. A cryptographic hash supports integrity, not authenticity or correct collection. The examiner compares acquisition and image hashes, checks sizes and container integrity, verifies working copies, and records every result with algorithm, tool, and scope. Failed checks are investigated and documented. Long term cases need periodic checks and a reliable manifest.

The discipline of verification is simple but demanding. It requires a value recorded at the right moment, a careful comparison, and an honest statement of what the result means. A passing check is not a reason to relax. It is one link in a chain that includes collection, imaging, storage, and analysis. A strong case is built from many such links, each recorded.

A final point concerns language. An examiner should say that a hash matched, not that the evidence was proven genuine. The first is a technical result. The second is a conclusion that the data cannot support alone. Precise wording keeps the report accurate and protects the reader from a misunderstanding that could be difficult to correct later.

The same care applies to working copies. A reader should be told which copy was analysed and whether its hash was checked. An image that verifies but a working copy that does not tells a very different story from two matching values. Details like these are small in the writing but large in the credibility of the work.

## Practical Reflections on Verification

Verification is easiest when it is routine. A hash taken at acquisition, a hash taken before analysis, and a hash taken after analysis form a simple habit. Each value is recorded with the time and tool. A reader can then see that the image stayed stable. A single hash taken at the start cannot show what happened afterwards.

The scope of a hash must always be stated. A container hash, a decoded evidence hash, and a partition hash are different values. They answer different questions. A report that names only one leaves a reader guessing. A few extra words in the report remove that guesswork and make the work reproducible. In verification, precision is more valuable than volume.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) - Digital Corpora Project. Accessed 2026-11-27.
- [libewf documentation](https://github.com/libyal/libewf) - Joachim Metz. Accessed 2026-11-27.
- [FIPS 180-4 Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) - National Institute of Standards and Technology. Accessed 2026-11-27.
