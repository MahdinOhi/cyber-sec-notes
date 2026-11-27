---
title: Search Engine Comparison Lab
aliases:
  - Multi-Engine Comparison Lab
tags:
  - osint
  - search-engine-osint
  - lab
  - verification
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Search Engine Comparison Lab

> [!info]+ Key idea
>
> In this lab you run one query through three general engines, merge the result lists, and verify one source. The exercise shows that engines differ in coverage while verification stays the same.

> [!warning]+ Ethics boundary
>
> Use only the reserved documentation domain `example.com` or a domain you own. Do not search for private individuals, credentials, private documents, or vulnerable systems. Do not interact with results beyond reading them.

## Objective

Compare the result sets of Google, Bing, and DuckDuckGo for one fixed query. Build a presence matrix that shows which URLs each engine returned. Deduplicate the results by URL and by publisher. Open at least one candidate page and apply the verification ladder from [[Search-Result-Verification]]. Write a short finding that describes coverage differences without treating them as proof of truth.

By the end of the lab you can:

1. Run the same query under identical conditions in three engines.
2. Record queries and conditions in a reusable format.
3. Build and interpret a presence matrix.
4. Distinguish duplicate URLs from duplicate publishers.
5. Write a narrow finding with confidence and limits.

## Difficulty

Beginner to intermediate. You need basic browser skills and comfort with a text editor. No programming is required for the core task; the optional Python step is short and can be read rather than run.

## Prerequisites

- Read [[Google-Search-OSINT]], [[Bing-Search-OSINT]], and [[DuckDuckGo-OSINT]].
- Read [[Indexing-Differences]] and [[Multi-Engine-Workflow]].
- Review [[Search-Query-Documentation]] for the record format.
- Understand that a search result is a lead, not a finding.

## Required Tools

- A modern browser with profile support.
- A text editor or spreadsheet for the query log and presence matrix.
- Access to Google, Bing, and DuckDuckGo through their normal web interfaces.
- Optional: Python 3.11 or later for the deduplication step.

## Environment Setup

Create a dedicated research browser profile. Do not sign in to any personal account in that profile. Set the language to English and the region to a fixed value, for example US, in all three engines where the setting is offered. Clear previous search history in the profile so it does not influence suggestions.

Create a folder for the lab with three files: a query log, a presence matrix, and a findings note. Use the template below for the query log header.

```text
LAB: Search Engine Comparison
Researcher: <your name or alias>
Target: example.com (reserved documentation domain)
Conditions: English, region US, signed out, first result page only
Date: 2026-11-27
```

The template records the conditions once so every query inherits them. `example.com` is reserved for documentation, so no real organization is affected. If you own a domain, you may use it instead, but keep the scope narrow.

## Scope and Authorization

The target is `example.com`, a domain reserved for documentation under RFC 5737 conventions for example addresses and widely used for examples. You are not contacting that domain for private data; you are observing whether public search engines return it. If you substitute a domain you own, confirm that you are authorized to research it. Do not target third-party domains in this lab.

The lab is passive. You will read search result pages and, at most, open a public page that a result points to. You will not scan, probe, log in, download bulk data, or interact with forms. Keep request rates low and do not automate the web interfaces.

## Procedure

Follow the steps in order. Record each result URL exactly as displayed.

1. Write the canonical query in your query log.
2. Run the query in Google. Copy the first page of result URLs into the presence matrix under the Google column.
3. Run the same query in Bing. Copy result URLs under the Bing column.
4. Run the same query in DuckDuckGo. Copy result URLs under the DuckDuckGo column.
5. Note any engine that offers a relevant filter and record its value. Do not change the query text silently.
6. Build the set of unique URLs across all three engines.
7. Mark each URL as present or absent in each engine.
8. Open at least one unique URL and compare the page with the snippet.
9. Classify that source as primary, official secondary, copy, or aggregated card.
10. If a source makes a factual claim, look for one independent corroboration.
11. Write one finding with a confidence rating and a list of limits.
12. Archive the query log, presence matrix, and findings note.

The procedure is summarized in the diagram below.

```mermaid
flowchart TD
  A["Write one canonical query"] --> B["Fix locale and account state"]
  B --> C["Run query in Google"]
  B --> D["Run query in Bing"]
  B --> E["Run query in DuckDuckGo"]
  C --> F["Record result URLs"]
  D --> F
  E --> F
  F --> G["Build a presence matrix"]
  G --> H["Deduplicate URLs and publishers"]
  H --> I["Open and verify one source"]
  I --> J["Write a finding with limits"]
```

The diagram mirrors the workflow in [[Multi-Engine-Workflow]]. The branch from fixed conditions to three engines is what makes the comparison meaningful. Step I is where the lab produces evidence rather than just observations about indexes.

## Commands and Code

The lab can be completed entirely in a browser. The optional Python step below builds a presence matrix from URLs you entered by hand. It does not query any engine. Code is marked NOT_TESTED because it was not executed in this environment.

```python
engines = ["Google", "Bing", "DuckDuckGo"]

observed = {
    "https://example.com/docs/policy.pdf": {"Google", "Bing"},
    "https://example.com/blog/release": {"Google", "Bing", "DuckDuckGo"},
    "https://example.net/commentary": {"DuckDuckGo"},
}

print("URL".ljust(45), *[engine.ljust(12) for engine in engines])
for url, found_in in observed.items():
    marks = ["yes" if engine in found_in else "no" for engine in engines]
    print(url.ljust(45), *[mark.ljust(12) for mark in marks])
```

Each dictionary key is a URL you observed. Each value is the set of engines that returned it. The loop prints a presence matrix. `ljust` aligns columns. The URLs and engine memberships are illustrative examples for a synthetic target, not captured results. Replace them with your own observations.

