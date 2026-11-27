---
title: Evidence Authenticity
aliases:
  - Authenticity of Digital Evidence
  - Authentic Evidence
tags:
  - digital-forensics
  - fundamentals
  - evidence-quality
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Evidence Quality and Practice
difficulty: beginner
---

# Evidence Authenticity

> [!info]+ Key idea
>
> Evidence authenticity means an item is what it claims to be. A matching hash supports integrity but does not establish authenticity. Authenticity comes from provenance, source identification, and records that connect the item to its claimed origin.

An examiner can preserve a file perfectly and still be wrong about what the file is. Authenticity addresses that risk. It asks whether the evidence is genuinely what the report says it is: a disk image from the stated device, a log exported by the stated system, a message from the stated account. This note explains the difference between authenticity and integrity and shows how authenticity is supported in practice.

## 1. Fundamentals: Definition and Purpose

### 1.1 A working definition

Evidence authenticity is the quality of being genuine: the item comes from the source claimed and is of the type claimed. A forensic image is authentic if it truly came from the device named in the record. A log export is authentic if it was produced by the system named and not assembled by another process.

Authenticity is a claim about origin and identity. It is not a claim that the contents are accurate. A genuine log may record a wrong time. An authentic file may contain false information. Accuracy of content is a separate matter.

### 1.2 Why authenticity matters

A finding is only useful if it can be tied to a real source. If an examiner cannot show that an image came from the stated device, the finding floats free of the case. In legal settings, authenticity is often a formal requirement before evidence can be admitted. In operational settings, it prevents decisions based on mislabeled or fabricated data.

### 1.3 Authenticity versus integrity

The two qualities are frequently confused. Integrity asks whether data changed. Authenticity asks where data came from. A forged document can be copied without change, so it has integrity but not authenticity. A genuine document can be altered, so it may be authentic but lack integrity. Both are needed.

| Question | Quality involved | Typical support |
|---|---|---|
| Did the data change? | Integrity | Hash comparison |
| Did the data come from the claimed source? | Authenticity | Provenance records, device identifiers |
| Is the interpretation dependable? | Reliability | Method validation, correlation |
| Does the data relate to the question? | Relevance | Logical connection |
| Will a tribunal allow it? | Admissibility | Legal rules and handling records |

### 1.4 What supports authenticity

Authenticity is supported by records rather than by the bytes themselves. Useful records include the evidence identifier, device serial number, model, condition notes, collector, acquisition method, tool name and version, time and timezone, and the chain of transfers. Digital signatures and signed manifests can add strength when available.

> [!important]+ Hash boundary
>
> A hash proves that two data sets match. It cannot prove that either came from the device named in the report. Authenticity requires a record that links the data to the source.

### 1.5 An authenticity diagram

```mermaid
flowchart TD
  A["Claimed source"] --> B["Record identifiers and condition"]
  B --> C["Acquire with documented method"]
  C --> D["Hash image and record value"]
  D --> E["Log transfers and access"]
  E --> F["Source record linked to image record"]
  F --> G["Authenticity supported within stated limits"]
```

The final node uses the word supported. Authenticity is rarely absolute. It is a claim backed by a chain of records.

## 2. Technical Internals: Establishing Provenance

### 2.1 Device identity

Physical devices carry identifiers such as serial numbers and model names. Software components carry identifiers such as volume labels, globally unique identifiers, and file system serial values. A strong authenticity record captures both the physical identity and the logical identity where available.

Identifiers can be cloned or changed. A serial number is therefore supporting evidence, not proof. The examiner records it and states its limit.

### 2.2 Linking device to image

The link is made through records. The acquisition log names the device identifier and the resulting image file. The hash record names the image. The working copy record names the image from which it was derived. A reviewer can then follow the path from finding to image to device.

If any link is missing, authenticity weakens. An image with a hash but no device identifier cannot be tied to a source. A device record with no image name cannot be tied to data.

### 2.3 Application and service provenance

Application artifacts require a different approach. A browser history database is authentic if it was exported from the stated profile by a documented tool. The examiner records the application name, version, profile path, and export method. A parser that reads the wrong profile produces data that is genuine but not from the claimed source.

Cloud exports require the service name, account, request method, request time, and export contents. The provider's process is part of the provenance. The examiner cannot independently verify provider storage.

### 2.4 Signed records and timestamps

Some environments provide signed logs or timestamp tokens from a trusted authority. These add strength because an outsider cannot easily forge them. Their value depends on the trustworthiness of the signing system. The examiner records what was signed and by whom.

### 2.5 Authentication of the examiner's tools

Tool integrity contributes to authenticity. If a tool has been modified, its output may be wrong or fabricated. Validated tools with recorded versions and hashes of the tool binaries reduce this risk. In high-assurance work, the tool hash is recorded with the case.

## 3. Forensic Analysis: Authenticity in Reasoning

### 3.1 Observation, interpretation, assumption

- Observation. The acquisition record names device serial number X and image file Y with hash H.
- Interpretation. The record claims that image Y came from device X.
- Assumption. The claim is true.

