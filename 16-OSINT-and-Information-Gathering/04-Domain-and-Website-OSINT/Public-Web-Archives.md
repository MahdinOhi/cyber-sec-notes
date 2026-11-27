---
title: Public Web Archives
aliases:
  - Web Archives
  - Wayback Machine OSINT
tags:
  - osint
  - archives
  - verification
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Public Web Archives

> [!info]+ Key idea
>
> Public web archives store copies of pages captured at earlier times. An analyst uses them to see what a site said before a change, to recover deleted public pages and to date a claim. An archived copy is evidence of a capture, not proof that the page was accurate when it was live.

Web archives are a time machine for public material, but the time machine has gaps. This note explains how archives collect pages, how to query them and how to judge what a snapshot can support. The topic connects to [[Website-Metadata]], [[robots-txt]] and the archived-content material in the search engine module. Archived DNS data is a different source and is covered in [[Historical-DNS]].

## 1. Fundamentals: what a web archive is

A web archive is a service that crawls the public web, saves copies of pages and keeps an index of those copies. The best known example is the Internet Archive Wayback Machine. Other examples include Common Crawl, which publishes large crawl datasets for research, and archive.today, which saves pages on request.

Each saved copy is called a capture or a snapshot. A capture stores the response body and usually the response headers. It carries a timestamp in Coordinated Universal Time (UTC, the primary time standard used worldwide). The archive also keeps the original URL. Together, the URL and timestamp identify a snapshot.

Archives exist for several reasons. They preserve cultural material. They support research. They let an analyst check whether a public statement changed. They also recover pages that an organization removed voluntarily.

Why does this matter for OSINT? Suppose a company publishes a pricing page, later edits it and denies the earlier price. An archived capture from before the edit is a public record of the earlier text. Suppose a domain redirects to a new owner. An archived capture shows the site's earlier structure. These are observations about archived material, which must be labelled as such.

Terminology to know. A crawler is a program that follows links and saves pages. A crawl is one run of that program. A capture is one saved page from a crawl. A CDX index is a list of captures with metadata. A Memento is a standard way to ask many archives for captures at a chosen date. RFC 7089 defines the Memento framework.

A simple example. An analyst queries the Wayback Machine for `example.test/about` and receives five captures from 2022 to 2025. The analyst opens the 2023 capture and reads a team list. The report says: "A capture dated 2023-06-14 showed the team list." It does not say "the team existed on that date" without further support.

## 2. Technical internals: how archives collect and index

Archives crawl at scale. A seed list of URLs enters a queue. A scheduler chooses which URLs to fetch next. Fetchers download pages while respecting robots.txt rules and rate limits. Parsers extract links from each page and add them to the queue. A deduplication step avoids saving identical content repeatedly. The saved response is written to a storage system, often in WARC format (Web ARChive, a standard format for storing web responses). An index maps each URL and timestamp to the stored record.

robots.txt affects archiving. The Internet Archive respects robots.txt directives for many crawls. If a site disallows a path, that path may be absent from the archive. See [[robots-txt]] for the syntax. A missing capture therefore does not prove a page never existed.

Coverage is uneven. Popular pages are captured often. Deep pages, pages behind forms and pages that require scripts may never be captured. Archives sample the web rather than copy everything. Common Crawl releases periodic datasets with different selection policies. Two archives can disagree simply because they crawled different pages at different times.

The Wayback Machine exposes a CDX API that returns capture metadata. A typical query asks for a URL and requests JSON output. The response lists timestamp, original URL, MIME type, status code, digest and length. The digest is a hash of the content, which helps detect whether a page changed between captures.

The Memento framework standardizes time-based queries. A client sends an HTTP request with an `Accept-Datetime` header. A Memento aggregator returns a `Link` header pointing to captures held by participating archives. RFC 7089 defines this behaviour. Aggregators such as the Memento Time Travel service make it possible to query several archives at once.

The following diagram shows the collection and query paths.

