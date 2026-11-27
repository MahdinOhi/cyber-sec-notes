---
title: Social Media Timelines
aliases:
  - Social Timeline Analysis
  - Post Timeline
tags:
  - osint
  - social-media
  - analysis
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Social Media Timelines

> [!info]+ Key idea
>
> A social media timeline orders public posts by their exact publication times. It shows the sequence of public statements. A gap in a timeline is not evidence that nothing happened, and a post's time must be converted to UTC before comparison.

## 1. Fundamentals

A timeline is an ordered list of events with times. In social media OSINT (open-source intelligence), a timeline orders public posts by their publication times. It helps an investigator see what was published first, how a statement changed, and how quickly an organization responded.

Timelines are useful because social platforms do not always present content chronologically. A feed may be ranked by relevance. A profile may show pinned content first. A search result may favour popular posts. Building an explicit timeline removes the platform's ordering and replaces it with a chronological one based on recorded timestamps.

The basic unit is a post record. It needs an author, an exact timestamp, a permalink, a short description, and a source type. Additional fields may include the edit time, the platform, and the retrieval time. A timeline made from complete records can be checked by another analyst. A timeline made from memory cannot.

Time must be handled consistently. Platforms may display local time, relative time, or absolute time. Relative time changes as the viewer's clock changes. Local time depends on the viewer's time zone. Absolute time with a time zone is the reliable form. Convert all values to UTC (Coordinated Universal Time) before sorting. Keep the original displayed value as well.

An event timeline differs from a post timeline. A post timeline records publications. An event timeline records what happened in the world. The two must not be conflated. A post that announces an event is evidence of the announcement. It is not evidence that the event occurred at the announced time. [[Content-Verification-Social]] covers that distinction.

> [!note]+ Terminology note
>
> UTC stands for Coordinated Universal Time, the standard time reference used in technical records. A relative timestamp is a phrase such as "two hours ago." An edit time records when a post was changed after publication. A permalink is a stable URL for one post.

## 2. Technical Internals

Building a timeline has three technical stages. First, collect post records with exact timestamps. Second, normalize the times. Third, sort and review the sequence.

Collection begins with the original post page. A feed may show relative time, so open the permalink. Many platforms show a full date and time on the post page. Record it exactly as displayed, including any time zone label. If only a relative time is available, record that limitation. A relative time cannot support a precise sequence.

Normalization converts times to a common reference. If the platform shows a time with an offset, convert to UTC. If it shows a local time without a zone, record the ambiguity. Do not guess the zone. A timeline with one ambiguous entry should be marked as such. If the exact time matters, find a second source that states it.

Sorting produces the ordered list. Sort by the normalized time. Keep the original display value in a separate column. Add a column for the source type so that official posts can be distinguished from public reactions. Add a column for confidence in the timestamp. This prevents a weak timestamp from sitting unnoticed beside a strong one.

Threads complicate timelines. A reply belongs after its parent, but its publication time may be close to other replies. Record the parent relationship. If two posts have identical timestamps, keep the original order shown by the platform and note the tie.

Edits and deletions create gaps. An edited post has two times. Use the publication time for sequence and record the edit time separately. A deleted post may remain in an archive with a capture time. The capture time is not the publication time. Mark archived entries clearly.

The following Mermaid diagram shows the timeline workflow.

```mermaid
flowchart TD
  A["Collect public posts"] --> B["Record exact displayed times"]
  B --> C["Convert all times to UTC"]
  C --> D["Sort posts chronologically"]
  D --> E["Add source types and links"]
  E --> F["Mark edits and archives"]
  F --> G["Review gaps and ties"]
  G --> H["Write timeline with limits"]
```

The diagram includes a review of gaps and ties. Those details are where many timeline errors occur.

### Gaps

A gap means no post was found in a period. It does not mean the organization was silent. The search may have been incomplete. Posts may have been deleted. The platform may not index old content. State the search method when describing a gap.

