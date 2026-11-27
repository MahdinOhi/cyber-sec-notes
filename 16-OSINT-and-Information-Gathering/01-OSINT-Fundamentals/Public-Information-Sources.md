---
title: Public Information Sources
aliases:
  - OSINT Source Types
  - Public Sources
tags:
  - osint
  - fundamentals
  - sources
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Public Information Sources

> [!info]+ Key idea
>
> Public information sources are the raw material of OSINT. Each source type has a mechanism, a bias, and a time lag. Knowing those three things tells the researcher what a result can prove.

This note catalogs the main public source types and explains how to choose among them. Examples use owned or documentation domains only.

## Fundamentals

### What counts as a public source

A public source is available to any member of the public without a private agreement or a special credential. It may be free or paid. It may be easy or hard to read. The defining feature is access, not price.

A paid public database is still public in this sense if anyone can buy access. A login-protected forum is not public, even if registration is open to everyone, because the material sits behind an account boundary. Research should stay on the public side unless a separate authorisation exists.

### Major source families

- Search engines and indexes: discovery of pages and documents.
- Archives and caches: older versions of pages.
- Registration databases: domain and network ownership records.
- Name services: DNS records, both current and historical.
- Certificate records: issued certificates and the names they cover.
- Network registries: address blocks and autonomous system data.
- Public documents: filings, standards, reports, and official notices.
- News and academic publications: reporting and peer-reviewed work.
- Image and file metadata: embedded information in public files.
- Organisation-published material: press pages, documentation, and job posts.

This is a map, not a checklist. A good investigation uses a few well-chosen sources, not all of them.

### Fit for purpose

Choose a source by the question.

| Question | Suitable source family |
|---|---|
| What pages mention a topic? | Search engines, news, academic indexes |
| What did a page say last year? | Archives and caches |
| Who registered a domain? | Registration databases, RDAP |
| Where does a name point now? | DNS records |
| Which names were certified? | Certificate Transparency logs |
| Who holds an address block? | Regional Internet Registries |
| What did an organisation publish? | Official pages and documents |

Using the wrong family wastes time. A search engine cannot tell current DNS state. A certificate log cannot tell whether a host is live.

### Public sources and privacy

Public access does not remove privacy duties. A page may be public and still contain personal information. The researcher should collect only what the requirement needs. If the answer concerns a system, do not record names of people. If personal data appears by accident, exclude it and note the exclusion.

## Technical Internals

### Source mechanisms

Each family works differently.

- Search engines crawl the web and build an index. A query searches the index. Results reflect crawl coverage, ranking, and sometimes personalisation.
- Archives capture pages at points in time. Coverage depends on whether a crawler visited the page.
- Registration databases receive data from registrars. RDAP is the standard query protocol described in RFC 7484.
- DNS is a distributed database. A resolver follows referrals from root to authoritative servers, described in RFC 1035.
- Certificate Transparency logs append certificates submitted by certificate authorities. Monitors read the append-only log.
- Regional Internet Registries publish address and autonomous system allocations.
- Metadata is embedded inside files. Tools such as ExifTool read it directly from the bytes.

Knowing the mechanism exposes the bias. An index misses uncrawled pages. An archive misses uncaptured days. A registry can be redacted. A DNS cache can be stale. A log records issuance, not operation. Metadata can be stripped or forged.

### Source selection diagram

```mermaid
flowchart TD
  Q["Requirement"] --> T{"Need discovery or detail"}
  T -->|Discovery| S["Search engines and indexes"]
  T -->|History| A["Archives and caches"]
  T -->|Ownership| R["Registration and network registries"]
  T -->|Current mapping| D["DNS records"]
  T -->|Past names| C["Certificate records"]
  S --> V["Record source and time"]
  A --> V
  R --> V
  D --> V
  C --> V
```

Each branch ends in the same recording step. A source is not useful until the observation is written down with a time and a reference.

### Primary and secondary sources

A primary source is the original publisher of a fact. A registry is primary for registration data. An authoritative name server is primary for a DNS answer. A secondary source repeats or interprets a primary source. A news article about a registry record is secondary.

Prefer primary sources for important claims. Secondary sources help with discovery and context. If only a secondary source is available, say so and lower confidence.

### Openness levels

Not all public material is equally open.

- Fully open: a page with no access control and clear terms.
- Public but rate-limited: an interface with published limits.
- Public but commercial: data available for a fee.
- Public but conditional: data available after accepting terms.

Record which level applies. It affects how the source may be used and quoted.

## Verification and Analysis

### Reliability is per claim

A source is not simply good or bad. A registry is strong for the registered name and weak for who actually operates a service. A personal blog may be strong for first-hand experience and weak for statistics. Rate reliability for the claim, not for the whole source.

### Three checks for any source

1. Provenance: who published it, and when?
2. Independence: is this the original, or a copy of another source?
3. Consistency: does another independent source agree?

