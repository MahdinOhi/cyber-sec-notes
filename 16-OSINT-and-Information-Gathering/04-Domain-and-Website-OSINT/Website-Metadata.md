---
title: Website Metadata
aliases:
  - Web Page Metadata
  - HTML Metadata
tags:
  - osint
  - website
  - metadata
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Website Metadata

> [!info]+ Key idea
>
> Website metadata is structured information embedded in a page that describes the page rather than displaying it to visitors. Analysts read meta tags, canonical links, structured data and response headers to learn how a site describes itself. These fields are publisher claims, so they must be verified before use as evidence.

Every web page carries two kinds of information. The visible content is what a visitor reads. The metadata is the invisible description that helps browsers, search engines and social networks understand the page. For an OSINT analyst, metadata is valuable because it is public, structured and often overlooked by the people who publish it. This note covers page metadata, not the file metadata found in images and documents; that subject belongs to `08-Image-and-Metadata-OSINT/`. Related reading in this domain includes [[Website-Technology-Identification]], [[robots-txt]] and [[Public-Web-Archives]].

## 1. Fundamentals: definition, purpose and importance

Metadata means data about data. In a web page, it is information placed in the HTML `<head>` section or sent in HTTP response headers. It may state the page title, a short description, the author, the language, the canonical address and the social media preview. It may also contain machine-readable records that describe an organization, an article, a product or an event.

Metadata exists for practical reasons. Search engines read the title and description to build result snippets. Social networks read Open Graph tags to build link previews. Browsers read the character set and viewport settings to render the page correctly. Assistive technologies read the language declaration. Structured data helps search engines show rich results such as ratings or event dates.

Why does metadata matter for OSINT? It provides a compact, self-published description of a site. A `<meta name="generator">` value may name the publishing tool. An `og:site_name` value may give the brand used by the organization. A canonical link may reveal the preferred domain when several hostnames serve the same content. A structured data block may list an organization's legal name, address or founding date. Each of these is a lead that can be corroborated elsewhere.

Terminology to master. The `<head>` element is the part of an HTML document that contains metadata and links to resources. A meta tag is an HTML element written as `<meta name="..." content="...">`. A canonical URL is the address the publisher considers the official version of a page. Open Graph is a set of tags originally defined by Facebook for link previews. JSON-LD is a way to write Linked Data using JSON, commonly used with the schema.org vocabulary. A response header is metadata sent by the server before the page body.

A simple example shows how metadata looks in source:

```html
<head>
  <title>About our team — Example Organization</title>
  <meta name="description" content="Public information about our research team.">
  <meta name="generator" content="StaticSite 4.1">
  <link rel="canonical" href="https://example.test/about">
  <meta property="og:site_name" content="Example Organization">
  <meta name="robots" content="index, follow">
</head>
```

The example contains five distinct signals. Analysts record each one separately instead of merging them into a single claim.

## 2. Technical internals: where page metadata lives

HTML metadata appears in the `<head>` element near the top of the document. The browser parses it before rendering the body. The most common meta tags use a `name` attribute and a `content` attribute. The `description` tag supplies a summary. The `keywords` tag is largely ignored by modern search engines but still appears in older sites. The `author` tag names a writer or team. The `generator` tag names the software that produced the page.

Some meta tags use a `property` attribute instead of `name`. Open Graph tags follow this pattern, for example `<meta property="og:title" content="...">`. Twitter card tags use `name="twitter:card"`. These tags control how a link looks when shared in a social network or messaging application. They often contain a short brand description written for a public audience.

The canonical link is written as `<link rel="canonical" href="...">`. It tells search engines which URL should be treated as the primary version. A page reachable at several addresses, such as with and without a trailing slash, should point to one canonical address. For an analyst, a canonical link can reveal domain consolidation. If a page served at `old.example.test` declares a canonical URL at `www.example.test`, the two are linked by the publisher's own statement.

Structured data is the richest source. JSON-LD blocks appear inside a `<script type="application/ld+json">` element. They use the schema.org vocabulary to describe entities. Common types include `Organization`, `Article`, `Person`, `Product`, `Event` and `BreadcrumbList`. An `Organization` block may include a legal name, a logo, a telephone number and an address. An `Article` block may include an author and publication dates. Because this data is meant for machines, it is often more complete than the visible page.