### Ties

Two posts with the same timestamp cannot be ordered by time alone. Use the post identifier or the platform display order as a tie-breaker and say which was used. Do not invent a sequence.

## 3. Verification and Analysis

Analysis should separate four layers. Observed facts are the literal timestamps and post content with URLs. Source claims are the statements in the posts. Corroborated findings appear when an independent source confirms an event. Analytical assessments are inferences, such as "the organization responded within a day." Unverified assumptions must be labelled.

The first check is timestamp quality. Rank each entry by the reliability of its time. A platform-generated exact time is strong. A relative time is weak. An archive capture time is a different kind of value. A user-written date in a post is a claim.

The second check is completeness. State the search query, the platform, and the time range. A timeline built from one hashtag is not a complete record of an organization's activity. Say what the timeline covers.

The third check is sequence. Look for claims that depend on order. If a post claims to respond to an earlier statement, find that statement. If a post claims to be first, check for earlier posts. Sequence claims need evidence.

Common failure modes include mixing time zones, treating a relative time as exact, using an archive capture as a publication time, and interpreting a gap as silence. Each can change the story the timeline appears to tell.

> [!warning]+ Privacy and safety boundary
>
> Build timelines from public organizational posts and non-sensitive public material. Do not build timelines of private individuals. Do not use a timeline to track or locate anyone. Keep the work at the level of public statements.

### A worked organizational example

Consider a safe classroom scenario. A public agency publishes a notice, then a clarification, then a correction over two days. An investigator wants to document the sequence. They collect the three posts from the agency's official account. Each timestamp is recorded from the post page and converted to UTC. The posts are sorted. The timeline shows the notice at the first time, the clarification later, and the correction on the second day.

The finding is about publication sequence. It says that the agency published a correction after the original notice. It does not say that the original notice was wrong until a source confirms that. The investigator records the search query and notes that the timeline covers only that account. This is a precise and useful result.

### Common mistakes and misconceptions

| Mistake | Why it is wrong | Better practice |
|---|---|---|
| Using relative time as exact | It changes with the viewer's clock | Open the permalink for exact time |
| Mixing time zones | Events sort incorrectly | Convert all times to UTC |
| Treating a gap as silence | The search may be incomplete | State the search coverage |
| Using archive capture as publish time | They are different events | Keep both columns |
| Ignoring edits | Content changed after publication | Record the edit time |

## 4. Practical Implementation

The objective is a reproducible chronological record.

### 4.1 Collect records

For each post, record the platform, the author, the permalink, the exact displayed time, the converted UTC time, the content summary, the source type, and the retrieval time.

### 4.2 Build the timeline with Python

```python
import csv
from datetime import datetime, timezone

rows = [
    # Replace placeholders with your own collected records.
    {"author": "<handle>", "url": "<permalink>",
     "displayed": "<exact displayed time>",
     "utc": "2026-11-27T10:00:00Z", "summary": "<short summary>",
     "source_type": "<official or public>", "retrieved": "<time>"},
]

for row in rows:
    row["sort_key"] = datetime.fromisoformat(
        row["utc"].replace("Z", "+00:00")
    )

rows.sort(key=lambda row: row["sort_key"])

with open("timeline.csv", "w", newline="", encoding="utf-8") as handle:
    fields = [key for key in rows[0] if key != "sort_key"]
    writer = csv.DictWriter(handle, fieldnames=fields)
    writer.writeheader()
    for row in rows:
        writer.writerow({key: row[key] for key in fields})

for row in rows:
    print(row["utc"], row["author"], row["summary"])
```

`fromisoformat` parses the UTC time. The sort orders the records. The file is rewritten in chronological order. Replace placeholders with observed values. Code validation status: NOT_TESTED. Output shown here is illustrative syntax, not captured data.

### 4.3 Review the result

