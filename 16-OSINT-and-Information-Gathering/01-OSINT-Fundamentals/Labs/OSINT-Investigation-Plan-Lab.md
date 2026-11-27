---
title: OSINT Investigation Plan Lab
aliases:
  - Investigation Plan Exercise
tags:
  - osint
  - lab
  - planning
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# OSINT Investigation Plan Lab

> [!info]+ Key idea
>
> In this lab you write a complete plan for a lawful OSINT task against an owned lab domain. You will not collect anything. The deliverable is a plan that a reviewer can approve or reject.

## Objective

Build a one-page investigation plan that connects a decision, a set of questions, a scope, a collection approach, OPSEC and privacy choices, milestones, deliverables, and cleanup.

By the end of the lab you will be able to:

1. Write a neutral research question with a date.
2. Map subquestions to public source families.
3. State exclusions as specific actions.
4. Record OPSEC and privacy decisions before collection.
5. Define a stop condition and a deletion date.
6. Validate the plan with a short Python check.

This lab practises planning only. No collection is performed against any system.

## Difficulty

Beginner. The lab needs careful writing rather than technical skill. A student who has read [[Investigation-Planning-OSINT]], [[Intelligence-Requirements]] and [[Research-Questions]] is ready.

## Prerequisites

- A text editor or an Obsidian vault.
- Python 3.11 or newer for the validation step.
- Basic familiarity with YAML frontmatter and Markdown.
- An owned or documentation domain name for the example. Use `osint-lab.example`, which is reserved for documentation. Do not use a domain owned by someone else.

## Required Tools

| Tool | Purpose |
|---|---|
| Text editor or Obsidian | Writing the plan file |
| Python 3.11+ | Running the plan validator |
| Browser with a dedicated profile | Not used in this lab; named only for the OPSEC line |
| Calculator or calendar | Computing the deletion date |

No network tool is required. Do not install a scanning tool for this exercise.

## Environment Setup

Create a working folder named `research-01` in a local directory. Create one empty file named `plan.md` inside it. Add a second file named `validate_plan.py` for the code in this lab.

Record the current date as 2026-11-27 for this exercise. If you work on a different day, use the real date and keep it consistent in every field.

Set the target as the documentation domain `osint-lab.example`. Treat it as owned for the purpose of the exercise. Do not resolve it, open it, or send any request to it.

> [!warning]+ Scope reminder
>
> This lab does not authorise collection. The only target is a written plan. Do not test a real domain, do not create accounts, and do not collect personal data.

## Scope and Authorization

Authorization for this lab comes from the exercise itself. The subject is a synthetic plan. No third-party system, account, or person is involved.

In scope: writing a plan, writing synthetic questions, computing a deletion date, and running a local Python script on local data.

Out of scope: reading any live source, contacting any host, searching for credentials or secrets, viewing private accounts, and collecting information about private individuals.

If any step asks you to go beyond the list above, stop and record the deviation as a gap.

## Procedure

1. Write the request. State the decision the reader must make. Example: decide which public details about the lab domain to review internally.
2. Write one primary question and two supporting questions. Use a date in each question. Keep the wording neutral.
3. For each question, list the source family that can answer it. Use certificate records, public DNS, and the web archive. Do not name a search query that seeks secrets.
4. Write the scope statement. Name the target and the source families.
5. Write five exclusions as positive actions. Include no active requests outside the lab, no accounts, no personal data, no credential searches, and no third-party systems.
6. Write the OPSEC line. Name a research profile such as `research-01`, state that no personal account is used, and state that no active contact is allowed.
7. Write the privacy line. List allowed fields and excluded fields. State the storage location and the deletion date.
8. Set milestones: plan approved, collection complete, verification complete, draft report, review, final report, cleanup. Assign one time box each.
9. Name the deliverables and the distribution list. Keep distribution to the lab owner.
10. Write a stop condition using both an evidence rule and an effort rule.
11. Run a pre-mortem. Write three ways the task could fail and one prevention for each.
12. Copy the plan into the validator and fix any missing field.

```mermaid
flowchart TD
  A["Write request"] --> B["Write questions"]
  B --> C["Map source families"]
  C --> D["Write scope and exclusions"]
  D --> E["Add OPSEC and privacy"]
  E --> F["Set milestones and deliverables"]
  F --> G["Define stop and cleanup"]
  G --> H["Validate and fix"]
```

The diagram shows the order. OPSEC and privacy are written before milestones so that they shape the schedule instead of being added at the end.

## Commands and Code

The following script validates the eight parts of a plan and requires a stop condition. It reads only local Python values. It does not contact a network.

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
        return [name for name in REQUIRED if not self.sections.get(name)]

    def ready(self) -> bool:
        return not self.missing() and bool(self.stop_conditions)

plan = Plan(
    sections={
        "request": "Decide which public details to review internally",
        "requirements": "Q-01, Q-02, Q-03",
        "scope": "Synthetic lab domain, public sources only",
        "collection": "Certificates, DNS, archive",
        "opsec": "research-01 profile, no personal accounts",
        "schedule": "Seven milestones, one session each",
        "deliverables": "Plan, source records, report, hash index",
        "cleanup": "Delete research folder 90 days after acceptance",
    },
    stop_conditions=(
        "two independent sources per primary question",
        "two passes with no new items",
    ),
)

