---
title: Source Documentation
aliases:
  - OSINT Source Records
  - Source Logging
tags:
  - osint
  - process
  - evidence
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Source Documentation

> [!info]+ Key idea
>
> A source record is the smallest unit of evidence: what was seen, where, when, by whom, with which tool, and under what scope. Record it at the moment of observation.

This note defines a source record schema and shows how to create, serialise, and hash records in Python. All examples are synthetic and use an owned documentation domain.

## Fundamentals

### Why source records matter

Findings change as analysis develops. The underlying observations should not. A source record freezes what was seen at a point in time. Later reasoning can be reviewed against it.

Without source records, a report relies on memory. That is fragile. A reader cannot tell whether a claim came from an authoritative record or from a copied page seen days ago.

### Minimum fields

A useful source record has eight fields.

1. Source identifier, such as `SR-001`.
2. Source URL or exact query.
3. Source type, such as public DNS or certificate log.
4. Observation time in UTC.
5. Observer identifier.
6. Tool and version.
7. Exact claim or observed value.
8. Scope reference.

Add optional fields when an item is stored: evidence file name, byte size, SHA-256 hash, and source publication date.

### Field rules

- Use a stable identifier; never reuse it for another item.
- Store time in UTC with an explicit offset.
- Quote the observed value exactly. Normalisation belongs in a separate field.
- Record the tool version when available, because output formats change.
- Record why collection was allowed.

### Source records and findings

A source record is not a finding. It holds an observation. Many findings use several records. Keep the two objects separate so that interpretation can change without changing evidence.

### Manual versus automated records

Manual notes are flexible but easy to forget. Automated records are consistent but can hide provenance. A good workflow uses a script to create the record at collection time, then a human review step to check the fields.

## Technical Internals

### Record lifecycle

```mermaid
flowchart TD
  O["Observe source"] --> C["Create record with source id"]
  C --> H{"File stored"}
  H -->|Yes| A["Add hash and byte size"]
  H -->|No| R["Keep url and quote"]
  A --> V["Validate required fields"]
  R --> V
  V --> L["Link record to findings"]
```

The hash branch applies only when a file is stored. Even without a file, the record must carry the URL or query and an exact quote.

### Serialisation

JSON is a common storage format. Use sorted keys so the same record produces the same text. That makes hashing stable. Store one record per line or one record per file, depending on the tooling. Keep the format consistent across a project.

### Hash of a record

A record hash is computed from its serialised text. It detects later edits to the record. It is different from a file hash, which detects changes to a stored capture. Keep both when both exist.

### Exact quote versus normalised value

Store the exact observed string in `claim`. If analysis normalises it, store the normalised value in a separate field such as `normalised_value`. This preserves the original and makes the transformation visible. See [[Data-Correlation]].

### Tool provenance

Record the tool name and version. A tool may merge sources or present a cached value. Knowing the tool helps a reviewer judge what the record really represents. If the tool hides the original source, add a step that returns to it.

## Verification and Analysis

### Validating records

Check each record before it enters analysis.

1. Is the identifier unique?
2. Is the URL or query exact?
3. Is the time in UTC with an offset?
4. Is the claim quoted exactly?
5. Is the scope reference present?
6. If a file is stored, does the hash match?

A record that fails a check stays in the collection area with a flag. Do not quietly fix it later.

### Provenance review

Ask whether the source is original or a copy. Record the upstream if known. Two records with the same upstream do not provide independent corroboration. This field becomes important during [[Information-Verification]].

### Handling corrections

If a record contains a mistake, keep the old version and add a corrected record with a new identifier. Write the reason. Overwriting destroys the history that reviewers need.

### Privacy check

Source records must not contain personal data outside the allowed field list. If a page returns personal details, quote only the technical value and log an exclusion. See [[Privacy-Protection-OSINT]].

## Practical Implementation

### A source record in Python

Objective: define a source record, validate required fields, serialise it, and hash it.

Dependencies: Python 3.11 or newer, standard library only. No network access. All values are synthetic.

```python
from dataclasses import dataclass, asdict
from datetime import datetime, timezone
import hashlib
import json

REQUIRED = (
    "source_id", "url", "source_type", "observed_utc",
    "observer", "tool", "claim", "scope_reference",
)

@dataclass(frozen=True)
class SourceRecord:
    source_id: str
    url: str
    source_type: str
    observed_utc: str
    observer: str
    tool: str
    claim: str
    scope_reference: str
    upstream: str = "unknown"
    normalised_value: str = ""

    def validate(self) -> list[str]:
        values = asdict(self)
        return [field for field in REQUIRED if not values[field]]

    def to_json(self) -> str:
        return json.dumps(asdict(self), sort_keys=True, ensure_ascii=False)

    def record_hash(self) -> str:
        return hashlib.sha256(self.to_json().encode("utf-8")).hexdigest()

record = SourceRecord(
    source_id="SR-010",
    url="https://osint-lab.example/status",
    source_type="public website",
    observed_utc=datetime(2026, 11, 27, 12, 0, tzinfo=timezone.utc).isoformat(),
    observer="lab-student",
    tool="research-01 browser profile",
    claim="Synthetic status page was reachable",
    scope_reference="owned lab domain",
    upstream="original",
)

print("missing:", record.validate())
print(record.to_json())
print("hash:", record.record_hash())
```