```mermaid
flowchart TD
  A["Seed URLs"] --> B["Crawler queue"]
  B --> C["Fetch pages"]
  C --> D["Parse response and links"]
  D --> E["Store WARC record"]
  E --> F["Build CDX index"]
  F --> G["Analyst query"]
  G --> H["Capture list with timestamps"]
  H --> I["Open selected snapshot"]
```

The diagram separates collection from query. The left side is the archive's work. The right side is the analyst's work. Understanding that separation prevents a common mistake: assuming the archive contains everything.

## 3. Verification and analysis: what a snapshot can prove

A snapshot proves that an archive stored a response at a stated time. It does not prove that the response was accurate, complete or official. Crawlers make mistakes. Pages render badly without scripts. A snapshot may capture an intermediate state during a deployment. A redirect may store a different page than a visitor saw.

Analysts classify archive evidence carefully. Observed fact: the capture exists and contains certain text. Source claim: the archived page asserts a fact. Corroborated finding: two independent captures or an outside source agree. Analytical assessment: the site probably changed in a certain period. Unverified assumption: the archived text was accurate when published.

False positives appear in several forms. A capture may contain text from a template that was never personalized. A cached error page may be misread as a real page. A third-party widget inside the snapshot may have been different from the main content. Timestamps are in UTC, so local date comparisons can be off by one day.

Corroboration improves reliability. Compare a capture with a contemporaneous news article or a public filing. Compare several captures around a change to find the transition window. Compare the archived response headers with the technology signature from [[Website-Technology-Identification]]. If an archived page used the same framework as a current page, continuity is more likely.

Legal and ethical limits apply. Archives store public material, but that does not make every use appropriate. Do not use archives to collect private information about individuals. Do not reconstruct a person's history from old public profiles. Respect the archive's terms and rate limits. Avoid bulk downloading of large datasets onto a personal machine without need.

A reputation flag from another source is still only an indicator. An old archived page that mentions a security incident is evidence of a public record, not proof of current vulnerability. Keep the same caution used in [[Reputation-vs-Proof]].

## 4. Practical implementation: commands and code

The following examples use public archive APIs. They read data only. All output shown is illustrative and was not captured in this environment. Commands are `NOT_TESTED`.

Query the Wayback CDX API with `curl`. The `url` parameter names the target. The `output=json` parameter requests JSON. The `filter=statuscode:200` parameter keeps only successful responses. The `fl` parameter selects fields.

```bash
curl -sS 'https://web.archive.org/cdx/search/cdx?url=example.test/*&output=json&filter=statuscode:200&fl=timestamp,original,digest&collapse=digest'
```

The `*` wildcard asks for captures of all paths under the host. The `collapse=digest` option reduces repeated identical content. Expected output is a JSON array whose first row lists field names. Common errors include an empty array when no captures exist and an HTTP 429 response when request rates are too high. Sleep between requests and batch queries politely.

Open a specific capture by building a replay URL. The pattern is `https://web.archive.org/web/TIMESTAMP/ORIGINAL_URL`.

```text
https://web.archive.org/web/20230614000000/https://example.test/about
```

Python can parse the CDX result and print a short timeline. This script reads a JSON file that the analyst saved from the API. It never contacts a network, which keeps the step passive.

```python
import json
from pathlib import Path

rows = json.loads(Path("cdx.json").read_text(encoding="utf-8"))
if not rows:
    raise SystemExit("No captures in file")

header, *captures = rows
for row in captures:
    record = dict(zip(header, row))
    stamp = record.get("timestamp", "")
    date = f"{stamp[:4]}-{stamp[4:6]}-{stamp[6:8]}" if len(stamp) >= 8 else "unknown"
    print(date, record.get("original", ""), record.get("digest", ""))
```

The objective is to convert raw API rows into a readable chronology. `json.loads` parses the saved file. `zip` pairs header names with values. The slice formatting turns a fourteen-digit timestamp into a date. Expected output is one line per capture. Common errors include a truncated JSON file and a missing header row. The limit is that the script shows capture metadata, not page content.

For Memento, a single HTTP request can reveal where captures live. The `Accept-Datetime` header asks for a snapshot near a chosen time.

