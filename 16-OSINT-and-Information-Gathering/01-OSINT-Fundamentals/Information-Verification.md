---
title: Information Verification
aliases:
  - OSINT Verification
  - Claim Verification
tags:
  - osint
  - fundamentals
  - verification
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Information Verification

> [!info]+ Key idea
>
> Verification tests whether a claim is supported before it becomes a finding. The method is to find the original source, check the date, judge reliability, and seek independent corroboration.

This note gives a repeatable verification workflow. It applies to public claims about systems and organisations. It does not apply to investigating private individuals.

## Fundamentals

### Verification versus validation

Verification asks: does the evidence actually support this claim? Validation asks: does the result match the requirement? Both are needed, but they happen at different times. Verification happens during analysis. Validation happens before reporting.

A claim can be verified and still fail validation. For example, a domain name may be confirmed by two sources but answer a question the reader never asked.

### Four states of a claim

Every claim starts in one of four states.

- Unverified: collected but not tested.
- Verified: supported by an original, dated, reliable source.
- Corroborated: supported by at least two independent sources.
- Disputed: sources conflict, or a strong alternative exists.

Move claims between states explicitly. A report should not present an unverified claim as a finding.

### The verification questions

Ask six questions.

1. What exactly does the claim say?
2. Who first said it, and where?
3. When was it said or observed?
4. Is the source original or a copy?
5. What independent source agrees?
6. What could explain the evidence besides this claim?

Write the answers beside the claim. Six short lines are enough.

### Why verification is slow

Verification is slow because it resists the first answer. A search result feels complete. A registry entry feels authoritative. A screenshot feels concrete. Each can be wrong. The extra minutes spent checking provenance are what make a report defensible.

## Technical Internals

### The verification workflow

```mermaid
flowchart TD
  C["Collected claim"] --> P["Find original source"]
  P --> D["Check publication and observation dates"]
  D --> R["Rate source reliability"]
  R --> I{"Independent corroboration found"}
  I -->|Yes| V["Mark corroborated finding"]
  I -->|No| A{"Strong alternative explanation"}
  A -->|No| S["Mark verified with limits"]
  A -->|Yes| X["Mark disputed or unverified"]
```

The branches matter. A claim with no corroboration and no strong alternative can still be verified. A claim with a strong alternative stays disputed even when one source supports it.

### Finding the original

Start from the claim and work backwards. If a page says "the service moved", look for the announcement it cites. If a directory lists an owner, look for the registry record behind it. If a screenshot shows a record, find the live source that produced it.

Stop when no earlier source exists. That source is the original for this investigation. It may not be the ultimate origin of the fact, but it is the earliest the researcher can reach.

### Dates

Record two dates. Publication date is when the source says something happened. Observation date is when the researcher saw it. A 2022 page observed in 2026 is evidence about 2022. It is weak evidence about 2026.

Relative dates such as "last week" need care. Convert them to a specific range only when the page date is known. If the page has no date, mark the date as unknown and lower confidence.

### Corroboration rules

Three rules keep corroboration honest.

1. Independent sources only. Copies do not count.
2. Same claim only. Related facts are not confirmation.
3. Agreement must be substantive. Two sources using identical wording suggest copying.

A corroborated finding is stronger than a verified one because it reduces the chance of a single source error.

### Alternative explanations

List at least one alternative for every important claim. A domain name in a certificate may mean the owner requested it, or a hosting provider requested it on the owner's behalf. An archived page may be a copy hosted by someone else. A public statement may be outdated. Alternatives do not have to be likely; they have to be reasonable. Choose between them with evidence.

## Verification and Analysis

### Disputed claims

Disputed claims stay in the report as disputed. Write what each source says, when it says it, and why the conflict cannot be resolved. Do not pick the more convenient source. A clear dispute is more useful than a false certainty.

### Handling missing evidence

Missing evidence is not evidence of absence. If a search finds nothing, report "no public source found in the checked set". Do not write "does not exist". The checked set is always limited.

### Confidence after verification

Use the verified state as input to confidence. A corroborated finding with reliable sources and no strong alternative can be high confidence. A verified finding with one reliable source is usually moderate. A disputed claim is low confidence. See [[Confidence-Levels]] for the full scale.

### Common false positives

- A matching name that refers to a different organisation.
- A shared address caused by hosting or content delivery.
- An old record treated as current.
- A copied article treated as two sources.
- A reputation flag treated as proof of malicious activity.

Each is a reminder that agreement needs interpretation.

## Practical Implementation

### A corroboration checker in Python

Objective: take several source records for one claim and report whether independent support exists.

Dependencies: Python 3.11 or newer, standard library only. No network access. Synthetic data.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class SourceRecord:
    source_id: str
    upstream_id: str
    supports_claim: bool
    reliability: str

