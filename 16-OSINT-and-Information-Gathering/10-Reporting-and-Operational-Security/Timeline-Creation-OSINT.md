---
title: "Timeline Creation in OSINT"
aliases:
  - Timeline Creation (OSINT)
  - Building OSINT Timelines
tags:
  - osint
  - reporting
  - analysis
  - time
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Timeline Creation in OSINT

> [!info]+ Key idea
>
> A timeline orders evidence by time and shows what was observed, when, and from which source. Keep observation time separate from event time, and label gaps as gaps instead of filling them with guesses.

This note explains how to build a timeline for an open-source report. It builds on [[URL-and-Timestamp-Records]] and [[Evidence-Records]], and connects to [[Social-Media-Timelines]] and [[Timestamp-Analysis-Image]]. Examples use synthetic or owned data. No private person is tracked.

A timeline is one of the clearest ways to present a sequence. It is also easy to misuse, because a row on a time line can look like a fact about an event when it is only a fact about an observation.

## Fundamentals

### What a timeline is

A timeline is an ordered list of events or observations with times. In OSINT it usually combines three kinds of rows.

- Publication events. A source says something happened at a stated time.
- Observation events. You saw something at a recorded time.
- Derived events. You infer that something happened between two observations.

The three kinds have different strength. Publication events are source claims. Observation events are observed facts. Derived events are analytical assessments. Label each row.

### Why timelines help

A timeline exposes order and gaps. Two claims that seem connected may be far apart. A source that appears suddenly may have been published long before you saw it. A gap may show that collection stopped, not that nothing happened.

Timelines also support corroboration. If two independent sources report the same event at the same time, the timeline shows agreement. If they disagree, the conflict is visible. See [[Corroboration-Reporting]].

### Observation time versus event time

This distinction is the core skill. Event time is when the source says something happened. Observation time is when you saw the record. A page published in 2020 and read in 2026 has two times. Both matter.

Event time is usually a source claim, because it depends on what the publisher wrote. Observation time is an observed fact, because you were there. Do not merge them into one column without a label.

### A small example

You own a lab domain. A certificate log shows an entry dated in 2025. You observe the entry in 2026. A DNS answer you capture in 2026 shows a host name. A correct timeline has three rows: a source claim about a 2025 issuance, an observed fact about your 2026 view of the log, and an observed fact about your 2026 DNS query. It does not claim the host was live in 2025.

## Technical Internals

### Time formats

Use one format across the timeline. RFC 3339 style with an offset is a good choice, for example `2026-11-27T12:00:00+00:00`. If some source times lack a zone, mark them as such. Do not guess a zone to make the table tidy.

Sort by UTC. If an event time has only a date, place it at the start of that date and mark the precision as day-level. Precision matters: a date without a time is weaker than a timestamp.

### Precision and uncertainty

Every time has precision. A year is coarse. A date is finer. A timestamp with seconds is fine but may still be wrong. Record the precision beside the value. A row with day-level precision must not be presented as if it had second-level precision.

Uncertainty is different from precision. A precise timestamp can be inaccurate if the clock was wrong. State both. See [[Timestamp-Analysis-Image]] for clock issues in images.

### Ordering rules

When two events have the same time, order them by source ID or by evidence ID and say that the order is arbitrary. When an event has a time range, place it at the earliest bound and show the range in a column. When an event time is unknown, place the row in a separate section at the bottom rather than inventing a position.

### The timeline flow

```mermaid
flowchart TD
  A["Evidence records"] --> B["Extract time values"]
  B --> C["Label event or observation"]
  C --> D["Normalise to UTC"]
  D --> E["Record precision and uncertainty"]
  E --> F["Sort and place gaps"]
  F --> G["Link source IDs"]
  G --> H["Write narrative"]
```

The narrative comes last. A timeline should describe the rows, not tell a story that the rows do not support. See [[Findings-Writing]].

## Verification and Analysis

### Validating a row

Before adding a row, check four things.

1. Does the time come from a record, or from memory?
2. Is it an event time or an observation time?
3. Is the time zone or precision recorded?
4. Does a source ID and evidence ID support the row?

A row that fails any check is not ready. Memory alone is not a record.

### Reading gaps

A gap means no evidence was collected or no evidence exists. Those are different. Write which one applies when you can. A gap caused by a source that did not cover the period is a limitation. A gap caused by not looking is a collection gap. Both belong in the report.

Do not fill a gap with an assumption such as "nothing happened". Absence of evidence is not evidence of absence. Place unknown-time rows in a separate section.

### Timelines and evidence classes

A row that says "the page stated a date" is a source claim. A row that says "I captured the page at this time" is an observed fact. A row that says "the two records agree" is a corroborated finding if independent. A row that says "the event likely occurred earlier" is an analytical assessment with confidence. A row that says "the actor must have planned this" is an unverified assumption and must be excluded. See [[Evidence-Records]] and [[Analytical-Assessments]].

### Using timelines for corroboration

Independent sources that place the same event at the same time strengthen each other. Check independence before counting. Two pages that copy one announcement are one source even if their display times differ. See [[Corroboration-Reporting]].

