---
title: Visual Source Verification
aliases:
  - Image Source Verification
  - Visual Claim Checking
tags:
  - osint
  - image-osint
  - verification
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Visual Source Verification

> [!info]+ Key idea
>
> Visual source verification links an image to the source that published it and tests the claims made about it. The work uses source records, copies, metadata, and independent corroboration. A link to a page is not proof that the page is the origin.

This note explains how to move from a picture to a documented source chain. It uses public and synthetic examples. It does not ask the reader to investigate private individuals.

## Fundamentals

### Definition

A source is the place an item came from. In image work, the word is used in two ways. The first is the publisher: the page or account that shared the image. The second is the origin: the event, creator, or capture that produced it. These are often different.

Verification means checking both. Which page published this copy? What does that page claim? Is there evidence for the claim? Can another source confirm it? The answers form a source chain.

### Why a chain matters

A picture can travel through many hands. A press photo may appear on an agency page, then a news site, then a social post, then a blog. Each step may add or drop a caption. A researcher who reads only the last step may inherit an error. A chain shows where the error entered.

The chain also supports confidence. A claim backed by a dated primary page and two independent reports is stronger than a claim backed by one repost.

### Source chain example

A student publishes a diagram on a personal test site with a date. A friend copies it into a public post without the date. A visual search finds both pages. The student records the test site as the earliest copy found, the post as a repost, and the date difference as an observed conflict. That is a complete small chain. The student avoids saying the test site is the absolute origin, because the index may have gaps.

> [!warning]+ Boundary
>
> Verify public claims and material you own or are authorised to review. Do not build source chains about private individuals. Do not publish personal details found in metadata or captions.

## Technical Internals

### What counts as evidence

A source record is evidence about an observation. It normally contains:

- a source identifier,
- the service or site used,
- the exact address,
- the time of observation,
- the claim made by the source,
- the reliability rating, and
- a note about whether the item is original or a copy.

[[Source-Documentation]] defines a fuller schema. The record must be written at the moment of observation. Memory is not a reliable record.

### Copies, reposts, and derivatives

A copy keeps the same image bytes. A repost is a new publication of the same image. A derivative is a changed version: a crop, a recompress, a translation, or a screenshot.

Each type has different value. A copy on a dated page can establish that the image existed by that date. A repost can show how a claim spread. A derivative can carry a new caption that must not be attributed to the original creator. Record the type next to each item.

### Finding the publisher of a copy

Visual search is the main tool. [[Reverse-Image-Search]] explains how matches are produced. [[Google-Lens]], [[Bing-Visual-Search]], and [[TinEye]] have different indexes and return different candidates. Run more than one when the question matters.

Open each candidate. Look for a publication date, an author, a caption, and a licence statement. Check whether the page links to an earlier source. Follow the link and record it separately. Do not assume that the first result is the first publication.

### Archives and changing pages

Pages change. A caption may be edited after publication. An image may be replaced. An archive can show an earlier state. [[Internet-Archive]] explains capture methods. When using an archive, record the capture date and the live date separately. They are different observations.

An archived page is still a source with limits. It shows what a crawler captured, not necessarily what every visitor saw. A capture may miss images or scripts. State that limit.

### A source chain flow

The diagram shows how a candidate becomes a documented chain. Each stage adds a record. The last stage states what the chain proves and what it does not.

```mermaid
flowchart TD
  A["Image in hand"] --> B["Preserve file and compute hash"]
  B --> C["Find copies with visual search"]
  C --> D["Open each page and record source"]
  D --> E["Follow links to earlier sources"]
  E --> F["Check archives for past states"]
  F --> G["Corroborate claims independently"]
  G --> H["Write chain with limits and confidence"]
```

Recording the hash at the start matters. It proves that later analysis used the same bytes. It does not prove the image is truthful. Hashing is covered in `09-Digital-Forensics/` of the wider vault.

## Verification and Analysis

### Separate statement types

In a source chain report, label statements.

1. Observed fact: "The page displays the image with the caption 'Lab open day'."
2. Source claim: "The caption says the event took place in June."
3. Corroborated finding: "Two independent public pages describe the same open day in June."
4. Analytical assessment: "The image most likely comes from that event, with moderate confidence."

The label protects the reader from mixing a caption with a measurement.

### Reliability of sources

Reliability is specific to a claim. An official project page is strong for its own logo and weak for an independent date. A public archive is strong for what it captured and weak for what it missed. A personal blog may be strong for first-hand description and weak for statistics. [[Source-Reliability]] explains a rating scale.

Independence is essential. Ten pages that copy the same press release are one source. Count original publishers, not page views.

### Conflicts

Conflicts are common. One page may give a different date, place, or author. Do not delete the conflict. Record both values with their sources. Then look for a reason: a timezone difference, a repost date, a translation, or a simple error. If no reason is found, lower confidence.

### Confidence