print("missing:", plan.missing())
print("ready:", plan.ready())
```

Run it with:

```bash
python validate_plan.py
```

Key functions: `missing` lists empty sections. `ready` requires all sections and at least one stop condition. Edit the `sections` dictionary to match your own plan and run again.

## Expected Output

A clean plan produces two lines:

```text
missing: []
ready: True
```

If a section is empty, the first line lists its name and the second line shows `False`. If no stop condition is given, the first line is still empty but `ready` is `False`. These are illustrative outputs. Your own run must be copied from your terminal; do not retype a guessed result.

The written plan should also contain the ten items from the procedure, each in one short block. A complete plan fits on one page.

## Interpretation

A `ready: True` result means the plan has the required structure. It does not mean the plan is good. Check the content by hand.

Review these points.

1. Is the question neutral and time-bound?
2. Does each source family actually answer its question?
3. Are exclusions written as actions a reviewer can observe?
4. Does the OPSEC line conflict with the collection line? For example, a plan cannot say "no accounts" and then require an account.
5. Is the deletion date realistic?
6. Does the stop condition end the work?

A plan with structure but no boundaries is not approved. A plan that says "stop" when a private person appears is approved.

### Annotating the Plan

Read the one-page plan line by line and explain each choice to yourself. This is what a reviewer does.

The request line names a decision. Without a decision, the work has no end point. If you wrote "learn about the domain" instead, rewrite it to name what the owner would do with the answer.

The decision maker line names who can approve scope changes. In a lab that is you or the instructor. In an organisation it is the person who owns the question. A plan with no named decision maker cannot be approved.

The requirements line points to identifiers, not full questions. The questions live in the requirement register. Keeping them in one place means a change happens once. If you copied the questions into the plan, shorten the plan to identifiers and check that the register exists.

The scope line names the target and the source types. Notice that it does not name a person. A scope that mentions a person is out of bounds for this module.

The exclusions line is written as actions. "No accounts" is observable. "Be ethical" is not. Reviewers can check an action; they cannot check a mood.

The collection line points to a matrix. The matrix holds source types, record fields, and time boxes. The plan does not repeat it.

The OPSEC line names the profile and states that no personal account is used. The privacy line names allowed and excluded fields, the storage location, and the deletion date. These two lines are written before any request so they shape the work.

The schedule line lists milestones, not findings. A plan cannot promise an answer. It can promise that verification happens before the draft.

The deliverables line names the outputs and the distribution. Limiting distribution is a privacy control. "Owner only" is a complete distribution list for a lab.

The stop line has two rules. The evidence rule ends work when the answer is supported. The effort rule ends work when more passes add nothing. Either one is enough.

The cleanup line has a date. A plan that says "delete later" has no cleanup.

### Reviewer Checklist

| Check | Question a reviewer asks |
|---|---|
| Decision | What will the reader do with the answer? |
| Requirements | Are they questions with dates and identifiers? |
| Scope | Is the target named and is it owned or synthetic? |
| Exclusions | Are they written as observable actions? |
| OPSEC | Is a dedicated profile named? |
| Privacy | Are excluded fields named and is there a deletion date? |
| Stop | Is there both an evidence rule and an effort rule? |
| Cleanup | Who confirms deletion and when? |

If you cannot answer a reviewer's question from your plan, add one line. Do not add a paragraph. Short plans get read.

## Limitations

This lab validates structure only. The script cannot judge whether a question is answerable from public sources or whether an action is lawful in a given country. It cannot detect a hidden personal detail in a question. It does not verify the ownership of `osint-lab.example`; the domain is used only as a label.

The plan is a proposal. It does not authorise collection. A real task needs review by the relevant owner and, where needed, legal or compliance advice.

No live command output is presented as fact. Python and command output in this lab are illustrative and the code is marked NOT_TESTED in this environment.

## Cleanup

1. Keep `plan.md` only until your review is complete.
2. Delete `validate_plan.py` and `research-01` after the exercise unless your course asks you to keep them.
3. Do not copy the plan into personal notes or shared channels.
4. Do not create source records, captures, or screenshots in this lab, because no collection was performed.
5. Record the deletion date and confirm deletion after it happens. Do not write a confirmation before deleting.

## Review Questions

1. Why must the question be written before the source list?
2. What is the difference between a scope statement and an exclusion?
3. Why do OPSEC and privacy belong before milestones?
4. Give one example of a loaded question and rewrite it neutrally.
5. What does `ready: True` prove, and what does it not prove?
6. Why is a stop condition part of the plan?
7. What should happen if a source returns personal data during a later collection phase?

8. Why should exclusions be written as actions instead of general principles?
9. What is the risk of promising a finding in a milestone?
10. Who confirms cleanup in your plan, and when?
11. How would you record a scope change after the plan is approved?

Answer each in one or two sentences. If an answer is not in your plan, add the missing line and re-run the validator.

## References

- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [CISA — Cybersecurity and Infrastructure Security Agency](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT Project. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [Regulation (EU) 2016/679 — General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj) — European Union. Accessed 2026-11-27.
