---
title: Search Query Documentation
aliases:
  - Query Documentation OSINT
  - Search Query Logging
tags:
  - osint
  - search-engine-osint
  - documentation
  - reproducibility
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Search Query Documentation

> [!info]+ Key idea
>
> Record the exact query and the conditions around it. Without that record, a finding cannot be reproduced, audited, or corrected when the web changes.

> [!warning]+ Ethics boundary
>
> Record only public URLs and your own research conditions. Never store private data about other people, and never write API keys or passwords into a query log.

## Fundamentals: why queries must be recorded

A search result is tied to the query that produced it. If you lose the query, you lose the ability to explain why a page appeared or why another did not. Query documentation is the practice of recording the exact search instruction and its surrounding conditions at the time it was run.

Four reasons make this essential:

- Reproducibility. Another analyst can run the same query under the same conditions and compare results.
- Auditability. A reviewer can see how a source was found and whether the search was biased.
- Error recovery. If a result changes, you can tell whether the web changed or your query changed.
- Continuity. You can return to a question weeks later without reconstructing it from memory.

A query record is not the same as a source record. The query record describes the instruction you gave an engine. The source record describes a page you opened and verified. [[Search-Result-Verification]] defines the source record, and [[Structured-Search-Workflow]] links the two with stable IDs.

The minimum fields are:

- A query ID.
- The exact query text, including operators.
- The engine and interface or API used.
- Locale conditions: language and region.
- Account state: signed out, research account, or personal account (personal accounts should not be used).
- Filters and their values.
- Date and time with time zone.
- Number of results inspected.
- Any adaptation made for a specific engine.
- The result URLs retained.

Consider an authorized example. You report that a foundation's policy page was found through a PDF search. Six months later a colleague cannot find it. If your query record shows the exact phrase, site restriction, file-type filter, date window, and access time, the colleague can check whether the page was renamed, deindexed, or archived. Without that record, the report is only a memory.

## Technical internals: query text, encoding, and time

A query string is text sent to an engine. It can contain ordinary terms, quoted phrases, operators, and filters. Because URLs cannot contain all characters directly, a query sent through a URL is percent-encoded (characters such as spaces are rewritten). If you copy a query from a browser address bar, it may look different from what you typed. Record both the human-readable form and the encoded URL when precision matters.

Time records should use a standard format. RFC 3339 defines a profile of ISO 8601 for timestamps, for example `2026-11-27T10:15:00Z`, where `Z` means UTC (Coordinated Universal Time). Using one format avoids confusion between local times and timestamps on pages. Record both the access time and any date displayed by the source; they are different fields.

A displayed URL may differ from the final URL after redirects. RFC 9110 defines HTTP semantics including redirects. Record the displayed URL from the result and the final URL you opened. Tracking parameters such as `utm_source` should be removed from the saved record but noted if they were present, because they can reveal how a link was distributed. [[Search-Result-Verification]] shows a cleaning script.

The diagram below shows how a query record connects to later evidence.

```mermaid
flowchart TD
  A["Question and subquestions"] --> B["Query is written"]
  B --> C["Query ID assigned"]
  C --> D["Conditions recorded"]
  D --> E["Query is executed"]
  E --> F["Result URLs retained"]
  F --> G["Source records linked by Query ID"]
  G --> H["Findings cite source IDs"]
  H --> I["Report and audit trail"]
```

The Query ID at C is the anchor. Every source record points back to it, and every finding points to a source record. That chain is what makes an audit possible. Without the ID, links between queries and findings rely on memory.

Storage formats vary. A Markdown table is readable and works well in a vault. A CSV file is easy to analyze in a spreadsheet. A JSON file is easy to process in scripts. Choose one format and keep it consistent. For a small investigation, a Markdown table inside the question folder is enough. For a larger one, use a query register in CSV with stable IDs.

Do not store secrets in query logs. An API key used in a request must be kept in an environment variable or a secret store, never in the query record. If a query accidentally includes private information, remove it from the record and note that a redaction occurred. Record only what is needed to reproduce the public search.

## Verification, reliability, and analysis

Query records are themselves evidence, so they need verification:

1. Write the record at the time of the search, not later.
2. Copy the query text exactly, including punctuation and operators.
3. Record conditions before you change them.
4. Note adaptations separately from the original query.
5. Cross-check the record against browser history or an API log where available.
6. Mark any uncertainty explicitly, such as an approximate time.
7. Never edit a past record silently; append a correction.

Step 1 prevents reconstruction errors. Memory favors the query you wish you had written. Step 4 matters because engines support different operators. If you changed `filetype:pdf` to a different form for one engine, the adaptation belongs beside that engine's result set, not inside the canonical query.

Retrospective edits are a serious problem. If you must change a record, append a note with the date and reason rather than overwriting the original. This preserves the history of the investigation. [[Structured-Search-Workflow]] recommends keeping artifacts from each iteration for the same reason.

Bias documentation is part of verification. Record account state and locale because both change results. [[Search-Engine-Biases]] explains why two profiles can see different orders. A query record without conditions cannot explain a difference later.

The diagram below shows how to classify what a query record can support.

