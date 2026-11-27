---
title: Forensic Acquisition Verification
aliases:
  - Acquisition Verification
  - Verifying Forensic Images
tags:
  - digital-forensics
  - evidence-collection
  - hashing
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Collection Concepts and Workflows
---

# Forensic Acquisition Verification

Forensic acquisition verification is the set of checks that confirm an acquired copy matches its source and that the acquisition process behaved as documented. Verification turns a copy into evidence that can be relied upon.

> [!info]+ Key idea
>
> A matching hash supports integrity, but it does not prove authenticity or correct collection. Verify the hash, the tool, the method, and the record together.

Verification follows every acquisition method: disk, memory, network, mobile, cloud, and remote. See [[Hash-Verification]] and [[Cryptographic-Hashing]] for hash mechanics.

```mermaid
flowchart TD
  SRC["Hash source"] --> ACQ["Acquire image"]
  ACQ --> IMG["Hash image"]
  IMG --> CMP{"Hashes match"}
  CMP -->|Yes| VERIFIED["Mark verified"]
  CMP -->|No| STOP["Stop and reacquire"]
  VERIFIED --> WC["Create working copy"]
```

The diagram shows the verification gate. A working copy is created only after the hashes match.

---

## Fundamentals

### What verification means

Verification answers three questions:

1. Did the copy preserve the source data exactly?
2. Did the acquisition tool behave as expected?
3. Is the documentation complete enough for another examiner to repeat or challenge the work?

A hash comparison answers the first question for data at rest. The other two require tool validation and records.

### Source hash and image hash

The standard procedure is:

1. Compute a cryptographic hash of the source before acquisition.
2. Acquire the image.
3. Compute a hash of the image.
4. Compare the two.

If they match, the image is an exact copy at the byte level. If they do not match, do not proceed. Investigate and reacquire. For raw bitstream images the hashes should be identical. For some compressed or segmented formats, the tool may compare a hash of the reconstructed data instead. Record which comparison was performed.

### Why matching hashes are not enough

A hash proves that two pieces of data are identical. It does not prove:

- The source was authentic or complete.
- The tool captured everything it claimed.
- The source was not modified before hashing.
- The correct device was selected.

The examiner must state these limits. A hash supports integrity; it is not proof of authenticity.

### Verification status

Record a clear status for each item, such as `verified`, `pending`, or `failed`. Never leave status blank. A working copy is only "verified" after the comparison passes. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

---

## Technical internals

### Hash algorithms

Common cryptographic hash algorithms in forensics include Message Digest 5 (MD5) and Secure Hash Algorithm 256-bit (SHA-256). MD5 is historically common but has known collision weaknesses; SHA-256 is preferred. A collision means two different inputs can produce the same hash. For evidence integrity, use SHA-256 and record the algorithm. See [[Cryptographic-Hashing]].

### Hash computation on devices

Hashing a storage device reads every sector. This must be done through a write blocker or on an image. If a device has bad sectors, the read may fail. Record the number and location of unreadable sectors. A hash over a device with read errors is not a clean verification.

### Tool validation

Before using a tool in a case, validate it with known test data:

- Create a test image with known content.
- Acquire it with the tool.
- Confirm the output hash matches the known hash.
- Confirm the tool reports no errors.

Record the tool name, version, and validation result. Tool behavior can change between versions.

### Independent verification

Use a second tool to recompute a hash when the result matters. If two independent tools agree, confidence increases. If they disagree, investigate the tool, the file, or the command. Independent verification is not required for every case but is valuable for contested evidence.

### Verification of derived data

Derived evidence such as extracted files, parsed databases, and reports also needs integrity records. These are not exact copies of a source, so hash comparison is not possible. Instead, record the source, the transformation, the tool and version, and the output hash. See [[Evidence-Collection-Documentation]].

---

## Forensic analysis

### Observable evidence

Observable evidence includes source hash, image hash, algorithm, tool name and version, comparison result, error logs, and timestamps. These facts are the verification record.

### Artifacts of verification

