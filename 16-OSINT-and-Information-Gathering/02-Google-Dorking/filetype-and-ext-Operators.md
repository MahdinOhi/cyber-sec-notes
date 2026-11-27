---
title: filetype and ext Operators
aliases:
  - Google filetype Operator
  - Google ext Operator
tags:
  - osint
  - google-dorking
  - advanced-operators
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# filetype and ext Operators

> [!info]+ Key idea
>
> The `filetype:` operator limits results to a document type, such as PDF. Google Search Central defines it in terms of the content-type header or file extension. The `ext:` form is a common synonym that you must verify before relying on it.

## Introduction and purpose

A web page is not the only kind of result. Organisations publish reports, guides, forms, and data sets as documents. These files often contain more detail than the surrounding HTML page. The `filetype:` operator lets you ask for those documents directly.

Google Search Central lists `filetype:` among its debugging operators. It states that the operator finds results in a specific file type as defined by the content-type HTTP header or the file extension, and gives the example `filetype:rtf galway`. Google Search Help gives the example `photoelectric effect paper filetype:pdf`.

In open-source intelligence, document discovery helps you find public material such as annual reports, published policies, and conference papers. Those sources are often more stable than a news article. They also carry a publisher and a date.

> [!warning+] Safety boundary
>
> This note teaches document discovery only for owned domains, authorised projects, and clearly public material. It does not teach query patterns for finding private documents, credentials, or secrets on third-party systems. A public document type is not permission to collect private information.

## Why these operators exist

File type is a property the engine already stores. Exposing it as an operator lets users ask a natural question: "show me the PDFs about this topic". Without the operator, you would search the topic and click through every result to find a document.

The operator also supports site owners. Google Search Central suggests `filetype:` for debugging which document types are indexed. This is the defensive use this module emphasises.

## Technical internals

Google decides the type of a document from two signals:

- The content-type HTTP header sent by the server when the file is fetched.
- The file extension in the URL, such as `.pdf` or `.docx`.

When you use `filetype:pdf`, the engine keeps results whose type is recognised as PDF. A file with a `.pdf` extension but an incorrect header may be classified differently. A file served with a PDF header but no extension may still match. This is why the operator is useful but not absolute.

```text
Document A: URL ends .pdf, header application/pdf  -> matches filetype:pdf
Document B: URL ends .pdf, header text/html        -> may not match
Document C: URL no extension, header application/pdf -> may match
```

Google Search Central also publishes a list of file types Google can index. Some types are converted or partially indexed. A file that is indexed may appear with a limited snippet. A password-protected or script-driven document may not be readable at all.

The `ext:` operator works as a synonym in many searches. It is not listed in the Google Search Central debugging table, so treat it as unverified and confirm it on owned material.

## Syntax and forms

Basic form on a topic:

```text
"photoelectric effect" filetype:pdf
```

Domain-limited form on owned material:

```text
site:example-training.edu filetype:pdf "annual report"
```

Synonym form, after verification:

```text
site:example-training.edu ext:pdf "annual report"
```

Multiple types require separate searches or an `OR` group. Test the grouping before you trust it:

```text
site:example-training.edu ("annual report" OR "campus guide") filetype:pdf
```

Do not assume `filetype:pdf filetype:docx` works. Two type operators may cancel or be ignored. Run one search per type instead.

> [!note]+ Relationship to other operators
>
> `filetype:` narrows by result property. `site:` in [[site-Operator]] narrows by host. Combining them gives a precise, auditable query. [[inurl-and-allinurl]] can then narrow by the path portion of the address.

## Practical examples on owned material

Assume `example-training.edu` is yours and you publish public PDFs.

Inventory of public PDFs:

```text
site:example-training.edu filetype:pdf
```

This gives a sample of indexed PDFs. Confirm with a sitemap or Search Console if you need completeness.

Find a specific public report:

```text
site:example-training.edu filetype:pdf "annual report 2025"
```

Check document types in a section:

```text
site:https://example-training.edu/campus/ filetype:docx "safety guide"
```

