---
title: Digital Evidence Integrity in Chain of Custody
aliases:
  - Digital Evidence Integrity CoC
  - Integrity Authenticity Collection
tags:
  - digital-forensics
  - chain-of-custody
  - evidence-integrity
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Digital Evidence Integrity in Chain of Custody

> [!info]+ Key idea
>
> Integrity means that digital bits are unchanged after a hash was computed. A matching hash supports integrity, but it does not prove authenticity or correct collection. Chain of custody supplies the records that connect an item to a source and a handler.

## 1. Fundamentals: three different claims

Students often use integrity, authenticity, and correctness as if they were the same. They are not. Keeping them separate is one of the most important habits in digital forensics.

Integrity means that the data you have now is the same data you had at an earlier point. The comparison uses a hash value (a number computed from the contents). If the earlier hash and the current hash match, the data is unchanged since the earlier computation, subject to the limits of the algorithm.

Authenticity means that an item is genuinely what it claims to be. A drive claimed to come from a server is actually from that server. Authenticity is supported by source documentation, serial numbers, photographs, witnesses, and seals. A hash cannot establish it.

Correct collection means that the right item was taken from the right place using a suitable method. A perfect hash and a perfect seal cannot repair a collection from the wrong workstation. Correct collection is supported by scene records, identifiers, and method notes.

A matching hash supports integrity. It does not prove authenticity or correct collection. This rule should be repeated in reports until it becomes habitual.

### A beginner example

An examiner images a drive and records SHA-256 hash `H1`. Months later, the analyst computes `H1` again from the stored image. The match supports integrity of the image during that period. It does not show that the drive came from the correct server. If the examiner collected the wrong drive, the chain is still internally consistent and the hash still matches. Only the collection records can address that question.

## 2. Technical internals: evidence lineage

Evidence changes form during a case. Each form must be named and linked. The table below shows the lineage and the claim each form supports.

| Form | How it is produced | Integrity record | Claim it supports |
|---|---|---|---|
| Original evidence | Collected at source | Identifier, condition, source notes | What was taken |
| Forensic image | Bit-for-bit copy of storage | Hash compared with source | Copy matches source at acquisition |
| Verified working copy | Copy of the image for analysis | Hash compared with image | Copy is safe to examine |
| Derived evidence | Data extracted by a tool | Hash and method note | Output came from a named source |
| Analytical output | Report or chart | References to derived data | Findings are traceable |

An image that matches the source supports a statement about the copy. It does not prove that the source was suitable for the case. A working copy that matches the image supports a statement about the copy. It does not prove that the image was correctly acquired.

### Write blockers and acquisition

A write blocker (a hardware or software mechanism that prevents writes to a storage device) helps preserve the source during acquisition. The acquisition tool reads the device and produces an image. The tool name and version are recorded. A hash of the image is computed. Some workflows also hash the source device through the blocker so that the two values can be compared. This comparison supports the statement that the copy matches the readable areas of the source at that moment.

Limits remain. A bad sector may prevent a complete read. A device with encryption may produce an encrypted image. A live system may change while it is being read. These limits are recorded as part of the method note. The hash describes what was captured, not what might have been missed.

### Separation of forms in practice

Store the original and the working copy in different locations. Give each a sub-identifier. Protect the original with read-only access. Allow analysts to modify only the working copy. When a tool creates output, save it as derived evidence with a new identifier and link it to the working copy. A reviewer should be able to draw a tree from the original to every report figure.

```mermaid
flowchart TD
  A["Original evidence"] -->|Bitstream copy| B["Forensic image"]
  B -->|Verified duplicate| C["Working copy"]
  C -->|Tool extraction| D["Derived evidence"]
  D -->|Interpretation| E["Analytical output"]
  A -->|Source notes and photograph| F["Authenticity records"]
  B -->|Hash baseline| G["Integrity records"]
```

The diagram shows two record streams. Integrity records follow the bits. Authenticity records follow the source. A reviewer needs both. A chain that contains only hashes answers half the question.

## 3. Forensic analysis: supported and unsupported conclusions

Write conclusions in three tiers.

Supported by a matching hash: the stored image is unchanged since the baseline was computed. This holds if the algorithm is appropriate and the comparison was performed correctly.

Supported by records: the item had an identifier, was handled by named custodians, and was transferred with signed entries. This is a statement about documentation.

Not supported by a hash: that the item is genuine, that the correct source was selected, that the acquisition captured everything, or that no one acted before collection.

Alternative explanations should be stated. A hash mismatch may mean a changed image. It may also mean a wrong baseline or a different file. A source photograph that shows a different serial number may mean a wrong item was collected or the record was miskeyed. The examiner should gather the supporting sources before choosing.