Verification itself may create log entries on the acquisition host and files such as hash manifests. These are process artifacts. Keep them with the case record but do not confuse them with evidence from the source.

### Supported and unsupported conclusions

A matching hash supports the statement that the image is byte-identical to the source at the time of hashing. It does not support a claim that the source was authentic or that no earlier change happened. Separate these conclusions explicitly.

### Alternative explanations

A hash mismatch may mean a bad cable, a wrong device, a tool error, or genuine change. A match may occur even if the wrong device was selected, if both hashes were computed on that wrong device. Record identifiers to guard against this.

### Reliability and correlation

Reliability comes from verified tools, documented identifiers, and clean records. Correlate the hash record with the evidence label and the acquisition log. [[Evidence-Handling-Errors]] in the chain of custody domain describes common handling failures.

---

## Practical implementation

The following commands are illustrative and were not executed. Validation status: `NOT_TESTED`.

### Computing a source hash through a blocker

```bash
# Hash a source device while it is protected by a write blocker.
sha256sum /dev/sdb
```

Purpose: obtain the source hash. Installation: GNU coreutils. Privileges: elevated rights may be needed. Expected output: a hexadecimal SHA-256 value. Interpretation: record it in the collection notes. Errors: read errors indicate a failing device. Limitation: hashing a large device takes time and reads every sector.

### Computing the image hash

```bash
# Hash the acquired raw image.
sha256sum /evidence/IMG-20261127-001.raw
```

Purpose: obtain the image hash. Expected output: a hexadecimal value. Interpretation: compare with the source hash. A match supports integrity. Limitation: this covers the image file, not the source device's history.

### Comparing with a manifest

```bash
# Verify a file against a saved SHA-256 manifest.
sha256sum -c IMG-20261127-001.raw.sha256
```

Purpose: recheck integrity later. Installation: GNU coreutils. Expected output: `OK` or `FAILED`. Interpretation: `OK` means no change since the manifest was made. Errors: `FAILED` means the file differs; stop use. Limitation: the manifest itself must be protected.

### Verification record excerpt

```yaml
evidence_id: IMG-20261127-001
source_identifier: "lab test disk A"
source_hash_algorithm: "SHA-256"
source_hash: "illustrative-placeholder"
image_hash_algorithm: "SHA-256"
image_hash: "illustrative-placeholder"
comparison_result: "pending"
tool: "illustrative imaging tool"
tool_version: "illustrative"
validation_status: "NOT_TESTED"
verification_utc: "illustrative"
```

---

## Advanced

### Automating verification

```python
"""
Objective: compare a source hash and an image hash from a small record.
Dependencies: Python 3.11+ standard library.
Installation: none required.
Validation status: NOT_TESTED. Illustrative example.
"""
record = {
    "source": "placeholder-source",
    "image": "placeholder-image",
}
match = record["source"].strip().lower() == record["image"].strip().lower()
print("PASS" if match else "FAIL")
```

Structure: the script normalizes and compares two strings. Limitations: it does not compute hashes from files; a production tool should do that and log the result.

### Segment and container formats

Some image formats split data into segments or compress it. Verification may compare a hash of the reconstructed stream rather than the container file. Record the exact comparison method. See the disk forensics domain notes on image formats by path text. [[Disk-Image-Verification]] is a related note in this domain.

### Memory and network verification

Memory images are captured from a running system. A source hash is often impossible because the source changes during capture. Instead, record the tool, version, capture time, and an image hash. The hash then protects the captured file from later change. The same applies to network captures. See [[Memory-Collection-Lab]] by path text to the labs, and [[Network-Evidence-Acquisition]].

### Cloud verification

Cloud exports cannot be hashed at the source. Hash the export file and record provider metadata. A provider checksum may help, but it is not an independent verification. See [[Cloud-Evidence-Collection]].

### Anti-forensic indicators

A tool that reports errors, a hash that changes between reads, or an image with unexpected size may indicate tampering, a failing device, or a tool problem. Record the observation and offer alternatives. Do not assume malice.

