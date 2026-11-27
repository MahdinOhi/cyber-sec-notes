---
title: inurl and allinurl
aliases:
  - Google URL Operators
  - URL Path Search
tags:
  - osint
  - google-dorking
  - advanced-operators
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# inurl and allinurl

> [!info]+ Key idea
>
> `inurl:` requires a word in the URL of a result; `allinurl:` requires every listed word to be in the URL. Use them to find sections of a site you control and to check your own URL structure.

## Introduction and purpose

A URL (the address of a web page) often describes the page's role. A path such as `/campus/handbook.html` tells you more than the page title alone. `inurl:` searches that address. It is useful when you know the naming convention of a site you are authorized to review.

`allinurl:` is stricter. Every word you supply must appear somewhere in the URL. This helps when a site uses consistent path segments, such as `/news/2025/notice`. It also helps you find pages whose URL says one thing while the content says another, which is a useful self-audit check.

> [!note]+ Terms
>
> URL: the full web address, including scheme, host, path, and optional query. Path: the part after the host, such as `/campus/handbook.html`. Query string: the part after a question mark, used by applications. Slug: the human-readable last part of a path.

## Safety boundary

Use these operators on owned domains, authorised projects, and benign public research. Do not build queries that try to locate administration interfaces, private files, credentials, or vulnerable systems on third-party infrastructure. Finding a path is not permission to access it.

## Technical internals

Google indexes the URL as a field. When you use `inurl:`, the engine checks that field for the given token. It may match the host, the path, or the query string, depending on how the token appears. This breadth is a source of surprises.

```text
URL: https://example-training.edu/campus/handbook.html
  inurl:campus    -> match
  inurl:handbook  -> match
  allinurl:campus handbook -> match
  inurl:edu       -> may match because the host contains edu
```

Key behaviours:

- Tokens are matched after normalisation. Hyphens and underscores may be split into words.
- A word in the host counts. If you want the path only, use a `site:` prefix with a URL prefix form instead.
- `allinurl:` applies to all following words, so keep the group short.
- Google Search Central documents a `site:` prefix form that restricts to URLs beginning with a given string. This is often more precise than `inurl:` for path work.

These operators are not listed in Google Search Central's short debugging table. Confirm behaviour on owned material.

## Syntax and forms

Single path word on your domain:

```text
site:example-training.edu inurl:campus
```

Several path words:

```text
site:example-training.edu allinurl:campus guide
```

Prefix form for a strict path, using documented `site:` behaviour:

```text
site:https://example-training.edu/campus/ "opening hours"
```

Combined with a title operator from [[intitle-and-allintitle]]:

```text
site:example-training.edu inurl:news intitle:notice
```

Do not append ordinary words after `allinurl:` expecting them to apply to the body. They will be treated as URL requirements. Use a separate structure if you need both.

> [!warning+]
>
> A URL word is a naming choice, not a security label. A path segment that looks ordinary can lead to a public page, and a path that looks private can be harmless. Only your authorization decides what you may investigate.

## Practical examples on owned material

Assume `example-training.edu` is yours.

Find all public pages in a section:

```text
site:example-training.edu inurl:campus
```

Find pages whose URL contains both expected segments:

```text
site:example-training.edu allinurl:campus handbook
```

Check a date-based news path:

```text
site:example-training.edu inurl:2025 inurl:news
```

Look for URL drift, where the path says one topic and the page says another:

```text
site:example-training.edu inurl:safety "laboratory procedures"
```

Open each result. If the URL and content disagree, decide whether to fix the URL, add a redirect, or update the content. This is a safe self-audit task.

## Verification and analysis

Use this routine:

1. Define the path segment you expect.
2. Run the query with `site:` and `inurl:`.
3. Compare with the documented `site:` prefix form for the same path.
4. Open results and compare URL with visible content.
5. Record any mismatch in your audit log.

Common errors:

- Matching a word that appears in the host rather than the path.
- Assuming hyphenated words match as a single token.
- Using `allinurl:` with too many segments.
- Treating a URL pattern as evidence about a system's configuration.
- Investigating a third-party path without authorization.

Confidence: a URL match is high confidence about the address string. It is low confidence about the page's meaning or security posture. Read the page.