A second short script deduplicates by URL. It uses only the standard library.

```python
from urllib.parse import urlsplit, urlunsplit, parse_qsl, urlencode

TRACKING = {"utm_source", "utm_medium", "utm_campaign", "utm_term", "utm_content"}

def normalize(url):
    parts = urlsplit(url)
    kept = [(k, v) for k, v in parse_qsl(parts.query) if k not in TRACKING]
    return urlunsplit((parts.scheme, parts.netloc, parts.path, urlencode(kept), ""))

raw = [
    "https://example.com/docs/policy.pdf?utm_source=google",
    "https://example.com/docs/policy.pdf",
]
seen = set()
for url in raw:
    clean = normalize(url)
    if clean not in seen:
        seen.add(clean)
        print("Unique:", clean)
    else:
        print("Duplicate:", clean)
```

`normalize` removes common tracking parameters so two links to the same page compare as equal. The `seen` set stores URLs already recorded. The script prints whether each entry is unique or a duplicate. It does not detect two different URLs carrying the same text; that decision stays with you.

If you prefer a shell record of the query conditions, write them as plain text rather than running a search command.

```bash
printf '%s\n' \
  "Query: site:example.com \"release policy\"" \
  "Conditions: en-US signed out" \
  "Date: 2026-11-27" \
  > lab-query-conditions.txt
```

The `printf` command writes four lines to a file. It creates a record, not a search request. Quote the query string so the inner quotation marks are preserved.

## Expected Output

Your outputs are three artifacts. First, a query log with one canonical query and the fixed conditions. Second, a presence matrix with one row per unique URL and one column per engine. Third, a findings note with at least one verified source and a confidence statement.

Illustrative presence matrix, not captured from a live search:

```text
URL                                           Google       Bing         DuckDuckGo
https://example.com/docs/policy.pdf           yes          yes          no
https://example.com/blog/release              yes          yes          yes
https://example.net/commentary                no           no           yes
```

Illustrative finding, not captured from a live source:

```text
The PDF at example.com/docs/policy.pdf was returned by Google and Bing but not by DuckDuckGo at the recorded time and conditions. The blog post at example.com/blog/release appeared in all three engines. Both pages are on the same official domain. Confidence in coverage difference: medium, based on first-page results only. The claim inside the PDF was not corroborated.
```

Your actual output may differ. A result set of zero for `example.com` is a valid outcome. If that happens, record the absence, widen the query by removing the file-type restriction, and repeat. Never write that the page does not exist.

## Interpretation

### What the comparison does and does not show

The matrix is a record of observations, not an explanation. It tells you which URLs appeared on the first result page of each engine at one time under stated conditions. It does not tell you why. A difference can come from crawl timing, partner arrangements, locale handling, or ordinary variation between runs. To move from observation to explanation, you would need repeated runs and documentation about the engines' collection methods. That is beyond the scope of this lab.

A useful habit is to write two sentences after the matrix. The first describes the observation in neutral language. The second lists two plausible explanations and marks them as unconfirmed. This prevents a casual "engine A is better" conclusion from entering the report. [[Indexing-Differences]] gives the full list of causes.

Also remember that a first-page sample is small. A URL absent from the first page may appear on the second. If a conclusion matters, inspect more pages or use an official API where one exists. Keep request rates low and record what you inspected.

Read the matrix as a statement about coverage under fixed conditions. If a URL appears in two engines and not the third, you have observed a coverage difference. You have not proven why. Possible explanations include different crawl schedules, different partner sources, locale effects, and normal result variation. [[Indexing-Differences]] lists these causes.

Count unique publishers, not engines. If all returned URLs trace to the same official domain, you have one publisher. A finding about that publisher's statement is a single-source claim unless you find independent corroboration. The lab deliberately uses a small domain so this limitation is obvious.

The snippet comparison is the most instructive step. A snippet may show older text than the live page, or text drawn from metadata. A mismatch is not proof of an error by the publisher. It is a signal to check an archive, as described in [[Cached-Content]] and [[Archived-Content]]. Record the mismatch as an observation.

Confidence should reflect the evidence. Coverage differences observed once, on the first result page only, deserve medium or low confidence. A claim corroborated by an independent publisher deserves higher confidence. Write the reason next to the rating.

## Limitations

The lab inspects only the first result page of each engine. A URL absent from the first page may appear deeper. Results change over time, so another run may differ. Engines may share underlying providers, so agreement between two engines is not automatically independent. The reserved domain may have little or no content, producing an empty matrix. Snippets are generated text and can be stale. No programming step in this lab proves bias; it only shows differences that must be explained with recorded conditions.

## Cleanup

Close the research browser profile when finished. Delete any temporary screenshots or downloaded files that contain personal data; this lab should not produce any. Keep the query log, presence matrix, and findings note in your lab folder. Do not publish a report that names private individuals. If you used a domain you own, leave its configuration unchanged.

## Review Questions

1. Why must the language and region settings be fixed before comparing engines?
2. What is the difference between a duplicate URL and a duplicate publisher?
3. If one engine returns a page that the others do not, what can you conclude and what can you not conclude?
4. Why is a snippet not a reliable quotation source?
5. How would you rephrase "the page does not exist" correctly after an empty result?
6. What additional evidence would raise your confidence in a claim found in one engine only?

## References

- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Bing Webmaster Tools documentation](https://www.bing.com/webmasters/help/) — Microsoft. Accessed 2026-11-27.
- [DuckDuckGo help pages](https://duckduckgo.com/duckduckgo-help-pages/) — DuckDuckGo. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-27.
- [Verification Handbook](https://verificationhandbook.com/) — European Journalism Centre. Accessed 2026-11-27.
