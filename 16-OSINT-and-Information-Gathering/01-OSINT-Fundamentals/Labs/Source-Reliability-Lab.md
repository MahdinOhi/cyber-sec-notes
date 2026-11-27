---
title: Source Reliability Lab
aliases:
  - Reliability Rating Exercise
tags:
  - osint
  - lab
  - verification
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Source Reliability Lab

> [!info]+ Key idea
>
> In this lab you rate synthetic source claims for reliability. You will find that a polished page can be weak and a plain record can be strong. No live source is required.

## Objective

Apply a four-level reliability scale to a set of synthetic source claims. Identify copies, missing dates, and unknown origins. Produce a short rating table with reasons.

By the end of the lab you will be able to:

1. Rate a source-claim pair, not a whole source.
2. Explain why a copy cannot add independent support.
3. Use a date to limit a claim to its proper time.
4. Compute a hash for a synthetic source record.
5. Write a short reliability note for a finding.

## Difficulty

Beginner to intermediate. The lab needs careful reading and simple Python. Read [[Source-Reliability]] and [[Information-Verification]] first.

## Prerequisites

- Python 3.11 or newer.
- A text editor or Obsidian.
- Understanding of UTC timestamps and basic JSON.
- No browser access is needed.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Rating helper and hashing |
| Text editor | Writing source notes |
| Local files only | Storing synthetic records |

No OSINT tool is required. Do not install scrapers or search automation for this lab.

## Environment Setup

Create a folder named `research-01`. Add a file named `reliability.py` and a file named `claims.json`. The JSON file will hold five synthetic claims. Do not point any tool at a live service.

Use the date 2026-11-27 for all observations in this exercise. Use the documentation domain `osint-lab.example` where a domain is needed.

> [!note]+ Synthetic data only
>
> Every record in this lab is invented. The ratings describe the synthetic records, not any real organisation or person.

## Scope and Authorization

In scope: inventing claims, classifying their origin and date, applying a rating rule, writing notes, hashing local JSON, and deleting the folder.

Out of scope: opening live pages, searching real names, collecting personal data, and investigating private individuals. Do not use a real person's name as an author or observer field. Use `lab-student` as the observer.

## Procedure

1. Open `claims.json` and add five synthetic claims. Use these fields: `claim_id`, `origin_known`, `is_original`, `has_date`, `independent_support`, and `text`.
2. Make the five cases different. Suggested cases:
   - A primary registry claim with a date and independent support.
   - A copy of the same claim with a date.
   - An original claim with a date but no independent support.
   - An original claim with no date.
   - A claim with unknown origin.
3. Apply the rule from [[Source-Reliability]] by hand. Write a rating and a one-line reason for each case.
4. Mark the upstream identifier for each claim. Two claims that share one upstream are not independent.
5. Run the Python helper and compare its output with your hand ratings.
6. Compute a SHA-256 hash of `claims.json` and record it with the observer and time.
7. Write one reliability note for the strongest claim and one for the weakest claim.
8. Check that no note contains personal data.

```mermaid
flowchart TD
  A["Synthetic claim"] --> B{"Origin known"}
  B -->|No| C["Rate unknown"]
  B -->|Yes| D{"Original and dated"}
  D -->|No| E["Rate low"]
  D -->|Yes| F{"Independent support"}
  F -->|Yes| G["Rate high"]
  F -->|No| H["Rate moderate"]
```

The diagram caps a rating when origin, originality, or a date is missing. Copies never reach high.

## Commands and Code

### Rating helper

Save this as `reliability.py`. It reads local JSON and prints a rating for each claim.

```python
import json
from pathlib import Path
from dataclasses import dataclass

@dataclass(frozen=True)
class Claim:
    claim_id: str
    text: str
    origin_known: bool
    is_original: bool
    has_date: bool
    independent_support: bool

    def rating(self) -> str:
        if not self.origin_known:
            return "unknown"
        if not self.is_original or not self.has_date:
            return "low"
        if self.independent_support:
            return "high"
        return "moderate"

path = Path("claims.json")
data = json.loads(path.read_text(encoding="utf-8"))

for item in data:
    claim = Claim(**item)
    print(f"{claim.claim_id}: {claim.rating()} | {claim.text}")
```

Run:

```bash
python reliability.py
```

### Hashing the record file

```python
import hashlib
from pathlib import Path

def sha256_of(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(65536), b""):
            digest.update(block)
    return digest.hexdigest()

print("sha256:", sha256_of(Path("claims.json")))
```

Key functions: `json.loads` reads the local file. `rating` applies the caps from the diagram. `sha256_of` streams bytes so the file size does not matter.

## Expected Output

The rating helper prints one line per claim, for example:

```text
C-001: high | registry record lists a synthetic lab name
C-002: low | copy of the registry statement
```

The hash command prints a single 64-character string. The exact string depends on the bytes of your file. Use the value from your own run. These outputs are illustrative. Code validation is NOT_TESTED in this environment.

