---
title: Controlled Domain Index Lab
aliases:
  - Index State Comparison Lab
tags:
  - osint
  - google-dorking
  - lab
  - search-mechanics
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Controlled Domain Index Lab

> [!info]+ Key idea
>
> Compare what a search engine shows for a domain you control with what your sitemap and Search Console say. The differences teach indexing limits, false positives, and careful result interpretation.

## Objective

This lab applies [[Indexing-Limitations]] and [[Result-Interpretation]] to a controlled domain. By the end you can:

1. Distinguish a live page from an indexed page.
2. Use `site:` domain and prefix forms for the same domain.
3. Explain why a result list is a sample and not a total.
4. Identify false positives caused by templates and snippets.
5. Confirm indexing claims with URL Inspection.
6. Report findings with explicit limits and confidence.

Only public pages on a domain you control are used. No secret or credential discovery is performed.

## Difficulty

Intermediate. The work is observational. The challenge is resisting the urge to turn a missing result into a claim about the site.

## Prerequisites

- Read [[Search-Engine-Indexing]], [[Indexing-Limitations]], [[False-Positives-Dorking]], and [[site-Operator]].
- A domain you own or a controlled course domain.
- A research browser profile.
- Search Console access is strongly recommended. If absent, mark all indexing conclusions as medium confidence.
- Python 3.8 or later for the note parser.

## Required Tools

- Browser with Google Search access.
- Your domain's sitemap.
- Search Console, if available.
- Python 3.8 or later, standard library only.
- A notes file for queries and observations.

## Environment Setup

Create the folder and a small helper file that records your settings.

```bash
mkdir -p osint-index-lab
cd osint-index-lab
cat > settings.txt <<'EOF'
domain: example-training.edu
prefix: https://example-training.edu/campus/
region: record-your-region
language: record-your-language
date: 2026-11-27
EOF
cat settings.txt
```

Explanation: `mkdir` and `cd` create the folder. The `cat` block writes the settings you will reuse. `cat` prints them back. Replace the sample values with your own before searching.

Create a notes header with Python.

```python
from pathlib import Path

header = "query\tinterface\turl_or_snippet\tclassification\tconfidence\tnote\n"
Path("index_notes.tsv").write_text(header, encoding="utf-8")
print("Created index_notes.tsv")
```

Explanation: the script writes a six-column header for manual entries. Expected output: `Created index_notes.tsv`. No network access occurs.

## Scope and Authorization

In scope:

- Public pages on the controlled domain.
- Sitemaps, robots rules, and Search Console data for that domain.
- Manual searches in a research browser profile.

Out of scope:

- Third-party domains and systems.
- Queries designed to find credentials, private documents, secrets, or vulnerable systems.
- Any direct interaction with the server beyond normal page reads.

> [!warning]+ Absence is not a finding of removal
>
> If a page does not appear in a query, record "not observed in this query". Do not write "removed" or "does not exist" until an authoritative source confirms it.

## Procedure

The comparison has three sources.

```mermaid
flowchart TD
  A["Search results"] --> D["Comparison notes"]
  B["Sitemap inventory"] --> D
  C["Search Console status"] --> D
  D --> E["Classify each difference"]
  E --> F["Write limits and confidence"]
```

The diagram shows that no single source is sufficient. Search results give a public view. The sitemap gives the owner's declaration. Search Console gives the engine's status for pages you own.

1. Read your sitemap and list its URLs in `inventory.csv` with a `url` column.
2. Run `site:yourdomain` and record the URLs you observe in `site_results.csv` with a `url` column.
3. Run the prefix form `site:https://yourdomain/campus/` and note how the set changes.
4. Run a field query such as `site:yourdomain intitle:guide`. Open each result and read the actual HTML title.
5. Run a path query such as `site:yourdomain inurl:campus`. Note whether host words also match.
6. Run a document query `site:yourdomain filetype:pdf` and confirm each result's type.
7. Run a date window around a page you published in a known month. Read the publisher's date.
8. For any suspicious result, apply the classification from [[False-Positives-Dorking]]: noise, lead, source claim, or corroborated claim.
9. Use URL Inspection on three URLs and record the tool's status separately.
10. Append one row to `index_notes.tsv` per query or per notable result.

## Commands and Code

The note parser below reads your TSV file and prints a short summary grouped by classification.

```python
import csv
from collections import Counter
from pathlib import Path

with Path("index_notes.tsv").open(newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle, delimiter="\t"))

counts = Counter(row["classification"] for row in rows)
for label, count in sorted(counts.items()):
    print(f"{label}\t{count}")

print("Low confidence entries:")
for row in rows:
    if row["confidence"] == "low":
        print("  " + row["query"])
```

Explanation: `DictReader` reads the tab-separated file. `Counter` tallies classification labels. The second loop lists queries marked low confidence so you can revisit them.

Expected output: one line per classification with a count, followed by a list of low-confidence queries. This is illustrative and depends on your file.

Dependencies: Python 3.8 or later, standard library only. Installation: none. Errors: a wrong delimiter produces one giant column; confirm the file uses tabs. Limits: the script does not judge correctness. It only organises your notes.

## Expected Output

You should produce:

- `settings.txt` with your controlled domain and recorded settings.
- `inventory.csv`, `site_results.csv`, and `index_notes.tsv`.
- A short written comparison of the three sources.

Your notes should include statements such as "the prefix query returned a different sample from the domain query" or "one result matched only in the snippet and was classified as noise". These are examples of the form your notes should take. They are not captured search results. Write only what you actually observed.

