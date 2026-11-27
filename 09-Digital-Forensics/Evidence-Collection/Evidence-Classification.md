---
title: Evidence Classification
aliases:
  - Evidence Class Model
  - Evidence State Classification
  - Evidence Handling Classes
tags:
  - digital-forensics
  - evidence-collection
  - integrity
  - concept
type: concept
category: Collection Concepts and Workflows
status: reviewed
created: 2026-11-27
updated: 2026-11-27
difficulty: beginner-to-intermediate
---

# Evidence Classification

> [!info]+ Key idea
>
> Every item in a case has a class that states what it is and what may be done to it. Original evidence, forensic image, verified working copy, derived evidence, analytical output, and investigative conclusion carry different integrity meaning. Assign the class explicitly, record each state change, and never let an item silently move into a stronger class.

The five-level handling model is explained in [[Original-vs-Forensic-Image-vs-Working-Copy]]. This note does not repeat that model. It treats classification as a living state: an item receives a class at intake, changes state through guarded transitions, carries a label that shows its class at a glance, and may end as an investigative conclusion that is not evidence at all. The rules around those states are the subject here. See [[Evidence-Integrity]] and [[Forensic-Soundness]] for the principles behind them.

---

## 1. Fundamentals

### What classification means

Classification is the act of assigning an item to a defined category and recording that assignment. The category determines the handling rules: whether the item may be opened for writing, whether a hash comparison is meaningful, what a passing comparison proves, and how the item must be cited in a report.

Classification is not the same as naming. A file name such as `image.raw` suggests a forensic image, but only the record can show whether the item was acquired with a documented tool, hashed, and verified. The record is authoritative. A label that contradicts the record is a problem to resolve, not a detail to ignore. See [[Evidence-Identification]] and [[Evidence-Labeling]].

### The six classes

| Class | What it is | May be modified | Hash comparison with parent | Why the rules differ |
|---|---|---|---|---|
| Original evidence | The item as received | Never | Source hash taken through protection | It is the baseline; any change destroys repeatability |
| Forensic image | Verified exact copy of the original | Never | Compared to original; should match | It is the master copy from which fresh working copies come |
| Verified working copy | Copy of the image used for examination | Yes, by tools | Compared to image; should match before and after work | It is disposable; repeatability comes from recreating it |
| Derived evidence | Result of a transformation, such as a carved file | Only to create further derivatives | Not byte-to-byte with source | Its bytes differ by design; the transformation must be recorded |
| Analytical output | Timeline, report, or table written by the examiner | Yes, as work product | Hashed as an object, not compared to source | It is human or tool output, not a copy of evidence |
| Investigative conclusion | An analyst statement about what the evidence supports | Revised through review | No parent hash comparison | It is interpretation, not an evidence item |

The first five classes describe data objects. The sixth describes a statement. It is included in the classification model because conclusions often travel with evidence files and can be mistaken for evidence if they are not labelled. A conclusion must cite the output and derived evidence behind it. It must never be relabelled as a forensic image or presented as if it were collected data. See [[Forensic-Reporting]] and [[Scientific-Method-in-Digital-Investigations]].

### Why different handling rules

The classes differ in three properties. The first is mutability: an original must stay unchanged, while a working copy exists to be changed by tools. The second is comparison meaning: a hash match is meaningful between an image and its source or copy, but not between a derived file and its parent, because a transformation changes bytes by design. The third is provenance strength: an image can be tied to a source through acquisition records, while a conclusion is tied to evidence through citations and reasoning.

A single rule cannot cover all three properties. If an examiner applied working-copy rules to an original, repeatability would be lost. If they applied image hash rules to a derived file, every derived file would appear to fail. If they treated a conclusion as evidence, an opinion would acquire the authority of collected data. Classification exists to prevent those errors.

### Terms defined at first use

- Class: the category assigned to an item, which fixes its handling rules.
- State: the current status of an item within its class, such as verified, in use, quarantined, or archived.
- Transition: a guarded change from one state or class to another.
- Parent: the item from which a new item was created.
- Provenance: the recorded chain of parents, tools, and actions that produced an item.
- Label: visible marking on an item or container that states its identifier and class.
- Prefix: a short code in an identifier that shows the class, such as `IMG-` for a forensic image.
- Quarantine: a state that stops use of an item until a failure is resolved.
- Working copy: a verified duplicate of an image used for examination.

