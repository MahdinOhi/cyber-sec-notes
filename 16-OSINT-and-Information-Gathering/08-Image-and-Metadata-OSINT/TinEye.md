---
title: TinEye
aliases:
  - TinEye Reverse Image Search
  - TinEye Image Match
tags:
  - osint
  - image-osint
  - visual-search
  - tool
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# TinEye

> [!info]+ Key idea
>
> TinEye is a reverse image search service focused on finding where an image appears online. It is useful for tracking copies of a public picture. It reports matches from its own index, so it does not prove origin or authenticity.

This note explains what TinEye is good for, how to use it in a careful workflow, and how to record results. Examples use synthetic and public material only. The reader is not asked to identify private people.

## Fundamentals

### Definition and purpose

TinEye is a commercial reverse image search service. A user supplies an image by upload or by URL. The service returns webpages where that image or a similar image appears. TinEye describes itself as a reverse image search engine and provides a frequently asked questions page and an application programming interface.

The main OSINT use is copy tracking. A researcher can find pages that reuse an owned logo, a public diagram, or a public press image. The service is also used to find earlier copies of a picture, which can inform a date claim.

> [!note]+ Commercial service
>
> TinEye is a commercial product. Some functions require an account or a paid plan. Check the current pricing and terms on the official site before relying on a feature. [[Tool-Limits-and-API-Costs]] explains how to record cost decisions.

> [!warning]+ Boundary
>
> Upload only public, synthetic, owned, or authorised images. Do not upload private documents, credentials, or images of private individuals. Use a research profile and keep work accounts separate from personal accounts.

### What TinEye returns

Typical result information includes:

- pages where the image appears,
- the number of matches found,
- the size or dimensions of matched images,
- a link to each matched page, and
- sorting or filtering options in the web interface.

The exact interface can change. Describe what the tool showed on the day of the observation. Do not rely on old screenshots as a current interface guide.

### Where TinEye fits

[[Google-Lens]] adds object recognition and a general web index. [[Bing-Visual-Search]] adds landmark and text recognition. TinEye is narrower. That narrowness is useful when the question is simply "where has this exact picture appeared?". Use several services when the question matters; agreement between different indexes is stronger than one list.

## Technical Internals

### Index and matching

TinEye compares the supplied image with images in its own index. It can find resized, cropped, or edited copies to some degree. The exact matching method is not public. The practical consequence is that results depend on three things: whether a copy is indexed, how much the copy differs from the input, and how the service ranks matches.

An empty result set has three common explanations. The image may be unique to the index, the image may be new, or the copy may be hosted where the crawler cannot reach it. None of these proves that the image has never appeared online.

### Exact matches and similar matches

An exact match keeps the same visible content even if the file size changed. A similar match may show a crop or a modified version. In OSINT terms, an exact match on a dated page supports a claim that the image existed by that date. A similar match supports a weaker claim about reuse.

When a result is a cropped copy, record the crop. A crop can remove a caption or a landmark that changes the meaning. [[Image-Manipulation-Indicators]] explains how changes affect interpretation.

### Web interface and API

The web interface is the normal tool for a student. It supports upload and URL input. The API is a commercial service for automated use. Use the official API documentation for any integration, and check current terms. Do not scrape the web interface with a script.

```mermaid
flowchart TD
  A["Supply an image by upload or URL"] --> B["TinEye compares with its index"]
  B --> C["Service lists matched pages"]
  C --> D["Researcher opens each page"]
  D --> E["Researcher records URL and time"]
  E --> F["Researcher classifies match type"]
  F --> G["Researcher corroborates with other sources"]
```

The last three steps belong to the researcher. The service produces candidates. The investigation produces findings.

### Search by URL

TinEye supports searching with an image URL. This avoids uploading a local file but sends the URL to the service. If the URL contains a session token or an account identifier, do not use it. Use a plain public address from a page you own.

## Verification and Analysis

### Four statement types

Keep the categories separate.

1. Observed fact: "TinEye returned four pages with the same public diagram."
2. Source claim: "One page dates the diagram to 2024."
3. Corroborated finding: "A second independent page confirms the date."
4. Analytical assessment: "By 2024 the diagram was in public use, with moderate confidence."

The match count is an observation about the tool. It is not a measure of importance or truth.

### Earliest result is not origin

Sorting by date can help, but the earliest result in an index is not the absolute first publication. Write "earliest match found in TinEye on this date". [[Visual-Source-Verification]] explains how to build a chain from candidate pages to a supported finding.

### False positives and false negatives

A common logo shape can produce irrelevant matches. A stock photograph may appear on many unrelated pages. A heavy crop may be missed. A private page will not be indexed. State these limits in the report.

### Confidence

One exact match gives low confidence about origin but useful evidence of reuse. Several independent dated copies give moderate confidence about the date range. High confidence needs a primary source and corroboration. [[Confidence-Levels]] defines the scale.

