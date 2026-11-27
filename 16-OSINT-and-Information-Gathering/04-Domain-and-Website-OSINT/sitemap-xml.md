---
title: sitemap.xml
aliases:
  - XML Sitemap
  - Sitemap Protocol
tags:
  - osint
  - website
  - discovery
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# sitemap.xml

> [!info]+ Key idea
>
> A sitemap is a public file that lists pages a publisher wants crawlers to find. An analyst reads it as a self-declared inventory of a site. It reveals structure and update dates, but it is incomplete by design and must never be treated as a full list of every page.

A sitemap is one of the most useful public files on a website. It is usually named `sitemap.xml` and placed at the site root, although the `Sitemap` directive in [[robots-txt]] can point anywhere. Search engines use it to discover pages. Analysts use it to learn what the publisher considers important, when pages were last changed and how the site is organised. This note explains the sitemap protocol, the XML structure, the ways to read it and the limits of the evidence. See also [[Public-Website-Structure]] and [[Website-Metadata]].

## 1. Fundamentals: definition, purpose and importance

The sitemap protocol is a simple XML format for listing URLs. It was created in 2005 by several search engine companies and is documented at sitemaps.org, currently at version 0.9. A sitemap does not force a crawler to index a page. It only makes discovery easier.

A basic sitemap contains a `<urlset>` element. Inside it, each `<url>` element holds a `<loc>` element with the absolute URL. Optional elements add detail. `<lastmod>` states when the page was last changed. `<changefreq>` suggests how often it changes. `<priority>` ranks the page from 0.0 to 1.0 relative to other pages on the same site. Search engines treat the last two as hints and often ignore them.

Why does this matter for OSINT? A sitemap is a self-published inventory. It can reveal pages that are hard to find by browsing, such as old documentation, annual reports, press releases or regional subsites. The `<lastmod>` values provide a timeline. A page whose last modification date changes across captures may indicate a redesign or a policy update. The file also shows which language versions and sections the publisher maintains.

Terminology. An XML element is a named block delimited by tags such as `<loc>` and `</loc>`. An XML namespace is a URI that identifies the vocabulary; sitemaps use `http://www.sitemaps.org/schemas/sitemap/0.9`. A sitemap index is a file that points to several sitemap files. A W3C datetime is the date format used by `<lastmod>`, for example `2026-11-27T10:30:00+00:00`.

Consider a small example. A site lists three URLs. The about page has no last modification date. The news page has a recent date and high priority.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.test/</loc>
  </url>
  <url>
    <loc>https://example.test/about</loc>
    <lastmod>2026-03-12</lastmod>
  </url>
  <url>
    <loc>https://example.test/news</loc>
    <lastmod>2026-11-20T09:15:00+00:00</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.8</priority>
  </url>
</urlset>
```

The example shows that dates may be a plain date or a full timestamp. Both are valid.

## 2. Technical internals: structure, discovery and limits

A sitemap must use absolute URLs, including the scheme and host. Relative URLs are invalid. The protocol limits a single sitemap file to 50,000 URLs and 50 megabytes of uncompressed data. Larger sites use a sitemap index, which is an XML file with `<sitemapindex>` as its root. Each child `<sitemap>` element has a `<loc>` pointing to a sitemap file and an optional `<lastmod>`.

A sitemap index looks like this:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <sitemap>
    <loc>https://example.test/sitemap-news.xml.gz</loc>
    <lastmod>2026-11-20</lastmod>
  </sitemap>
  <sitemap>
    <loc>https://example.test/sitemap-docs.xml</loc>
    <lastmod>2026-10-02</lastmod>
  </sitemap>
</sitemapindex>
```

Files may be compressed with gzip, which search engines support and which reduces transfer size. The `.gz` extension is a clue but the server must also send the correct content encoding.

Discovery follows a predictable order. A crawler first reads robots.txt and looks for a `Sitemap:` line. If present, it fetches that URL. If not, it tries common locations such as `/sitemap.xml`, `/sitemap_index.xml` and `/sitemap_index.xml.gz`. An HTML `<link rel="sitemap">` element in the home page is another hint. Submitting a sitemap through a search engine's webmaster tool is a private channel that an outside analyst cannot see.

