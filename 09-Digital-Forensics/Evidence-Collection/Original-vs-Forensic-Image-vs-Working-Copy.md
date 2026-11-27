---
title: Original vs Forensic Image vs Working Copy
aliases:
  - Original Evidence, Forensic Image, Working Copy
  - Evidence Copies and Derivatives
tags:
  - digital-forensics
  - evidence-collection
  - integrity
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Collection Concepts and Workflows
---

# Original vs Forensic Image vs Working Copy

Digital forensics depends on a strict separation between the original evidence, the forensic image, the verified working copy, derived evidence, and analytical output. Confusing these levels is one of the most serious errors an examiner can make.

> [!info]+ Key idea
>
> Never examine the original. Create a verified forensic image, work from a separate copy, and label every derived file and report so its source is clear.

This note explains each level and the rules that connect them. It builds on [[Evidence-Integrity]], [[Forensic-Acquisition-Verification]], and [[Evidence-Preservation-Strategy]].

---

## Fundamentals

### The five levels

The levels form a chain:

1. Original evidence: the physical device or source as received. It is never modified.
2. Forensic image: an exact, verified copy of the original, created through a write blocker or supported export.
3. Verified working copy: a copy of the forensic image used for examination and analysis.
4. Derived evidence: files, databases, and artifacts extracted from the working copy.
5. Analytical output: timelines, reports, and findings written by the examiner.

Each level must carry an identifier and an integrity record. See [[Evidence-Collection-Documentation]].

### Why separation matters

Separation protects the original from accidental writes and repeated reads. It also makes the work repeatable. Another examiner can take a fresh copy from the forensic image and reproduce the analysis. If analysis had been done on the original, that would be impossible. [[Evidence-Contamination]] explains the risks of mixing levels.

### The core rule

The rule is simple: collect once, verify, copy, and analyze the copy. Keep the original and the forensic image in read-only storage. Use the working copy for every tool and experiment.

The following diagram shows the flow and the integrity checks between levels.

```mermaid
flowchart TD
  ORIG["Original evidence: never modified"] --> BLK["Write blocker or supported export"]
  BLK --> IMG["Forensic image: exact verified copy"]
  IMG --> H1["Hash source and image, compare"]
  H1 --> WC["Verified working copy for analysis"]
  WC --> DER["Derived evidence: extracted files and artifacts"]
  DER --> OUT["Analytical output: timelines and reports"]
  H1 --> STORE["Read-only evidence storage"]
  WC --> RECHECK["Re-verify hash after analysis"]
```

The diagram shows that the original feeds the image through a write blocker, the image is hashed and verified, and only then is a working copy created. Derived evidence and reports come from the working copy. Storage and re-verification protect the chain. A failure at any check stops the process until it is resolved.

### Terms defined

A bitstream image is a copy that includes every sector, including unallocated space. A logical copy contains selected files only. A working copy is not the original even if it looks identical. Derived evidence is not the same as a copy; it is the result of a transformation. [[Bitstream-Acquisition]] and [[Logical-Acquisition]] explain image types.

---

## Technical internals

### Original evidence

The original is the device or source as received. It may be a disk, a phone, a memory card, a cloud export, or a capture file. Rules for the original:

- Record its identifier, serial number, and condition.
- Do not connect it to a writable system.
- Use a write blocker for physical media.
- Hash it through the blocker where possible.
- Store it in a sealed, access-controlled location.

[[Evidence-Sealing]] describes physical sealing.

### Forensic image

A forensic image is an exact copy. For physical media it is usually a bitstream image. For network or cloud evidence it is the original capture or export file, preserved unchanged. Rules:

- Create it with a documented tool and version.
- Compute a hash of the source and of the image.
- Compare the hashes and record the result.
- Store the image read-only.
- Keep the image as the master copy; do not analyze it directly.

[[Forensic-Disk-Imaging]] and [[Disk-Image-Verification]] describe imaging formats and checks.

### Verified working copy

The working copy is made from the forensic image. It is the only copy that tools may modify. Rules:

- Copy from the image, not from the original.
- Verify the working copy hash against the image before use.
- Use a fresh copy for each major analysis path.
- Record which copy was used for each finding.

A working copy can be discarded and recreated. That is its purpose.

### Derived evidence

Derived evidence includes carved files, parsed databases, decoded logs, and extracted artifacts. It is not an exact copy, so a source-to-target hash comparison is not possible. Rules:

- Record the source file and its hash.
- Record the tool, version, and transformation.
- Hash the derived file itself.
- Label it clearly as derived.

[[File-Carving]] and [[Metadata-Extraction]] in the analysis domains describe derivation methods by path text.

### Analytical output

Reports, timelines, and findings are human-produced output. Rules:

- Cite the derived evidence and working copy used.
- Separate observation, interpretation, and assumption.
- Record uncertainty and alternatives.
- Do not present output as if it were original evidence.

---

## Forensic analysis

### Observable evidence

At each level the examiner observes different things. The original shows physical condition. The image shows byte content. The working copy shows tool behavior. Derived evidence shows extracted structures. Output shows conclusions. Keeping these observations separate prevents confusion.

### Artifacts at each level

Artifacts can be introduced at any level:

- Original: artifacts from prior handling before the case.
- Image: tool metadata or segmentation information.
- Working copy: changes made by analysis tools.
- Derived evidence: formatting added by parsers.
- Output: the examiner's own structure and wording.

Document which level an artifact came from. [[Evidence-Contamination]] covers how foreign data enters evidence.

### Supported and unsupported conclusions

From the image the examiner can state that it is byte-identical to the hashed source. From the working copy the examiner can describe tool results. From derived evidence the examiner can describe extracted records. A report must name its source level. Do not claim that a report is evidence in the same sense as the original.

### Alternative explanations

A derived file may reflect parser behavior rather than source content. A working-copy artifact may be created by the tool rather than the suspect. State these alternatives and test them by re-running on a fresh copy.

### Reliability and correlation

Reliability depends on verified hashes at each step and clear labels. Correlate identifiers across levels. [[Forensic-Acquisition-Verification]] explains verification, and [[Evidence-Collection-Documentation]] explains records.

---

## Practical implementation

The following commands are illustrative and were not executed. Validation status: `NOT_TESTED`.

### Imaging the original to a forensic image

```bash
# Create a raw forensic image of a protected source device.
dd if=/dev/sdb of=/evidence/CASE-20261127/IMG-001.raw bs=4M 2>/records/IMG-001.err
```

Purpose: produce an exact copy. Installation: GNU `dd`. Privileges: elevated rights. Expected output: an image file and an error log. Interpretation: an empty error log indicates a clean read. Limitation: `dd` does not verify; hashing must follow. Forensic relevance: the source must be behind a write blocker.

### Hashing source and image

```bash
# Hash both the source device and the image.
sha256sum /dev/sdb > /records/IMG-001.source.sha256
sha256sum /evidence/CASE-20261127/IMG-001.raw > /records/IMG-001.image.sha256
```

Purpose: create comparable integrity values. Expected output: two hexadecimal hashes. Interpretation: compare them; a match supports that the image is exact. Limitation: never fabricate these values.

### Creating a working copy

```bash
# Copy the forensic image into a working directory for analysis.
cp /evidence/CASE-20261127/IMG-001.raw /work/case-20261127/IMG-001-working.raw

# Verify the working copy against the image hash.
sha256sum -c /records/IMG-001.image.sha256
```

Purpose: create and verify a copy for analysis. Installation: GNU coreutils. Expected output: `OK` on verification. Interpretation: only after `OK` should tools be run on the working copy. Limitation: `cp` does not preserve all metadata by default; use appropriate options if metadata matters.

### Layer record excerpt

```yaml
case_id: "CASE-20261127"
original:
  id: "ORIG-001"
  hash: "illustrative-placeholder"
  status: "sealed, never mounted writable"
forensic_image:
  id: "IMG-001"
  hash: "illustrative-placeholder"
  verified_against: "ORIG-001"
  status: "verified, read-only"
working_copy:
  id: "WORK-001"
  hash: "illustrative-placeholder"
  verified_against: "IMG-001"
  status: "verified, in analysis area"
derived:
  - id: "DER-001"
    source: "WORK-001"
    tool: "illustrative parser"
output:
  - id: "REPORT-001"
    cites: ["DER-001", "WORK-001"]
```

---

## Advanced

### Automating layer tracking

```python
"""
Objective: check that every layer in a record has a verification link.
Dependencies: Python 3.11+ standard library.
Installation: none required.
Validation status: NOT_TESTED. Illustrative example.
"""
record = {
    "forensic_image": "ORIG-001",
    "working_copy": "IMG-001",
}
for layer, verified_against in record.items():
    state = "OK" if verified_against else "MISSING LINK"
    print(f"{layer}: {state} -> {verified_against}")
```