## Interpretation

Answer these questions:

1. Did `site:` return every sitemap URL? What does the official documentation say about completeness?
2. How did the prefix form differ from the domain form?
3. Did `intitle:` results match the real HTML titles?
4. Did `inurl:` match words from the host as well as the path?
5. Which results were false positives, and why?
6. Did Search Console agree with the search results for the three URLs you checked?
7. Which of your statements are observations and which are assessments?

Confidence rules:

- High: page opened and URL Inspection confirms status.
- Medium: page opened, but no Search Console access.
- Low: snippet only, or a result you could not verify.

### Extending the comparison to a second section

Choose a second section of your controlled domain and repeat the three-source comparison. Use a new prefix query, a field query, and a document type query if relevant. Compare the results with that section's sitemap entries. Record the differences without explaining them away.

Test one false positive deliberately. Find a phrase that appears in a site footer and search for it with a body operator. Confirm that many pages match and classify them as structural noise. This exercise makes the limitation visible and teaches you to check template text in future work.

Finish by writing a short statement about what each source contributed. Search results gave a public candidate set. The sitemap gave the owner's declared inventory. Search Console gave authoritative indexing status for pages you own. None of the three alone answers every question. State the date and settings of every query, and note that results change over time.

### Comparing confidence across sources

Write three short paragraphs, one for each source. For search results, state what you observed and why the confidence is limited. For the sitemap, state what the owner declared and why that is different from indexing. For Search Console, state what the authoritative tool reported and for which URLs. Then write one final sentence explaining why you kept the three sources separate rather than merging them.

Finish by describing a decision you changed because of the comparison. Perhaps a page you assumed was missing turned out to be indexed under a canonical URL. Perhaps a result you expected was absent because of a language setting. Naming a changed decision shows that the exercise taught you something beyond the procedure.

### Writing the comparison conclusion

Write a final conclusion with three short sections. The first states what search results contributed and why they are a candidate set. The second states what the sitemap contributed and why an owner's declaration is different from indexing. The third states what Search Console contributed and why it is authoritative only for a domain you can verify.

Then write one paragraph about an assumption you changed during the lab. Perhaps you began by assuming that a sitemap URL would appear in search. Perhaps you assumed that a snippet was a faithful quotation. Naming the changed assumption shows that the exercise changed your understanding rather than confirming what you already believed.

Close with a short statement of limits. The lab did not measure the total size of the index, did not test security, and did not examine third-party systems. It compared three views of a controlled domain at one point in time. Record the date and the settings so a colleague can repeat it.

### Final reflection

Write a short paragraph on the difference between a live page and an indexed page. Use an example from your own notes. Then write a short paragraph on why a sitemap and a search result can disagree without either being wrong. These two reflections capture the main lesson of the lab.

Record the date and settings of every query you kept. State that the comparison covered a controlled domain at one point in time. State that it did not measure the size of an index or test security. These limits belong in the conclusion, not in a footnote.

### One final check

Keep the three source lists in separate files with dates. Do not overwrite an earlier list with a newer one. The value of the exercise is in the comparison across time, which disappears if only the latest view remains.

### A closing reminder

An indexed page and a live page are different observations. Keep them in separate columns of your notes. When they disagree, describe the disagreement rather than choosing one source to trust. That habit is the main skill this lab is designed to teach.

### Final note on evidence

Every URL in your notes should have an access date and a classification. A link without a date is a lead you have not verified. A link with a date and a page you opened is evidence you can cite. Keep those two states distinct in the log so a reviewer can see exactly how much of the result set you confirmed.

## Limitations

- Operators cannot return pages that are not indexed.
- `site:` is a sample, not a total, and is not meaningfully ranked without words.
- Snippets are derived text and can combine content from different sources.
- Language, region, and personalisation change results.
- Date windows use an estimated last-updated date.
- Search Console is authoritative only for domains you can verify.
- This lab does not test security posture.

## Cleanup

1. Keep the notes as a method record, or delete the folder when the exercise ends.
2. Remove internal URLs from any file you intend to share.
3. Close research tabs and clear the research profile if required.
4. Do not alter the live site during this lab.

## Review Questions

1. What is the difference between a live page and an indexed page?
2. Why is a sitemap a better inventory source than `site:`?
3. How can template text create false positives?
4. Why can `inurl:` match a word from the host?
5. What does URL Inspection provide that a search result does not?
6. Why should a missing result never be reported as proof of removal?

## References

- [site: search operator](https://developers.google.com/search/docs/monitor-debug/search-operators/all-search-site) — Google Search Central. Accessed 2026-11-27.
- [Overview of Google search operators](https://developers.google.com/search/docs/monitor-debug/search-operators) — Google Search Central. Accessed 2026-11-27.
- [Snippets](https://developers.google.com/search/docs/appearance/snippet) — Google Search Central. Accessed 2026-11-27.
- [Learn about sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview) — Google Search Central. Accessed 2026-11-27.
- [URL Inspection tool documentation](https://support.google.com/webmasters/answer/9012289) — Google Search Console Help. Accessed 2026-11-27.
- [How Google Search works](https://developers.google.com/search/docs/fundamentals/how-search-works) — Google Search Central. Accessed 2026-11-27.
- [Get started with Search Console](https://developers.google.com/search/docs/monitor-debug/search-console-start) — Google Search Central. Accessed 2026-11-27.
