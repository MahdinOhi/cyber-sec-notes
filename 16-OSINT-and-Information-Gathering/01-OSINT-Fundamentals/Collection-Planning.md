---
title: Collection Planning
aliases:
  - OSINT Collection Plan
  - Collection Matrix
tags:
  - osint
  - fundamentals
  - planning
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Collection Planning

> [!info]+ Key idea
>
> A collection plan maps each requirement to specific public source types, tools, time, and limits. It also states what the researcher will not do, which is the most important part of the plan.

This note explains how to design collection before touching a source. It uses an owned lab domain. It never plans collection against private individuals.

## Fundamentals

### What collection planning decides

Collection planning turns requirements into actions. It answers seven questions.

1. Which source types can answer each requirement?
2. Which sources are in scope?
3. Which tools will read them?
4. How much time and effort is allowed?
5. What record will be kept for each observation?
6. What are the stop conditions?
7. What actions are excluded?

A plan is useful even for a short task. Ten minutes of planning prevents hours of unfocused searching and reduces the chance of crossing a boundary.

### The collection matrix

The central artefact is a collection matrix. One row links a requirement to a source type.

| Requirement | Source type | Access | Record kept | Priority |
|---|---|---|---|---|
| Host names | Certificate records | Public | URL, time, issuer | High |
| Host names | Public DNS | Public | Query, answer, time | High |
| Old pages | Web archive | Public | Snapshot URL, capture date | Medium |
| Active status | Internal check | Authorised | Internal note | Low |

The Access column is important. It forces the planner to distinguish public observation from authorised active checks. Anything that needs a credential or a special agreement must be marked clearly.

### Budgeting time and effort

A plan should fit the time available. Assign a time box to each source type. For example: fifteen minutes for certificate records, fifteen for DNS, twenty for archives. When the box ends, move on or record a reason to extend.

Effort limits also include request volume. Keep requests slow and few. Respect rate limits and terms of service. A plan that calls for thousands of requests is not a good plan, even when each request is technically public.

### Exclusions

Write exclusions as positive statements.

- No direct requests to hosts outside the owned lab.
- No account registration, login, or impersonation.
- No collection of personal information about individuals.
- No queries designed to find credentials, secrets, or private documents.
- No aggressive scraping or bypass of access controls.

Exclusions protect the researcher. They also make the report stronger, because a reader can see what was not done.

### A worked example

Requirement: list public host names for the lab domain.

Plan: check public certificate records and public DNS records. Record each name with source and time. Stop when both sources agree on one name or after two passes. Exclude all direct host contact. Report one finding with confidence and limitations.

This plan is small, but it has all seven elements.

## Technical Internals

### Source selection logic

Choose a source type by what it can prove. Registration data answers registration questions. DNS answers current mapping questions. Certificates answer issuance questions. Archives answer historical page questions. Search engines answer discovery questions, not truth questions.

A useful mental model is fit, freshness, and independence. Fit asks whether the source answers this requirement. Freshness asks whether the data is current enough. Independence asks whether confirmation from this source would really add support.

### Planning diagram

```mermaid
flowchart TD
  R["Requirements"] --> S["List candidate source types"]
  S --> F{"Source fits requirement"}
  F -->|No| X["Exclude and record reason"]
  F -->|Yes| L{"Access is public or authorised"}
  L -->|No| X
  L -->|Yes| M["Add to collection matrix"]
  M --> T["Set time box and record fields"]
  T --> P["Write stop conditions and exclusions"]
```

Exclusion is a normal output, not a failure. A source that fails the fit or access test should be written down with a reason. This prevents a later reviewer from wondering why it was ignored.

### Tool selection

Pick tools after source selection, not before. A tool is a way to read a source. Common categories are search interfaces, registry clients, DNS clients, certificate log search tools, archive interfaces, and metadata readers. The tool must be able to show the original source or a stable reference to it.

If a tool hides the source, the plan needs a second step that returns to the original. Otherwise the finding cannot be verified later.

### Record fields

Define record fields in the plan. Minimum fields are source identifier, URL or query, observation time, observer, source type, and the exact claim observed. Add fields for a snapshot reference or a hash when files are stored.

Consistent fields make later verification cheap. They also make a Python validation script possible.

### Passive versus active choice

Mark each planned action as passive or active. Passive actions read existing public material. Active actions send a request to a system owned by the subject. Active actions need explicit authorisation in the plan. For the full decision process, see [[Passive-and-Active-Reconnaissance]].

## Verification and Analysis

### Pre-mortem

A pre-mortem imagines the plan has failed and asks why. Common answers: the chosen source was stale, the tool output was misread, a source was treated as independent when it was not, or the plan drifted into out-of-scope actions. Write three possible failures and one prevention for each.

### Coverage check

Check that every primary requirement has at least one source row. Check that every source row has a record field list. Check that no row needs access that the researcher does not have. These checks are simple and catch most planning errors.

