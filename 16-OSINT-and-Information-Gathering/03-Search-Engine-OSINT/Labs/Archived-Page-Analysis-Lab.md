---
title: Archived Page Analysis Lab
aliases:
  - Wayback Analysis Lab
tags:
  - osint
  - search-engine-osint
  - lab
  - archives
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Archived Page Analysis Lab

> [!info]+ Key idea
>
> In this lab you list captures of a public page, compare two snapshots, and write a timeline statement that describes captures rather than guessing when an editor made a change.

> [!warning]+ Ethics boundary
>
> Use `example.com` or a page you own. Do not use archives to collect private information about private individuals or to reconstruct removed sensitive content. Respect removal policies and keep request rates low.

## Objective

Retrieve a list of captures for one URL from an official archive interface. Open two captures from different dates and compare their visible text. Record missing resources and provider-added elements. Write one timeline statement that uses capture timestamps correctly and states what the snapshots cannot prove.

By the end of the lab you can:

1. Query an availability API and a CDX index without guessing index names.
2. Record a capture timestamp, original URL, and replay URL.
3. Compare two snapshots and identify replay artifacts.
4. Distinguish capture time from publication time.
5. Write a careful historical finding with limits.

## Difficulty

Intermediate. You need basic command-line skills for the curl steps. The Python step is short and can be read instead of run.

## Prerequisites

- Read [[Internet-Archive]] and [[Archived-Content]].
- Read [[Cached-Content]] to understand the difference between a cache and an archive.
- Read [[Search-Result-Verification]] for the verification ladder.
- Understand that a snapshot records one crawl event.

## Required Tools

- A browser with access to the Wayback Machine.
- A terminal with `curl` available.
- Optional: Python 3.11 or later with the `requests` package.
- A text editor for the capture record.

## Environment Setup

Create a lab folder with a capture record file. Use the header below.

```text
LAB: Archived Page Analysis
Target URL: https://example.com/
Access date: 2026-11-27
Time zone for records: UTC
Target status: reserved documentation domain or owned page
```

Read the current Wayback CDX documentation before running queries. Interfaces change, and the lab expects you to use official endpoints rather than guessed addresses. Keep a browser tab open for replaying snapshots at the same time as you run the index queries.

## Scope and Authorization

Use `example.com`, a domain reserved for documentation, or a public page on a domain you own. Do not query archives for private individuals. Do not attempt to recover removed sensitive material. The lab is passive: you will read index records and replayed pages. You will not download bulk archives or attempt to bypass access controls. Keep requests infrequent and bounded.

## Procedure

1. Write the exact original URL in the capture record, including the scheme.
2. Ask the availability API whether a snapshot exists near a chosen date.
3. Discover the current Common Crawl index list from the official manifest; do not invent an index name.
4. Query a CDX index for the URL with filters and a result limit.
5. Choose two captures with different timestamps if two exist.
6. Open each replay and record the displayed text relevant to your question.
7. Note missing images, styles, scripts, and any provider-added banner.
8. Compare the two captures in a table.
9. Find one dated source from the same period if one is available.
10. Write a timeline statement that names capture times and limits.
11. Archive the capture record with access times.

The procedure is shown below.

```mermaid
flowchart TD
  A["Define one original URL"] --> B["Query availability API"]
  B --> C["List captures through CDX"]
  C --> D["Choose two captures"]
  D --> E["Open replay one"]
  D --> F["Open replay two"]
  E --> G["Record text and missing resources"]
  F --> G
  G --> H["Compare captures in a table"]
  H --> I["Write a timeline statement with limits"]
```

The comparison at H is the center of the lab. Steps E and F produce observations; step I interprets them. The diagram keeps those separate so a timeline statement cannot silently become a guess about editorial intent.

## Commands and Code

Ask the availability API for a snapshot near a date. The command uses a documentation domain, so it is harmless.

```bash
curl -sS --max-time 15 \
  "https://archive.org/wayback/available?url=example.com&timestamp=20260101"
```

`url` names the original address. `timestamp` asks for the closest snapshot to 1 January 2026. `--max-time` prevents a long wait. The response is JSON that either identifies a closest snapshot or reports none. An empty result for a reserved domain is normal.

Discover current Common Crawl indexes from the official manifest.

```bash
curl -sS --max-time 20 "https://index.commoncrawl.org/collinfo.json"
```

The response lists index identifiers and their endpoints. Choose one identifier from the response, then substitute it into the pattern below.

```text
https://index.commoncrawl.org/<INDEX-NAME>-index?url=example.com&output=json
```

The `url` parameter selects the address and `output=json` requests structured records. Each record includes a timestamp and a filename. The pattern is shown as text because you must fill in a real index name from the manifest. Never guess an index name.

A Python example reads the availability API and prints fields you can copy into the capture record. Code is marked NOT_TESTED; no live call was executed here.

```python
import requests

AVAILABILITY = "https://archive.org/wayback/available"

params = {
    "url": "example.com",
    "timestamp": "20260101",
}

response = requests.get(AVAILABILITY, params=params, timeout=15)
print("HTTP status:", response.status_code)
if response.ok:
    snap = response.json().get("archived_snapshots", {}).get("closest")
    if snap:
        print("Timestamp:", snap.get("timestamp"))
        print("Replay URL:", snap.get("url"))
        print("Available:", snap.get("available"))
    else:
        print("No snapshot found near the requested date")
else:
    print("Request failed. Check connectivity and request rate.")
```

The nested lookup reads the closest snapshot. Printing timestamp and replay URL gives you the fields needed for a record. `timeout` bounds the wait. A missing snapshot is a normal outcome and not an error. Keep request rates low and respect service terms.