High confidence needs a clear primary source, a preserved copy, and independent corroboration. Moderate confidence needs consistent copies with some gap in the chain. Low confidence means one source or conflicting copies. Define the words in the report. [[Confidence-Levels]] gives a shared scale.

> [!important]+ Earliest found is not absolute origin
>
> Write "the earliest copy I found" with a search date. Index gaps mean an older page may exist. Absolute origin claims need unusually strong evidence.

## Practical Implementation

### Create a source record

Objective: write a structured record for one page found by visual search.

Prerequisites: a browser, a text editor, and a page you are authorised to examine.

1. Copy the exact address from the address bar.
2. Record the date and time in UTC.
3. Write the page title and publisher name.
4. Copy the caption exactly as shown.
5. Mark the item as copy, repost, or derivative.
6. Note any link to an earlier source.
7. Rate reliability for the specific claim.

Expected output is one short record. No invented example page is given here. Use a real public page in scope.

### Compute a hash for the preserved file

```bash
sha256sum lab_image.jpg
```

On Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -Path .\lab_image.jpg
```

Expected output is an algorithm name, a hash value, and a path. Store it with the record. Common errors: a changed file path gives a mismatch. Limits: a hash identifies bytes, not truth. Code validation is NOT_TESTED in this environment.

### Compare metadata across copies

Objective: see whether date fields travel with copies.

Dependencies: ExifTool.

```bash
exiftool -CreateDate -ModifyDate -Software -Artist copy_a.jpg copy_b.jpg
```

The command prints selected tags for each file. Expected output groups results by file name. A tag may be missing in one copy. That absence is an observation. Limits: ExifTool reads what the file contains. It cannot tell who changed a field or when.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class VisualSource:
    source_id: str
    url: str
    observed_utc: str
    publisher: str
    caption: str
    copy_type: str
    reliability: str

record = VisualSource(
    source_id="VS-001",
    url="https://osint-lab.example/gallery",
    observed_utc="2026-11-27T12:00:00Z",
    publisher="Synthetic lab site",
    caption="Public lab gallery",
    copy_type="original publication",
    reliability="high for ownership, low for date",
)

print(record)
```

The dataclass stores the fields in a fixed form. Input is literal values from an observation. Output is one record line. Limits: the script does not fetch the page or verify the values. It only structures what the researcher wrote. Code validation is NOT_TESTED. The domain `osint-lab.example` is reserved for documentation.

## Advanced Practice

### Multi-source workflows

Combine visual search, archives, metadata, and place checks. [[Image-Authenticity]] uses the chain as one layer of assessment. [[Geolocation-Verification]] tests the place claim from the caption. [[Public-Landmark-ID]] can confirm a public structure in the background. A correlation table maps each claim to its sources and keeps conflicts visible.

### Automation limits

Automation can collect page titles, dates, and hashes. It cannot decide which page is primary. Search results change with index updates. Terms of service often limit automated access. Use official interfaces where available and respect rate limits. Record the time of each automated observation.

### Operational security and privacy

Visual source verification can reveal the direction of an investigation. Use a dedicated browser profile and research accounts. Do not impersonate a publisher to gain information. Do not collect personal data from captions or metadata unless it is directly relevant and lawful. [[Operational-Security-OSINT]] and [[Privacy-Protection-OSINT]] cover these habits.

### Enterprise self-audit

An organisation can trace its own public images. Check which pages use them, whether captions are accurate, and whether old versions remain available. Keep a master file with a hash and a record of authorised publication. This improves control of public material.

### Reporting

Write the chain as a table in the report. Include source identifiers, addresses, times, claims, ratings, and conflicts. State confidence and limitations. [[Findings-Writing]] in `10-Reporting-and-Operational-Security/` of the wider vault gives the reporting structure; use path text for that module.

## Background: Why Source Chains Exist

Source chains exist because public images move. A photograph may be published on an official page, copied by a news site, reposted on social media, and quoted by a blog. Each step can change the caption. A researcher who reads only the last step can repeat an error made at the first step.

The chain is a record of publication events, not a photograph of history. Each entry says where a copy appeared and what was claimed there. The chain can show that an image existed by a date. It cannot show that an event happened unless independent sources support it. [[Image-Authenticity]] explains how to combine the chain with other evidence.

## Worked Example: From Repost to Primary Page

Objective: trace a synthetic public diagram from a repost to the page you control.

1. Start with the repost. Record its exact address, publisher, caption, and time.
2. Run visual search and list candidate pages.
3. Follow any link that points to an earlier publication.
4. Open the earlier page and record its address and time.
5. Check an archive of both pages if they may have changed.
6. Compare captions word for word.
7. Mark where a new claim first appears.
8. Write one finding about reuse and one about the claim.
9. State confidence and the limits of index coverage.

No filled records are included here because a live result cannot be reproduced safely. The form is the reusable part. [[Source-Documentation]] gives a fuller record schema.

## Source Record Fields