```mermaid
flowchart TD
  A["Query record"] --> B{"Was it written at execution time"}
  B -->|No| C["Reconstructed record with lower reliability"]
  B -->|Yes| D{"Are conditions recorded"}
  D -->|No| E["Partial record limited reproducibility"]
  D -->|Yes| F{"Are adaptations separated"}
  F -->|No| G["Comparison may be unreliable"]
  F -->|Yes| H["Complete record supports audit"]
```

The branches show that a missing field does not make the record useless. It makes the record partial, and the report should say so. Honest labeling is better than false completeness.

## Practical implementation: a query log template

Use a dedicated research profile and record queries as you run them. Keep one log per question. The template below can be pasted into a note; it uses a `text` fence because it is a form, not executable code.

```text
Query ID: Q1
Question ID: RQ1
Engine and interface: Google web interface
Exact query: site:example.com "release policy" filetype:pdf
Filters: none beyond operators in query
Language: English
Region: US
Account state: signed out, dedicated research profile
Access time UTC: 2026-11-27T10:15:00Z
Results inspected: first page only
Adaptations: none
Retained URLs: S1, S2
Notes: snippet on S1 appeared older than the live page
```

`Query ID` and `Question ID` link the record to the wider investigation. `Exact query` preserves operators. `Filters` records interface settings that are not part of the query text. `Language`, `Region`, and `Account state` record the conditions that can change results. `Access time UTC` uses the RFC 3339 style. `Retained URLs` points to source records, not to full copied content.

A JSON version supports scripting. The example below shows the same record in structured form.

```json
{
  "query_id": "Q1",
  "question_id": "RQ1",
  "engine": "Google web interface",
  "exact_query": "site:example.com \"release policy\" filetype:pdf",
  "filters": [],
  "language": "en",
  "region": "US",
  "account_state": "signed out, dedicated research profile",
  "access_time_utc": "2026-11-27T10:15:00Z",
  "results_inspected": 10,
  "adaptations": [],
  "retained_source_ids": ["S1", "S2"]
}
```

The `exact_query` field escapes the inner quotation marks. `filters` and `adaptations` are arrays so multiple entries can be recorded. `retained_source_ids` links to source records. The values are illustrative for a synthetic domain, not captured data.

A Python example writes a query record to a JSON Lines file so multiple records can be appended. Code is marked NOT_TESTED; no live search was executed.

```python
import json
from datetime import datetime, timezone

record = {
    "query_id": "Q1",
    "engine": "Google web interface",
    "exact_query": 'site:example.com "release policy" filetype:pdf',
    "language": "en",
    "region": "US",
    "account_state": "signed out",
    "access_time_utc": datetime.now(timezone.utc).isoformat(),
    "retained_source_ids": ["S1", "S2"],
}

with open("query-log.jsonl", "a", encoding="utf-8") as handle:
    handle.write(json.dumps(record) + "\n")

print("Record written:", record["query_id"])
```

`datetime.now(timezone.utc)` produces a UTC-aware timestamp, and `isoformat` writes it in a standard style. Opening the file in append mode preserves earlier records. `json.dumps` writes one JSON object per line. The record contains no secrets and no private data.

Illustrative output looks like the following.

```text
Record written: Q1
```

Common errors include forgetting the time zone, which produces an ambiguous timestamp, and overwriting the log instead of appending. Append-only logging preserves the history of the investigation.

## Advanced: registers, versioning, and limits

A query register is a table of all queries in an investigation with stable IDs. A source register holds all source records with their own IDs. [[Structured-Search-Workflow]] shows how these registers feed a correlation table and report. Stable IDs are more reliable than titles or URLs because titles change and URLs can be long.

Versioning matters when a question changes. If you refine a research question, assign a new Question ID and link new queries to it. Keep the old queries in the register. This shows how the investigation evolved and prevents an early, broad search from being mistaken for a later, narrow one.

Automation can generate records from API calls. When you use an official API, log the exact parameters, including language, region, and date restrictions. API parameters are equivalent to filters in the interface and must be recorded with the same care. [[Search-Engine-Filters]] explains their effect on recall.

Operational security is part of documentation. A query log reveals your interests, so store it in a protected location and follow your organization's retention policy. Do not put it in a public repository. [[Search-Engine-Privacy]] covers the broader privacy picture.

Final limitations: a recorded query cannot recover a result set that was not saved, conditions may have been noted imprecisely, and engines change over time. Record result URLs with each query so the set remains inspectable. A query log without retained URLs is only half a record.

## Worked example: documenting a three-query investigation

This example uses an owned or reserved documentation domain. It shows how query records connect to source records and findings.

Question RQ1 asks for the date stated on a foundation's public policy page. The researcher writes Q1 before searching. Q1 uses an exact phrase and a domain restriction. The record includes the engine, English language, region US, signed-out state, first result page, and an access time in UTC. Two URLs are retained as S1 and S2.

A snippet on S1 looks older than the live page. The researcher writes Q2 as a follow-up query for the exact phrase without the domain restriction. Q2 uses a different engine and the same conditions. It finds S3, a news article. The record notes that this is a deliberate change of engine, not an adaptation of the query text.

