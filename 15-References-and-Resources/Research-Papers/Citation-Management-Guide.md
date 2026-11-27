---
title: Citation Management Guide
module: References and Resources
category: Research Papers
resource_type: guide
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - citation-management
  - bibliography
  - bibtex
  - research-method
url: https://www.zotero.org/
related_modules:
  - 13-Security-Research-and-Case-Studies
  - 15-References-and-Resources
---

# Citation Management Guide

> [!info]+ Key idea
>
> This guide explains how to store, verify, and cite research sources without inventing metadata. It distinguishes reference managers from reference sources, and it gives a repeatable workflow for this vault.

> [!warning]+ A reference manager is not a verification source
>
> A tool such as Zotero stores metadata that someone entered or imported. It can contain errors. Always confirm title, authors, year, venue, and DOI against the publisher, a DOI resolver, arXiv, or an author repository.

---

## 1. Purpose

A citation is a pointer to a source. A good citation lets a reader find the exact source and judge its type. A bad citation wastes time or sends the reader to a different work.

Citation management is the practice of keeping those pointers accurate. It covers collecting metadata, storing it, deduplicating it, and formatting it. This guide focuses on the part that matters most for this vault: verification before storage.

Use this guide when adding a paper note, when writing a report, or when cleaning an existing bibliography. It complements `[[Literature-Review-Template]]` and `[[DOI-Lookup-with-Python]]`.

---

## 2. Key Terms

- Citation. A short pointer to a source, often author and year in text, with a full entry in a reference list.
- Bibliography. The list of sources at the end of a document.
- Metadata. The structured facts about a source, such as title, authors, year, venue, and DOI.
- DOI. A Digital Object Identifier, which is a persistent identifier that resolves to a publisher record.
- BibTeX. A plain-text file format for storing reference metadata, common in LaTeX workflows.
- RIS. Another plain-text reference format used by many reference managers.
- CSL. The Citation Style Language, which describes how citations are formatted.
- Preprint. A version of a work posted before or without confirmed peer review.
- Retraction. A formal notice that a published work should not be relied on.

> [!note]+ Own definitions
>
> These definitions are written by the vault author. They are general background, not quotations from a tool vendor.

---

## 3. Verification Workflow

```mermaid
flowchart TD
  A["Find a candidate source"] --> B["Get the official identifier"]
  B --> C["Fetch metadata from the official source"]
  C --> D{"Fields match across sources"}
  D -->|No| E["Mark not verified and review manually"]
  D -->|Yes| F["Store the record in the manager"]
  F --> G["Record the verification date"]
  G --> H["Use the stored record in notes"]
```

The decision node is the quality gate. If the metadata from two official sources disagrees, do not pick one silently. Record the disagreement and investigate.

---

## 4. Sources of Metadata

Use the following order.

1. Publisher page. ACM Digital Library, IEEE Xplore, SpringerLink, ScienceDirect, and USENIX are official publishers for many security papers.
2. DOI resolver. A DOI such as `10.1145/2976749.2978318` resolves to the publisher record. Crossref can also return the metadata as JSON.
3. arXiv record. Useful for preprints. It lists authors, posting dates, comments, journal references, and DOIs when present.
4. Author repository. Acceptable when the first three routes fail. Record that the source is an author repository.
5. Reference manager import. Treat as a convenience, not as proof. Verify the imported fields.

Do not use a blog post, a slide deck, or a generated bibliography as the only source of metadata. Those are secondary or tertiary sources. They can point you to the paper, but they cannot verify it.

---

## 5. Storing Records

A reference manager helps organize records, but the vault also keeps metadata in files. The scripts in this folder support that.

- `[[DOI-Lookup-with-Python]]` retrieves Crossref metadata for one or more DOIs.
- `[[BibTeX-Parser]]` reads an existing BibTeX file.
- `[[CSV-Paper-Inventory]]` builds a tabular inventory.
- `[[JSON-Metadata-Storage]]` writes structured records.

Use one canonical record per source. If a paper exists as a preprint and a peer-reviewed article, decide which version you cite. Keep the other as a related record with its own identifier. Do not merge them into one entry with two DOIs.

> [!important]+ Version discipline
>
> A conference paper from 2019 and an arXiv posting from 2020 can describe the same work. They are different records. Cite the version you actually read, and name the other version only when it matters.

---

## 6. Required Fields

For each record, store at least the following.

- Title, exactly as given by the verified source.
- Authors, in the verified order.
- Year of the version cited.
- Venue or publisher.
- DOI or arXiv identifier.
- Publication type: peer-reviewed paper, preprint, book chapter, standard, or report.
- URL of the official landing page.
- Verification date.

Optional fields such as pages, volume, editor, and ISBN should be added only when verified. An empty optional field is better than a guessed one.

---

## 7. Citation Styles

A style is a set of rules for formatting. Common styles include APA, IEEE, ACM, and Chicago. The style does not change the underlying metadata. It changes the presentation.

Use a style required by the target document. In this vault, paper notes use a simple list of official URLs in the `## References` section. That is enough for navigation. A formal report should use a full style with all required fields.

Do not hand-format a large bibliography. A citation style bug can reorder names or drop DOI values. Use a tool and then check the output.

---

## 8. Deduplication

Duplicate records are a common problem. The same paper may appear under a shortened title, a different capitalization, and two identifiers.