This is a safe self-audit. It tells you whether a document type you expected to be public is actually indexed. If a document is missing, check robots rules, `noindex`, and whether the file is reachable, rather than assuming the operator failed.

## Verification and analysis

Use this routine:

1. State which file type you expect and why.
2. Run the query with `site:` and `filetype:`.
3. Open each result. Confirm it is really the document type you expected.
4. Check the publisher, date, and version on the first page of the document.
5. Record the URL and the date you viewed it.

Common errors:

- A page that merely links to a PDF appears because the link text contains the topic.
- A file with the right extension but a different actual type.
- An old version of a document ranked above the current one.
- A document that is public but blocked from indexing, so it never appears.
- Assuming `ext:` behaves identically to `filetype:`.

Confidence: a `filetype:` result is medium-to-high confidence that the URL points to a document of that type. It says nothing about accuracy of the contents. Validate the document itself.

## Practical implementation

The safe automation target is auditing document types in a directory you own. The Python script below counts extensions in a local folder and writes a report.

```python
from collections import Counter
from pathlib import Path

root = Path("./public_documents")
counts = Counter()

for path in root.rglob("*"):
    if path.is_file():
        ext = path.suffix.lower().lstrip(".") or "(none)"
        counts[ext] += 1

lines = [f"{ext}\t{count}" for ext, count in sorted(counts.items())]
Path("document_types.txt").write_text("\n".join(lines) + "\n", encoding="utf-8")
print("\n".join(lines))
```

Explanation:

- `rglob("*")` walks the folder and its subfolders.
- `path.suffix.lower().lstrip(".")` extracts a normalised extension.
- `Counter` tallies how many files have each extension.
- The script writes `document_types.txt` for later comparison with indexed results.

Expected output: one line per extension with a count, such as `pdf 12`. This is illustrative; it depends on your folder.

Dependencies: Python 3.8 or later, standard library only. Installation: none. Errors: a missing folder raises an error; check the path first. Limits: a local count does not tell you what Google indexed. Compare it manually with `site:` results.

## Advanced topics

Enterprise self-audit combines the local inventory above with a domain-limited `filetype:` search. Differences between the two lists show what is public locally but not indexed, or indexed unexpectedly. Investigate with Search Console rather than guessing.

Multi-source workflows should record which operator form you used. `filetype:` and `ext:` may return different sets. If you switch forms, note the date and the reason.

Automation limits: do not loop document queries against Google. Generate queries locally and run them manually. Use official interfaces for programmatic access.

## Common mistakes

- Assuming two `filetype:` operators combine.
- Treating a link page as the document itself.
- Trusting `ext:` without testing it.
- Assuming a public file is indexed.
- Using the operator to look for sensitive documents on systems you do not control.

## Deeper Study: Document Discovery and Its Limits

### How Google decides a file type

A document type is inferred from two signals. The first is the content-type HTTP header returned by the server when the file is fetched. The second is the file extension in the address. When these agree, classification is straightforward. When they disagree, the engine may classify the document by the header rather than the name. This is why a file ending in `.pdf` may occasionally not match `filetype:pdf`, and a file with no extension may match if the header says PDF.

Google Search Central publishes a list of file types it can index. Some formats are extracted and displayed; others are partially indexed. A scanned document with no text layer may be indexed as a file but offer no searchable words. A document behind a password is not readable and will not provide a useful snippet. Understanding these cases prevents the common mistake of assuming that a public file is fully searchable.

The `ext:` operator is a synonym that many researchers use. It is not listed in Google Search Central's debugging table, so confirm it on owned material before you rely on it. Prefer the documented `filetype:` form in any method you plan to repeat.

### Detailed scenarios on owned material

Scenario one: auditing public PDFs. Run `site:example-training.edu filetype:pdf` and open each result. Compare the list with a local inventory of PDFs in your published folder. Files in the local list but not in results may be blocked, new, or not linked. Files in results but not in the local list may be orphaned pages you forgot. Confirm with Search Console.

