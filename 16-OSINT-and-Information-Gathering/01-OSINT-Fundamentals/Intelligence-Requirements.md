---
title: Intelligence Requirements
aliases:
  - Priority Intelligence Requirements
  - PIRs
tags:
  - osint
  - fundamentals
  - planning
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Intelligence Requirements

> [!info]+ Key idea
>
> An intelligence requirement is a question that the final report must answer. Well written requirements set scope, priority, and success criteria before collection begins.

This note explains how to turn a vague interest into clear requirements. It uses an owned lab domain as the example. It does not create requirements about private people.

## Fundamentals

### What a requirement is

A requirement is a statement of what the reader needs to know. It is not a topic. "Domain security" is a topic. "Which public host names appear for the lab domain as of this date?" is a requirement.

Requirements have three jobs. They focus collection, they define when the work is done, and they let a reviewer judge whether the report answered the question.

A priority intelligence requirement is the most important question in a set. A lower-priority requirement can be left partly answered when time runs out. Stating priority up front prevents every item from becoming urgent.

### Types of requirements

- Priority requirement: the main question. The report must answer it.
- Supporting requirement: a smaller question that feeds the main one.
- Standing requirement: a question that returns often, such as a weekly exposure check.
- Ad hoc requirement: a one-time question from a specific event.
- Gap requirement: a question that cannot be answered with current sources and needs a new plan.

Using these labels keeps a requirement register readable. A register is the list of all requirements with their status.

### Good requirement qualities

A good requirement is specific, answerable, scoped, and time-bound.

- Specific: it names the subject and the attribute.
- Answerable: public sources can realistically provide evidence.
- Scoped: it stays inside legal and ethical boundaries.
- Time-bound: it states the date or period the answer applies to.

Compare two versions. Weak: "Find out about the lab domain." Strong: "List public host names observed for `osint-lab.example` between 2026-11-20 and 2026-11-27, with source and confidence for each name." The strong version tells a collector exactly what to do and a reviewer exactly what to check.

### Who sets requirements

Requirements come from a decision maker. In a student project, that may be the student. In a security team, it may be an incident commander or a manager. The researcher should ask why the answer is needed. The reason changes what counts as enough evidence.

If the answer will support a public report, verification must be strict. If the answer will guide a private check of a system you own, a narrower standard may be acceptable. The requirement record should include the intended use.

### Example set for an owned domain

1. Primary: Which public host names appear for the lab domain on 2026-11-27?
2. Supporting: Which source types publish each name?
3. Supporting: Does any public record show an address change in the last seven days?
4. Secondary: What public pages mention the lab domain?
5. Gap: Can the owner confirm which names are active? This needs an internal check, not OSINT.

This set shows an important rule. A requirement that cannot be answered from public sources is a gap, not a failure. Record it and move on.

## Technical Internals

### Decomposition

Large requirements break into smaller ones. The breakdown has three levels.

- Level one: the decision the reader must make.
- Level two: the questions that answer the decision.
- Level three: the observable facts needed for each question.

```mermaid
flowchart TD
  D["Decision: reduce public exposure"] --> Q1["Which names are public"]
  D --> Q2["Which pages are archived"]
  Q1 --> F1["Certificate records"]
  Q1 --> F2["DNS records"]
  Q2 --> F3["Archive snapshots"]
  F1 --> A["Source records with timestamps"]
  F2 --> A
  F3 --> A
```

The diagram shows why decomposition helps. A decision is abstract. Observable facts are concrete. Collection works on the bottom row; reporting works on the top row. A traceability link between them keeps the report honest.

### Traceability matrix

A traceability matrix maps requirements to evidence and report sections.

| Requirement | Source types | Report section | Status |
|---|---|---|---|
| Public host names | Certificates, DNS | Findings 1 | Answered |
| Archived pages | Web archive | Findings 2 | Partly answered |
| Active status | Internal check | Limits | Gap |

The matrix makes two problems obvious: requirements with no sources, and sources with no requirement. The first is a plan error. The second is collection drift.

### Requirement identifiers

Give every requirement a stable identifier, such as `IR-01`. Use the identifier in the plan, the source records, and the report. Identifiers survive renaming and make cross-references reliable. Do not reuse an identifier for a different question.

### Success criteria

Write success criteria before collection. Examples: "at least two independent sources for the primary requirement" or "one source record per name with a timestamp". A criterion should be checkable. "Good coverage" is not checkable. "Three named source types checked" is.

### Stop conditions

A stop condition ends collection. It prevents endless searching. Two useful forms are evidence-based and effort-based. Evidence-based: stop when every primary requirement has two independent sources. Effort-based: stop after a defined number of source types and passes. Record the stop condition in the plan.

## Verification and Analysis

### Testing the requirement itself

Bad requirements produce bad reports even with perfect collection. Test each requirement with five questions.

1. Can a public source answer it?
2. Does it say what time period applies?
3. Does it stay inside scope?
4. What decision does the answer support?
5. How will the reader know it was answered?

If any answer is unclear, rewrite the requirement before collecting.

