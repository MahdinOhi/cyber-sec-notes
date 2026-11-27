---
title: Investigation Planning for Reporting
aliases:
  - Investigation Planning (Reporting)
  - Report-driven Investigation Planning
tags:
  - osint
  - reporting
  - planning
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Investigation Planning for Reporting

> [!info]+ Key idea
>
> An investigation plan links a question to the sources that can answer it and to the evidence records that will support the answer. Plan before you collect, because a finding without a planned source and timestamp cannot be reported with confidence.

This note explains how to plan an open-source investigation with the final report in mind. It applies the lifecycle in [[OSINT-Lifecycle]] and the requirements work in [[Intelligence-Requirements]]. It uses only public, synthetic, and owned examples. It does not ask the reader to investigate private people.

The plan is a working document. It changes when new evidence appears, but every change is recorded. A plan that changes without a record is a source of hidden bias.

## Fundamentals

### What an investigation plan is

An investigation plan is a short written description of what you will find out, how you will find it, and what you will write down. It is not a long formal document. One page is often enough for a small OSINT question.

The plan has a simple job. It turns a vague interest into a set of answerable questions and a list of sources. Without it, collection drifts. You collect interesting pages, then try to build a report from whatever you happened to save. That order produces gaps, because you did not record what you needed at the time.

A plan also protects you. It names the scope and the stop condition. If a query leads toward a private person or an out-of-scope system, the plan tells you to stop. See [[Legal-and-Ethical-Boundaries]].

### Why planning matters for reporting

Reporting is the last stage of the lifecycle, but it should shape the first stage. If you know that the report must include source identifiers, timestamps, confidence levels, and limitations, you can collect those things from the start.

Consider two researchers. The first collects a folder of screenshots, then writes a report a week later. The second writes a question, a source list, and an evidence schema before the first query. At report time, the second researcher can cite a URL, a UTC time, a tool version, and a digest for every claim. The first researcher cannot reconstruct any of those reliably.

Planning also makes results repeatable. Another person can read the plan and follow the same steps. Repeatability is a core quality of intelligence work, because it lets a reviewer test the conclusion.

### The parts of a basic plan

Every plan answers seven questions.

1. What is the main question? See [[Research-Questions-Reporting]].
2. Why does the answer matter, and who will read it?
3. What information is required to answer it?
4. Which public sources can supply that information?
5. What evidence fields will be recorded for each item? See [[Evidence-Records]].
6. What methods and tools are allowed, and what is forbidden?
7. What will count as enough evidence to stop collecting?

These seven parts become headings in the plan. Keeping the same headings across investigations makes the habit automatic.

### A small example

Imagine you own a lab domain and want to know which host names are publicly associated with it. The main question is: "Which host names appear in public certificate and DNS records for my lab domain?" The reason is a defensive self-audit. The required information is a list of host names, the source of each, and the date each was seen. The sources are a certificate log and public DNS. The evidence fields are source ID, URL or query, UTC time, value, and tool version. The method is passive collection only. Enough evidence means two independent sources agree on at least one name, or a documented note that they do not.

That plan is short, but it is complete. It tells you exactly what to record before you run anything.

## Technical Internals

### Requirements and sub-questions

A main question is usually too broad to answer directly. Break it into sub-questions. Each sub-question should map to at least one source type.

For the domain example, the sub-questions might be:

1. Which host names appear in certificate records?
2. Which host names appear in public DNS?
3. Which of those names agree across both sources?
4. How old is the oldest observation we can find?

This structure is a requirement tree. The main question sits at the top. Sub-questions sit below it. Each leaf names a source. A requirement that has no source is a gap, and a gap must be written into the limitations section of the report.

Some teams use the term priority information requirement, often shortened to PIR. A PIR is a question that the report must answer. Lower-priority questions can be left unanswered if time or access runs out. Ranking questions early prevents effort from going to low-value material.

### The collection matrix

A collection matrix is a table that maps questions to sources and methods. It is the technical core of the plan.

| Sub-question | Source type | Method | Contact with target | Expected evidence |
|---|---|---|---|---|
| Host names in certificates | Certificate log | Passive query | None | Host string, log entry ID, UTC time |
| Host names in DNS | Public DNS | Passive query | Resolver only | Name, record type, value, UTC time |
| Agreement between sources | Evidence table | Local comparison | None | Source IDs for both rows |
| Age of observation | Archive or log | Passive query | None | Capture or log timestamp |

The matrix has two important columns for reporting. The contact column tells you whether the method touches the target. The evidence column tells you what to write down. If a cell in the evidence column is empty, the plan is incomplete.

### Evidence schema as part of the plan

An evidence schema is the set of fields every record must contain. Deciding it before collection prevents missing fields. A practical schema for a small OSINT report contains these fields.

- Evidence ID, a stable label such as EV-001.
- Source ID, which points to a source record.
- Observed UTC, written in a consistent format such as RFC 3339.
- Collection method, such as passive query or direct observation.
- Tool and version, when a tool was used.
- Value, the exact string or description seen.
- Evidence class, such as observed fact or source claim.
- Reliability rating for the source.
- Corroboration, the ID of any independent supporting record.
- Digest, if a file was collected.

