---
title: arXiv Website
module: References and Resources
category: Websites
resource_type: website
difficulty: Advanced
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - websites
  - preprints
  - open-access
  - research
  - cryptography
url: https://arxiv.org/
related_modules:
  - 04-Cryptography
  - 13-Security-Research-and-Case-Studies
  - 15-References-and-Resources
---

# arXiv Website

arXiv is a free distribution service and open-access archive for scholarly articles. It covers physics, mathematics, computer science, quantitative biology, quantitative finance, statistics, electrical engineering and systems science, and economics. Security researchers use it for preprints in cryptography and security. See also [[00-Website-Index]].

> [!info]+ Key idea
>
> Use arXiv to find new work and open versions of papers. Never describe an arXiv posting as peer reviewed by arXiv. The site states clearly that it does not review material.

## Record at a glance

| Field | Value |
|---|---|
| Name | arXiv |
| Official URL | https://arxiv.org/ |
| Owner or publisher | arXiv, supported by member institutions and funders |
| Main topics | Scholarly preprints across science and engineering, including cryptography and security |
| Content type | Open-access preprint repository |
| Technical depth | Advanced |
| Publication frequency | Continuous submissions; subject listings update regularly |
| Target audience | Researchers, graduate students, and advanced practitioners |
| Access | Free |
| Reliability assessment | Variable by paper. The archive is not a peer-review body. |
| Related vault modules | `04-Cryptography/`, `13-Security-Research-and-Case-Studies/`, `15-References-and-Resources/` |
| Last verified | 2026-11-27 by direct fetch |

## What the site says about itself

The homepage states that arXiv is a free distribution service and an open-access archive for more than 3.2 million scholarly articles. It lists the subject areas and gives a direct warning: materials on the site are not peer-reviewed by arXiv. The footer acknowledges support from major funders, member institutions, and contributors.

That warning is the most important fact in this note. A preprint becomes more trustworthy when a peer-reviewed version appears elsewhere, but the arXiv posting itself carries no guarantee of review.

## Main topics covered

The subject browse list is organized by archive. For security study, the Computing Research Repository (CoRR, the computer science section of arXiv) is the relevant area. Its listed categories include Artificial Intelligence, Computational Complexity, Computers and Society, Cryptography and Security, Distributed, Parallel, and Cluster Computing, Formal Languages and Automata Theory, Information Retrieval, Machine Learning, Networking and Internet Architecture, Operating Systems, Programming Languages, Software Engineering, and Sound.

Mathematics is also relevant. It includes Information Theory, Logic, Number Theory, and Probability. Physics categories include Quantum Physics, which supports post-quantum research.

Each category offers new listings, recent listings, and search. That makes it possible to follow a field day by day.

## How the site is organized

The homepage provides a search box, a submit link for authors, and a subject browse list. Navigation includes About arXiv, How to Submit to arXiv, Membership and Giving, and Who We Are. Links for help, contact, subscribe, copyright, privacy, accessibility, and operational status appear in the footer.

A paper page normally shows a title, authors, an abstract, a submission date, a version history, and download formats. Version history matters. A paper may have several versions, and a claim can change between them.

> [!warning]+ Version discipline
>
> Record the version number and date when you summarize a preprint. A later version may fix an error. An early version may contain a claim the authors withdrew.

## Practical value for study

1. Use arXiv to find work early. Many papers appear here before a conference version.
2. Check whether a peer-reviewed version exists. Search the title in IEEE Xplore, USENIX, or the ACM record.
3. Compare versions. If a claim changed between version one and version two, note that in your summary.
4. Use the Cryptography and Security category to build a reading list for `04-Cryptography/`.
5. Store summaries in `13-Security-Research-and-Case-Studies/` with the source status marked as preprint.

A good habit is to write two labels on every paper note. The first label is the source type: preprint, conference paper, or journal article. The second label is the claim status: author claim, reviewed result, or replication. That prevents an unreviewed preprint from becoming a fact in your own writing.

## Reliability assessment

Reliability is per paper, not per site. arXiv is good at distribution and poor at filtering. Authors choose what to post. Moderation checks scope and formatting, not correctness.

Strengths include open access, fast publication, version history, and links to source material. Weaknesses include uneven quality, no peer review by the archive, and the presence of early drafts that may never be revised.

Compare with [[USENIX-Website]], where proceedings are reviewed, and [[IEEE-Website]], where the publication record is formal. arXiv complements them. It does not replace them.

## Strengths

- Free access to a very large research collection.
- Fast discovery of new work.
- Version history supports careful citation.
- Strong coverage of cryptography, machine learning, and systems topics.
- Clear statement that the archive does not peer review.

## Limitations and cautions

- No peer review by arXiv. Treat every claim as an author claim until checked.
- Advanced reading level.
- Some papers are withdrawn or superseded. Check the current version.
- Search results can be broad. Use exact category filters.
- A preprint may differ from the published version. Cite the version you read.

