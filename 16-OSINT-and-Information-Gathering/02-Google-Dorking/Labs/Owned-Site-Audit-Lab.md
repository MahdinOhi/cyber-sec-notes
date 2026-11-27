---
title: Owned Site Audit Lab
aliases:
  - Public Exposure Self-Audit Lab
tags:
  - osint
  - google-dorking
  - lab
  - defense
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Owned Site Audit Lab

> [!info]+ Key idea
>
> Audit the public footprint of a domain you own using search operators, a sitemap, robots rules, and Search Console. Record what is indexed and what you expected, without looking for secrets.

## Objective

This lab applies [[Defensive-Self-Audit]] to a domain you control. By the end you can:

1. Define a written scope for an authorized audit.
2. Build an inventory from a sitemap you own.
3. Collect a candidate set with documented operators.
4. Check robots.txt and `noindex` signals.
5. Confirm indexing status with Search Console where you have access.
6. Write findings that separate observation from proposed action.

The audit covers public pages and published documents only. It does not include credential or secret discovery.

## Difficulty

Intermediate. You need a domain you own and, ideally, Search Console access. If you lack those, use a controlled course site and omit the Search Console step.

## Prerequisites

- Read [[Defensive-Self-Audit]], [[Search-Engine-Indexing]], and [[site-Operator]].
- Ownership or written authorization for the target domain.
- A research browser profile.
- Python 3.8 or later for the local comparison script.
- Optional: Search Console access for the domain.

## Required Tools

- Browser with Google Search access.
- Access to your domain's `robots.txt` and sitemap.
- Search Console, if available.
- Python 3.8 or later, standard library only.
- A spreadsheet or editor for the findings table.

## Environment Setup

Create a working folder and a sitemap file if your site does not already have one. The example uses a minimal sitemap you would place on your own domain.

```bash
mkdir -p osint-audit-lab
cd osint-audit-lab
cat > sitemap_example.txt <<'EOF'
https://example-training.edu/
https://example-training.edu/campus/handbook.html
https://example-training.edu/campus/guide.html
https://example-training.edu/news/notice.html
EOF
wc -l sitemap_example.txt
```

Explanation: `mkdir` and `cd` create the folder. The `cat` block writes a text file listing owned URLs. `wc -l` should print `4`. In a real audit, download or read your actual sitemap instead of this sample.

Create a findings table header.

```python
from pathlib import Path

header = "url\tquery\tclassification\tevidence\tdate\tproposed_action\n"
Path("findings.tsv").write_text(header, encoding="utf-8")
print("Created findings.tsv")
```

Explanation: the script writes a six-column header. Expected output: `Created findings.tsv`. No network call occurs.

## Scope and Authorization

In scope:

- The domain you own and its subdomains you control.
- Public HTML pages and public published documents.
- Search results, sitemaps, robots rules, and Search Console data for that domain.

Out of scope:

- Third-party domains.
- Any query intended to find credentials, private documents, secrets, or vulnerable systems.
- Login-protected areas, even if you have an account.
- Direct testing of servers or applications.

> [!warning+] If you find unexpected public material
>
> Record the URL, the query that surfaced it, and the date. Do not copy the content into a report. Do not share it widely. Follow your organisation's incident process and use documented removal tools.

## Procedure

Follow the audit flow.

```mermaid
flowchart TD
  A["Write the scope"] --> B["Read the sitemap"]
  B --> C["Run site and field queries"]
  C --> D["Open each candidate page"]
  D --> E["Check robots and noindex"]
  E --> F["Confirm with Search Console"]
  F --> G["Classify and record findings"]
```

1. Write a scope statement in your notes. Name the domains, material types, methods, and output.
2. List your sitemap URLs in a local CSV with a `url` column.
3. Run a domain query: `site:yourdomain`. Record a sample of URLs. Do not count them as a total.
4. Run a prefix query for a section: `site:https://yourdomain/campus/`. Note how the set differs.
5. Run a document type query: `site:yourdomain filetype:pdf`. Open each result and confirm the type.
6. Run a statement check with an exact phrase from a current public page. Confirm the page says what you intend.
7. Read your `robots.txt` and note any disallowed paths.
8. Inspect one page for a `noindex` meta tag or header, if your policy uses one.
9. If you have Search Console access, use URL Inspection on three URLs: one expected, one stale, and one from the search results. Record the tool's status separately from the search observation.
10. Classify each finding as expected, stale, duplicate, unexpected, or unverified.
11. Propose an action for each finding that needs one, using documented removal options.

## Commands and Code

The comparison script reads two CSV files and prints the differences. Fill `inventory.csv` from your sitemap and `site_results.csv` from the URLs you observed.

```python
import csv
from pathlib import Path

def read_urls(path):
    with Path(path).open(newline="", encoding="utf-8") as handle:
        return {row["url"].strip() for row in csv.DictReader(handle)}

expected = read_urls("inventory.csv")
observed = read_urls("site_results.csv")

for url in sorted(expected - observed):
    print("IN_INVENTORY_ONLY\t" + url)
for url in sorted(observed - expected):
    print("OBSERVED_ONLY\t" + url)
print(f"Totals: inventory={len(expected)} observed={len(observed)}")
```

Explanation: `read_urls` returns a set from a CSV with a `url` column. Set differences print URLs present in only one list. A URL in the second output is not necessarily a problem; it may be a page you forgot to inventory. A URL missing from the observed list does not prove it was removed.

Expected output: one line per differing URL with a label, then a totals line. This is illustrative and depends on your files.

