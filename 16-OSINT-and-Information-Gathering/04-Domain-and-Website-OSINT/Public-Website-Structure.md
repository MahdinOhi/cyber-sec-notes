---
title: Public Website Structure
aliases:
  - Site Structure Mapping
  - Web Architecture Mapping
tags:
  - osint
  - website
  - mapping
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Public Website Structure

> [!info]+ Key idea
>
> Public website structure is the map of pages, sections, paths and links that a site exposes. Analysts build this map from public sources such as navigation menus, sitemaps, search results and archives. The map describes published material, not the hidden internals of the server.

A website is not a random collection of pages. It has an information architecture: sections, navigation, naming conventions and linking patterns. Mapping that architecture helps an analyst find relevant public pages, understand how the organization presents itself and notice changes over time. This note explains how to build a site map without aggressive scraping. It connects to [[sitemap-xml]], [[robots-txt]], [[Public-Web-Archives]] and [[Website-Technology-Identification]].

## 1. Fundamentals: definition, purpose and importance

Site structure is the arrangement of pages and the relationships between them. It includes the URL path hierarchy, the navigation menus, the internal links, the language versions and the section boundaries. A simple brochure site may have five pages. A large institution may have thousands of pages organized by department, topic and year.

The purpose of mapping is orientation. Before an analyst reads content closely, the analyst needs to know where things are. A site map turns a collection of URLs into a coherent picture. That picture supports later research. If a press release mentions a report, the map may show the reports section. If a domain hosts several language versions, the map shows which one is authoritative.

Why does this matter in OSINT? Structure often carries meaning that page text does not. A path named `/archive/` suggests historical material. A path named `/investors/` suggests public financial information. A section that exists only in an archived capture suggests content that was removed. A hostname used only for a login portal suggests a separate service. These are leads, not conclusions.

Terminology. A URL path is the portion of the address after the host name. A subdirectory is a path segment such as `/docs/`. A breadcrumb is a navigation element that shows a page's position in the hierarchy. An internal link points to another page on the same host. An external link points to a different host. An orphan page has no internal links but may be listed in a sitemap. A crawl is an automated traversal of links.

A simple example illustrates hierarchy:

```text
/
├── /about/
│   ├── /about/team
│   └── /about/history
├── /news/
│   └── /news/2026/
└── /docs/
    ├── /docs/guide
    └── /docs/faq
```

The tree shows three top-level sections. An analyst can now ask focused questions about each section instead of searching the whole site.

## 2. Technical internals: how structure is expressed

Structure is expressed through several mechanisms. The first is the URL itself. Path segments often mirror the information architecture. A trailing slash may indicate a directory-like section. A numeric segment may indicate a year or an article identifier. A query string may indicate a generated page. URL design varies widely, so an analyst must avoid assuming that a path always reflects a real folder on disk.

The second mechanism is navigation. Header menus, sidebar menus, breadcrumbs and footer links encode the publisher's intended hierarchy. These appear in the HTML as anchor elements with href attributes. A crawler can extract them. A site may render navigation with JavaScript, which a simple fetch will not see. Archived captures may preserve an older navigation that reveals a removed section.

The third mechanism is the sitemap, discussed in [[sitemap-xml]]. It is a self-declared inventory. The fourth is robots.txt, discussed in [[robots-txt]]. Disallowed paths reveal sections the publisher prefers crawlers to skip. The fifth is internal search. A public site search may expose an index of pages that are poorly linked.

The sixth mechanism is external discovery. Search engines index pages and show them with their paths. A query using the `site:` operator can enumerate pages for a specific host. Certificate Transparency logs may reveal hostnames that are not linked from the main site; see [[Certificate-Transparency]]. Public link data from other sites can reveal deep pages.

The following flowchart shows a passive-first mapping workflow.

```mermaid
flowchart TD
  A["Start with public host"] --> B["Read navigation from saved page"]
  B --> C["Read sitemap and robots.txt"]
  C --> D["Query public search indexes"]
  D --> E["Check archived snapshots"]
  E --> F["Build URL tree"]
  F --> G{"Gaps remain"}
  G -->|Yes| H["Consider authorized direct crawl"]
  G -->|No| I["Record map with sources"]
  H --> I
```

The diagram emphasizes sequence. Cheap, passive sources come first. Direct crawling is an option only when the scope allows it.

A link graph is a more formal representation. Each page is a node and each internal link is an edge. Pages with many incoming links are usually central. Pages with no incoming links may be legacy or hidden. Graph analysis is useful for large sites, but it requires a complete crawl, which is rarely available from passive data alone.

## 3. Verification and analysis: reliability and false positives