This schema matches the ideas in [[Source-Documentation-Reporting]], [[URL-and-Timestamp-Records]], and [[Hashing-Collected-Files]]. The plan does not need to redefine those notes. It only names which fields this investigation will actually use.

### Success criteria and stopping rules

A plan should say what "done" means. Without a stopping rule, collection continues until time runs out, and the report reflects effort rather than need.

Set two kinds of criteria. Coverage criteria say which questions must have an answer or a documented gap. Quality criteria say how strong the answer must be. For example: "At least one finding will have two independent sources, and every finding will have a stated confidence level."

Stopping rules are different. They say when to stop for safety or quality. Stop if a source requires impersonation. Stop if results include private personal data that the question does not need. Stop if a provider blocks automated access. Stop if the scope changes. These rules are part of operational security, covered in [[Investigator-OPSEC]].

### The planning flow

```mermaid
flowchart TD
  A["Main question"] --> B["Sub-questions"]
  B --> C["Source map"]
  C --> D["Evidence schema"]
  D --> E["Method and scope rules"]
  E --> F["Success criteria"]
  F --> G["Collection"]
  G --> H["Review against plan"]
  H --> I{"Gaps or new questions"}
  I -->|Yes| B
  I -->|No| J["Report"]
```

The diagram shows that planning is a loop, not a one-time step. Collection often reveals a new sub-question. When that happens, the plan is updated and the change is dated. The report then reflects the plan that was actually followed, including its revisions. Never quietly rewrite a plan after collection to make the results look cleaner.

## Verification and Analysis

### Testing the plan before collection

A good plan survives a short review. Ask five questions about it.

1. Is each sub-question answerable with public material?
2. Does each sub-question have at least one source?
3. Are the sources independent where corroboration is required?
4. Does the evidence schema contain a timestamp and a source identifier for every item?
5. Does the scope name what is forbidden?

If any answer is no, fix the plan. A gap found before collection is cheap. A gap found during report writing is expensive, because the missing observation may no longer be available.

### Checking for bias in the plan

Plans can be biased before any evidence exists. A leading question assumes the answer. For example, "Prove that the domain is malicious" assumes malicious activity. A neutral version is: "What does public evidence say about the reputation indicators for this domain?" See [[Research-Questions-Reporting]] for question design.

Confirmation bias appears when a plan lists only sources likely to support a preferred answer. Include at least one source that could disprove the working idea. This is sometimes called a disconfirming source. Its presence is a sign of a healthy plan.

Selection bias appears when the source list covers only one region, one language, or one provider. Write the limitation into the plan if the gap cannot be closed.

### Alternative explanations from the start

Before collection, list the plausible alternative explanations for the expected result. For a domain audit, alternatives include shared hosting, historical certificates, and redacted registration data. During analysis, compare the evidence against each alternative. This habit turns a plan into a test rather than a search for support. See [[Analytical-Assessments]].

### Confidence is planned, not improvised

The plan should state how confidence will be assigned. Use plain levels such as high, moderate, and low, and define them. A finding is high confidence when reliable independent sources agree and no reasonable alternative fits the evidence. It is moderate when sources agree but alternatives remain. It is low when a single weak source supports the claim. [[Confidence-Assessment]] develops this scale in detail.

Deciding the scale before collection prevents a researcher from raising confidence to match a preferred conclusion.

### Common planning errors

The most common error is collecting first. The second is planning only the tools and not the evidence fields. The third is confusing a tool's output with a source. theHarvester, Amass, and SpiderFoot are collectors that relay other sources. A plan should name the underlying source type, not only the tool name.

Another error is unbounded scope. "Find everything about this domain" cannot be answered. A bounded question can. See [[OSINT-Limitations]] for the wider problem of incomplete coverage.

## Practical Implementation

### Write a plan as structured data

Objective: create a small plan file that can be reviewed and versioned.

Dependencies: Python 3.11 or newer, standard library only. No network access.

```python
from dataclasses import dataclass, field
from datetime import datetime, timezone
import json

@dataclass
class Plan:
    title: str
    question: str
    sub_questions: list[str]
    sources: list[str]
    evidence_fields: list[str]
    forbidden: list[str]
    created_utc: str = field(default_factory=lambda: datetime.now(timezone.utc).isoformat())

    def to_json(self) -> str:
        return json.dumps(self.__dict__, indent=2, sort_keys=True)

plan = Plan(
    title="Lab domain public host audit",
    question="Which host names appear in public records for my lab domain?",
    sub_questions=[
        "Which names appear in certificate records?",
        "Which names appear in public DNS?",
        "Which names agree across both sources?",
    ],
    sources=["certificate log", "public DNS"],
    evidence_fields=["evidence_id", "source_id", "observed_utc", "value", "evidence_class", "confidence"],
    forbidden=["active scanning", "login attempts", "collection about private individuals"],
)
print(plan.to_json())
```