The `<lastmod>` value is a claim by the publisher. It may reflect a content edit, a template change, a build timestamp or an automated regeneration. A site that regenerates its sitemap every night will report new dates for unchanged pages. Analysts must treat `<lastmod>` as a source claim and verify it against archived captures in [[Public-Web-Archives]] before treating it as a real change date.

Search engines accept formats other than XML. RSS 2.0, Atom 1.0 and plain text lists of URLs are documented alternatives in the protocol. XML remains the common case. Some sites publish a human-readable HTML sitemap for visitors; that is a different artefact and should be labelled separately.

The following diagram shows the relationship between robots.txt, a sitemap index and individual sitemap files.

```mermaid
flowchart TD
  A["robots.txt Sitemap directive"] --> B["Sitemap index"]
  C["Common path guess"] --> B
  B --> D["News sitemap gz"]
  B --> E["Documentation sitemap"]
  D --> F["URL entries with lastmod"]
  E --> F
  F --> G["Analyst inventory"]
```

The diagram explains that discovery and content are separate steps. A found index does not guarantee that every child file is reachable.

## 3. Verification and analysis: reliability and false positives

A sitemap is a self-declared list. Its reliability depends on how carefully the publisher maintains it. Large sites often generate sitemap files automatically from a content management system, which improves coverage but can also export stale entries. Small sites often update the file by hand and forget it.

Common false positives follow. A `<lastmod>` date may be a build timestamp rather than a content edit. A `<priority>` value of 1.0 does not mean the page is important to an attacker; it is a crawler hint. A listed URL may now return a redirect or a 404 page. A sitemap may include pages that require a login, which are not public. A sitemap from a development template may list paths that no longer exist.

Corroboration is essential. Check whether each important URL returns a public response, but do so slowly and only within scope. Compare the URL list with search results from the site operator. Compare the file with archived captures to see how the inventory changed. Compare hostnames in the sitemap with [[Certificate-Transparency]] records and [[Subdomain-Discovery]] results. Agreement across sources raises confidence.

Analysts should classify statements. Observed fact: the sitemap contained a URL with a stated lastmod value at a stated time. Source claim: the publisher says the page changed on that date. Corroborated finding: an archived capture also changed near that date. Analytical assessment: the site probably runs an automated publishing workflow. Unverified assumption: the page contains sensitive material. Do not make the last claim.

Privacy and ethics matter. A sitemap is public, but it can list pages about people or internal projects. Analysts should not use it to locate private individuals or to collect personal data. If a sitemap reveals a path that looks like an internal document store, record the observation and stop. Do not fetch content that is not plainly public.

A reputation flag or geolocation result has no place in a sitemap analysis. The file describes content organization, not trustworthiness. Keep the two domains separate in reports.

## 4. Practical implementation: commands and code

These examples read a sitemap from an owned or authorized domain. All output below is illustrative and was not captured in this environment. Commands are `NOT_TESTED`.

Fetch the file and inspect the first lines:

```bash
curl -sS -L https://example.test/sitemap.xml | head -n 40
```

The `-L` flag follows redirects. `head` limits the output. Expected output is an XML declaration and a `<urlset>` or `<sitemapindex>` root. Common errors include an HTML error page, a gzip file that needs decompression and a certificate failure. Use `curl --compressed` only when the server advertises compression correctly.

To check whether robots.txt names a sitemap:

```bash
curl -sS https://example.test/robots.txt | grep -i '^sitemap:'
```

The `-i` flag makes the search case insensitive. An empty result means the sitemap must be guessed or found through another source.

Python can read a local sitemap file and list the URLs with their modification dates. This script uses only the standard library and performs no network access.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

NS = {"sm": "http://www.sitemaps.org/schemas/sitemap/0.9"}

def read_sitemap(path):
    root = ET.parse(path).getroot()
    if root.tag.endswith("sitemapindex"):
        return [node.findtext("sm:loc", namespaces=NS) for node in root.findall("sm:sitemap", NS)]
    return [node.findtext("sm:loc", namespaces=NS) for node in root.findall("sm:url", NS)]

