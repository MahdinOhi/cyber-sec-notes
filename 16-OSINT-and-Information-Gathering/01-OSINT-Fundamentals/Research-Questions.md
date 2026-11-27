---
title: Research Questions
aliases:
  - OSINT Questions
  - Question Design
tags:
  - osint
  - process
  - planning
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Research Questions

> [!info]+ Key idea
>
> A good research question is neutral, specific, answerable from public sources, and time-bound. It decides what collection is relevant before any searching begins.

This note explains how to write and refine questions. Examples concern an owned lab domain and synthetic records.

## Fundamentals

### Why questions come first

A question sets the boundary between relevant and irrelevant material. Without it, every interesting page seems worth collecting. That wastes time and increases the chance of touching personal data.

The question also sets the evidence standard. A question about a publication fact needs one authoritative record. A question about current operation may need an authorised active check. Writing the question makes that choice visible.

### Question types

- Factual: what is recorded? Example: which name appears in a certificate?
- Comparative: how do two sources differ? Example: does DNS agree with the certificate list?
- Temporal: what changed? Example: which address was published in 2024 versus 2026?
- Explanatory: why might a pattern exist? These need the most caution because public data rarely proves cause.
- Evaluative: should an exposure be reduced? These depend on a decision maker's criteria.

Factual and comparative questions suit OSINT best. Explanatory questions often end as unknowns.

### Neutral wording

A neutral question does not assume the answer. "What public exposure exists for the lab domain?" is neutral. "How exposed is the lab domain?" hints at a result. "Prove the lab is secure" is not a question and sets an impossible standard.

Neutrality reduces confirmation bias. It also makes the report more credible because the reader can see that the researcher did not start with a verdict.

### Question qualities

Use six tests.

1. Specific: names the subject and attribute.
2. Answerable: public sources can supply evidence.
3. Scoped: concerns systems or organisations, not private people.
4. Time-bound: states a date or period.
5. Neutral: does not assume the answer.
6. Useful: the answer supports a decision.

A question that fails one test should be rewritten.

## Technical Internals

### Decomposition

Break a main question into subquestions that map to source types.

```mermaid
flowchart TD
  M["Main question"] --> S1["Subquestion about publication"]
  M --> S2["Subquestion about history"]
  M --> S3["Subquestion about agreement"]
  S1 --> C["Certificate records"]
  S2 --> A["Archives"]
  S3 --> D["DNS records"]
  C --> E["Evidence set"]
  A --> E
  D --> E
```

Each subquestion has a source family. This prevents a researcher from using the wrong source for a part of the question.

### From question to query

A query is a concrete instruction to a source, such as a search string or a DNS lookup. One question may need several queries. Record both the question and the queries used, because search results depend on wording.

Write the query in the source record. A reviewer can then repeat it. Queries should not seek credentials, secrets, or private documents.

### Question families and source fit

| Question family | Good source fit | Weak source fit |
|---|---|---|
| What is published? | Official pages, registries | Social posts |
| What was published earlier? | Archives | Current search index |
| Which name maps where? | DNS | Search snippets |
| Which names were certified? | Certificate logs | Reputation sites |
| What changed over time? | Dated records compared | Undated pages |

### Question identifiers

Use stable identifiers such as `Q-01`. Link requirements, questions, and findings through identifiers. This keeps a report readable when several questions are active.

## Verification and Analysis

### Testing a question before collection

Ask whether a public source can answer it. If the answer depends on internal configuration, private records, or a person's identity, rewrite it or record it as a gap. Do not collect material that the question does not need.

### Spotting loaded questions

A loaded question contains its conclusion. "Why is the service misconfigured?" assumes a misconfiguration. Neutral version: "What configuration is published for the service?" Loaded questions cause confirmation bias even before collection.

### Refining after evidence

Questions can change when evidence appears. Record the change with a reason. Keep the original question so the report can explain why the answer shifted. Silent rewriting makes a report look consistent when it is actually different work.

### Overly broad questions

"Everything about the domain" is not a question. Narrow it by attribute, source type, and date. A narrow question with a clear answer is more useful than a broad one that never finishes.

## Practical Implementation

### A question checker in Python

Objective: flag questions that are too short, loaded, or missing a time marker.

Dependencies: Python 3.11 or newer, standard library only. No network access.

```python
from dataclasses import dataclass

LOADED_WORDS = ("prove", "why is", "obviously")

@dataclass(frozen=True)
class Question:
    qid: str
    text: str

    def problems(self) -> list[str]:
        issues = []
        low = self.text.lower()
        if "?" not in self.text:
            issues.append("not written as a question")
        if len(self.text.split()) < 8:
            issues.append("too short")
        if any(word in low for word in LOADED_WORDS):
            issues.append("loaded wording")
        if not any(token in self.text for token in ("2026", "2025", "date", "day")):
            issues.append("no time marker")
        return issues

question = Question(
    qid="Q-01",
    text="Which public host names appear for the lab domain on 2026-11-27?",
)
print(question.problems() or "ok")
```