| Field | Why it is needed |
|---|---|
| Source identifier | Lets the table refer to one item |
| Service or site | Shows how the item was found |
| Exact address | Lets a reviewer reopen it |
| Observation time | Fixes the record in time |
| Publisher | Separates publisher from creator |
| Caption or claim | Shows what the source asserted |
| Copy type | Distinguishes copy, repost, derivative |
| Reliability rating | States trust for a specific claim |
| Conflict note | Keeps disagreement visible |

A record with missing fields is still useful, but the gap should be marked. Do not fill a field from memory after the session. Write records at the moment of observation.

## Deeper Notes on Archives and Derivatives

An archived page shows what a crawler captured. It may miss images or scripts. It may capture a page after a caption was edited. Record both the capture time and the claimed publication date. They are different observations.

A derivative is a changed version of an image. It may be a crop, a translation, or a screenshot. A derivative can introduce a new caption that should not be attributed to the original creator. Mark the copy type in the record. If a claim first appears on a derivative, say so. [[Image-Manipulation-Indicators]] explains how changes can alter meaning.

## Self-Check Questions

1. Which page was the first publisher you found?
2. Which earlier link led to a primary page?
3. How did an archive change the record?
4. Where did a new caption first appear?
5. How did you mark a derivative?
6. Why did you avoid calling the earliest result the original?
7. What limitation did you write in the report?


## Additional Notes and Practice

A source chain is a list of publication events. It is not a timeline of the underlying event. An image can be published years after the scene it depicts. A page date can be updated without a visible warning. An archive capture can preserve a caption that no longer appears live. Keep page dates, claimed event dates, and capture dates in three separate columns.

Each entity in the chain has a role. The creator made the image. The publisher made it available. The repost copied it. The derivative changed it. A single page can hold several roles at once, but the record should say which role matters for the claim. A caption on a derivative should not be attributed to the creator. [[Image-Manipulation-Indicators]] explains how changes can alter meaning.

A chain can be incomplete and still useful. If only two pages are found, write two pages. Do not pad the record with guessed sources. An honest short chain supports moderate confidence about reuse. It does not support an origin claim. Source records should be written at the time of observation so that memory does not fill gaps. [[Evidence-Preservation-OSINT]] explains why preservation matters.

Practice task: take a public diagram you published and ask a classmate to repost it with a new caption. Trace it back to your page. Record where the new caption first appeared. Write one finding about reuse and one about the caption claim. Keep both findings in the same report with separate confidence words.


## Closing Practice Notes

A source chain is built from records, not from memory. Each record holds an address, a time, a publisher, a claim, and a copy type. The chain is only as strong as the weakest record. A single missing time field can make a comparison impossible. Write records during the session, not afterwards.

Roles matter. The creator made the image. The publisher made it available. The repost copied it. The derivative changed it. A claim first seen on a derivative belongs to that derivative until a primary source supports it. [[Image-Manipulation-Indicators]] explains how a crop can change meaning.

Archives add a second state of a page. They show what a crawler captured. They do not show every version of the page. Record the capture time separately from the claimed publication date. Two states of one page are not two independent publishers. [[Source-Reliability]] explains independence.

| Field | Why it matters |
|---|---|
| Exact address | Lets a reviewer reopen the item |
| Observation time | Fixes the record in time |
| Copy type | Separates repost from derivative |
| Claim | Shows what the source asserted |
| Reliability | States trust for a specific claim |

Practice task: trace a repost of an owned diagram back to your page. Write three records with all five fields. Mark where a new caption first appeared. Write one finding about reuse and one about the caption claim, each with a confidence word.


A final habit is to write a one-line summary at the end of every chain. Name the earliest copy found, the strongest independent corroboration, and the main gap. One line forces the researcher to decide what matters. It also gives a reviewer a quick check before reading the full table. Keep the line in the same report as the records, not in a separate file. [[Findings-Writing]] in `10-Reporting-and-Operational-Security/` of the wider vault gives the reporting structure; use path text for that module.


## Common Mistakes

- Treating the first search result as the earliest publication.
- Counting copies of one press release as independent sources.
- Quoting a repost caption as the creator's words.
- Ignoring that an archived page may be incomplete.
- Writing a record after the fact from memory.
- Describing a hash as proof of authenticity.
- Including private details found in a caption.

## Key Takeaways

1. Distinguish the publisher of a copy from the origin of an image.
2. Record each page with an exact address and observation time.
3. Follow links and archives to build a chain.
4. Corroborate claims with independent sources.
5. State confidence and say "earliest found", not "original".

## References

- [Search with an image on Google — Google Search Help](https://support.google.com/websearch/answer/1325808) — Google. Accessed 2026-11-27.
- [TinEye Reverse Image Search](https://tineye.com/) — TinEye. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [ExifTool documentation](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [RFC 3912 — WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF. Accessed 2026-11-27.
- [C2PA specifications](https://c2pa.org/specifications/) — Coalition for Content Provenance and Authenticity. Accessed 2026-11-27.
