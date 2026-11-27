---
title: Confidence Levels
aliases:
  - OSINT Confidence
  - Confidence Assessment
tags:
  - osint
  - process
  - analysis
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Confidence Levels

> [!info]+ Key idea
>
> Confidence states how strongly a finding is supported. Use a defined scale, base it on source quality and independent corroboration, and keep it separate from importance.

This note defines a practical confidence scale and shows how to apply it. Examples use synthetic lab records.

## Fundamentals

### Definition

Confidence is a judgment about the strength of evidence for a claim. It is not a probability unless a model produces one. It is not a measure of how important the claim is.

A small claim can have high confidence. A critical claim can have low confidence. Keeping those ideas separate prevents a reader from treating urgency as proof.

### A three-level scale

| Level | Definition | Typical evidence |
|---|---|---|
| High | Several independent, reliable sources agree, and no strong alternative remains | Two or more primary records with compatible dates |
| Moderate | One reliable source, or several weaker sources that agree, with limits | One primary record plus a related secondary record |
| Low | Few or weak sources, or a strong alternative remains | An undated claim or a single copy |

Some teams add "unknown" for claims with no usable evidence. Use it when a claim must be listed but cannot be rated.

### Words to avoid

Avoid percentages without a model. "80 percent likely" looks precise but is rarely defensible from public records. Avoid "possibly" and "probably" without a definition; different readers read them differently. Use the defined scale and a one-line reason.

### Confidence versus reliability

Reliability describes a source for a claim. Confidence describes the conclusion after analysis. A conclusion can be moderate even when every source is reliable, if only one source exists. It can be high when several moderate sources agree independently. Keep both fields. See [[Source-Reliability]].

### Confidence versus importance

Importance is a decision-maker's judgment about consequences. Confidence is an analytical judgment about evidence. Write them in separate columns. A high-importance, low-confidence finding tells a reader to act carefully and seek more evidence.

## Technical Internals

### Factors that raise confidence

- Primary sources rather than copies.
- Independent upstreams.
- Compatible observation dates.
- Exact identifiers rather than fuzzy matches.
- A tested alternative that fails to explain the evidence.

### Factors that lower confidence

- Single source, however polished.
- Copies counted as sources.
- Old data used for a current claim.
- Shared infrastructure as the only link.
- An untested, plausible alternative.
- Source scope that does not cover the claim.

### Confidence flow

```mermaid
flowchart TD
  C["Claim"] --> R{"Reliable original source"}
  R -->|No| L["Low or unknown"]
  R -->|Yes| N{"Two independent sources"}
  N -->|No| M["Moderate"]
  N -->|Yes| D{"Dates compatible"}
  D -->|No| M
  D -->|Yes| A{"Strong alternative remains"}
  A -->|Yes| M
  A -->|No| H["High"]
```

The flow is deliberately strict. High confidence needs several conditions at once. This prevents one impressive source from carrying a whole report.

### Scope of confidence

Write what the confidence applies to. "High confidence that the record existed on this date" is precise. "High confidence that the service is safe" is not supported by a public record. Attach confidence to a narrow statement.

### Calibration

Calibration means that labels match reality over time. A team that labels many claims high should find that most hold up. Review past findings and note where confidence was too generous. Adjust habits, not just labels.

## Verification and Analysis

### Writing the reason

Every rating gets one line. "High: two independent primary records, same date, no alternative found." "Low: single undated copy, alternative not excluded." The reason is more useful than the label alone.

### Handling conflict

If sources disagree, do not average them. Mark the claim disputed with low confidence, and describe each side. If one source is clearly primary and the other is a copy, rate the primary claim and note the copy separately.

### Multiple claims in one finding

A finding may contain several claims. Rate each claim separately. A finding can state that a name was published with high confidence and that it is currently active with low confidence. One label for the whole sentence would hide that difference.

### Alternative explanations

Ask what else could produce the evidence. If an alternative remains plausible, cap confidence at moderate. If none remains after checking, high may be justified. Record the alternatives that were tested.

## Practical Implementation

### A confidence helper in Python

Objective: apply the confidence rules to a claim and show the reasons.

Dependencies: Python 3.11 or newer, standard library only. No network access. Synthetic values.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Evidence:
    reliable_original: bool
    independent_sources: int
    dates_compatible: bool
    strong_alternative: bool

def confidence(evidence: Evidence) -> tuple[str, str]:
    if not evidence.reliable_original:
        return "low", "no reliable original source"
    if evidence.strong_alternative:
        return "moderate", "a strong alternative remains"
    if evidence.independent_sources < 2:
        return "moderate", "only one independent source"
    if not evidence.dates_compatible:
        return "moderate", "dates are not compatible"
    return "high", "independent reliable sources, dates compatible"

case = Evidence(
    reliable_original=True,
    independent_sources=2,
    dates_compatible=True,
    strong_alternative=False,
)

