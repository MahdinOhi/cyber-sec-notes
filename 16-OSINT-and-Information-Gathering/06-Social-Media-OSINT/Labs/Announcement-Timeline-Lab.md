---
title: Announcement Timeline Lab
aliases:
  - Social Timeline Lab
tags:
  - osint
  - social-media
  - lab
  - timeline
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Announcement Timeline Lab

> [!info]+ Key idea
>
> This lab builds a chronological record of public announcements from one organizational account. The learner records exact times, converts them to UTC, and separates publication sequence from event sequence. Gaps and edits are recorded rather than interpreted.

## Objective

Build a timeline of public announcements from one official organizational account. Collect at least five posts. Record exact timestamps and convert them to UTC (Coordinated Universal Time). Sort the posts chronologically. Identify edits, gaps, and ties. Write a finding that describes the publication sequence with its coverage and limits.

The lab applies [[Social-Media-Timelines]] and [[Public-Organizational-Info]]. It also uses the timing discipline in [[Public-Post-Analysis]] and the boundaries in [[Ethical-Boundaries-Social]].

## Difficulty

Intermediate. The learner needs basic spreadsheet or Python skills and patience with timestamps. No advanced tools are required.

## Prerequisites

- Reading of [[Social-Media-Timelines]] and [[Public-Organizational-Info]].
- Understanding of UTC from `10-Reporting-and-Operational-Security/URL-and-Timestamp-Records.md`.
- A dedicated research browser profile.
- Basic Python 3 syntax for the optional sorting section.

## Required Tools

- A modern browser with a dedicated research profile.
- A spreadsheet or text editor for the timeline table.
- Optional: Python 3.11 or later.
- One official organizational account that publishes public announcements.
- The organization's website to confirm that the account is official.

Choose an organization that publishes dated announcements, such as a public library, a university department, or a public agency. Do not use a private person's account. Do not include replies from private people in the timeline.

## Environment Setup

1. Create a working folder named `timeline-lab`.
2. Create a table with columns for platform, handle, permalink, displayed time, UTC time, summary, source type, edit time, and retrieval time.
3. Open the dedicated research browser profile.
4. Confirm that the organization's website lists the account as official.
5. Define the date range. A two-week window is enough for a class exercise.
6. Record the current UTC time for the evidence file.

## Scope and Authorization

> [!warning]+ Scope boundary
>
> Use public announcements from an official organizational account. Do not build a timeline of a private person. Do not include replies, personal details, or private content. Do not contact the account or interact with posts. All collection is read-only.

If a post in the range contains sensitive material, skip it and note that it was excluded. The exercise should not require handling private information.

## Procedure

1. Write the research question: "In what order did this organization publish public announcements during the chosen window?"
2. Open the account's profile from the organization's website.
3. Use the platform's view to find posts inside the date range. Record which view was used.
4. For each announcement, open the permalink and record the exact displayed timestamp.
5. Convert the timestamp to UTC. Keep both values in the table.
6. Record a short summary and the source type. Only organizational posts are included.
7. Note any edit time shown on the post.
8. Note archived entries separately with the archive capture time.
9. Sort all records by UTC time.
10. Mark ties, gaps, and low-precision timestamps.
11. Review the sequence for claims that depend on order.
12. Write a finding that states the sequence, the coverage, and the main limitation.

The workflow is shown below.

```mermaid
flowchart TD
  A["Official account and date range"] --> B["Collect public announcements"]
  B --> C["Record exact displayed times"]
  C --> D["Convert times to UTC"]
  D --> E["Sort chronologically"]
  E --> F["Mark edits, ties, and gaps"]
  F --> G["Write finding with coverage"]
```

## Commands and Code

### Manual capture

Open each permalink. A feed may show relative time, so use the post page for the exact time. Record the displayed value with its time zone label. If only a date is available, mark the timestamp as low precision. Take a screenshot that includes the URL and the timestamp.

### Convert and sort with Python

```python
import csv
from datetime import datetime, timezone

rows = [
    # Replace placeholders with your own observed records.
    {"handle": "<handle>", "url": "<permalink>",
     "displayed": "<exact displayed time>",
     "utc": "2026-11-27T10:00:00Z", "summary": "<short summary>",
     "source_type": "Organizational announcement",
     "edit": "<none or exact time>", "retrieved": "<time>"},
]

for row in rows:
    row["sort_key"] = datetime.fromisoformat(
        row["utc"].replace("Z", "+00:00")
    )

rows.sort(key=lambda row: row["sort_key"])

fields = [key for key in rows[0] if key != "sort_key"]
with open("timeline.csv", "w", newline="", encoding="utf-8") as handle:
    writer = csv.DictWriter(handle, fieldnames=fields)
    writer.writeheader()
    for row in rows:
        writer.writerow({key: row[key] for key in fields})

for row in rows:
    print(row["utc"], row["summary"])
```

`fromisoformat` parses the UTC value. The sort produces chronological order. Replace placeholders with observed data. Code validation status: NOT_TESTED. Output shown here is illustrative syntax, not captured data.

### Record gaps and ties

```python
import csv

with open("timeline.csv", newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

for previous, current in zip(rows, rows[1:]):
    if previous["utc"][:10] != current["utc"][:10]:
        print("Date boundary:", previous["utc"], "to", current["utc"])
    if previous["utc"] == current["utc"]:
        print("Tie:", previous["summary"], "and", current["summary"])
```

The script reads your local file only. It flags date boundaries and equal timestamps. It makes no network request.

## Expected Output

A successful lab produces a timeline table with at least five rows, a list of ties and gaps, and a finding in three sentences.

