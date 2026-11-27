---
title: "Limitations in Reporting"
aliases:
  - Limitations (Reporting)
  - Stating OSINT Limitations
tags:
  - osint
  - reporting
  - analysis
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Limitations in Reporting

> [!info]+ Key idea
>
> A limitation states what the investigation could not establish. Write limitations even when they weaken the conclusion. An honest limit makes a narrow finding more credible than a broad claim with no limits.

This note explains how to identify and report limitations. It builds on [[OSINT-Limitations]] and connects to [[Findings-Writing]], [[Confidence-Assessment]], and [[Report-Writing]]. Examples use a synthetic lab domain. No private person is involved.

Beginners often treat limitations as a weakness to hide. The opposite is true. A reviewer expects limits, and a report without them looks careless. Limitations also protect the reader from using a finding beyond its support.

## Fundamentals

### What a limitation is

A limitation is a boundary on what the evidence can support. It is not an apology. It is a precise statement about coverage, quality, or method.

Examples include incomplete source coverage, stale data, redacted records, a narrow time window, a single provider, and the passive-only nature of collection. Each limit reduces the reach of the finding in a specific way.

### Why limitations matter

Limitations make confidence meaningful. "Moderate confidence" means little until you know what could not be checked. A limitation tells the reader which part of the question remains open. See [[Confidence-Assessment]].

Limitations also prevent misuse. A report that says a host name appeared in a certificate log may be read as proof that the host is live. A limitation that says certificate records show issuance and not current service prevents that misreading.

### Types of limitation

Group limitations into four types.

1. Source limitations. The source is incomplete, redacted, stale, or biased.
2. Coverage limitations. Only some sources, regions, languages, or time periods were examined.
3. Method limitations. The method was passive only, or the tool has known weaknesses.
4. Access limitations. A provider blocked requests, a key was unavailable, or a page was removed.

Write at least one limitation from each type if it applies. A list of only one type looks selective.

### A small example

A lab audit examined a certificate log and public DNS. The finding says two host names appear in both sources. Limitations state: only two source types were used; certificate records show issuance and not live service; the observation is a snapshot in time; no archive was checked for earlier names. These four limits are short and specific.

## Technical Internals

### Tracing a limitation to a question

Each limitation should refer to a question or a finding. A generic list such as "OSINT is incomplete" is too broad to be useful. Write "Q2 could not be fully answered because no public source shows current service". This links the limit to the work. See [[Research-Questions-Reporting]].

### Limitation versus gap versus unresolved conflict

These three ideas are related but different.

- A limitation is a known boundary of the method or source.
- A gap is a question that received no evidence.
- An unresolved conflict is two sources that disagree with no tie-breaker.

Keep separate headings or labels for each. Mixing them makes the report harder to assess.

### Severity and effect

Not all limitations matter equally. Say how each one affects the finding. A missing archive check may leave older names unknown but not weaken the current observation. A blocked provider may remove a key corroborating source and lower confidence. Write the effect in one sentence.

### The limitation flow

```mermaid
flowchart TD
  A["Research questions"] --> B["Source coverage"]
  B --> C["Method and scope"]
  C --> D["Source quality"]
  D --> E["Collected gaps and conflicts"]
  E --> F["List limitations"]
  F --> G["Link each to question or finding"]
  G --> H["State effect on confidence"]
  H --> I["Review for hidden assumptions"]
```

The final step catches an assumption that has been written as a limit without evidence. For example, "the host is probably internal" is not a limitation. It is an unverified assumption and belongs in open questions.

## Verification and Analysis

### Finding your own limitations

A practical review asks six questions.

1. Which question did we not fully answer?
2. Which source type did we not use, and why?
3. Which time period is missing?
4. Which provider or region was unavailable?
5. Which tool or method has a known weakness?
6. Which conflict remains unresolved?

Write a limit for each yes. Then remove any that do not affect a finding, to keep the list useful.

### Avoiding two errors

The first error is omitting limits. The second is listing so many generic limits that the reader cannot see what matters. A long list of vague statements is as unhelpful as no list. Prefer a short list of specific limits with effects.

A third error is using a limitation to excuse a weak method. If a source was poor, say so and lower confidence. Do not write "limited by source availability" as if that made the claim strong.

### Limitations and the five evidence classes

A limitation about source quality affects source claims. A limitation about observation conditions affects observed facts. A limitation about independence affects corroborated findings. A limitation about reasoning affects analytical assessments. An unverified assumption is not a limitation; it is a statement with no support. See [[Evidence-Records]] and [[Findings-Writing]].

### Limitations and ethics

Some limits are ethical. The investigation did not contact people, did not use private data, and did not identify individuals. These are strengths of the method, but they still limit what can be concluded. Write them as boundaries. See [[Legal-and-Ethical-Boundaries]] and [[Ethical-Boundaries-Social]].