If provenance is unclear, treat the item as a lead. If it is a copy, do not count it as corroboration. If no independent source agrees, lower confidence.

### Duplicate content

Search results often contain many pages with the same text. Copies of a press release are one source. Mirrors of a document are one source. Aggregators that quote one report are one source. Count original sources, not pages.

### Coverage gaps

Public data is incomplete by design. Some organisations do not publish. Some registries redact. Some archives skip pages. A gap is a limit on what the method can know. State it in the report instead of filling it with assumption.

### Time lag

Every source has a lag. Indexes update on a crawl cycle. Archives capture on a schedule. Registries change when a registrar submits data. Certificates are logged at issuance. Record both the observation time and, when available, the source's own date. They are different things.

## Practical Implementation

### A source catalog in Python

Objective: build a small catalog that records source families, mechanisms, biases, and access levels for later review.

Dependencies: Python 3.11 or newer, standard library only. No network access. All entries are general descriptions.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class SourceFamily:
    name: str
    mechanism: str
    bias: str
    access: str

    def describe(self) -> str:
        return f"{self.name}: {self.mechanism}; bias: {self.bias}; access: {self.access}"

catalog = [
    SourceFamily("search index", "crawled pages indexed by a provider",
                 "misses uncrawled pages", "open with rate limits"),
    SourceFamily("web archive", "snapshots captured over time",
                 "gaps between captures", "open with rate limits"),
    SourceFamily("RDAP", "registration data from registrars",
                 "redacted fields", "open"),
    SourceFamily("DNS", "distributed name database",
                 "cached answers can be stale", "open"),
    SourceFamily("CT log", "append-only certificate log",
                 "shows issuance not operation", "open"),
]

for source in catalog:
    print(source.describe())
