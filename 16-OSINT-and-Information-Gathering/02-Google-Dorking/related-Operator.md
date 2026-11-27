---
title: related Operator
aliases:
  - Google related Operator
  - Similar Sites Search
tags:
  - osint
  - google-dorking
  - advanced-operators
  - deprecated
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# related Operator

> [!info]+ Key idea
>
> `related:` once asked Google for sites similar to a given site. It is not part of current official operator documentation and should be treated as unsupported. Use it only as a historical concept; do real work with documented operators.

## Introduction and purpose

Older search guides list `related:` as a way to discover websites similar to a known one. A researcher would type `related:example.edu` and hope to see other sites with comparable content. The idea was useful for mapping a field: find one relevant site, then find its neighbours.

That capability is no longer a dependable part of Google Search. Google's current operator documentation does not list `related:`. Google still shows automatically generated "related searches" and "related results" after you interact with results, but those features are different. They are suggestions produced by the system, not an operator you control.

This note keeps the topic for two reasons. First, you will encounter `related:` in older books and training material. Second, understanding why it was removed teaches a broader lesson: search operators change, and a method must be verified against current documentation.

> [!note]+ Terms
>
> Deprecated: a feature that was once available but is no longer supported or documented. Related searches: automatically generated query suggestions shown after a search. Related results: extra results added after a user clicks a result. Neither is the same as the old operator.

## Technical and historical background

The original operator appears to have worked by returning a set of sites that the engine considered similar to the target domain, based on shared links, shared topics, and co-occurrence in search behaviour. The exact method was never fully published.

Over time Google reduced and then removed many experimental operators. Google's help centre now lists a short, stable set: quotation marks for exact matches, `site:`, `-`, `before:`, `after:`, and `filetype:`. Google Search Central's debugging page lists `filetype:`, `imagesize:`, `site:`, and `src:`. `related:` appears in neither list.

The absence from documentation is strong evidence that you should not build a repeatable method around it. An operator can still appear to work for a while after documentation changes, or return unrelated results that look like a match. Neither is reliable.

## Why this matters for verification

Consider what happens if you trust an unsupported operator. You run `related:example.edu`, see a list of sites, and conclude they are peers of your target. In reality, the engine may be showing generic results, suggestions, or cached behaviour. Your conclusion would rest on a feature that no longer exists. That is a verification failure.

The safe rule: if an operator is not in current official documentation, treat any output as unverified. Confirm with documented operators and direct source reading.

## What to do instead

For authorized, benign work you can replace the old goal with documented methods:

1. Use `site:` from [[site-Operator]] to study one known domain.
2. Use `OR` from [[OR-Searches]] with an explicit list of peer names you already know.
3. Use `intitle:` from [[intitle-and-allintitle]] with a shared phrase that defines the field.
4. Record each source directly. Do not treat an algorithmic suggestion as evidence of a relationship.

On a domain you own, you can check how your public site is described externally by searching your organisation's name with an exclusion for your own domain:

```text
("Example Training" OR "Example Training Institute") -site:example-training.edu
```

This is a safe, repeatable query. It returns external pages that use your names. You can then read them to see which organisations discuss yours. That is a defensible substitute for the old "similar sites" idea.

> [!warning]+ No sensitive discovery
>
> Do not use any of these methods to locate credentials, private documents, or vulnerable systems on third-party infrastructure. Similarity discovery is only for public, authorized research questions.

## Verification and analysis

If you find `related:` in an old guide, apply this test:

1. Check Google Search Help for the current operator list.
2. Check Google Search Central's debugging page.
3. If the operator is absent, mark it unsupported in your notes.
4. Try it on a domain you own and inspect the results carefully.
5. Decide whether the output is meaningful or just generic.

Common errors when reading old guides:

- Treating a historical example as current practice.
- Confusing related searches with the old operator.
- Assuming a result list implies a formal relationship between sites.
- Reporting suggested sites as corroborating evidence.

Confidence: any output from an unsupported operator carries low confidence. Documented operators plus direct reads carry higher confidence.

## Practical implementation