A site map is a model, not a perfect copy. It reflects what an analyst could observe from chosen sources at a chosen time. Search engines index selectively. Sitemaps are incomplete. Navigation changes between sections. Archived captures have gaps.

Common false positives appear when URL patterns are over-interpreted. A path `/admin/` may be a public administration guide for a university department, not a control panel. A directory named `/tmp/` may be a documentation folder. A numeric identifier may be a year or a database key. Never infer content from a path name alone.

Another mistake is assuming that every listed URL is currently reachable. Pages move, redirects change and content is removed. A URL from a sitemap or an archive is a lead to verify, not a live page. When checking reachability, use low request volumes and stop if the site is slow.

Corroboration improves the map. A path that appears in navigation, in the sitemap and in search results is well supported. A path that appears only in an archived capture is weakly supported. A path found only in a certificate is a hostname lead, not a page. Label each entry with its sources.

Confidence labels matter. Observed fact: a link with a given href appeared in a saved page. Source claim: the sitemap lists a URL. Corroborated finding: three sources list the same URL. Analytical assessment: the site probably has a reports section. Unverified assumption: the section contains unpublished data. Avoid the last one.

Ethics and boundaries are firm. Mapping public structure is acceptable. Following links into areas that require authentication is not. Guessing hidden paths is not part of this method. Do not use a map to locate private information about individuals. Respect rate limits and service terms. Use owned or authorized sites for any direct crawl.

A reputation flag or geolocation result should not be mixed into a structure map. Structure describes published material. Reputation describes behaviour reported by other sources. Keep them in separate sections of a report.

## 4. Practical implementation: commands and code

Examples use an owned or authorized domain. All output shown is illustrative and was not captured in this environment. Commands are `NOT_TESTED`.

Save the home page and extract internal links with a short Python script. The script reads a local file, so it performs no network access.

```python
from html.parser import HTMLParser
from pathlib import Path
from urllib.parse import urljoin, urlparse

BASE = "https://example.test/"

class LinkReader(HTMLParser):
    def __init__(self):
        super().__init__()
        self.links = []

    def handle_starttag(self, tag, attrs):
        if tag == "a":
            href = dict(attrs).get("href")
            if href:
                self.links.append(href)

reader = LinkReader()
reader.feed(Path("home.html").read_text(encoding="utf-8", errors="replace"))

internal = sorted(
    urljoin(BASE, href) for href in reader.links
    if urlparse(urljoin(BASE, href)).netloc == urlparse(BASE).netloc
)
for url in internal:
    print(url)
```

The objective is to list internal links absolute form. `HTMLParser` avoids a third-party dependency. `urljoin` resolves relative links against the base. `urlparse` checks the host so external links are excluded. Expected output is one absolute URL per line. Common errors include links with fragments, mailto links and protocol-relative URLs. The limit is that the script reads one saved page; it does not crawl.

Summarize path depth with `awk` from a saved URL list:

```bash
awk -F/ '{print NF-3}' urls.txt | sort -n | uniq -c
```

The field separator is `/`. For a URL such as `https://example.test/docs/guide`, the count approximates the number of path segments. Expected output is a frequency table of path depths. The command is a rough heuristic and should not be treated as a structural measurement.

Discover public pages with a search query, using the `site:` operator discussed in the search engine module:

```text
site:example.test "annual report"
```

Record the query string and the date in the source log. Search results change over time.

## 5. Advanced: automation, OPSEC and enterprise self-audit

Automation for site mapping should be polite. Limit concurrency, identify the crawler honestly, respect robots.txt and stop on error rates. Store each fetched response with its URL, timestamp and hash. Build the map from stored responses so the analysis is reproducible without refetching.

Multi-source workflows combine structure with other evidence. Compare the URL tree with [[Historical-DNS]] address changes and with [[Certificate-Transparency]] hostnames. If a section appears in a certificate before it appears in the sitemap, the site probably staged it first. That is an assessment, not a fact. Combine with [[Website-Metadata]] to see whether the new section uses a different generator, which may indicate a separate team.

Operational security follows the passive-first principle. A search query or an archived lookup reveals little to the target. A direct crawl reveals the researcher's address and may trigger rate limits. Use a separate research profile and keep personal accounts away from the work.

Enterprise self-audit uses the map defensively. An organization can list its public sections, check for unintended public documentation, find orphan pages that still appear in archives, and confirm that language versions are consistent. A common problem is a legacy section that was never removed and still serves outdated guidance.

Common mistakes and misconceptions. A URL tree is not a server directory tree. A link is not an endorsement. A sitemap is not complete. A disallowed path is not hidden. These four points should appear in any report that uses a site map.