### A simple example

A synthetic disk arrives in a laboratory. It is labelled `ORIG-001` and sealed. It is imaged through a validated write blocker into `IMG-001`, and the source and image digests match. A copy named `WORK-001` is made from the image and verified. A parser extracts a file into `DER-001` with a record naming the source, tool, and version. A timeline is written as `OUT-001`. A finding is written as `CONC-001`, citing `DER-001`, `WORK-001`, and `OUT-001`. Each prefix tells an examiner what the item is and what may be done to it.

---

## 2. Technical internals

### The classification record

An item's class lives in a record, not only in a folder name. The record should carry enough fields for another examiner to reconstruct the state. Use YAML or a case management system with equivalent fields.

```yaml
case_id: "CASE-20261127"
item:
  id: "IMG-001"
  class: "forensic_image"
  parent: "ORIG-001"
  state: "verified_read_only"
  algorithm: "SHA-256"
  hash: "placeholder-record-the-real-value"
  tool: "illustrative imaging tool"
  tool_version: "recorded-from-installed-system"
  captured_utc: "2026-11-27T09:15:00Z"
  custodian: "recorded-name"
  storage_location: "read-only evidence tier"
  verification_status: "pass"
  access_restrictions: "read-only"
```

The identifier is stable for the life of the case. The state changes as the item moves through handling. The parent field fixes provenance. The hash is never invented; the placeholder above shows position only. Include a timezone with every time value. See [[Evidence-Collection-Documentation]] and [[Chain-of-Custody-Documentation]].

### Identifier prefixes

Prefixes make class visible without opening a record. Use one scheme throughout a case.

| Prefix | Class | Default access |
|---|---|---|
| `ORIG-` | Original evidence | No connection to writable systems |
| `IMG-` | Forensic image | Read-only storage |
| `WORK-` | Verified working copy | Analysis area; disposable |
| `DER-` | Derived evidence | Derived area; recorded transformation |
| `OUT-` | Analytical output | Output area; work product |
| `CONC-` | Investigative conclusion | Report area; citation-based |
| `HOLD-` | Quarantined item | No use until resolved |

A prefix is a convention, not a control by itself. It must be backed by storage permissions and records. A file named `IMG-` that sits on a writable analysis share is still at risk. See [[Evidence-Access-Control]] and [[Evidence-Storage]].

### State variables

Each item carries several independent state variables. Confusing them is a common source of error.

- Class state: original, image, working copy, derived, output, or conclusion.
- Verification state: unverified, verified, failed, or not applicable.
- Access state: sealed, read-only, in-use, or archived.
- Location state: evidence tier, analysis area, output area, or report area.
- Custody state: with named custodian, in transfer, or returned.

A working copy can be verified while it is in use. A forensic image can be read-only while it is in transfer. A derived file has no parent hash comparison, so its verification state refers to its own recorded hash and transformation, not to a match with its source. Report the variables separately.

### State diagram

The diagram shows the normal path and two failure exits. Transitions are guarded: an item moves only when the stated condition is met and recorded.

```mermaid
stateDiagram-v2
  state "Original evidence received" as ORIG
  state "Forensic image created" as IMG
  state "Verified working copy" as WORK
  state "Derived evidence" as DER
  state "Analytical output" as OUT
  state "Investigative conclusion" as CONC
  state "Quarantined or failed" as HOLD

  ORIG --> IMG : acquisition verified
  IMG --> WORK : hash match recorded
  WORK --> DER : transformation recorded
  DER --> OUT : finding written
  OUT --> CONC : conclusion reviewed
  IMG --> HOLD : verification failure
  WORK --> HOLD : unexplained change
  HOLD --> IMG : failure resolved and reacquired
```

The path from original to conclusion is one-way in practice. A working copy cannot become a forensic image, because it lacks the verified acquisition step. A derived file cannot become a working copy, because its bytes were transformed. A conclusion cannot become derived evidence, because no tool produced it from a copy. Quarantine is the only path that can return an item to an earlier state, and only after the failure is resolved and a new verification is recorded.

### Transition guards