### Worked scenario: a perfect chain of the wrong item

An examiner is asked to collect a drive from a labelled server rack. The rack label is ambiguous. The examiner removes a drive, photographs it, assigns identifier `EX2026-EV-0060`, images it, and computes a hash. Every transfer is signed. Every later verification matches.

A week later, the server owner reports that the examinations describe a test drive, not the production drive. The chain is complete and the hashes match. The error is in the collection step, which no hash can detect. The examiner writes a note describing the ambiguous label and the evidence used to identify the drive. The report is revised to state that the examined item was the test drive.

This scenario is not hypothetical in principle. It shows why the style rule is stated so strongly. A matching hash supports integrity. It does not prove authenticity or correct collection. Good labelling and independent source checks at collection are the controls that address this risk.

## 4. Practical implementation: comparing a copy byte for byte

A hash comparison is the usual integrity check. A byte comparison can also show whether two files are identical at a given moment. The `cmp` command on Linux and macOS performs this task.

Purpose: compare a working copy with the stored image to confirm that they are identical before analysis.

Installation: `cmp` is part of the standard file utilities on most Linux systems. On Windows, use `fc /b` or a trusted forensic tool instead.

Syntax and example:

```bash
cd /lab/case
cmp -s EX2026-EV-0060-WC.raw EX2026-EV-0060-IMG.raw
echo $?
```

Expected output is `0` when the files are identical and a nonzero value when they differ. Interpretation: an exit status of zero supports the statement that the two files are byte-identical at that moment. Common errors include comparing files of different sizes and mistyping a path. Limitations: `cmp` does not prove that either file is the original evidence. It does not prove authenticity or correct collection. It reads the whole file, which may be slow for large images.

For very large images, a hash comparison is usually faster to repeat because the hash can be stored. Record both the hash and the comparison result. `cmp` output is not a substitute for the recorded baseline hash.

Evidence integrity implication: run the comparison on read-only mounts where possible. The command is read-only and does not modify either file. Store the result in the examination record with a time and the operator's role.

## 5. Advanced practice: integrity at scale

Large cases produce many images and derived files. A manifest (a table of file names and hashes) records the baseline for each item. Verification tools recompute hashes and compare them with the manifest. A mismatch flags a file for review. See [[Chain-of-Custody-Documentation]] for manifest generation.

Cloud evidence complicates lineage. An export is the item that can be hashed; the underlying account cannot. The record should name the export method and the provider. A provider's own logs are separate evidence.

Encrypted evidence limits integrity checks to the encrypted form. A reviewer can hash the encrypted image but cannot assess the plaintext without a key. The report must state this limit. Anti-forensic indicators may appear as cleared logs or wiped areas. These are observations about the image, not proof of intent.

Research topics include hash algorithm migration and the limits of collision resistance. SHA-256 is widely used in forensic practice. NIST FIPS 180-4 defines it. NIST FIPS 202 defines SHA-3. Choose the algorithm required by local policy and record it with every value.

## Further depth: building an integrity statement

A good integrity statement names four things: the item, the algorithm, the two values, and the time of comparison. "The hash matched" is too vague. "The SHA-256 value computed from `EX2026-EV-0060-IMG.raw` on 2026-11-27 matched the baseline recorded at collection" is clear.

State the scope. A hash of a whole image covers all bytes in that image. A hash of an exported file covers only that file. A hash of a directory listing covers the listing text, not the files inside. Scope errors are common and can mislead a reader.

State the direction of the claim. A match supports that two data sets are identical at the byte level. It does not show which one is original. A reviewer must use provenance records to decide that.

State the limit of the algorithm. Hash functions are designed so that finding two different inputs with the same output is impractical. They do not make identity impossible in a mathematical sense. This is why reports say that a match "supports" integrity rather than "proves" it absolutely.

Keep the integrity record separate from the item. Store the baseline in the case file, not only next to the image. If both are on the same disk, a single failure can destroy both. A separate copy of the manifest in a protected location is a simple safeguard.

## Lineage in practice

A reviewer reconstructs lineage by following identifiers. Each item begins with a parent identifier. Copies and derivatives add a suffix. The record for each derivative names the tool that produced it and the parent it came from. A tree emerges: original, image, working copy, and several extracted files. Each node has a hash baseline.

Lineage is not the same as integrity. A tree can be complete and still describe the wrong original. Integrity checks the bits along the branches. Authenticity checks the root. A sound case file supports both with different records.

Consider a case with three analysts. Each makes a working copy from the same image. Each working copy has its own identifier and hash. One analyst extracts browser data, another extracts event logs, and the third writes a timeline. The derived files must name their source copy. If a reviewer later questions a timeline entry, the path back to the image is clear. Without that path, the finding is an unsupported assertion.