```bash
curl -sS -I -H 'Accept-Datetime: Tue, 14 Jun 2023 00:00:00 GMT' https://example.test/
```

Inspect the `Link` response header for `rel="memento"` entries. Many servers ignore the header, so an empty result is normal.

## 5. Advanced: automation, OPSEC and enterprise self-audit

Automation should be slow and documented. Store the query URL, the retrieval time, the API version and the raw response file. Compute a hash of the raw response so later readers can detect changes. Keep a small local cache instead of repeating the same API call.

Multi-source workflows combine archives with other passive data. Use [[Certificate-Transparency]] to find hostnames, then query archives for each hostname. Use [[Public-Website-Structure]] to map the site, then archive the important public pages. Compare archived DNS from [[Historical-DNS]] with archived page content. A domain that changed hosting provider at the same time as a redesign is a useful correlation, but still an assessment.

Operational security is simpler for archives than for direct requests because the archive, not the target, receives the query. Still use a research browser profile. Do not log in to an archive with a personal account if the investigation is sensitive. Be aware that the archive's own logs exist.

Enterprise self-audit uses archives defensively. An organization can query its own domains to find old public pages that contain outdated contact details, draft documentation or unintentionally public files. If a page was removed, the archive may still hold it. The response is not to attack the archive but to publish corrected information and, where policy allows, request removal of sensitive material that was never meant to be public.

Automation limits deserve explicit records. Archive coverage is incomplete. APIs change. Rate limits stop bulk work. Dynamic pages often render incorrectly in snapshots. A capture can be hours or days away from the requested date. Record these limits beside every finding that relies on an archive.

> [!warning]+ Boundaries
>
> Use public archived material only. Do not use archives to collect private information, track individuals or reconstruct personal histories. Respect archive terms and rate limits. An archived capture is evidence of a capture, not proof of a claim.

## 6. Historical background and evolution

The Internet Archive began in 1996 with the goal of preserving the web. Its Wayback Machine, launched publicly in 2001, made saved pages searchable by URL and date. Early captures were sparse because storage was expensive and crawling was slow. As storage costs fell, capture frequency increased and archives became a routine research source.

Common Crawl started in 2007 as a non-profit project that publishes large monthly crawl datasets. Unlike the Wayback Machine, which emphasizes replay of individual pages, Common Crawl emphasizes bulk data for research. Researchers use it to study language, links and site change at scale.

The Memento framework was standardized in 2013 as RFC 7089. It gave analysts a uniform way to ask several archives for a capture near a chosen date. Before Memento, each archive had a different interface and a query had to be rewritten for each one. The standard did not make archives complete, but it made their differences visible.

## 7. Components and responsibilities

| Component | Responsibility | Analyst relevance |
|---|---|---|
| Seed list | Starting URLs for a crawl | Explains why some hosts appear and others do not |
| Crawler queue | Order of pages to fetch | Creates coverage gaps when the queue is large |
| Fetcher | Downloads response and headers | Determines what a snapshot contains |
| WARC store | Keeps raw response records | Preserves evidence for later review |
| CDX index | Maps URL and time to a record | Supports timeline queries |
| Replay service | Renders a stored capture | May alter scripts and layout |

The table shows why two archives can disagree. Each component makes choices that shape the final collection.

## 8. Common mistakes and misconceptions

A common mistake is describing a capture as proof that a page was live and accurate on the capture date. A crawler can save an error page, an unfinished deployment or a page with broken scripts. State only that the archive stored a response with a given timestamp.

A second mistake is treating a missing capture as evidence that a page never existed. Robots.txt rules, crawl sampling and rate limits create gaps. Absence from an archive is weak evidence.

A third mistake is ignoring time zones. Archive timestamps are in Coordinated Universal Time. A capture at 23:30 UTC is already the next day in many time zones. Always state the time standard in a report.

## 9. Worked scenario

An analyst wants to know when a public pricing page changed. The analyst queries the CDX API for the URL, saves five captures, and reads the text of each. Two captures show the old price and three show the new one. The transition window lies between the two middle timestamps. The analyst then checks a contemporaneous public announcement and finds it agrees with the later price. The finding is recorded as corroborated, while the exact edit date is labelled unknown.

