---
title: "URL and Timestamp Records"
aliases:
  - URL and Timestamp Records
  - Recording URLs and Times in OSINT
tags:
  - osint
  - reporting
  - evidence
  - time
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# URL and Timestamp Records

> [!info]+ Key idea
>
> A URL says where an item was seen and a timestamp says when. Record both at the moment of observation, in a stable format, or the finding cannot be checked later.

This note explains how to record locations and times in open-source work. It builds on [[Source-Documentation-Reporting]] and [[Evidence-Records]]. It uses synthetic domains and owned examples only. No private individual is involved.

Pages change. A URL that shows one thing today may show something else tomorrow. A timestamp without a zone can be read two ways. These two fields are the most common omissions in beginner reports, and they are the hardest to reconstruct after the fact.

## Fundamentals

### Why the exact URL matters

A URL, or uniform resource locator, is the address of a resource on the web. It is a locator, not a permanent copy. The content behind a URL can change without the address changing.

A report that says "the company website" is not checkable. A report that gives the exact address, including query parameters, lets a reviewer look at the same resource. If the page has changed, the reviewer can compare the current version with an archived copy.

Record the address exactly as it appeared, then record the final address if the first one redirected. A shortened link that resolves to a long address needs both values. See [[Cached-Content]] and [[Archived-Content]] for how copies are preserved.

### Why the exact time matters

A timestamp says when the observation happened. It anchors the claim in time. Without it, a reader cannot tell whether a DNS answer was current or a year old.

Use UTC, which stands for Coordinated Universal Time. UTC does not change with seasons or location. A local time without a zone is ambiguous. A time with an offset, such as `+00:00`, is clear. The RFC 3339 format is a good default, for example `2026-11-27T12:00:00+00:00`.

Two different times often matter. The publication time is when the source says it created the material. The observed time is when you saw it. They are not the same. Record both, and write unknown when the source gives no publication time.

### What to record for non-web sources

Not every source has a URL. A DNS query has a resolver, a name, a record type, and a response. A certificate log has an entry identifier. A command has a tool name, a version, and an argument list.

For these, write a locator in the form the source uses. "Public resolver, query for lab host, A record, response observed at this time" is precise enough. Precision beats a guessed URL.

### A small example

A researcher reads a status page for a lab domain. The record contains the full URL including a query string, the observed UTC with an offset, the final URL after redirect, and the publication time marked unknown. A week later, the page content changes. Because the record has a time and a saved copy with a digest, the researcher can show exactly what was seen. See [[Hashing-Collected-Files]].

## Technical Internals

### URL components

A URL has several parts. Knowing them helps you record the right ones.

- Scheme, such as `https`, which names the transfer method.
- Host, such as `osint-lab.example`, which names the server.
- Path, such as `/status`, which names the resource.
- Query, the part after `?`, which carries parameters.
- Fragment, the part after `#`, which points to a section.

Query strings often control what a page shows. Dropping them can change the meaning of a URL. Fragments are not sent to the server, but they can matter for a reader. Record the whole string unless there is a reason to redact it.

### Redirects and canonical addresses

A redirect sends a browser from one address to another. The first address is the one you typed or clicked. The final address is the one that served the content. Record both. A redirect can move content to a different host or add tracking parameters that reveal how you reached the page.

A canonical address is the one the publisher treats as official. It is often declared in the page head. When a page has several addresses, record the canonical one and the one you used.

### Normalisation and its limits

Normalisation means rewriting a URL into a standard form. Lowercasing the host, removing default ports, and sorting query parameters can help compare addresses. But normalisation can also discard meaning. A tracking parameter may be the only evidence of how you found a page.

Keep two fields: the raw URL exactly as seen, and a normalised form for grouping. Never replace the raw value. See [[Search-Query-Documentation]] for recording the search string that led to a result.

### Timestamps and time zones

A timestamp is a point on a time line. UTC is the reference. An offset such as `+02:00` tells you how a local time relates to UTC. A named zone such as `Europe/Berlin` carries daylight-saving rules, which an offset alone does not.

RFC 3339 combines date and time with an offset. It is readable and sortable. Store timestamps as text in this format, not as a local string. Sorting text in this format gives chronological order when all values use the same offset.

Clock error is a real limit. A device clock can be wrong. A server may report a time in its own zone. Record the source of the timestamp: your device, the server header, or the page text. See [[Timestamp-Analysis-Image]] for the parallel problem in images.

### The recording flow

```mermaid
flowchart TD
  A["Observe resource"] --> B["Copy raw URL or locator"]
  B --> C["Follow redirect"]
  C --> D["Record final URL"]
  D --> E["Read publication time"]
  E --> F["Record observed UTC"]
  F --> G["Save copy and digest"]
  G --> H["Link to source record"]
```

