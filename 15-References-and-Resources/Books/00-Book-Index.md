---
title: "Book Reference Index"
module: References and Resources
category: Books
resource_type: book
difficulty: beginner
status: UNVERIFIED
last_verified: not verified
tags:
  - book
  - index
  - navigation
  - catalog
url: not verified
related_modules:
  - 00-Dashboard
  - 15-References-and-Resources
  - 01-Networking-Fundamentals
  - 04-Cryptography
  - 08-Penetration-Testing
---

# Book Reference Index

> [!info]+ Key idea
>
> This index groups the 37 book notes in the vault and explains how each one supports a learning path. It also shows which book metadata was verified and which fields remain open.

---

## Purpose and audience

The index is the entry point for the Books folder. It does not replace a publisher catalog. It tells the reader which resource fits a learning goal and which vault module benefits from that resource. A reader who wants protocol depth starts with the networking group. A reader who wants laboratory practice starts with the offensive or forensics group.

The index serves a beginner who does not yet know which book to choose, and an advanced learner who needs a quick route back to a specific reference. It also serves an agent updating the vault, because it states the verification rule that every catalog note must follow.

## Bibliographic record

The table below records only metadata that was confirmed from an official source.
A value of `not verified` means no official page available to this session confirmed the field.

| Field | Recorded value | Verification |
|---|---|---|
| Title | Book Reference Index (vault document) | Vault document, no publisher metadata |
| Author | not verified | Vault document, no publisher metadata |
| Publisher | not verified | Vault document, no publisher metadata |
| Edition | not verified | Vault document, no publisher metadata |
| Year | not verified | Vault document, no publisher metadata |
| ISBN | not verified | Vault document, no publisher metadata |
| Official URL | not verified | Vault document, no publisher metadata |

## Official source and verification

This note is written inside the vault. No external publisher page exists for a vault index. The grouping follows the inventory in `15-References-and-Resources/LEARNING-PLAN.md`. Each linked book note carries its own verification date and status.

> [!note]+ Verification limit
>
> Book metadata is only as current as the verification date on each note. A publisher can change an edition, an ISBN, or a product URL without notice. Re-check the official page before making a purchase decision or citing an edition in course work.

## Organization and main topics

The catalog has seven book groups and one study-guide group. Networking and security books explain packet behavior and defense design. Systems books explain the operating-system interface. Cryptography books explain primitives and protocol construction. Web and application books explain software flaws and code review. Offensive books explain authorized testing workflows. Forensics, malware, and reverse-engineering books explain analysis of artifacts and binaries. Identity, cloud, incident, intelligence, and emerging-topic entries are catalog placeholders whose bibliographic fields are not verified. Study guides are vault-authored companions that point back to the primary books.

The following study map is a vault learning aid. It is not the publisher's table of contents.
Each entry names a subject and states the practical question that the subject answers.
Check the map against the book before relying on it for exam or course planning.

1. Indexes — how to navigate the catalog and read a verification status before using a note.
2. Networking and security books — which resource explains packet structure, routing, and defense architecture.
3. Systems books — which resource explains the Linux system call interface and Windows internals.
4. Cryptography books — which resource explains primitives, modes, and protocol design.
5. Web and application security books — which resource explains injection, code review, and assessment method.
6. Offensive security books — which resource explains authorized exploitation workflows and tool use.
7. Forensics and malware books — which resource explains memory acquisition, malware analysis, and reverse engineering.
8. Identity and emerging topics — where the catalog records placeholders rather than verified publications.
9. Study guides — how the vault turns a primary book into a revision plan.
10. Verification rules — why a missing publisher page produces `not verified` and an `UNVERIFIED` status.
11. Link discipline — why internal links stay inside the domain and other modules use path text.
12. Reading order — how to move from foundations to specialized practice without gaps.
13. Limitations — how to recognize an outdated security text and compensate with current standards.
14. Practical use — how to convert a reading list into lab exercises with synthetic data.
15. Maintenance — how to re-check a publisher page and update a note without rewriting it.
16. Quality framework — how the vault separates a verified fact from an assumption.