Limitations: this checks presence of a field, not the truth of a hash.

### Cloud and remote equivalents

In cloud collection the export is effectively the forensic image. There is no physical original to image. Its hash protects the export. A working copy is made from the export. See [[Cloud-Evidence-Collection]]. In remote collection, tool output is derived evidence with its own record. See [[Remote-Evidence-Collection]].

### Memory and network layers

A memory image cannot be hashed against a changing source; its hash protects the captured file, which becomes the forensic image. A packet capture file is both the original capture and the forensic image. The working copy is a duplicate used for analysis. See the `Memory-Forensics/Memory-Acquisition.md` note by path text and [[Network-Evidence-Acquisition]].

### Anti-forensic indicators

If a working copy is modified and then presented as an image, the record will show a hash mismatch. If derived evidence is labeled as original, the source chain will be missing. Check layers during review.

### Long-term preservation

Keep originals and images in stable storage with periodic hash checks. Working copies may be discarded after the case. Derived evidence and reports must be retained because they document the analysis. [[Evidence-Preservation-Strategy]] covers this.

---

## Summary

Keep five levels distinct: original evidence, forensic image, verified working copy, derived evidence, and analytical output. Never analyze the original. Verify the image, analyze a copy, and label every derivative and report with its source.

## Layer Handling in Everyday Practice

The five-level model is simple to state but easy to violate in a busy lab. This section gives conventions that keep the layers separate.

### Naming conventions

Use a distinct prefix for each layer: `ORIG-` for original evidence, `IMG-` for forensic images, `WORK-` for working copies, `DER-` for derived files, and `REPORT-` for output. Include the case identifier and a short description. The prefix tells an examiner at a glance whether a file may be modified. Never name a working copy with the image prefix. A confusing name is a common cause of mistakes. See [[Evidence-Identification]].

### Per-layer handling rules

For the original: record condition, seal it, and connect it only through a blocker. For the image: store it read-only, hash it, and never run tools that write to it. For the working copy: create it from the image, verify it, and use it freely for analysis. For derived evidence: record the source, tool, version, and transformation, and hash the output. For analytical output: cite the derived files and working copy used, and separate observation from interpretation. Each rule exists because the layers have different integrity meaning. A derived file cannot be compared hash-to-hash with its source, so its record must explain the transformation.

### A worked chain

A lab case receives a synthetic disk. The examiner labels it `ORIG-001`, records its condition, and connects it through a validated blocker. The hash is taken and the disk is imaged to `IMG-001`. The image hash matches the source hash. The image is stored read-only. A copy named `WORK-001` is made and its hash matches the image. An analysis tool extracts a file, named `DER-001`, with a record naming `WORK-001` as source and the tool version. A report `REPORT-001` cites `DER-001` and states the observation, interpretation, and assumption. Each name shows its place in the chain. A reviewer can follow the chain without asking the examiner what happened.

### Common failures

A tool is run on `IMG-001` instead of `WORK-001`, changing the image. A derived file is presented as if it were the original. A report cites no source, so its claims cannot be checked. A working copy is reused after a failed experiment, carrying artifacts into a second analysis. Two cases share a directory and files are mixed. Each failure has a control: prefix discipline, read-only storage, fresh copies, and complete records.

### Review checklist

Before closing a case, confirm that every original has a condition record and a hash, every image has a verified hash, every working copy has a verified link to its image, every derived file has a source and tool record, and every report cites its sources. Confirm that no tool wrote to an original or image. Confirm that the report separates what was observed from what was interpreted. A gap in the chain is stated in the report, not hidden.

### Limits of the model

The model describes handling, not truth. A verified image may still come from the wrong device. A derived file may reflect parser behavior rather than source content. A report may be well structured but wrong. The layers protect integrity and repeatability; they do not replace critical judgment. See [[Forensic-Acquisition-Verification]] and [[Acquisition-Errors]].

## Key Terms and Guided Review

### Glossary

Analytical output is a report, timeline, or finding produced by the examiner. It cites sources and states uncertainty.

Bitstream image is an exact sector-by-sector copy of a device. It includes unallocated space.

Derived evidence is a file produced by a transformation, such as a carved file or parsed database. It is not an exact copy.

Forensic image is the verified master copy of original evidence. It is stored read-only and never analyzed directly.