Key functions: `dataclass` stores the plan fields, `default_factory` with `timezone.utc` writes a time-zone-aware timestamp, and `json.dumps` with `sort_keys=True` makes the output stable. Stable output is useful when you hash the plan file to prove it was not edited silently.

Input: the literal values in the constructor. Output: a JSON plan. No values are invented from a real investigation. Code validation for this example is NOT_TESTED in this environment.

Common errors: forgetting the UTC zone, which makes timestamps hard to compare, and listing a tool instead of a source type in `sources`. Limit: this plan file does not enforce the plan. It only records it.

### Track revisions

Objective: keep a dated history of plan changes.

```python
REVISIONS = [
    {"version": 1, "utc": "2026-11-27T09:00:00+00:00", "change": "Initial plan"},
    {"version": 2, "utc": "2026-11-27T10:30:00+00:00", "change": "Added archive source after DNS gap"},
]
for rev in REVISIONS:
    print(rev["version"], rev["utc"], rev["change"])
```

A revision list makes the investigation auditable. When a reviewer asks why a source appears in the report, you can point to the dated change. Store the list with the plan and hash both.

### Map questions to sources in code

Objective: detect questions that have no source before collection starts.

```python
mapping = {
    "certificate names": ["certificate log"],
    "dns names": ["public DNS"],
    "name agreement": ["evidence table"],
    "private email addresses": [],
}
for question, sources in mapping.items():
    status = "OK" if sources else "GAP"
    print(f"{status}: {question}")
```

The empty list is reported as a gap. In a real plan, "private email addresses" would also be forbidden by scope. The check catches both missing sources and out-of-scope questions. Limit: this is a simple structural check, not a judgment about whether a source is reliable.

## Advanced Practice

### Adaptive planning

Real investigations change. A new sub-question appears, a source disappears, or a result contradicts the working idea. Adaptive planning means updating the plan in small dated steps while keeping the original version. Do not delete the old version. The difference between versions is itself evidence about how the thinking changed.

A useful technique is a hypothesis tree. The main hypothesis sits at the top. Branches are sub-hypotheses with the evidence that would support or refute each one. When evidence arrives, mark the branch. This prevents a single surprising result from dominating the report.

### Multi-source workflows

Advanced work uses several source types for one question. Each source answers a different part. A domain audit may combine registration data, DNS, certificates, and an archive. Write the independence of each source into the matrix. Two providers that both resell the same dataset are not independent. See [[Corroboration-Reporting]].

### Automation limits

Scripts can build plans, check schemas, and track revisions. They cannot decide whether a question is worth asking or whether an alternative explanation is reasonable. Tools that automate collection change their data and their terms over time. A plan that relies on one API endpoint should name that dependency and its limit. See [[Tool-Limits-and-API-Costs]].

### Operational security in planning

The plan itself can reveal the direction of an investigation. Store it in an access-controlled location. Use a research identity that is separate from your personal identity. Do not put the plan in a shared cloud folder where the target might infer your interest. See [[Browser-Isolation]] and [[Account-Separation]].

### Enterprise self-audit

The safest practice target is a system you own. An organisation can plan a review of its own public exposure, write the questions, collect from public sources, and produce a report without permission beyond normal ownership. This is defensive OSINT. It also trains the reporting habits that later apply to authorised investigations.

### Professional habits

Write the question before the query. Name the source type, not only the tool. Record the evidence schema first. Define confidence before you see results. Date every revision. Stop when the scope says stop. These habits make the final report defensible.

### Final review of the plan

Before collection begins, read the plan once from top to bottom. The main question should be answerable with public material. Every sub-question should name a source type. The evidence schema should contain a source ID, a UTC time, and a class field. The scope should name what is forbidden and when to stop. The success criteria should say how much evidence is enough. If any of those is missing, fix the plan now.

Then read the plan as if you were a reviewer who disagrees with you. Ask which sources could disprove your working idea. Ask which regions or languages are missing. Ask whether a tool name appears where a source type should be. Write the answers in the plan. A plan that has been challenged before collection is stronger than one that was written once and forgotten.

Finally, save both the plan and its revision list, and hash them. When the report is later questioned, the plan shows what you intended to do and when you changed your mind. That record is part of the evidence of the investigation, not paperwork around it. See [[Report-Writing]].

## Common Mistakes

- Collecting material before defining a question.
- Using a tool name where a source type should be.
- Leaving the evidence timestamp and source ID out of the schema.
- Writing a plan that cannot say when collection is finished.
- Listener-only source lists that would confirm a preferred answer.
- Hiding plan changes instead of dating them.
- Planning active methods without extending the scope.
- Setting confidence after seeing the result.

## Key Takeaways

1. A plan links questions, sources, evidence fields, and stopping rules before collection begins.
2. Break the main question into sub-questions and map each one to a source.
3. Decide the evidence schema and the confidence scale before collecting.
4. Record dated revisions so the plan stays auditable.
5. Keep the plan inside scope and separate from personal accounts.

## References

- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [RFC 3339 — Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [theHarvester project repository](https://github.com/laramies/theHarvester) — laramies. Accessed 2026-11-27.