The third statement requires the record to be trusted. Trust comes from the collector's procedure, the chain of custody, and independent checks. A hash alone does not close the gap.

### 3.2 Alternative explanations

An image may be mislabeled. A device identifier may be recorded from a different device. A log export may come from the wrong account. A parser may read a copied profile rather than the original. A provider export may omit records, making it authentic but incomplete. Each alternative is tested against records.

### 3.3 Authenticity and reliability

Reliability concerns whether a method or source produces consistent results. A source may be authentic and unreliable. A device may genuinely come from a case but have a broken clock. A log may be genuine but generated by a misconfigured service. The examiner keeps these judgments separate. See [[Evidence-Reliability]].

### 3.4 Authenticity limits

Authenticity is a supported claim, not a guarantee. A determined actor with access to records can forge them. Independent records, access control, and review reduce the risk. Reports should state the basis for authenticity and any gaps.

## 4. Practical Implementation: Documenting Authenticity

### 4.1 Objective

Create a synthetic provenance record that links a device, an image, and a working copy.

### 4.2 Dependencies

Python 3 standard library. Disposable working directory. No real evidence is used.

### 4.3 Code

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class Provenance:
    device_id: str
    serial: str
    image: str
    image_sha256: str
    collector: str
    acquired_utc: str
    tool: str
    tool_version: str


def render(record: Provenance) -> str:
    return (
        f"device={record.device_id}; serial={record.serial}\n"
        f"image={record.image}; sha256={record.image_sha256}\n"
        f"collector={record.collector}; acquired_utc={record.acquired_utc}\n"
        f"tool={record.tool}; version={record.tool_version}\n"
    )


if __name__ == "__main__":
    sample = Provenance(
        "DEV-SYN-001",
        "SN-SYN-0001",
        "case001.raw",
        "replace_with_real_digest",
        "lab-examiner",
        "2026-11-27T09:00:00+00:00",
        "synthetic-acquirer",
        "1.0",
    )
    print(render(sample))