The flow keeps raw and final addresses separate and distinguishes the two times. A reviewer can follow the same path. If a step fails, write the failure in the record instead of skipping it silently.

## Verification and Analysis

### Checking a recorded URL

Before reporting, revisit the record and ask four questions.

1. Does the raw URL include the full query string?
2. Is the final URL recorded after redirects?
3. Is the observed UTC written with an offset?
4. Is the publication time separated from the observed time?

A yes to all four means the record is checkable. A no means you should decide whether the missing value can be recovered. If it cannot, add a limitation.

### Handling link rot

Link rot is the failure of a URL to keep working over time. Pages move, accounts close, and servers change. To reduce the damage, save a copy at observation time and record its digest. Use an archive when one exists, but cite the archive capture as a separate source with its own time. See [[Internet-Archive]] and [[Archived-Content]].

When a URL is dead, do not replace it with a different live page and cite it as the same source. Write that the original is unavailable and that a related page now exists. The two are different records.

### Interpreting time differences

Differences between timestamps are often meaningful. A publication date that is much older than the observed time may mean the material is stale. A DNS answer recorded at two times may differ because the record changed. A mismatch is a result to report, not an error to hide.

When times conflict, prefer the time with the clearest source. Your own device clock with a recorded UTC time is usually more reliable than a page that states a date without a zone. Record the conflict anyway. See [[Corroboration-Reporting]].

### Classifying statements from URLs and times

A URL is an observed fact about where you retrieved something. A page's stated publication date is a source claim. Two independent archives agreeing on a capture time is a corroborated finding. An inference about when an event happened is an analytical assessment. A guess about a person's schedule from a post time is an unverified assumption and must not be reported. See [[Evidence-Records]] and [[Findings-Writing]].

## Practical Implementation

### Parse and normalise URLs in Python

Objective: split a raw URL into parts and produce a normalised form while keeping the original.

Dependencies: Python 3.11 or newer, standard library only, no network access.

```python
from urllib.parse import urlsplit, urlunsplit, parse_qsl, urlencode

raw = "https://osint-lab.example:443/status?view=full&lang=en#section-2"
parts = urlsplit(raw)

normalised_query = urlencode(sorted(parse_qsl(parts.query)))
normalised = urlunsplit((parts.scheme.lower(), parts.netloc.lower(), parts.path, normalised_query, ""))

print("raw:", raw)
print("host:", parts.hostname)
print("path:", parts.path)
print("query:", parts.query)
print("normalised:", normalised)
```

Key functions: `urlsplit` breaks the URL into five parts, `parse_qsl` turns the query into pairs, `sorted` makes the order stable, and `urlunsplit` rebuilds the string. The raw value is printed unchanged. The fragment is deliberately dropped from the normalised form because it is not sent to the server, but it remains in the raw record.

Input: a synthetic URL using the reserved `.example` domain. Output: parts and a normalised URL. Code validation for this example is NOT_TESTED in this environment.

Common errors: dropping the query string during normalisation, and lowering the path, which can change meaning on case-sensitive servers. Limit: this code does not fetch the URL and does not follow redirects.

### Write timestamps correctly

Objective: create time-zone-aware timestamps in RFC 3339 style.

```python
from datetime import datetime, timezone

observed = datetime.now(timezone.utc).isoformat()
example = datetime(2026, 11, 27, 12, 0, tzinfo=timezone.utc).isoformat()
print("observed:", observed)
print("fixed:", example)
```

The `timezone.utc` argument makes the value aware. Without it, `isoformat` produces a string with no zone, which is ambiguous. Use the real observed time from your run, not the illustrative fixed value.

### Store a URL-time record

```python
record = {
    "raw_url": raw,
    "final_url": "https://osint-lab.example/status?lang=en&view=full",
    "observed_utc": observed,
    "publication_time": "unknown",
    "source_id": "SR-001",
}
for key, value in record.items():
    print(f"{key}: {value}")
```

The final URL here is illustrative structure, not a captured redirect. In a real record, both values come from your own observation. Store this dictionary as JSON beside the source record and hash the file.

## Advanced Practice

### Memento and time-based archives

Memento is a framework for retrieving a version of a resource as it existed at a chosen time. An archive capture has its own URL and timestamp. Use it when the original page has changed. Always cite the capture as its own source and note the capture time. The capture is evidence of what the archive stored, not a perfect copy of the original page. See [[Internet-Archive]].

### Web archives in request logs

The HTTP Archive format, often called WARC, stores raw web responses with timestamps. Some archives expose these records. A WARC record is a strong primary artifact because it preserves headers and response content together. Handling it needs more tooling, but the reporting rule is unchanged: record the identifier, the time, and a digest.