| Transition | Required condition | Record to keep |
|---|---|---|
| Original to image | Write blocker used; acquisition tool documented; hashes compared | Tool, version, settings, source and image digests |
| Image to working copy | Copy made from image; digest matches image | Copy command, digest, time, base directory |
| Working copy to derived | Transformation defined; tool and version known | Source item, tool, version, output digest |
| Derived to output | Finding written with citations | Derived identifiers, author, date |
| Output to conclusion | Review completed; alternatives documented | Reviewer, reasoning, limitations |
| Any item to quarantine | Failure detected and not yet explained | Failure description and time |

A transition without its guard is a classification error. If a derived file appears without a source record, the chain is broken. If a working copy appears without a hash match, it is not verified and must not be described as verified in a report.

### Reclassification

Reclassification is allowed when new information changes what an item is. Examples include discovering that a file labelled as an image was copied without a write blocker, or that a file labelled as derived is actually an exact duplicate. Reclassification must be recorded with the reason, the old class, the new class, and the authorising person. Never silently overwrite the old class. The history is part of the case record. See [[Chain-of-Custody-Failures]] and [[Evidence-Handling-Errors]].

### Why conclusions are a separate class

A conclusion is produced by reasoning, not by acquisition or parsing. It can be revised when new evidence arrives. It has no parent hash because there are no parent bytes. It must cite the output, derived evidence, and working copies behind it, and it must separate observation from interpretation. Treating a conclusion as evidence would give an opinion the authority of collected data and would hide the reasoning that can be challenged. See [[Forensic-Hypothesis-Development]] and [[Evidence-Reliability]].

---

## 3. Forensic analysis

### Observation, interpretation, and assumption by class

At each class the examiner observes different things. The original shows physical condition. The image shows byte content. The working copy shows how tools behave. Derived evidence shows extracted structures. Analytical output shows what the examiner recorded. A conclusion states what the evidence supports. Mixing these observations produces claims that cannot be checked.

An observation at one class does not become an observation at another. A parser result on a working copy is an observation about the working copy. It becomes evidence about the source only after the working copy is verified against the image and the image against the original. Each link in that chain must be present in the record. See [[Forensic-Examination-vs-Analysis]].

### Artifact creation and class drift

Artefacts can be introduced at any class. An original can carry marks from handling before the case. An image can carry tool metadata or segmentation information. A working copy can carry changes made by analysis. A derived file can carry formatting added by a parser. A conclusion carries the examiner's wording. Class drift happens when an artefact from one class is described as belonging to another. A tool report stored in the evidence tier is a common example. Record the class of every artefact at creation. See [[Evidence-Contamination]].

### Supported and unsupported conclusions

From an image, an examiner can state that it was byte-identical to the hashed source at the time of comparison. From a working copy, the examiner can describe tool results. From a derived file, the examiner can describe extracted records. From a conclusion, the examiner can state what the cited evidence supports and what remains uncertain.

An examiner cannot state that a verified image proves correct collection. A hash match is a sameness check, not proof of authenticity. An examiner cannot state that a derived file is an exact copy of its source. An examiner cannot state that a conclusion is independent evidence. See [[Evidence-Authenticity]] and [[Limitations-of-Digital-Forensics]].

### Reliability and limitations

- A prefix is only a convention; storage controls must enforce it.
- A hash comparison says nothing about how a copy was collected.
- A derived file cannot be hash-compared with its source.
- State variables are independent; one can be valid while another is not.
- Reclassification history must survive case close.
- A conclusion can be well structured and still wrong.
- The model protects integrity and repeatability, not truth.

### Correlation

Correlate identifiers across classes. Every derived file must name a working copy. Every output must name derived files. Every conclusion must name output and derived evidence. A reviewer follows those links to test a finding. If a link is missing, the finding is weaker than it appears. Use [[Evidence-Examination-Records]] and [[Digital-Evidence-Audit-Trails]] for the record structure. See [[Evidence-Classification]] links in [[Event-Correlation]] for the reasoning step.

### Alternative explanations

A derived file may reflect parser behaviour rather than source content. A working-copy artefact may be created by a tool rather than by the subject. A hash mismatch may result from a different base directory rather than a real change. A mislabelled item may result from a naming mistake rather than deliberate misconduct. State alternatives and test them by re-running on a fresh copy or by checking the record. See [[Acquisition-Errors]].