## Practical implementation

The safe automation target is parsing URLs from a sitemap you own. The Python script below reads a local XML sitemap and lists path segments.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

tree = ET.parse("sitemap.xml")
root = tree.getroot()
namespace = {"s": "http://www.sitemaps.org/schemas/sitemap/0.9"}

lines = []
for loc in root.findall("s:url/s:loc", namespace):
    url = loc.text or ""
    path = url.split("//", 1)[-1].split("/", 1)[-1]
    lines.append(f"{url}\t{path}")

Path("url_paths.txt").write_text("\n".join(lines) + "\n", encoding="utf-8")
print(f"Listed {len(lines)} URLs")
```

Explanation:

- `ElementTree` parses a sitemap in the standard format.
- The namespace dictionary matches the sitemap schema.
- Each URL is split to show the path after the host.
- The script writes `url_paths.txt` for comparison with search results.

Expected output: `Listed N URLs`, where N is the number of entries in your sitemap. This is illustrative.

Dependencies: Python 3.8 or later, standard library only. Installation: none. Errors: a malformed sitemap raises a parse error. Limits: a sitemap is a declaration by the site owner, not a guarantee of indexing.

## Advanced topics

Enterprise self-audit compares sitemap paths with `inurl:` results. Paths that appear in the sitemap but not in search may have indexing problems. Paths that appear in search but not in the sitemap may be orphaned or unintended. Confirm with Search Console.

Multi-source workflows should record whether a search used `inurl:`, `allinurl:`, or a `site:` prefix. They are not equivalent.

Automation limits: do not enumerate third-party URLs with automated queries. Parse your own sitemap instead. Use official interfaces for programmatic access.

## Common mistakes

- Confusing host words with path words.
- Assuming all path segments are indexed as separate tokens.
- Using `allinurl:` with ordinary body words appended.
- Treating a URL as proof of a vulnerability.
- Running path discovery against systems without permission.

## Deeper Study: Addresses as Structure

### What the URL field contains

The address of a page carries several fields: the scheme, the host, the path, and an optional query string. When you use `inurl:`, the engine checks this address as a whole. That means a word in the host can satisfy the operator even if the path has nothing to do with it. This is the source of many confusing results. A search for `inurl:campus` on a domain named `example-campus.edu` may match every page, regardless of topic.

Hyphens and underscores are often normalised into separate words. A path segment such as `field-guide` may be indexed as the tokens `field` and `guide`. This makes `inurl:field` plausible, but you should verify it on owned material. Tokens inside a query string may also be treated differently from path tokens.

Google Search Central documents a `site:` prefix form that restricts results to addresses beginning with a given string. For path-based work on your own site, that documented form is often more precise than `inurl:`. Use it when you need a strict section boundary.

### Reading a URL as a claim

A path is a naming choice by the site owner, not a security label. A path that contains the word `public` does not guarantee that the page is safe to cite, and a path that looks technical does not indicate a vulnerability. Treat the address as metadata about organisation, not as evidence about configuration.

This matters for ethics. A researcher who sees an interesting path on a third-party domain may be tempted to probe it. That is out of scope. Authorization, not naming, decides what you may investigate. Address-based operators are used here on owned domains and controlled material only.

### Detailed scenarios on owned material

Scenario one: finding a section. Search `site:example-training.edu inurl:campus`. Open the results and note whether all are actually in the campus section. If pages from elsewhere appear, the word may be in the host or in a link anchor rather than the path.

Scenario two: two path segments. Search `site:example-training.edu allinurl:campus handbook`. Compare with `site:example-training.edu inurl:campus`. The stricter form should be a subset. If it is empty, try the documented `site:` prefix form instead.

Scenario three: checking a date-based path. On a site that uses paths like `/news/2025/`, search `site:example-training.edu inurl:2025 inurl:news`. Confirm the pages are really from that section and year by reading their visible dates.

Scenario four: detecting drift. Search `site:example-training.edu inurl:safety "laboratory procedures"`. If a page with a safety path does not contain the expected phrase, decide whether to update the path, the content, or neither. This is a safe consistency check on your own material.

### Method and reproducibility

Record the exact URL or prefix you used. A trailing slash can change the result set. Record whether you used `inurl:`, `allinurl:`, or the documented `site:` prefix form. They are not interchangeable.

Use a sitemap as your inventory. Parse the paths locally and compare with the candidate set you observed. Differences tell you about indexing or naming, not about security. Confirm with Search Console for pages you own.

Never treat an address as proof of a system property. If you want to know how a server is configured, use authorized administrative tools, not a search query.

### Questions readers ask

Does `inurl:` include the host? It can match words anywhere in the address, including the host. Be aware of this when the domain name contains common words.

How are hyphens handled? Usually as separators, but verify on owned material.

Can I use `allinurl:` with body words? No. All following words become address requirements. Use a separate phrase.

Is `inurl:` documented? It is not in Google Search Central's short debugging table. Verify before relying on it.

Which form is most precise for a section? The documented `site:` prefix form with a full path.

Can this find a hidden admin page on a third-party site? That is outside the scope of this vault. Do not attempt it.

## Casebook: Address Field Scenarios

1. Finding a section. `site:example-training.edu inurl:campus` samples pages with that address word. Interpretation: the word may come from the host.

2. Two path segments. `site:example-training.edu allinurl:campus handbook` is stricter. Compare with the single-word version. Interpretation: stricter forms can hide pages.

3. A strict prefix instead. `site:https://example-training.edu/campus/` uses documented behaviour. Interpretation: this is more precise than `inurl:` for paths.