```

Key functions: `describe` keeps mechanism, bias, and access together so the researcher sees the limits at the same time as the source name. A frozen dataclass stops silent edits during an investigation.

Expected output: five descriptive lines. The text is illustrative; code validation is NOT_TESTED.

Common errors: marking a commercial source as open, or leaving the bias field blank. Limits: the catalog is a teaching aid. It does not fetch data or verify a source.

### A provenance note in text

```text
Source: public certificate log search
Mechanism: append-only log of issued certificates
Publisher: log operator
Observed: 2026-11-27T09:30:00Z
Source date: certificate notBefore value
Bias: issuance only, no proof of a live host
Access: public with rate limits
Claim: one synthetic lab name appears in a certificate
```

Explain the fields: Publisher identifies who holds the data. Observed records when the researcher saw it. Source date records when the source says the event happened. Bias records what the source cannot prove. This note can sit beside the source record in a report.

## Advanced Practice

### Multi-source workflows

Use families in layers. Search results find candidate names. Certificate records confirm which names were certified. DNS records show current mappings. Archives show older pages. Each layer answers a different part of the question, and the report shows which layer supports which finding.

### Automation limits

Automated collection is limited by the same biases as manual work, only faster. A script that queries one source repeatedly may hit rate limits. A script that merges results may hide the original source. Keep one record per source and write the source identifier into every finding.

### OPSEC and privacy

Read public sources through a dedicated research profile. Keep research accounts separate from personal accounts. Do not collect personal data as a shortcut. If a source requires an account to view material, treat that as outside public scope unless separate authorisation exists.

### Enterprise self-audit

An organisation can review its own public footprint. Ask what search engines index, what archives hold, what registries show, what certificates list, and what metadata travels with published files. This produces a concrete exposure list. It is the safest way to learn source families because the reader owns the target.

### Research findings

Studies of online information show that visibility is uneven. A small number of large platforms dominate search results, while official records can be hard to discover. This means a search-driven investigation can over-represent popular sources. Add at least one authoritative source to every serious question.

## Common Mistakes

- Using a search engine as a source of truth.
- Counting copies as independent sources.
- Ignoring source dates and time lag.
- Collecting personal data that the requirement does not need.
- Treating paid public data as automatically reliable.
- Forgetting to record the observation time.

## Key Takeaways

1. Public means accessible without a private agreement, not necessarily free.
2. Each source family has a mechanism, a bias, and a lag.
3. Prefer primary sources and count originals, not copies.
4. Reliability is judged per claim.
5. Record source, time, and bias together.

## A Guided Source-Selection Walkthrough

This section applies the source families to one synthetic requirement. The question: "Which public records describe the lab domain on 2026-11-27?" No live source is contacted. The walkthrough shows how to choose, record, and limit each source.

### Step one: write the candidate list

List the families that could describe a domain: search results, archives, registration data, DNS, certificate records, network registries, and the organisation's own published pages. Write the list before opening anything. This prevents a tool's popularity from deciding the plan.

### Step two: match each family to a subquestion

Split the main question into four parts.

1. Which names appear? Certificate records and DNS answer this.
2. Who registered the name? Registration data answers this.
3. What did a public page say earlier? Archives answer this.
4. Where is the address block allocated? Network registries answer this.

Search results answer none of these directly. They help find candidate pages and records. That is discovery, not proof. Keeping search in a discovery role prevents a common error.

### Step three: write the bias for each row

| Family | Answers | Bias to record |
|---|---|---|
| Certificate log | Names that were certified | No proof of a live host |
| DNS | Current mapping from a resolver view | Cached answers can lag |
| Registration data | Registered name and dates | Contact fields may be redacted |
| Archive | Snapshot content | Gaps between captures |
| Network registry | Address allocation | Allocation is not current use |
| Search index | Discovery of pages | Crawl gaps and ranking |

The bias column is not decoration. It becomes the limitation in the report. A source with no recorded bias is a source the researcher has not understood.

### Step four: choose an order

Start with discovery if the domain is unknown. Then read authoritative families in this order: registration, certificates, DNS, network registry. Add archives last for history. The order mirrors the question from identity to current state to past state. Record the order in the plan.

### Step five: record each observation

For each source, write the source identifier, the exact query, the observation time in UTC, the observer, the tool, the exact claim, and the scope reference. If the source offers its own date, store it separately. Source date and observation time are not the same field.

### Step six: check independence

Mark the upstream for each record. A directory that imports registration data shares an upstream with the registry. A search result that quotes a press page shares an upstream with the page. Independence is decided by upstream, not by the number of pages.

### Step seven: write the finding with limits

A finding might read: "One lab name appeared in a certificate record and a DNS answer on 2026-11-27. Registration data listed the domain with redacted contact fields. An archived page described the lab from an earlier capture." Add confidence per part and a limitation per part. The certificate part is high for issuance; the DNS part is high for the mapping observed; the archive part is high for the captured text but not for the present.

### Step eight: review coverage

Ask what was not checked. If no news source was consulted, say so. If no image metadata was examined, say so. Coverage statements tell the reader what the answer does not include. They are short and useful.

## Questions Beginners Ask

Which source is most reliable? It depends on the claim. A registry is strong for registration and weak for operation. A certificate log is strong for issuance and weak for current status. Ask about a source-claim pair.

Is an archive a primary source? It is primary for what the snapshot contained. It is secondary for the live page at the time of capture, because capture can miss changes.

Should I check every family for every question? No. Use the families that answer the requirement. More sources add time and new biases.

Is search engine ranking meaningful? It reflects the provider's ordering, not truth. Do not treat the first result as the best source.

Can I store a full copy of every page? Only if terms and rights allow it. Otherwise record the URL, time, and a short quote.

What is a documentation domain? A name reserved for examples, such as `osint-lab.example`. It cannot be owned by a real party, which makes it safe for exercises.

Why keep an upstream field? Because two pages with the same upstream are one source. The field makes that visible during verification.

## Practice Exercises

1. For four source families, write one claim each that the family can support and one claim it cannot support.
2. Build a source list for a question about an owned domain. Add a bias note to every row.
3. Write a coverage statement listing two families you deliberately did not use and why.

Use invented values. Do not query live services for these exercises.

## Keeping a Source Notebook

A source notebook is a short reference file that describes each family before collection. It is not a set of collected facts. It is a set of reminders that stops a researcher from using a source for the wrong claim.

Write five lines per family. Name the family. Name the mechanism. Name what it answers. Name its bias. Name its access level.

For a search index, the lines are: crawled pages in a provider index; answers discovery questions; misses uncrawled pages and ranks by provider rules; open with limits. For an archive: captured snapshots; answers historical questions; gaps between captures; open with limits. For registration data: records submitted by registrars; answers registration questions; redacted fields; open. For DNS: distributed name database; answers current mapping from a resolver view; cached answers can lag; open. For certificates: append-only log of issued certificates; answers issuance questions; no proof of a live host; open.

Read the notebook when writing the plan. If a requirement has no family that answers it, mark it as a gap. If two families could answer it, list both and decide the order. The notebook makes that decision quick and consistent.

Update the notebook when a service changes its access model or when a tool starts hiding its upstream. A stale notebook is worse than none, because it gives confident but wrong guidance. Write the update date on the file.

The notebook also supports privacy. Add one line per family about whether it commonly returns personal data. Registration data and social material often do; logs and DNS rarely do. Use that line to decide which sources to check late and which fields to exclude.

Finally, use the notebook during review. When a finding cites a source family, a reviewer can open the notebook and see the known bias. The limitation in the report should match that bias. If it does not, either the limitation is wrong or the source was used for a claim it cannot support.

## References

- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT Project. Accessed 2026-11-27.
- [ICANN](https://www.icann.org/) — ICANN. Accessed 2026-11-27.
- [RIPE NCC](https://www.ripe.net/) — RIPE NCC. Accessed 2026-11-27.
- [ExifTool](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