### Independence check

Two rows may look independent but share an upstream source. A registry and a reseller page can both repeat the same registration data. Mark such rows as related. Do not count them as two independent confirmations.

### Bias check

A plan that lists only one source type risks confirmation. Add a source type that could disconfirm the expected answer. For a domain question, certificate records can confirm a name while an archive can show a name that no longer appears. Disconfirming sources improve the report even when they find nothing.

### Revising the plan

Plans change. A revision must record the reason, the time, and the new stop condition. Keep the old version. A report written against a revised plan should say so.

## Practical Implementation

### A collection plan validator in Python

Objective: check a plan for missing requirements, missing record fields, and unauthorised access.

Dependencies: Python 3.11 or newer, standard library only. No network access. Synthetic data only.

```python
from dataclasses import dataclass

PUBLIC = "public"
AUTHORISED = "authorised"

@dataclass(frozen=True)
class PlanRow:
    req_id: str
    source_type: str
    access: str
    record_fields: tuple[str, ...]
    time_box_min: int

    def problems(self) -> list[str]:
        issues = []
        if self.access not in {PUBLIC, AUTHORISED}:
            issues.append("access is not public or authorised")
        if not self.record_fields:
            issues.append("no record fields defined")
        if "observation_utc" not in self.record_fields:
            issues.append("missing observation time")
        if self.time_box_min <= 0:
            issues.append("no time box")
        return issues

rows = [
    PlanRow("IR-01", "certificate records", PUBLIC,
            ("url", "observation_utc", "issuer"), 15),
    PlanRow("IR-01", "public DNS", PUBLIC,
            ("query", "answer", "observation_utc"), 15),
    PlanRow("IR-03", "internal status page", AUTHORISED, (), 10),
]

for row in rows:
    print(row.req_id, row.source_type, row.problems() or "ok")
```

Key functions: `problems` returns a list instead of raising an exception, so a planner can see all issues at once. The check for `observation_utc` enforces the single most important record field. `PUBLIC` and `AUTHORISED` are the only accepted access values, which blocks vague labels.

Expected output: three lines. The first two show `ok`. The third shows two problems: no record fields and missing observation time. The output is illustrative; code validation is NOT_TESTED.

Common errors: writing `free` or `open` as an access value. Those words do not say whether collection is authorised. Limits: the validator does not check whether the source actually answers the requirement. That judgment stays with the planner.

### A plan template in text

```text
Question IDs: IR-01, IR-02
Source types: certificate records, public DNS, web archive
Access: public only
Time boxes: 15 min each
Record fields: source id, url or query, observation_utc, observer, claim
Stop: two independent sources for IR-01, or two passes
Exclusions: no direct host contact, no accounts, no personal data
Review: pre-mortem recorded with three failure cases
```

Explain the fields: Time boxes control effort. Record fields control evidence quality. Stop ends collection. Exclusions control risk. Review records that the plan was tested on paper.

## Advanced Practice

### Automation and rate limits

Automation helps with repeatable collection, but the plan must set the pace. Use official interfaces when available. Read published rate limits before writing a loop. Keep a request log with time and target. Stop immediately if a service returns an error that suggests blocking.

Automated collection creates records quickly, which can hide analysis debt. A plan should cap the number of collected items so that each one can be reviewed.

### Multi-source workflow design

Design the order of source types deliberately. Start with broad discovery, then narrow with specific sources. For a domain, public search results may reveal candidate names, certificates may confirm them, and DNS may show current mappings. The plan states the order and the reason for it.

### OPSEC in the plan

Operational security decisions belong here. State which browser profile to use, whether a separate research account is needed, and whether active contact is allowed. Do not improvise later. A researcher who switches accounts mid-task creates a trail that is hard to interpret.

### Privacy by design

Plan to collect the least personal data possible. If a requirement does not need a name, do not record one. If a source returns personal data by accident, exclude it from the record and note the exclusion. Retention rules should also be in the plan. See [[Data-Retention-OSINT]].

### Enterprise self-audit

An owned domain supports a full plan. Public sources can be read without special permission. Active checks can be included when the owner authorises them. The resulting report lists what is visible externally and what should be reduced. This is the safest training ground for collection planning.

## Common Mistakes

- Choosing a tool before choosing a source.
- Planning to "search everything" without a stop condition.
- Treating public access as a licence to collect any amount of data.
- Omitting exclusions.
- Listing a source without defining its record fields.
- Reusing a plan for a new target without reviewing scope.

## Key Takeaways

1. A collection matrix links requirements to source types and records.
2. Define access, time boxes, fields, stops, and exclusions before collecting.
3. Exclusion with a reason is a valid plan outcome.
4. Check coverage, independence, and bias before starting.
5. Record plan changes with reasons.

## Building a Collection Matrix Step by Step

This walkthrough builds a small matrix for one primary requirement. The requirement is to list public host names for the lab domain on 2026-11-27. Nothing is collected here; the matrix is written first.