Key functions: `problems` returns all issues at once. The loaded-word list is deliberately short; it catches common cases only. The time-marker check is a reminder, not proof that the question is time-bound.

Expected output: `ok`. Code validation is NOT_TESTED.

Common errors: adding a year to a loaded question and treating it as fixed. Limits: the script cannot judge whether the question is answerable from public sources.

### Question worksheet in text

```text
ID: Q-01
Question: Which public host names appear for the lab domain on 2026-11-27?
Subquestions: publication, agreement, history
Source fit: certificates, DNS, archive
Decision supported: which published names to review internally
Queries to run: certificate log search for the domain, public DNS lookup
Scope note: public sources only, no personal data
Stop: two passes with no new names
```

Explain the fields: Subquestions map to sources. Queries record the exact wording used. Scope note prevents drift. Stop ends the work.

## Advanced Practice

### Question libraries

A team can keep a library of standing questions for repeated audits. Each has a definition, source fit, and evidence standard. New tasks reuse questions with a new date. This makes results comparable over time.

### Automation limits

A script can check question form. It cannot judge usefulness or bias fully. Keep a human review before collection, especially for explanatory questions.

### OPSEC and privacy

Questions can reveal intent if shared. Keep the worksheet inside the authorised team. Do not write questions about private individuals. Do not write questions whose purpose is to find credentials or secrets.

### Enterprise self-audit

Owned domains make good questions. "Which of our names appear in public logs?" and "Which old pages are still archived?" are answerable, scoped, and useful. Both support a concrete decision.

### Research findings

Studies of research practice show that well-specified questions reduce irrelevant collection and make results easier to check. The practical step is small: write the date and the source fit beside every question before searching.

## Common Mistakes

- Starting with a broad topic instead of a question.
- Using a question that assumes the answer.
- Ignoring dates.
- Asking a question that needs private data.
- Changing a question without a log.
- Recording queries but not questions.

## Key Takeaways

1. Write a neutral, specific, time-bound question first.
2. Map subquestions to source families.
3. Record queries so results can be repeated.
4. Rewrite loaded and overly broad questions.
5. Log changes with reasons.

## Refining Six Questions

Each question below starts weak and is rewritten. The rewrite adds a date, narrows the subject, or removes an assumption. All examples use the synthetic lab domain.

### Question one: the topic masquerading as a question

Weak: "Domain exposure." This is a topic. It has no subject attribute, no date, and no answer test.

Rewrite: "Which public host names appear for `osint-lab.example` on 2026-11-27?" The subject is the domain, the attribute is host names, and the date is fixed. A reviewer can check it.

### Question two: the loaded question

Weak: "Why is the lab service misconfigured?" It assumes a misconfiguration and asks for a cause that public records may not show.

Rewrite: "What configuration does the lab publish for its service on 2026-11-27?" The neutral version asks what is published. If a problem is visible, the report can state it. If not, no cause is invented.

### Question three: the current-state trap

Weak: "Is the lab service active?" Public records cannot prove current operation.

Rewrite: "Which public records show the lab service on 2026-11-27?" This is answerable. Add a gap line: "Current operation requires an authorised check." The rewrite turns an unanswerable question into an answerable one plus a gap.

### Question four: the personal-data trap

Weak: "Who runs the lab account?" This asks about a person and needs private data.

Rewrite: "Which organisation is named in public registration data for the lab domain?" The answer concerns an organisation and a public record. No individual is targeted.

### Question five: the undated comparison

Weak: "Did the lab address change?" Change relative to what date?

Rewrite: "Does the address published for the lab domain on 2026-11-27 differ from the address in the 2024 archive snapshot?" Two dates make the comparison checkable. The finding will name both dates.

### Question six: the query that seeks secrets

Weak: "Can I find exposed keys for the lab?" This is out of scope. There is no acceptable rewrite that keeps the purpose. Replace it entirely: "Which public documents mention the lab domain?" If a document contains a secret by accident, do not open or store it; report through the proper channel.

### Writing query strings from questions

A question maps to one or more queries, but not every query is a search engine string. For DNS, the query is the name and record type. For a certificate log, the query is the domain string. For an archive, the query is the URL and a capture date. Write the exact query in the source record so a reviewer can repeat it.

Never write a query whose purpose is to find credentials, private documents, secrets, or vulnerable third-party systems. The rewrite in question six shows the right move: change the question, not the wording of the forbidden query.

### A question register you can reuse

```text
ID: Q-01
Question:
Subquestions:
Source fit:
Decision supported:
Allowed fields:
Excluded fields:
Queries planned:
Stop condition:
```

