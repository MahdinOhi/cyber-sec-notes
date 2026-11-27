---
title: OSINT Lifecycle
aliases:
  - OSINT Process
  - Intelligence Lifecycle
tags:
  - osint
  - fundamentals
  - process
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# OSINT Lifecycle

> [!info]+ Key idea
>
> The OSINT lifecycle turns a question into a supported conclusion through planning, collection, recording, verification, correlation, confidence assessment, reporting, and archiving. Each step has a purpose, and skipping one weakens the result.

This note explains the lifecycle as a working process. It shows where verification and documentation belong. It also shows how to return to earlier steps when new evidence changes the question.

## Fundamentals

### What a lifecycle is

A lifecycle is a repeating set of stages that moves work from a question to an answer. The OSINT lifecycle is not a one-time checklist. It is a loop, because a finding often creates a new question.

The lifecycle has two goals. The first is accuracy: the answer should match the evidence. The second is accountability: another person should be able to retrace the work. Both goals depend on records made during collection, not after it.

### The nine stages

1. Define the research question. State what the reader needs to know and why.
2. Plan collection. Choose source types, time, tools, and scope.
3. Collect from public sources. Observe and save material lawfully.
4. Record the source and timestamp. Write where and when each item was seen.
5. Verify source reliability. Judge whether the source deserves trust for this claim.
6. Correlate with other sources. Compare independent items.
7. Assess confidence. State how strong the conclusion is and why.
8. Write findings and limitations. Report the answer with its boundaries.
9. Archive evidence. Preserve the original material for later review.

Stages one and two are design. Stages three and four are collection. Stages five through seven are analysis. Stages eight and nine are delivery and preservation.

### Why the order matters

Verification before correlation saves time. If a source is unreliable, its claims should not be combined with better data as if they were equal. Correlation before confidence also makes sense. Confidence should reflect the whole evidence set, not one item.

Archiving last does not mean it is optional. The report and the evidence must be stored together, with a way to match each claim to its source. Without that link, the report cannot be reviewed.

### A small example

Question: "Which public host names are associated with the lab domain `osint-lab.example`?"

Plan: check public certificate records and public DNS records. Do not contact any host directly. Record each observation with a time.

Collection produces three host names. One appears in both sources. Verification shows that one source is a primary registry and the other is a public log. Correlation shows that both agree on one name. Confidence is moderate for that name and low for the others. The report states the finding and the limits. The evidence is archived with hashes.

If a reader later asks about a fourth name, the lifecycle starts again with a refined question.

### Roles and responsibilities

A single researcher can perform all stages. A team usually splits them. One person plans, another collects, and a third reviews the analysis. Separation helps because a collector can become attached to a find. A reviewer who did not collect the item can question it more freely.

Whatever the structure, the person who writes the final claim is responsible for the link between that claim and its evidence.

## Technical Internals

### The lifecycle diagram

The diagram below is the standard workflow used throughout this domain. Each arrow is a hand-off. A hand-off should produce a record that the next stage can use.

```mermaid
flowchart TD
  A["Define research question"] --> B["Plan collection"]
  B --> C["Collect from public sources"]
  C --> D["Record source and timestamp"]
  D --> E["Verify source reliability"]
  E --> F["Correlate with other sources"]
  F --> G["Assess confidence"]
  G --> H["Write findings and limitations"]
  H --> I["Archive evidence"]
```

Read the diagram in three blocks. Steps A and B decide direction. Steps C and D create evidence notes. Steps E through I turn notes into a report and preserve them. A failure in the middle cannot be repaired by writing better prose at the end.

### Data flow between stages

Each stage produces a specific object.

- Question stage: a written question and success criteria.
- Planning stage: a source list, a scope statement, and a schedule.
- Collection stage: raw observations, such as a page, a record, or a response.
- Recording stage: a source record with URL, time, and observer.
- Verification stage: a reliability note for each source.
- Correlation stage: a table linking claims to sources.
- Confidence stage: a rating for each claim.
- Reporting stage: findings, limits, and recommendations.
- Archiving stage: stored files, hashes, and an index.

Thinking in objects helps with tooling. A Python script can validate that every claim in the report points to a source record. A script cannot decide whether the claim is true. That is the point.

### Where the loop closes

The loop closes in two places. First, verification can send a researcher back to collection when a source is too weak. Second, reporting can send the researcher back to the question when the evidence contradicts the original assumption.

This is not failure. It is normal investigative work. A plan that never changes is usually a plan that ignored the evidence.

### Passive and active collection inside the lifecycle

Collection can be passive or active. Passive collection reads existing public material. Active collection sends a request to a system related to the subject. The lifecycle allows both, but active contact needs an explicit scope decision. Record that decision in the planning stage, not after the request.

For the mechanics of that choice, see [[Passive-and-Active-Reconnaissance]]. For the legal frame, see [[Legal-and-Ethical-Boundaries]].

