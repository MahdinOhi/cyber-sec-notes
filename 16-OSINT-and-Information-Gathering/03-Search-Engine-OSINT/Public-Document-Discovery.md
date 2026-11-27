---
title: Public Document Discovery
aliases:
  - Public Documents OSINT
  - Open Records Discovery
tags:
  - osint
  - search-engine-osint
  - documents
  - primary-sources
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Public Document Discovery

> [!info]+ Key idea
>
> Public documents are often the strongest primary sources in an investigation. Find them through official repositories and archives, then confirm the exact version, identifier, and date before you quote them.

> [!warning]+ Ethics boundary
>
> Use only documents that are lawfully public and relevant to an authorized question. Do not collect personal information from public records about private individuals, and do not use document searches to locate secrets or private data.

## Fundamentals: what counts as a public document

A public document is a record that an organization publishes for open access. Examples include annual reports, policy papers, regulatory filings, budgets, procurement notices, official statements, and open datasets. In OSINT, these documents matter because they are primary sources: they are created by the organization that reports the information, rather than by a third party describing it.

Public documents differ from web pages in three useful ways. They often carry an identifier, such as an accession number or a report number. They often have a defined publication or filing date. They are usually stored in a repository that keeps versions. Those properties make them easier to cite and easier to check than an ordinary web page.

The vocabulary includes:

- A filing is a document submitted to a regulator or registry.
- An accession number is an identifier assigned by a repository to a deposited item.
- A version is a specific revision of a document.
- An amendment is a later document that changes an earlier one.
- A dataset is a structured collection of data published as a file or through an interface.
- An open-data portal is a catalog that lists published datasets.

Consider an authorized example. You want to confirm an organization's stated budget for a public program. A news article summarizes the number. A general search finds a PDF on the organization's website. An open-data portal lists the underlying dataset. The PDF is a primary source, the dataset is a more detailed primary source, and the news article is secondary. Your finding should cite the PDF or dataset and note that the news article agrees. It should not cite the news article as the basis for the number.

Public documents are not automatically true. An organization can publish an error, revise a report, or present information selectively. A filing can contain a forward-looking statement that later proves wrong. The word "public" describes access, not accuracy. Verification still applies.

## Technical internals: repositories and document indexes

The diagram below shows how a document becomes discoverable.

```mermaid
flowchart TD
  A["Organization prepares a document"] --> B["Document is published or filed"]
  B --> C["Repository assigns an identifier and date"]
  C --> D["Text is extracted or OCR is applied"]
  D --> E["Document is indexed for search"]
  E --> F["Researcher finds a result"]
  F --> G["Researcher opens the exact version"]
  G --> H["Claim is checked and cited"]
```

Step D deserves attention. Many documents are stored as PDF (Portable Document Format) files. Search engines extract text from the PDF to build an index. If the PDF is a scan of a printed page, the engine must use OCR (optical character recognition, software that converts images of text into machine-readable text). OCR can misread numbers and names. If a search snippet shows a strange character where a number should be, open the document and read the image rather than trusting the extracted text.

Repositories add structure that general search lacks. A regulatory filing system assigns accession numbers and keeps amendments. An open-data catalog records a title, publisher, update date, license, and distribution formats. A corporate site may keep a document library with version labels. Use the repository's own search when the question depends on an exact version; use general search to discover that the repository exists.

Document identifiers are anchors. An accession number or a stable identifier lets you refer to one item unambiguously. A URL alone is weaker because sites reorganize. Record both. A DOI (Digital Object Identifier) may also appear on reports and papers; see [[Academic-Search]].

Version control is a practical challenge. An organization may replace a PDF at the same URL with a revised copy. The search snippet can then reflect the new text while your earlier note reflects the old one. Archive copies through [[Internet-Archive]] can preserve earlier versions, but a snapshot shows what a crawler captured, not necessarily every published revision. Keep a local copy with a hash and access date when a document matters to a finding.

General search and repository search have different coverage. General engines index documents that are linked from web pages and not blocked to crawlers. A repository index covers everything deposited there, including files that are poorly linked from the web. For thorough discovery, use both. The restricted document sets in [[Search-Engine-Filters]] are useful for finding PDFs on a known domain, but they will not find a filing that lives only in a regulator's database.

## Verification, reliability, and analysis

Use a verification routine built for documents:

1. Identify the publisher and confirm the document is on an official domain or repository.
2. Record the title, identifier, publication or filing date, and version.
3. Open the document and read the relevant passage in context.
4. Check for amendments or later versions.
5. Compare extracted text with the rendered page, especially for numbers.
6. Corroborate important claims with a different primary document.
7. State the finding with the identifier and access date.

Step 1 prevents a common error. Many sites host copies of official documents. A copy on a forum or a blog is not the official record, even if the text is identical. Trace to the publisher's domain or the regulator's repository. If the original is unavailable, say so and treat the copy as secondary.

Step 5 catches OCR and extraction errors. Search snippets are generated from extracted text. A digit misread by OCR can change a budget figure. Open the file and view the page. If the document is a scan, read the image. The same caution applies to quotes copied by search engines.