Write blockers support the first step of lineage. A hardware write blocker (a device that allows reads but blocks writes) sits between the evidence device and the acquisition machine. A software write blocker applies a similar control through the operating system. The record should name which type was used. The blocker protects the source during acquisition; it does not validate that the source was the correct device.

## Worked case: the partially imaged disk

An examiner images a disk that reports a read error near the end of the media. The acquisition tool completes with a warning. The image hash is recorded. A reviewer later sees a report that says the image is a complete bit-for-bit copy.

The reviewer checks the tool log. The log records the read error and the number of sectors that could not be read. The reviewer writes a note stating that the image is incomplete and that the hash covers only the data that was captured. The report is revised. The finding that relied on the missing area is withdrawn or marked as unsupported.

A matching hash still supports integrity of the captured portion. It does not prove that the image is complete. Completeness is a separate claim supported by the tool log. This case shows why acquisition warnings must be preserved, not dismissed. A warning that is not recorded becomes invisible to a reviewer.

The examiner also records the alternative explanations for the read error. The medium may have a defect. The connection may have failed. The device may have remapped a bad sector. The report states that the cause is not determined. It does not claim physical damage without support.

## Review checklist for integrity claims

Read every integrity statement in a case file against the following questions.

1. Does the statement name the form of evidence? Original, image, working copy, derived evidence, and output are different. A claim about one does not transfer to another.
2. Does it name the algorithm and the scope? A hash of a file and a hash of a directory listing are different claims. Both must be labelled.
3. Does it state the time of comparison? Integrity is a claim about a period. Without the time, a reader cannot place the check in the chain.
4. Does it identify the baseline source? The baseline should lead back to a collection or acquisition record. A baseline with no source is only a number.
5. Does it avoid authenticity language? Words such as genuine, original, and untouched usually belong to source documentation, not to a hash statement.
6. Does it avoid collection language? A hash cannot show that the right device was selected. Check that the report does not imply otherwise.
7. Are acquisition warnings preserved? A read error, a live system change, or an encrypted volume limits what the image represents. These facts belong in the record.
8. Are derivatives linked? Every extracted file should name the working copy it came from and the tool that produced it. A chain of links supports a reviewer who questions a finding.
9. Are alternative explanations present? A mismatch may have several causes. A report should list them before choosing one.
10. Are originals still preserved? Examine the storage record to confirm that the original was not used as a working copy. This is the practical side of integrity.

## Distinguishing three reports

A case file often contains three different documents. The collection report describes what was taken and from where. The integrity verification report describes comparisons of hash values. The analytical report describes findings. A reader should be able to tell them apart from their opening paragraphs.

Confusion between these documents causes overclaiming. An analytical report that opens with "the image hash matched, so the evidence is authentic" has already made an unsupported step. The match belongs in the verification report. Authenticity belongs in the collection report with source evidence. Keep each document within its role.

When you write a summary that combines them, use short labelled sections. Write "Integrity" and list the verified comparisons. Write "Source" and list the photographs, serial checks, and transfer records. Write "Findings" and list the observations with their limits. This structure makes the boundary visible.

## Review questions

1. Explain the difference between integrity, authenticity, and correct collection in one sentence each.
2. Why can a perfect chain attach to the wrong item?
3. Name the five forms of evidence in a lineage and state what each hash covers.
4. What does a write blocker protect, and what does it not prove?
5. How should a report describe an incomplete image with a matching hash?

For the fifth question, a good answer states that the hash supports integrity of the captured portion. It does not prove that the image is complete. The tool log supplies the completeness claim.

## Common misconceptions

| Misconception | Correction |
|---|---|
| A hash proves authenticity | It compares bits; source checks establish authenticity. |
| A hash proves correct collection | Collection errors can occur before hashing. |
| A working copy can replace the original | The original is preserved; the copy is examined. |
| All hashes of a case are interchangeable | Each form needs its own baseline and scope. |
| A match means no one ever touched the item | It means the bits are unchanged since hashing. |

## Summary

Keep original evidence, images, working copies, derived evidence, and output separate. Record a hash baseline for each form and state its scope. Verify copies before analysis. A matching hash supports integrity after hashing. It does not prove authenticity or correct collection. Use source records, seals, and transfer logs for those claims, and write conclusions in tiers with alternative explanations.

## References

- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [NIST FIPS 202: SHA-3 Standard](https://csrc.nist.gov/pubs/fips/202/final) — NIST. August 2015. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST SP 800-107 Rev. 1: Recommendation for Applications Using Approved Hash Algorithms](https://csrc.nist.gov/pubs/sp/800/107/r1/final) — NIST. February 2012. Accessed 2026-11-27.