level, reason = confidence(case)
print(level, "-", reason)
```

Key functions: `confidence` returns a label and a reason together. The order of checks enforces the caps from the diagram. `independent_sources` counts upstreams, not pages.

Expected output: `high - independent reliable sources, dates compatible`. Code validation is NOT_TESTED.

Common errors: counting cached copies as independent sources. Limits: the function cannot detect a forged source or judge importance. Human review stays required.

### Confidence statement in text

```text
Claim: The lab name appeared in a public certificate on 2026-11-27.
Confidence: High for the publication claim.
Reason: Certificate log and public DNS agree, both primary, same day, no alternative found.
Scope: Does not cover current service operation.
Importance: High for the lab owner's exposure review.
```

Explain the fields: Reason lists the factors. Scope limits what the rating covers. Importance is separate and does not affect confidence.

## Advanced Practice

### Team calibration

Have two analysts rate the same claims independently. Compare labels and discuss differences. The goal is shared definitions, not identical numbers. Record the agreed definitions in the plan so a reader can interpret the report.

### Automation limits

A script can enforce that every claim has a level and a reason. It cannot decide whether an alternative is strong. That judgment needs domain knowledge and honesty.

### OPSEC and privacy

Confidence notes can show what the team knows and where it is uncertain. Keep them inside the authorised team. Do not include personal data. A claim about a person is outside these exercises.

### Enterprise self-audit

For an owned domain, confidence is usually easy to justify. Public records from the organisation itself are primary. A self-audit report can use high confidence for publication facts and low confidence for anything that needs internal confirmation.

### Research findings

Work on intelligence analysis recommends explicit confidence labels and written alternatives. The practical benefit is reviewability. A reader may disagree with a rating, but they can see the evidence behind it rather than guessing.

## Common Mistakes

- Using percentages without a model.
- Confusing importance with confidence.
- Rounding a single source up to high.
- Omitting the reason line.
- Applying one rating to a multi-part claim.
- Treating confidence as certainty.

## Key Takeaways

1. Confidence is evidence strength, not importance.
2. Use a defined three-level scale plus a reason.
3. High needs independent reliable sources and no strong alternative.
4. Attach confidence to a narrow claim.
5. Review past ratings to calibrate.

## Rating Six Synthetic Claims

This section applies the scale to six invented claims. Each example shows how the reason matters more than the label.

### Claim one: exact registration date

A primary registry record shows a creation date. The researcher observed it on the same day. No other source is needed because the registry is authoritative for its own record. An alternative such as a data entry error is theoretical and not supported by anything.

Confidence: high. Scope: "the registry listed this date on this day." The reason line says "primary record, dated, no plausible alternative". Importance may be high for the owner, but that is a separate field.

### Claim two: two records, one upstream

A registry record and a directory that imports it agree. Both are dated. They look like two sources, but the directory credits the registry. Independence fails.

Confidence: moderate for the registration fact. The reason line says "two pages, one upstream". If either record is wrong, both are wrong in the same way. This is the most common confidence error in small reports.

### Claim three: a current-state claim from an old record

A certificate from 2024 lists a name. The question asks about 2026. The source is reliable and dated, but the date does not match the claim.

Confidence: low for the 2026 claim. High for the historical claim. The reason line says "source date does not cover the claim period". Rewrite the finding to say 2024 and the confidence rises again. Scope is everything here.

### Claim four: three sources with a shared address

Three public sources list the same address for a lab name. Each source is dated and reputable. But the address belongs to a shared hosting provider. The alternative that other tenants use it is plausible.

Confidence: moderate for "these sources listed the address". Low for "the lab owns the address". The reason line says "shared infrastructure alternative remains". One label for the whole finding would mislead.

### Claim five: a single anonymous claim

An undated page says a service moved. No original source is found. The claim is unverified.

Confidence: low or unknown. The reason line says "origin and date missing". The page can be kept as a lead with a flag. It cannot support a finding.

### Claim six: disputed sources

One dated official page lists address A. One undated post claims address B. The post copies nothing and has no support.

Confidence: high for what the official page states; low for the move claim. State "disputed" for the move. Do not average the two. Keeping the ratings separate shows exactly where the evidence sits.

### Summary table

| Claim | Level | Reason |
|---|---|---|
| Registration date | high | primary, dated, no alternative |
| Registry plus directory | moderate | one upstream |
| Old certificate for today | low | date does not cover claim |
| Shared address | moderate or low | shared infrastructure alternative |
| Anonymous claim | low or unknown | origin and date missing |
| Disputed claim | split | separate ratings per side |

A useful review habit is to read only the reason column first. If the reason does not justify the level, fix the level.

## Questions Beginners Ask

Can a single high-quality source justify high confidence? For a narrow claim, yes. For a broad claim, no. State the scope of the claim before rating it.

Should confidence change after a reviewer disagrees? It can, if the reviewer identifies a missing alternative or a shared upstream. Record the change and the reason.

Is moderate a weak result? No. It is the most common honest rating in public-source work. A clear moderate finding is more useful than an inflated high one.

How do I split a multi-part claim? Write one row per part. Give each its own evidence, confidence, and limit. Combine them only in the summary.

What does "unknown" mean? No usable evidence was found. It is different from "low", which means some weak evidence exists.

Can I raise confidence because several team members agree? No. Agreement among analysts is not independent source support. It may improve reasoning but not evidence.

Do I need a confidence rating in a short note? Yes, at least one line. A claim without a rating leaves the reader to guess.

## Practice Exercises

1. Rate four invented claims with the three-level scale and write a one-line reason for each.
2. Find one claim where the source is strong but the date does not cover the claim. Rewrite the claim to match the evidence.
3. Split a two-part claim into two rows with different confidence levels. Explain why they differ.

Invent all values. Do not collect live data.

## Confidence Across a Whole Report

So far the examples rated single claims. A report needs a consistent pattern across all claims. This section shows how to achieve that without inflating or deflating the whole set.

### Step one: define the scale in the report

Write the three definitions near the top. "High means two or more independent reliable sources agree on the exact claim and no strong alternative remains. Moderate means one reliable source or several related sources agree, with limits. Low means weak, undated, or single-source support." A reader should not have to guess what the words mean.

### Step two: rate claims, not findings blocks

A finding may contain three claims. Rate each. A common report sentence says a name was certified, resolved to an address, and belongs to the lab owner. The first two can be high; the third is low or unsupported. One label for the sentence hides that difference. Use a row per claim in the internal worksheet and a short sentence per claim in the report.

### Step three: check independence before raising a rating

Write the upstream identifier beside every supporting record. Count upstreams, not records. A registry and a directory that imports it are one. A log and a resolver answer are two mechanisms, but a configuration link may still make them related in origin. Note that possibility and keep the rating at moderate if it remains plausible.

### Step four: look for one alternative per high rating

Every claim rated high should have a written alternative that was tested. If no alternative was tested, the rating is not yet justified. Alternative testing is not a formality. It is the step that prevents a neat-looking evidence set from becoming a confident mistake.

### Step five: separate confidence from importance

Put both columns in the worksheet. A low-confidence claim can be highly important if a small decision depends on it. The report should say so. "This claim is important but weakly supported" is a useful sentence. "This claim is critical and therefore confirmed" is not.

### Step six: review the pattern

Read all ratings at once. If every claim is high, check whether the standard slipped. If every claim is low, check whether the question was too broad for public sources. A mix of high publication claims, moderate correlation claims, and low current-state claims is normal in this domain.

Write one paragraph in the report about the pattern. "Publication claims are high confidence. Claims about operation are low because no active check was authorised." That paragraph tells a reader how to use the report.

### Step seven: record changes

A rating changes when new evidence arrives or an alternative is tested. Write the old rating, the new rating, the time, and the reason. Keep the old value visible in the history. A report that shows a change is more trustworthy than one that appears to have been right the first time.

### A Worksheet Example

```text
Claim: C-01 name certified on 2026-11-27
Level: high
Reason: primary log, certificate date, no alternative found
Alternative tested: reseller request; no evidence in the log
Importance: moderate
Limit: issuance only