### Requirement bias

A requirement can encode an assumption. "Prove that the lab service is exposed" assumes exposure. A neutral version asks "what public exposure exists for the lab service?" Neutral language lets the evidence lead.

Also watch for confirmation bias in priority. If one requirement supports a favourite theory and others do not, the priority order may be dishonest. Set priority from the decision, not from the expected answer.

### Gaps and unanswered requirements

An unanswered requirement is a finding about the limits of public data. State it plainly. "Public sources did not show whether the service is active" is useful information. Do not replace a gap with a guess.

Record why a gap exists. Common reasons: the data is not public, the source requires authorisation, the time range is outside archive coverage, or the source is unreliable. Each reason points to a different next step.

### Changing requirements

Requirements can change when evidence appears. A change must be recorded with a reason and a time. Silent changes are dangerous because the final report will answer a different question from the one in the plan. Keep the original requirement and mark it superseded.

## Practical Implementation

### A requirement register in Python

Objective: store requirements with identifiers, priority, success criteria, and status, and reject invalid entries.

Dependencies: Python 3.11 or newer, standard library only. No network access and no personal data.

```python
from dataclasses import dataclass

VALID_STATUS = {"open", "in progress", "answered", "gap", "superseded"}
VALID_PRIORITY = {"primary", "supporting", "secondary"}

@dataclass(frozen=True)
class Requirement:
    req_id: str
    question: str
    priority: str
    success: str
    status: str = "open"

    def __post_init__(self) -> None:
        if self.priority not in VALID_PRIORITY:
            raise ValueError("invalid priority")
        if self.status not in VALID_STATUS:
            raise ValueError("invalid status")
        if "?" not in self.question:
            raise ValueError("a requirement must be a question")

    def row(self) -> str:
        return f"{self.req_id} | {self.priority} | {self.status} | {self.question}"

requirements = [
    Requirement(
        req_id="IR-01",
        question="Which public host names appear for the lab domain on 2026-11-27?",
        priority="primary",
        success="Two independent source records per name",
    ),
    Requirement(
        req_id="IR-02",
        question="Can the owner confirm which names are active?",
        priority="supporting",
        success="Internal confirmation recorded",
        status="gap",
    ),
]

for requirement in requirements:
    print(requirement.row())
```

Key functions: `__post_init__` validates the object as soon as it is created. The question check is deliberately simple and catches the common mistake of writing a topic instead of a question. `row` produces a compact register line.

Expected output: two lines showing identifier, priority, status, and question. This output is illustrative. Code validation is NOT_TESTED in this environment.

Common errors: using an invalid priority string, or marking a requirement answered without success criteria. Limits: the script cannot judge whether the question is answerable from public sources. That remains a human decision.

### Writing a requirement in text

Objective: capture the requirement, reason, and success test in one place.

```text
IR-03
Question: Which public pages mention the lab domain?
Priority: supporting
Reason: Needed to explain where the name appears outside registries.
Scope: Public pages only. No private accounts.
Success: One source record per page with URL and observation time.
Stop: After two search passes with no new pages.
```

Explain the fields: Reason prevents a requirement from becoming meaningless later. Scope blocks drift into private material. Stop protects time. Each field is short enough to read in one line.

## Advanced Practice

### Requirement management at scale

Large projects keep a requirement register with a owner, a due date, and a status history. Changes are logged, not overwritten. A weekly review asks which requirements are answered, which are gaps, and which have been open too long.

### Research findings and requirement quality

Studies of analytic work show that vague questions lead to unstructured search and more confirmation bias. The practical response is simple: write the question, write the test, then collect. A short pause at the start saves hours of unfocused work.

### Automation limits

A tool can check that every requirement has an identifier and a status. It cannot decide priority or interpret the decision maker's need. Do not let a tool auto-generate requirements without review. Generated text can look precise while missing the point.

### OPSEC and privacy

Requirements can leak intent. If a report or plan is shared, anyone who reads it learns what the investigator cares about. Keep the register inside the authorised team. Do not write requirements that call for private information about individuals, even as a hypothetical. A good requirement names a system, a domain, or a public artefact, not a person.

### Enterprise self-audit

For an owned domain, requirements are easy to justify. "What does a search engine index about our domain?" supports exposure reduction. "Which old pages are archived?" supports review of stale content. These requirements are answerable, scoped, and useful, and they can be reopened on a schedule.

## Common Mistakes

- Writing topics instead of questions.
- Setting priority after collection.
- Leaving success criteria undefined.
- Hiding a gap by reporting a guess.
- Changing a requirement without a logged reason.
- Asking a question that needs private data to answer.

## Key Takeaways

1. Requirements are questions, not topics.
2. Priorities and success criteria belong in the plan.
3. Decompose decisions into observable facts.
4. Gaps are valid results and must be recorded.
5. Keep a traceability link from question to evidence to report.

## Building a Requirement Set from a Decision

This walkthrough starts with a decision rather than a topic. The lab owner asks: "Should we change any public details about our lab domain?" That is a decision, not yet a requirement. The researcher has to turn it into questions that public sources can answer.