Dependencies: Python 3.8 or later, standard library only. Installation: none. Errors: a missing `url` column raises a key error. Limits: the script compares lists you supply; it does not query Google.

## Expected Output

You should produce:

- A scope statement.
- `inventory.csv` and `site_results.csv`.
- `findings.tsv` with one row per URL you examined.
- A short summary separating observed facts from proposed actions.

A finding entry might read: "The page /campus/guide.html is indexed and contains the 2026 wording." That is an observation. A separate line might read: "Review the 2024 page and decide whether to update or remove it." That is a proposed action. Keep them separate.

## Interpretation

Answer these questions:

1. Did `site:` return all sitemap URLs? What does Google Search Central say about this?
2. Did the prefix query reveal pages the broad query hid?
3. Were all `filetype:` results really the expected type?
4. Did any page contain a `noindex` rule or a canonical tag pointing elsewhere?
5. Did Search Console agree with the search results? Where did it differ?
6. Which findings are observations and which are assessments?

Confidence guidance: a URL you opened is a direct observation. A search result is a candidate. Search Console is authoritative for indexing status on your own domain.

### Extending the audit to a second period

Repeat the query set one week later with the exact same strings and settings. Compare the two observation lists. A page that appeared in the first run and not the second is not automatically removed. Check indexing with Search Console and consider crawling and ranking changes. Record both observations separately.

Review your classification column. If most findings are marked expected, check whether your queries were too narrow. Try one broader domain query and one prefix query for a different section. A useful audit should reveal something you did not expect, such as a duplicate URL or a stale page.

Write a final paragraph that separates what you observed from what you propose to change. Do not describe the audit as a security test. It is an inspection of public indexing and content consistency on a domain you own. State that you did not look for credentials, private documents, or vulnerable systems, and that all queries stayed within scope.

### Auditing the audit

Review your own method as if a colleague had written it. Are the queries recorded exactly? Are the dates and settings present? Did you open every page you classified? Did you separate observations from proposed actions? Did you avoid searching for secrets? If any answer is no, fix the report before submitting it. An audit that cannot be reviewed is not a useful audit.

Add one short paragraph about what the audit did not cover. It did not check server configuration. It did not test access controls. It did not measure how many pages the site contains. Stating these limits prevents a reader from treating a public-indexing review as a security assessment.

### Handing over the audit

Imagine a colleague must repeat this audit next month without speaking to you. Write the handover they would need. List the frozen queries, the exact domains, the settings, the CSV column names, and the classification vocabulary. State which steps were manual and which were local scripts. State that Search Console was used only for pages you own.

Add a paragraph about the first thing the colleague should check when results differ. The answer is the settings and the date, not the content. A changed result set may reflect recrawling or a regional setting. Only after comparing those should they investigate the site.

Add a paragraph about what to do with an unexpected finding. Record the URL, the query, and the date. Do not copy the content into the report. Restrict access and follow the incident process. Confirm any remediation with an authoritative tool before marking the finding closed.

### Closing the loop

Confirm that each finding has an observation, a classification, and a separate proposed action. A finding with an action but no observation is an assumption. A finding with an observation but no classification is unanalysed. Both need work before the report is complete.

State the date and exact query strings beside every finding. Note that a frozen query set re-run on a schedule turns a one-time review into a program. Note that remediation is complete only when an authoritative check confirms the intended state. These two sentences make the audit repeatable.

### One final check

Re-run a single domain query after you finish the report and compare it with your saved list. A difference does not by itself mean the site changed. Record the date and treat the earlier list as a historical observation.

### A closing reminder

The audit is a record of what was publicly visible on a given date. It is not a permanent statement about the site. Store the queries, the observations, and the dates together so the next review starts from evidence rather than memory.

## Limitations

- `site:` is not exhaustive and does not rank results meaningfully without words.
- A missing URL may be a retrieval limit, not a removal.
- Snippets are derived text and may combine parts of a page.
- Archived and live pages can differ.
- This lab does not assess security. It assesses public indexing.
- Without Search Console access, indexing conclusions remain medium confidence.

## Cleanup

1. Do not change the live site as part of this lab unless your organisation has approved the change.
2. Store `findings.tsv` according to your data retention policy.
3. Remove any internal URLs from files you plan to share.
4. Close research tabs and clear the research profile if required.

## Review Questions

1. Why must the audit start with a scope statement?
2. Why is a sitemap a better inventory than `site:`?
3. What is the difference between crawling rules and indexing rules?
4. Which tool gives an authoritative indexing status for a page you own?
5. Why should observations and proposed actions be recorded separately?
6. What should you do if a search surfaces unexpected public material?

## References

- [site: search operator](https://developers.google.com/search/docs/monitor-debug/search-operators/all-search-site) — Google Search Central. Accessed 2026-11-27.
- [Overview of Google search operators](https://developers.google.com/search/docs/monitor-debug/search-operators) — Google Search Central. Accessed 2026-11-27.
- [Introduction to robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro) — Google Search Central. Accessed 2026-11-27.
- [noindex](https://developers.google.com/search/docs/crawling-indexing/block-indexing) — Google Search Central. Accessed 2026-11-27.
- [Learn about sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview) — Google Search Central. Accessed 2026-11-27.
- [Get started with Search Console](https://developers.google.com/search/docs/monitor-debug/search-console-start) — Google Search Central. Accessed 2026-11-27.
- [URL Inspection tool documentation](https://support.google.com/webmasters/answer/9012289) — Google Search Console Help. Accessed 2026-11-27.