Claim: C-02 name currently active
Level: low
Reason: no active check authorised
Importance: high
Limit: cannot answer current state from publication records
```

Notice that the low-confidence claim has high importance. That is the point of the two columns.

## Calibrating With Your Own Reports

Keep a short confidence history. After a report is accepted, write one line for each rated claim saying whether later evidence supported it. Over several reports, a pattern appears. If most high-rated claims hold, the scale is working. If several high-rated claims fail, look for the common cause. It is usually a shared upstream or a date mismatch.

Do not recalculate old ratings with hindsight. Record the new information separately. The point is to learn which checks matter, not to rewrite the past.

Share the scale with reviewers. When a reader sees "moderate", they should know what it means without asking. Write the definitions once in the report and use the same words everywhere. Consistency is more valuable than precision in a small study.

Finally, remember that a confidence rating is a service to the reader. It tells them how much weight a claim can bear. A clear moderate rating is more useful than an ambitious high rating that the evidence cannot carry.

## Closing Note

Confidence is a service to the reader. It says how much weight a claim can bear. Use a defined scale, write a reason, and keep the scope narrow. A moderate rating with a clear reason is more useful than a high rating without one.

Keep the reason line short. One sentence is enough. A long explanation usually means the claim itself is too broad. Split the claim and rate the parts instead of writing a paragraph about one label.

A rating without a scope can be misapplied. Write the claim first and the label second. The label then has a clear home.

Keep the same scale across every report you write. Change the scale only with a dated note.

Write the reason before the label. The reason keeps the label honest.

## References

- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-27.
- [CISA — Cybersecurity and Infrastructure Security Agency](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
