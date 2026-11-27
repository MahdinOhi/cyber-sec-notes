---
title: Investigation Planning OSINT
aliases:
  - OSINT Investigation Plan
  - Investigation Plan Template
tags:
  - osint
  - process
  - planning
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Investigation Planning OSINT

> [!info]+ Key idea
>
> An investigation plan connects requirements, scope, collection, analysis, reporting, and cleanup in one document. It is written before work starts and changed only with a logged reason.

This note gives a full planning framework for a lawful OSINT task. The example target is a lab domain the reader owns.

## Fundamentals

### What the plan covers

Collection planning covers sources and records. Investigation planning covers the whole task: who asked, why, what will be delivered, when, under what rules, and how the work ends.

A plan has eight parts.

1. Request and decision maker.
2. Requirements and success criteria.
3. Scope, exclusions, and authorisation.
4. Source and collection approach.
5. OPSEC and privacy decisions.
6. Schedule and milestones.
7. Deliverables and distribution.
8. Cleanup and retention.

A short task needs a short plan. All eight parts still appear, even as one line each.

### Request and decision maker

Record who asked the question and what decision the answer supports. A decision might be whether to change a public configuration or whether to publish a report. The decision sets the evidence standard. A public report needs stronger corroboration than a private internal note.

### Scope and exclusions

Scope names the targets and source types in scope. Exclusions name what will not be done. For a lab domain, exclusions include no active requests outside the lab, no personal data, and no third-party systems.

### Deliverables

Name the outputs before starting. Common deliverables are a findings report, a source record set, a hashed evidence index, and a short list of limitations. State who may read them. Distribution is part of privacy and OPSEC.

### Schedule and milestones

Use simple milestones: plan approved, collection complete, verification complete, draft report, review, final report, cleanup. Assign a time box to each. A milestone is not a promise about findings; it is a promise about work completed.

## Technical Internals

### Plan structure diagram

```mermaid
flowchart TD
  R["Request and decision"] --> Q["Requirements and success criteria"]
  Q --> S["Scope and exclusions"]
  S --> C["Collection approach"]
  C --> O["OPSEC and privacy decisions"]
  O --> M["Schedule and milestones"]
  M --> D["Deliverables and distribution"]
  D --> X["Cleanup and retention"]
```

The sequence matters. Scope comes before collection. OPSEC comes before any request. Cleanup is part of the plan, not an afterthought.

### Link to other planning artefacts

This plan sits above two smaller artefacts. [[Intelligence-Requirements]] holds the question set. [[Collection-Planning]] holds the source matrix. The investigation plan references them by identifier instead of repeating them.

### Risk register

A small risk register helps. List three to five risks with a response.

- Risk: a source returns personal data. Response: exclude and log.
- Risk: a tool result is stale. Response: check source date.
- Risk: active step leaves scope. Response: no active steps outside the lab.
- Risk: report is shared too widely. Response: named distribution list.

### Change control

A plan change needs a reason, a time, and the name of the person who approved it. Keep the previous version. Silent changes make the final report hard to review because the reader cannot tell which question was answered.

### Stop conditions

Define when work ends. Use both evidence and effort conditions. Evidence: every primary requirement has two independent sources. Effort: after two collection passes with no new items. Either condition can stop the work.

## Verification and Analysis

### Reviewing the plan before starting

Ask seven questions.

1. Is the decision stated?
2. Is every requirement answerable from public sources?
3. Is scope explicit?
4. Are exclusions written as actions?
5. Are OPSEC and privacy decisions recorded?
6. Is there a stop condition?
7. Is cleanup assigned to a person?

A missing answer is a gap to fix before collection.

### Pre-mortem

Imagine the report was rejected. Reasons might be an out-of-scope action, an unverified claim, a missing limitation, or personal data in the output. Add one prevention for each reason to the plan.

### Checking during the work

Compare progress with milestones weekly or at the end of each session. If a requirement cannot be answered, mark it as a gap and keep moving. Do not spend the whole time budget on one stubborn question.

### Final validation

Before release, check that the report answers every primary requirement or explains why it does not. Check that each finding has a source record. Check that the distribution list is correct. Check that cleanup is scheduled.

## Practical Implementation

### A plan validator in Python

Objective: check that a plan has all eight parts and at least one stop condition.

Dependencies: Python 3.11 or newer, standard library only. No network access. Synthetic data.

```python
from dataclasses import dataclass

REQUIRED = (
    "request", "requirements", "scope", "collection",
    "opsec", "schedule", "deliverables", "cleanup",
)

@dataclass(frozen=True)
class Plan:
    sections: dict[str, str]
    stop_conditions: tuple[str, ...]

    def missing(self) -> list[str]:
        return [section for section in REQUIRED if not self.sections.get(section)]

    def ready(self) -> bool:
        return not self.missing() and bool(self.stop_conditions)

plan = Plan(
    sections={
        "request": "Decide which lab details to reduce",
        "requirements": "See requirement register",
        "scope": "Owned lab domain, public sources only",
        "collection": "See collection matrix",
        "opsec": "research-01 profile, no active outside lab",
        "schedule": "Five sessions",
        "deliverables": "Report, source records, hash index",
        "cleanup": "Delete records after 90 days",
    },
    stop_conditions=("two passes with no new items",),
)

print("missing:", plan.missing())
print("ready:", plan.ready())
```