Fill this before collection. Allowed fields and excluded fields keep privacy decisions beside the question. The stop condition ends the work. The source fit prevents using a source for a claim it cannot support.

## Questions Beginners Ask

How many subquestions per question? Two to four for a small task. More than that usually means the main question is too broad.

Should a question mention a tool? No. It mentions the subject and the attribute. The tool is chosen later to answer it.

Can I reuse a question next month? Yes, with a new date. Keep the old version so results remain comparable.

What if the evidence answers a different question? Record the new question with a new identifier. Do not silently swap it.

Is "why" ever acceptable? Only when public sources can support a cause. Most "why" questions in this domain become gaps.

Do I need a question for every tool run? No. One question can need several queries. Every query should trace to a question.

Can a question be about an organisation? Yes. Keep it about the entity's public records, not about its staff as individuals.

## Practice Exercises

1. Rewrite four weak questions using the six tests from this note.
2. For one rewritten question, list the exact queries you would run and the source type for each.
3. Fill a question register for a task about a domain you own. Include excluded fields and a stop condition.

Invent all values. Do not run the queries.

## A Question Set From Start to Finish

This section builds a full question set for one synthetic task. The target is the lab domain and the date is 2026-11-27.

### The decision

The owner asks whether to change any published detail. That is a decision, not a question. The researcher writes the decision at the top of the register so every question can be checked against it.

### Primary question

Which public host names appear for the lab domain on 2026-11-27? It is specific, answerable, scoped, time-bound, neutral, and useful. Subquestions: which names are published, and in which source types.

### Supporting questions

Which of those names appear in two independent source types? This affects confidence. It needs an upstream field in each record.

Which public pages mention the lab domain? This adds context. It is secondary because the decision can be made without it.

Which archived pages from 2024 mention the domain? This is historical. It cannot answer a current question, so the date is in the question.

### Gap question

Which of the published names are active now? Public records cannot answer it. Write it in the register with status gap and a reason. Do not attempt an active check outside the lab.

### Query mapping

For the primary question, the queries are a certificate log lookup for the domain string and a public DNS lookup for the same string. Record the exact query text in the source record. For the historical question, the query is the URL plus the capture year. For the page question, the query is a search string that contains the domain name and no other operator. None of these queries seeks credentials, secrets, or private documents.

### Field policy

Allowed fields: source ID, reference, time, type, claim about the system, confidence, scope. Excluded fields: names of people, personal email addresses, personal usernames. Add these lines to the question register so the question and its data limits are written together.

### Stop

Stop when two independent source types agree on at least one name, or after two passes with no new names. The first condition is evidence-based; the second is effort-based. Either ends collection.

### Review of the set

Read every question and ask which decision it supports. If a question supports no decision, remove it. Read every question and ask whether a public source can answer it. If not, mark it as a gap. Read every question and ask whether it assumes an answer. Rewrite loaded wording.

The finished set has one primary question, three supporting questions, one gap, a query map, a field policy, and a stop. It fits on one page. A reviewer can use it to judge both the collection plan and the final report.

### What Changes in the Next Cycle

For the next run, copy the set and change the dates. Keep the identifiers if the questions are unchanged; add new identifiers for new questions. Compare the findings with the previous cycle using the same source records. A stable question set is what makes a repeated audit measurable.

## Question Quality in Review

When a report is reviewed, start with the questions. A finding that answers a bad question is still a bad report. Ask whether the question was written before collection and whether it stayed stable. A question that changed without a log suggests the work drifted.

Ask whether the question matches the report. A report titled around one question but answering another is confusing. Rename the report or add the real question to the register. Both fixes are better than leaving the mismatch.

Ask whether the question was answerable at all. If it required private data, it should have been marked as a gap. A researcher who quietly redefined it during collection should record that change and explain why.

Finally, ask whether the question led to a decision. If nobody used the answer, the work was practice. Label it as practice in the file. Clear labels help the next reader decide what to trust and what to reuse.

## Closing Note

A good question is small enough to answer and specific enough to check. Write it before collection, map it to sources, and keep it stable. When it changes, log the change. The report is only as good as the question it answers.

Keep the question register beside the source records. When a reviewer asks why a page was collected, the answer should be a question identifier. When they ask why a question was asked, the answer should be a decision. Those two links make the work traceable from end to end.

A question that produces no useful records is not a failure. It is a result about what public sources do not show. Record it, mark it as a gap, and move to the next question.

A question that cannot be answered is still worth recording. It tells the next researcher where public sources stop. Mark it as a gap rather than rewriting it into something easier and less useful.

A short question is not always a good question. Check that it still says what, when, and for which system. Brevity helps only after those three are present.

Write the decision beside the question. A question without a decision is hard to prioritise when time runs short.

## References

- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT Project. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