Identifier prefix is a label such as `ORIG-` or `IMG-` that shows the layer of an item. Prefixes prevent confusion.

Integrity record is the hash, algorithm, tool, version, and comparison result associated with an item.

Layer is one of the five categories: original, image, working copy, derived evidence, or analytical output.

Logical copy is a selection of files rather than a full bitstream image. It may omit deleted data.

Naming convention is a consistent pattern for identifiers and file names. It lets an examiner recognize a layer at a glance.

Original evidence is the item as received. It is never modified and is handled through a write blocker.

Read-only storage is storage that prevents changes to the files it holds. Originals and images belong there.

Repeatability is the ability of another examiner to reproduce the work. It depends on verified copies and good records.

Transformation is a process that produces derived evidence from a copy. Record the tool and version.

Verified working copy is a duplicate of the image whose hash matches. It is the only copy tools may modify.

Working image is another name for a working copy. Use one term consistently in a case.

### Guided review questions

Question one: why never analyze the original? Guidance: analysis can change data and destroys repeatability. A fresh copy cannot be made from a modified original.

Question two: what is the role of the forensic image? Guidance: it is the verified master copy. It supports repeatability because working copies can be recreated from it.

Question three: why can derived evidence not be hash-compared to its source? Guidance: it is the result of a transformation, so its bytes differ by design. Its record must name the source and tool.

Question four: what should a report cite? Guidance: the derived files and working copies used, with identifiers, so another examiner can follow the chain.

Question five: how do naming prefixes prevent errors? Guidance: they show whether an item may be modified. A file named `IMG-` should never be opened writable.

Question six: what does verification at each layer establish? Guidance: that the copy matches its parent at the time of comparison. It does not prove authenticity.

Question seven: what is the main limit of the model? Guidance: it protects integrity and repeatability but does not replace judgment about correctness or attribution.

## Extended Layer Handling Procedure

The procedure below expands the layer model into a sequence an examiner can follow from intake to report.

1. At intake, assign an identifier with the `ORIG-` prefix. Photograph the item and record its condition. Do not connect it to any system yet.

2. Decide the acquisition method from the evidence type and the case question. If physical media will be imaged, validate a write blocker for that interface. Record the validation result.

3. Hash the original through the protection method. Record the algorithm, value, tool, version, and UTC time. If no source hash is possible, state that explicitly and explain why.

4. Acquire the forensic image with a documented tool. Give it an `IMG-` identifier. Record the tool settings and any error output.

5. Compute the image hash. Compare it with the source hash when both exist. Mark the result verified or failed. A failure stops the workflow.

6. Store the image read-only in the evidence tier. Record the location and custodian. Do not run analysis tools on it.

7. Create a working copy with a `WORK-` identifier. Copy from the image, not from the original. Compute the working copy hash and compare it with the image hash.

8. Begin analysis on the working copy. Record each tool, version, and command in the examination history. If an experiment produces unexpected artifacts, discard that copy and make a fresh one from the image.

9. When a file is extracted or parsed, give it a `DER-` identifier. Record the source copy, the tool, the version, and the transformation. Hash the derived file. Do not compare its hash with the source bytes, because a transformation changes them by design.

10. Keep derived files in their own directory. Do not place them in the evidence tier. A derived file is not an exact copy and must not be mistaken for one.

11. Write findings with a `REPORT-` identifier. Cite the derived files and working copies used. For each significant statement, name the source item.

12. In the report, separate observation from interpretation. State what a file contained, what it may mean, and what remains uncertain. Do not blur the layers in the prose.

13. Re-verify the image hash after analysis. A change means the workflow was violated; investigate before reporting.

14. Review the chain with a second person. Ask whether every item has a parent item and a verification record. A derived file with no source, or a report with no cited item, is a broken chain.

15. At case close, preserve originals, images, derived files, and reports according to the retention rule. Working copies may usually be discarded because they can be recreated. See [[Evidence-Preservation-Strategy]].

The model is strict because the cost of confusion is high. An examiner who analyzes an original loses repeatability. An examiner who presents a derived file as original evidence overstates what the data shows. An examiner whose report cites no source cannot be checked. Prefixes, separate directories, hashes at each step, and explicit records are small habits that prevent these failures. They do not make the conclusions true, but they make the path from evidence to conclusion visible and open to challenge.

## References

- [NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Best Practices for Computer Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI Guidelines on Best Practice for Forensic Science Providers](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