### Short links and tracking parameters

Short links hide the destination. Resolve them once and record both forms. Tracking parameters can encode a campaign or an individual click. Do not include a tracking value that identifies a private person in a report. Redact it and note that redaction happened. See [[Privacy-Protection-OSINT]].

### Automation limits

Scripts can split URLs, follow redirects with care, and format times. Automatic bulk retrieval often violates service terms. Follow `robots.txt`, respect rate limits, and keep one request at a time. Record each request so the collection can be reviewed. See [[Search-Automation-Limits]].

### Operational security and privacy

The URL you visit can reveal your interest through referrer headers and logs. Use a research browser profile separate from personal accounts. Avoid following links from a personal session. Do not paste a research URL into a personal chat or cloud note. See [[Browser-Isolation]] and [[Investigator-OPSEC]].

### Enterprise self-audit

An organisation can record the URLs and times of its own public pages to detect drift. A scheduled check with fixed queries and recorded timestamps produces a history of what was public. Keep the records under the organisation's retention rule. This is defensive OSINT and needs no permission beyond ownership.

### A worked URL and time record set

A concrete set shows how the fields are used. The lab audit produced four observations. The analyst writes one record for each.

Record one is a status page. The raw URL includes a query parameter. The final URL is the same because there was no redirect. The observed UTC has an offset. The publication time is stated as unknown. The analyst keeps the raw URL unchanged and produces a normalised form only for grouping. See [[Source-Documentation-Reporting]].

Record two is a shortened link. The raw URL is the short form. The final URL is the long destination with tracking parameters. Both are recorded. The tracking parameter is redacted in the shared copy because it could identify a click. The redaction is noted. See [[Privacy-Protection-OSINT]].

Record three is a DNS query. There is no URL. The locator describes the resolver, the name, and the record type. The observed UTC has an offset. A publication time does not apply. See [[Evidence-Records]].

Record four is an archive capture. The locator is the capture address. The publication time is the capture time given by the archive. The observed UTC is the time the analyst viewed the capture. The two times are different and stay in separate fields. See [[Archived-Content]].

The analyst then checks all four records. Each has a raw locator. Each has an observed UTC with an offset. Each has a source ID. None guesses a publication time. The normalised URL for record one is stored as a derived value, not as a replacement. See [[Hashing-Collected-Files]].

A second worked case involves a dead link. The analyst revisits a recorded URL and finds it no longer works. They do not replace it with a similar live page and cite it as the same source. They write that the original is unavailable and that a related page now exists. The related page gets its own source record and time. See [[Limitations-Reporting]] and [[Internet-Archive]].

A third case involves a time zone mismatch. A page displays a local time with an offset that differs from the analyst's UTC record. The analyst keeps both strings and writes the conversion rule. They do not silently convert one to match the other. See [[Timestamp-Analysis-Image]].

These cases lead to a rule. Preserve the original string, add a clear derived value, and record the time with its zone. A reader can then reproduce your work or see why they cannot. See [[Report-Writing]].

### Final review of locators and times

Before writing the report, check every record against four rules. The raw locator should be present. The final locator after redirects should be present when relevant. The observed UTC should carry an offset. The publication time should be separate from the observed time, or marked unknown. A record that fails any rule is incomplete.

Then look for consistency. All timestamps should use the same format so they sort correctly. All URLs should keep their query strings. Normalised values should be stored beside raw values, not instead of them. Archive captures should name their capture time. See [[Internet-Archive]].

Finally, test one record by trying to retrace it. If you cannot find the page or explain the time, a reader will not either. Write that difficulty as a limitation instead of hiding it. See [[Limitations-Reporting]] and [[Report-Writing]].

## Common Mistakes

- Dropping query parameters from a recorded URL.
- Writing a local time with no zone.
- Mixing publication time with observed time.
- Replacing a dead URL with a different live page as if it were the same source.
- Normalising a URL and deleting the raw value.
- Citing an archive capture without its capture time.
- Assuming a server header time is correct without recording its source.
- Pasting research URLs into personal accounts.

## Key Takeaways

1. Record the raw URL, the final URL after redirects, and the observed UTC with an offset.
2. Keep publication time separate from observed time.
3. Use RFC 3339 style timestamps and keep the time zone.
4. Save a copy and a digest to survive link rot.
5. Cite archive captures as separate sources with their own times.

## References

- [RFC 3986 — Uniform Resource Identifier (URI): Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986) — IETF. Accessed 2026-11-27.
- [RFC 3339 — Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [Memento Framework](https://mementoweb.org/) — Memento Project. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Python 3 documentation — urllib.parse](https://docs.python.org/3/library/urllib.parse.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — datetime](https://docs.python.org/3/library/datetime.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