for url in read_sitemap(Path("sitemap.xml")):
    print(url)
```

The objective is to extract URLs without hard-coding indentation or formatting. `ElementTree.parse` reads the XML. The namespace dictionary lets `findall` match elements with the sitemap namespace. `findtext` returns the text of a child. Expected output is one absolute URL per line. Common errors include a malformed XML document, which raises `ParseError`, and a namespace mismatch that returns an empty list. The limit is that this simplified function does not recurse into child sitemaps; a production tool would follow each index entry.

A second script adds date reporting for a regular sitemap:

```python
import xml.etree.ElementTree as ET
from pathlib import Path

NS = {"sm": "http://www.sitemaps.org/schemas/sitemap/0.9"}
root = ET.parse(Path("sitemap.xml")).getroot()
for url_node in root.findall("sm:url", NS):
    loc = url_node.findtext("sm:loc", namespaces=NS) or ""
    lastmod = url_node.findtext("sm:lastmod", namespaces=NS) or "no date"
    print(f"{lastmod:28} {loc}")
```

The f-string pads the date column for readability. Expected output is a two-column listing. The limit is that dates are printed as claims, not verified facts.

## 5. Advanced: automation, OPSEC and enterprise self-audit

Automation for sitemaps should be conservative. Store the raw file, the retrieval time and a hash. When an index points to child files, fetch them with delays and keep one record per URL. Deduplicate URLs, because a site may list the same page in several sitemaps. Record the difference between the previous and current URL sets; additions and removals are useful change signals.

Multi-source workflows combine sitemaps with [[Public-Web-Archives]] and [[Public-Website-Structure]]. A page present in the sitemap but never archived may be new or blocked. A page archived many times but absent from the sitemap may be legacy or deliberately unlisted. Compare the hostnames with DNS records from [[dig-Command]]. Any conclusion remains an assessment until corroborated.

Operational security is simple. Fetching a sitemap is a direct request that may be logged. Use a research profile and a low request rate. Do not fetch thousands of listed URLs in a short period; that moves from collection to scraping and may violate terms.

Enterprise self-audit uses the same method on owned domains. Check that the sitemap lists the intended canonical URLs, that lastmod values are meaningful, that no staging hostnames are included and that the `Sitemap` directive in robots.txt points to the correct file. A common mistake is publishing a sitemap generated from a staging environment, which exposes internal hostnames. Another is listing URLs that redirect, which wastes crawl budget and confuses analysts.

Common mistakes and misconceptions. A sitemap is not a security boundary. It does not list every page. It does not prove ownership. It does not guarantee that a page is current. Search engines may index pages that are not in the sitemap. These points belong in any report that uses sitemap evidence.

> [!warning]+ Boundaries
>
> Use public, owned or authorized sitemaps only. Do not fetch unlisted or protected paths discovered through a sitemap. Record sitemap data as a publisher claim. A date or priority value is not proof of a real change or of importance to an attacker.

## 6. Historical background and evolution

The sitemap protocol was proposed in 2005 by several search engine companies as a common way to tell crawlers about available pages. Before that, discovery depended almost entirely on following links from a small set of seed pages. Deep pages in large sites could remain invisible for months. The protocol gave publishers a direct channel.

Version 0.9 has remained the published version for many years. Search engines have added their own extensions, such as image, video and news sitemaps, which use additional namespaces. Google also accepts plain text, RSS and Atom sitemaps. The core XML format is stable, which makes it a reliable subject for teaching.

## 7. Components and responsibilities

| Element | Purpose | Analyst interpretation |
|---|---|---|
| `<urlset>` | Root of a normal sitemap | Declares a URL inventory |
| `<url>` | One entry | One declared page |
| `<loc>` | Absolute URL of the page | Primary fact to record |
| `<lastmod>` | Publisher's change date | A claim to verify |
| `<changefreq>` | Suggested crawl frequency | Hint, often ignored |
| `<priority>` | Relative rank within the site | Hint, not importance to attackers |
| `<sitemapindex>` | Root of an index file | Points to child sitemaps |

The table separates facts from hints. Only `<loc>` is a direct inventory statement.

## 8. Common mistakes and misconceptions

A frequent mistake is treating `<lastmod>` as a verified change date. Automated builds often refresh every date each night. Before using a date, compare it with an archived capture or a public changelog.

A second mistake is assuming the sitemap lists all public pages. It lists pages the publisher chose to include. Search engines may index unlisted pages found through links.

A third mistake is treating `<priority>` as a measure of business importance. It is a relative crawl hint and has no security meaning.

## 9. Worked scenario

An analyst saves a site's sitemap in January and again in June. A comparison shows four new URLs and two removals. One new URL is a documentation page about a product that was announced in May. The analyst checks an archived capture and finds the page first appeared in late April. The report records the URL addition as an observed change and the product link as corroborated by the announcement. The exact publish date remains labelled unknown.

## Supplementary discussion

### Reading a sitemap index

A large site usually publishes an index rather than one file. Read the index first and list each child sitemap with its lastmod value. Then decide which child files matter for the question. A news sitemap may be relevant for a timeline question while a product sitemap is not. Fetching only the relevant children reduces load and keeps the evidence focused.

When a child file is compressed, save the compressed bytes and the decompressed text. Record both hashes. A future reviewer can then confirm that the decompression did not change content.

### Element reliability

| Element | Reliability | Reason |
|---|---|---|
| loc | High for declaration | Absolute URL supplied by publisher |
| lastmod | Medium | Often generated automatically |
| changefreq | Low | Hint ignored by many crawlers |
| priority | Low | Relative and often ignored |
| sitemapindex loc | High for discovery | Points to child file |

### A longer worked case

An analyst compares two saved sitemaps for an owned site. The January file lists thirty URLs. The June file lists thirty-four. Four URLs are new and none were removed. The new URLs sit under a documentation path that the site's navigation did not show in January.

One new URL includes a lastmod date in May. The analyst queries an archive and finds the page captured first in late April. The date discrepancy is recorded as a conflict between two sources rather than resolved by guessing which is correct. A public release note from May mentions the documentation set, which supports the timing of the addition.

The analyst writes the finding as an assessment that the documentation section was introduced in the spring. The exact publication date is labelled unknown. The report lists both sitemap files with their retrieval times and hashes.

### Defensive perspective

A sitemap is a public inventory. Review it for staging hostnames, old URLs and paths that require authentication. If the site uses automatic generation, check that the generator produces meaningful lastmod values rather than the build time. Confirm that the robots.txt sitemap directive points to the same file that the site publishes.

A useful audit compares the sitemap with the public link graph. Pages that appear in navigation but not in the sitemap may be intentionally excluded. If that is not intentional, search engines may discover them late.

## Glossary
- Sitemap: A public file listing pages a publisher wants crawlers to find.
- Namespace: A URI that identifies the vocabulary used in an XML document.
- Sitemap index: A file that points to several sitemap files.
- W3C datetime: A standard date and time format used in lastmod values.
- Absolute URL: An address that includes the scheme and host.
- Gzip: A compression format supported for sitemap files.
- Priority: A relative crawl hint with no security meaning.
- Lastmod: A publisher claim about when a page changed.

## Review questions
1. Is lastmod a verified change date?

   Answer: No. It is a publisher claim often generated by builds.
2. What is the difference between a sitemap and an index?

   Answer: An index points to child sitemap files.
3. Does a sitemap list every public page?

   Answer: No. It lists pages the publisher chose to include.

## References

- [Sitemaps.org — Protocol, version 0.9](https://www.sitemaps.org/protocol.html) — Sitemaps.org. Accessed 2026-11-27.
- [Google Search Central — Build and submit a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap) — Google. Accessed 2026-11-27.
- [RFC 9309 — Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309) — IETF. September 2022. Accessed 2026-11-27.
- [W3C — Date and Time Formats](https://www.w3.org/TR/NOTE-datetime) — W3C. Accessed 2026-11-27.
- [Python documentation — xml.etree.ElementTree](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation. Accessed 2026-11-27.
- [curl documentation](https://curl.se/docs/) — curl project. Accessed 2026-11-27.
- [Internet Archive Wayback Machine](https://web.archive.org/) — Internet Archive. Accessed 2026-11-27.