```mermaid
flowchart TD
  A["Inventory"]
  B["Check publisher"]
  A --> B
  C["Record fields"]
  B --> C
  D["Map to modules"]
  C --> D
  E["Revise with guides"]
  D --> E
```

The diagram above is a study sequence. It is not a reproduction of the publisher's chapter list.

## Where this resource fits

The difficulty level recorded for this resource is `beginner`. That level describes the reading effort, not the importance of the subject. A resource at a higher level can still be useful to a beginner when it is consulted one section at a time.

The vault position of this note is in `15-References-and-Resources/Books`. The subject belongs primarily to 00-Dashboard. Related notes listed below give alternative explanations or a structured revision plan. Read this note as a guide to choosing and using a resource, not as a replacement for the resource itself.

A learner should revisit this note after finishing the book. The verification fields record what was known at the time of writing. A later edition, a retired URL, or a corrected author list changes the record. Updating one field with evidence is better than replacing the entire note with a fresh but untraceable summary.

## Deep dive: concepts that matter

The paragraphs below explain the ideas that make this resource worth studying.
They are original vault writing. They do not reproduce or paraphrase the book's text.

A curated catalog differs from a list of links because every entry carries a decision. The decision states what was checked, when it was checked, and what could not be checked. A link list hides those decisions. A learner who follows a link list cannot tell whether an edition number is current or copied from an old page. The vault records the status next to the resource so that trust is explicit. This habit matters in security study, where an outdated recommendation can be more dangerous than no recommendation at all.

The status vocabulary has a precise meaning. `ACTIVE` means an official page was retrieved and the resource is reachable. `OUTDATED` means the page was retrieved but the technical guidance has been superseded. `UNVERIFIED` means the check failed or no official page was identified. A reader should treat the third value as an open question, not as a judgment about quality. Many good books are marked `UNVERIFIED` only because a publisher blocked an automated request. The status describes the evidence available to this vault, not the worth of the work.

Bibliographic fields are not decorative. An edition number tells the reader which set of corrections and examples to expect. A year places the text in the history of practice. An ISBN identifies one exact printing and prevents a reader from ordering a different book with a similar title. When a field cannot be confirmed, the vault writes `not verified` instead of supplying a plausible value. A plausible but wrong ISBN wastes money and weakens the credibility of every other note in the catalog.

A study guide in this folder is not a second book. It is a vault document that turns a primary book into a revision plan. It lists the subjects, suggests exercises, and points back to the book's verified record. Confusing the two would create false metadata. For that reason each study guide carries its own `UNVERIFIED` status and uses `not verified` for publisher fields. The primary book note holds the confirmed bibliographic record. The guide holds the learning workflow.

Cross-domain links use path text by design. A wiki link such as `[[Computer-Networks-Tanenbaum]]` resolves only if a note with that exact name exists in the current vault, and duplicate names in other domains make resolution ambiguous. Path text such as `01-Networking-Fundamentals/Protocols/TCP.md` stays readable even when the target note is in another domain or has not yet been written. Inside this domain, wiki links are safe because all 37 names are known and unique. The rule keeps navigation predictable.

Choosing a book starts with a learning goal, not with popularity. A reader who needs packet intuition should choose a wire-level text before a broad survey. A reader who needs to design controls should choose a systems-engineering text before a primitive reference. The catalog groups resources by the question they answer. Once the goal is named, the reader checks difficulty, prerequisites, and status. Only then does the reader look at page count or price. This order prevents a book from being chosen for the wrong reason.

A failed URL is a fact to record, not a problem to hide. The vault notes the date of the attempt and the failure type, such as HTTP 403 or HTTP 404. A 403 often means an automated client was blocked, while a 404 may mean the product page moved. Neither result authorizes guessing a replacement URL. The note records `not verified` and remains useful because it still describes the learning goal. A later maintainer can retry the check with a browser and update the field with evidence.