4. Hyphenated paths. A path `field-guide` may be indexed as two tokens. Interpretation: verify tokenisation on owned pages.

5. A date path. `site:example-training.edu inurl:2025 inurl:news` finds a news section. Interpretation: read the visible date too.

6. URL drift. A page with a safety path does not contain the expected phrase. Interpretation: decide whether to update the path or the content.

7. A tempting third-party path. A path looks interesting on a site you do not own. Stop. Interpretation: authorization, not naming, decides scope.

8. Comparing with a sitemap. Parse paths locally and compare with observed results. Interpretation: differences are indexing or naming leads.

Common questions: does `inurl:` include the host? It can. Is it documented? Not in the short table. Should I use `allinurl:` with body words? No. Is a path a security label? No. What is the precise alternative? A documented `site:` prefix.

## Case Review: Address Field Problems

1. A word from the host matches. Query `inurl:campus` on a domain with campus in its name. Every page may match. Use a URL prefix instead.

2. `allinurl:` is empty. Two path words are required but only one is present. Test each word with `inurl:` first.

3. A hyphenated path is split into tokens. `inurl:field` may match `field-guide`. Verify on your own pages.

4. A query string contains the word. The address matched but the path did not. Decide whether that is useful.

5. A section is wider than expected. Use the documented `site:` prefix form with a full path.

6. A page's path and content disagree. On your own site, decide whether to update the path or the content.

7. A sitemap lists paths the query misses. This is an indexing lead, not a removal.

8. A result appears outside the path you wanted. Check whether the word came from the host or an anchor.

9. A date path is tested. Read the visible date as well as the address.

10. A colleague uses `allinurl:` where you used `inurl:`. Compare the forms before comparing results.

11. A path looks interesting on a third-party site. Stop. Authorization, not naming, decides scope.

12. An address is treated as a security label. It is not. A path says how a site is organised.

13. A trailing slash changes the result set. Record the exact prefix string.

14. An old path still appears after a redesign. Consider a redirect on your own site.

15. A reported result is only a snippet. Open the page before citing it.

Takeaway: address operators find structure. They do not establish meaning or security. Use the documented prefix form when you need precision.

## Extended Case Study: Address Structure and Its Limits

A site owner wants to understand how the public site is organised from the point of view of a search engine. This case study shows how address operators help and why they must not be read as security signals.

The analyst begins by parsing the site's sitemap locally. Each URL is split into a host and a path. The path segments form a rough map of sections. This local map is the inventory. She then runs `site:example-training.edu inurl:campus` and compares the observed pages with the local map. Some pages match because they are in the campus path. Others match because the word campus appears in the host or in a query string. The analyst opens them and notes where the word actually occurs.