Check ties, gaps, and archives. Add a note for each. Confirm that the UTC value matches the displayed time after conversion. If it does not, fix the conversion before writing findings.

### 4.4 Preserve sources

Keep the raw post records and screenshots. A timeline is a derived product. It is only as good as the records behind it.

## 5. Advanced Topics

Automation limits matter for timelines. A script that reads timestamps from a page may break when the layout changes. It may read relative time where exact time is needed. Validate a sample manually. Official APIs may provide exact timestamps but are rate-limited.

Multi-source timelines combine posts with other records. An official website may publish a dated statement. A public register may record a decision. A news report may carry a timestamp. Combining these creates a richer sequence. Each source must keep its own reliability label.

OPSEC (operational security) applies. Use a dedicated research profile. Do not interact with posts. Keep the timeline in a separate research environment. Avoid publishing a timeline that exposes private people.

Enterprise self-audit is a defensive use case. An organization can build a timeline of its own public statements to review communication during an event. This supports internal learning and is authorized.

Review questions reinforce the method. Why convert to UTC? Because different viewers see different local times. Why keep the displayed time? Because it preserves what the platform showed. Why mark gaps? Because absence of posts is not absence of events. Why separate publication sequence from event sequence? Because they are different claims.

### Deep dive: timezones in practice

A platform may display a time in the viewer's local zone. Two investigators in different countries can see different clock values for the same post. This is why the evidence record stores both the displayed value and the converted UTC value. If the displayed value has no zone label, record that fact. Do not infer the zone from the author's profile location. A user-written location is a weak clue and may be wrong.

Events near midnight are a common source of error. A post published at 23:30 in one zone is 04:30 the next day in UTC. A timeline that uses local dates can place it on the wrong day. Use UTC for sorting and keep the local date for display. State both when a date matters.

### Deep dive: edits and version changes

An edited post is one item with two moments. The publication time establishes when the statement first appeared. The edit time establishes when it changed. If the content changed materially, record both versions if an archive preserved the earlier one. A report should say that the post was edited and when. It should not silently use the edited text as if it were the original.

### Deep dive: writing the timeline finding

A good finding describes coverage and sequence. Say "within the public posts found from this account between these dates, the agency published a notice, a clarification, and a correction in that order." Add the search method and the main limitation. Avoid saying "the agency stayed silent for two days" unless the search covered all relevant channels and deletion was ruled out. The first statement is supportable. The second is not.

### What a timeline can and cannot show

A timeline is a representation of publication order. It is not a causal explanation. Two posts appearing in sequence does not mean the first caused the second. An organization may publish a clarification because of an internal review, a public question, or a scheduled plan. The timeline shows the order. It does not show the reason. A report must keep those two things apart.

A timeline also does not show everything that happened. It shows only the posts that were found. A complete-looking sequence can be missing posts that were deleted, never indexed, or published on a channel outside the search. This is why coverage is part of the finding. State the accounts searched, the platforms, the date range, and the method. A reader who knows the coverage can judge the timeline correctly.

### Choosing the right granularity

A timeline can be recorded at different levels of detail. A coarse timeline lists only major announcements. A detailed timeline includes replies and reactions. The right level depends on the question. For a question about when an organization changed a public position, major announcements are enough. For a question about how a public discussion developed, replies matter. Collect at the level needed and stop there. More detail increases privacy risk and analysis time.

When including replies, keep them in a separate section. Replies from public users are not organizational statements. Mixing them into the same sequence can imply that the organization endorsed them. Use a source type column and sort within groups when needed.

### Handling uncertainty in timestamps

Some posts will have imperfect times. A screenshot may show only a date. An archive may show only a capture date. A post may show a time without seconds. Record the precision you have. A date-only entry belongs at the correct position by date but not by exact time. Mark it as low precision. If two posts have the same date but unknown order, place them together and say the order is unknown.