A catalog stays current through small, dated edits. A maintainer changes one field, records the new verification date, and leaves the surrounding analysis intact. Rewriting a whole note hides what changed and makes future comparison impossible. The verification checklist at the end of each note exists for this purpose. It turns maintenance into a repeatable procedure rather than an act of memory. Over time, the catalog becomes a record of which sources were trusted at which point in the vault's history.

## Topic-to-module study table

This table turns the study map into a plan. The module column names a vault folder as path text.
The exercise column points to one of the practical tasks listed earlier in this note.

| Subject | Vault module | Suggested exercise |
|---|---|---|
| Indexes | `00-Dashboard` | Open the index |
| Networking and security books | `15-References-and-Resources` | Follow the linked book note |
| Systems books | `01-Networking-Fundamentals` | Decide whether the status is strong enough for the intended use |
| Cryptography books | `04-Cryptography` | If the status is `UNVERIFIED`, find the publisher page yourself before relying on an edition number |
| Web and application security books | `08-Penetration-Testing` | Record the result in your own study log, not in the vault index |
| Offensive security books | `00-Dashboard` | Open the index |
| Forensics and malware books | `15-References-and-Resources` | Follow the linked book note |
| Identity and emerging topics | `01-Networking-Fundamentals` | Decide whether the status is strong enough for the intended use |
| Study guides | `04-Cryptography` | If the status is `UNVERIFIED`, find the publisher page yourself before relying on an edition number |
| Verification rules | `08-Penetration-Testing` | Record the result in your own study log, not in the vault index |
| Link discipline | `00-Dashboard` | Open the index |
| Reading order | `15-References-and-Resources` | Follow the linked book note |

## Technical depth and learning curve

The index is not a deep technical text. Its depth is editorial. It records the decision trail that keeps 37 notes consistent: one status vocabulary, one verification date convention, and one rule against inventing bibliographic fields. The technical depth lives in the linked notes and in the domain modules they support.

## Prerequisites

Readers who already know the items below move through Book Reference Index without frequent interruptions.

- Familiarity with Markdown and YAML frontmatter
- Basic knowledge of the 15 vault domain folders
- Understanding that a book edition is not the same as a book title

## Exercises and practical work

1. Open the index and choose one learning goal, such as understanding TCP behavior
2. Follow the linked book note and read only its bibliographic record and verification section
3. Decide whether the status is strong enough for the intended use
4. If the status is `UNVERIFIED`, find the publisher page yourself before relying on an edition number
5. Record the result in your own study log, not in the vault index

No lab exercise is attached to an index. When a link leads into an offensive or forensic note, keep all work inside an isolated lab with synthetic data.

## Programming languages and tools

The practical material associated with Book Reference Index uses the following languages and tools.

- Markdown for all note files
- YAML frontmatter for metadata
- Mermaid for the study-path diagram
- Obsidian wiki links for notes inside this domain

## Mapping to vault modules

The list below connects Book Reference Index to the vault modules that teach the same concepts.

- `01-Networking-Fundamentals` — networking books and the Computer Networks study guide.
- `04-Cryptography` — cryptography books and the Applied Cryptography study guide.
- `06-Operating-System-Security` — systems books that explain kernel and process behavior.
- `08-Penetration-Testing` — offensive books and their safe lab framing.
- `09-Digital-Forensics` — memory forensics book and study guide.
- `10-Malware-Analysis` — malware analysis and reverse-engineering books.

Related notes inside this domain: [[00-Book-Index]].

## Strengths

- One place to compare all book resources before reading
- Verification status is visible before a reader trusts a field
- Study guides are linked to the primary books they support
- Placeholders are named honestly instead of being filled with guessed metadata
- Cross-domain links use path text, which avoids broken wiki links

## Limitations

- An index cannot replace the publisher's current catalog
- Several entries are placeholders with no confirmed author or publisher
- Book editions age faster than the concepts they teach
- The index does not include price, availability, or regional licensing
- A verified URL can still move or be retired later

## Recommended reading order