A safe deduplication rule uses several signals.

1. Normalize the title by lowercasing and removing punctuation.
2. Compare the first author's surname.
3. Compare the year.
4. Prefer the record with a verified DOI over one without.
5. Prefer the publisher record over a preprint when both describe the published version.

Never merge two records automatically when the DOIs differ. They may be different versions. Flag them for review.

---

## 9. Common Errors

### Invented metadata

This is the worst error. Never fill a missing year or DOI from memory. Write `not verified`. The note for `[[Paper-StackGuard]]` shows the correct handling when verification fails.

### Wrong author order

Author order carries meaning in many fields. Copy the order from the verified record. Do not alphabetize authors.

### Confusing venue and publisher

A conference name is a venue. The organization that publishes the proceedings is a publisher. These are different fields. A Crossref record may contain both.

### Treating a preprint as peer-reviewed

Check the publication type. If the arXiv record has no journal reference, do not call the work peer-reviewed. This rule applies to `[[Paper-ATT-CK-Framework]]`, `[[Paper-CVSS-Metrics]]`, and several other notes in this folder.

### Ignoring retractions

A DOI can later point to a retraction notice. Recheck important citations before a final report. Crossref records can carry update and relation information.

---

## 10. Practical Workflow for This Vault

1. Find a paper from an official index or an open repository.
2. Verify the identifier and core fields.
3. Add the paper note in `15-References-and-Resources/Research-Papers/` using the exact filename from the inventory.
4. Set the frontmatter values, including status and verification date.
5. Add the `> [!info]+ Key idea` callout near the top.
6. Separate author claims from your analysis in the body.
7. Add official URLs in the `## References` section.
8. Link related notes with `[[Note Name]]` only when they are in this domain.
9. Reference other module folders by path text.
10. Reverify at a later date if the work is time-sensitive.

---

## 11. Relation to Vault Notes

- `[[Research-Reproducibility-Checklist]]` extends this guide to artifacts and code.
- `[[Paper-Comparison-Matrix]]` uses verified identifiers in its first column.
- `[[Literature-Review-Template]]` uses these records during synthesis.
- `[[BibTeX-Parser]]` explains how to read a common storage format.

The folder `13-Security-Research-and-Case-Studies/` is referenced by path. It is a consumer of verified citations.

---

## 12. Quality Checks

- Every core field is verified.
- Publication type is stated.
- DOI or arXiv identifier is copied exactly.
- Verification date is recorded.
- No unverified field is presented as fact.
- Duplicate records are reviewed, not merged blindly.
- Official URLs are used in references.
- The note states when a source is a preprint.

---

## Worked Citation Record

The following record shows how a verified entry looks in this vault. The values are taken from the verified Crossref and arXiv records described in `[[Paper-Privacy-Preserving-ML]]`. The reader should still recheck them before citing.

| Field | Value |
|---|---|
| Title | Deep Learning with Differential Privacy |
| Authors | Martín Abadi, Andy Chu, Ian Goodfellow, H. Brendan McMahan, Ilya Mironov, Kunal Talwar, Li Zhang |
| Year | 2016 |
| Venue | ACM CCS 2016, pages 308-318 |
| DOI | 10.1145/2976749.2978318 |
| Type | Peer-reviewed conference paper |
| URL | https://doi.org/10.1145/2976749.2978318 |
| Verified | 2026-11-27 |

### What makes this record usable

The venue is named. The DOI is present. The publication type is stated. The verification date is recorded. A reader can resolve the DOI and confirm every field. A record that omitted the type would leave a reader unsure whether the work was peer-reviewed.

Now consider a record with the same title but no journal reference and no DOI. It would be a preprint record. It would be cited with an arXiv identifier and labeled as a preprint. Several notes in this folder have that shape, including `[[Paper-ATT-CK-Framework]]`.

> [!note]+ Do not copy without checking
>
> The table above is a convenience, not a permanent authority. Metadata changes. Recheck the DOI when the citation matters.

---

## Cleanup Workflow

Run the following cleanup on a bibliography once a term.

1. Export the library to CSV with `[[BibTeX-Parser]]`.
2. Clean the table with `[[CSV-Paper-Inventory]]`.
3. Confirm each DOI with `[[DOI-Lookup-with-Python]]`.
4. Store the final records with `[[JSON-Metadata-Storage]]`.
5. Compare the stored titles and years with the paper notes in this folder.
6. Flag any mismatch for manual review.
7. Record the cleanup date.

This workflow is deliberately manual at the last step. Automation can compare strings, but it cannot decide which version of a paper you read. That decision belongs to the reader.

The folder `13-Security-Research-and-Case-Studies/` is referenced by path because it belongs to another module.

---

## Final Check

A bibliography is trustworthy when every core field can be traced to a verified source. If one field cannot be traced, mark it `not verified`. That single habit prevents most citation errors in a long-term vault.

---

## References

- [Zotero](https://www.zotero.org/) — Corporation for Digital Scholarship. Accessed 2026-11-27.
- [Crossref REST API documentation](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) — Crossref. Accessed 2026-11-27.
- [arXiv API help](https://info.arxiv.org/help/api/index.html) — arXiv. Accessed 2026-11-27.
- [BibTeX parser documentation](https://pypi.org/project/bibtexparser/) — bibtexparser project. Accessed 2026-11-27.