The safe automation target is a local log of peer domains and the queries used to find them. The Python script below stores a list of known peers and builds an `OR` query that you can run manually.

```python
from pathlib import Path
from urllib.parse import quote_plus

peers = [
    "example-training.edu",
    "example-campus.edu",
    "example-labs.edu",
]

query = " OR ".join(f'site:{peer} "laboratory safety"' for peer in peers)
url = "https://www.google.com/search?q=" + quote_plus(query)

Path("peer_query.txt").write_text(query + "\n" + url + "\n", encoding="utf-8")
print(query)
```

Explanation:

- `peers` is a list you supply, based on knowledge or authorized sources.
- The generator creates one `site:` clause per peer and joins them with `OR`.
- The output is written for manual searching, not submitted automatically.
- The query requires the same phrase on each peer domain, which makes comparison fair.

Expected output: one printed query string and a file with the query and URL. This is illustrative and depends on your list.

Dependencies: Python 3.8 or later, standard library only. Installation: none. Errors: an empty list creates an empty query; check the list first. Limits: the script does not confirm that the peers are genuinely related. That is an analytical judgement you must make and record.

## Advanced topics

Enterprise self-audit can use the peer-list method to see how similar organisations describe a shared topic. Keep the comparison within public material and record the date. This is a market-style observation, not an intelligence claim about any peer.

Multi-source workflows should list how each source was found. A source found through a documented query is easier to defend than one found through an unsupported operator or an algorithmic suggestion.

Automation limits: do not automate query submission. Build queries locally and run them manually. Use official interfaces when programmatic access is permitted.

## Common mistakes

- Teaching `related:` as a current operator.
- Treating related searches as evidence.
- Assuming similarity implies affiliation.
- Reusing a decades-old query guide without checking documentation.
- Reporting low-confidence suggestions as findings.

## Field Notes and Extended Cases

### What the removal teaches

The story of `related:` is a case study in operator lifecycle. A feature appears, researchers adopt it, guides are written, and then the provider changes or removes it. The guides remain online. A new researcher reads an old guide and adopts a method that no longer works. The result is not a broken query; it is a broken premise.

The fix is a habit: check the current official operator documentation before you trust any operator. Google's help centre lists a short current set. Google Search Central's debugging page lists another short set for site owners. If an operator is absent from both, treat it as unsupported even if you find an old example that appears to work.

This habit applies beyond this one operator. It is the practical meaning of verification in a changing technical environment.

### Why similarity is an analytical claim

Even when a similarity feature works, the output is a suggestion. A list of sites that resemble a target does not prove affiliation, shared ownership, or coordination. It may reflect shared links, shared vocabulary, or nothing more than the behaviour of other users.

In research writing, similarity must be earned. You show that two organisations share a named project, that their public pages link to each other, or that a document names both. Each of those is a separate observation from a separate source. An algorithmic suggestion is a prompt to look, not a result to cite.

### Detailed scenarios on owned material

Scenario one: finding external descriptions. Search your organisation's two public names joined with `OR`, with an exclusion for your own domain. Read the external pages. If a page describes your work, note the description. That is a defensible substitute for asking a search engine for similar sites.

Scenario two: comparing peer vocabularies. Choose a small set of peer domains you already know from authorized sources. Search the same public phrase on each with `site:`. Compare how each describes the topic. Record the exact query and the date. This is a fair comparison because the method is identical.

Scenario three: an old guide appears. You find a training article that recommends `related:example.edu`. Check the current help page. Add a note in your own materials that the operator is not currently documented. Verify any output on a domain you own before using it.

Scenario four: a suggestion is not a source. After a search, Google shows related searches generated by the system. If one looks useful, treat it as a new question to investigate. Do not cite the suggestion itself.

### Method and reproducibility

Record how you found every source. "Found through a related search suggestion" is valid provenance, as long as you then open the source and cite the source, not the suggestion. "Found through `related:`" is weak because the operator may no longer exist.

Use documented methods for anything you plan to repeat. `site:`, exact phrases, exclusions, and `OR` are stable enough for a logged method. Confirm each on owned material.