def corroborate(records: list[SourceRecord]) -> str:
    supporting = [r for r in records if r.supports_claim]
    if not supporting:
        return "no support"
    unique_upstreams = {r.upstream_id for r in supporting}
    reliable = [r for r in supporting if r.reliability in {"high", "moderate"}]
    if len(unique_upstreams) >= 2 and len(reliable) >= 2:
        return "corroborated"
    return "verified with limits"

records = [
    SourceRecord("S-001", "registry", True, "high"),
    SourceRecord("S-002", "registry-mirror", True, "moderate"),
    SourceRecord("S-003", "cert-log", True, "high"),
]

print(corroborate(records))
```

Key functions: `upstream_id` captures the hidden shared source. Two records with the same upstream count as one. `reliability` filters out weak support. The result is a state label, not a truth judgment.

Expected output: `corroborated`, because registry, mirror, and certificate log appear as two distinct upstream identifiers. In a real investigation the mirror would share the registry upstream, so the result would be `verified with limits`. Output is illustrative; code validation is NOT_TESTED.

Common errors: assigning distinct upstream identifiers to copies. Limits: the script cannot detect a false claim that all sources copied. Human review remains essential.

### Verification worksheet in text

```text
Claim: the lab domain has a public certificate for one host name
Original source: certificate log entry
Publication date: certificate notBefore value
Observed: 2026-11-27T09:30:00Z
Reliability: high for issuance
Independent support: public DNS answer observed the same day
Alternative: certificate issued for a name never used by the lab
State: corroborated for issuance, unverified for use
Limit: issuance does not prove a live service
```

Explain the fields: State uses one of the four labels. Alternative keeps the main uncertainty visible. Limit states what the finding does not prove. This worksheet can be attached to a source record.

## Advanced Practice

### Verification at scale

When many claims need checking, sort them by risk. Verify the claims that will drive decisions first. Claims that only provide background can stay unverified if the report labels them clearly. This is honest triage, not laziness.

### Automation limits

Automation can find copies by comparing text and can check that dates exist. It cannot tell whether a source had access to the fact it reports. A script may mark a claim corroborated when all sources inherited it from one press release. Review upstream identifiers manually.

### OPSEC and privacy

Verification notes can expose what an investigator is checking. Keep them inside the authorised team. Do not collect personal data to verify a claim about a system. If a source page contains personal details, quote only the technical fact and exclude the rest.

### Enterprise self-audit

An organisation can verify public claims about itself against internal records. If a public directory lists an old address, the internal record confirms the change. The finding is about the stale public data, not about a person. This is a clean, useful exercise.

### Research findings

Work on misinformation shows that repetition increases perceived truth. Verification counters this by counting sources, not repetitions. A practical habit is to write the upstream identifier beside every supporting record before deciding that several sources agree.

## Common Mistakes

- Treating a copied quote as an original source.
- Ignoring the difference between publication and observation dates.
- Marking a claim verified because one reliable source supports it and no one checked alternatives.
- Reporting absence of evidence as evidence of absence.
- Hiding a dispute to keep the report short.

## Key Takeaways

1. Verification moves a claim through four explicit states.
2. Find the original, check both dates, rate reliability, then corroborate.
3. Corroboration needs independent upstream sources.
4. Keep disputes and limits in the report.
5. Automation helps with structure, not with truth.

## Verifying Four Synthetic Claims

This section walks through four invented claims. Each one ends in a different state. Use the six verification questions from the Fundamentals section on every claim.

### Claim one: a dated registry record

The claim says the lab domain was registered on a stated date. The first question asks what the claim says: a registration date. The second asks who first said it: the registry. The third asks when: the registry record carries a date, and the researcher observed it on 2026-11-27. The fourth asks original or copy: original. The fifth asks for independent support: a second registry interface shows the same data but imports from the same upstream. The sixth asks for an alternative: a data entry error is possible but unlikely in a primary registry.

State: verified with limits. Support is not independent, but the original is authoritative. Confidence is moderate to high for the narrow registration fact.

### Claim two: a repeated press sentence

The claim says the lab service moved address. Four pages repeat the same sentence. Tracing upstream shows all four copied one undated post. A dated official page lists the original address. The first question gives the claim. The second finds the earliest reachable source: the undated post. The third finds no date. The fourth shows copies. The fifth finds no independent support. The sixth finds an alternative: the post was a plan that was never applied.

State: disputed. Confidence is low for the move. The report should say what the official page states and that the move claim lacks independent support. It should not describe the move as fact.

### Claim three: an archived page

The claim says a public page described the lab in 2024. An archive snapshot from 2024 shows the text. The original page still exists but now says something different. The claim is about the past, so the snapshot is the right source. It is dated and original for what was captured. Independent support comes from a second archive service with its own capture.

State: corroborated for the historical claim. The limitation is clear: the current page differs. The report must say 2024, not "currently".

### Claim four: a reputation flag

A reputation source flags an address associated with the lab. The claim the researcher wants to make is that the address is malicious. The source is a public indicator. It is dated. It is original for its own assessment. But the assessment rests on data the researcher cannot inspect, and the address may be shared. An alternative is another tenant on the same address.

State: verified only as "flagged by this source on this date". It is not corroborated for malicious activity. Confidence in the malicious claim is low. This is the most important case in the set because it is the easiest to overstate.

### A verification worksheet you can reuse

Copy this block for each claim and fill every line.

```text
Claim:
Question 1 - exact wording:
Question 2 - earliest source:
Question 3 - source date and observation time:
Question 4 - original or copy:
Question 5 - independent upstreams:
Question 6 - alternative explanation:
State: unverified | verified | corroborated | disputed
Confidence and reason:
Limitation:
```

A filled worksheet is short. Its value is that it forces the six questions before a label is chosen. A claim cannot become a finding just because it was collected early or looks tidy.

### Where verification ends and analysis begins

Verification stops when the claim has a state and a confidence. Analysis then asks what the claim means for the requirement. Do not merge the two. A verified claim may turn out to be irrelevant. A disputed claim may still matter because the dispute is the finding. Keeping the stages separate makes both judgments clearer.

## Questions Beginners Ask

What is the fastest useful check? Find the earliest reachable source and its date. That one habit removes most copy errors.

How many independent sources are enough? Two for an important claim, when they have different upstreams. One authoritative source can support a narrow claim with a limit.

Can a claim ever be proven true? Public evidence supports a claim to a stated confidence. Absolute proof is rare outside formal systems.

What if two sources disagree? Record both with dates and mark the claim disputed. Do not average them or pick the convenient one.

Is an archived page original? It is original for what the snapshot captured. It is not the live page. Write the capture date in the finding.

Should I verify every minor claim? No. Verify claims that will drive decisions. Label background claims as unverified and say so.

Does a tool's output count as a source? Only if you can identify the underlying source. A normalised tool view is a derivative, not a primary source.

## Practice Exercises

1. Fill a verification worksheet for four invented claims, aiming for one of each state.
2. Rewrite a disputed claim so that the finding is about the dispute rather than about the original assertion.
3. Take a reputation flag and write two sentences: one that is supported and one that would be overreach. Label the overreach as a mistake.

Invent all values. Do not verify anything live for these exercises.

## Verification Records in Practice

A verification record is a short note that sits between a source record and a finding. It records the work done on a claim. This section shows the fields and a worked example.

Fields: claim identifier, exact claim, earliest source found, source date, observation time, original or copy, upstream identifiers, independent support, alternative considered, final state, confidence, reason, and limitation. Most fields are one line. The whole record fits in a short block.

```text
Claim ID: C-003
Claim: the lab service moved address in 2026
Earliest source: undated post found through search
Source date: none visible
Observed: 2026-11-27T14:10:00+00:00
Original: yes for the post, no for the underlying claim
Upstreams: one post; four copies
Independent support: none found
Alternative: the post described a plan that was not applied
State: disputed
Confidence: low for the move
Reason: no date, no independent support, plausible alternative
Limitation: the search covered two source types only
```

Write the record at the point when the claim changes state, not at the end. A claim that starts unverified and ends disputed has a clear path. A claim that appears in the final report as disputed without any earlier record looks like a judgment made after the fact.

### Handling a Claim That Changes State

A claim can move from unverified to verified when an original is found. It can move from verified to disputed when a stronger contradictory source appears. Each move gets a line with a time and a reason. Keep the earlier state visible in the record so the history is not lost.

Do not move a claim from disputed to verified because the same claim appeared on five more pages. That is repetition, not new evidence. Only a new upstream or a dated primary source changes the state.

### Verification in the Report

The report does not need to print every worksheet. It needs a short verification paragraph. State how many claims were checked, how many were corroborated, how many stayed disputed, and what the main limitation was. This gives a reader a sense of the evidence quality without a long appendix.

Put the full worksheets in the project folder with the source records. Reviewers can read them if they want detail. This separation keeps the report readable while preserving the work.

## Verification and Scope

Verification always happens inside a scope. A claim can be well supported and still be irrelevant. Before spending time on a difficult claim, ask whether answering it changes the report. If it does not, mark it as out of scope and move on. This is triage, not laziness.

The opposite mistake is also common. A researcher verifies an easy claim several times and never checks the claim that drives the decision. Put the decision first. Verify the claims that could change it.

Record exclusions from verification too. "Claim C-009 not verified because it does not affect the requirement." A reviewer can then see that the claim was considered and set aside deliberately.

## Closing Note

Verification is a habit more than a tool. Ask the six questions before you accept a claim, and write the state beside it. A short record made at the time is worth more than a careful explanation written afterwards.

## References

- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT Project. Accessed 2026-11-27.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-27.
- [CISA — Cybersecurity and Infrastructure Security Agency](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