## 6. Historical background and evolution

Early websites were small enough to list every page in a home directory. As sites grew, publishers introduced sitemap files and internal search. Content management systems generated navigation automatically from a page hierarchy. Modern single-page applications often hide structure behind client-side routing, so the initial HTML contains few links. Analysts now combine sitemap data, certificate records and archived captures to reconstruct structure. The method has changed from reading a directory listing to correlating several partial views.

## 7. Components and responsibilities

| Source | What it reveals | Limitation |
|---|---|---|
| Navigation menus | Intended hierarchy | May be rendered by scripts |
| Sitemap | Publisher inventory | Incomplete by design |
| robots.txt | Avoided paths | Request, not enforcement |
| Search results | Indexed pages | Selective and changing |
| Archives | Past structure | Gaps and stale captures |
| Certificates | Hostnames, not pages | No page-level detail |

The table reminds the reader that no source is complete. A map is strongest where sources overlap.

## 8. Worked scenario

An analyst maps a public documentation site for an owned project. Navigation and sitemap agree on four sections. Search results reveal a fifth section that the sitemap omits. An archived capture from two years earlier shows that the fifth section used to be linked from the home page. The analyst records the fifth section as observed through search and archive, marks its current status unknown, and avoids fetching any page that requires an account. The report includes the query strings and capture timestamps.

## Supplementary discussion

### From URL list to information architecture

A URL list is flat. An information architecture is hierarchical. To convert one into the other, group URLs by their first path segment, then by the second. Count the pages in each group. A group with many pages is likely a primary section. A group with one page may be a utility endpoint.

Next, identify cross-links between groups. A documentation section that links to a news section has a different role from one that links only to itself. If the site has language prefixes, treat them as parallel trees rather than separate sections. The goal is a map that a reader can use to navigate the public material.

### Structural signals and meaning

| Signal | Possible meaning | Alternative meaning |
|---|---|---|
| Numeric path segment | Year or article identifier | Internal database key |
| Trailing slash | Section index | Framework convention |
| `/api/` prefix | Machine interface | Documentation area |
| `/old/` prefix | Legacy content | Intentionally maintained archive |
| Orphan page | Forgotten content | Deliberately unlisted resource |

The alternative-meaning column is the most important. It prevents an analyst from turning a naming convention into a claim.

### A longer worked case

An analyst maps an owned public site. Navigation and sitemap agree on four top-level sections. A search query reveals a fifth path that neither source lists. An archived capture from three years earlier shows the fifth path linked from the footer. The analyst adds it to the map with the source labelled archive only.

The analyst then checks the certificate for the same host and finds no matching name. This suggests the path belongs to the same host rather than a separate service. The report states that the path was observed in search results and in an archive, that its current status was not checked, and that no claim is made about its content.

### Defensive perspective

Organizations can publish a clear structure to help visitors and search engines. Keep section names stable, maintain a sitemap that matches navigation, and remove legacy sections that no longer serve a purpose. If a legacy section must remain, mark it clearly so analysts and users understand its status.

A self-audit can compare the public structure with the organization's intended structure. Differences reveal forgotten microsites, duplicated documentation and inconsistent branding. These are housekeeping issues, not security findings.

## Glossary
- Information architecture: The arrangement of pages into sections and navigation.
- URL path: The part of an address after the host name.
- Internal link: A link from one page to another page on the same host.
- Orphan page: A page with no incoming internal links.
- Breadcrumb: A navigation element that shows a page position in the hierarchy.
- Link graph: A model where pages are nodes and links are edges.
- Crawl: An automated traversal of links across a site.
- Canonical host: The preferred hostname for a site's public pages.

## Review questions
1. Is a URL tree a server directory tree?

   Answer: No. URL paths are application routing, not filesystem folders.
2. What is an orphan page?

   Answer: A page with no incoming internal links.
3. Why list alternative meanings for a path?

   Answer: To avoid turning a naming convention into an unsupported claim.

## References

- [RFC 9309 — Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309) — IETF. September 2022. Accessed 2026-11-27.
- [Sitemaps.org — Protocol, version 0.9](https://www.sitemaps.org/protocol.html) — Sitemaps.org. Accessed 2026-11-27.
- [Google Search Central — site operator documentation](https://developers.google.com/search/docs/advanced/search-results) — Google. Accessed 2026-11-27.
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-27.
- [Python documentation — html.parser](https://docs.python.org/3/library/html.parser.html) — Python Software Foundation. Accessed 2026-11-27.
- [Internet Archive Wayback Machine](https://web.archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT project. Accessed 2026-11-27.