Key functions: `missing` lists absent sections. `ready` requires a complete plan and at least one stop condition. Missing answers count as missing sections, which is the safe default.

Expected output: `missing: []` and `ready: True`. Code validation is NOT_TESTED.

Common errors: writing a section label with no content. Limits: the script cannot judge whether the content is sensible.

### One-page plan in text

```text
Request: Decide which public details about the lab domain to reduce.
Decision maker: lab owner.
Requirements: IR-01 host names, IR-02 archived pages.
Scope: owned lab domain, public sources only.
Exclusions: no active outside lab, no personal data, no accounts.
Collection: certificates, DNS, archive; see collection matrix.
OPSEC: research-01 profile, no personal accounts.
Schedule: plan, collect, verify, draft, review, cleanup.
Deliverables: findings report, source records, hash index; owner only.
Stop: two passes with no new items.
Cleanup: delete research folder 90 days after acceptance.
```

Explain the fields: Each line maps to one plan part. Distribution is limited to the owner. Cleanup has a date and an owner.

## Advanced Practice

### Programme-level planning

A repeated investigation uses a standing plan with a new request each cycle. Keep the scope and OPSEC sections stable. Add a new requirement register per cycle. Compare findings over time using stored hashes and dates.

### Automation limits

A tool can check plan completeness. It cannot decide whether a question is ethical or whether a decision maker needs the answer. Keep human sign-off at the start and at release.

### OPSEC and privacy in the plan

Both belong in the same section because both limit exposure. OPSEC protects the researcher; privacy protects the subject. Record the browser profile, accounts, allowed fields, storage location, and deletion date together.

### Enterprise self-audit

An organisation can adopt this plan as a standard template. Each self-audit uses owned targets, public sources, and an internal report. The risk register stays short and practical. This builds a repeatable defensive habit.

### Research findings

Project studies consistently show that clear scope and early requirements reduce rework. A short written plan is enough for most student tasks. The value is in the decisions recorded, not in the length of the document.

## Common Mistakes

- Starting collection before writing the decision.
- Leaving cleanup out of the plan.
- Repeating requirements inside the plan without identifiers.
- Changing scope mid-task without a log.
- Sharing the report with everyone by default.

## Key Takeaways

1. The investigation plan covers the whole task, not only collection.
2. Scope, exclusions, OPSEC, and privacy come before collection.
3. Use identifiers to link requirements and source matrices.
4. Define stop conditions and cleanup up front.
5. Log every plan change with a reason.

## Completing the Plan: A Full Example

This section shows a complete one-page plan for a synthetic task. The target is the documentation domain `osint-lab.example`, treated as owned. Nothing is collected here.

### The request

The lab owner asks which public details about the domain should be reviewed. The decision is whether to change any published configuration. The answer will be used in an internal review, so one authoritative record per narrow claim is enough; a published report would need two.

### Requirements and success

| ID | Question | Priority | Success test |
|---|---|---|---|
| IR-01 | Which names appear in public records on 2026-11-27? | primary | One source record per name |
| IR-02 | Which names appear in two source types? | supporting | Two distinct upstreams |
| IR-03 | Which archived pages mention the domain? | secondary | One record per page |
| IR-04 | Which names are active now? | supporting | Gap; needs authorisation |

The gap stays in the register. It does not become a finding.

### Scope and exclusions

Scope: the lab domain and public sources. Exclusions: no active requests outside the lab, no accounts, no personal data, no credential searches, no third-party systems. Write each as an action a reviewer can observe.

### Collection approach

Certificate records and public DNS answer IR-01 and IR-02. The archive answers IR-03. IR-04 has no source row. Time boxes are fifteen, fifteen, and twenty minutes. The pace is one request at a time. The stop condition is two independent sources for IR-01 or two passes with no new names.

### OPSEC and privacy

Profile `research-01`, observer `lab-student`, no personal accounts. Allowed fields: source ID, reference, time, type, claim, confidence, scope. Excluded fields: names, personal email addresses, personal usernames. Storage in the research folder; deletion after ninety days.

### Schedule and milestones

Plan approved on day one. Collection on day two. Verification on day three. Draft report on day four. Review on day five. Cleanup after acceptance. Each milestone has a time box; none promises a particular finding.

### Deliverables and distribution

Deliverables are the plan, the requirement register, source records, a findings report, and a hash index for any stored file. Distribution is the lab owner only. Raw captures are not shared.

### Risks and pre-mortem

| Risk | Prevention |
|---|---|
| A source returns personal data | Exclude and log the exclusion |
| A cached answer counts as a second source | Record upstream and check independence |
| Scope drifts to an active check | Keep the exclusion line visible in each session |
| Report is shared too widely | Keep the distribution list in the plan |