---

## 4. Practical implementation

### Classification workflow

The workflow below turns the state model into a repeatable sequence. It applies to physical media, images, and file-based evidence such as captures and exports.

```mermaid
flowchart TD
  A["Receive item"] --> B["Assign identifier and class"]
  B --> C["Record condition and state"]
  C --> D["Acquire through documented method"]
  D --> E{"Verify parent and child"}
  E -->|No| F["Quarantine and resolve"]
  E -->|Yes| G["Advance to next class"]
  G --> H["Record transition and custodian"]
  H --> I["Repeat until conclusion"]
  I --> J["Review citations and alternatives"]
```

The decision point is verification. A failed check stops the item from advancing. Quarantine prevents accidental use while the failure is investigated. Every successful advance produces a transition record, not just a new file name.

### Step-by-step procedure

1. At intake, assign `ORIG-` and record condition, serial number, and time with timezone. Photograph physical items. Do not connect them to writable systems.
2. Choose an acquisition method and validate any write blocker. Hash the original through the protection method where possible.
3. Create `IMG-` from the original with a documented tool. Compare source and image digests. Mark the image verified or quarantine it.
4. Store the image read-only. Never run analysis tools on it.
5. Create `WORK-` from the image. Verify the copy digest against the image before use.
6. Run tools on the working copy. Record each tool, version, and command in the examination history.
7. Give each extracted or parsed file a `DER-` identifier. Record source, tool, version, and transformation. Hash the derived file.
8. Write findings as `OUT-`, citing derived files and working copies. Keep output in a separate directory.
9. Write conclusions as `CONC-`, separating observation, interpretation, and assumption.
10. Re-verify the image digest after analysis. Investigate any difference before reporting.
11. Review the chain with a second person. Check that every item has a parent or an explicit reason for having none.
12. At case close, apply the retention rule to each class. Working copies may usually be discarded because they can be recreated.

### Hashing across classes

The commands below are illustrative and were not executed during preparation of this note. Validation status: NOT_TESTED.

```bash
sha256sum /dev/sdb > /records/ORIG-001.source.sha256
sha256sum /evidence/CASE-20261127/IMG-001.raw > /records/IMG-001.image.sha256
cp /evidence/CASE-20261127/IMG-001.raw /work/case-20261127/WORK-001.raw
sha256sum -c /records/IMG-001.image.sha256
```

The first two commands record source and image digests. Compare them before advancing the image. The third creates a working copy from the image, not from the original. The fourth verifies a manifest; run it from the correct base directory so that paths resolve. See [[Hash-Utilities]] for check-mode options and [[Forensic-Acquisition-Verification]] for acquisition checks.

### Derived evidence record

```yaml
item:
  id: "DER-001"
  class: "derived_evidence"
  parent: "WORK-001"
  transformation: "filesystem artefact extraction"
  tool: "illustrative parser"
  tool_version: "recorded-from-installed-system"
  output_hash: "placeholder-record-the-real-value"
  created_utc: "2026-11-27T11:40:00Z"
  note: "not byte-identical to parent by design"
```

The record states that no parent hash comparison is expected. That sentence prevents a reviewer from treating a normal transformation as a failed verification.

### Common classification errors

| Error | Effect | Correction |
|---|---|---|
| Analysis run on an image | Master copy changed; repeatability lost | Use a fresh image and a working copy |
| Working copy described as verified without a check | Overstated integrity claim | Record the digest comparison |
| Derived file compared hash-to-hash with source | False failure | Record the transformation instead |
| Output stored in evidence tier | Class confusion | Keep a separate output directory |
| Conclusion written without citations | Uncheckable finding | Cite output and derived identifiers |
| Prefix changed without a record | Broken provenance | Record reclassification with reason |

### Validation procedure

Before case close, confirm that every original has a condition record and a digest, every image has a verified comparison, every working copy has a link to its image, every derived file has a source and tool record, every output cites derived files, and every conclusion cites its sources. Confirm that no tool wrote to an original or image. State any gap in the report rather than hiding it. See [[Chain-of-Custody-Failures]] for the consequence of gaps.

---

## 5. Advanced techniques

### Automating state checks

