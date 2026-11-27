---
title: "Evidence Records in OSINT"
aliases:
  - Evidence Records
  - OSINT Evidence Register
tags:
  - osint
  - reporting
  - evidence
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Records in OSINT

> [!info]+ Key idea
>
> An evidence record is a dated, identified note about one collected item. It preserves what was seen, how it was obtained, and proof that the saved copy has not changed. Five evidence classes keep facts, claims, findings, assessments, and assumptions apart.

This note explains how to build an evidence register for open-source work. It builds on [[Evidence-Preservation-OSINT]] and links to [[Source-Documentation-Reporting]] and [[Hashing-Collected-Files]]. Chain of custody practice is described in local forensics material using path text `09-Digital-Forensics/`. All examples here are synthetic or owned.

Evidence records are the bridge between collection and reporting. A report is only as strong as the records behind it.

## Fundamentals

### What counts as evidence in OSINT

In this vault, evidence means any collected item that a finding relies on. It can be a page, a screenshot, a DNS response, a log entry, a certificate record, an image, or a tool export. A personal memory of something seen last week is not evidence, because it cannot be checked.

A piece of material becomes evidence when you attach three things to it: an identifier, a time of observation, and a location or method. Without those, it is just a file.

### The five evidence classes

A careful report labels every statement with one of five classes. Learning these classes is the most important part of this note.

1. Observed fact. Something you directly saw or measured, recorded with source and time. Example: "The public resolver returned this address at this UTC time."
2. Source claim. A statement made by a source, attributed but not yet verified. Example: "The page states the service began in 2020."
3. Corroborated finding. A claim supported by two or more independent reliable sources. Example: "Two registries list the same organisation."
4. Analytical assessment. A reasoned judgment that interprets evidence, stated with confidence. Example: "The host is likely a legacy service."
5. Unverified assumption. A supposition with no supporting evidence. Example: "The owner probably intended this." This class must not appear as a finding.

The classes are ordered by strength. An observed fact is strong about what was seen but narrow about what it means. A source claim may be false. A corroborated finding is stronger. An assessment is honest about judgment. An assumption is a prompt for more work, not a conclusion.

> [!important]+ Never promote a class silently
>
> A source claim does not become a fact because it was copied into three notes. It becomes a corroborated finding only with independent support. An assessment does not become a fact because the analyst feels sure. Label and relabel explicitly, with a dated note explaining why.

### What an evidence record contains

A practical evidence record holds these fields.

- Evidence ID, such as EV-001.
- Source ID, pointing to a source record.
- Observed UTC, in a consistent format.
- Collector, the person or tool that obtained it.
- Method, such as passive query or direct observation.
- Tool and version, if a tool was used.
- Description of the exact value or content seen.
- Evidence class.
- File name and digest, if a file was saved.
- Corroboration, the ID of an independent supporting record.
- Handling note, such as who accessed it and under what rule.

The record is short. It is not the full content. The full content stays in a file that the record points to.

### A small example

You query public DNS for your lab domain and save the response. The evidence record says: EV-001, source SR-DNS-001, observed UTC with zone, collector research terminal, method passive query, tool `dig` with version, description "A record returned the lab address", evidence class observed fact, file `dns_answer.txt` with its digest, corroboration none yet. That record is complete for an observed fact. It does not claim ownership or intent.

## Technical Internals

### Chain of custody for OSINT

Chain of custody is the documented history of an item from collection to report. In digital forensics it is strict. In OSINT it can be lighter, but the idea is the same: you must show who handled the item and that it was not changed.

A simple OSINT chain has five events: observe, save, hash, store, and cite. Write each event with a UTC time. If another person opens the file, record that too. The goal is not bureaucracy. The goal is to answer a reviewer who asks whether the file in the report is the file that was collected. See path text `09-Digital-Forensics/` for deeper forensic handling, without duplicating that material here.

### Hashes as integrity seals

A hash is a short fixed-length value derived from file contents. SHA-256 is a common choice. The same file always produces the same value. A changed file produces a different value. Recording a hash at collection time lets you prove later that the file matches. See [[Hashing-Collected-Files]].

A hash proves integrity, not authenticity. It does not prove that the original source was honest. It only proves that your copy has not changed. Keep that limit in mind when you write a finding.

### Storage and access

Store evidence in an access-controlled folder with a clear naming rule. A useful pattern is a folder per investigation and a file name that includes the evidence ID and the UTC date. Keep originals read-only where possible. Keep derived files, such as parsed tables, in a separate subfolder and label them as derived.

Access control matters for privacy. An evidence file may contain personal data. Restrict who can read it and delete it on schedule. See [[Data-Retention-OSINT]] and [[Metadata-Leakage-OSINT]].

### The evidence flow