## Verification and Analysis

### Verification gates

A gate is a check that must pass before work continues. Use three gates.

- Scope gate: Is this source inside the authorised scope?
- Provenance gate: Can I identify where the item came from and when I saw it?
- Reliability gate: Is the source good enough for the claim I want to make?

If a gate fails, do not continue with that item. Mark it as excluded and record why. Exclusion notes matter because they show that the researcher considered the material.

### Correlating without forcing agreement

Correlation is the search for relationships between observations. Keep three rules.

1. Independent sources only. Copies of one article are one source.
2. Same claim only. Two sources about different things do not confirm each other.
3. Record disagreement. If sources conflict, write down the conflict.

A correlation table makes this visible. It has columns for claim, source one, source two, agreement, and note. [[Data-Correlation]] gives a fuller method.

### Confidence after correlation

Confidence follows evidence quality. High confidence needs several independent, reliable sources with no strong alternative. Moderate confidence needs at least two decent sources or one strong source with a clear mechanism. Low confidence means the claim is plausible but poorly supported.

State limitations next to confidence. A high-confidence claim can still be narrow. "The lab domain had this DNS record on this date" can be high confidence and still say nothing about today.

### Handling false information

Public sources contain false information. Some is accidental, such as an outdated page. Some is deliberate, such as a misleading post. Treat a surprising claim as a lead, not a finding. Look for an original source, a date, and independent support. See [[False-Information-and-Disinformation]].

## Practical Implementation

### A lifecycle tracker in Python

Objective: track each item through the lifecycle stages and refuse to mark an item complete when key records are missing. This is a teaching aid for process discipline.

Dependencies: Python 3.11 or newer, standard library only. No network access and no personal data. All values are synthetic.

```python
from dataclasses import dataclass, field

STAGES = (
    "question", "planned", "collected", "recorded",
    "verified", "correlated", "rated", "reported", "archived",
)

@dataclass
class LifecycleItem:
    item_id: str
    claim: str
    stage: str = "question"
    source_ids: list[str] = field(default_factory=list)
    limitations: list[str] = field(default_factory=list)

    def advance(self, next_stage: str) -> None:
        if next_stage not in STAGES:
            raise ValueError("unknown stage")
        current = STAGES.index(self.stage)
        target = STAGES.index(next_stage)
        if target != current + 1:
            raise ValueError("stages cannot be skipped")
        if next_stage == "recorded" and not self.source_ids:
            raise ValueError("a source record is required")
        if next_stage == "reported" and not self.limitations:
            raise ValueError("a limitation is required")
        self.stage = next_stage

item = LifecycleItem(item_id="L-001", claim="Synthetic lab host name observed")
for stage in STAGES[1:]:
    item.advance(stage)
print(item.stage)
```

Key functions: `STAGES` defines the allowed order. `advance` permits only the next stage, which prevents skipping documentation. The checks at `recorded` and `reported` enforce the two most common omissions. `field(default_factory=list)` avoids a shared mutable default.

Expected output: the single word `archived`. If the `source_ids` list were empty, the loop would raise `ValueError` at the `recorded` stage. That output and error are illustrative; code validation is NOT_TESTED here.

Common errors: marking an item archived without a hash in the archive index. This example does not model hashes; see [[Evidence-Preservation-OSINT]] for that step. Limits: the tracker checks structure, not truth.

### Recording the plan in text

Objective: keep the question and scope in a short file before collection starts.

Dependencies: a plain text editor or an Obsidian note. No commands required.

```text
Question: Which public host names appear for the lab domain?
Scope: Public records only. No direct requests to the lab host.
Sources: Certificate records, public DNS records.
Success: Each name has a source record and a confidence rating.
Stop condition: Two sources agree, or no new names appear after two passes.
```

A written plan prevents drift. When a new idea appears mid-session, compare it with the plan and either amend the plan explicitly or set the idea aside.

## Advanced Practice

### Iteration and time management

Large investigations fail when they collect without stopping rules. Set a stop condition before starting. For example: stop when every claim has two independent sources, or when no new source type appears after a defined number of passes. A stop condition protects time and reduces the risk of endless collection.

### Automation limits

Automation can enforce structure, but it cannot replace judgment. A script can confirm that every finding has a source ID. It cannot tell whether the source is independent. A script can schedule archival. It cannot decide which material is worth preserving. Use automation for the boring checks and keep human attention for the analytical ones.

Respect service terms and rate limits when automating collection. Prefer official interfaces. Keep a request log so that later reviewers know what happened.

### Multi-source workflows

A mature workflow treats source types as complementary. Registration data answers who registered a name. DNS answers where a name points now. Certificates answer which names were certified. Archives answer what a page said earlier. None of them answers all questions. A correlation table shows which answer came from where, which is the foundation of honest reporting.

### OPSEC and privacy across the lifecycle

