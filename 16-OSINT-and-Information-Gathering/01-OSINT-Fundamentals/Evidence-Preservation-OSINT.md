---
title: Evidence Preservation OSINT
aliases:
  - Preserving OSINT Evidence
  - OSINT Evidence Handling
tags:
  - osint
  - fundamentals
  - evidence
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Preservation OSINT

> [!info]+ Key idea
>
> Preserve the original observation, record where and when it was seen, and compute a hash so later changes can be detected. A hash shows integrity, not truth.

This note explains how to keep OSINT material usable for review. The examples use synthetic files and a hash computed locally. No private data is collected.

## Fundamentals

### What preservation means

Preservation keeps an observation in a form that can be checked later. An observation may be a web page, a screenshot, a public document, a DNS answer, or a certificate record. It may be stored as a file, a note, or a record in a database.

Preservation has three goals.

1. Keep the original material unchanged.
2. Record the context: source, time, observer, and tool.
3. Make any later change visible.

A copied quote in a report is not preservation. The original page or a faithful capture of it must also be kept.

### Original versus working copy

Treat the stored original as read-only. Analysis happens on a working copy. If the working copy is edited, the original stays intact. This is the same rule used in digital forensics, adapted to public material. See path text `09-Digital-Forensics/` for the deeper evidence model.

### Hashes in plain language

A hash is a short fixed-length value computed from a file. The same file always produces the same hash. A change of one byte produces a different hash. SHA-256 is a widely used hash function.

A hash proves that two copies of a file are identical. It does not prove that the file is authentic, that the source was honest, or that the observation was correctly recorded. Those judgments need source records and analysis.

### Chain of custody

A chain of custody is a timeline of who handled an item and what they did. For OSINT, keep it simple: who observed, who stored, who copied, who analysed, and when. Each transfer should be a line in a log.

A short chain is better than a long one. Store the original once and work from copies whenever possible.

### Observation context

Every preserved item needs context.

- Source URL or query.
- Observation time with a time zone.
- Observer name or identifier.
- Tool and version used.
- Source's own publication date, if present.
- Scope reference or authorisation note.

Without these fields, a file is hard to interpret later.

## Technical Internals

### Hashing mechanics

A hash function takes bytes as input and returns a fixed-length string. SHA-256 returns 256 bits, usually shown as 64 hexadecimal characters. The input can be any file. The output is stable across platforms when the bytes are identical.

Compute the hash at the moment of storage. Store it with the file name, the size in bytes, and the observation time. Recompute later to confirm that the file did not change.

### Preservation flow

```mermaid
flowchart TD
  O["Observe public source"] --> C["Capture original bytes"]
  C --> H["Compute SHA-256 and file size"]
  H --> R["Write source record"]
  R --> S["Store original read-only"]
  S --> W["Make working copy for analysis"]
  W --> L["Log every transfer"]
```

The diagram separates original and working copy. Most mistakes happen when analysis edits the only copy. Keep the original read-only and the hash makes that rule checkable.

### What to capture

- A full page capture, not just the visible text, when terms allow it.
- A screenshot with the URL and time visible, when a full capture is not permitted.
- The raw response body for a public interface response.
- The exact query string used.
- A copy of a public document with its file name preserved.
- A note of any redirect chain.

Capture choices depend on terms of use. If storage is not permitted, record the URL, time, and a short quote instead. Do not bypass access controls to capture more.

### Screenshots and time

A screenshot is a picture of a rendering, not the source itself. Fonts, scripts, and personalisation can change what appears. Record the browser, the time, and the URL visible in the image. A screenshot supports a claim about what was displayed at that moment. It does not prove that the underlying data was correct.

### Time zones

Use UTC in records. If a source shows local time, record both the local string and the UTC conversion. A timestamp without a zone is ambiguous and weakens the chain.

## Verification and Analysis

### Integrity checks

Compare the stored hash with a freshly computed hash. If they match, the file is unchanged since storage. If they differ, mark the item as altered and investigate. Do not silently replace the original with the changed file.

### Authenticity limits

A matching hash says nothing about where the file came from. A forged document has a perfectly stable hash. Authenticity comes from source reliability and corroboration, not from the hash.

### Context drift

A page can change after capture. A report should say "as observed on this date" so the reader does not assume current truth. Archived copies have their own capture dates, which are also part of the context.

### Verification of records

Check that every finding points to a preserved item or a source record. Check that every preserved item has a hash and an observation time. Check that working copies are not labelled as originals. These three checks catch most preservation errors.

## Practical Implementation

### Hashing a synthetic file in Python

Objective: create a small text file from synthetic data, compute its SHA-256 hash, and verify it later.

Dependencies: Python 3.11 or newer, standard library only. No network access. The file contains no personal data.

