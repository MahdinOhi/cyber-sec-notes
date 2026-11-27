---
title: Multi-Source Corroboration Lab
aliases:
  - Corroboration Exercise
tags:
  - osint
  - lab
  - verification
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Multi-Source Corroboration Lab

> [!info]+ Key idea
>
> In this lab you decide whether synthetic records from several source types really corroborate one claim. You will count upstream sources, not pages, and write a confidence rating with a limit.

## Objective

Use three synthetic source records to test a claim about an owned lab domain. Decide whether the records are independent, write a correlation table, assign a confidence level, and hash the record set.

By the end of the lab you will be able to:

1. Distinguish a copy from an independent source.
2. Use an upstream identifier to test independence.
3. Build a small correlation table with dates.
4. Apply the confidence rules from [[Confidence-Levels]].
5. Hash a local record file and link it to a source record.

## Difficulty

Intermediate. The lab builds on [[Data-Correlation]], [[Information-Verification]] and [[Source-Documentation]].

## Prerequisites

- Python 3.11 or newer.
- Basic JSON and UTC timestamps.
- A text editor or Obsidian.
- Understanding of the four-level reliability scale and the three-level confidence scale.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Corroboration check and hashing |
| Text editor | Writing source records |
| Local files only | Storing synthetic data |

No live search, DNS, or certificate tool is needed. Do not contact any domain for this lab.

## Environment Setup

Create a folder named `research-01`. Add a file named `records.json` with three synthetic records. Use the documentation domain `osint-lab.example` and the observation date 2026-11-27.

Use this record shape:

```json
{
  "source_id": "SR-001",
  "upstream": "cert-log",
  "source_type": "certificate record",
  "observed_utc": "2026-11-27T09:30:00+00:00",
  "claim": "A synthetic lab name was published",
  "reliability": "high"
}
```

Create three records with upstream values `cert-log`, `dns`, and `dns-cache`. The third record is a cached view of the second. This is the trap the lab is designed to reveal.

> [!warning]+ No live collection
>
> Do not open the domain, resolve it, or search for it online. All three records are invented. The lab tests reasoning, not access.

## Scope and Authorization

In scope: creating synthetic records, classifying upstreams, running a local Python check, writing a correlation table, hashing a local file, and deleting the folder.

Out of scope: live queries, active requests, accounts, credentials, private documents, and any information about private individuals. Use `lab-student` as the observer and never invent a real person's details.

## Procedure

1. Create the three records in `records.json`. Keep the exact claim wording the same for all three.
2. Write down the upstream identifier for each record. Note that `dns` and `dns-cache` may describe the same data.
3. Apply the corroboration rule by hand. Count distinct upstreams, not pages.
4. Compare the observation times. All three are on the same day, so time compatibility passes.
5. Build a correlation table with columns for source ID, upstream, source type, time, link strength, and note.
6. Mark the cached record as related rather than independent.
7. Assign confidence. Two distinct upstreams support the claim, but one of the three records is a cache. Decide whether the support is still independent and write the reason.
8. Write one alternative explanation. Example: a cached answer that originally came from the certificate publication.
9. Write a limitation. Example: publication does not prove current service operation.
10. Compute a SHA-256 hash of `records.json` and record it with the observer and time.
11. Run the Python check and compare it with your hand decision.

```mermaid
flowchart TD
  A["Record one cert log"] --> C["Normalise claim"]
  B["Record two DNS"] --> C
  D["Record three DNS cache"] --> C
  C --> U{"Distinct upstreams"}
  U -->|Two or more| X["Corroborated with limits"]
  U -->|One| Y["Verified with limits only"]
  X --> Z["Confidence and limitation"]
  Y --> Z
```

The diagram shows the key step. Records two and three look like two sources but share an upstream family in this exercise. Read the upstream field before counting.

## Commands and Code

### Corroboration check

Save as `corroborate.py`.

```python
import json
from pathlib import Path
from dataclasses import dataclass

@dataclass(frozen=True)
class Record:
    source_id: str
    upstream: str
    source_type: str
    observed_utc: str
    claim: str
    reliability: str

    def supports(self, claim: str) -> bool:
        return self.claim.strip().lower() == claim.strip().lower()

records = [
    Record(**item) for item in json.loads(Path("records.json").read_text(encoding="utf-8"))
]

CLAIM = "A synthetic lab name was published"
supporting = [r for r in records if r.supports(CLAIM)]
upstreams = {r.upstream for r in supporting}
reliable = [r for r in supporting if r.reliability in {"high", "moderate"}]

if len(supporting) < 2:
    result = "no support"
elif len(upstreams) >= 2 and len(reliable) >= 2:
    result = "corroborated"
else:
    result = "verified with limits"

print("supporting records:", len(supporting))
print("distinct upstreams:", sorted(upstreams))
print("result:", result)
```

Run:

```bash
python corroborate.py
```

### Hashing the record set

```python
import hashlib
from pathlib import Path

digest = hashlib.sha256(Path("records.json").read_bytes()).hexdigest()
print("sha256:", digest)
```