```mermaid
flowchart TD
  A["Observe item"] --> B["Assign evidence ID"]
  B --> C["Save original file"]
  C --> D["Compute digest"]
  D --> E["Write record with UTC"]
  E --> F["Classify evidence"]
  F --> G["Link source ID"]
  G --> H["Cite in finding"]
  H --> I["Store under retention rule"]
```

Each step has a purpose. The digest seals the file. The UTC time fixes the observation in time. The class prevents a claim from being read as a fact. The link to a source ID makes the claim checkable. The final storage step closes the loop.

## Verification and Analysis

### Verifying your own records

Before writing the report, run a short audit.

1. Does every finding cite at least one evidence ID?
2. Does every evidence ID have a source ID and an observed UTC?
3. Does every saved file still match its recorded digest?
4. Is every statement labelled with an evidence class?
5. Are all assumptions either removed or listed as open questions?

A failed check is cheap to fix at this stage. It is expensive after publication.

### Corroboration in the register

Corroboration is recorded as a link from one evidence record to another independent record. Write why the sources are independent. Two queries to the same provider are not independent. Two providers that license one dataset are not independent. A certificate log and a public DNS response usually are. See [[Corroboration-Reporting]].

When sources conflict, keep both records. Add a note describing the conflict and the likely reason, such as a difference in observation time. Do not delete the weaker record to simplify the story.

### Reliability and confidence in the record

A source record carries a reliability rating for a claim. An evidence record points to that source. A finding carries a confidence level built from source reliability, independence of corroboration, and the presence of reasonable alternatives. See [[Source-Reliability-Reporting]] and [[Confidence-Assessment]].

Keep these three ideas separate. Reliability describes a source. Corroboration describes support between sources. Confidence describes a conclusion. Mixing them produces phrases like "highly reliable conclusion", which are vague and hard to defend.

### An observed fact is still limited

An observed fact is strong about the act of observation. "The resolver returned this address" is true if you recorded it correctly. It does not prove the address is current, correct, or owned by the target. Add the limit to the record or the finding. A fact without its limit can mislead just as much as a claim.

## Practical Implementation

### Build an evidence register in Python

Objective: create a register of evidence records with hashes and export it to JSON and CSV.

Dependencies: Python 3.11 or newer, standard library only, no network access.

```python
from dataclasses import dataclass, asdict
from datetime import datetime, timezone
import hashlib
import json
from pathlib import Path
from io import StringIO
import csv

def sha256_file(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()

@dataclass
class Evidence:
    evidence_id: str
    source_id: str
    observed_utc: str
    collector: str
    method: str
    description: str
    evidence_class: str
    file_name: str = ""
    digest: str = ""

work = Path.home() / "osint-lab" / "evidence"
sample = work / "dns_answer.txt"
sample.write_text("synthetic dns answer for lab domain\n", encoding="utf-8")

record = Evidence(
    evidence_id="EV-001",
    source_id="SR-DNS-001",
    observed_utc=datetime(2026, 11, 27, 12, 5, tzinfo=timezone.utc).isoformat(),
    collector="research terminal",
    method="passive public DNS query",
    description="A record returned the lab address",
    evidence_class="observed fact",
    file_name=sample.name,
    digest=sha256_file(sample),
)

records = [record]
print(json.dumps([asdict(r) for r in records], indent=2, sort_keys=True))

buffer = StringIO()
writer = csv.DictWriter(buffer, fieldnames=list(asdict(record).keys()))
writer.writeheader()
for rec in records:
    writer.writerow(asdict(rec))
print(buffer.getvalue())
```

Key functions: `sha256_file` reads the file in chunks so large files do not exhaust memory, `iter` with a sentinel stops at end of file, and `asdict` converts the record for export. The sample file is synthetic and created locally, so no network access and no private data are involved.

Input: a locally created text file. Output: a JSON list, a CSV table, and a digest. Code validation for this example is NOT_TESTED in this environment.

Common errors: hashing a derived file instead of the original, and writing a naive timestamp. Limit: the register does not enforce access control. That is a storage concern, not a code concern.

### Verify a recorded digest later

Objective: confirm that a saved file still matches its record.

```python
stored = record.digest
current = sha256_file(sample)
print("MATCH" if stored == current else "CHANGED")
```

If the result is CHANGED, stop and investigate before using the file in a report. Do not silently update the digest, because that hides a modification. Record the discrepancy as an incident note.

## Advanced Practice

### Signed manifests

A stronger integrity control is a signed manifest. A manifest lists file names and digests, and a signature over the manifest proves who created it. The signature does not make the content true, but it proves that the list was not altered after signing. This is useful when evidence moves between people. Keep the signing key separate from the research identity and protect it. See path text `09-Digital-Forensics/` for forensic-grade handling.

### Append-only storage

An append-only store prevents silent edits. You can add a record but not change an old one. If an error is found, add a correction record that refers to the old one. This mirrors the dated revision idea in [[Investigation-Planning-Reporting]] and keeps the history visible.