Key functions: `validate` returns missing field names instead of raising, so a reviewer sees all gaps. `to_json` uses sorted keys for stable output. `record_hash` hashes the serialised text so edits to any field change the value.

Expected output: `missing: []`, one JSON line, and a 64-character hash. The hash must come from a real run; never type a guessed value into a report. Code validation is NOT_TESTED here.

Common errors: using naive datetime values without a time zone. Limits: the record hash covers the record text only. It does not verify the source or a stored file.

### Hashing a stored capture

Objective: link a downloaded synthetic capture to its record with a file hash.

```python
from pathlib import Path
import hashlib

path = Path("synthetic_status_capture.txt")
data = path.read_bytes()

def file_sha256(file_path: Path) -> str:
    digest = hashlib.sha256()
    with file_path.open("rb") as handle:
        for block in iter(lambda: handle.read(65536), b""):
            digest.update(block)
    return digest.hexdigest()

print("bytes:", len(data))
print("sha256:", file_sha256(path))
```

Key functions: `read_bytes` loads the file exactly. `file_sha256` streams the file in blocks so large captures work. Print the real values and paste them into the record.

Expected output: a byte count and a real hash. Code validation is NOT_TESTED. Common error: hashing a re-encoded copy instead of the original file.

### A record in JSON form

```json
{
  "source_id": "SR-010",
  "url": "https://osint-lab.example/status",
  "source_type": "public website",
  "observed_utc": "2026-11-27T12:00:00+00:00",
  "observer": "lab-student",
  "tool": "research-01 browser profile",
  "claim": "Synthetic status page was reachable",
  "scope_reference": "owned lab domain",
  "upstream": "original",
  "evidence_file": "synthetic_status_capture.txt",
  "evidence_sha256": "<paste real hash from a run>"
}
```

Explain the fields: `upstream` supports independence checks. `evidence_file` links the record to a stored item. The placeholder hash is not a real value and must be replaced by output from an actual run.

## Advanced Practice

### Record stores

Small projects use a JSON Lines file. Larger projects use a database with a unique constraint on `source_id`. In both cases, keep records append-only. Corrections add new records; they do not overwrite old ones.

### Automation limits

A script can create records and check fields. It cannot tell whether a quote is exact or whether a source is original. A short human review after collection catches these errors.

### OPSEC and privacy

Records may contain tool names and observer identifiers. Use a research identifier, not a personal name. Do not store personal data from the source. Limit access to the record store and delete it at the retention date.

### Enterprise self-audit

An organisation can record public observations about its own domain on a schedule. Stable record IDs and hashes show what changed between runs. This turns source documentation into a measurement tool.

### Research findings

Reproducibility research across fields shows that stored raw observations and precise provenance are the strongest defence against later error. In OSINT, the source record plays that role. It is small, but it carries the whole chain.

## Common Mistakes

- Writing records from memory after the session.
- Reusing a source identifier.
- Storing naive timestamps.
- Omitting the scope reference.
- Inventing a hash value.
- Overwriting a record instead of adding a correction.

## Key Takeaways

1. Record eight minimum fields at the moment of observation.
2. Keep exact quotes separate from normalised values.
3. Use stable identifiers and UTC timestamps.
4. Hash both the record and any stored file.
5. Never invent hashes or output.

## Recording a Complete Session

This section records a synthetic session with three observations. Each record follows the eight-field schema. No live source is used.

### Observation one: certificate record

The researcher checks a certificate log for the lab domain. The log returns one synthetic name. The record is written immediately.

| Field | Value |
|---|---|
| source_id | `SR-020` |
| url | certificate log query for `osint-lab.example` |
| source_type | public certificate record |
| observed_utc | `2026-11-27T09:30:00+00:00` |
| observer | `lab-student` |
| tool | research browser profile |
| claim | one synthetic lab name was listed in a certificate |
| scope_reference | owned lab domain |

### Observation two: DNS answer

The researcher asks a public resolver for the same name. It returns one address from a documentation range.

| Field | Value |
|---|---|
| source_id | `SR-021` |
| url | public resolver query for the lab name |
| source_type | public DNS answer |
| observed_utc | `2026-11-27T09:45:00+00:00` |
| observer | `lab-student` |
| tool | research browser profile |
| claim | the name mapped to one documentation address |
| scope_reference | owned lab domain |

Both records carry the exact observed value in a real session. Only the summary is shown here.

### Observation three: cached answer

The researcher reads a cached view of the same DNS answer. It repeats the same address. The record gets identifier `SR-022` and an upstream value that marks it as related to `SR-021`. Two records with one upstream do not make two independent sources. That field is the only difference between a correct and an incorrect corroboration claim.

### Adding the optional fields

A capture is stored for the first observation. Add three fields: `evidence_file`, `evidence_bytes`, and `evidence_sha256`. Compute the hash from the real file and paste the real value. Leave the fields empty when no file is stored; do not fill them with a placeholder.