```python
from pathlib import Path
import hashlib
from datetime import datetime, timezone

path = Path("synthetic_observation.txt")
path.write_text(
    "Synthetic observation: lab name observed in public DNS\n",
    encoding="utf-8",
)

def sha256_of(file_path: Path) -> str:
    digest = hashlib.sha256()
    with file_path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()

record = {
    "file": str(path),
    "bytes": path.stat().st_size,
    "sha256": sha256_of(path),
    "observed_utc": datetime.now(timezone.utc).isoformat(),
    "source": "synthetic lab record",
}

print(record)
print("integrity:", record["sha256"] == sha256_of(path))
```

Key functions: `sha256_of` reads the file in chunks, so large files do not need to fit in memory. `iter` with a sentinel stops at the end of the file. `path.stat().st_size` records the byte count. The final comparison re-computes the hash and checks integrity.

Expected output: a dictionary with file name, size, hash, time, and source, followed by `integrity: True`. The exact hash depends on the bytes written and must come from a real run; do not invent it. Code validation is NOT_TESTED here.

Common errors: writing the file with a different encoding on another platform changes the bytes and the hash. Record the encoding. Limits: the hash does not verify the source or the truth of the text.

### Hashing files from the shell

Objective: compute a hash for a stored capture without Python.

Dependencies: `sha256sum` on Linux, `shasum -a 256` on macOS, or `Get-FileHash` on Windows.

```bash
sha256sum synthetic_observation.txt
```

PowerShell equivalent:

```powershell
Get-FileHash -Algorithm SHA256 -Path .\synthetic_observation.txt | Format-List
```

Both print a hexadecimal hash. Record the tool and command in the chain of custody. Expected output format varies slightly by platform, so paste the real output into the record rather than retyping it.

### Source record with hashed evidence

Objective: link a source record to a preserved file.

```json
{
  "source_id": "SR-007",
  "url": "https://osint-lab.example/status",
  "observed_utc": "2026-11-27T11:00:00Z",
  "observer": "lab-student",
  "tool": "browser profile research-01",
  "evidence_file": "synthetic_observation.txt",
  "evidence_bytes": 58,
  "evidence_sha256": "<paste real hash from a run>",
  "claim": "Synthetic lab status page was reachable",
  "scope_reference": "owned lab domain"
}
```

Explain the fields: `evidence_sha256` must contain a real value from an actual run. The placeholder shown here is not a hash and must never be copied into a report as one. `scope_reference` records why collection was allowed.

## Advanced Practice

### Automation limits

Automation can compute hashes and write records, but it cannot decide what is worth preserving. Preserving everything creates storage problems and privacy risk. Define a preservation rule in the plan: for example, preserve all primary-source captures and only source records for secondary material.

### Write-once storage

Where available, store originals in write-once media or a storage bucket with object lock. This prevents accidental overwrites. Record the retention period and the deletion rule. Do not keep material longer than the plan allows.

### OPSEC and privacy

Preserved pages can contain tracking identifiers, session values, or personal data. Review captures before storing them. If personal data appears, exclude the item or redact the working copy while keeping a note that redaction happened. Keep storage access limited to the authorised team.

### Enterprise self-audit

An organisation can preserve its own public pages at defined intervals. Comparing hashes over time shows when content changed without relying on memory. This is a useful defensive practice and stays inside owned systems.

### Research findings

Forensic research consistently shows that hash verification detects accidental change but not deliberate substitution with a matching file. Integrity and authenticity are separate properties. Reports should say "hash matched at verification" rather than "file proven genuine".

## Common Mistakes

- Editing the only copy of a capture.
- Recording a timestamp without a time zone.
- Treating a hash as proof of truth.
- Pasting an invented hash into a report.
- Storing personal data that the requirement does not need.
- Keeping material with no deletion rule.

## Key Takeaways

1. Preserve originals read-only and analyse working copies.
2. Record source, time, observer, tool, and scope with every item.
3. Compute SHA-256 at storage and verify it later.
4. A hash proves integrity, not authenticity.
5. Never report an invented hash or output.

## Preserving a Synthetic Capture End to End

This section follows one invented capture from observation to deletion. It uses no live source. The purpose is to show where each preservation decision happens.

### Step one: decide whether storage is allowed

Before capturing anything, check the source terms. If storage of a full page is not allowed, record the URL, the observation time, and a short quote instead. Write the decision in the plan. A capture obtained against terms is not good evidence, even if it is technically accurate.

For this lab, the capture is a synthetic text file created locally, so storage is allowed.

### Step two: capture original bytes

Write the exact bytes to a read-only file. Do not retype the text. Do not convert line endings. Do not change encoding. Use a descriptive name such as `synthetic_status_capture.txt`. The name should not contain a personal identifier.

### Step three: compute the hash and size

Compute SHA-256 and the byte count immediately. Store both with the file. These values describe the bytes at the moment of capture. If the file changes later, the hash changes.