### Multi-source evidence sets

Advanced investigations hold many evidence records for one finding. Use a table that shows which record supports which part of the claim. A claim with two independent records is stronger than a claim with ten copies of one record. A visual correlation diagram can help, but a simple table is often clearer. See [[Timeline-Creation-OSINT]] for ordering evidence in time.

### Automation limits

Scripts can hash files, export tables, and check digests. They cannot decide which record matters. Automated collection also changes the target of the record: an export is evidence of tool output, and the underlying provider remains the source. Name both in the record.

### Operational security and privacy

Evidence registers reveal what you collected. Store them with restricted access and use a research identity separate from personal accounts. Do not put original files in a shared cloud folder. Redact personal data when a record must be shared. See [[Investigator-OPSEC]] and [[Privacy-Protection-OSINT]].

### Enterprise self-audit

An organisation can keep an evidence register for its own public exposure review. Each saved page or response becomes a record with a digest. Over time, comparing digests shows what changed. This turns a one-off audit into a monitoring practice without touching another party's systems.

### A worked register audit before publication

A final audit turns the register into a quality check. The analyst opens the register and the draft report. They work through six passes.

Pass one checks coverage. Every finding in the report must cite at least one evidence ID. The analyst highlights each citation and looks it up. A citation that points nowhere is a broken chain. A finding with no citation is an assertion and is either supported by a new record or removed. See [[Findings-Writing]].

Pass two checks fields. Every evidence record needs an ID, a source ID, an observed UTC, a method, a class, and a digest where a file exists. A missing source ID is common when a record was written during collection and never linked. Fix it by finding the source record, not by guessing. See [[Source-Documentation-Reporting]].

Pass three checks digests. The analyst recomputes each digest and compares. A mismatch is an incident note, not a silent update. If the original cannot be restored, the finding that depends on it loses confidence. See [[Hashing-Collected-Files]].

Pass four checks classes. Each record should say whether it holds an observed fact or a source claim. A record that mixes them is split into two. A finding that promotes a claim to a fact is rewritten. Apply the class rules above and see [[Analytical-Assessments]].

Pass five checks corroboration links. Each link must name the second record and explain independence. A link with no explanation is downgraded. A link to a copied source is removed. See [[Corroboration-Reporting]].

Pass six checks privacy. Any personal data that the question does not need is redacted from shared derivatives. The original stays restricted. The retention date is present in the log. See [[Privacy-Protection-OSINT]] and [[Data-Retention-OSINT]].

The audit takes longer than writing the report. That is normal. It is cheaper than correcting a published claim. The analyst writes a short audit note with the date, the number of records checked, and the issues found. That note goes into the project folder. A reviewer can see that the audit happened. See [[Report-Writing]].

A second case shows why the audit matters. A report cites EV-007 for a claim about a certificate. During the audit, the analyst finds that EV-007 is a screenshot of a search result, not the log entry itself. The claim is still plausible, but the evidence is weaker than the report implies. The analyst adds the correct log record, lowers confidence, and writes a dated revision. The published report is more honest because of the audit. See [[Confidence-Assessment]].

These passes lead to a rule. A register is not finished when collection ends. It is finished when the report has been audited against it. Keep the register alive through publication. See [[Investigation-Planning-Reporting]].

### Final review of the evidence register

Before publication, audit the register against the report. Every finding needs a citation. Every citation needs a record. Every record needs a source link, a UTC time, a method, and a class. Every saved file needs a digest that still matches. Those five checks catch most failures.

Then check the weaker spots. A record with no corroboration link may be fine, but the reason should be visible. A record with a shared-origin link should not be counted as independent support. A record that mixes a fact and a claim should be split. A record that contains personal data should be redacted in any shared derivative.

Write a short audit note with the date, the count of records checked, and the issues found. Keep the note with the register. A reviewer can see that the audit happened and can judge the fixes. See [[Hashing-Collected-Files]] and [[Limitations-Reporting]].

## Common Mistakes

- Saving a file without recording when it was observed.
- Hashing a derived file and calling it the original.
- Writing a source claim as an observed fact.
- Deleting a conflicting record to simplify the report.
- Reporting an assumption because it felt obvious.
- Forgetting to link an evidence record to a source record.
- Leaving personal data in an evidence file that will be shared.
- Updating a digest after a file changes without noting the change.

## Key Takeaways

1. An evidence record holds an ID, source link, UTC time, method, class, and digest.
2. The five classes are observed fact, source claim, corroborated finding, analytical assessment, and unverified assumption.
3. A hash proves file integrity, not source honesty.
4. Keep originals and derived artifacts separate and label them.
5. Audit the register before writing the report so every finding has a traceable record.

## References

- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [RFC 3339 — Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [Python 3 documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [ExifTool](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