## Supplementary discussion

### Choosing an archive for a question

Different archives answer different questions. The Wayback Machine is useful for replaying a specific page and for seeing how a site looked. Common Crawl is useful for large-scale research across many hosts. A request-based archive can capture a page on demand but stores what the requester's browser saw. A Memento aggregator is useful when the question is which archives hold a capture near a date.

Choose the archive before writing the query. A question about a single page uses a CDX lookup. A question about many hosts uses a bulk dataset. A question about a specific moment uses a Memento date negotiation. Using the wrong source wastes time and creates misleading gaps.

### Evidence hierarchy for archived material

| Evidence type | Example | Strength |
|---|---|---|
| Capture metadata | Timestamp and digest from CDX | Strong for existence |
| Stored response body | Text of an archived page | Strong for content at capture |
| Derived snippet | Search engine summary of a capture | Weak, may be assembled |
| Absence of capture | Empty CDX result | Weak, reflects coverage |
| Replay rendering | Visual page in browser | Medium, scripts may break |

The hierarchy helps a writer choose precise language. An empty result supports the sentence no capture was found in this archive. It does not support the sentence the page never existed.

### A longer worked case

An analyst investigates a public documentation page that was changed without notice. The CDX query returns captures across three years. The analyst downloads the metadata and groups captures by content digest. Two long periods share one digest, which shows that the content did not change. Two short periods have distinct digests, which marks the transitions.

The analyst opens the captures immediately before and after each transition and compares the text. One transition adds a new section. The other removes a contact address. The report states that a capture dated in the first week showed the old text and a capture in the following month showed the new text. The exact edit date is recorded as unknown because no capture falls inside the transition window.

A public changelog published later mentions the new section. The analyst treats that as corroboration of the addition. The removed contact address has no second source, so it remains a single observation. The analyst does not contact the person whose address appeared in the older capture.

### Defensive perspective

Organizations often assume that deleting a page removes it. Archives may still hold a capture. The defensive response is to publish corrected information and to request removal only where material was never intended to be public and policy allows the request. Blocking all archives in robots.txt may also de-index legitimate historical material, which can harm transparency.

A public archive is also a useful audit tool. An organization can review captures of its own site for stale guidance, old personal data and outdated security instructions. This review uses the same passive methods and avoids direct probing.

## Glossary
- Capture: A saved copy of a response with an associated timestamp held by an archive.
- CDX index: A list that maps a URL and time to a stored response.
- Crawler: A program that follows links and saves public pages.
- WARC: A standard file format for storing web responses.
- UTC: Coordinated Universal Time, the standard used for archive timestamps.
- Memento: A standard way to request captures near a chosen date from several archives.
- Digest: A hash of content used to detect repeated captures.
- Replay: The service that displays a stored capture to a reader.

## Review questions
1. Does a missing capture prove a page never existed?

   Answer: No. Crawl coverage and robots rules create gaps.
2. What does a content digest help detect?

   Answer: Whether page content changed between captures.
3. Why state UTC in a report?

   Answer: Archive timestamps use UTC and local dates can differ.

## References

- [RFC 7089 — HTTP Framework for Time-Based Access to Resource States (Memento)](https://www.rfc-editor.org/rfc/rfc7089) — IETF. December 2013. Accessed 2026-11-27.
- [Internet Archive Wayback Machine — CDX API documentation](https://archive.org/wayback/available) — Internet Archive. Accessed 2026-11-27.
- [Internet Archive — Wayback Machine](https://web.archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Common Crawl — Overview](https://commoncrawl.org/) — Common Crawl. Accessed 2026-11-27.
- [Memento Time Travel](http://timetravel.mementoweb.org/) — Memento project. Accessed 2026-11-27.
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-27.
- [curl documentation](https://curl.se/docs/) — curl project. Accessed 2026-11-27.
- [archive.today](https://archive.ph/) — archive.today. Accessed 2026-11-27.