HTTP response headers are a parallel source. The `Content-Type` header states the media type and character set. The `Content-Language` header states a language. The `Server` and `X-Powered-By` headers reveal technology, as discussed in [[Website-Technology-Identification]]. The `Link` header can carry canonical information and preload directives. The `Cache-Control` and `Expires` headers describe caching policy. Headers can be inspected without downloading the body, which makes them useful for passive-friendly checks.

Favicons and manifest files add more clues. A `<link rel="icon">` points to a small image that may contain a recognizable brand. A web app manifest at `/manifest.json` may list an application name, start URL and theme colours. These files are public and small.

The following diagram shows how metadata flows from a page to different consumers.

```mermaid
flowchart TD
  A["Web page"] --> B["HTML head meta tags"]
  A --> C["JSON-LD structured data"]
  A --> D["Canonical and icon links"]
  A --> E["HTTP response headers"]
  B --> F["Search engines"]
  C --> F
  D --> G["Browsers and social networks"]
  E --> H["Crawlers and analysts"]
  F --> I["Public snippets and rich results"]
  H --> J["Analyst observations"]
```

The diagram has one important lesson. Metadata reaches many public destinations. An analyst can sometimes find a value in a search result snippet even when the page itself has changed. That makes archived snippets a useful corroboration source.

## 3. Verification and analysis: reliability and false positives

Metadata is a publisher claim. It is written by people or generated by software, and it can be wrong, stale or deliberately misleading. An analyst must never present a meta description as an established fact about an organization.

Common failure modes follow. A template ships with default text that is never replaced, so hundreds of unrelated sites show the same description. A generator tag reflects the tool that built the site months ago, not the tool currently serving it. A canonical URL points to a domain that no longer exists. Structured data describes a company that was acquired and renamed. An `author` value is a marketing team name rather than a person. Social preview tags are written for campaigns and changed frequently.

Corroboration reduces these errors. Compare the metadata with the visible page content. Compare the legal name in structured data with a public registry or an official filing. Compare the canonical domain with DNS records from [[dig-Command]] and certificate names from [[TLS-Certificate-Inspection]]. Compare the description with an archived copy from [[Public-Web-Archives]]. Agreement across independent sources raises confidence.

Confidence labels keep reports honest. An observed fact is the exact text found in a tag at a stated time. A source claim is the publisher's assertion, such as an organization name. A corroborated finding has a second independent source. An analytical assessment is a conclusion such as "the site probably rebranded in 2025". An unverified assumption would be "the named person works there now". Avoid the last one.

False positives deserve special attention. A `Person` block in structured data may describe a public figure mentioned in an article, not an employee. An address in an `Organization` block may be a registered office rather than an operating location. A telephone number may belong to a shared call centre. None of these fields proves a physical presence or a current relationship.

Ethics and privacy are central. Metadata can contain names, email addresses and phone numbers. Finding a public email address in page source is not a licence to contact or profile the person. Do not use metadata to identify or locate private individuals. Keep findings about organizations separate from findings about people. Respect robots.txt and rate limits when fetching pages, and prefer archived copies when possible.

A reputation flag is still only an indicator. A site with polished metadata is not trustworthy because of that fact, and a site with sparse metadata is not suspicious. Treat metadata as descriptive material, not as a judgment.

## 4. Practical implementation: commands and code

The examples below use an owned or authorized domain. All output shown is illustrative and was not captured in this environment. Commands are `NOT_TESTED`.

Fetch the HTML source and view the head section:

```bash
curl -sS -L https://example.test/ | head -n 80
```

The `-sS` flags suppress progress but keep errors. `-L` follows redirects. `head` limits output. Expected output begins with the doctype and `<html>` and `<head>` elements. Common errors include a compressed response, a JavaScript-only page with an empty head and a redirect to a login page.

Inspect headers only:

```bash
curl -sS -I -L https://example.test/ | grep -Ei 'content-type|content-language|server|link|cache-control'
```

The `-I` flag sends a HEAD request. `grep -Ei` matches several header names without case sensitivity. Expected output is a short list of headers. Some servers answer HEAD differently from GET; if a header is missing, repeat with `-D - -o /dev/null`.

Extract meta tags from a saved local file with a small Python script. The script uses the standard library `html.parser` and performs no network access.