> [!important+] Match count is not independent corroboration
>
> Many matches can be copies of one page. Count original publishers, not links. [[Source-Reliability]] explains why a copies of one press release are one source.

## Practical Implementation

### Manual copy-tracking workflow

Objective: track copies of a public diagram you created.

Prerequisites: a browser, a research profile, and a diagram published on a page you control.

1. Open TinEye in the research profile.
2. Upload the local diagram or paste its plain public image address.
3. Record the match count shown, the search date, and the interface version seen.
4. Open each matched page. Copy the exact address.
5. Record the publisher, page title, date shown, and observation time.
6. Mark each match as exact, cropped, or similar.
7. Note whether the page adds a caption or claim.
8. Compare the list with [[Google-Lens]] and [[Bing-Visual-Search]].
9. Write one assessment with confidence and limits.

Expected output is a source table. Live results are not included here because they depend on the current index and would be fabricated if invented.

### Prepare a local file record

Before upload, record which file was sent. A hash identifies the exact bytes.

```bash
sha256sum lab_diagram.png
```

On Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -Path .\lab_diagram.png
```

Expected output is a hash and a path. Store both in the source record. Common errors: a changed file produces a different hash; a wrong path returns an error. Limits: a hash identifies bytes, not the meaning of the image. Code validation is NOT_TESTED in this environment.

### Structure the results in Python

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class TinEyeObservation:
    searched_file_hash: str
    search_date: str
    match_count: int
    result_url: str
    match_type: str
    claim_on_page: str

row = TinEyeObservation(
    searched_file_hash="replace-with-actual-hash",
    search_date="2026-11-27",
    match_count=0,
    result_url="https://osint-lab.example/gallery",
    match_type="exact",
    claim_on_page="Public lab gallery",
)

print(row)
```

The dataclass stores one observation. The hash value is a placeholder, not a real hash. Output is one record line. Limits: the script does not contact TinEye and does not fetch result pages. Code validation is NOT_TESTED. Use the reserved `.example` domain for practice.

## Advanced Practice

### Multi-source workflows

Use TinEye for exact copies, [[Google-Lens]] for objects and refined text queries, and [[Bing-Visual-Search]] for landmark leads. Add metadata from [[EXIF]] and place checks from [[OpenStreetMap-OSINT]] when needed. Build a correlation table that maps each claim to a source and records conflicts.

### Automation limits

The API is commercial and may have quotas and terms. Use the official documentation and check the current contract before writing code. Do not scrape the web interface. Keep one request at a time and log every request. [[Tool-Limits-and-API-Costs]] explains cost tracking.

### Operational security and privacy

An image upload is a disclosure. Do not upload images of private people or internal material. Keep a record of what was uploaded and when. Use a dedicated research profile. [[Operational-Security-OSINT]] explains the habits.

### Enterprise self-audit

An organisation can use TinEye to find unauthorised copies of its public logo and product images. The goal is brand protection, not confrontation. Record results and route them through the normal process. Do not send takedown demands without authorisation.

### Research context

Public-interest research uses exact copy tracking to establish reuse. Report the index name, the search date, and the limits. [[Visual-Source-Verification]] gives the source chain method.

## Background and Service Model

TinEye is a commercial reverse image search service. Its public pages describe a reverse image search engine and provide a frequently asked questions page and an API. The web interface is the normal tool for a student. The API is a separate product with its own terms. Treat them as different services that share a name.

The service model matters for interpretation. A commercial service maintains an index according to its own priorities and terms. It is not a complete record of the web. A result set is a view of that index on a given date. Record the service name and the search date with every result.

## Worked Example: Copy Tracking for an Owned Logo

Objective: find public copies of a logo you own and document them.

1. Save the master logo file and compute its hash.
2. Search the logo through TinEye from a research profile.
3. Record the match count shown, exactly as displayed.
4. Open each result and copy the exact address.
5. Mark each result as exact copy, cropped copy, or similar image.
6. Note the publication date shown on the page, if any.
7. Note whether the page adds a caption or claim.
8. Compare the list with a general visual service.
9. Write one assessment about reuse and one limitation about index gaps.

A result table should have one row per page with a source identifier, address, time, match type, and claim. No filled table is included here because a live index result cannot be reproduced safely. [[Source-Documentation]] gives the record schema.

## Comparing TinEye with General Visual Search

| Question | TinEye | General visual service |
|---|---|---|
| Where does this exact image appear? | Primary strength | One of many result groups |
| What objects are in the image? | Not the main purpose | Usually available |
| Are there related search terms? | Limited | Often available |
| Is the result set tied to an index? | Yes | Yes |
| Does a match prove origin? | No | No |
| Is there a commercial API? | Yes, check current terms | Varies by provider |

The table shows why TinEye is a narrow instrument. It is good at one job. It does not replace object recognition or source verification. [[Reverse-Image-Search]] explains the shared mechanics. [[Google-Lens]] and [[Bing-Visual-Search]] provide broader lead generation.

## Deeper Notes on Match Counting