A small script can check that every item has the required link for its class. The objective is to detect missing parents, not to verify hash truth. Dependencies are Python 3.11 or later and the standard library. Validation status: NOT_TESTED.

```python
REQUIRED_PARENT = {
    "original": None,
    "forensic_image": "original",
    "working_copy": "forensic_image",
    "derived": "working_copy",
    "output": "derived",
    "conclusion": "output",
}

items = [
    ("ORIG-001", "original", None),
    ("IMG-001", "forensic_image", "ORIG-001"),
    ("WORK-001", "working_copy", "IMG-001"),
    ("DER-001", "derived", None),
]

for item_id, item_class, parent in items:
    needed = REQUIRED_PARENT[item_class]
    if needed is None:
        result = "no parent required"
    elif parent:
        result = "parent present"
    else:
        result = "MISSING PARENT"
    print(f"{item_id} {item_class}: {result}")
```

The script prints the state of each link. In the illustrative list, `DER-001` is flagged because a derived item must name a working copy. It checks presence only; it cannot confirm that the named parent exists or that a hash was verified. Extend it with identifier lookups and hash checks in a real case. Keep the checker output as analytical output with its own hash.

### Cloud and remote equivalents

In cloud collection, the export often plays the role of the forensic image because there is no physical original to image. Its digest protects the exported file. A working copy is made from the export. Remote tool output is derived evidence with its own record. State in the classification record that no physical original existed; otherwise a reviewer may assume a missing acquisition step. See [[Cloud-Evidence-Collection]] and [[Remote-Evidence-Collection]].

### Memory and network layers

A memory image cannot be hashed against a changing source. Its digest protects the captured file, which becomes the forensic image. A packet capture file may be both the original capture and the forensic image. State that dual role explicitly in the record. Working copies are duplicates used for analysis. See [[Memory-Acquisition]] and [[Network-Evidence-Acquisition]].

### Anti-forensic indicators

If a working copy is modified and then presented as an image, the record will show a missing or failed verification. If derived evidence is labelled as original, the parent chain will be absent. If a conclusion is filed among evidence files without a prefix, a reviewer may mistake it for collected data. Check classes during review, not only at intake. See [[Anti-Forensic-Concepts]].

### Conclusion review

A conclusion should be reviewed against three questions. What evidence is cited? What alternatives were considered? What remains uncertain? A conclusion that cites one derived file and no independent source is weak. A conclusion that states certainty about a person's action without account evidence overstates the material. Record the reviewer and the date. If new evidence arrives, issue a revised conclusion rather than editing the old one silently. See [[Forensic-Hypothesis-Development]] and [[Forensic-Reporting]].

### Retention by class

Retention rules differ by class. Originals and images are kept according to the case retention policy because they support repeatability. Derived evidence and outputs are kept because they document the analysis. Working copies are usually disposable because they can be recreated. Conclusions are retained as part of the report. Record the retention decision per item so that disposal is deliberate. See [[Evidence-Preservation-Strategy]] and [[Evidence-Return-and-Disposal]].

### Reporting rule

Name the class of every item cited in a finding. Write the observation from the class that supports it. Write the interpretation separately. Write the assumption separately. A reviewer should be able to see whether a statement rests on an image hash, a working-copy tool result, a derived record, or an analyst judgement. That visibility is the practical value of classification. See [[Forensic-Documentation]].

## Related notes

- [[Original-vs-Forensic-Image-vs-Working-Copy]] — the five-level handling model in detail.
- [[Evidence-Integrity]], [[Forensic-Acquisition-Verification]] — verification at each boundary.
- [[Evidence-Labeling]], [[Evidence-Identification]] — labels and identifiers.
- [[Hash-Utilities]], [[Hash-Verification]] — digests and custody records.
- [[Evidence-Classification]] links to [[Forensic-Reporting]], [[Evidence-Reliability]], and [[Evidence-Authenticity]] for reporting limits.
- [[Evidence-Contamination]], [[Chain-of-Custody-Failures]] — failure modes.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [SWGDE Best Practices for Computer Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI Guidelines on Best Practice for Forensic Science Providers](https://enfsi.eu/) — European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) — Digital Forensics Research Workshop. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
- [NIST FIPS 180-4, Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) — NIST. Accessed 2026-11-27.