Add `source_publication_date` when the source carries its own date. A certificate has a validity date; an archive snapshot has a capture date. Keep those separate from `observed_utc`.

### Normalisation

The certificate name ended with a trailing dot and the DNS name did not. The raw strings stay in `claim`. Add `normalised_value` with both values folded to the same form. Write the rule in a note: "trailing dot removed; case folded." A reader can then reproduce the link.

### Validation before analysis

Run three checks on each record.

1. The identifier is unique and unused elsewhere.
2. All eight required fields have content.
3. The time has an explicit UTC offset.

A record that fails stays flagged. Do not repair it from memory. If the observation cannot be repeated, mark the record incomplete and exclude it from findings.

### Serialisation and hashing

Write all records to a JSON Lines file, one object per line. Use sorted keys so the text is stable. Compute a file hash at the end of the session and store it in an index. If a record is corrected later, add a new record with a new identifier and note the correction. Do not overwrite the old line.

### Linking to findings

A finding lists the source identifiers it uses. In this session, a finding might cite `SR-020` and `SR-021` for publication and mapping. It must not cite `SR-022` as an independent second source. The record set makes that error visible before the report is written.

## Questions Beginners Ask

Should I record failed lookups? Yes. A failed lookup is an observation. Record the query, the time, and the result. It prevents a later claim that the source was never checked.

Can two records share an identifier? No. Identifiers are unique for the whole project, not per source type.

Why keep a raw value and a normalised value? Because the raw value is the evidence and the normalised value is a transformation. Reviewers need both.

What if I forget a field? Add a correction record with a new identifier. Do not edit the original silently.

Do I need a hash for every record? No. Hash the record file as a whole and hash stored captures individually. A record without a file has no file hash.

Who is the observer? The person who saw the source. Use a research identifier, not a personal name.

Can I use free text for the claim? Keep it short and exact. Long notes belong in a separate memo linked by identifier.

## Practice Exercises

1. Write three source records for invented observations. Include all eight fields.
2. Add upstream, normalised value, and evidence fields to one record, with invented but clearly synthetic values.
3. Write a finding that cites two records and explain why a third record cannot count as independent support.

Invent all values. Do not collect live data.

## Common Record Errors and Their Fixes

This section describes five errors found in student source records. Each fix is one line.

The missing time. A record has a URL and a claim but no observation time. Fix: add the time with an explicit UTC offset. If the session time is unknown, write the date range and mark precision as low. Never leave the field blank.

The collapsed quote. A record writes a tidy summary instead of the exact value. Fix: put the exact string in the claim field and move the summary to a note. A reviewer needs the original wording to check a match.

The reused identifier. Two different observations share one source ID. Fix: keep the first record and give the second a new ID with a note. Identifiers are never recycled.

The hidden upstream. A directory record does not say that it imports registry data. Fix: add the upstream field and mark it as related to the registry. This changes corroboration results.

The invented hash. A record contains a hash that was typed rather than computed. Fix: remove it, compute a real hash from the real run, and paste the value. If the file no longer exists, state that the hash cannot be produced.

### A Short Record Audit

Before analysis, audit five records from the set. Check the eight required fields, the exact quote, the UTC offset, the upstream value, and any hash. Write a one-line verdict per record. If all five pass, the rest are likely fine. If two fail, audit the whole set.

The audit is not a test of truth. It is a test of form. A record can be perfectly formed and still describe a false claim. That is why verification is a separate stage. But a badly formed record cannot support verification at all, so the audit comes first.

### Records as a Teaching Artefact

Source records are the clearest evidence that a student did the work. A report can be written from memory, but a set of timestamped records with stable identifiers cannot. For that reason, keep the records even when the report is short. They show the path from observation to conclusion and make a reviewer's job quick.

## Records and Reviewers

A reviewer usually asks three things. Where did this come from? When was it seen? What exactly was observed? A good source record answers all three in the first three lines. Everything else supports those answers.

Write records for the reviewer you will have in six months, not for yourself today. Abbreviations that are obvious now may be unclear later. Use full source type names. Write UTC with an offset. Keep the claim short and exact.

Do not store a record you cannot explain. If the exact query was not written down, the record cannot be repeated. If the observer field says "someone", the record cannot be attributed. Mark it incomplete and create a better record on the next observation.

Records are cheap to create and expensive to reconstruct. That asymmetry is the whole reason for documenting at the moment of collection.

## Closing Note

A source record is the smallest promise a report makes. It says where an observation came from and when it was seen. Keep that promise exact. Eight fields, written at the moment of collection, are enough to support a careful finding.

Store records in the order they were created. A simple append-only file gives a natural history and makes later corrections visible. Sorting or rewriting the file destroys that history even when every field is still present.

Write the record before you move to the next source. Delaying even one observation creates gaps that are hard to fill later.

Keep the scope reference on every record, even when the task seems obvious at the time.

## References

- [Python 3 documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — json](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST FIPS 180-4 — Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-86 — Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