Authority matters. A document published by an official source is authoritative about what that source stated, not necessarily about the underlying facts. A press release is authoritative evidence that the organization made a statement. It is weaker evidence that the statement is accurate. Separate those two claims in your notes.

Amendments create subtle traps. A later filing may supersede an earlier one, and a summary may refer to the original while the substance changed. Check the repository for an amendment list. If you cite a number from an older version, note that a newer version exists and whether it changed the number. This habit is especially important in regulatory research.

The diagram below shows the decision path from a discovered document to a cited claim.

```mermaid
flowchart TD
  A["Document found in search"] --> B{"Is the publisher official"}
  B -->|No| C["Trace to the official record"]
  B -->|Yes| D["Record identifier date and version"]
  C --> D
  D --> E["Read passage in context"]
  E --> F["Check rendered page against extracted text"]
  F --> G{"Amendment or newer version"}
  G -->|Yes| H["Compare versions and cite the right one"]
  G -->|No| I["Cite with identifier and access date"]
  H --> I
```

The decision at G is where document research differs most from ordinary web search. A web page can change silently; a repository usually records a new version. Use that record instead of assuming the newest file is automatically correct.

## Practical implementation: finding documents safely

Work with public organizational material. Avoid documents that contain personal information about private individuals. Do not search for leaked or non-public files. Keep request rates low and use official interfaces.

1. Define the document type you need, such as an annual report or a dataset.
2. Identify the official publisher domain or repository.
3. Use a general search to discover the document library.
4. Use `site:` and `filetype:` constraints to narrow results.
5. Switch to the repository's own search for exact versions.
6. Open the document, record identifiers, and view the rendered page.
7. Check for amendments and corroborate with another primary source.
8. Cite with identifier, version, and access date.

Safe example queries for a synthetic exercise follow. The domain `example.com` is reserved for documentation.

```text
Goal: find reports on an official domain
Query: site:example.com "annual report" filetype:pdf

Goal: find a specific document by title
Query: site:example.com "public program budget" filetype:pdf

Goal: locate a data catalog entry
Query: site:example.com "open data" dataset
```

The first query combines a domain restriction with an exact phrase and a file-type filter. The second targets a specific title. The third looks for a catalog entry rather than a file. Confirm operator syntax in current engine documentation. Each result must be opened and checked against the official record.

Open-data catalogs often expose a CKAN (an open-source data portal platform) API. The example below searches a public catalog for datasets using a small, polite query. Code is marked NOT_TESTED; no live call was executed here.

```python
import requests

CATALOG = "https://catalog.data.gov/api/3/action/package_search"

params = {
    "q": "annual report",
    "rows": 5,
}

response = requests.get(CATALOG, params=params, timeout=20)
print("HTTP status:", response.status_code)
if response.ok:
    result = response.json().get("result", {})
    print("Datasets found:", result.get("count"))
    for package in result.get("results", []):
        print(package.get("title"), "—", package.get("metadata_modified"))
else:
    print("Request failed. Check connectivity and query syntax.")
```

The `q` parameter holds the search terms and `rows` bounds the result count. `count` reports total matches. `metadata_modified` shows when the catalog entry changed, which is not the same as when the underlying data was published. Print only a few titles to keep output small. An empty result is normal for a narrow query.

Illustrative output, not captured from a live call, looks like this:

```text
HTTP status: 200
Datasets found: 0
```

Common errors include timeouts, malformed parameters, and rate limiting. A catalog entry is a lead. Open the distribution link and inspect the actual file before relying on the dataset.

## Advanced: catalog APIs, monitoring, and limits

Advanced discovery uses catalog APIs to enumerate documents at scale. Instead of running many web queries, query the catalog directly with filters for publisher, date, and format. Cache results, deduplicate by identifier, and keep request rates low. Automation should collect metadata; the researcher still reads the relevant documents.

Monitoring official document libraries can reveal changes. Re-run a fixed catalog query and compare identifiers and modification dates. A new report, a removed file, or a revised dataset may matter to an authorized question. Record what changed with access times and keep local copies with hashes where policy permits. Do not monitor material about private individuals.

Legal and ethical limits deserve emphasis. Public access does not grant a right to republish everything, and copyright still applies to many documents. Personal information can appear inside otherwise public records. Avoid collecting it, and do not assemble it into profiles. If a document contains private data that is not relevant to the question, stop reading and do not store it. [[Search-Engine-Privacy]] and the fundamentals module on legal boundaries provide the wider context.

Operational security is standard. Catalog queries reveal interests. Use a dedicated profile and keep research accounts separate. Document every query and filter as described in [[Search-Query-Documentation]] so another analyst can repeat the discovery.

Final limitations: general search misses documents that are not linked or are blocked to crawlers, OCR can corrupt extracted text, repositories may change files at stable URLs, and amendments can supersede earlier versions. Write findings with identifiers and access dates. That practice makes document evidence reproducible and is the foundation for the labs in this module.

## Worked example: from a news summary to a filed document