The researcher then checks an archive. Q3 is not a search engine query but an API call with a URL and a timestamp parameter. It is still logged, because it is part of the collection path. The record includes the endpoint and parameters but no key. The closest snapshot becomes S4.

Now the evidence chain is complete. S1 points to Q1. S2 points to Q1. S3 points to Q2. S4 points to Q3. The finding cites S1 for the stated date, S3 as corroboration that the statement was reported, and S4 as evidence of an earlier page state. A reviewer can follow each citation back to the instruction that found it.

Suppose a colleague later reports a different result for Q1. The conditions in the record let the team check locale, account state, and access time first. If those match, the difference is probably a changed web. If they do not match, the comparison was invalid. This is the practical value of a logged condition line.

Suppose also that the researcher had used an API key for Q3. The log would name the parameter but never the key value. Secrets belong in environment variables, not in an evidence record. [[Search-Engine-Privacy]] explains why the record itself should be protected.

## Common mistakes in query logging

The first mistake is writing the log after the investigation. Reconstructed queries are guesses. Write each record at execution time, even if it is rough.

The second is recording a cleaned URL but not the displayed one. The cleaning step is part of the method. Keep both if the difference matters. [[Search-Result-Verification]] shows how to clean URLs safely.

The third is mixing filters into the query text. A filter selected in an interface is not the same as an operator. Record filters in their own field. [[Search-Engine-Filters]] explains the distinction.

The fourth is using local times without a zone. A timestamp such as "10:15" is ambiguous. Use a UTC-aware format such as RFC 3339.

The fifth is reusing a Query ID for a different query. IDs must be stable and unique. When you refine a question, create a new ID rather than editing the old record.

The sixth is storing secrets or personal data in the log. Never write an API key, password, or personal detail. If one appears by accident, redact it and note that a redaction occurred.

The seventh is keeping only queries and dropping result URLs. A query without its result set cannot be audited. Retain the URLs you examined, even when the set is empty, and note that it was empty.

## Additional depth: what a log can and cannot recover

A query log is a record of instructions and conditions. It is not a copy of the web. If you did not save a result URL at the time, the log cannot recover it later. If you did not note that a filter was active, the log cannot tell you what was excluded. This limit is simple but easy to forget when writing a report months later. Save result URLs with every query, even when the set is empty, and record the empty result explicitly.

Conditions are the most valuable part of the record. Locale, language, account state, and access time explain most differences between repeated searches. A query string alone cannot explain why a colleague saw a different order. [[Indexing-Differences]] shows how conditions affect coverage, and [[Search-Engine-Biases]] shows how they affect ranking.

API parameters count as query text. Language, region, date restrictions, and result counts are all part of the instruction sent to the service. If you log only the main query string, the record is incomplete. [[Search-Engine-Filters]] explains how these parameters reduce recall. Record them in a dedicated field so a reader can see them at a glance.

Stability of IDs is the third discipline. A Query ID must never be reused for a different instruction. A Source ID must never be reassigned to a different page. When you refine a question, create a new Question ID rather than editing the old one. The register then shows the evolution of the work rather than erasing it. [[Structured-Search-Workflow]] uses these IDs to link artifacts.

Security of the log matters. It reveals interests and may contain URLs with tokens in query strings. Remove secrets and personal data. If a token appeared in a URL you saved, redact it and note that a redaction occurred. Never write an API key into a log; keep keys in environment variables. [[Search-Engine-Privacy]] explains why the log itself needs protection.

Finally, choose a format you will actually maintain. A Markdown table is enough for a small investigation and works inside the vault. A JSON Lines file supports scripting for larger ones. The best format is the one you will fill in at the time of the search. A perfect format that stays empty is worse than a simple one that is complete.

## Closing perspective

A query log is a small investment that pays off at the exact moment you need it. That moment usually arrives when a result has changed and someone asks why. With a log, you compare conditions and give a precise answer. Without one, you guess. The guess may be reasonable, but it is not evidence.

The log also protects against your own memory. Researchers tend to remember the query that worked and forget the ones that failed. A complete register keeps both. The failed queries are useful because they show what you ruled out and prevent a colleague from repeating the same dead end.

Keep the format simple enough to use under time pressure. A half-filled record written at execution time is worth more than a perfect record written later. [[Multi-Engine-Workflow]] provides the collection context, and [[Structured-Search-Workflow]] links the register to findings. Together they make the investigation reproducible.

## Key takeaways

- Record the exact query and the conditions at the time you run it.
- Use stable Query IDs to link queries, sources, and findings.
- Use UTC timestamps in a standard format such as RFC 3339.
- Separate interface filters and per-engine adaptations from query text.
- Never store secrets or private personal data in a query log.

## References

- [RFC 3339 — Date and Time on the Internet](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-27.
- [Custom Search JSON API reference](https://developers.google.com/custom-search/v1/reference/rest/v1/cse/list) — Google. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Verification Handbook](https://verificationhandbook.com/) — European Journalism Centre. Accessed 2026-11-27.
- [Wayback CDX Server API documentation](https://web.archive.org/documents/Wayback-CDX.html) — Internet Archive. Accessed 2026-11-27.