Scenario two: a link page, not the document. A search for a phrase with `filetype:pdf` may return an HTML page that links to a PDF, because the link text contains the phrase. Open the result and check the actual URL and content type. Classify it correctly in your notes.

Scenario three: an old version outranks the current one. Two PDFs with similar titles appear. Read the version line on the first page of each. If the old one appears first, that is a ranking outcome, not a statement about which is authoritative. On your own site, fix with a redirect or an update rather than complaining about the search engine.

Scenario four: testing `ext:`. Run the same query with `filetype:pdf` and with `ext:pdf` on your domain. Compare the sets. If they match on your material, note the date and the result. If they differ, use the documented form.

### Method and reproducibility

State the file type in plain language before writing the query. Say why you expect that type. This helps a reviewer judge whether the result set is plausible.

Open every candidate document. Confirm the type, the title, the publisher, and the date printed inside the file. The URL extension alone is not enough. The document itself is the source; the query only found it.

Keep a local inventory if you own the site. A directory listing of file extensions is a cheap and reliable comparison point. It does not tell you what is indexed, but it tells you what exists.

Record the version of a document you read. Reports and guides change. A citation to "the PDF" is ambiguous if three versions are public.

### Questions readers ask

Is `filetype:` an official operator? Yes. Google Search Central lists it in its debugging documentation and defines it by content-type header or extension.

Can I request two file types at once? Two `filetype:` operators are unreliable. Run one search per type.

Does a file type result prove the document is public? It shows the engine found an address that appears to be that type. Open it to confirm access.

Why is a scanned PDF not searchable by phrase? Because there is no extracted text layer for the engine to index.

Does `ext:` behave the same? Often, but it is not documented in the debugging table. Verify it.

Can I use a file type query on third-party sites? Only for benign public research within scope. Never to find private documents or secrets.

## Casebook: Document Type Scenarios

1. Public PDF inventory. `site:example-training.edu filetype:pdf` samples indexed PDFs. Compare with a local folder listing. Interpretation: differences are leads about indexing, not security findings.

2. A link page, not the file. A result with `filetype:pdf` may be an HTML page linking to a PDF. Open it. Interpretation: the query matched link text.

3. An extension with the wrong header. A file ending `.pdf` may not match. The header can decide the type. Interpretation: open the file and check.

4. A scanned document. A PDF with no text layer may be indexed but not searchable by phrase. Interpretation: absence of a phrase result is not absence of the document.

5. Two titles, one type. `site:example-training.edu ("annual report" OR "yearly report") filetype:pdf` tests two phrasings. Interpretation: group applies the type to both.

6. Testing `ext:`. Run `ext:pdf` and `filetype:pdf` on your domain and compare. Interpretation: `ext:` is not in the official debugging table.

7. An old version ranks first. Read the version line inside the file. Interpretation: rank is not authority.

8. A missing public file. Check robots rules, `noindex`, and whether the file is linked. Interpretation: public does not mean indexed.

Common questions: is `filetype:` official? Yes. Can I request two types? Run separate searches. Does a result prove the type? Open the file. Is every public file indexed? No. Can I use this to find private documents on other sites? No. That is out of scope.

## Case Review: Document Discovery Pitfalls

1. A result with `filetype:pdf` is an HTML link page. Open it and check the real address.

2. A `.pdf` file does not match. The content-type header may take precedence.

3. A PDF has no searchable text. It may be scanned. Read it directly.

4. Two file types are requested at once. Run two searches. Combined type operators are unreliable.

5. `ext:` and `filetype:` differ. Use the documented form in repeatable methods.

6. An old version of a document ranks first. Read the version line and decide on your own site.

7. A public file is not indexed. Check links, robots rules, and `noindex`. Use Search Console.

8. A document is cited by URL only. Record the version and the date you read it.

9. A file in a local inventory is missing from results. Treat it as an indexing lead, not a security finding.

10. A file in results is missing from the inventory. You may have forgotten an orphaned page.

11. A phrase does not match a PDF. The text layer may be absent or the wording different.

12. The operator is used to hunt for private documents on another site. Out of scope. Stop.