This example uses a public organization and a domain you are authorized to research. The question is whether a reported budget figure matches the organization's own published record.

You begin with a news article that states the figure. You record the article as a secondary source. You do not treat it as evidence of the figure itself. You extract the exact phrase used in the article and search it with a domain restriction for the organization.

The search returns a PDF in the organization's document library. You open it and find the figure in a table. You check the rendered page rather than trusting the extracted snippet, because the PDF is a scan in places. The number in the image matches the number in the extracted text, so you accept the reading.

You then look for an identifier. The document has a report number in the footer. You record it along with the publication date shown on the cover. You also check the document library for a newer version and find an amendment published later. The amendment changes a different figure, not the one you need. You note that the figure you cite was unchanged.

Next you search an open-data catalog for the underlying dataset. You find an entry with a modification date and a download link. You record that the catalog modification date is not the publication date of the figure. Opening the dataset confirms the same number in a structured field.

Your finding cites the PDF with its report number and the dataset as a second primary source from the same organization. The news article is noted as agreeing. You do not claim three independent sources, because all three trace to the same publisher. The strength of the finding comes from the quality and version control of the primary records.

This example shows why [[Public-Document-Discovery]] and [[Search-Result-Verification]] belong together. Discovery finds the record. Verification decides what the record can support.

## Common mistakes in document research

The first mistake is citing a copy instead of the official record. A document on a partner site may be identical, but it is still a redistribution. Trace to the publisher's domain or the regulator's repository.

The second is trusting extracted text over the rendered page. OCR can misread digits, and search snippets can combine fragments. If a number matters, view the page itself.

The third is ignoring amendments. A later document can supersede an earlier one without changing the URL. Check the repository for a version list before citing a figure.

The fourth is treating a catalog entry as the data. A catalog describes a dataset; it is not the dataset. Open the distribution link and inspect the file.

The fifth is confusing dates. Publication date, filing date, modification date, and effective date are different. Record each with its label.

The sixth is collecting personal information that appears inside public records. A report may include staff names or contact details. If the question concerns an organization, do not copy those details into your notes.

The seventh is searching for non-public files. Public-document discovery is not a method for finding secrets. If a file is not meant to be public, stop. [[Search-Engine-Privacy]] explains why restraint matters.

## Additional depth: provenance, identifiers, and scope

Provenance is the chain that connects a document to the organization that created it. A public page can host a copy of an official report, and a search engine can index the copy before the original. To establish provenance, look for the publisher's own domain, an official identifier, and a statement of origin inside the document. If those are absent, treat the item as a copy until you can trace it. [[Search-Result-Verification]] gives the classification rules.

Identifiers are stronger anchors than URLs. An accession number, a report number, or a DOI survives site reorganizations. Record the identifier in the evidence record alongside the URL. When a document is amended, the identifier often stays stable while the URL changes. That property lets you link versions. [[Academic-Search]] explains the same principle for papers.

Date fields deserve a dedicated column each. A filing date records when a regulator received a document. A publication date records when a publisher released it. A modification date records when a catalog entry changed. An effective date records when a policy takes effect. These can differ by months. Writing all four in separate columns prevents a timeline error that is otherwise easy to make. [[News-Search]] gives the parallel treatment for articles.

Scope discipline applies to documents more than to any other source. Public filings and open datasets can contain personal information that is unrelated to your question. If the question concerns an organization's public policy, do not copy staff names, contact details, or private identifiers into your notes. Stop reading a section that goes beyond scope. [[Search-Engine-Privacy]] explains why this is a method requirement.

Automation should stay at the metadata level. Catalog APIs are good for enumerating titles, identifiers, and dates. They are poor at interpreting content. Keep request rates low, cache results, and let a human read the documents that matter. [[Specialized-Search-Engines]] describes the same division between collection and judgment.

Finally, treat a document as a claim from its publisher. An official report is authoritative about what the organization reported. It is not automatically correct about the underlying facts. Corroborate important figures with a different primary source, such as a dataset or a second organization's record. That distinction is what turns document discovery into document verification.

## Key takeaways

- Public documents are primary sources but are still claims that need verification.
- Use general search to discover a repository and the repository to confirm the version.
- Record identifiers and version labels, not just URLs.
- Check rendered pages against extracted text to catch OCR errors.
- Watch for amendments and never republish personal data found in records.

## References

- [SEC EDGAR](https://www.sec.gov/edgar) — U.S. Securities and Exchange Commission. Accessed 2026-11-27.
- [EDGAR full-text search](https://www.sec.gov/edgar/search/) — U.S. Securities and Exchange Commission. Accessed 2026-11-27.
- [Data.gov](https://data.gov/) — U.S. General Services Administration. Accessed 2026-11-27.
- [EU Open Data Portal](https://data.europa.eu/) — European Union. Accessed 2026-11-27.
- [CKAN API documentation](https://docs.ckan.org/en/latest/api/) — CKAN. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Verification Handbook](https://verificationhandbook.com/) — European Journalism Centre. Accessed 2026-11-27.