The pre-mortem asks what would make a reviewer reject the report. Three answers are recorded: an out-of-scope action, an unverified claim, and a missing limitation. Each has a prevention in the table.

### Cleanup

Delete source records and working files ninety days after acceptance. Keep the final report under the owner's policy. Keep the hash index with a note that captures were removed. Write the deletion confirmation after deletion.

### Final validation

Before release, check that IR-01 and IR-02 are answered or marked as gaps, that each finding has a source record, that every finding has a limitation, and that the distribution list matches the plan. One short checklist closes the task.

## Questions Beginners Ask

Is a long plan better? No. A one-page plan with real decisions beats a long document with vague sections.

Can I write the plan during collection? You can update it, but the initial decisions must exist first. Otherwise there is no boundary to drift from.

Who approves the plan? The person who owns the question. For a lab, that is the student or instructor.

Do I need a risk register for a small task? Three risks are enough. The point is to think about failure before it happens.

What if the decision maker changes? Write a new request and a new plan. Do not reuse the old scope without review.

Can the plan contain a live target? Yes, if it is owned or explicitly authorised. For learning, a documentation domain is safer.

Is cleanup really part of a plan? Yes. Deletion dates and distribution limits are decisions, and decisions belong in the plan.

## Practice Exercises

1. Write a one-page plan for a question about a domain you own. Include all eight parts.
2. Add a three-row risk register with one prevention per row.
3. Write a pre-mortem with three failure reasons and a prevention for each.

Invent all values and collect nothing live.

## Plan Review in Practice

A plan is reviewed twice. The first review happens before collection. The second happens after the report, when the plan is compared with what actually occurred.

### Before collection

The reviewer reads the eight sections in order and marks each with a short verdict: clear, unclear, or missing. An unclear scope is the most common problem. It usually says "public sources" without naming the target. A missing cleanup line is the second most common. Both are easy to fix before work starts.

Check consistency between sections. The OPSEC line must not contradict the collection line. The field list in the privacy section must match the record fields in the collection matrix. The stop condition must be compatible with the time boxes. A plan can pass every section individually and still fail as a whole.

Ask the reviewer to say what they think the task will produce. If their answer differs from the deliverables section, the plan is unclear. This takes one minute and catches more errors than a long checklist.

### After the report

Compare the plan with the work log. List every action that was not in the plan. For each, decide whether it was a logged change or drift. A logged change has a time and a reason. Drift has neither and needs an incident note.

Compare the requirements with the report. Every primary requirement should be answered or marked as a gap. If a new question appeared during work, check that it got its own identifier. If a requirement was dropped, check that the reason was recorded.

Compare the distribution list with who actually received the report. A report shared with extra people is a privacy incident even when the content is harmless.

### The Review Record

Write one short review record with four lines: review date, reviewer, decisions, and follow-up. Decisions may include "approved with two scope clarifications". Follow-up may include "add deletion date to the next plan". Keep the review record with the plan, not in a separate place.

### Reusing a Plan

A plan from a previous cycle can be copied. Change the date, the requirements, and the decision. Keep the scope, OPSEC, privacy, and cleanup sections if they still apply, and write a line saying they were reused. Never reuse a plan for a different target without reviewing every section. A plan built for an owned domain is not automatically suitable for another domain.

## Common Planning Gaps

Four gaps appear again and again in student plans. The first is a target that is not named. "A company domain" is not a scope. Name the domain or state that the target is synthetic. The second is a stop condition that says "when done". That is not a condition. Use a rule that another person can check.

The third gap is a distribution list that says "anyone interested". Reports about public exposure can still be sensitive when combined. Name the recipients. The fourth gap is cleanup with no date. A task without a deletion date creates records that nobody owns.

A fifth gap is subtler. The plan lists source types but no record fields. The collection then produces notes with missing times and vague quotes. Add a field list to every source row. It is one line and it makes later verification possible.

Check these five gaps before approving any plan. It takes a minute. A plan that passes this check is ready for the more detailed review described earlier in this note.

## Closing Note

A plan is a short set of decisions written before the work. Eight sections are enough. Keep the questions in a register, the sources in a matrix, and the boundaries in plain language. Update with reasons and keep the old versions. That is all the ceremony a small task needs.

When the task ends, compare the plan with the log. The differences are the most useful part of the review. They show where the method needs work, which is the point of writing a plan in the first place.

Keep the plan and the review record in the same file. A reviewer who can read the decisions and the later assessment side by side gets the full picture in one place. Separate files are easy to lose and hard to match.

Number the sections so a reviewer can refer to one by name. A short plan is easier to discuss when everyone uses the same labels for its parts.

Keep the stop condition visible while you work. It is easy to continue past a stopping point when the next step looks interesting. The plan exists to prevent that.

Keep the plan short and readable. A plan nobody reads protects nothing.

## References

- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [CISA — Cybersecurity and Infrastructure Security Agency](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [Regulation (EU) 2016/679 — General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj) — European Union. Accessed 2026-11-27.