### Step one: list candidate source types

Write every source type that could answer the requirement. Do not filter yet. For this question the list is public certificate records, public DNS answers, public search results, and a web archive. Add a fifth line for an internal inventory and mark it as authorised, not public.

### Step two: apply the fit test

For each source type, write what it can prove. Certificates prove issuance of a name. DNS proves a current mapping from a resolver's view. Search results prove discovery of pages. Archives prove what a snapshot contained. The internal inventory proves what the owner believes is deployed. Remove any source type that cannot answer the question. All five pass the fit test, but they answer different parts of it.

### Step three: apply the access test

Mark each source as public or authorised. The first four are public. The inventory is authorised and internal. If a source needs a login the researcher does not have, move it to the excluded list with a reason. Do not write "maybe" in the access column.

### Step four: decide record fields

For each source type, list the fields that will be written at observation time. Certificate records need the query, the observed name, the issuer, and the time. DNS needs the query, the answer, the resolver used, and the time. Archives need the snapshot address, the capture date, the observation time, and the exact quote. Search needs the query string, the result list, and the time.

Notice that every row includes a time. A row without a time is not a record.

### Step five: assign time boxes

Give each row a time box. For a short task, fifteen minutes per source type is enough. Write the box as a limit, not a target. If a source yields nothing within the box, move on. If it yields a new question, stop collection and update the plan instead of extending the box.

### Step six: set one request rule

Write one line about pace. "One request at a time; no loops; respect published limits." This line prevents the most common automation mistake. If a tool offers a bulk mode, do not use it unless the service documents that mode and the plan allows it.

### Step seven: write stop and exclusion lines

Stop: two independent source types agree on one name, or two passes find no new names. Exclusions: no active requests outside the owned lab, no accounts, no personal data, no credential searches, no attempts to reach a private document.

### Step eight: review the finished matrix

| Requirement | Source type | Access | Record fields | Time box |
|---|---|---|---|---|
| IR-01 | Certificates | public | query, name, issuer, time | 15 min |
| IR-01 | DNS | public | query, answer, resolver, time | 15 min |
| IR-03 | Archive | public | snapshot, capture date, time | 20 min |
| IR-04 | Internal inventory | authorised | owner record, time | 10 min |

Read the matrix as a reviewer. Does every answerable requirement have a row? Does every row have fields and a time box? Is every access value public or authorised? If yes, the plan is ready.

### What the matrix does not do

The matrix does not collect anything. It does not prove the sources work. It does not decide which claim is true. Those happen later. The matrix is a map, and its value is that a reader can see the route before the walk begins.

## Questions Beginners Ask

Do I need a matrix for a five-minute task? A short list is enough, but it should still name sources, fields, and exclusions. The format matters less than the decisions.

Can I add a source type during collection? Yes, if you record the reason and update the matrix. Silent additions are drift.

What if two rows return the same data? Mark them as related. They do not provide independent support. The upstream field in the source record captures this.

Is a paid public database in scope? Yes, if anyone can buy access and the terms allow the use. Mark it as commercial public in the access column.

Why write record fields before collecting? Because it is easy to forget a time or a source reference in the moment. The field list makes the record complete by design.

Should the matrix include queries? Only the exact query strings for sources where wording changes results. For registry lookups the target value is enough.

Who reviews the matrix? The person who owns the question. A second reader is useful for spotting drift into personal data.

## Practice Exercises

1. Build a matrix for the question "which pages mention the lab domain?" Include at least three source types and one exclusion.
2. For one row, write the exact record fields you would store and explain why each is needed.
3. Add a new source type to your matrix and write the change note with a reason and a time.

Do not contact any live source. Invent the values for these exercises.

## When the Plan Fails

Three failure modes are common in small collection tasks. Each has a response that fits in one line.

A source type does not answer the question. For example, a search index returns pages but no registration dates. The researcher notices the mismatch during the first time box. Stop that row, mark it as "discovery only", and move to the registry row. Do not spend the remaining time forcing the wrong source to answer. Record the mismatch in the review notes so the next plan avoids it.

A source returns personal data. A page includes a contact name and a personal address. The requirement concerns a configuration value. Exclude the personal fields, keep the technical value, and write an exclusion note with an identifier and time. Do not store the full page. If the source is now unusable because everything personal is entangled with the technical fact, mark the row as excluded and seek another source.

The plan drifts into active contact. A tool offers a "live check" button and the researcher clicks it without updating the plan. If the target is outside the owned lab, this is a boundary breach. Record the action with its time, stop, and report it to the appropriate person. For the future, write the exclusion line at the top of the matrix where it is read before each row. A boundary line at the bottom gets skipped.

Each failure has the same shape: notice, stop, record, continue with a revised plan. The record matters more than the mistake. A small logged error is reviewable; an unlogged error contaminates every finding that follows it.

## References

- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT Project. Accessed 2026-11-27.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