Key functions: `supports` compares normalised claim text. The upstream set removes duplicate sources. The reliability filter stops weak records from counting. The hash function reads exact bytes.

## Expected Output

A plausible run prints:

```text
supporting records: 3
distinct upstreams: ['cert-log', 'dns', 'dns-cache']
result: corroborated
```

The script treats `dns` and `dns-cache` as distinct labels. Your hand review should catch that they may share an upstream, which is why the written conclusion says "corroborated with limits" or "verified with limits" depending on your judgment. The hash line contains a real value from your run. All output shown here is illustrative and the code is NOT_TESTED in this environment.

If you get `no support`, check for a trailing space or a different capitalisation in the claim field.

## Interpretation

Answer these questions from your own table.

1. Does the cache provide independent support? Explain in one line.
2. Are the three records about the same claim, or only about the same domain?
3. Are the dates compatible with the claim as written?
4. Which alternative remains after corroboration?
5. What does the hash prove, and what does it not prove?

Write the final statement in this form:

```text
Finding: A synthetic lab name was published on 2026-11-27.
Evidence: SR-001 certificate record, SR-002 DNS record, SR-003 cached DNS view.
Independence: Two upstream families; the cache is related to DNS.
Confidence: Moderate for publication.
Alternative: The DNS answer may have been derived from the certificate record.
Limit: Publication does not prove current operation.
```

Moderate confidence is defensible because one upstream is a cache. High confidence would need a genuinely independent third source.

### Reading the Table Like a Reviewer

A reviewer does not start with your conclusion. They start with your records. Put the three source records beside the correlation table and ask four questions.

First, are the claims identical? All three records in this lab carry the same sentence. If one said "the name was certified" and another said "the name resolved", they would be about the same name but not the same claim. They would correlate without corroborating.

Second, are the upstream values honest? The cache record shares an upstream family with the DNS record. If you wrote `dns-cache` as a separate upstream without explaining it, the script will count three sources where there are two. A reviewer who sees the word cache will ask why it is not marked as related. Write the note before running the script, not after.

Third, are the dates compatible? All three observations are on 2026-11-27. That passes. If the cache were observed a week earlier, it could not confirm a claim about the later day. Record the observation time for every row, even when the source has its own date.

Fourth, is the link type named? "Exact name after normalisation" is a link type. "Clearly the same" is not. A link type tells the reader what kind of match was used so they can judge its strength.

### One More Round

To make the exercise harder, add a fourth invented record with upstream `official-page` and a different claim: "the lab published a status note." It supports a different claim, so it does not corroborate the first claim. It does correlate at the level of the domain. Write one row that links it to the others at domain level and mark the claim-level support as none.

This round teaches the difference between entity-level and claim-level support. Records can describe the same entity while supporting different claims. A report should say which level it is talking about.

### Reaching the Final Rating

Choose the final confidence before writing the hash. If you judge the cache to be a separate upstream, the rating can be high. If you judge it related, moderate is the right label. Both answers are acceptable when the reason explains the choice. What is not acceptable is writing high while also writing that two records share an upstream.

Write the hash only after the findings are final. A hash taken before edits does not describe the final record set. If you edit `records.json` later, compute a new hash and note the change.

### A Final Check

Before closing the lab, confirm that your report separates two statements. The first statement is about the records: how many were found, from which upstreams, and on which dates. The second statement is about the conclusion: what the evidence supports and what it does not. Mixing them makes a moderate result look stronger than it is.

Write one sentence for each and label them "observation" and "assessment". A reviewer should be able to trace the assessment back to the observation without reading the whole file.

### Closing Note

The exercise is complete when you can explain the difference between three records and two upstreams in one sentence. If you cannot, review the upstream column again before deleting the folder. All records here are invented.

## Limitations

The script counts upstream labels exactly as written. It cannot know that two labels describe one data source. A reviewer must decide that. The script also cannot detect a claim that all sources copied from an earlier document.

The records are synthetic. No search engine, registry, resolver, or log was queried. The hash proves only that the local JSON file did not change since hashing. It does not prove authenticity or truth. No live output is presented as fact.

## Cleanup

1. Delete `research-01` after the exercise, including `records.json` and `corroborate.py`.
2. Do not keep synthetic records as if they were real observations.
3. Do not share the hash index without a note that the file was synthetic and deleted.
4. Record the deletion date only after deletion.
5. If you wrote a finding statement, label it as a lab exercise in any saved copy.

## Review Questions

1. Why do pages from one upstream not count as independent confirmation?
2. How does an upstream identifier help a reviewer?
3. What is the difference between corroborated and verified with limits?
4. Why is publication a different claim from current operation?
5. What does a SHA-256 hash of the record file prove?
6. Give one alternative explanation that would keep confidence at moderate.
7. Why must personal data stay out of a correlation table?

8. What is the difference between entity-level and claim-level support?
9. Why should the hash be computed after the findings are final?
10. How would a different observation date change your table?
11. Why is a cache record usually marked as related rather than independent?

Answer each in one or two sentences using your own table.

## References

- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT Project. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-27.
- [Python 3 documentation — json](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST FIPS 180-4 — Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. Accessed 2026-11-27.