```

Purpose. Show the fields that connect a source to an image.

Structure. A frozen dataclass holds the record. `render` produces four lines. Expected output. Four labeled lines. Interpretation. The record supports authenticity within the limits of the collector's procedure. Error handling. No user input. Limitations. Placeholder values must be replaced in real work. Evidence-integrity implications. Store this record separately from the image it describes.

Validation status: NOT_TESTED. Not executed in this writing environment.

### 4.4 Shell identity check

```bash
lsblk -o NAME,MODEL,SERIAL,SIZE
sha256sum case001.raw
```

Purpose. Record physical identifiers and the image digest.

Expected output. A device table and a digest line. Interpretation. Together they link a physical device identity to a data product. Limitations. `lsblk` does not prove that the device is the one named in the case; the collector's record does that.

## 5. Advanced: Authenticity in Difficult Settings

### 5.1 Cloud evidence

Cloud exports lack a local carrier. Authenticity rests on provider identity, account, request method, and time. A report should say that the examiner did not control the underlying storage. The export is authentic as a provider record, not as a copy of a disk.

### 5.2 Memory evidence

A memory image cannot be compared with a stable source because memory changes while it is read. Authenticity rests on tool version, capture window, and footprint records. The examiner states that the image represents system state during the capture window.

### 5.3 Encrypted evidence

An encrypted container may be authentic but unreadable. The examiner can attest to its origin and hash but not to its contents. Reports must not imply that content was verified.

### 5.4 Anti-forensic concerns

An actor may alter identifiers or records. Independent evidence, such as purchase records or centralized logs, can support authenticity. Review checks for inconsistencies between physical and digital identifiers.

## 6. Common Mistakes and Misconceptions

- Claiming that a hash proves authenticity.
- Recording the image hash but not the device identifier.
- Using a parser without recording the profile or account it read.
- Treating a provider export as equivalent to a seized disk.
- Assuming that a serial number proves ownership.
- Ignoring gaps in the chain of records.

## 7. Relationship to Other Notes

[[Evidence-Integrity]] covers change detection. [[Evidence-Reliability]], [[Evidence-Relevance]], and [[Evidence-Admissibility]] cover the other qualities. [[Forensic-Documentation]] and [[Digital-Evidence-Preservation]] provide the records that support authenticity. The chain of custody module treats identifiers and transfers in depth.

## 8. Summary

Authenticity means an item is what it claims to be. It is supported by provenance records that link a source to an image or export, not by hashes alone. Record device identifiers, tool versions, times, and transfers. Keep authenticity separate from integrity, reliability, relevance, and admissibility. State limits where the source cannot be independently verified.

## 9. Worked Scenario: Which Device Did It Come From

### 9.1 The question

A training case supplies an image and a report draft. The draft says the image came from a workstation with serial number SN-SYN-0102. The examiner is asked to check whether the records support that claim. The question is narrow and technical. The examiner does not decide any legal issue.

### 9.2 Records available

The examiner has the acquisition note, the device photograph description, the hash record, the transfer log, and the report draft. Each record is inspected for identifiers. The image file name appears in the acquisition note and the hash record. The serial number appears in the device photograph description and the acquisition note.

### 9.3 Observations

- The acquisition note names device SN-SYN-0102 and image E-SYN-020.raw.
- The hash record names E-SYN-020.raw with a SHA-256 value.
- The transfer log lists E-SYN-020.raw moving from the collector to the analysis machine.
- The report draft names the same device and image.
- No record states the volume serial or file system identifier of the source.

### 9.4 Interpretations

The records form a consistent chain from device to image. That supports the claim that the image came from the stated device, within the limits of the collector's procedure. The absence of a volume serial is a gap, because a second identifier would strengthen the link.

### 9.5 Assumptions

The examiner flags two assumptions. The collector recorded the correct serial number. No other device with the same image name was involved. Neither assumption is proven by the records. They are supported by the consistency of the chain.

### 9.6 Alternative explanations

The image may have been mislabeled at acquisition. The serial number may have been copied from a nearby device. The image name may have been reused in another case. The examiner checks the transfer log for duplicate names and finds none. The acquisition note is signed and dated. These checks reduce but do not eliminate the alternatives.

### 9.7 Testing the claim

The examiner opens the image read-only and reads any file system identifier available. The value is recorded as a second logical identifier. It does not prove origin by itself, but it adds a detail that can be compared with intake records. In this synthetic case the intake record does not contain that field, so the comparison cannot be made. The report states this gap.

### 9.8 Finding

The records support the claim that image E-SYN-020.raw came from device SN-SYN-0102. A matching hash confirms byte identity between recorded copies. The claim rests on provenance records, not on the hash. A second logical identifier was not available for comparison, and that limit is stated.

### 9.9 Lessons

Authenticity is a chain claim. Each record adds a link. A hash is one link and a strong one for integrity, but it cannot identify a source. Where independent identifiers exist, record them. Where they do not, say so.

## 10. Self-Check Questions

1. Why does a matching hash not establish authenticity?
2. Which records link a device to an image?
3. How does a parser reading the wrong profile affect authenticity?
4. What is the limit of a cloud export as evidence of origin?
5. Why should a report say that authenticity is supported rather than proven?

Answers. A hash compares bytes, not origins. Device identifiers, acquisition notes, transfer logs, and storage records form the link. A parser reading the wrong profile produces genuine data from the wrong source. A cloud export is authentic as a provider record, but the examiner cannot verify provider storage. Supported is accurate because the claim depends on records that could contain errors.

## 11. Further Discussion of Provenance

### 11.1 Layers of provenance

Provenance has layers. The first layer is the physical object: what device was handled, by whom, and under what conditions. The second layer is the acquisition: what tool created which image, with which hash. The third layer is the analysis: which working copy produced which extracted artifact. The fourth layer is the report: which identifier supports which finding. A reader should be able to move through these layers in either direction.

A weakness in any layer affects the ones above it. If the physical layer lacks a serial number, the acquisition layer can still name an internal evidence identifier, but the link to a real device is weaker. If the acquisition layer lacks a tool version, the analysis layer cannot be reproduced reliably. Provenance is therefore a chain of details rather than a single statement.

### 11.2 Independent identifiers

An independent identifier is a value recorded by a source other than the examiner. A device serial number from a purchase record is independent of the examiner's intake note. A cloud account identifier from a provider export is independent of the examiner's label. Independent identifiers strengthen authenticity because a single party could not have created all of them.

The examiner records which identifiers are independent and which were assigned during the case. An assigned identifier is still useful, but it does not prove origin. Confusing the two is a common error in reports.

### 11.3 When origin cannot be verified

Some sources cannot be independently verified. A provider export is the most common example. The examiner can describe the request and the received files, but cannot inspect the provider's storage. A memory image cannot be compared with a stable source because memory changes as it is read. In both cases the report should say that authenticity rests on the documented method rather than on an independent comparison.

This is not a reason to reject the evidence. It is a reason to state the basis of the claim precisely. A reader who knows the basis can decide how much weight to give it.

### 11.4 Authenticity and the chain of custody

The chain of custody is the main practical support for authenticity. It shows continuous control from collection to examination. Each transfer names the person, time, and purpose. A gap in the chain does not prove tampering, but it weakens the claim that the item is unchanged and correctly identified. The examiner records gaps honestly and does not fill them with assumptions.

### 11.5 Final self-check

1. What is the difference between an assigned identifier and an independent identifier?
2. Why can a hash not establish origin?
3. What should a report say when a provider export is the only source?
4. How does a gap in the chain affect authenticity?
5. Name two layers of provenance and the record that supports each.

Answers. An assigned identifier is created during the case; an independent one comes from another source. A hash compares bytes, not origins. A report should name the request method and state that provider storage was not controlled. A gap weakens the claim without proving tampering. Layers include physical handling, acquisition, analysis, and reporting, each with its own record.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [RFC 3227, Guidelines for Evidence Collection and Archiving](https://www.rfc-editor.org/rfc/rfc3227) — Internet Engineering Task Force. February 2002. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/feb2023) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