Operational security belongs in the planning stage. Decide which browser profile to use, which account to use, and whether active contact is allowed. Do not change those decisions mid-collection without recording it. Privacy belongs in the recording stage. Collect the minimum needed for the question and avoid names of private individuals entirely.

See [[Operational-Security-OSINT]] and [[Privacy-Protection-OSINT]] for the detailed habits.

### Enterprise self-audit

An organisation can run the lifecycle against itself. The question might be "what do public records say about our domain?" The plan lists source types. Collection uses public tools. The report lists exposure and proposed reductions. Because the target is owned, active checks can be included with normal internal authorisation. This is the safest way to practise the full lifecycle.

### Measuring the process

Useful process measures are simple: percentage of claims with a source record, percentage with independent corroboration, percentage with a stated limitation, and number of items excluded for scope reasons. These measures describe the quality of the work, not the cleverness of the findings.

## Common Mistakes

- Starting collection before writing the question.
- Recording sources at the end from memory.
- Skipping reliability checks because a source looks official.
- Treating repeated content as independent corroboration.
- Reporting conclusions without limitations.
- Archiving the report but not the underlying material.
- Continuing past a clear stop condition.

## Key Takeaways

1. The lifecycle has nine stages and repeats when evidence changes the question.
2. Recording at the moment of observation protects the whole chain.
3. Verification and correlation must precede confidence and reporting.
4. Every finding needs a limitation and a source record.
5. Structure can be automated; judgment cannot.

## Running the Lifecycle Twice

A single pass rarely finishes an investigation. This section shows a second pass for the same lab question. The first pass answered which names were published. The second pass asks a narrower question because new evidence appeared.

### What happened in pass one

The question was which public host names appeared for the lab domain on 2026-11-27. Two source types were checked. Both agreed on one name. The report stated high confidence for publication and unknown confidence for current operation. Two source records and a report were archived.

### Why pass two starts

A reader asks whether the name still appears in a current public source. That is a new question. It needs a new entry in the requirement register with a new identifier. It does not replace the first question. Both answers matter: one describes a past observation, and the other describes a later observation.

### Step-by-step through pass two

1. Write the new question with its own date. "Which public host names appear for the lab domain on 2026-12-04?"
2. Reuse the collection matrix but change the time box. The same two source types are relevant.
3. Check the boundary again. Passive sources remain in scope. Active checks remain out of scope unless the owner authorises them.
4. Observe each source and create new source records with new identifiers. Never overwrite the pass-one records.
5. Compare the new names with the old names in a table. Mark each row as same, new, or missing.
6. Check reliability for the new records. A source that was reliable last month is not automatically reliable today.
7. Correlate only within the same observation date unless you state the time gap.
8. Write a short comparison finding. "One name appeared in both passes. One name appeared only in the second pass."
9. State confidence for each part. Name stability across two dates can be moderate or high; current operation remains unknown.
10. Archive pass two beside pass one with a shared index. Compute hashes for any stored files.

### What the second pass teaches

Repeating a lifecycle is not repeating work. It creates a time series. A single record tells a reader what was seen once. Two dated records tell a reader what changed. The second pass also tests the first report. If a name from pass one no longer appears, the change is a finding, not an error.

A second pass can also expose a process error. If a source type was not checked in pass one, the plan should say why. Mark the omission in the review notes. Do not edit the old report silently. Add a note that a later pass added a source type.

### When not to run another pass

Stop when the stop condition is met and no new question has appeared. More passes do not automatically improve a report. They add records, storage, and chances for confusion. A planned stop is a sign of discipline.

## Questions Beginners Ask

Is the lifecycle a fixed checklist? No. It is a set of stages with hand-offs. A researcher can return to an earlier stage when evidence changes the question. What matters is that the return is recorded.

Can I skip archiving for a short task? Only if no one will ever review it. Most findings are reviewed later, sometimes by the writer. Archiving is small work that protects the whole result.

When does verification happen? Throughout collection and again during analysis. The official stage is verification, but a researcher should check provenance at the moment of observation too.

What if a source disappears before I verify it? Record that it disappeared and the time. Use any preserved capture that terms allow. Lower confidence if no independent source supports the claim.

Why record exclusions? Because a reviewer needs to know what was not done. Exclusions turn a boundary into evidence of discipline.

Can automation run the whole lifecycle? No. It can create records, check fields, and hash files. It cannot write a question, judge a source, or decide what a finding means.

What is the difference between feedback and starting over? Feedback updates the same investigation. Starting over means a new question and a new record set. Label the change clearly.

## Practice Exercises

1. Take a one-sentence finding from your own notes. Write the stage that produced it and the object handed to the next stage.
2. Design a second pass for that finding. Write the new question, the unchanged exclusions, and the comparison table columns.
3. Write a stop condition that uses both an evidence rule and an effort rule. Explain which one ends work first in your example.

Use synthetic records only. Do not run a live collection for these exercises.

## References

- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT Project. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