## Practical Implementation

### Build a timeline in Python

Objective: sort evidence records by time and export a timeline table.

Dependencies: Python 3.11 or newer, standard library only, no network access.

```python
from dataclasses import dataclass, asdict
from datetime import datetime, timezone
import json

@dataclass
class TimelineRow:
    evidence_id: str
    utc: str
    kind: str
    precision: str
    summary: str
    source_id: str

rows = [
    TimelineRow("EV-001", "2025-06-01T00:00:00+00:00", "event claim", "day",
                "Certificate log entry dated this day", "SR-001"),
    TimelineRow("EV-002", "2026-11-27T12:00:00+00:00", "observation", "second",
                "Researcher viewed the log entry", "SR-001"),
    TimelineRow("EV-003", "2026-11-27T12:05:00+00:00", "observation", "second",
                "Public DNS answer captured", "SR-002"),
]

rows.sort(key=lambda r: datetime.fromisoformat(r.utc))
print(json.dumps([asdict(r) for r in rows], indent=2, sort_keys=True))
```

Key functions: `datetime.fromisoformat` parses the offset-aware strings so sorting is chronological, and `sort` orders the rows. The `kind` column keeps event claims separate from observations. The times are illustrative values for a synthetic lab, not captured data.

Input: illustrative rows. Output: a sorted JSON timeline. Code validation for this example is NOT_TESTED in this environment.

Common errors: mixing naive and aware datetimes, which raises an error during sorting, and dropping the precision column. Limit: the code does not validate that a row has a real source record.

### Export a markdown table

```python
print("| Evidence | UTC | Kind | Precision | Summary | Source |")
print("|---|---|---|---|---|---|")
for r in rows:
    print(f"| {r.evidence_id} | {r.utc} | {r.kind} | {r.precision} | {r.summary} | {r.source_id} |")
```

This produces a table that can be pasted into a report. Generate it from the same data as the JSON so the two cannot drift apart.

### Separate unknown-time rows

```python
known = [r for r in rows if r.utc]
unknown = [r for r in rows if not r.utc]
print("known:", len(known), "unknown:", len(unknown))
```

In a real register, unknown-time rows go in their own report section. Never assign them a convenient date.

## Advanced Practice

### Mermaid timeline diagrams

A diagram can show a short sequence clearly. Use the timeline form with quoted labels and no semicolons. Keep it small and explain it in text.

```mermaid
timeline
    title Synthetic lab observation sequence
    2025-06-01 : Certificate entry dated : source claim
    2026-11-27 : Log entry observed : DNS answer captured
```

The diagram shows one claimed event and two observations. It does not claim that the host was live in 2025. A longer sequence is better shown as a table.

### Merging time zones

Large timelines often mix zones. Convert every value to UTC once, at ingestion, and keep the original string in a separate field. This prevents repeated conversion errors. Record the conversion rule in the report. See [[URL-and-Timestamp-Records]].

### Derived intervals

An interval between two observations can bound an event. If a page was absent at one time and present at another, the change happened between those times. Write it as a range with an assessment confidence. Do not pick the midpoint as if it were a fact. See [[Analytical-Assessments]].

### Automation limits

Scripts can sort and format times. They cannot tell whether a displayed date is a publication date or a display date. They cannot detect a wrong clock. Review every row. Search providers also change what they show, so record the observation time for each query. See [[Search-Automation-Limits]] and [[Tool-Maintenance-Status]].

### Operational security and privacy

A timeline of a person's public posts can become a movement record. Do not build such a timeline about a private individual. For owned or organisational material, store the timeline with restricted access and delete on schedule. See [[Privacy-Protection-OSINT]], [[Investigator-OPSEC]], and [[Data-Retention-OSINT]].

### Enterprise self-audit

An organisation can build a timeline of its own public exposure. Certificate entries, DNS changes, and archived pages become dated rows. Patterns such as repeated old host names become visible. This is defensive OSINT and needs no permission beyond ownership. See [[Certificate-Transparency]].

### A worked timeline from a small evidence set

A concrete timeline shows how the labels work. The lab audit produced five records. EV-001 is a certificate log entry that states an issuance date in the past. EV-002 is the researcher's view of that entry on the observation day. EV-003 is a DNS answer captured on the same day. EV-004 is an archive capture with its own capture date. EV-005 is a page that states a start year without a zone.

The analyst creates five rows. Each row has an evidence ID, a UTC value, a kind, a precision, a summary, and a source ID. EV-001 is labelled event claim with day precision, because the date comes from the log. EV-002 and EV-003 are labelled observation with second precision, because the analyst saw them. EV-004 is labelled observation with day precision, because the archive gives a capture date. EV-005 is labelled event claim with year precision, because the page states only a year.

The rows are sorted by UTC. The year-only row is placed at the start of its year and marked as year precision. The analyst does not give it a month or a day. That choice prevents a reader from reading precision that does not exist. See [[URL-and-Timestamp-Records]].