Takeaway: always open the document. The query found an address; the document is the source.

## Extended Case Study: Auditing Public Documents

A site owner wants to know which public documents are indexed and whether the expected versions are the ones that appear. This case study shows how file-type queries support that question without turning into a search for sensitive material.

The analyst begins with a local inventory. She lists the published documents in a folder and counts extensions. This is not a search-engine view. It is a declaration of what the organisation believes it published. The local list is saved with a date. Next she runs `site:example-training.edu filetype:pdf` and opens each result. For each one she checks the actual file type, the title printed on the first page, the version number, and the date.

Several patterns emerge in this kind of audit. A file in the local inventory may be missing from results. That can happen because the file is new, because nothing links to it, because robots rules block the path, or because a `noindex` directive applies. A file in results but not in the inventory may be an orphan that someone published directly. Both differences are leads, not accusations.

The analyst then tests a specific topic with two titles: `site:example-training.edu ("annual report" OR "yearly report") filetype:pdf`. She runs the group alone before adding the file type. When a result appears, she opens the PDF and confirms the phrase is inside the document rather than in the link text around it. A search engine can index a page that links to a PDF; the page is not the document.

A second test concerns `ext:`. The analyst runs the same query with `ext:pdf` and compares. Google Search Central defines `filetype:` in its debugging documentation but does not list `ext:` in that table. If the two sets match on her domain on that date, she records that observation. She still uses the documented form in the repeatable method.

The analyst also checks a scanned document. A PDF that is an image scan may be indexed as a file but contain no searchable text. A phrase query will not find it. This is not a failure of the operator. It is a property of text extraction. If the organisation needs that document to be discoverable, the fix is to add a text layer, not to change the query.

Finally, the analyst writes the finding. She states which document types were observed, which expected files were absent from results, and which results were copies or link pages. She assigns confidence: high for documents she opened, medium for results she did not open, and low for a snippet. She does not report a count as a total, and she does not use the method to look for private documents on any other domain.

## Additional Practice: Comparing Local and Indexed Inventories

A document audit compares two lists. The first list comes from a folder or content management system you control. The second comes from a `site:` plus `filetype:` query you ran manually. Neither list is automatically wrong when they differ.

A local file missing from the indexed list may be new, unlinked, blocked by robots rules, or marked `noindex`. A file in the indexed list but missing locally may be an orphan someone published outside the usual process. Both are useful findings. Record each with the URL and the date rather than guessing the cause.

When a result appears, open the document and check four fields: the real content type, the title printed inside, the version, and the date. An HTML page that links to a PDF is not the PDF. A scanned PDF may not contain searchable text. A document with a `.pdf` extension may be served with a different header. These checks take seconds and prevent most misclassifications.

Use the documented `filetype:` operator in any query you expect to repeat. Test `ext:` separately on owned material and record the date of the comparison. Report results as a sample, never as a complete inventory of your documents.

## Related notes

- [[site-Operator]]
- [[inurl-and-allinurl]]
- [[Operator-Combinations]]
- [[Defensive-Self-Audit]]
- [[Indexing-Limitations]]
- [[Result-Interpretation]]

## References

- [Overview of Google search operators](https://developers.google.com/search/docs/monitor-debug/search-operators) — Google Search Central. Accessed 2026-11-27.
- [File types Google can index](https://developers.google.com/search/docs/crawling-indexing/indexable-file-types) — Google Search Central. Accessed 2026-11-27.
- [Refine Google searches](https://support.google.com/websearch/answer/2466433) — Google Search Help, 2025. Accessed 2026-11-27.
- [How Google Search works](https://developers.google.com/search/docs/fundamentals/how-search-works) — Google Search Central. Accessed 2026-11-27.
- [Get started with Search Console](https://developers.google.com/search/docs/monitor-debug/search-console-start) — Google Search Central. Accessed 2026-11-27.
- [Control what you share with Google](https://developers.google.com/search/docs/crawling-indexing/control-what-you-share) — Google Search Central. Accessed 2026-11-27.