She tries the stricter `allinurl:campus handbook`. The result set shrinks. Pages that remain have both words in the address. This is useful for a site with consistent path naming, but it is fragile: one segment renamed breaks the pattern. The analyst records the exact paths she tested.

For a deeper section, she prefers the documented `site:` prefix form: `site:https://example-training.edu/campus/ "opening hours"`. This uses a full address prefix rather than a word anywhere in the address. It is more precise and easier to explain in a report. She notes that the prefix is a literal string, so the `www` form and the bare-host form are different.

A consistency check follows. A page with a safety path does not contain the expected procedures. The analyst does not treat this as a vulnerability. It is a content-organisation issue on her own site. She decides whether to update the path, update the content, or leave both as they are.

The analyst also encounters an interesting-looking path on a third-party site during a separate search. She stops. The naming of a path is not permission to investigate it. Address operators are used here only on owned domains and controlled material. This boundary is part of the method, not an afterthought.

In the report, the analyst states which address words were observed and which were absent from the candidate set. She does not claim that a path reveals how a server is configured. She does not count pages. And she records that the operators used here are not listed in Google Search Central's short debugging table, so the exact behaviour was verified on owned material before use.

## Additional Practice: Mapping a Path Structure

A path map exercise uses a sitemap you own. Parse the URLs and list the path segments. Choose one segment that marks a section, such as campus. Run `site:yourdomain inurl:campus` and compare the observed URLs with your map.

When a word from the host causes a match, note it. The address field includes the host, so a domain name with a common word can make `inurl:` too broad. For a strict section check, prefer the documented `site:` prefix form with a full path, such as `site:https://yourdomain/campus/`.

Try the stricter `allinurl:` form with two segments and compare. It should be a subset. Pages that disappear may still be relevant; they simply lack one word in the address. Decide which form answers your question, and record the exact string.

Treat a path as an organisational choice, not a security label. On a third-party domain, an interesting-looking path is not permission to investigate it. The method is for owned domains and controlled material. In your notes, state that these operators are not listed in Google Search Central's short debugging table and that you verified them on known content.

## Additional Practice: Address Operator Verification

Before using address operators in a real audit, verify them on a page whose address you know. Pick a public page with a clear path segment. Run `inurl:` with that segment and confirm the page appears. Run `allinurl:` with two segments and confirm the page still appears. If either check fails, note the date and the exact query shape. The operator may have been ignored, or the tokenisation may differ from your expectation.

Repeat the check with a hyphenated segment. A path such as `field-guide` may be indexed as two tokens. Test both `inurl:field` and `inurl:field-guide` on your own page. Record which form works. This small experiment saves time later because you will know how the engine treats punctuation in addresses.

Also test the documented `site:` prefix form with the same path. Compare it with the word-based form. The prefix form is usually more precise because it checks the beginning of the address rather than a token anywhere. In a report, prefer the form whose behaviour you have verified and can explain in one sentence.

The last verification concerns scope. If a query returns pages outside the section you wanted, inspect those addresses. The matching word may come from the host or from a query string. Adjust the query rather than ignoring the extra results. A result list you cannot explain is not a finished result set.

## Related notes

- [[intitle-and-allintitle]]
- [[intext-and-allintext]]
- [[site-Operator]]
- [[Search-Engine-Indexing]]
- [[Defensive-Self-Audit]]
- [[Query-Refinement]]

## References

- [Refine Google searches](https://support.google.com/websearch/answer/2466433) — Google Search Help, 2025. Accessed 2026-11-27.
- [site: search operator](https://developers.google.com/search/docs/monitor-debug/search-operators/all-search-site) — Google Search Central. Accessed 2026-11-27.
- [URL structure](https://developers.google.com/search/docs/crawling-indexing/url-structure) — Google Search Central. Accessed 2026-11-27.
- [Learn about sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview) — Google Search Central. Accessed 2026-11-27.
- [How Google Search works](https://developers.google.com/search/docs/fundamentals/how-search-works) — Google Search Central. Accessed 2026-11-27.
- [Get started with Search Console](https://developers.google.com/search/docs/monitor-debug/search-console-start) — Google Search Central. Accessed 2026-11-27.