The gap between the claimed issuance and the first observation is left empty. The analyst writes a note beside it: no records were collected for this period. They do not write "nothing happened". The absence of records is a fact about collection, not about the world. See [[Limitations-Reporting]].

The analyst then writes a derived interval. Because the name was present in the archive capture and absent in a later query, the change happened between those two observations. The interval is written as a range with low confidence. The analyst does not choose the midpoint. That would invent a time no source supports. See [[Analytical-Assessments]].

The narrative follows the rows. It says that a certificate entry states a past date, that the researcher observed the entry and a DNS answer on the same day, and that an archive capture shows an earlier state. It does not say that the host was live on the issuance date. That claim would jump from a record to a state that no row supports. See [[Findings-Writing]].

A second worked case involves conflicting times. A page states a publication date of 2026-01-15. The archive capture for that page is dated 2026-03-02. The server header reports a different time again. The analyst keeps all three values in separate rows with their sources. They label the page value as an event claim, the capture as an observation, and the header as a source claim about time. They do not merge them. A note records that the capture time may be later than publication. See [[URL-and-Timestamp-Records]].

A third case involves a time zone. Two sources give times in different zones. The analyst converts both to UTC at ingestion and keeps the original strings in a separate field. The conversion rule is written in the method section. A reader can reproduce the conversion. See [[Investigation-Planning-Reporting]].

These cases reduce to four habits. Label each row as a claim or an observation. Record precision. Keep gaps visible. Derive the narrative from the rows. A timeline built this way is a piece of evidence. A timeline built by arranging interesting events into a story is an argument, and arguments do not belong in the evidence section of a report.

### A Mermaid timeline for a short sequence

A diagram helps when the sequence is short. Use the timeline form with quoted text and no semicolons. Keep it small and explain every entry in the surrounding prose. A long sequence is better as a table, because a reader can sort and cite a table. See the Mermaid guidance in the style rules for this domain.

### Common questions about timelines

Should a timeline use event time or observation time? Both, in separate columns. Event time is a source claim. Observation time is what you saw. Merging them produces a row that looks like a fact about the world when it is only a fact about your view. See [[URL-and-Timestamp-Records]].

How do I handle a source with only a year? Record the year and mark the precision as year-level. Place the row at the start of the year for sorting, but do not imply month or day precision. See [[Limitations-Reporting]].

What do I do with a missing period? Label it as a gap and say whether it was caused by no collection or by no available records. Do not write that nothing happened. Absence of evidence is not evidence of absence. See [[Evidence-Records]].

Can a timeline show an interval? Yes. If a value was present at one observation and absent at another, the change happened between those times. Write the interval as a range with an assessment confidence. Do not pick a midpoint. See [[Analytical-Assessments]].

Should I use a diagram or a table? A table is better for most reports because it can be sorted and cited. A diagram helps for a short sequence with three or four steps. Explain any diagram in the prose around it. See the Mermaid guidance in this domain.

Does a timeline prove a sequence of events? It proves a sequence of records. The order of records is a fact about observation. The order of real events is an inference unless each event time is independently supported. Keep that sentence in mind when writing the narrative. See [[Findings-Writing]] and [[Corroboration-Reporting]].

These answers lead to one habit. Build the timeline from evidence records, label each row, and write the narrative last. A timeline built that way is a piece of analysis. A timeline built by arranging a story is an argument. See [[Report-Writing]].

### Final review of the timeline

Before publication, check that every row names its kind. Event claims should be labeled as claims. Observations should be labeled as observations. Derived intervals should be labeled as assessments. Precision should be present for every time value. Unknown-time rows should sit in their own section. See [[Evidence-Records]].

Then read the gaps. Each gap should say whether it came from no collection or no available records. Do not fill a gap with a narrative. Read the narrative last and compare it with the rows. If a sentence needs support that no row provides, remove it or collect more evidence. See [[Findings-Writing]].

Finally, confirm that the timeline answers a question. A timeline that is interesting but answers nothing belongs in an appendix, not in the main findings. See [[Research-Questions-Reporting]].

## Common Mistakes

- Mixing event time and observation time in one unlabeled column.
- Guessing a time zone to make a table tidy.
- Treating a date-only value as a precise timestamp.
- Filling a gap with "nothing happened".
- Placing an unknown-time row at a convenient position.
- Counting copied announcements as independent events.
- Writing a narrative that the rows do not support.
- Tracking a private person's movements.

## Key Takeaways

1. Keep event time and observation time separate and label each row.
2. Normalise to UTC and record precision and uncertainty.
3. Put unknown-time rows in their own section.
4. Treat gaps as gaps, not as evidence of no activity.
5. Derive the narrative from the rows, not the other way around.

## References

- [RFC 3339 — Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — Certificate Transparency project. Accessed 2026-11-27.
- [Python 3 documentation — datetime](https://docs.python.org/3/library/datetime.html) — Python Software Foundation. Accessed 2026-11-27.
- [Mermaid documentation — timelines](https://mermaid.js.org/syntax/timeline.html) — Mermaid project. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