## Practical Implementation

### Store limitations as records

Objective: keep limitations structured and linked to findings.

Dependencies: Python 3.11 or newer, standard library only, no network access.

```python
from dataclasses import dataclass, asdict
import json

@dataclass
class Limitation:
    limitation_id: str
    lim_type: str
    text: str
    affects: str
    effect: str

limits = [
    Limitation("L-001", "source", "Certificate records show issuance, not live service",
               "F-001", "Cannot claim the host answers today"),
    Limitation("L-002", "coverage", "Only two source types were examined",
               "Q1", "Other public host names may exist"),
    Limitation("L-003", "method", "Collection was passive only",
               "Q2", "Current service state was not tested"),
]
print(json.dumps([asdict(lim) for lim in limits], indent=2, sort_keys=True))
```

Key functions: `dataclass` fixes the fields, and `json.dumps` writes a stable list. The `affects` field links to a finding or question ID. The `effect` field states the consequence. Both fields prevent vague limitations.

Input: illustrative limits for a synthetic lab. Output: a JSON list. Code validation for this example is NOT_TESTED in this environment.

Common errors: leaving the effect field empty, and writing a guess in the text field. Limit: the code does not check that the linked finding exists.

### Render a limitations section

```python
for lim in limits:
    print(f"- {lim.lim_type.upper()} ({lim.limitation_id}): {lim.text} "
          f"Affects {lim.affects}. Effect: {lim.effect}.")
```

Generate the report section from the records so it stays consistent with the register.

### Check for generic wording

```python
VAGUE = ["some data may be missing", "OSINT is limited", "results may vary"]
for lim in limits:
    hits = [v for v in VAGUE if v.lower() in lim.text.lower()]
    print(lim.limitation_id, hits or "specific")
```

This simple check flags broad phrases. Replace them with a specific limit and an effect.

## Advanced Practice

### Limitations in a series of reports

When several reports cover the same subject, keep a standing limitations register. Carry forward limits that still apply and mark those that were resolved. This shows progress and prevents a repeated claim from gaining unearned confidence. See [[Investigation-Planning-Reporting]].

### Linking limits to confidence

A limit that removes a key corroborating source should lower confidence. A limit that narrows scope but leaves the finding intact may not. Write the link explicitly: "Confidence is moderate rather than high because L-003 removes current service checks." See [[Confidence-Assessment]].

### Open questions

An open questions section is related but separate. It lists what a future investigation could do. Write the question and the evidence that would answer it. Do not write a speculative answer. See [[Research-Questions-Reporting]].

### Automation limits

Scripts can store and render limitations. They cannot decide which limits matter. Search providers and tools change, so a method weakness that was absent last year may exist today. Date each limitation and review it. See [[Tool-Maintenance-Status]] and [[Tool-Limits-and-API-Costs]].

### Operational security and privacy

A limitation such as "we did not use personal accounts" reveals method but not sensitive data. Keep drafts restricted, and do not describe a research identity in a shared report. See [[Investigator-OPSEC]] and [[Account-Separation]].

### Enterprise self-audit

An organisation can state limitations in a self-audit. Common limits include no active testing, no access to internal logs, and a snapshot date. These are accurate and keep the report from overclaiming. See [[Report-Writing]].

### A worked limitations review

A concrete review shows how to turn vague concerns into useful limits. Imagine the lab audit from earlier notes. The report has one finding: two host names appear in a certificate log and in public DNS. The analyst sits down with the findings, the questions, and the source register. The goal is to list every boundary that affects the reader's understanding.

The analyst starts with the questions. Q1 asked which host names appear in public records. It was answered for two source types. Q2 asked about current service. It was not answered at all. That produces the first entry: a coverage limit on Q2. The analyst writes that no source in the collection shows live service. The effect is that the report cannot say anything about current operation. See [[Research-Questions-Reporting]].

Next the analyst looks at the sources. The certificate log is strong for issuance and silent about service. That is a source limit. The public DNS answer is strong for the response at query time and silent about persistence. That is another source limit. The analyst writes both as separate entries, each linked to F-001, with a distinct effect. Writing them together would hide the fact that they fail in different ways.

Then the analyst looks at method. Collection was passive. That was a deliberate choice inside scope, but it limits what the report can say about a live host. The analyst writes a method limit with an effect: current state is unknown. This is not an apology. It tells the reader why the finding is narrow. See [[Passive-and-Active-Reconnaissance]].

Then the analyst checks for conflicts. The two sources agree on the names. There is no conflict to record. The analyst writes "No conflicts found between independent sources" in the conflicts entry instead of deleting the section. That sentence is informative because it shows that a check happened. A blank section leaves the reader unsure.