---

## Summary

Verification compares source and image hashes, validates tools, and completes the record. A matching hash supports integrity but not authenticity. Verify every copy, record the status, and analyze only verified working copies.

## Verification Across Evidence Types

Verification details differ by evidence type. This section gives a procedure for each common source and explains what verification can and cannot establish.

### Disk images

For a raw bitstream image, compute the source hash through a write blocker and the image hash after acquisition. Compare them directly. A match supports that the image is byte-identical. For segmented or compressed formats, compare a hash of the reconstructed stream as reported by the imaging tool, and record the method. Do not compare a container file hash to a source hash unless the format is raw. See [[Disk-Image-Verification]].

### Memory images

A live source cannot be hashed before capture because it changes continuously. The image hash protects the captured file after acquisition. Record the tool, version, capture time, and any driver loaded. Verify that the image is not empty and that its size is plausible. Analyze a working copy. State in the report that no source hash was available, so verification covers the captured file only.

### Network captures

A packet capture file is both the collected evidence and the file that can be hashed. Hash it immediately after capture. Inspect metadata with a tool such as `capinfos` and record packet count, time range, snap length, and interface. A hash does not prove that no packets were dropped. Record the drop count reported by the capture tool as a separate measure of completeness.

### Mobile extractions

Mobile acquisition often has no source hash because the device interface does not expose raw storage. Hash each extracted file and record the extraction method, tool version, device identifier, and lock state. A backup hash protects the backup file. Interpret a missing file as "not extracted by this method," not "not present." See [[Mobile-Evidence-Acquisition]].

### Cloud exports

Cloud exports cannot be hashed at the source. Hash the export file and record provider metadata, region, account, time range, and interface. A provider checksum is useful but is not an independent check. If pagination was used, record the number of pages. State that the hash protects the export file, not provider-side completeness.

### Remote output

Remote collection output is derived evidence. Record the commands, account, channel, target timezone, and collection times. Hash each output file at the collector. If a source-side hash is available, compare it. Otherwise, state that verification covers the transferred file only.

### Tool validation and known answers

Validate each tool with known test data before case work. A known-answer test uses data whose expected output is already established. Run the tool, compare its result with the expected value, and record the outcome with the tool version. Repeat after upgrades. A tool that fails a known-answer test must not be used until the cause is understood.

### Reporting verification

A report should state, for each item, the hash algorithm, the hash value, the verification result, and the method of comparison. It should also state what verification did not establish. A single sentence such as "the image was verified" is too vague. Write "the SHA-256 hash of the raw image matched the hash computed on the source through the write blocker." Precision lets another examiner challenge or repeat the work. See [[Evidence-Collection-Documentation]].

### Worked example

A lab images a disposable disk. The source hash and image hash are both computed with SHA-256 and match. The examiner records both values and the tool version. A working copy is made and its hash matches the image. After analysis, the image hash is checked again and still matches. The report states these four checks and notes that the hash does not prove the disk was authentic before collection. That combination of fact and limit is the correct level of claim.

## Key Terms and Guided Review

### Glossary

Authenticity is the quality of being genuine. A matching hash does not establish authenticity.

Bit rot is gradual storage corruption. Periodic hash checks detect it during long-term storage.

Collision is a condition where two different inputs produce the same hash. SHA-256 is preferred over MD5 because MD5 has known collision weaknesses.

Completeness is the degree to which a copy contains all intended data. A hash cannot prove completeness if the source was incomplete.

Derived evidence is a file produced by a transformation, such as a parsed database. It cannot be hash-compared to its source.

Hash algorithm is the function used to compute a digest. Record the algorithm with every value.

Hash manifest is a list of file names and hash values. Store it separately from the files it describes.

Independent verification is a recomputation with a second tool. Agreement increases confidence in the result.

Integrity is the state of being unchanged. A hash supports integrity between two measurements.

Known-answer test is validation against data with a known expected result. Use it before case work and after tool upgrades.

Manifest protection is the practice of hashing or signing the manifest itself. Without it, a changed manifest can hide a changed file.