```python
from html.parser import HTMLParser
from pathlib import Path

class HeadReader(HTMLParser):
    def __init__(self):
        super().__init__()
        self.in_head = False
        self.items = []

    def handle_starttag(self, tag, attrs):
        data = dict(attrs)
        if tag == "head":
            self.in_head = True
        elif self.in_head and tag == "meta":
            key = data.get("name") or data.get("property") or "unnamed"
            self.items.append((key, data.get("content", "")))
        elif self.in_head and tag == "link" and data.get("rel") == "canonical":
            self.items.append(("canonical", data.get("href", "")))

reader = HeadReader()
reader.feed(Path("page.html").read_text(encoding="utf-8", errors="replace"))
for key, value in reader.items:
    print(f"{key}: {value}")
```

The objective is to collect all head metadata in one pass. `HTMLParser` is a forgiving parser from the standard library. `handle_starttag` receives each opening tag and its attributes. `errors="replace"` prevents a decoding failure on malformed pages. Expected output is one labelled line per meta tag and canonical link. Common errors include an empty list when the page uses a template loaded by JavaScript and duplicate keys when a site repeats tags. The limit is that the parser does not execute scripts, so JSON-LD requires a separate step.

A second short script extracts JSON-LD blocks for review:

```python
import json
import re
from pathlib import Path

html = Path("page.html").read_text(encoding="utf-8", errors="replace")
blocks = re.findall(
    r'<script[^>]+type=["\']application/ld\+json["\'][^>]*>(.*?)</script>',
    html,
    flags=re.IGNORECASE | re.DOTALL,
)
for block in blocks:
    try:
        data = json.loads(block)
    except json.JSONDecodeError:
        print("Unparseable JSON-LD block")
        continue
    print(json.dumps(data, indent=2)[:1200])
```

The regular expression finds script elements with the JSON-LD type. `json.loads` parses each block. The slice keeps the preview short. Expected output is formatted JSON. Common errors include escaped characters and multiple objects in one block. The limit is that the script prints rather than validates; a reader must judge which fields are meaningful.

## 5. Advanced: automation, OPSEC and enterprise self-audit

Automation should store the full HTML, the response headers and the retrieval time. Compute a hash of each file. When a site changes, compare the metadata values across versions instead of storing only the current state. A changed canonical domain or a new organization name is a useful enterprise signal.

Multi-source workflows connect metadata to other passive sources. Use [[Certificate-Transparency]] to find hostnames that share a certificate, then compare their metadata descriptions. Use [[Public-Web-Archives]] to date a change in the title or organization name. Use [[Public-Website-Structure]] to see whether the canonical domain hosts the full site or only a landing page. Combine carefully and label every inference as an assessment.

Operational security matters when fetching pages. A direct request is logged by the target and by any analytics script on the page. Use a dedicated research profile, disable cookies for that profile and avoid personal accounts. Prefer archived copies where they answer the question. Keep request rates low.

Enterprise self-audit is the defensive application. An organization can inventory its public pages and check for stale generator tags, conflicting canonical URLs, outdated organization names and structured data that describes a former entity. A common mistake is leaving a default description from a template, which makes the site look unmaintained. Another is publishing structured data with a personal phone number that was meant for internal use.

Common mistakes and misconceptions. Metadata is not visible content. It does not prove authorship. It does not prove a physical address. It is not protected by being invisible; anyone can view source. Search engines may ignore it. These points belong in a report that uses metadata as evidence.

Historical background adds context. Early HTML included a simple `<meta name="description">` tag. Search engines adopted it in the late 1990s. The Open Graph protocol appeared in 2010 to standardize link previews. schema.org was announced in 2011 by several search engines. JSON-LD became the recommended structured data format because it separates data from markup. Knowing this timeline explains why older sites use keywords tags while newer sites use JSON-LD.

> [!warning]+ Boundaries
>
> Use public, owned or authorized pages only. Do not use metadata to identify, locate or profile private individuals. Treat every metadata value as a publisher claim until corroborated. Respect robots.txt and rate limits.

## 6. Components and responsibilities

The following table maps each metadata source to the consumer that uses it and the kind of claim it makes.

| Source | Consumer | Type of claim |
|---|---|---|
| `<title>` | Search engines and browsers | Page topic |
| `<meta name="description">` | Search result snippets | Public summary |
| `<meta name="generator">` | Curious readers | Publishing tool |
| `<link rel="canonical">` | Search engines | Preferred URL |
| Open Graph tags | Social networks | Brand and preview |
| JSON-LD blocks | Search engines | Structured entity facts |
| HTTP headers | Browsers and crawlers | Transport and rendering policy |