Use this template:

```text
Between [start] and [end] UTC, the account [handle] published [number]
public announcements in this order: [summaries]. The search covered
[platform, view, and range]. A gap occurred between [dates], which means
that no post was found in this collection. Confidence in the sequence is
[level] because [reason].
```

## Interpretation

Begin with the sequence. The timeline shows the order in which posts were published according to their timestamps. It does not show why the organization published them. Two posts in sequence do not prove that one caused the other. Keep the finding about order.

### Gaps

A gap means that no post was found in a period. It does not mean the organization was silent. The search may have been incomplete. Posts may have been deleted. The platform may not index older content. State the search coverage next to every gap. This prevents a reader from treating absence as evidence.

### Ties

Posts with identical timestamps cannot be ordered by time alone. Use the post identifier or the platform display order as a tie-breaker. Say which method was used. A tie is a normal result and does not weaken the timeline.

### Edits

An edited post has a publication time and an edit time. Use the publication time for the sequence. Record the edit time in its own column. If the content changed materially, note that the summary describes the current version. Do not present the edited text as the original wording.

### Archives

An archived post has a capture time that differs from its publication time. Keep both values. Mark archived entries clearly in the table. A captured post establishes that content was visible at the capture time. It does not establish the original publication time unless the archive preserves that field.

### Publication order and event order

The timeline records publication order. It does not record what happened in the world. An announcement published at a time does not prove that the announced event occurred then. If the finding concerns an event, corroborate with an independent source. That is a separate step from building the timeline.

### Coverage statement

Every timeline finding needs a coverage statement. Name the platform, the account, the view used, the date range, and the search method. A timeline built from a single account is not a complete record of an organization's activity. Say that plainly.

### Confidence level

Assign confidence to the sequence. Exact timestamps from two posts with a clear order support medium confidence for that pair. A low-precision timestamp lowers confidence. A broad coverage statement and several exact times support a higher level for the overall sequence. State the reason in the finding.

### Working with several accounts

An organization may publish the same announcement on more than one account. A central account and a program account may both post a notice. To compare them, build a separate timeline for each account first. Convert all times to UTC. Then merge the rows and keep the account column. A statement that appears on both accounts within minutes shows coordinated publication. It does not provide independent confirmation of the claim, because the organization authored both versions. Describe the pattern and keep the source type visible.

Do not assume that similar handles belong to the same operator. Confirm each account from the organization's website. If the relationship is unclear, record the accounts separately and say that no link was established.

### Reviewing the sequence before writing

Read the sorted table once without interpreting it. Check that every row has a permalink, a displayed time, and a UTC value. Check that the UTC value matches the displayed time after conversion. Look for rows marked low precision. If a low-precision row sits between two exact rows, say that its position is approximate. Look for edits and mark them clearly. This review is mechanical and should take only a few minutes. It prevents the most common timeline errors.

### Reviewing coverage one last time

Before finishing, reread the coverage statement. It must name the platform, the account, the view, and the date range. It must say that the timeline covers public posts found through that method. If any of these details is missing, add it. A timeline without coverage looks complete but cannot be judged. A timeline with a clear coverage statement tells the reader exactly what it represents. That is the difference between a record and a story.

### Checking the result against the original posts

After sorting, open the first and last rows again. Confirm that the UTC values match the displayed times after conversion. Confirm that the summaries describe the actual posts. A sorting script can move a row correctly while a copied summary stays wrong. This final check catches that error. It also catches a row where the URL points to a different post than the summary describes. Fix any mismatch before writing the finding.

### Describing a gap honestly

A gap is a period with no collected post. Write it as a statement about collection. Say that no post was found in this collection between two dates. Do not say that the organization was inactive. The search may have missed posts. The platform may have removed them. A reader can only judge the finding if it stays within what was observed. This habit is the same one used in [[IP-Geolocation]] where an estimate is not a measurement.

## Limitations

The search may be incomplete. A platform's view is ranked and may hide older posts.

Relative timestamps are not precise. Use exact times where available and mark low precision otherwise.

Time zone errors can reorder posts. Convert all times to UTC and keep displayed values.

Deleted posts are missing from the live view. Archived entries have different timestamps.

The timeline records publications, not events. Corroborate event claims separately.

Replies and personal accounts are out of scope and are excluded from the table.

## Cleanup

1. Close research tabs and clear the session if needed.
2. Delete screenshots that contain personal details or private content.
3. Archive the timeline and finding for study, or delete the folder.
4. Confirm that no personal account was used.
5. Restore the browser profile to its normal state.

## Review Questions

1. Why convert timestamps to UTC before sorting?
2. Why keep the displayed time as well as the UTC value?
3. What does a gap in the timeline mean?
4. How should a tie be handled?
5. Why keep the edit time separate from the publication time?
6. Why is publication order different from event order?
7. What belongs in a coverage statement?

## References

- [RFC 3339 — Date and Time on the Internet](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [OSINT Foundation — Timeline analysis](https://osint.foundation/) — OSINT Foundation. Accessed 2026-11-27.
- [Internet Archive — Wayback Machine](https://archive.org/wayback/) — Internet Archive. Accessed 2026-11-27.
- [NIST SP 800-61 — Computer Security Incident Handling Guide](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
- [Social media timelines concept note](06-Social-Media-OSINT/Social-Media-Timelines.md) — This vault. Accessed 2026-11-27.
- [Ethical boundaries concept note](06-Social-Media-OSINT/Ethical-Boundaries-Social.md) — This vault. Accessed 2026-11-27.