| Field | Example |
|---|---|
| file | `synthetic_status_capture.txt` |
| bytes | value from a real run |
| sha256 | value from a real run |
| observed_utc | `2026-11-27T11:00:00+00:00` |
| observer | `lab-student` |
| tool | local editor |

### Step four: write the source record

Link the capture to a source record. The record carries the URL or query, the source type, the exact claim, the scope reference, and the file name with its hash. Do not paste a guessed hash. If the hash was not computed, leave the field empty and mark the item incomplete.

### Step five: make a working copy

Copy the original to a working file. Analyse the copy. If you redact personal data, redact the copy and keep a note that redaction happened. Never edit the original to remove something you dislike.

### Step six: log transfers

Write one line for every transfer: who copied, from where, to where, and when. A short chain is fine. A missing line is harder to explain later. Keep the log in the project folder.

### Step seven: verify before reporting

Recompute the hash of the original. Compare it with the stored value. If they match, write "integrity checked". If they differ, mark the item altered and stop using it as the basis for a finding. Do not replace the original with a newer copy silently.

### Step eight: set deletion and verify it

Set a deletion date in the retention log. When the date arrives, delete the original, the working copy, and any temporary files. Keep the source record if the schedule allows, with a note that the capture was removed. Write the deletion confirmation only after the action.

### What the chain proves

The chain shows that the file stayed unchanged between capture and verification. It does not show that the source was honest. It does not show that the observation was interpreted correctly. Authenticity comes from source reliability and corroboration; integrity comes from the hash. Keep both judgments in the report.

## Questions Beginners Ask

Can I hash a screenshot? Yes. Hash the image file exactly as stored. The hash covers the pixels and embedded metadata, not the truth of what the image shows.

Why store the byte count? It is a quick second check. A size change often explains a hash change.

What if I cannot store the page? Record the URL, the time, the tool, and a short quote. Mark the item as quote-only. A hash is not possible without stored bytes.

Does a hash prove I saw the page first? No. It proves consistency of the stored bytes. The observation time and observer field carry the claim about who saw it.

Should I redact the original? No. Redact a working copy and note the change. The original is the reference.

What if a working copy is edited many times? Use versioned names and keep the original untouched. Do not let the final edited copy become the only record.

Can I report a hash I computed in my head? No. Hashes must come from a real run. Never invent one.

## Practice Exercises

1. Create a synthetic text file, compute its hash from a real run, and write a source record that links to it.
2. Make a working copy, change one word, and compute both hashes. Explain why the values differ.
3. Write a chain-of-custody log with four lines for one item and a deletion note with a future date.

Do not capture any live page for these exercises.

## Three Preservation Scenarios

These scenarios are invented. Each one ends with a different preservation decision.

A public page with clear terms allows full capture. The researcher stores the original bytes, computes a hash, writes a source record, and makes a working copy. The chain has four lines: observe, store, hash, copy. Analysis touches only the working copy. Verification later re-computes the hash. This is the ideal case.

A public page allows reading but not storing a full copy. The researcher records the URL, the observation time, the exact short quote, the observer, and the tool. There is no file, so there is no file hash. The source record itself is hashed as text. The limitation line says "quote only; full capture not permitted". A reviewer can still check the claim by visiting the URL, though the page may have changed.

A source returns a file that contains personal data in a footer. The requirement concerns a technical value in the body. The researcher does not store the file. A short quote of the technical value is recorded, and an exclusion note identifies the personal fields without copying them. The limitation says "personal fields excluded". This protects privacy while preserving the useful observation.

### What to Do When Terms Change

A service may change its terms after material was stored. Review the stored set against the new terms. If storage is no longer allowed, delete the stored files and keep only source records with quotes where those are still permitted. Log the change and the deletion with a date. Do not keep material that the current terms prohibit.

### Preserving Derived Material

A derived artefact is something produced from a source, such as a translated passage, a cropped image, or a normalised list. Keep it, but label it as derived and link it to the original source record. Do not present a derived artefact as a capture. A hash of a derived file shows that it did not change after creation; it does not show that the derivation was correct.

Write one line about how the derivation was made. "Case folded and trailing dot removed" or "translated by the researcher". That line is part of the evidence, because a reviewer needs to know what transformation happened between source and finding.

## Preservation in Short Tasks

A short task still needs a short preservation record. Write the source reference, the observation time, the observer, and one line about whether a file was stored. If a hash was computed, include it. Four lines are enough. A task that lasts ten minutes can still be reviewed months later.

Do not preserve more than the task needs. Extra captures add storage and privacy risk. The rule is not to keep everything; it is to keep enough that a finding can be checked and to delete the rest on schedule.

## Closing Note

Preservation is a small set of habits repeated every session. Record the source and time, hash what you store, keep the original read-only, and delete on schedule. Four habits are enough for a student lab and scale well to larger work.

## References

- [Python 3 documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — pathlib](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST FIPS 180-4 — Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-86 — Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [ExifTool](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