When you write a method section, say which operators you used and which you deliberately avoided. A reader who knows that you avoided unsupported operators will trust the result set more.

### Questions readers ask

Does `related:` work today? It is not in current official documentation. Treat it as unsupported.

What are related searches then? Automatically generated query suggestions shown by the interface. They are not an operator.

Can a suggestion be useful? Yes, as a lead. Open the source and verify it.

Why is similarity not proof? Because suggestions can reflect many signals that have nothing to do with a formal relationship.

What should I use instead? `site:` on known domains, `OR` with explicit names, and direct reading of sources.

Is this a safety issue? It is a verification issue. Using an unsupported operator can produce a result set you cannot explain.

## Reference Cases: Similarity and Its Substitutes

1. An old guide recommends `related:`. Check current documentation and mark it unsupported.

2. A related search suggestion appears. Treat it as a new question, not a source.

3. External descriptions of your organisation. Search your names with `OR` and exclude your own domain. Read each page.

4. A peer list you already know. Search the same phrase on each peer domain with `site:` and compare wording.

5. Similarity is not affiliation. Shared vocabulary does not prove a relationship.

6. A copied description. Trace it to the original before treating it as independent.

7. A method section. State which operators you used and which unsupported ones you avoided.

8. A colleague uses the old operator. Show the current documentation and compare results on owned material.

9. A suggestion leads to a useful page. Cite the page, not the suggestion.

10. A similarity claim in a report. Support it with named links, shared projects, or documents, not an algorithm.

11. Scope. Do not use similarity discovery to probe third-party systems.

12. Reproducibility. Record the exact documented queries you used instead.

Questions: does the operator work today? It is not documented. What replaces it? `site:`, `OR`, and direct reading. Is a suggestion evidence? No.

## Case Review: Working Without an Unsupported Operator

1. An old guide recommends `related:`. Check current documentation and mark it unsupported.

2. A related search suggestion appears. Treat it as a question, not a source.

3. A suggestion leads to a useful page. Cite the page, not the suggestion.

4. External descriptions of your organisation are needed. Use names with `OR` and exclude your own domain.

5. A peer list is needed. Use domains you already know from authorized sources and `site:`.

6. Similarity is claimed because two sites share words. Shared vocabulary is not a relationship.

7. An old operator appears to work. Verify on owned material and note the date.

8. A method section omits the operator list. Add it so a colleague can repeat the search.

9. A similarity claim appears in a report. Support it with named links, projects, or documents.

10. A page is found through `site:` on a third-party domain for benign research. That is acceptable only within scope.

11. A query is designed to find sensitive material on a peer. Out of scope. Stop.

12. Results change between runs. Record the date and settings.

13. A colleague still uses the old operator. Show the current documentation.

14. A source is found through a suggestion and then opened. Cite the source and its content.

15. A report says 'similar sites were found'. Replace with the actual names and evidence.

Takeaway: use documented operators and direct reading. Similarity is an analytical conclusion, not a query result.

## Extended Case Study: Mapping a Field Without a Removed Operator

A student wants to learn which organisations work on a shared public topic. An old guide recommends `related:`, but current official documentation does not list it. The student builds a defensible substitute.

First, the student names the problem precisely. The goal is not to find sites the engine considers similar. The goal is to find public pages from organisations that discuss the same topic. That is a question about content, and content questions can be answered with documented operators.

The student starts with a known organisation and searches its name in quotes with an exclusion for its own domain. External pages that mention it are recorded. Each page is opened and classified: a genuine mention, a copy, or an unrelated use of the same words. This produces a short list of organizations rather than an algorithmic similarity set.

Next, the student uses those names to form an `OR` query with a shared topic phrase. Each alternative is tested alone before the combined query is run. The result set is compared across the alternatives. Any page that disappears in the combined query is checked separately. This prevents the student from losing a source without noticing.

The student also tries the same topic phrase with `site:` on each known domain. This gives a fair comparison because the method is identical for each organisation. Differences in wording are recorded as observations. The student does not claim that two organisations are affiliated merely because they use the same phrase.