## Related vault modules

Paths below point to other modules and are written as text.

- `04-Cryptography/` for cryptographic research.
- `13-Security-Research-and-Case-Studies/` for summaries and review templates.
- `15-References-and-Resources/` for the Research Papers folder and metadata tools.

Related notes in this domain include [[IEEE-Website]], [[USENIX-Website]], [[ACM-Website]], and [[00-Website-Index]].

## Prerequisites and vocabulary

A reader needs a few definitions before using this archive well. A preprint is a manuscript posted before formal peer review. Peer review is evaluation by other experts before publication. A version is a numbered revision of the same manuscript. An identifier is a stable string that points to one record. An abstract is a short summary at the top of a paper. A threat model is the set of assumptions about what an attacker can do.

With those terms, the site becomes easier to use. You can tell what you are reading and how settled it is.

## The preprint lifecycle

A typical security paper moves through several stages. Understanding the stages prevents a common error, which is treating every stage as equally confirmed.

1. An author writes a manuscript and posts it to a subject category.
2. Readers may comment or cite it. The archive does not certify correctness.
3. The author submits a revised version to a conference or journal.
4. A program committee reviews it. Reviewers may reject it or request changes.
5. A reviewed version appears in proceedings. The author may update the preprint to match.
6. Later work may reproduce, extend, or contradict the result.

A learner should record which stage a source reached. A summary based on step one is a summary of an author claim. A summary based on step five is a summary of a reviewed result. Both are useful. They are not the same evidence.

## Comparison with reviewed venues

| Source | Review status | Access | Best use |
|---|---|---|---|
| arXiv | Not reviewed by the archive | Free | Early work, open versions, version comparison |
| USENIX | Peer-reviewed proceedings | Open access | Reviewed systems and security research |
| IEEE Xplore | Peer-reviewed papers and standards | Mixed access | Publication records and formal standards |

Use arXiv for discovery. Use a reviewed venue for the version you cite in a final note.

## Worked example: from preprint to reviewed paper

Suppose you find a preprint claiming a new side-channel attack. You record the title, authors, posting date, and version in your notes. You then search the exact title in a conference proceedings index. If you find a reviewed version, you compare the abstract and the evaluation section. You write down three differences. You then check whether the reviewed paper changed the threat model. Finally, you write your summary from the reviewed paper and keep the preprint as background.

If no reviewed version exists, you label the claim as a preprint claim. You do not write that the attack is confirmed. That single sentence prevents a serious error in a technical note.

## Common mistakes

- Describing a preprint as peer reviewed because it looks like a paper.
- Citing version one when version three changed the result.
- Copying an abstract into your notes and calling it a summary.
- Ignoring the publication venue of the final version.
- Treating a high number of downloads as evidence of correctness.
- Assuming that all categories are equally relevant to security. The Cryptography and Security category is the right starting point.

## Study exercises

1. Pick one paper from the Cryptography and Security category. Record its metadata without reading the body. Then read the abstract and write three questions.
2. Find the reviewed version of that paper or write a note explaining why you could not.
3. Compare two versions of a paper. List every changed claim you can find.
4. Write a short paragraph that states a result at the correct confidence level: author claim, reviewed result, or replicated result.

## Note maintenance guidance

The archive count on the homepage will grow. Do not treat the number in this note as permanent. Record it as a statement from the site on the verification date. Re-check the peer-review statement before you update this file, because archive policies can change.

## Glossary for this site

A preprint is a manuscript posted before formal peer review. Peer review is evaluation by other experts before publication. An archive is a collection of stored documents. CoRR means Computing Research Repository, the computer science section of arXiv. A subject category is the labeled area a manuscript is posted under. A version is a numbered revision of a manuscript. A submission date is the day a version was posted. An abstract is a short summary at the start of a paper. A citation is a reference to another work. A withdrawn paper is one the authors or the archive have removed from active distribution.

These definitions explain why the site needs careful handling. A preprint can be read and cited, but it carries no guarantee of review. A version number tells you which text you read. A withdrawn paper should not be used as current evidence.

## Self-check

1. Does arXiv peer review the material it hosts?
2. What is CoRR?
3. Which subject category covers Cryptography and Security?
4. Why must you record a version number?
5. What is the difference between a preprint and a conference paper?
6. How do you check whether a reviewed version exists?
7. Which reviewed portal in this folder offers open access?
8. Where should your own paper summaries be stored?

## Verification status

The address `https://arxiv.org/` was fetched directly on 2026-11-27 and returned the arXiv homepage with the subject list and the statement that materials are not peer-reviewed by arXiv. Status is `MAINTAINED`. The article count is reported as the site's own statement. No specific paper is asserted.

## References

- [arXiv](https://arxiv.org/) — arXiv. Accessed 2026-11-27.
- [arXiv homepage subject browse and peer-review statement](https://arxiv.org/) — arXiv. Accessed 2026-11-27.