Each row is a claim made by the publisher or server. An analyst records the claim and then decides whether to corroborate it.

## 7. Worked scenario

An analyst examines a public article on an owned domain. The HTML title names the organization, the canonical link points to the `www` host, and a JSON-LD `Article` block lists an author and a publication date. The analyst saves the HTML and headers, checks an archived capture from the publication week, and finds the same author and date. The author field is recorded as corroborated. The organization name is recorded as a publisher claim because no second source was checked. The analyst does not attempt to contact the author or to infer a private role.

## Supplementary discussion

### Reading metadata in order

A disciplined reader follows a fixed order. Start with the title because it states the publisher's own label for the page. Read the description because it reveals how the page wants to appear in results. Read the canonical link because it identifies the preferred host. Read the robots meta tag because it states indexing preferences. Read the Open Graph tags because they show the social-facing brand. Finish with structured data because it contains the most detailed claims.

This order moves from simple to complex. It also separates visible-page description from machine-readable claims. A report should keep the same order so a reviewer can follow the reasoning.

### Metadata fields and their reliability

| Field | What it states | Reliability as evidence |
|---|---|---|
| Title | Publisher's page label | High for self-description |
| Description | Public summary | Medium, often marketing text |
| Generator | Build tool | Low, frequently stale |
| Canonical | Preferred URL | High for policy, not ownership |
| Open Graph site name | Social brand | Medium, campaign dependent |
| JSON-LD Organization | Legal or brand identity | Medium, may be template data |

### A longer worked case

An analyst examines the public home page of an owned project. The title names the project and its parent organization. The canonical link points to the www host. The description contains a sentence also found in a public announcement from the same month. A JSON-LD block lists an organization name and a logo URL.

The analyst saves the HTML and headers. The description is corroborated by the announcement, so it is recorded with higher confidence. The organization name appears only in the structured data, so it is labelled a source claim. The canonical host is compared with certificate names and DNS answers, which agree. The analyst writes an assessment that the www host is the preferred public endpoint.

One section of the JSON-LD contains a telephone number. The analyst records that the number appears in public metadata but does not call it, map it or associate it with a person. That boundary keeps the work inside the privacy rules.

### Defensive perspective

Metadata review is a practical self-audit. Check that the canonical URL uses the intended host, that structured data names the current legal entity, that generator tags do not disclose unnecessary detail, and that no personal contact data is embedded in templates. Automated builds should validate these fields before publication.

A common failure is a multi-site template that carries the previous client's organization name. Another is a preview image that reveals an internal document. Both are visible to anyone who views source. Treat metadata as public content.

## Glossary
- Metadata: Information that describes a page rather than displaying it.
- Meta tag: An HTML element with name and content attributes.
- Canonical URL: The address the publisher considers the official version.
- Open Graph: A set of tags used to build link previews.
- JSON-LD: A way to write linked data using JSON.
- Schema.org: A vocabulary for structured data.
- Response header: Metadata sent by a server before the body.

## Review questions
1. What is a canonical URL?

   Answer: The address the publisher considers the official version of a page.
2. Why is JSON-LD useful?

   Answer: It contains machine readable claims about entities and dates.
3. Is metadata proof of authorship?

   Answer: No. It is a publisher claim that needs corroboration.

## References

- [MDN Web Docs — HTML metadata elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta) — Mozilla. Accessed 2026-11-27.
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-27.
- [The Open Graph protocol](https://ogp.me/) — Open Graph. Accessed 2026-11-27.
- [schema.org — Documentation](https://schema.org/docs/documents.html) — schema.org. Accessed 2026-11-27.
- [Google Search Central — Introduction to structured data](https://developers.google.com/search/docs/appearance/structured-data/intro) — Google. Accessed 2026-11-27.
- [Python documentation — html.parser](https://docs.python.org/3/library/html.parser.html) — Python Software Foundation. Accessed 2026-11-27.
- [RFC 9309 — Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309) — IETF. September 2022. Accessed 2026-11-27.
- [curl documentation](https://curl.se/docs/) — curl project. Accessed 2026-11-27.