When writing the report, the student states the exact documented queries, the date, and the settings. The report explains that the unsupported `related:` operator was deliberately not used. It describes similarity only where evidence exists, such as a public page naming both organisations or a shared published project.

The case teaches a general lesson. When a tool changes, restate the underlying question and find a documented path to it. The question survives the tool. A method built on an unsupported operator does not.

## Additional Practice: Replacing a Removed Capability

When a tool disappears, write down what you were trying to learn before you look for another tool. The old `related:` operator promised a list of similar sites. The underlying research goal is usually more specific: find public pages from organisations working on the same topic, or find how an organisation is described outside its own site.

Both goals can be approached with documented operators. For external descriptions, search the organisation's names joined by `OR` and exclude its own domain. Open each result and classify it. For a topic comparison, take a list of organisations you already know from authorized sources and run the same phrase with `site:` on each domain. Identical method across domains makes the comparison fair.

Record the names and the domains you used. A similarity claim must rest on named evidence, such as a public page that mentions both organisations or a published project that lists them. An algorithmic suggestion is a prompt to look, not a source to cite. If a search feature suggests a related query, open a result from it and cite the result.

Note in your method that the unsupported operator was deliberately avoided. This tells a reviewer that the result set was built from documented queries they can repeat. State the date and the settings, because results change.

The broader lesson applies to every operator in this module. Documentation is part of the method. An operator that is absent from current official documentation is not a dependable foundation for a finding, even if old guides still recommend it.

## Additional Notes: Verification in a Changing Environment

### Operators have a lifecycle

Technological features appear, spread, and often disappear. A search operator that was reliable a decade ago may be removed while guides explaining it remain online. This is not a rare edge case. It is the normal lifecycle of features provided by a changing service.

The practical consequence is that a research method cannot be inherited from an old guide without verification. Check the current help centre and the current developer documentation. If an operator is absent, treat it as unsupported. If it appears to work, test it on a domain you own and record the date. An observed behaviour on one day is not a permanent guarantee.

This applies to every operator, including ones this module teaches as documented. Documentation itself can change. A method section should state when the check was performed.

### Restating the goal before replacing a tool

When a tool is removed, write down the underlying question before looking for a substitute. The old `related:` operator produced a list of sites considered similar. The real question is usually about public content: which organisations discuss this topic, or who mentions our organisation. Both can be answered with documented queries and direct reading.

Use `OR` with a list of names you already know from authorized sources. Use `site:` to compare identical phrasing across known domains. Use an exact phrase with an exclusion for your own domain to find external descriptions. Each of these produces a candidate set you can explain.

An algorithmic suggestion is a starting point. If a related search suggests a query, run it and open the results. Cite the results, not the suggestion. A similarity conclusion must rest on named evidence such as a public page that mentions both organisations or a published project that lists them.

### Writing the method honestly

A report should say which operators were used and which were deliberately avoided. This tells a reviewer that the result set was built from documented queries. It also prevents a reader from assuming that an absent operator was overlooked.

Record the date, region, and language setting for every query. State that results change over time. If a claim depends on a particular result appearing, assign low confidence. The method note is part of the evidence, not an administrative detail.

## Related notes

- [[OR-Searches]]
- [[site-Operator]]
- [[cache-Operator]]
- [[Indexing-Limitations]]
- [[Search-Automation-Limits]]
- [[Query-Refinement]]

## References

- [Refine Google searches](https://support.google.com/websearch/answer/2466433) — Google Search Help, 2025. Accessed 2026-11-27.
- [Overview of Google search operators](https://developers.google.com/search/docs/monitor-debug/search-operators) — Google Search Central. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [How Google Search works](https://developers.google.com/search/docs/fundamentals/how-search-works) — Google Search Central. Accessed 2026-11-27.
- [Get started with Search Console](https://developers.google.com/search/docs/monitor-debug/search-console-start) — Google Search Central. Accessed 2026-11-27.
- [site: search operator](https://developers.google.com/search/docs/monitor-debug/search-operators/all-search-site) — Google Search Central. Accessed 2026-11-27.