If Python reports `JSONDecodeError`, check for a trailing comma in `claims.json`. If it reports a missing field, compare your field names with the dataclass.

## Interpretation

Compare hand ratings with script ratings. A difference usually means you treated a copy as original or ignored a missing date. Fix the reasoning, not just the script output.

Read the strongest rating carefully. "High" means the claim is well supported inside this synthetic set. It does not mean the claim is true in the world. Reliability is not truth and not confidence.

Read the weakest rating carefully. "Low" does not mean the claim is false. It means the record cannot support a strong finding. A low-reliability claim can still be a useful lead when it is labelled.

Write two short notes in this form:

```text
C-001: high; original registry record with date and independent support.
Limit: registration does not prove who operates a service.
C-004: low; original claim has no date.
Limit: cannot apply this claim to a current question.
```

### Four Ratings in Detail

Work through four of your five cases again, this time explaining each field before reading the rating.

Case one has a known origin, an original record, a date, and independent support. The origin is the publisher of the record, not the person who copied it. Original means the record is the first-hand source for this claim. Independent support means another upstream reports the same claim. All four conditions hold, so high is correct. Write the limit: the source covers one narrow fact and no other.

Case two is a copy. The origin of the blog is known, but the claim came from elsewhere. In the rule, `is_original` is false. That single field caps the rating at low, even though the date is present and another source agrees. The reason line should say "copy of registry data; use the registry". A reviewer who reads the reason understands the rating without knowing the rule.

Case three is original and dated but has no independent support. It cannot be high because high needs agreement from a second upstream. Moderate is correct. Note that moderate is not a weak result. It is the honest result for one good source.

Case five has a missing date. The rule caps it at low. Think about why. A claim without a date cannot be applied to a current question. If the researcher later finds the date, the rating changes and the change gets a reason.

### Self-Check Before Reporting

Ask these questions about your rating table.

1. Did I rate a source-claim pair rather than a whole website?
2. Did I mark any copy as original?
3. Does every claim have either a date or a note that the date is missing?
4. Are two records with one upstream counted as one source?
5. Does every rating have a reason line?
6. Did I keep personal data out of the records?
7. Did I describe the limit of the strongest claim?

A "no" answer means the table needs work. Change the rating or the reason, then re-run the helper. Never change the synthetic data just to make the script agree; the script follows simple rules and can be wrong about real sources.

### What the Hash Adds

The hash of `claims.json` tells a reviewer that the set of claims did not change after rating. It does not tell them the claims are true. If you revise a claim, recompute the hash and write a new value with a reason. Keep the old hash in a note so the change is visible.

### One More Synthetic Case

Add a sixth claim with these fields: origin known, original, has a date, no independent support. The rule returns moderate. Now add a seventh claim identical except that the origin is unknown. The rule returns unknown. Comparing two cases that differ in one field is the fastest way to understand a rating scale.

Write both cases in your table with a one-line reason. "Known publisher, original, dated, one source" and "publisher unknown, cannot rate". Notice that the second reason does not guess whether the claim is true. Reliability is about the source, not the content.

### Connecting Ratings to Confidence

A high reliability rating does not produce a high-confidence finding by itself. One primary record supports a narrow claim with moderate confidence in many reports. Two independent primary records support a wider claim. In this lab, cases one and three show the difference. Write one sentence beside your strongest rating that says which claim it could support and which claim it could not.

### Closing Note

Keep the rating table only while the exercise is being reviewed. It describes invented records, so it has no value as evidence outside this lab. Delete it with the rest of the folder.

## Limitations

The helper uses four boolean fields. Real sources are messier. A source can be original but quoting another source. A date can be present but wrong. Independent support can be hidden behind a shared upstream. Human review is required.

The exercise uses invented text. It does not test a search engine, a registry, or a tool. It does not teach legal advice. It does not verify any real claim. No live output is presented as fact; all code and output are illustrative and NOT_TESTED here.

## Cleanup

1. Keep the rating table only as long as needed for review.
2. Delete `research-01` after the exercise, including `claims.json` and `reliability.py`.
3. Do not paste synthetic claims into a report as real observations.
4. Record the deletion after it happens. Do not pre-fill a confirmation.
5. If you saved a hash, keep it only with a note that the source file was synthetic and deleted.

## Review Questions

1. Why is reliability judged for a source-claim pair?
2. Why can a copy never provide independent support?
3. What rating is capped when a date is missing?
4. Does a high rating prove that a claim is true? Explain.
5. Why is registration data weaker for operator identity than for registered name?
6. What does a hash of `claims.json` prove, and what does it not prove?
7. How would you record a change from low to high after new evidence appears?

8. Why does a missing date cap a rating at low?
9. When should you change a rating instead of changing the data?
10. How do you show that two records came from one upstream?
11. Why does a hash not prove that a claim is true?

Answer each in one or two sentences and point to a case from your table.

## References

- [Certificate Transparency](https://certificate.transparency.dev/) — CT Project. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-27.
- [Python 3 documentation — json](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST FIPS 180-4 — Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. Accessed 2026-11-27.