Read this index first. Move to a foundational book note, then to its study guide. After the foundation, choose one specialty group and read one book at a time. Return to the index after each book to update your own progress record outside the vault.

## Quick reference table

Use this table to find a subject and the question it answers. The module column gives a path text entry.

| Subject | Question answered | Vault module |
|---|---|---|
| Indexes | how to navigate the catalog and read a verification status before using a note. | `00-Dashboard` |
| Networking and security books | which resource explains packet structure, routing, and defense architecture. | `00-Dashboard` |
| Systems books | which resource explains the Linux system call interface and Windows internals. | `00-Dashboard` |
| Cryptography books | which resource explains primitives, modes, and protocol design. | `00-Dashboard` |
| Web and application security books | which resource explains injection, code review, and assessment method. | `00-Dashboard` |
| Offensive security books | which resource explains authorized exploitation workflows and tool use. | `00-Dashboard` |
| Forensics and malware books | which resource explains memory acquisition, malware analysis, and reverse engineering. | `00-Dashboard` |
| Identity and emerging topics | where the catalog records placeholders rather than verified publications. | `00-Dashboard` |
| Study guides | how the vault turns a primary book into a revision plan. | `00-Dashboard` |
| Verification rules | why a missing publisher page produces `not verified` and an `UNVERIFIED` status. | `00-Dashboard` |
| Link discipline | why internal links stay inside the domain and other modules use path text. | `00-Dashboard` |
| Reading order | how to move from foundations to specialized practice without gaps. | `00-Dashboard` |

## Study session workflow

Before reading, open the bibliographic record and the verification section of this note. Decide whether the status is strong enough for your purpose. If the status is `UNVERIFIED`, treat the description as a learning goal rather than as a statement about a specific publication. Confirm the official URL yourself when the field is `not verified`.

During reading, keep the study map beside you. Mark each topic that you can explain without looking at another source. Return to the deep-dive paragraphs for the topics you cannot yet explain. Write a short answer in your own words and record where you found the evidence.

After reading, choose one exercise from this note and one vault module from the mapping section. Complete the exercise in an isolated lab using synthetic data. Record what you observed separately from what you inferred. That separation is the habit that makes security study reliable.

## Study checklist

Use these questions to test understanding after each reading session.
Answer them in your own words and check each answer against the official source listed below.

1. Explain in your own words: Indexes?
2. Explain in your own words: Networking and security books?
3. Explain in your own words: Systems books?
4. Explain in your own words: Cryptography books?
5. Explain in your own words: Web and application security books?
6. Explain in your own words: Offensive security books?
7. Explain in your own words: Forensics and malware books?
8. Explain in your own words: Identity and emerging topics?
9. Explain in your own words: Study guides?
10. Explain in your own words: Verification rules?
11. Explain in your own words: Link discipline?
12. Explain in your own words: Reading order?
13. Explain in your own words: Limitations?
14. Explain in your own words: Practical use?
15. Explain in your own words: Maintenance?
16. Explain in your own words: Quality framework?

## Verification checklist for future maintainers

Run through these checks before changing a field in this note.

1. Open the official URL listed in the frontmatter and confirm that it still resolves.
2. Confirm that the page names the same title: Book Reference Index (vault document).
3. Confirm the author field against the same page before changing it.
4. Check whether a newer edition exists and record the publisher's own wording.
5. Compare the edition field with the page: not verified.
6. Compare the year field with the page: not verified.
7. Verify the ISBN before using it in a purchase or library request.
8. Update `last_verified` only on the day the check is actually performed.

## Verification status

All 37 notes in this folder were written on 2026-11-27. Publisher and author pages were fetched where reachable. Notes whose official page could not be retrieved are marked `UNVERIFIED` with `not verified` in the fields that could not be confirmed. No pirated source is linked from any note.

## References

- - Vault inventory and quality framework — `15-References-and-Resources/LEARNING-PLAN.md`. Accessed 2026-11-27.
- `15-References-and-Resources/LEARNING-PLAN.md` — vault planning document and quality framework. Accessed 2026-11-27.