A match count is the number of pages or images the service returned for the input. It is not a count of unique publishers. One press release copied to fifty sites can produce fifty matches from one source. A single site may host the same image on several pages. A count can rise because a service added a new provider to its index, not because the image spread.

When a count changes between searches, record both values with dates. Write "the returned count changed from X to Y" rather than "the image became more popular". The second claim needs evidence about publishing behaviour. This distinction is the same one used in [[Source-Reliability]] and [[Data-Correlation]].

## URL Search and Privacy

TinEye documents search by URL. This is convenient when the image is already public. It also sends the URL to the service. A URL can contain a session identifier, an account name, or a document identifier. Use a plain public address from a page you own. If a URL contains anything private, upload a local copy instead, but only when the image itself is safe to share.

Keep a record of what was searched. The record should say whether the input was a file or a URL. A later reader cannot infer this from the result list. [[Operational-Security-OSINT]] explains why the direction of research matters.

## Self-Check Questions

1. Why is a match count not a count of independent sources?
2. What does an empty result set mean?
3. Which input path did you use and what did it disclose?
4. How did you classify cropped copies?
5. Why did you compare TinEye with a general visual service?
6. What would you write if the count changed next week?
7. What current terms would you check before using the API?


## Additional Notes and Practice

A reverse image result is a pointer to a page. The page can tell you that an image appeared there. It cannot tell you why the image appeared or who created it. Keep these three ideas apart in the record. A page with a caption gives you a source claim. A second page with an independent caption gives you corroboration. A date on either page gives you a publication date, not necessarily a creation date.

Input choice affects the record. An upload sends the file bytes. A URL search sends an address. An address can reveal which site a researcher is examining. Use a plain public address from a page you own and avoid URLs with session identifiers. If the image itself is safe, a local upload may disclose less contextual information than a URL. [[Operational-Security-OSINT]] explains why the choice matters.

Commercial terms can change. A feature that was free in the past may require a plan. Record what the interface showed on the day of the search. Do not write a result count as if it were a stable property of the image. Counts change when an index changes. [[Tool-Maintenance-Status]] explains how to record service status.

Practice task: publish two versions of the same diagram on separate pages you control, one cropped. Search both through TinEye and compare the results. Mark which version produced more exact matches. Write one sentence about how a crop changes matching. [[Reverse-Image-Search]] explains the shared mechanics.


## Closing Practice Notes

TinEye answers one question well. It asks where a picture appears in its index. It does not ask who made the picture, when the event happened, or whether the image is truthful. Write those limits at the top of the record. A narrow tool used within its limits is more useful than a broad tool used carelessly.

A result page is a source claim. Open it. Read the caption and the date. A page that republishes a picture with a new caption is evidence of reuse, not evidence about origin. Follow any link to an earlier page and record that separately. [[Visual-Source-Verification]] gives the chain method.

The count is a property of the index and the day. It changes when providers are added or pages are removed. Record the exact count and the date. Do not describe a higher count as evidence that an image spread. That claim needs publication evidence from independent pages. [[Data-Correlation]] explains why copies are not independent sources.

| Observation | Safe wording |
|---|---|
| Result found | A page was returned by TinEye on this date |
| No result | No match was observed in this search |
| Count changed | The returned count changed between two dates |
| Early page | Earliest copy found in this index |

Practice task: search an owned image twice on different days. Record both counts with dates. Write one sentence about each count and one about what the change does not prove. Check current terms before any API use. [[Tool-Limits-and-API-Costs]] explains cost checks.


One last distinction is worth keeping in view. A reverse image result tells you where a picture was seen. It does not tell you that the picture was authorised there. An unauthorised copy and a licensed reuse can look identical in a result list. The licence question needs a separate source, such as a rights statement on the page or a direct record of permission. Do not infer a licence from the absence of a warning. [[Tool-Limits-and-API-Costs]] explains why rights and cost questions should stay separate from coverage questions.


## Common Mistakes

- Calling the earliest result the original.
- Treating many copies as independent sources.
- Using a URL with private tokens for URL search.
- Assuming an empty result means the image is unique.
- Building automation from an old API description.
- Uploading a private image for practice.

## Key Takeaways

1. TinEye tracks where a public image appears in its own index.
2. A match is a candidate source, not proof of origin or truth.
3. Record the hash of the searched file, the date, and each result URL.
4. Compare with other visual services for stronger coverage.
5. Check current commercial terms before using the API.

## References

- [TinEye Reverse Image Search](https://tineye.com/) — TinEye. Accessed 2026-11-27.
- [TinEye FAQ](https://tineye.com/faq) — TinEye. Accessed 2026-11-27.
- [TinEye API documentation](https://tineye.com/api/) — TinEye. Accessed 2026-11-27.
- [Search with an image on Google — Google Search Help](https://support.google.com/websearch/answer/1325808) — Google. Accessed 2026-11-27.
- [Bing Visual Search](https://www.bing.com/visualsearch) — Microsoft. Accessed 2026-11-27.
- [ExifTool documentation](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