Never increase precision by guessing. A timestamp of "morning" is not 09:00. A relative time of "yesterday" is not a specific date unless the retrieval date is known, and even then it depends on the platform's clock. Keep the uncertainty visible in the record.

### Comparing timelines from several accounts

An organization may publish the same statement on several accounts. Comparing timelines can show whether the publication was simultaneous or staggered. To do this, collect from each account separately, convert all times to UTC, and then merge. Keep the account column. A statement that appears on all accounts within minutes suggests coordinated publication. A statement that appears on one account days earlier may indicate a pilot or a different audience. Describe the pattern without inferring motives.

### Review questions

1. Why is a timeline not a causal explanation?
2. What should be stated about coverage in a timeline finding?
3. Why keep replies in a separate group?
4. How should a date-only timestamp be recorded?
5. Why convert all times to UTC before merging accounts?

### Rechecking conversions

Before writing the finding, recheck every UTC conversion. A single wrong conversion can move a post to the wrong day and change the apparent sequence. Compare each UTC value with the displayed time and the stated zone. Where no zone was shown, mark the value as uncertain. An uncertain entry should not be used to support a precise order. Careful conversion is dull work, but it is the foundation of a trustworthy timeline.

### Practical example of a conversion error

Imagine a post displayed as 23:40 on a platform that shows the viewer's local time in a zone eight hours ahead of UTC. The correct UTC value is 15:40 on the same date. A student who records 23:40 UTC places the post eight hours later than it occurred. If another post from the same account was published at 16:00 UTC, the wrong conversion reverses their order. The timeline would then tell the opposite story. This is why every displayed time needs a zone label and every UTC value needs a check.

If the platform does not show a zone, do not guess it from the author's profile. A location label is self-reported and may be wrong. Mark the timestamp as uncertain. An uncertain entry can still appear in the timeline, but it cannot support a claim about exact order. State that in the finding.

### Working with a partial record

A timeline is always partial. It contains the posts that were found through the chosen method. A profile view may hide older posts. A search may rank some results out of view. A post may have been deleted. None of these gaps is evidence about the organization's behavior. They are properties of the collection method. The coverage statement makes them visible. A reader who sees the coverage statement can judge what the timeline does and does not show.

### Order versus causation

Two posts in sequence do not form a cause. An organization may publish a correction because of an internal review, a scheduled plan, or a public question. The timeline shows that the correction came after the notice. It does not show why. A finding that says the correction was a response to public criticism goes beyond the data. A finding that says the correction was published after the notice stays within it. The second is still useful.

### Comparing several accounts

A shared announcement can appear on several accounts. Build a timeline for each account first. Then merge them with an account column. Keep the source type visible. Simultaneous publication shows coordination of publication. It does not show independent confirmation of the claim. All versions were authored by the same organization. State that clearly.

### Final review

Check that every row has a permalink, a displayed time, a UTC value, and a retrieval time. Check that edits are marked. Check that ties are marked. Check that the coverage statement names the view and the range. If any item is missing, add it before writing the finding. These details are dull but they are what make a timeline trustworthy.

## Summary

A social media timeline orders public posts by exact publication times. Record exact times, convert to UTC, and keep displayed values. Mark gaps, ties, edits, and archived entries. Separate publication sequence from event sequence and state the search coverage.

## References

- [RFC 3339 — Date and Time on the Internet](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [OSINT Foundation — Timeline analysis](https://osint.foundation/) — OSINT Foundation. Accessed 2026-11-27.
- [Internet Archive — Wayback Machine](https://archive.org/wayback/) — Internet Archive. Accessed 2026-11-27.
- [NIST SP 800-61 — Computer Security Incident Handling Guide](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
- [Content verification concept note](06-Social-Media-OSINT/Content-Verification-Social.md) — This vault. Accessed 2026-11-27.
- [Ethical boundaries concept note](06-Social-Media-OSINT/Ethical-Boundaries-Social.md) — This vault. Accessed 2026-11-27.