A record table in your findings note should use these columns.

```text
Capture ID | Provider | Original URL | Capture time UTC | Replay URL | Key text | Missing resources
```

Fill one row per capture. `Capture time UTC` uses a standard format such as `2026-02-11T09:30:00Z`. `Key text` holds only what you actually read. `Missing resources` lists images, styles, or scripts that did not replay.

## Expected Output

You should produce a capture record with at least one availability response, a list of candidate captures, and a comparison of two captures where available. If the reserved domain has no captures, your output is a documented negative result plus a widened search that also returns nothing. That is a valid lab outcome.

Illustrative availability response, not captured from a live call:

```text
HTTP status: 200
No snapshot found near the requested date
```

Illustrative comparison table, not captured from a live source:

```text
C1 | Archive A | https://example.com/policy | 2025-06-01T12:00:00Z | <replay URL> | "Program starts in September" | image, stylesheet
C2 | Archive A | https://example.com/policy | 2026-02-11T09:30:00Z | <replay URL> | "Program starts in October" | script
```

Illustrative timeline statement, not based on real captures:

```text
A capture made on 2025-06-01 showed the text "Program starts in September". A later capture made on 2026-02-11 showed "Program starts in October". The exact date of the edit is not established by these captures. The change is an observation about two archived states.
```

Your text must come from snapshots you actually opened. Never copy these illustrative quotes into a report as facts.

## Interpretation

### Reading a negative result

An empty availability response is information, not a failure. It tells you that one provider had no snapshot close to the date you requested for that URL. It does not tell you that the page was never captured. The target is a reserved documentation domain, so an empty result is expected. In a real investigation you would check a second provider and a bulk crawl dataset before writing about absence. Record the exact URL, date parameter, and access time so the negative result can be repeated.

A negative result also has a limit that is easy to forget. A CDX query can miss captures because of a filter such as `statuscode:200` or because the index groups identical content. If your query used filters, remove them and repeat before concluding that no capture exists. Always write the filter values in the capture record.

### Choosing which captures to compare

Pick captures that are far enough apart to show a change but close enough to share context. Two captures from the same week often show no difference, while two captures years apart may differ in layout, scripts, and publisher identity. If a page changed its design, a text comparison may be meaningless because the structure moved. Record the design change as an observation and compare only the text that still appears in both versions.

When three or more captures exist, inspect the ones adjacent to each apparent change. If a phrase appears, disappears, and reappears, that pattern is a finding about instability. It may reflect an editing mistake, an A/B test, or different content served to the crawler. You cannot tell which from captures alone. Write the pattern and leave the cause open. [[Archived-Content]] explains why timeline statements must stay at the level of captures.

The two capture times bound the change. If text differs, the edit happened somewhere between the captures, or the replay showed different resources in each case. You cannot narrow it further without a dated source. Write the bounding statement, not a precise date. [[Archived-Content]] explains why capture time is not publication time.

Missing resources change interpretation. If a paragraph is missing in one replay but present in another, check whether the paragraph was added or whether a script failed to load. A blank area is not proof that the page was blank. Record missing resources beside every quote so a reader can judge the observation.

Provider-added elements must be removed from quotes. An archive banner at the top of a replay is added by the archive, not the publisher. If you cannot separate the banner from page text, do not quote the replay; use a raw record or another provider.

A negative availability response tells you that one provider had no close snapshot for the requested date. It does not tell you that no archive holds the page. Check a second provider or a bulk crawl dataset before reporting absence. [[Internet-Archive]] and [[Specialized-Search-Engines]] describe those alternatives.

## Limitations

A final caveat concerns the question itself. This lab compares captures of one URL. It cannot tell you which version a particular visitor saw, because a site can serve different content by region, device, or account state. The archive captured one response from one crawler. If that distinction matters, state it in the finding and look for a dated primary record from the publisher. [[Search-Result-Verification]] gives the general rule for separating observations from claims.

Capture coverage is uneven and biased toward linked pages. Replay may omit resources or add elements. Timestamps record crawl events, not edits. The reserved domain may have no captures at all. A single provider is one collection, so it cannot corroborate itself. API responses can change as archives reprocess data. Keep conclusions limited to what the captures show and name the provider in every statement.

## Cleanup

Close replay tabs and the research browser profile. Delete any temporary files that are not part of the lab record. Keep the capture record and findings note. Do not store personal data. If a snapshot contained unexpected personal information, do not copy it into your notes and do not share it.

## Review Questions

1. Why is a capture time not the same as a publication date?
2. What does a missing image in a replay tell you, and what does it not tell you?
3. Why must provider-added banners be excluded from quotes?
4. What is the difference between a snapshot and a cache?
5. How would you describe a change when two captures disagree?
6. What additional source would let you narrow the date of an edit?

## References

- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Wayback CDX Server API documentation](https://web.archive.org/documents/Wayback-CDX.html) — Internet Archive. Accessed 2026-11-27.
- [Common Crawl index API](https://index.commoncrawl.org/) — Common Crawl. Accessed 2026-11-27.
- [RFC 7089 — HTTP Time and Memento Protocol](https://www.rfc-editor.org/rfc/rfc7089) — IETF. Accessed 2026-11-27.
- [ISO 28500 — WARC file format](https://www.iso.org/standard/44717.html) — ISO. Accessed 2026-11-27.
- [RFC 9309 — Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309) — IETF. Accessed 2026-11-27.
- [Verification Handbook](https://verificationhandbook.com/) — European Journalism Centre. Accessed 2026-11-27.