### Step one: state the decision and the use

Write the decision at the top of the register. Add the intended use. "The answer will guide a short internal review." The use matters because it sets the evidence standard. An internal review can rely on one authoritative record per claim. A public report would need two independent sources.

### Step two: list what the decision depends on

Ask what the owner would need to know. Three things appear.

1. Which names are published for the domain?
2. Which of those names appear in more than one public source?
3. Which published pages mention the domain?

Each item becomes a question. Write them in a question form with a date. "Which names appear in public records on 2026-11-27?" is answerable. "Are we exposed?" is not.

### Step three: set priority

The first question is primary because the decision cannot be made without it. The second is supporting because it affects confidence. The third is secondary because it adds context but does not block the decision. Write the priority before collection. A priority written afterwards tends to describe what was found rather than what matters.

### Step four: write success criteria

For the primary question, success means one source record per name with an observation time. For the supporting question, success means two independent upstream sources for at least one name. For the secondary question, success means one record per page found within a stated time box. Each criterion is checkable. None says "enough" or "good".

### Step five: identify what cannot be answered

The owner might also want to know which names are active. Public records cannot answer that. Write it as a gap with a reason. "Active status requires an authorised check on the owned lab host." The gap is not a failure. It is an honest boundary.

### Step six: assign identifiers and track status

| ID | Question | Priority | Success | Status |
|---|---|---|---|---|
| IR-01 | Which names appear on 2026-11-27? | primary | Record per name | open |
| IR-02 | Which names appear in two sources? | supporting | Two upstreams | open |
| IR-03 | Which pages mention the domain? | secondary | One record per page | open |
| IR-04 | Which names are active? | supporting | Authorised check | gap |

The table is the register. Keep it beside the plan. Update status only when the success criterion is met. A requirement is not answered because the researcher feels confident; it is answered because the written test passes.

### Step seven: review for bias

Read each question again. Does it assume exposure? Does it ask about a person? Does it require private data? Rewrite any question that fails. Neutral wording makes room for a result the researcher did not expect.

### Step eight: connect to collection

Each requirement points to a source family in the collection matrix. IR-01 points to certificates and DNS. IR-02 points to the same two, because independence must be tested. IR-03 points to search results and archives. IR-04 has no source row, which is correct for a gap. A reviewer can see at a glance that the plan covers each answerable question.

## Questions Beginners Ask

Is a requirement the same as a search query? No. A requirement is a question the report must answer. A query is an instruction to one source. One requirement can need several queries.

How many requirements should a small task have? Few. One primary and two or three supporting questions are enough for a short lab. A long list spreads effort thin.

Can a requirement be "find everything about the domain"? No. That is a topic with no success test. Narrow it by attribute, source type, and date.

Who decides priority? The person who needs the answer. A researcher who sets priority from personal interest risks answering the easiest question instead of the most important one.

What happens if a requirement changes? Keep the original, mark it superseded, and write the reason and time. The report should mention the change.

Is a gap a failed requirement? No. It is a result about the limit of public sources. State why it could not be answered and what would be needed.

Can requirements mention a private person? Not in these exercises. Ask about systems, domains, and public organisational records.

## Practice Exercises

1. Turn each of these topics into a dated question: "domain exposure", "old pages", "name history". Add a success test to each.
2. Take a requirement you wrote and mark it primary, supporting, secondary, or gap. Justify the choice in one sentence.
3. Write a gap statement for a question that needs internal access. Name the missing authorisation without trying to obtain it.

Use invented values. Do not collect live data for these exercises.

## When a Requirement Changes Mid-Task

A lab task shows why change control matters. The original primary question asks which public names appear for the lab domain on 2026-11-27. Collection finds one name in two source types. The researcher also notices an older archived page that mentions a different name. That name is not on the current date.

A tempting response is to rewrite the original question to include both dates. Do not do that. Write a new supporting question with its own identifier and date: "Which names appeared in archived pages in 2024?" Keep the original question intact. The report now has two answers with two scopes. A reader can see that one is about 2026 and the other about 2024.

Log the change with a time and a reason. "Added IR-05 after archive review found an older name. Reason: new context question; original scope unchanged." The log line is short. It prevents a reviewer from assuming the first question was silently broadened.

The second case is a requirement that becomes impossible. A stakeholder asks which names are currently active. Public sources cannot answer it. The researcher marks IR-04 as a gap with the reason "active status needs an authorised check on the owned lab host". No collection is attempted against a third party. The gap stays in the register until someone with authority decides to resolve it.

The third case is a requirement that loses importance. A new decision from the owner removes the need for an archived-page list. Mark the old requirement as superseded, keep its text, and write the reason. Do not delete it. A deleted requirement makes the report look as though it was never considered.

Across all three cases the rule is the same. Requirements are recorded objects with a history. They are not notes that get tidied at the end. A register with four short change lines is more useful than a perfect-looking register with no history, because it shows how the answer was reached.

## References

- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [CISA — Cybersecurity and Infrastructure Security Agency](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