Message Digest 5 (MD5) is an older hash algorithm. It is historically common but has collision weaknesses.

Secure Hash Algorithm 256-bit (SHA-256) is a hash algorithm widely used in forensics. It is the preferred choice for new work.

Source hash is the hash computed on the source before or during acquisition. Some evidence types cannot provide one.

Verification status is the recorded state of an item: verified, pending, or failed. Never leave it blank.

### Guided review questions

Question one: what does a matching hash establish? Guidance: that two pieces of data were identical at the time of measurement. It does not prove authenticity or correct collection.

Question two: why can memory not be hash-verified against its source? Guidance: the source changes during capture, so no stable source hash exists. The image hash protects the captured file.

Question three: how is a cloud export verified? Guidance: by hashing the export file and recording provider metadata. Provider checksums are not independent checks.

Question four: why validate a tool with known data? Guidance: to confirm it behaves correctly before case work and to detect changes after upgrades.

Question five: what is the difference between integrity and completeness? Guidance: integrity means unchanged; completeness means all intended data is present. A hash addresses the first, not the second.

Question six: why recheck hashes after analysis? Guidance: to confirm that examination did not change the image of record.

Question seven: how should a verification failure be reported? Guidance: state the symptom, possible causes, action taken, and remaining uncertainty. Do not hide it.

## Extended Verification Workflow

Verification is a workflow, not a single command. The steps below apply to most evidence types, with the exceptions noted earlier.

1. Assign an identifier to the item before any measurement. The identifier links the hash to the evidence. Without it, a hash is an unlabelled string.

2. Record the tool name, version, and operating system used for hashing. Different implementations may handle devices or files differently. Record the algorithm explicitly.

3. Determine whether a source hash is possible. For a disk behind a write blocker it is. For a live memory capture, a network capture, a mobile extraction, and a cloud export it usually is not. State which case applies.

4. If a source hash is possible, take it before acquisition through the same protected path that will be used for the copy. Record the value and the time.

5. Acquire the copy with a documented method. Record the tool, version, settings, and any error output. Save the error log with the case records.

6. Compute the copy's hash with the same algorithm. Compare the two values using a tool that reports the result clearly. Record the comparison result, not just the two strings.

7. If the comparison fails, stop. Consider wrong device selection, tool error, source change, bad sectors, and wrong algorithm. Reacquire from a verified source if possible. See [[Acquisition-Errors]].

8. If the comparison succeeds, mark the item verified and store it read-only. Record the storage location and the custodian.

9. Create a working copy from the verified item. Compute its hash and compare with the verified item. Only then begin analysis.

10. Log every transfer of the verified item. Each transfer entry includes the custodian, time, location, and a hash check result. See [[Evidence-Transfer]].

11. Re-verify before analysis and after analysis. Two checks bracket the examination and show whether it changed the item of record.

12. Schedule periodic checks for long-term storage. A monthly cycle is a reasonable default. Record each result with a UTC time.

13. Validate every tool used in verification with known test data. A hashing tool is simple, but imaging tools and parsers are complex. Record the known-answer results and the tool versions.

14. Use an independent tool for the final check when the case is contested. Agreement between two implementations increases confidence. Disagreement requires investigation before reporting.

15. Write the verification section of the report with precision. State the algorithm, the values, the comparison method, the tool versions, and what the result does not establish. Avoid the phrase "verified" without detail.

16. Review the record with a second person. Ask whether an examiner could recompute the values from the recorded information. If not, add the missing detail.

Verification protects the integrity of the chain, but it has a boundary. It shows that data did not change between measurements. It does not show that the correct source was selected, that the source was authentic, or that the acquisition captured everything. Those claims need separate records and separate evidence. A report that respects this boundary is stronger than one that treats a matching hash as complete proof.

## References

- [NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [FIPS 180-4 Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) — NIST. Accessed 2026-11-27.
- [SWGDE Best Practices for Computer Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/doku.php) — Brian Carrier and contributors. Accessed 2026-11-27.