Then the analyst checks access. No archive was queried. That is a coverage limit with a specific effect: older names may be missing. If the archive had been blocked, it would also be an access limit. The analyst distinguishes the two because one was a choice and the other would have been an obstacle. That distinction matters to a reader judging effort.

Finally the analyst looks for hidden assumptions. A sentence in the draft says "the name is probably leftover". The analyst moves it to open questions and writes the evidence that would resolve it. That is not a limitation. It is an unverified assumption, and treating it as a limit would blur the five evidence classes. See [[Evidence-Records]] and [[Findings-Writing]].

The finished list has six short entries. Each has an identifier, a type, a statement, a link, and an effect. A reader can scan it in half a minute. That is better than a long essay about uncertainty, because each entry points to a specific weakness and a specific consequence.

A second worked case involves a conflict. Suppose a registry says a domain was created in 2019 and a public page says 2021. The analyst does not pick one. They write two source records with times, note the exact point of disagreement, and look for a third source. If none is found, they write an unresolved conflict limit and lower confidence. They do not average the two dates. Averaging would produce a number that no source supports. See [[Corroboration-Reporting]] and [[Confidence-Assessment]].

A third case involves an ethical boundary. The investigation did not contact people and did not use private data. The analyst writes this as a boundary limit. The effect is that intent and identity cannot be established. This is a strength of the method and a limit on the conclusion at the same time. Writing it in both lights is honest. See [[Ethical-Boundaries-Social]].

These cases share a habit. For every limitation, ask what the reader would otherwise believe that the evidence does not support. Write that sentence. If no such belief exists, the limitation may not be worth listing. This keeps the section short and specific.

### Limitations as a guide to future work

A limitations register is also a plan for the next investigation. Each entry names a question that could be answered with more source types, more time, or a different method. Carry the register forward and mark which limits were resolved. Over a series of reports, this shows real progress. It also prevents the same gap from being forgotten. See [[Investigation-Planning-Reporting]] and [[Report-Writing]].

### Common questions about limitations

Does listing limitations weaken the report? No. It narrows the claim to what the evidence supports. A narrow claim with clear limits is more credible than a broad claim with none. A reviewer expects limits and distrusts a report that has none. See [[Confidence-Assessment]].

How many limitations should I list? As many as affect a finding or a question. Do not list a generic limitation that changes nothing. Do not omit a specific one because it is inconvenient. A short list of specific limits is better than a long list of vague ones. See [[OSINT-Limitations]].

What if a limitation cannot be fixed? State it and move on. An unfixable limit belongs in the report. It does not belong in a long explanation of why the investigator could not do more. One sentence with the effect is enough. See [[Report-Writing]].

What if sources conflict? Record the conflict as its own item. Name both source IDs and the point of disagreement. Look for a third source. If none resolves it, lower confidence. Do not average the values. See [[Corroboration-Reporting]].

What if I did not look for a source at all? That is a collection gap. Say so. A gap caused by not looking is different from a gap caused by a source being unavailable. Both belong in the report, but the wording should be honest about which one applies. See [[Investigation-Planning-Reporting]].

Are ethical boundaries limitations? They are boundaries of the method. They prevent certain conclusions. A report that did not contact people cannot establish intent from a conversation. Write that as a boundary with an effect. It is a strength of the method and a limit on the reach. See [[Ethical-Boundaries-Social]] and [[Legal-and-Ethical-Boundaries]].

These answers lead to one test. For every limitation, finish the sentence with "therefore the report cannot say..." If you cannot finish it, the item may not be a limitation at all. That test keeps the section specific and useful. See [[Findings-Writing]].

### Final review of limitations

Before publication, read each limitation with its effect. The sentence should show what the reader cannot conclude. If the effect is missing, add it. If no effect exists, consider removing the item. A short specific list is better than a long generic one. See [[Report-Writing]].

Then check that conflicts are present. A report with no conflict section should say that no conflicts were found. A blank section leaves a reader unsure whether a check happened. Check also that unverified assumptions are in open questions, not in limitations. See [[Evidence-Records]].

Finally, carry the limitations forward into the next report. Mark which ones were resolved. A standing register shows progress and prevents a forgotten gap from reappearing. See [[Investigation-Planning-Reporting]].

## Common Mistakes

- Omitting limitations entirely.
- Writing a generic limit with no effect.
- Treating an unverified assumption as a limitation.
- Using a limitation to excuse a weak source.
- Listing ethical boundaries without stating what they prevent.
- Failing to link a limit to a question or finding.
- Leaving an unresolved conflict out of the list.
- Raising confidence without addressing a known limit.

## Key Takeaways

1. A limitation states what the evidence could not establish.
2. Link each limitation to a question or finding and state its effect.
3. Separate limitations, gaps, and unresolved conflicts.
4. Keep the list specific and short enough to be useful.
5. Do not hide a limitation to make a finding sound stronger.

## References

- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — Certificate Transparency project. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — json](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
